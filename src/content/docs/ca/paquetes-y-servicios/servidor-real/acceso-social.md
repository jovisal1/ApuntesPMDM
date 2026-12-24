---
title: "Accés social"
sidebar:
  order: 9
---

Crear un altre compte amb una altra contrasenya fa mandra, i moltes persones abandonen ahí. L’**accés social** permet entrar amb un compte que ja es té en un altre servici, com Google, GitHub o Apple. En esta pàgina afegirem el botó **Continuar con Google**.

## Qui comprova què

La nostra aplicació no veu mai la contrasenya de Google. Usa **OAuth**, un protocol que permet a un servici confirmar la identitat d’algú davant d’un altre. Funciona així: Google comprova qui eres i ho confirma a Supabase, i Supabase et dona una sessió com les altres.

![Recorregut de l’accés social en cinc passos: l’aplicació obri el navegador; l’usuari entra en Google i dona permís; Google ho confirma a Supabase; Supabase obri l’enllaç objetosperdidos://acceso, que torna el control a l’aplicació amb un codi; i supabase_flutter canvia el codi per una sessió i avisa amb l’esdeveniment signedIn.](../../../../../assets/paquetes-y-servicios/acceso-social-ca.svg)

Hi ha dos adreces de tornada i és fàcil confondre-les:

| Adreça | Qui la usa | On s’escriu |
| --- | --- | --- |
| `https://TU_PROYECTO.supabase.co/auth/v1/callback` | Google, per a tornar a Supabase | En Google |
| `objetosperdidos://acceso` | Supabase, per a tornar a l’aplicació | En Supabase, en el manifest i en el codi |

## Registrar l’aplicació en Google

Google necessita saber quina aplicació li demana que identifique algú. És gratuït i no cal cap targeta.

1. En Supabase, obri **Authentication → Sign In / Providers → Google** i copia la **Callback URL**. Deixa la pàgina oberta.
2. Entra en [Google Cloud Console](https://console.cloud.google.com/) amb el teu compte personal i crea un projecte, per exemple `objetos-perdidos`. Google pot demanar-te que actives abans la verificació en dos passos del teu compte.
3. Obri **Google Auth Platform** i completa la configuració inicial: el nom de l’aplicació, un correu de contacte i, en **Audience**, el tipus **External**, perquè puga entrar qualsevol compte de Google. No tries **Personal**: només podries entrar tu i no es pot canviar després.
4. En **Data Access**, comprova que hi ha els permisos `openid`, `userinfo.email` i `userinfo.profile`, i afig els que falten. No en demanes cap més.
5. En **Clients**, crea un client de tipus **Web application**. En **Authorized redirect URIs**, apega la Callback URL de Supabase.
6. Copia el **Client ID** i el **Client secret** en eixe moment: Google no torna a mostrar el secret complet. Si el perds, crea’n un altre en el mateix client.
7. Torna a Supabase, activa Google, apega els dos valors i guarda.
8. En **Authentication → URL Configuration**, afig `objetosperdidos://acceso` a les **Redirect URLs**.

Si en **Audience** l’estat és **Testing**, pots deixar-lo així. Com que només demanem el nom, el correu i el perfil, no cal afegir usuaris de prova. Amb qualsevol altre permís sí que caldria.

El client és de tipus «web» encara que la nostra aplicació siga d’Android, perquè qui parla amb Google és el servidor de Supabase.

:::danger[El Client secret no va en l’aplicació]
Només el necessita Supabase per a parlar amb Google. No l’escrigues en el codi, en el README ni en cap fitxer del repositori.
:::

Supabase només torna el control a les adreces de la llista del pas 8. Si falta la nostra, el navegador acabarà en la pàgina configurada com a **Site URL** i no tornarà a l’aplicació.

:::note[Comptes del centre]
L’administrador d’un compte educatiu o d’empresa pot impedir que s’use en aplicacions externes. Si t’apareix un avís d’eixe tipus, prova amb un compte personal.
:::

## Preparar Android per a la tornada

`objetosperdidos://` és un **esquema propi**: una adreça que no obri una web, sinó la nostra aplicació. Perquè Android ho sàpia, cal declarar-lo:

`android/app/src/main/AndroidManifest.xml` (dins d’`<activity>`, al costat de l’`<intent-filter>` que ja existix)

```xml
<meta-data
    android:name="flutter_deeplinking_enabled"
    android:value="false" />

<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="objetosperdidos" android:host="acceso" />
</intent-filter>
```

- **`intent-filter`** diu quines adreces obri l’aplicació. L’esquema s’escriu en minúscules i no pot portar guions baixos.
- **`flutter_deeplinking_enabled`** en `false` evita que Flutter entregue també eixa adreça a `go_router`, que la confondria amb la ruta `/`: acabaries en el tauler i no en la destinació que havies demanat. De rebre-la s’encarrega `supabase_flutter`.

Després de canviar el manifest, atura l’aplicació i torna a executar-la.

## Un nom per a cada proveïdor

El disparador que va crear els perfils busca la dada `nombre`, que envia el nostre formulari. Google envia `full_name` i altres proveïdors, com GitHub, a vegades només un sobrenom. A més, el nom pot faltar o superar els 40 caràcters que admet la taula. Si el disparador falla, **no es crea el compte**, així que l’ampliem abans de provar:

`servidor/6_acceso_social.sql`

```sql
-- Sustituye la función del disparador: cada proveedor llama al nombre
-- de una forma, y puede ser más largo de lo que admite nuestra tabla
create or replace function public.crear_perfil()
returns trigger
language plpgsql
security definer set search_path = ''
as $$
declare
  datos jsonb := coalesce(new.raw_user_meta_data, '{}');
  elegido text;
begin
  elegido := left(trim(coalesce(
    datos ->> 'nombre',     -- nuestro formulario
    datos ->> 'full_name',  -- nombre público en el proveedor
    datos ->> 'name',
    datos ->> 'user_name',  -- apodo de GitHub
    ''
  )), 40);

  if char_length(elegido) < 2 then
    elegido := 'Sin nombre';
  end if;

  insert into public.perfiles (id, nombre) values (new.id, elegido);
  return new;
end;
$$;
```

`create or replace` substituïx la funció. El disparador no canvia: continua cridant-la pel seu nom.

## Un resultat que arriba més tard

Amb la contrasenya, `entrar` espera la resposta i torna un `Usuario`. Ací no es pot: l’aplicació passa a segon pla mentre l’usuari està en el navegador, i pot tardar un minut, cancel·lar o no tornar mai. Per això el contracte separa **obrir** l’accés d’**assabentar-se** que ha acabat. En ampliar el contracte, l’aplicació deixa de compilar fins que el complisca el repositori, al final d’este apartat.

`lib/domain/repositories/cuentas_repository.dart` (afig l’`enum` i, en el contracte, estos dos membres)

```dart
/// Servicios con los que se puede entrar sin crear una contraseña.
enum ProveedorExterno { google }
```

```dart
  /// Abre el navegador para entrar con [proveedor]. No espera al resultado:
  /// si el acceso termina bien, avisa [sesionesIniciadas].
  Future<void> abrirAccesoExterno(ProveedorExterno proveedor);

  /// Avisa cada vez que se inicia una sesión.
  Stream<void> get sesionesIniciadas;
```

Un **`Stream`** és una font que avisa zero, una o moltes vegades, a diferència d’un `Future`, que acaba una sola vegada. Ens hi subscrivim amb `listen` i rebem cada avís quan ocorre.

`lib/data/services/supabase_config.dart` (afig)

```dart
/// Dirección con la que el navegador vuelve a la aplicación.
const urlRetorno = 'objetosperdidos://acceso';
```

`lib/data/services/cuentas_supabase_service.dart` (afig)

```dart
  Future<void> abrirAccesoExterno(ProveedorExterno proveedor) async {
    final abierto = await _cliente.auth.signInWithOAuth(
      switch (proveedor) {
        ProveedorExterno.google => OAuthProvider.google,
      },
      redirectTo: urlRetorno,
      authScreenLaunchMode: LaunchMode.externalApplication,
      queryParams: const {'prompt': 'select_account'},
    );
    if (!abierto) throw StateError('No se ha podido abrir el navegador');
  }

  Stream<void> get sesionesIniciadas => _cliente.auth.onAuthStateChange.where(
    (cambio) => cambio.event == AuthChangeEvent.signedIn,
  );
```

- **`signInWithOAuth`** només obri el navegador. Que torne `true` significa que s’ha obert, no que l’usuari haja entrat.
- **`LaunchMode.externalApplication`** usa el navegador del telèfon, on potser ja té la sessió de Google iniciada.
- **`'prompt': 'select_account'`** demana a Google que mostre sempre el selector de comptes. Sense ell, podria entrar directament amb l’últim i no hi hauria manera de canviar. GitHub també l’admet; amb un altre proveïdor, comprova en la seua documentació quins valors accepta.
- **`signedIn`** és l’esdeveniment que emet el client quan hi ha una sessió nova.

`lib/data/repositories/cuentas_supabase_repository.dart` (afig)

```dart
  @override
  Future<void> abrirAccesoExterno(ProveedorExterno proveedor) =>
      _servicio.abrirAccesoExterno(proveedor);

  @override
  Stream<void> get sesionesIniciadas => _servicio.sesionesIniciadas;
```

## La sessió escolta

`lib/ui/core/view_models/sesion_viewmodel.dart`

```dart
import 'dart:async';
import 'package:flutter/foundation.dart';
import '../../../domain/models/usuario.dart';
import '../../../domain/repositories/cuentas_repository.dart';

class SesionViewModel extends ChangeNotifier {
  SesionViewModel(this._cuentas) {
    _suscripcion = _cuentas.sesionesIniciadas.listen(
      (_) => _alIniciarSesion(),
      onError: _alFallar,
    );
  }

  final CuentasRepository _cuentas;
  late final StreamSubscription<void> _suscripcion;
  Usuario? _usuario;
  bool _comprobando = true;
  bool _entrando = false;
  bool _externoEnCurso = false;
  bool _externoFallido = false;

  Usuario? get usuario => _usuario;
  bool get activa => _usuario != null;

  /// `true` hasta que termina `restaurar()`.
  bool get comprobando => _comprobando;

  /// `true` si el último intento con un proveedor externo ha fallado.
  bool get externoFallido => _externoFallido;

  /// Recupera la sesión guardada, si existe. Se llama una vez al arrancar.
  Future<void> restaurar() async {
    try {
      _usuario = await _cuentas.restaurar();
    } catch (e) {
      debugPrint('No se ha podido restaurar la sesión: $e');
    } finally {
      _comprobando = false;
      notifyListeners();
    }
  }

  Future<void> entrar({
    required String correo,
    required String contrasena,
  }) => _abrirSesion(
    () => _cuentas.entrar(correo: correo, contrasena: contrasena),
  );

  Future<void> crearCuenta({
    required String nombre,
    required String correo,
    required String contrasena,
  }) => _abrirSesion(
    () => _cuentas.crearCuenta(
      nombre: nombre,
      correo: correo,
      contrasena: contrasena,
    ),
  );

  Future<void> _abrirSesion(Future<Usuario> Function() accion) async {
    _entrando = true;
    _externoEnCurso = false;
    _externoFallido = false;
    try {
      _usuario = await accion();
    } finally {
      _entrando = false;
    }
    notifyListeners();
  }

  /// Abre el navegador. El resultado llega más tarde, o no llega nunca.
  Future<void> entrarCon(ProveedorExterno proveedor) async {
    _externoFallido = false;
    _externoEnCurso = true;
    notifyListeners();
    try {
      await _cuentas.abrirAccesoExterno(proveedor);
    } catch (e) {
      _alFallar(e);
    }
  }

  Future<void> _alIniciarSesion() async {
    // Con contraseña, de cargar el usuario ya se encarga _abrirSesion.
    if (_entrando) return;
    try {
      _usuario = await _cuentas.restaurar();
      if (_usuario == null) throw StateError('La cuenta no tiene perfil');
      _externoEnCurso = false;
      notifyListeners();
    } catch (e) {
      await cerrarSesion(); // no dejamos la sesión a medias
      _alFallar(e);
    }
  }

  void _alFallar(Object error) {
    debugPrint('Aviso de la sesión: $error');
    if (!_externoEnCurso) return;
    _externoEnCurso = false;
    _externoFallido = true;
    notifyListeners();
  }

  Future<void> cambiarFoto(Uint8List bytes) async {
    _usuario = await _cuentas.cambiarFoto(bytes);
    notifyListeners();
  }

  Future<void> cerrarSesion() async {
    _usuario = null;
    notifyListeners();
    try {
      await _cuentas.salir();
    } catch (e) {
      debugPrint('No se ha podido avisar al servidor del cierre: $e');
    }
  }

  @override
  void dispose() {
    _suscripcion.cancel();
    super.dispose();
  }
}
```

- **`_alIniciarSesion`** reutilitza `restaurar`: hi ha una sessió en el client i falta carregar el perfil. És quasi la mateixa situació que en arrancar. La diferència és que, si el perfil no es pot carregar, tanca la sessió, com feia l’accés amb contrasenya.
- **`_entrando`** evita treball repetit. Entrar amb contrasenya també emet `signedIn`, i d’eixe cas ja s’ocupa `_abrirSesion`.
- **`_externoEnCurso`** distingix els errors. L’`Stream` també avisa d’altres, per exemple en renovar el token sense connexió, i eixos no s’han de mostrar com una fallada de Google. `_abrirSesion` el posa a `false` perquè entrar amb contrasenya significa que s’ha abandonat l’altre intent.
- **Un avís pot arribar amb una altra sessió oberta.** Si l’usuari abandona Google, entra amb contrasenya i després acaba en el navegador, el client canvia de compte. Per això carreguem l’usuari també en eixe cas: la pantalla ha de mostrar sempre el compte amb què treballa el servidor.
- **No hi ha indicador de càrrega.** Si l’usuari tanca el navegador sense decidir, no arriba cap avís, i un indicador es quedaria girant per sempre. El botó continua disponible per a tornar-ho a intentar.

Quan la sessió canvia, el router torna a executar `redirect` i porta a la destinació de sempre. No cal programar cap navegació.

Si al telèfon li falta memòria, Android pot tancar l’aplicació mentre el navegador està obert. En tornar arranca de zero: la sessió s’inicia igualment, però s’ha perdut la destinació i s’obri el tauler.

## El botó

`lib/ui/acceso/ui/acceso_pantalla.dart` (importa `cuentas_repository.dart` i afig açò al final de la llista)

```dart
              const Divider(height: 32),
              OutlinedButton.icon(
                onPressed: _viewModel.trabajando
                    ? null
                    : () => widget.sesion.entrarCon(ProveedorExterno.google),
                icon: const Icon(Icons.account_circle_outlined),
                label: const Text('Continuar con Google'),
              ),
              if (widget.sesion.externoFallido)
                Padding(
                  padding: const EdgeInsets.only(top: 8),
                  child: Text(
                    'No se ha podido entrar con Google.',
                    style: TextStyle(
                      color: Theme.of(context).colorScheme.error,
                    ),
                  ),
                ),
```

La pantalla s’ha de redibuixar també quan avisa la sessió: canvia `listenable: _viewModel` per `listenable: Listenable.merge([_viewModel, widget.sesion])`.

## Una persona, un compte

I si algú es va registrar amb contrasenya i ara entra amb Google, amb el mateix correu? Si Google dona eixe correu per verificat, Supabase **unix** les dos maneres d’entrar en un sol compte: mateix identificador, mateixos objectes i mateixa foto. Ho veuràs en **Authentication → Users**.

Al revés no ocorre: qui va entrar primer amb Google i intenta crear un compte amb eixe correu veurà «Ya existe una cuenta con ese correo», i haurà de continuar entrant amb Google.

:::caution[Una altra raó per a confirmar el correu]
Amb la confirmació desactivada, algú podria registrar-se amb el *teu* correu i una contrasenya seua, i esperar que entrares amb Google per a compartir el teu compte. En classe no importa perquè les dades són inventades. En una aplicació publicada, la confirmació ha d’estar activada.
:::

## I amb un altre proveïdor?

El recorregut és el mateix. Amb GitHub, per exemple, el codi només canvia en `OAuthProvider.github`, i el registre és més curt:

| | Google | GitHub |
| --- | --- | --- |
| On es registra | Google Auth Platform, en Google Cloud | [Settings → Developer settings](https://github.com/settings/developers) |
| Què es crea | Un client OAuth de tipus aplicació web | Una OAuth App |
| Configuració addicional | Nom, públic i permisos | Cap |
| Adreça de tornada | La Callback URL de Supabase | La Callback URL de Supabase |

Google oferix a més un accés natiu, sense obrir el navegador, amb el paquet `google_sign_in`. És més còmode per a l’usuari, però exigix registrar l’empremta amb què se signa l’aplicació i només servix per a Google.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Prémer **He encontrado algo** sense sessió i després **Continuar con Google** | S’obri el navegador amb el selector de comptes de Google o, si no n’hi ha cap d’iniciat, amb la pàgina per a entrar. |
| Triar un compte, o entrar-hi, i prémer **Cancel·lar** en la pàgina de permís | Torna a l’aplicació amb «No se ha podido entrar con Google.» |
| Prémer el botó i tornar a l’aplicació sense fer res | No hi ha cap avís, i el botó funciona de nou. |
| Prémer el botó i donar permís | Torna a l’aplicació, amb la sessió iniciada i el formulari obert. |
| Obrir **Perfil** | El teu nom de Google i una fila nova en `perfiles`, si és la primera vegada que uses eixe correu. |
| Tancar la sessió i tornar a entrar amb Google | Mostra una altra vegada el selector i entra sense demanar la contrasenya: el navegador conserva la sessió de Google. |
| Tancar l’aplicació i obrir-la | La sessió continua iniciada, com amb la contrasenya. |
| Entrar amb correu i contrasenya | Funciona com abans. |

Google mostrarà l’adreça del teu projecte de Supabase, i no el nom de l’aplicació. Per a mostrar el nom cal verificar la marca, i en classe no fa falta.

Una vegada donat el permís, Google no sol tornar a preguntar. Per a repetir les primeres proves, retira’l en [les connexions del teu compte de Google](https://myaccount.google.com/connections).

## Activitat: un segon proveïdor

Afig un altre proveïdor dels que oferix Supabase, per exemple GitHub.

1. Registra’l i activa’l en el panell.
2. Afig el seu valor a `ProveedorExterno`. L’analitzador et dirà quin `switch` cal completar.
3. Afig el botó i fes que el missatge d’error diga quin proveïdor ha fallat.

| Acció | Resultat esperat |
| --- | --- |
| Entrar amb cada proveïdor | Els dos obrin la seua pàgina i tornen a l’aplicació. |
| Entrar amb els dos usant el mateix correu | En **Authentication → Users** hi ha un sol compte amb dos proveïdors. |

Quants fitxers de `ui/` i de `domain/` has hagut de canviar? N’hi ha algun que mencione Supabase?

Continua amb [Errors habituals i comprovacions](../comprobaciones/).
