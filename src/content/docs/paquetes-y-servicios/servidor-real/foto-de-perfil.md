---
title: "La foto de perfil"
sidebar:
  order: 8
---

Una foto no se guarda en una tabla. Los archivos van a **Storage** y la tabla solo anota **dónde** está cada uno. En esta página, cada cuenta podrá elegir una imagen de su galería y ponerla en su perfil.

![Cambiar la foto en cuatro pasos: image_picker devuelve la imagen reducida; se sube a Storage en la carpeta de la cuenta con un nombre nuevo; se anota la ruta en la tabla perfiles; y por último se borra la foto anterior. Si falla la subida o la anotación, el perfil sigue mostrando la foto anterior.](../../../../assets/paquetes-y-servicios/foto-es.svg)

## Un bucket y sus permisos

Storage organiza los archivos en **buckets**, contenedores parecidos a una unidad de disco. Dentro, cada archivo tiene una ruta:

```text
avatares/                                      ← bucket
  7c9e6679-…/1768471200000.jpg                 ← carpeta de Ana
  2f1b0c44-…/1768474800000.jpg                 ← carpeta de Pau
```

La carpeta lleva el identificador de la cuenta. Así la política puede comparar el nombre de la carpeta con `auth.uid()`:

`servidor/5_fotos.sql`

```sql
-- Ruta de la foto dentro del bucket
alter table public.perfiles add column foto_ruta text;

grant update (foto_ruta) on public.perfiles to authenticated;

create policy "Cada cuenta actualiza su perfil"
on public.perfiles for update
to authenticated
using ((select auth.uid()) = id)
with check ((select auth.uid()) = id);

-- Bucket público, con límite de 2 MB y solo imágenes
insert into storage.buckets
  (id, name, public, file_size_limit, allowed_mime_types)
values
  ('avatares', 'avatares', true, 2097152, array['image/jpeg', 'image/png']);

-- Cada cuenta trabaja solo en la carpeta que lleva su identificador
create policy "Cada cuenta sube sus fotos"
on storage.objects for insert
to authenticated
with check (
  bucket_id = 'avatares'
  and (storage.foldername(name))[1] = (select auth.uid()::text)
);

create policy "Cada cuenta ve sus fotos"
on storage.objects for select
to authenticated
using (
  bucket_id = 'avatares'
  and (storage.foldername(name))[1] = (select auth.uid()::text)
);

create policy "Cada cuenta borra sus fotos"
on storage.objects for delete
to authenticated
using (
  bucket_id = 'avatares'
  and (storage.foldername(name))[1] = (select auth.uid()::text)
);
```

- **`public: true`** permite **ver** cualquier archivo del bucket con solo conocer su dirección. Subir y borrar sigue dependiendo de las políticas. Sirve para una foto que ya se muestra a todo el mundo; un documento privado iría en un bucket privado.
- **`file_size_limit`** y **`allowed_mime_types`** hacen que el servidor rechace archivos enormes o de otro tipo.
- **`storage.foldername(name)`** separa las carpetas de la ruta; `[1]` es la primera, porque en PostgreSQL las listas empiezan en 1.
- Para borrar un archivo, Storage exige permiso de `select` además del de `delete`.

## Elegir la imagen

