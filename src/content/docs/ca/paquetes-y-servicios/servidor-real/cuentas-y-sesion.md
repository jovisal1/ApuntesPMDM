---
title: "Comptes i sessió"
sidebar:
  order: 6
---

Fins ara, en les nostres aplicacions n’hi havia prou d’escriure un nom i un correu per a entrar. Això és **identificar-se**: dir qui eres. **Autenticar-se** és demostrar-ho, i per a això cal un servidor que comprove una cosa que només tu saps. D’això s’encarrega **Auth**.

## Què fa Auth per nosaltres

Auth guarda els comptes en una taula pròpia, `auth.users`. De cada contrasenya no guarda el text, sinó un *hash*: un resultat que permet comprovar-la, però no recuperar-la. La nostra aplicació l’envia per HTTPS i se n’oblida.

Si és correcta, Auth torna una **sessió** amb dos textos:

| Token | Per a què servix | Quant dura |
| --- | --- | --- |
| **D’accés** | Acompanya cada petició i diu de quin compte és | Poc, una hora per defecte |
| **De refresc** | Demana un token d’accés nou quan l’anterior caduca | Fins que s’usa o es tanca la sessió |

És com la polsera d’un festival: ensenyes l’entrada una vegada i, a partir d’ací, n’hi ha prou amb la polsera. `supabase_flutter` l’afig a cada petició i la renova sense que hàgem de fer res.

## Una taula per als perfils

`auth.users` és privada i no s’ha d’exposar. El que volem mostrar de cada persona, ací el seu nom, va en una taula nostra amb el mateix identificador:

`servidor/3_perfiles.sql`

```sql
-- Un perfil por cada cuenta
create table public.perfiles (
  id uuid primary key references auth.users (id) on delete cascade,
  nombre text not null check (char_length(nombre) between 2 and 40)
);

alter table public.perfiles enable row level security;
revoke all on public.perfiles from anon, authenticated;
grant select on public.perfiles to anon, authenticated;

create policy "Cualquiera ve los perfiles"
on public.perfiles for select
to anon, authenticated
using (true);

-- Crea el perfil cuando se registra una cuenta
create function public.crear_perfil()
returns trigger
language plpgsql
security definer set search_path = ''
as $$
begin
  insert into public.perfiles (id, nombre)
  values (new.id, coalesce(new.raw_user_meta_data ->> 'nombre', 'Sin nombre'));
  return new;
end;
$$;

create trigger al_crear_cuenta
after insert on auth.users
for each row execute function public.crear_perfil();
```

Un **disparador** (*trigger*) és codi que la base de dades executa sola quan ocorre alguna cosa. Este crea el perfil cada vegada que s’inserix un compte. Per què no el crea l’aplicació després de registrar-se? Perquè serien dos peticions, i si fallara la segona quedaria un compte sense perfil. Amb el disparador ocorren les dos coses o cap.

- **`security definer`** fa que la funció s’execute amb els permisos de qui la va crear. Ho necessita perquè ningú més pot inserir en `perfiles`. Com que té més permisos, `set search_path = ''` obliga a escriure l’esquema de cada taula (`public.perfiles`) i evita que se’n cole una altra amb el mateix nom.
- **`raw_user_meta_data`** conté les dades addicionals que enviem en registrar-nos, com el nom.
- **`on delete cascade`** esborra el perfil si s’esborra el compte.

:::caution[El nom és públic]
La política permet llegir els perfils sense sessió, perquè el tauler mostra qui va publicar cada objecte. Per això `perfiles` no té el correu. Per a practicar, usa noms i correus inventats.
:::

## Guardar la sessió en un lloc segur

Per defecte, `supabase_flutter` guarda la sessió en les preferències, sense xifrar. Un token permet actuar en nom d’algú, així que, com vam veure en [Dades sensibles](../../../persistencia/datos-sensibles/), li correspon l’emmagatzematge segur. El paquet ens deixa triar on guardar-la si complim el seu contracte, `LocalStorage`:

```bash
flutter pub add flutter_secure_storage
```

`lib/data/services/sesion_segura_storage.dart`

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

/// Guarda la sesión de Supabase en el almacenamiento seguro.
class SesionSeguraStorage extends LocalStorage {
  const SesionSeguraStorage();

  static const _clave = 'sesion_supabase';
  static const _almacen = FlutterSecureStorage();

  @override
  Future<void> initialize() async {}

  @override
  Future<bool> hasAccessToken() async => await accessToken() != null;

  @override
  Future<String?> accessToken() async {
    try {
      return await _almacen.read(key: _clave);
    } catch (e) {
      // Si no se puede leer, arrancamos sin sesión.
      debugPrint('No se ha podido leer la sesión guardada: $e');
      return null;
    }
  }

  @override
  Future<void> persistSession(String persistSessionString) =>
      _almacen.write(key: _clave, value: persistSessionString);

