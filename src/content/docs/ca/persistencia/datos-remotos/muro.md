---
title: "El mur de la classe"
sidebar:
  order: 5
---

El servici ja sap llegir i crear publicacions. Ara completem les capes de dalt, igual que amb la base de dades: un contracte i el seu repositori, un ViewModel amb els estats de càrrega i la pestanya Muro. Al final, afegirem a Mis memes el botó per a publicar.

## El contracte i el repositori remot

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

El contracte no menciona HTTP ni JSON. Si demà el mur vinguera d’un altre servici, només canviaria la implementació.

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

- **`_aModelo`** convertix el DTO en model i, de pas, la data de text en `DateTime`. Si la data no té un format vàlid, `DateTime.parse` llança una `FormatException`, que també acaba en l’estat d’error.
- **L’orde el decidix el repositori.** La pantalla rep la llista ja ordenada, com rebia les plantilles ordenades de SQLite.
- **La data la posa el repositori**, no la pantalla: l’usuari no l’escriu.

## El ViewModel del mur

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

És el mateix esquema que el llistat de plantilles de [Recàrrega i temps límit](../../datos-asincronos/recarga-y-tiempo-limite/), amb una diferència: no porta `.timeout`, perquè el límit ja està en el servici.

## La pestanya Muro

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

- **Els quatre estats**: un indicador mentre arriben, un missatge si el mur està buit, el component `EstadoError` amb **Reintentar** i la llista de targetes.
- **`MemeVista`** dibuixa cada publicació amb la imatge i els textos que venen del servidor. És el mateix component que usen l’editor i Mis memes.
- **`RefreshIndicator`**: el mur canvia quan publica qualsevol company, així que lliscar cap avall per a veure l’últim és el natural. Com que la barra inferior conserva la pestanya, el mur no es torna a carregar sol en canviar de pestanya.

## Publicar des de Mis memes

Publicar és una acció sobre un mem de la col·lecció, així que l’afegim a `ColeccionViewModel`. El ViewModel rep també el repositori del mur:

`lib/ui/core/view_models/coleccion_viewmodel.dart` (fragments; afig `import '../../../domain/repositories/muro_repository.dart';`)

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

- **`_publicando` guarda l’identificador del mem** que s’està enviant, no un `bool`: així només es desactiva el botó d’eixe mem i la pantalla sap en quina targeta mostrar l’indicador.
- **Si ja hi ha una publicació en curs**, no se’n llança una altra. Prémer diverses vegades no crea publicacions repetides.
- **Si publicar falla, la col·lecció no canvia.** El mem continua guardat en el telèfon i es pot tornar a intentar.

En `MisMemesPantalla`, afig el mètode que publica i substituïx el `trailing` de cada targeta per una fila amb els dos botons:

`lib/ui/mis_memes/ui/mis_memes_pantalla.dart` (fragments)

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

`mainAxisSize: MainAxisSize.min` fa que la fila ocupe només l’amplària dels seus dos botons; sense això, intentaria ocupar tota l’amplària del `ListTile`.

## Connectar el mur

`lib/main.dart` (fragment; afig les importacions de `MuroRemoteRepository` i `MuroRemoteService`)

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

En `app_router.dart`, afig el paràmetre `required MuroRepository muro` a `crearRouter`, amb la seua importació, i passa’l a la pestanya Muro, que ja no és `const`:

```dart
builder: (context, state) => MuroPantalla(repository: muro),
```

El `main.dart` complet queda així:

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

Arranca json-server, torna a executar l’aplicació i obri el Muro: després de l’indicador apareixeran els mems de Pau i d’Ana, el més recent primer.

Continua amb [Errors habituals i comprovacions](../comprobaciones/).