:::note[Varios archivos a la vez]
Empezamos por la pantalla, que usa cosas que todavía no existen. La aplicación volverá a compilar al terminar [Del archivo al perfil](#del-archivo-al-perfil).
:::

```bash
flutter pub add image_picker
```

En Android, `image_picker` abre un selector del sistema, que en las versiones recientes es el selector de fotos. La aplicación recibe **solo** la imagen elegida, así que no hay que pedir permiso para acceder a la galería. Tampoco hay que cambiar el manifiesto.

El selector es interfaz, como un selector de fecha, así que lo abre la pantalla. El ViewModel recibe los **bytes** de la imagen:

`lib/ui/perfil/view_models/perfil_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../core/view_models/sesion_viewmodel.dart';

class PerfilViewModel extends ChangeNotifier {
  PerfilViewModel(this._sesion);

  final SesionViewModel _sesion;
  bool _subiendo = false;
  bool _desechado = false;

  bool get subiendo => _subiendo;

  /// Devuelve `true` si la foto se ha cambiado.
  Future<bool> cambiarFoto(Uint8List bytes) async {
    if (_subiendo) return false;
    _subiendo = true;
    notifyListeners();
    try {
      await _sesion.cambiarFoto(bytes);
      return true;
    } catch (e) {
      debugPrint('No se ha podido cambiar la foto: $e');
      return false;
    } finally {
      _subiendo = false;
      if (!_desechado) notifyListeners();
    }
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

`lib/ui/perfil/ui/perfil_pantalla.dart`

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import '../../core/view_models/sesion_viewmodel.dart';
import '../view_models/perfil_viewmodel.dart';

class PerfilPantalla extends StatefulWidget {
  const PerfilPantalla({super.key, required this.sesion});

  final SesionViewModel sesion;

  @override
  State<PerfilPantalla> createState() => _PerfilPantallaState();
}

class _PerfilPantallaState extends State<PerfilPantalla> {
  late final PerfilViewModel _viewModel;
  final _selector = ImagePicker();

  @override
  void initState() {
    super.initState();
    _viewModel = PerfilViewModel(widget.sesion);
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  Future<void> _elegirFoto() async {
    final Uint8List bytes;
    try {
      final imagen = await _selector.pickImage(
        source: ImageSource.gallery,
        maxWidth: 512,
        maxHeight: 512,
        imageQuality: 80,
      );
      if (imagen == null) return; // el usuario ha cancelado
      bytes = await imagen.readAsBytes();
    } catch (e) {
      debugPrint('No se ha podido leer la imagen: $e');
      _avisar('No se ha podido abrir la imagen');
      return;
    }
    final correcto = await _viewModel.cambiarFoto(bytes);
    _avisar(correcto ? 'Foto actualizada' : 'No se ha podido subir la foto');
  }

  void _avisar(String mensaje) {
    if (!mounted) return;
    ScaffoldMessenger.of(
      context,
    ).showSnackBar(SnackBar(content: Text(mensaje)));
  }

  @override
  Widget build(BuildContext context) => ListenableBuilder(
    listenable: Listenable.merge([_viewModel, widget.sesion]),
    builder: (context, _) {
      final usuario = widget.sesion.usuario;
      if (usuario == null) return const SizedBox.shrink();
      final fotoUrl = usuario.fotoUrl;
      return Scaffold(
        appBar: AppBar(title: const Text('Perfil')),
        body: ListView(
          padding: const EdgeInsets.all(16),
          children: [
            Center(
              child: CircleAvatar(
                radius: 48,
                foregroundImage: fotoUrl == null ? null : NetworkImage(fotoUrl),
                onForegroundImageError: fotoUrl == null
                    ? null
                    : (error, _) => debugPrint('Foto no disponible: $error'),
                child: const Icon(Icons.person_outline, size: 48),
              ),
            ),
            TextButton.icon(
              onPressed: _viewModel.subiendo ? null : _elegirFoto,
              icon: const Icon(Icons.photo_library_outlined),
              label: Text(
                _viewModel.subiendo ? 'Subiendo…' : 'Cambiar la foto',
              ),
            ),
            ListTile(
              title: Text(usuario.nombre),
              subtitle: Text(usuario.correo),
            ),
            const SizedBox(height: 16),
            OutlinedButton.icon(
              onPressed: widget.sesion.cerrarSesion,
              icon: const Icon(Icons.logout),
              label: const Text('Cerrar sesión'),
            ),
          ],
        ),
      );
    },
  );
}
```

- **`maxWidth`, `maxHeight` e `imageQuality`** reducen la imagen **antes** de subirla. Una foto de cámara puede ocupar varios megas, y para un círculo de 96 puntos bastan unas decenas de kilobytes.
- **`imagen == null`** significa que el usuario ha cancelado. No es un error y no se avisa de nada.
- **Con poca memoria**, Android puede cerrar la aplicación mientras el selector está abierto, y la elección se pierde. `image_picker` permite recuperarla al volver con `retrieveLostData()`; aquí, el usuario tendría que elegirla otra vez.
- **`foregroundImage`** se dibuja encima de `child`. Si no hay foto o no se puede cargar, se ve el icono.

:::tip[Imágenes en el emulador]
Un emulador nuevo no tiene fotos. Arrastra una imagen desde el ordenador hasta su ventana, o descárgala con su navegador.
:::

## Subir el archivo

`lib/data/services/fotos_supabase_service.dart`

```dart
import 'dart:typed_data';
import 'package:supabase_flutter/supabase_flutter.dart';
import 'supabase_config.dart';

class FotosSupabaseService {
  const FotosSupabaseService(this._cliente);

  static const _bucket = 'avatares';
  final SupabaseClient _cliente;

  /// Sube la foto a la carpeta de la cuenta y devuelve su ruta.
  Future<String> subir(String cuentaId, Uint8List bytes) async {
    // Los archivos PNG empiezan siempre por los bytes 0x89 y 0x50.
    final esPng = bytes.length > 1 && bytes[0] == 0x89 && bytes[1] == 0x50;
    final momento = DateTime.now().millisecondsSinceEpoch;
    final ruta = '$cuentaId/$momento.${esPng ? 'png' : 'jpg'}';
    await _cliente.storage
        .from(_bucket)
        .uploadBinary(
          ruta,
          bytes,
          fileOptions: FileOptions(
            contentType: esPng ? 'image/png' : 'image/jpeg',
          ),
        )
        .timeout(tiempoLimiteSubida);
    return ruta;
  }

  /// Anota en el perfil cuál es su foto.
  Future<void> guardarRuta(String cuentaId, String ruta) async {
    final filas = await _cliente
        .from('perfiles')
        .update({'foto_ruta': ruta})
        .eq('id', cuentaId)
        .select('id')
        .timeout(tiempoLimite);
    if (filas.isEmpty) throw StateError('Ninguna fila ha cambiado');
  }

  Future<void> borrar(String ruta) =>
      _cliente.storage.from(_bucket).remove([ruta]).timeout(tiempoLimite);

  String urlPublica(String ruta) =>
      _cliente.storage.from(_bucket).getPublicUrl(ruta);
}
```

- **Un nombre nuevo cada vez.** Si la foto conservara siempre la misma dirección, los teléfonos seguirían mostrando la antigua, porque guardan una copia de las imágenes que descargan. Al cambiar el nombre, cambia la dirección.
- **`contentType`** dice qué tipo de imagen es. Al reducirla, `image_picker` la convierte en JPEG o, si tiene transparencias, en PNG. Miramos los primeros bytes porque el nombre del archivo puede conservar la extensión original.
- **`uploadBinary`** sube bytes; `upload` sube un `File`.
- **`getPublicUrl`** no hace ninguna petición: compone la dirección a partir de la ruta.

`lib/data/services/supabase_config.dart` (añade al final)

```dart
/// Subir una imagen puede tardar más que una consulta.
const tiempoLimiteSubida = Duration(seconds: 30);
```

## Del archivo al perfil

En la tabla guardamos la **ruta**, no la dirección completa. Si el proyecto cambiara de servidor, las rutas seguirían siendo válidas.

`lib/data/models/perfil_dto.dart`

```dart
class PerfilDto {
  const PerfilDto({required this.id, required this.nombre, this.fotoRuta});

  final String id;
  final String nombre;

  /// Ruta de la foto dentro del bucket, no una dirección completa.
  final String? fotoRuta;

  factory PerfilDto.fromJson(Map<String, dynamic> json) => PerfilDto(
    id: json['id'] as String,
    nombre: json['nombre'] as String,
    fotoRuta: json['foto_ruta'] as String?,
  );
}
```

En `CuentasSupabaseService.leerPerfil`, pide también la columna nueva: `.select('id, nombre, foto_ruta')`.

`lib/domain/models/usuario.dart`

```dart
class Usuario {
  const Usuario({
    required this.id,
    required this.nombre,
    required this.correo,
    this.fotoUrl,
  });

  final String id;
  final String nombre;
  final String correo;

  /// Dirección de la foto de perfil, o `null` si no tiene.
  final String? fotoUrl;
}
```

`lib/domain/repositories/cuentas_repository.dart` (añade este método y `import 'dart:typed_data';`)

```dart
  /// Sustituye la foto de perfil y devuelve el usuario actualizado.
  Future<Usuario> cambiarFoto(Uint8List bytes);
```

`lib/data/repositories/cuentas_supabase_repository.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../domain/models/usuario.dart';
import '../../domain/repositories/cuentas_repository.dart';
import '../services/cuentas_supabase_service.dart';
import '../services/fotos_supabase_service.dart';

class CuentasSupabaseRepository implements CuentasRepository {
  const CuentasSupabaseRepository(this._servicio, this._fotos);

  final CuentasSupabaseService _servicio;
  final FotosSupabaseService _fotos;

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
  Future<Usuario> cambiarFoto(Uint8List bytes) async {
    final cuenta = _servicio.cuenta;
    if (cuenta == null) throw StateError('No hay ninguna sesión iniciada');
    final anterior = (await _servicio.leerPerfil(cuenta.id))?.fotoRuta;
    final nueva = await _fotos.subir(cuenta.id, bytes);
    await _fotos.guardarRuta(cuenta.id, nueva);
    if (anterior != null) {
      try {
        await _fotos.borrar(anterior);
      } catch (e) {
        // La foto nueva ya está puesta: solo sobra un archivo.
        debugPrint('No se ha podido borrar la foto anterior: $e');
      }
    }
    return _usuarioObligatorio();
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
    final fotoRuta = perfil.fotoRuta;
    return Usuario(
      id: perfil.id,
      nombre: perfil.nombre,
      correo: cuenta.email ?? '',
      fotoUrl: fotoRuta == null ? null : _fotos.urlPublica(fotoRuta),
    );
  }
}
```

El **orden** de `cambiarFoto` está pensado para que ningún fallo deje el perfil roto:

| Si falla… | Qué queda |
| --- | --- |
| La subida | El perfil, con la foto anterior. |
| La anotación en la tabla | El perfil, con la foto anterior, y un archivo que nadie usa. |
| El borrado de la anterior | El perfil, con la foto nueva, y un archivo que nadie usa. |

Un archivo de más solo ocupa espacio. En cambio, si borráramos primero la foto anterior y fallara la subida, el perfil apuntaría a un archivo que ya no existe.

Falta que la sesión, que es quien guarda el usuario, ofrezca la acción:

`lib/ui/core/view_models/sesion_viewmodel.dart` (añade este método)

```dart
  Future<void> cambiarFoto(Uint8List bytes) async {
    _usuario = await _cuentas.cambiarFoto(bytes);
    notifyListeners();
  }
```

`lib/main.dart` (fragmento; añade la importación de `FotosSupabaseService`)

```dart
  final sesion = SesionViewModel(
    CuentasSupabaseRepository(
      CuentasSupabaseService(cliente),
      FotosSupabaseService(cliente),
    ),
  );
```

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Pulsar **Cambiar la foto** y cancelar | No pasa nada. |
| Elegir una imagen | «Subiendo…» y después la foto. En **Storage → avatares** hay una carpeta con el identificador de la cuenta. |
| Cambiarla por otra | Se ve la nueva, y en la carpeta queda un solo archivo. |
| Cerrar la aplicación y volver a abrirla | La foto sigue ahí. |
| Elegir una imagen en modo avión | «No se ha podido subir la foto». Se mantiene la anterior. |
| Cambiar temporalmente `'$cuentaId/$momento…'` por `'otra/$momento…'` | «No se ha podido subir la foto»; en la consola, una `StorageException`. Deshaz el cambio. |

:::note[Fotos de personas]
Una foto es un dato personal, y las de este bucket son públicas. En clase, usa dibujos o imágenes sin personas.
:::

## Actividad: la foto en el tablón

Muestra la foto del autor junto a cada objeto.

1. Pide `foto_ruta` en la relación: `autor:perfiles(nombre, foto_ruta)`.
2. Añade `autorFotoRuta` al DTO y `autorFotoUrl` a `Objeto`. ¿Quién debe convertir la ruta en dirección: el DTO, el repositorio o la pantalla?
3. Dibuja un `CircleAvatar` en `leading`, con la inicial del autor cuando no haya foto.

| Acción | Resultado esperado |
| --- | --- |
| Abrir el tablón sin sesión | Los objetos de Ana muestran su foto; los de conserjería, la inicial C. |
| Ana cambia su foto y Pau desliza el tablón | Pau ve la foto nueva. |

Continúa con [Errores habituales y comprobaciones](../comprobaciones/).