  @override
  Future<void> removePersistedSession() => _almacen.delete(key: _clave);
}
```

Nosaltres la creem només una vegada, en `main`. A partir d’ací és el paquet qui guarda, llig i esborra. `accessToken` captura les fallades de lectura perquè s’executa abans de `runApp`: una excepció ací deixaria l’aplicació sense arrancar. Recorda desactivar la còpia de seguretat d’Android amb `android:allowBackup="false"`, com en [Recordar la sessió](../../../persistencia/datos-sensibles/recordar-la-sesion/).

## El servici de comptes

`lib/data/models/perfil_dto.dart`

```dart
class PerfilDto {
  const PerfilDto({required this.id, required this.nombre});

  final String id;
  final String nombre;

  factory PerfilDto.fromJson(Map<String, dynamic> json) =>
      PerfilDto(id: json['id'] as String, nombre: json['nombre'] as String);
}
```

`lib/data/services/cuentas_supabase_service.dart`

```dart
import 'package:flutter/foundation.dart';
import 'package:supabase_flutter/supabase_flutter.dart';
import '../../domain/repositories/cuentas_repository.dart';
import '../models/perfil_dto.dart';
import 'supabase_config.dart';

class CuentasSupabaseService {
  const CuentasSupabaseService(this._cliente);

  final SupabaseClient _cliente;

  /// Cuenta de la sesión actual, o `null` si no hay ninguna.
  User? get cuenta => _cliente.auth.currentUser;

  Future<void> entrar({
    required String correo,
    required String contrasena,
  }) async {
    try {
      await _cliente.auth
          .signInWithPassword(email: correo, password: contrasena)
          .timeout(tiempoLimite);
    } on AuthRetryableFetchException {
      rethrow; // no hay conexión: no es un rechazo del servidor
    } on AuthException catch (e) {
      throw CuentaException(_motivo(e));
    }
  }

  Future<void> crearCuenta({
    required String nombre,
    required String correo,
    required String contrasena,
  }) async {
    try {
      final respuesta = await _cliente.auth
          .signUp(
            email: correo,
            password: contrasena,
            data: {'nombre': nombre},
          )
          .timeout(tiempoLimite);
      if (respuesta.session == null) {
        throw const CuentaException(MotivoCuenta.confirmacionPendiente);
      }
    } on AuthRetryableFetchException {
      rethrow; // no hay conexión: no es un rechazo del servidor
    } on AuthException catch (e) {
      throw CuentaException(_motivo(e));
    }
  }

  Future<void> salir() => _cliente.auth.signOut().timeout(tiempoLimite);

  /// Perfil de una cuenta, o `null` si ya no existe.
  Future<PerfilDto?> leerPerfil(String id) async {
    final fila = await _cliente
        .from('perfiles')
        .select('id, nombre')
        .eq('id', id)
        .maybeSingle()
        .timeout(tiempoLimite);
    return fila == null ? null : PerfilDto.fromJson(fila);
  }

  /// Anota el detalle técnico y lo traduce a un motivo del dominio.
  MotivoCuenta _motivo(AuthException e) {
    debugPrint('Auth: ${e.code} ${e.message}');
    return switch (e.code) {
      'invalid_credentials' => MotivoCuenta.credenciales,
      'user_already_exists' || 'email_exists' => MotivoCuenta.correoEnUso,
      'weak_password' => MotivoCuenta.contrasenaDebil,
      'email_not_confirmed' => MotivoCuenta.confirmacionPendiente,
      _ => MotivoCuenta.otro,
    };
  }
}
```

- **`signInWithPassword`** i **`signUp`** guarden la sessió en el client. No hem d’arreplegar el token ni passar-lo a les altres peticions.
- **`data: {'nombre': nombre}`** són les dades addicionals que llig el disparador.
- **`respuesta.session == null`** ocorre si la confirmació del correu continua activada: el compte existix, però encara no pot entrar.
- **`AuthException`** arriba amb un codi. `_motivo` el traduïx al domini, i els codis que no coneixem acaben en `otro`. El detall tècnic va a la consola.
- **`AuthRetryableFetchException`** és el cas sense connexió. També és una `AuthException`, així que la separem abans i la deixem pujar: no és un motiu del compte, i l’usuari veurà «No se ha podido conectar».
- **`maybeSingle()`** espera una fila o cap, i torna `null` si no n’hi ha. `single()` llançaria una excepció.

Supabase respon el mateix, `invalid_credentials`, si el correu no existix i si la contrasenya està malament. És a propòsit: dir «eixe correu no existix» ajudaria a esbrinar qui té compte. El nostre missatge tampoc ho distingix.

## El repositori de comptes

`lib/data/repositories/cuentas_supabase_repository.dart`

```dart
import '../../domain/models/usuario.dart';
import '../../domain/repositories/cuentas_repository.dart';
import '../services/cuentas_supabase_service.dart';

class CuentasSupabaseRepository implements CuentasRepository {
  const CuentasSupabaseRepository(this._servicio);

  final CuentasSupabaseService _servicio;

