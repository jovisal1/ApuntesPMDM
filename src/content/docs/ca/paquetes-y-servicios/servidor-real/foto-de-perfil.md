---
title: "La foto de perfil"
sidebar:
  order: 8
---

Una foto no es guarda en una taula. Els fitxers van a **Storage** i la taula només anota **on** està cada un. En esta pàgina, cada compte podrà triar una imatge de la seua galeria i posar-la en el seu perfil.

![Canviar la foto en quatre passos: image_picker torna la imatge reduïda; es puja a Storage en la carpeta del compte amb un nom nou; s’anota la ruta en la taula perfiles; i per últim s’esborra la foto anterior. Si falla la pujada o l’anotació, el perfil continua mostrant la foto anterior.](../../../../../assets/paquetes-y-servicios/foto-ca.svg)

## Un bucket i els seus permisos

Storage organitza els fitxers en **buckets**, contenidors pareguts a una unitat de disc. Dins, cada fitxer té una ruta:

```text
avatares/                                      ← bucket
  7c9e6679-…/1768471200000.jpg                 ← carpeta d’Ana
  2f1b0c44-…/1768474800000.jpg                 ← carpeta de Pau
```

La carpeta porta l’identificador del compte. Així la política pot comparar el nom de la carpeta amb `auth.uid()`:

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

- **`public: true`** permet **veure** qualsevol fitxer del bucket només amb conéixer la seua adreça. Pujar i esborrar continua depenent de les polítiques. Servix per a una foto que ja es mostra a tot el món; un document privat aniria en un bucket privat.
- **`file_size_limit`** i **`allowed_mime_types`** fan que el servidor rebutge fitxers enormes o d’un altre tipus.
- **`storage.foldername(name)`** separa les carpetes de la ruta; `[1]` és la primera, perquè en PostgreSQL les llistes comencen en 1.
- Per a esborrar un fitxer, Storage exigix permís de `select` a més del de `delete`.

## Triar la imatge

:::note[Diversos fitxers alhora]
Comencem per la pantalla, que usa coses que encara no existixen. L’aplicació tornarà a compilar en acabar [Del fitxer al perfil](#del-fitxer-al-perfil).
:::

```bash
flutter pub add image_picker
```

En Android, `image_picker` obri un selector del sistema, que en les versions recents és el selector de fotos. L’aplicació rep **només** la imatge triada, així que no cal demanar permís per a accedir a la galeria. Tampoc cal canviar el manifest.

El selector és interfície, com un selector de data, així que l’obri la pantalla. El ViewModel rep els **bytes** de la imatge:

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

- **`maxWidth`, `maxHeight` i `imageQuality`** reduïxen la imatge **abans** de pujar-la. Una foto de càmera pot ocupar diversos megues, i per a un cercle de 96 punts n’hi ha prou amb unes desenes de kilobytes.
- **`imagen == null`** significa que l’usuari ha cancel·lat. No és un error i no s’avisa de res.
- **Amb poca memòria**, Android pot tancar l’aplicació mentre el selector està obert, i l’elecció es perd. `image_picker` permet recuperar-la en tornar amb `retrieveLostData()`; ací, l’usuari hauria de triar-la una altra vegada.
- **`foregroundImage`** es dibuixa damunt de `child`. Si no hi ha foto o no es pot carregar, es veu la icona.

:::tip[Imatges en l’emulador]
Un emulador nou no té fotos. Arrossega una imatge des de l’ordinador fins a la seua finestra, o descarrega-la amb el seu navegador.
:::

## Pujar el fitxer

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

- **Un nom nou cada vegada.** Si la foto conservara sempre la mateixa adreça, els telèfons continuarien mostrant l’antiga, perquè guarden una còpia de les imatges que descarreguen. En canviar el nom, canvia l’adreça.
- **`contentType`** diu quin tipus d’imatge és. En reduir-la, `image_picker` la convertix en JPEG o, si té transparències, en PNG. Mirem els primers bytes perquè el nom del fitxer pot conservar l’extensió original.
- **`uploadBinary`** puja bytes; `upload` puja un `File`.
- **`getPublicUrl`** no fa cap petició: compon l’adreça a partir de la ruta.

`lib/data/services/supabase_config.dart` (afig al final)

```dart
/// Subir una imagen puede tardar más que una consulta.
const tiempoLimiteSubida = Duration(seconds: 30);
```

## Del fitxer al perfil

En la taula guardem la **ruta**, no l’adreça completa. Si el projecte canviara de servidor, les rutes continuarien sent vàlides.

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

En `CuentasSupabaseService.leerPerfil`, demana també la columna nova: `.select('id, nombre, foto_ruta')`.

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

`lib/domain/repositories/cuentas_repository.dart` (afig este mètode i `import 'dart:typed_data';`)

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

L’**ordre** de `cambiarFoto` està pensat perquè cap fallada deixe el perfil trencat:

| Si falla… | Què queda |
| --- | --- |
| La pujada | El perfil, amb la foto anterior. |
| L’anotació en la taula | El perfil, amb la foto anterior, i un fitxer que ningú usa. |
| L’esborrament de l’anterior | El perfil, amb la foto nova, i un fitxer que ningú usa. |

Un fitxer de més només ocupa espai. En canvi, si esborràrem primer la foto anterior i fallara la pujada, el perfil apuntaria a un fitxer que ja no existix.

Falta que la sessió, que és qui guarda l’usuari, oferisca l’acció:

`lib/ui/core/view_models/sesion_viewmodel.dart` (afig este mètode)

```dart
  Future<void> cambiarFoto(Uint8List bytes) async {
    _usuario = await _cuentas.cambiarFoto(bytes);
    notifyListeners();
  }
```

`lib/main.dart` (fragment; afig la importació de `FotosSupabaseService`)

```dart
  final sesion = SesionViewModel(
    CuentasSupabaseRepository(
      CuentasSupabaseService(cliente),
      FotosSupabaseService(cliente),
    ),
  );
```

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Prémer **Cambiar la foto** i cancel·lar | No passa res. |
| Triar una imatge | «Subiendo…» i després la foto. En **Storage → avatares** hi ha una carpeta amb l’identificador del compte. |
| Canviar-la per una altra | Es veu la nova, i en la carpeta queda un sol fitxer. |
| Tancar l’aplicació i tornar a obrir-la | La foto continua ahí. |
| Triar una imatge en mode avió | «No se ha podido subir la foto». Es manté l’anterior. |
| Canviar temporalment `'$cuentaId/$momento…'` per `'otra/$momento…'` | «No se ha podido subir la foto»; en la consola, una `StorageException`. Desfés el canvi. |

:::note[Fotos de persones]
Una foto és una dada personal, i les d’este bucket són públiques. En classe, usa dibuixos o imatges sense persones.
:::

## Activitat: la foto en el tauler

Mostra la foto de l’autor al costat de cada objecte.

1. Demana `foto_ruta` en la relació: `autor:perfiles(nombre, foto_ruta)`.
2. Afig `autorFotoRuta` al DTO i `autorFotoUrl` a `Objeto`. Qui ha de convertir la ruta en adreça: el DTO, el repositori o la pantalla?
3. Dibuixa un `CircleAvatar` en `leading`, amb la inicial de l’autor quan no hi haja foto.

| Acció | Resultat esperat |
| --- | --- |
| Obrir el tauler sense sessió | Els objectes d’Ana mostren la seua foto; els de consergeria, la inicial C. |
| Ana canvia la seua foto i Pau llisca el tauler | Pau veu la foto nova. |

Continua amb [Errors habituals i comprovacions](../comprobaciones/).
