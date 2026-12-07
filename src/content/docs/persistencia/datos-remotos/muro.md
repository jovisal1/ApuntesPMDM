---
title: "El muro de la clase"
sidebar:
  order: 5
---

El servicio ya sabe leer y crear publicaciones. Ahora completamos las capas de arriba, igual que con la base de datos: un contrato y su repositorio, un ViewModel con los estados de carga y la pestaña Muro. Al final, añadiremos a Mis memes el botón para publicar.

## El contrato y el repositorio remoto

`lib/domain/repositories/muro_repository.dart`

```dart
import '../models/publicacion.dart';

abstract class MuroRepository {
  /// Publicaciones del muro, de la más reciente a la más antigua.
  Future<List<Publicacion>> obtenerPublicaciones();

  /// Publica un meme y devuelve la publicación creada.
  Future<Publicacion> publicar({
    required String autor,
    required String imagenUrl,
    required String textoSuperior,
    required String textoInferior,
  });
}
```

El contrato no menciona HTTP ni JSON. Si mañana el muro viniera de otro servicio, solo cambiaría la implementación.

`lib/data/repositories/muro_remote_repository.dart`

```dart
import '../../domain/models/publicacion.dart';
import '../../domain/repositories/muro_repository.dart';
import '../models/publicacion_dto.dart';
import '../services/muro_remote_service.dart';

class MuroRemoteRepository implements MuroRepository {
  const MuroRemoteRepository(this._servicio);

  final MuroRemoteService _servicio;

  @override
  Future<List<Publicacion>> obtenerPublicaciones() async {
    final dtos = await _servicio.leerPublicaciones();
    return dtos.map(_aModelo).toList()
      ..sort((a, b) => b.fecha.compareTo(a.fecha));
  }

  @override
  Future<Publicacion> publicar({
    required String autor,
    required String imagenUrl,
    required String textoSuperior,
    required String textoInferior,
  }) async {
    final creada = await _servicio.crearPublicacion(
      NuevaPublicacionDto(
        autor: autor,
        imagenUrl: imagenUrl,
        textoSuperior: textoSuperior,
        textoInferior: textoInferior,
        fecha: DateTime.now().toIso8601String(),
      ),
    );
    return _aModelo(creada);
  }

  Publicacion _aModelo(PublicacionDto dto) => Publicacion(
    id: dto.id,
    autor: dto.autor,
    imagenUrl: dto.imagenUrl,
    textoSuperior: dto.textoSuperior,
    textoInferior: dto.textoInferior,
    fecha: DateTime.parse(dto.fecha),
  );
}
```

- **`_aModelo`** convierte el DTO en modelo y, de paso, la fecha de texto en `DateTime`. Si la fecha no tiene un formato válido, `DateTime.parse` lanza una `FormatException`, que también acaba en el estado de error.
- **El orden lo decide el repositorio.** La pantalla recibe la lista ya ordenada, como recibía las plantillas ordenadas de SQLite.
- **La fecha la pone el repositorio**, no la pantalla: el usuario no la escribe.

## El ViewModel del muro

`lib/ui/muro/view_models/muro_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/publicacion.dart';
import '../../../domain/repositories/muro_repository.dart';
import '../../core/estado_carga.dart';

class MuroViewModel extends ChangeNotifier {
  MuroViewModel(this._repository);

  final MuroRepository _repository;

  EstadoCarga _estado = EstadoCarga.cargando;
  List<Publicacion> _publicaciones = const [];
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  List<Publicacion> get publicaciones => _publicaciones;

  /// Primera carga y Reintentar: muestra el estado de carga.
  Future<void> cargar() => _obtener(mostrarCarga: true);

  /// Recarga: conserva el muro visible. Devuelve `false` si ha fallado.
  Future<bool> recargar() => _obtener(mostrarCarga: false);

  Future<bool> _obtener({required bool mostrarCarga}) async {
    var correcto = true;
    if (mostrarCarga) {
      _estado = EstadoCarga.cargando;
      notifyListeners();
    }
    try {
      _publicaciones = await _repository.obtenerPublicaciones();
      _estado = _publicaciones.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (e) {
      debugPrint('No se ha podido cargar el muro: $e');
      correcto = false;
      if (mostrarCarga || _publicaciones.isEmpty) _estado = EstadoCarga.error;
    }
    if (!_desechado) notifyListeners();
    return correcto;
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

Es el mismo esquema que el listado de plantillas de [Recarga y tiempo límite](../../datos-asincronos/recarga-y-tiempo-limite/), con una diferencia: no lleva `.timeout`, porque el límite ya está en el servicio.

## La pestaña Muro

`lib/ui/muro/ui/muro_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/repositories/muro_repository.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../../core/ui/meme_vista.dart';
import '../view_models/muro_viewmodel.dart';

