---
title: "Acceso social"
sidebar:
  order: 9
---

Crear otra cuenta con otra contraseña da pereza, y muchas personas abandonan ahí. El **acceso social** permite entrar con una cuenta que ya se tiene en otro servicio, como Google, GitHub o Apple. En esta página añadiremos el botón **Continuar con Google**.

## Quién comprueba qué

Nuestra aplicación nunca ve la contraseña de Google. Usa **OAuth**, un protocolo que permite a un servicio confirmar la identidad de alguien ante otro. Funciona así: Google comprueba quién eres y se lo confirma a Supabase, y Supabase te da una sesión como las demás.

![Recorrido del acceso social en cinco pasos: la aplicación abre el navegador; el usuario entra en Google y da permiso; Google se lo confirma a Supabase; Supabase abre el enlace objetosperdidos://acceso, que devuelve el control a la aplicación con un código; y supabase_flutter cambia el código por una sesión y avisa con el evento signedIn.](../../../../assets/paquetes-y-servicios/acceso-social-es.svg)

Hay dos direcciones de vuelta y es fácil confundirlas:

| Dirección | Quién la usa | Dónde se escribe |
| --- | --- | --- |
| `https://TU_PROYECTO.supabase.co/auth/v1/callback` | Google, para volver a Supabase | En Google |
| `objetosperdidos://acceso` | Supabase, para volver a la aplicación | En Supabase, en el manifiesto y en el código |

## Registrar la aplicación en Google

Google necesita saber qué aplicación le pide que identifique a alguien. Es gratuito y no hace falta una tarjeta.

1. En Supabase, abre **Authentication → Sign In / Providers → Google** y copia la **Callback URL**. Deja la página abierta.
2. Entra en [Google Cloud Console](https://console.cloud.google.com/) con tu cuenta personal y crea un proyecto, por ejemplo `objetos-perdidos`. Google puede pedirte que actives antes la verificación en dos pasos de tu cuenta.
3. Abre **Google Auth Platform** y completa la configuración inicial: el nombre de la aplicación, un correo de contacto y, en **Audience**, el tipo **External**, para que pueda entrar cualquier cuenta de Google. No elijas **Personal**: solo podrías entrar tú y no se puede cambiar después.
4. En **Data Access**, comprueba que están los permisos `openid`, `userinfo.email` y `userinfo.profile`, y añade los que falten. No pidas ninguno más.
5. En **Clients**, crea un cliente de tipo **Web application**. En **Authorized redirect URIs**, pega la Callback URL de Supabase.
6. Copia el **Client ID** y el **Client secret** en ese momento: Google no vuelve a enseñar el secreto completo. Si lo pierdes, crea otro en el mismo cliente.
7. Vuelve a Supabase, activa Google, pega los dos valores y guarda.
8. En **Authentication → URL Configuration**, añade `objetosperdidos://acceso` a las **Redirect URLs**.

Si en **Audience** el estado es **Testing**, puedes dejarlo así. Como solo pedimos el nombre, el correo y el perfil, no hace falta añadir usuarios de prueba. Con cualquier otro permiso sí haría falta.

El cliente es de tipo «web» aunque nuestra aplicación sea de Android, porque quien habla con Google es el servidor de Supabase.

:::danger[El Client secret no va en la aplicación]
Solo lo necesita Supabase para hablar con Google. No lo escribas en el código, en el README ni en ningún archivo del repositorio.
:::

Supabase solo devuelve el control a las direcciones de la lista del paso 8. Si falta la nuestra, el navegador acabará en la página configurada como **Site URL** y no volverá a la aplicación.

:::note[Cuentas del centro]
El administrador de una cuenta educativa o de empresa puede impedir que se use en aplicaciones externas. Si te aparece un aviso de ese tipo, prueba con una cuenta personal.
:::

## Preparar Android para la vuelta

`objetosperdidos://` es un **esquema propio**: una dirección que no abre una web, sino nuestra aplicación. Para que Android lo sepa, hay que declararlo:

`android/app/src/main/AndroidManifest.xml` (dentro de `<activity>`, junto al `<intent-filter>` que ya existe)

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

- **`intent-filter`** dice qué direcciones abre la aplicación. El esquema se escribe en minúsculas y no puede llevar guiones bajos.
- **`flutter_deeplinking_enabled`** en `false` evita que Flutter entregue también esa dirección a `go_router`, que la confundiría con la ruta `/`: acabarías en el tablón y no en el destino que habías pedido. De recibirla se encarga `supabase_flutter`.

Después de cambiar el manifiesto, detén la aplicación y vuelve a ejecutarla.

## Un nombre para cada proveedor

El disparador que creó los perfiles busca el dato `nombre`, que envía nuestro formulario. Google envía `full_name` y otros proveedores, como GitHub, a veces solo un apodo. Además, el nombre puede faltar o superar los 40 caracteres que admite la tabla. Si el disparador falla, **no se crea la cuenta**, así que lo ampliamos antes de probar:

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

`create or replace` sustituye la función. El disparador no cambia: sigue llamándola por su nombre.

## Un resultado que llega más tarde

Con la contraseña, `entrar` espera la respuesta y devuelve un `Usuario`. Aquí no se puede: la aplicación pasa a segundo plano mientras el usuario está en el navegador, y puede tardar un minuto, cancelar o no volver nunca. Por eso el contrato separa **abrir** el acceso de **enterarse** de que ha terminado. Al ampliar el contrato, la aplicación deja de compilar hasta que lo cumpla el repositorio, al final de este apartado.

`lib/domain/repositories/cuentas_repository.dart` (añade el `enum` y, en el contrato, estos dos miembros)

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

Un **`Stream`** es una fuente que avisa cero, una o muchas veces, a diferencia de un `Future`, que termina una sola vez. Nos suscribimos con `listen` y recibimos cada aviso cuando ocurre.

`lib/data/services/supabase_config.dart` (añade)

```dart
/// Dirección con la que el navegador vuelve a la aplicación.
const urlRetorno = 'objetosperdidos://acceso';
```

`lib/data/services/cuentas_supabase_service.dart` (añade)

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

- **`signInWithOAuth`** solo abre el navegador. Que devuelva `true` significa que se ha abierto, no que el usuario haya entrado.
- **`LaunchMode.externalApplication`** usa el navegador del teléfono, donde quizá ya tenga la sesión de Google iniciada.
- **`'prompt': 'select_account'`** pide a Google que muestre siempre el selector de cuentas. Sin él, podría entrar directamente con la última y no habría forma de cambiar. GitHub también lo admite; con otro proveedor, comprueba en su documentación qué valores acepta.
- **`signedIn`** es el evento que emite el cliente cuando hay una sesión nueva.

`lib/data/repositories/cuentas_supabase_repository.dart` (añade)

```dart
  @override
  Future<void> abrirAccesoExterno(ProveedorExterno proveedor) =>
      _servicio.abrirAccesoExterno(proveedor);

  @override
  Stream<void> get sesionesIniciadas => _servicio.sesionesIniciadas;
```

## La sesión escucha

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

- **`_alIniciarSesion`** reutiliza `restaurar`: hay una sesión en el cliente y falta cargar el perfil. Es casi la misma situación que al arrancar. La diferencia es que, si el perfil no se puede cargar, cierra la sesión, como hacía el acceso con contraseña.
- **`_entrando`** evita trabajo repetido. Entrar con contraseña también emite `signedIn`, y de ese caso ya se ocupa `_abrirSesion`.
- **`_externoEnCurso`** distingue los errores. El `Stream` también avisa de otros, por ejemplo al renovar el token sin conexión, y esos no deben mostrarse como un fallo de Google. `_abrirSesion` lo pone a `false` porque entrar con contraseña significa que se ha abandonado el otro intento.
- **Un aviso puede llegar con otra sesión abierta.** Si el usuario abandona Google, entra con contraseña y después termina en el navegador, el cliente cambia de cuenta. Por eso cargamos el usuario también en ese caso: la pantalla debe mostrar siempre la cuenta con la que trabaja el servidor.
- **No hay indicador de carga.** Si el usuario cierra el navegador sin decidir, no llega ningún aviso, y un indicador se quedaría girando para siempre. El botón sigue disponible para volver a intentarlo.

Cuando la sesión cambia, el router vuelve a ejecutar `redirect` y lleva al destino de siempre. No hay que programar ninguna navegación.

Si al teléfono le falta memoria, Android puede cerrar la aplicación mientras el navegador está abierto. Al volver arranca de cero: la sesión se inicia igualmente, pero se ha perdido el destino y se abre el tablón.

## El botón

`lib/ui/acceso/ui/acceso_pantalla.dart` (importa `cuentas_repository.dart` y añade esto al final de la lista)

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

La pantalla tiene que redibujarse también cuando avisa la sesión: cambia `listenable: _viewModel` por `listenable: Listenable.merge([_viewModel, widget.sesion])`.

## Una persona, una cuenta

¿Y si alguien se registró con contraseña y ahora entra con Google, con el mismo correo? Si Google da ese correo por verificado, Supabase **une** las dos formas de entrar en una sola cuenta: mismo identificador, mismos objetos y misma foto. Lo verás en **Authentication → Users**.

Al revés no ocurre: quien entró primero con Google e intenta crear una cuenta con ese correo verá «Ya existe una cuenta con ese correo», y tendrá que seguir entrando con Google.

:::caution[Otra razón para confirmar el correo]
Con la confirmación desactivada, alguien podría registrarse con *tu* correo y una contraseña suya, y esperar a que entraras con Google para compartir tu cuenta. En clase no importa porque los datos son inventados. En una aplicación publicada, la confirmación debe estar activada.
:::

## ¿Y con otro proveedor?

El recorrido es el mismo. Con GitHub, por ejemplo, el código solo cambia en `OAuthProvider.github`, y el registro es más corto:

| | Google | GitHub |
| --- | --- | --- |
| Dónde se registra | Google Auth Platform, en Google Cloud | [Settings → Developer settings](https://github.com/settings/developers) |
| Qué se crea | Un cliente OAuth de tipo aplicación web | Una OAuth App |
| Configuración adicional | Nombre, público y permisos | Ninguna |
| Dirección de vuelta | La Callback URL de Supabase | La Callback URL de Supabase |

Google ofrece además un acceso nativo, sin abrir el navegador, con el paquete `google_sign_in`. Es más cómodo para el usuario, pero exige registrar la huella con la que se firma la aplicación y solo sirve para Google.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Pulsar **He encontrado algo** sin sesión y después **Continuar con Google** | Se abre el navegador con el selector de cuentas de Google o, si no hay ninguna iniciada, con la página para entrar. |
| Elegir una cuenta, o entrar con ella, y pulsar **Cancelar** en la página de permiso | Vuelve a la aplicación con «No se ha podido entrar con Google.» |
| Pulsar el botón y volver a la aplicación sin hacer nada | No hay ningún aviso, y el botón funciona de nuevo. |
| Pulsar el botón y dar permiso | Vuelve a la aplicación, con la sesión iniciada y el formulario abierto. |
| Abrir **Perfil** | Tu nombre de Google y una fila nueva en `perfiles`, si es la primera vez que usas ese correo. |
| Cerrar sesión y volver a entrar con Google | Muestra otra vez el selector y entra sin pedir la contraseña: el navegador conserva la sesión de Google. |
| Cerrar la aplicación y abrirla | La sesión sigue iniciada, como con la contraseña. |
| Entrar con correo y contraseña | Funciona como antes. |

Google mostrará la dirección de tu proyecto de Supabase, y no el nombre de la aplicación. Para enseñar el nombre hay que verificar la marca, y en clase no hace falta.

Una vez dado el permiso, Google no suele volver a preguntar. Para repetir las primeras pruebas, retíralo en [las conexiones de tu cuenta de Google](https://myaccount.google.com/connections).

## Actividad: un segundo proveedor

Añade otro proveedor de los que ofrece Supabase, por ejemplo GitHub.

1. Regístralo y actívalo en el panel.
2. Añade su valor a `ProveedorExterno`. El analizador te dirá qué `switch` hay que completar.
3. Añade el botón y haz que el mensaje de error nombre al proveedor que ha fallado.

| Acción | Resultado esperado |
| --- | --- |
| Entrar con cada proveedor | Los dos abren su página y vuelven a la aplicación. |
| Entrar con los dos usando el mismo correo | En **Authentication → Users** hay una sola cuenta con dos proveedores. |

¿Cuántos archivos de `ui/` y de `domain/` has tenido que cambiar? ¿Alguno menciona Supabase?

Continúa con [Errores habituales y comprobaciones](../comprobaciones/).