  @override
  Future<Usuario> entrar({
    required String correo,
    required String contrasena,
  }) async {
    await _servicio.entrar(correo: correo, contrasena: contrasena);
    return _abrirSesion();
  }

  @override
  Future<Usuario> crearCuenta({
    required String nombre,
    required String correo,
    required String contrasena,
  }) async {
    await _servicio.crearCuenta(
      nombre: nombre,
      correo: correo,
      contrasena: contrasena,
    );
    return _abrirSesion();
  }

  @override
  Future<Usuario?> restaurar() async {
    if (_servicio.cuenta == null) return null;
    final usuario = await _leerUsuario();
    // La cuenta se ha borrado en el servidor: la sesión ya no sirve.
    if (usuario == null) await _servicio.salir();
    return usuario;
  }

  @override
  Future<void> salir() => _servicio.salir();

  /// Si no se puede leer el perfil, no deja la sesión a medias.
  Future<Usuario> _abrirSesion() async {
    try {
      return await _usuarioObligatorio();
    } catch (_) {
      await _servicio.salir();
      rethrow;
    }
  }

  Future<Usuario> _usuarioObligatorio() async {
    final usuario = await _leerUsuario();
    if (usuario == null) throw const CuentaException(MotivoCuenta.otro);
    return usuario;
  }

  Future<Usuario?> _leerUsuario() async {
    final cuenta = _servicio.cuenta;
    if (cuenta == null) return null;
    final perfil = await _servicio.leerPerfil(cuenta.id);
    if (perfil == null) return null;
    return Usuario(
      id: perfil.id,
      nombre: perfil.nombre,
      correo: cuenta.email ?? '',
    );
  }
}
```

Entrar són dos peticions: la contrasenya i el perfil. Si falla la segona, `_abrirSesion` tanca la sessió, perquè no en quede guardada una que l’usuari no ha arribat a veure.

`restaurar` distingix tres casos, com en [Recordar la sessió](../../../persistencia/datos-sensibles/recordar-la-sesion/):

| Situació | Resultat |
| --- | --- |
| No hi ha sessió guardada | `null`: l’aplicació arranca sense sessió. |
| El compte ja no existix | No hi ha perfil: es tanca la sessió guardada i torna `null`. |
| El servidor no respon | Puja l’excepció. `SesionViewModel` arranca sense sessió, però la guardada es conserva per a la pròxima vegada. |

## Connectar els comptes

`lib/main.dart` (fragment; actualitza també les importacions)

```dart
  await Supabase.initialize(
    url: urlSupabase,
    publishableKey: clavePublicaSupabase,
    authOptions: const FlutterAuthClientOptions(
      localStorage: SesionSeguraStorage(),
    ),
  );
  final cliente = Supabase.instance.client;

  final sesion = SesionViewModel(
    CuentasSupabaseRepository(CuentasSupabaseService(cliente)),
  );
  final objetos = ObjetosViewModel(
    ObjetosSupabaseRepository(ObjetosSupabaseService(cliente)),
  );
```

Ja pots esborrar `memoria_service.dart` i els dos repositoris en memòria. Tampoc esta vegada han canviat les pantalles.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Crear un compte amb el nom «Ana» | Entra directament. En **Authentication → Users** està el compte i en la taula `perfiles`, el seu nom. |
| Tancar la sessió i crear un altre compte amb el mateix correu | «Ya existe una cuenta con ese correo.» |
| Entrar amb una contrasenya incorrecta | «El correo o la contraseña no son correctos.» |
| Entrar en mode avió | «No se ha podido conectar. Inténtalo de nuevo.» |
| Entrar, tancar l’aplicació i tornar a obrir-la | La sessió continua iniciada. |
| Amb l’aplicació tancada, esborrar el compte en **Authentication → Users** i obrir-la | Arranca sense sessió, i Perfil demana l’accés. |
| Prémer **Cerrar sesión** en mode avió | La sessió es tanca en el telèfon, encara que no es puga avisar el servidor. |

Si el registre torna «No se ha podido completar», mira la consola i els registres de **Logs → Auth** en el panell. Supabase rebutja alguns dominis d’exemple, com `example.com`; usa un altre correu inventat.

## Activitat: reacciona als canvis de sessió

La sessió també pot tancar-se sense que l’usuari prema res, per exemple si el token de refresc deixa de ser vàlid. El client avisa a través d’un `Stream`:

```dart
cliente.auth.onAuthStateChange.listen(
  (datos) => debugPrint('Sesión: ${datos.event}'),
  onError: (Object e) => debugPrint('Error de sesión: $e'),
);
```

1. Escriu-ho temporalment en `main`, després d’obtindre `cliente`, i anota quins esdeveniments apareixen en arrancar, en entrar i en tancar la sessió.
2. En quin esdeveniment hauria `SesionViewModel` de posar l’usuari a `null`? Descriu, sense programar-ho, què afegiries al contracte `CuentasRepository` perquè el ViewModel se n’assabentara sense conéixer Supabase.

Continua amb [Escriure amb permisos](../escribir-con-permisos/).