class MuroPantalla extends StatefulWidget {
  const MuroPantalla({super.key, required this.repository});

  final MuroRepository repository;

  @override
  State<MuroPantalla> createState() => _MuroPantallaState();
}

class _MuroPantallaState extends State<MuroPantalla> {
  late final MuroViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = MuroViewModel(widget.repository)..cargar();
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  Future<void> _recargar() async {
    final correcto = await _viewModel.recargar();
    if (!correcto && mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('No se ha podido actualizar el muro')),
      );
    }
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Muro de la clase')),
    body: ListenableBuilder(
      listenable: _viewModel,
      builder: (context, _) => switch (_viewModel.estado) {
        EstadoCarga.cargando => const Center(
          child: CircularProgressIndicator(),
        ),
        EstadoCarga.vacio => const EstadoVacio(
          icono: Icons.public_off,
          mensaje: 'El muro está vacío. ¡Publica el primer meme!',
        ),
        EstadoCarga.error => EstadoError(
          mensaje: 'No se ha podido cargar el muro.',
          onReintentar: _viewModel.cargar,
        ),
        EstadoCarga.datos => RefreshIndicator(
          onRefresh: _recargar,
          child: ListView(
            padding: const EdgeInsets.all(16),
            children: [
              for (final publicacion in _viewModel.publicaciones)
                Card(
                  clipBehavior: Clip.antiAlias,
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.stretch,
                    children: [
                      MemeVista(
                        imagenUrl: publicacion.imagenUrl,
                        textoSuperior: publicacion.textoSuperior,
                        textoInferior: publicacion.textoInferior,
                      ),
                      ListTile(
                        leading: const Icon(Icons.person_outline),
                        title: Text('@${publicacion.autor}'),
                        subtitle: Text(
                          '${publicacion.fecha.day}/${publicacion.fecha.month}/'
                          '${publicacion.fecha.year}',
                        ),
                      ),
                    ],
                  ),
                ),
            ],
          ),
        ),
      },
    ),
  );
}
```

- **Los cuatro estados**: un indicador mientras llegan, un mensaje si el muro está vacío, el componente `EstadoError` con **Reintentar** y la lista de tarjetas.
- **`MemeVista`** dibuja cada publicación con la imagen y los textos que vienen del servidor. Es el mismo componente que usan el editor y Mis memes.
- **`RefreshIndicator`**: el muro cambia cuando publica cualquier compañero, así que deslizar hacia abajo para ver lo último es lo natural. Como la barra inferior conserva la pestaña, el muro no se vuelve a cargar solo al cambiar de pestaña.

## Publicar desde Mis memes

Publicar es una acción sobre un meme de la colección, así que la añadimos a `ColeccionViewModel`. El ViewModel recibe también el repositorio del muro:

`lib/ui/core/view_models/coleccion_viewmodel.dart` (fragmentos; añade `import '../../../domain/repositories/muro_repository.dart';`)

```dart
  ColeccionViewModel(this._repository, this._muro);

  final MemesRepository _repository;
  final MuroRepository _muro;

  // ... _usuarioId, _estado, _memes y _guardando como antes
  String? _publicando;

  /// `true` mientras se publica ese meme en el muro.
  bool publicando(String memeId) => _publicando == memeId;
```

```dart
  /// Publica el meme en el muro. Devuelve un mensaje para el usuario.
  Future<String> publicar(Meme meme, {required String autor}) async {
    if (_publicando != null) return 'Espera a que termine la publicación';
    _publicando = meme.id;
    notifyListeners();
    try {
      await _muro.publicar(
        autor: autor,
        imagenUrl: meme.plantilla.imagenUrl,
        textoSuperior: meme.textoSuperior,
        textoInferior: meme.textoInferior,
      );
      return 'Publicado en el muro';
    } catch (e) {
      debugPrint('No se ha podido publicar el meme: $e');
      return 'No se ha podido publicar. Inténtalo de nuevo.';
    } finally {
      _publicando = null;
      notifyListeners();
    }
  }
