---
title: "Cuentas y sesión"
sidebar:
  order: 6
---

Hasta ahora, en nuestras aplicaciones bastaba con escribir un nombre y un correo para entrar. Eso es **identificarse**: decir quién eres. **Autenticarse** es demostrarlo, y para eso hace falta un servidor que compruebe algo que solo tú sabes. De eso se encarga **Auth**.

## Qué hace Auth por nosotros

Auth guarda las cuentas en una tabla propia, `auth.users`. De cada contraseña no guarda el texto, sino un *hash*: un resultado que permite comprobarla, pero no recuperarla. Nuestra aplicación la envía por HTTPS y se olvida de ella.

Si es correcta, Auth devuelve una **sesión** con dos textos:

| Token | Para qué sirve | Cuánto dura |
| --- | --- | --- |
| **De acceso** | Acompaña cada petición y dice de qué cuenta es | Poco, una hora por defecto |
| **De refresco** | Pide un token de acceso nuevo cuando el anterior caduca | Hasta que se usa o se cierra la sesión |

Es como la pulsera de un festival: enseñas la entrada una vez y, a partir de ahí, basta con la pulsera. `supabase_flutter` la añade a cada petición y la renueva sin que tengamos que hacer nada.

## Una tabla para los perfiles

`auth.users` es privada y no debe exponerse. Lo que queremos mostrar de cada persona, aquí su nombre, va en una tabla nuestra con el mismo identificador:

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

Un **disparador** (*trigger*) es código que la base de datos ejecuta sola cuando ocurre algo. Este crea el perfil cada vez que se inserta una cuenta. ¿Por qué no lo crea la aplicación después de registrarse? Porque serían dos peticiones, y si fallara la segunda quedaría una cuenta sin perfil. Con el disparador ocurren las dos cosas o ninguna.

- **`security definer`** hace que la función se ejecute con los permisos de quien la creó. Lo necesita porque nadie más puede insertar en `perfiles`. Al tener más permisos, `set search_path = ''` obliga a escribir el esquema de cada tabla (`public.perfiles`) y evita que se cuele otra con el mismo nombre.
- **`raw_user_meta_data`** contiene los datos adicionales que enviemos al registrarnos, como el nombre.
- **`on delete cascade`** borra el perfil si se borra la cuenta.

:::caution[El nombre es público]
La política permite leer los perfiles sin sesión, porque el tablón muestra quién publicó cada objeto. Por eso `perfiles` no tiene el correo. Para practicar, usa nombres y correos inventados.
:::

## Guardar la sesión en un lugar seguro

Por defecto, `supabase_flutter` guarda la sesión en las preferencias, sin cifrar. Un token permite actuar en nombre de alguien, así que, como vimos en [Datos sensibles](../../../persistencia/datos-sensibles/), le corresponde el almacenamiento seguro. El paquete nos deja elegir dónde guardarla si cumplimos su contrato, `LocalStorage`:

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

La creamos nosotros solo una vez, en `main`. A partir de ahí es el paquete quien guarda, lee y borra. `accessToken` captura los fallos de lectura porque se ejecuta antes de `runApp`: una excepción ahí dejaría la aplicación sin arrancar. Recuerda desactivar la copia de seguridad de Android con `android:allowBackup="false"`, como en [Recordar la sesión](../../../persistencia/datos-sensibles/recordar-la-sesion/).

## El servicio de cuentas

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

- **`signInWithPassword`** y **`signUp`** guardan la sesión en el cliente. No tenemos que recoger el token ni pasarlo a las demás peticiones.
- **`data: {'nombre': nombre}`** son los datos adicionales que lee el disparador.
- **`respuesta.session == null`** ocurre si la confirmación del correo sigue activada: la cuenta existe, pero todavía no puede entrar.
- **`AuthException`** llega con un código. `_motivo` lo traduce al dominio, y los códigos que no conocemos acaban en `otro`. El detalle técnico va a la consola.
- **`AuthRetryableFetchException`** es el caso sin conexión. También es una `AuthException`, así que la separamos antes y la dejamos subir: no es un motivo de la cuenta, y el usuario verá «No se ha podido conectar».
- **`maybeSingle()`** espera una fila o ninguna, y devuelve `null` si no hay. `single()` lanzaría una excepción.

Supabase responde lo mismo, `invalid_credentials`, si el correo no existe y si la contraseña está mal. Es a propósito: decir «ese correo no existe» ayudaría a averiguar quién tiene cuenta. Nuestro mensaje tampoco lo distingue.

## El repositorio de cuentas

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

Entrar son dos peticiones: la contraseña y el perfil. Si falla la segunda, `_abrirSesion` cierra la sesión, para que no quede guardada una que el usuario no ha llegado a ver.

`restaurar` distingue tres casos, como en [Recordar la sesión](../../../persistencia/datos-sensibles/recordar-la-sesion/):

| Situación | Resultado |
| --- | --- |
| No hay sesión guardada | `null`: la aplicación arranca sin sesión. |
| La cuenta ya no existe | No hay perfil: se cierra la sesión guardada y devuelve `null`. |
| El servidor no responde | Sube la excepción. `SesionViewModel` arranca sin sesión, pero la guardada se conserva para la próxima vez. |

## Conectar las cuentas

`lib/main.dart` (fragmento; actualiza también las importaciones)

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

Ya puedes borrar `memoria_service.dart` y los dos repositorios en memoria. Tampoco esta vez han cambiado las pantallas.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Crear una cuenta con el nombre «Ana» | Entra directamente. En **Authentication → Users** está la cuenta y en la tabla `perfiles`, su nombre. |
| Cerrar sesión y crear otra cuenta con el mismo correo | «Ya existe una cuenta con ese correo.» |
| Entrar con una contraseña incorrecta | «El correo o la contraseña no son correctos.» |
| Entrar en modo avión | «No se ha podido conectar. Inténtalo de nuevo.» |
| Entrar, cerrar la aplicación y volver a abrirla | La sesión sigue iniciada. |
| Con la aplicación cerrada, borrar la cuenta en **Authentication → Users** y abrirla | Arranca sin sesión, y Perfil pide el acceso. |
| Pulsar **Cerrar sesión** en modo avión | La sesión se cierra en el teléfono, aunque no se pueda avisar al servidor. |

Si el registro devuelve «No se ha podido completar», mira la consola y los registros de **Logs → Auth** en el panel. Supabase rechaza algunos dominios de ejemplo, como `example.com`; usa otro correo inventado.

## Actividad: reacciona a los cambios de sesión

La sesión también puede cerrarse sin que el usuario pulse nada, por ejemplo si el token de refresco deja de ser válido. El cliente avisa a través de un `Stream`:

```dart
cliente.auth.onAuthStateChange.listen(
  (datos) => debugPrint('Sesión: ${datos.event}'),
  onError: (Object e) => debugPrint('Error de sesión: $e'),
);
```

1. Escríbelo temporalmente en `main`, después de obtener `cliente`, y anota qué eventos aparecen al arrancar, al entrar y al cerrar sesión.
2. ¿En qué evento debería `SesionViewModel` poner el usuario a `null`? Describe, sin programarlo, qué añadirías al contrato `CuentasRepository` para que el ViewModel se enterase sin conocer Supabase.

Continúa con [Escribir con permisos](../escribir-con-permisos/).