```

- **`_publicando` guarda el identificador del meme** que se está enviando, no un `bool`: así solo se desactiva el botón de ese meme y la pantalla sabe en qué tarjeta mostrar el indicador.
- **Si ya hay una publicación en curso**, no se lanza otra. Pulsar varias veces no crea publicaciones repetidas.
- **Si publicar falla, la colección no cambia.** El meme sigue guardado en el teléfono y se puede volver a intentar.

En `MisMemesPantalla`, añade el método que publica y sustituye el `trailing` de cada tarjeta por una fila con los dos botones:

`lib/ui/mis_memes/ui/mis_memes_pantalla.dart` (fragmentos)

```dart
  Future<void> _publicar(Meme meme) async =>
      _avisar(await _viewModel.publicar(meme, autor: widget.usuario.apodo));
```

```dart
trailing: Row(
  mainAxisSize: MainAxisSize.min,
  children: [
    IconButton(
      tooltip: 'Publicar en el muro',
      onPressed: _viewModel.publicando(meme.id)
          ? null
          : () => _publicar(meme),
      icon: _viewModel.publicando(meme.id)
          ? const SizedBox.square(
              dimension: 18,
              child: CircularProgressIndicator(strokeWidth: 2),
            )
          : const Icon(Icons.public),
    ),
    IconButton(
      tooltip: 'Borrar meme',
      icon: const Icon(Icons.delete_outline),
      onPressed: () => _borrar(meme),
    ),
  ],
),
```

`mainAxisSize: MainAxisSize.min` hace que la fila ocupe solo el ancho de sus dos botones; sin él, intentaría ocupar todo el ancho del `ListTile`.

## Conectar el muro

`lib/main.dart` (fragmento; añade las importaciones de `MuroRemoteRepository` y `MuroRemoteService`)

```dart
  final muro = MuroRemoteRepository(const MuroRemoteService());
  final coleccion = ColeccionViewModel(repository, muro);
  final router = crearRouter(
    repository: repository,
    sesion: sesion,
    ajustes: ajustes,
    tema: tema,
    coleccion: coleccion,
    muro: muro,
  );
```

En `app_router.dart`, añade el parámetro `required MuroRepository muro` a `crearRouter`, con su importación, y pásalo a la pestaña Muro, que ya no es `const`:

```dart
builder: (context, state) => MuroPantalla(repository: muro),
```

El `main.dart` completo queda así:

`lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'data/repositories/ajustes_preferencias_repository.dart';
import 'data/repositories/memes_sqlite_repository.dart';
import 'data/repositories/muro_remote_repository.dart';
import 'data/repositories/sesion_segura_repository.dart';
import 'data/services/base_datos_service.dart';
import 'data/services/memes_sqlite_service.dart';
import 'data/services/muro_remote_service.dart';
import 'data/services/preferencias_service.dart';
import 'data/services/sesion_guardada_service.dart';
import 'ui/core/aplicacion_memelab.dart';
import 'ui/core/app_router.dart';
import 'ui/core/view_models/coleccion_viewmodel.dart';
import 'ui/core/view_models/sesion_viewmodel.dart';
import 'ui/core/view_models/tema_viewmodel.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final repository = MemesSqliteRepository(
    MemesSqliteService(BaseDatosService()),
  );
  final sesion = SesionViewModel(
    SesionSeguraRepository(SesionGuardadaService(), repository),
  );
  final ajustes = AjustesPreferenciasRepository(PreferenciasService());
  final tema = TemaViewModel(ajustes);
  await tema.cargar();
  final muro = MuroRemoteRepository(const MuroRemoteService());
  final coleccion = ColeccionViewModel(repository, muro);
  final router = crearRouter(
    repository: repository,
    sesion: sesion,
    ajustes: ajustes,
    tema: tema,
    coleccion: coleccion,
    muro: muro,
  );
  runApp(AplicacionMemeLab(router: router, tema: tema));
  sesion.restaurar();
}
```

Arranca json-server, vuelve a ejecutar la aplicación y abre el Muro: después del indicador aparecerán los memes de Pau y de Ana, el más reciente primero.

Continúa con [Errores habituales y comprobaciones](../comprobaciones/).
