---
title: "Recarga y tiempo límite"
sidebar:
  order: 6
---

Ya tenemos los componentes para cada estado. En esta página los reunimos en el listado de plantillas y en el editor, y añadimos dos protecciones que necesita cualquier pantalla que espera datos: no esperar indefinidamente y poder actualizar sin perder lo que se ve.

## Tiempo límite y recarga en el ViewModel

Antes de construir la pantalla, añadimos dos capacidades al ViewModel del listado:

- Un **tiempo límite**. Si la petición no responde en 10 segundos, la damos por fallida. Sin límite, una conexión colgada dejaría la pantalla cargando indefinidamente.
- Una **recarga que no vacía la pantalla**. Al deslizar hacia abajo para actualizar, los datos actuales se quedan visibles hasta que llegan los nuevos. Si la recarga falla, también se conservan y solo avisamos al usuario.

`lib/ui/plantillas/view_models/plantillas_viewmodel.dart` (archivo completo)

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/plantilla.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../../core/estado_carga.dart';

class PlantillasViewModel extends ChangeNotifier {
  PlantillasViewModel(this._repository, {String consulta = ''})
    : consulta = consulta.trim();

  final MemesRepository _repository;

  /// Texto de búsqueda recibido en `?q=`. Vacío si no hay filtro.
  final String consulta;

  static const tiempoLimite = Duration(seconds: 10);

  EstadoCarga _estado = EstadoCarga.cargando;
  List<Plantilla> _plantillas = const [];
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  List<Plantilla> get plantillas => _plantillas;

  /// Primera carga: muestra el estado de carga.
  Future<void> cargar() => _obtener(mostrarCarga: true);

  /// Recarga: conserva los datos visibles mientras espera.
  /// Devuelve `false` si ha fallado.
  Future<bool> recargar() => _obtener(mostrarCarga: false);

  Future<bool> _obtener({required bool mostrarCarga}) async {
    var correcto = true;
    if (mostrarCarga) {
      _estado = EstadoCarga.cargando;
      notifyListeners();
    }
    try {
      final todas = await _repository.obtenerPlantillas().timeout(tiempoLimite);
      final buscado = consulta.toLowerCase();
      _plantillas = List.unmodifiable(
        todas.where((p) => p.nombre.toLowerCase().contains(buscado)),
      );
      _estado = _plantillas.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (e) {
      debugPrint('No se han podido cargar las plantillas: $e');
      correcto = false;
      // En una recarga con datos visibles, los conservamos.
      if (mostrarCarga || _plantillas.isEmpty) _estado = EstadoCarga.error;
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

`cargar()` sigue devolviendo `Future<void>`: con `=>`, el `bool` de `_obtener` se descarta.

`timeout` envuelve el `Future`: si no se completa a tiempo, lanza una `TimeoutException`, que el `catch` convierte en el estado `error`. `debugPrint` deja el detalle técnico en la consola para quien desarrolla.

Aquí ponemos el límite en el ViewModel del listado para verlo en un solo sitio. En una aplicación real, todas las cargas necesitan un límite, y lo más cómodo es aplicarlo una sola vez en el servicio, sobre cada petición, en lugar de repetirlo en cada ViewModel. Lo haremos así con los datos remotos.

## La pantalla crea su ViewModel una sola vez

La ruta ya no crea el ViewModel: pasa el **repositorio** y la **consulta**, y la pantalla se encarga de crear su ViewModel en `initState`, cargarlo y liberarlo en `dispose`.

`lib/ui/core/app_router.dart` (cambia el `builder` de `/plantillas`)

```dart
builder: (context, state) => PlantillasPantalla(
  repository: repository,
  consulta: state.uri.queryParameters['q'] ?? '',
),
```

`lib/ui/plantillas/ui/plantillas_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../../core/ui/lista_esqueleto.dart';
import '../view_models/plantillas_viewmodel.dart';

class PlantillasPantalla extends StatefulWidget {
  const PlantillasPantalla({
    super.key,
    required this.repository,
    required this.consulta,
  });

  final MemesRepository repository;
  final String consulta;

  @override
  State<PlantillasPantalla> createState() => _PlantillasPantallaState();
}

class _PlantillasPantallaState extends State<PlantillasPantalla> {
  late PlantillasViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = PlantillasViewModel(
      widget.repository,
      consulta: widget.consulta,
    )..cargar();
  }

  @override
  void didUpdateWidget(PlantillasPantalla anterior) {
    super.didUpdateWidget(anterior);
    if (anterior.consulta != widget.consulta) {
      _viewModel.dispose();
      _viewModel = PlantillasViewModel(
        widget.repository,
        consulta: widget.consulta,
      )..cargar();
    }
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  Map<String, String> get _filtro => {
    if (_viewModel.consulta.isNotEmpty) 'q': _viewModel.consulta,
  };

  Future<void> _recargar() async {
    final correcto = await _viewModel.recargar();
    if (!correcto && mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('No se ha podido actualizar la lista')),
      );
    }
  }

  void _buscar(String texto) {
    final consulta = texto.trim();
    context.goNamed(
      'plantillas',
      queryParameters: {if (consulta.isNotEmpty) 'q': consulta},
    );
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Plantillas')),
    body: Column(
      children: [
        Padding(
          padding: const EdgeInsets.all(16),
          child: TextFormField(
            key: ValueKey(widget.consulta),
            initialValue: widget.consulta,
            decoration: const InputDecoration(
              labelText: 'Buscar plantilla',
              prefixIcon: Icon(Icons.search),
              border: OutlineInputBorder(),
            ),
            textInputAction: TextInputAction.search,
            onFieldSubmitted: _buscar,
          ),
        ),
        Expanded(
          child: ListenableBuilder(
            listenable: _viewModel,
            builder: (context, _) => switch (_viewModel.estado) {
              EstadoCarga.cargando => const ListaEsqueleto(),
              EstadoCarga.vacio => EstadoVacio(
                icono: Icons.search_off,
                mensaje: widget.consulta.isEmpty
                    ? 'Todavía no hay plantillas'
                    : 'Ninguna plantilla coincide con la búsqueda',
              ),
              EstadoCarga.error => EstadoError(
                mensaje: 'No se han podido cargar las plantillas.',
                onReintentar: _viewModel.cargar,
              ),
              EstadoCarga.datos => RefreshIndicator(
                onRefresh: _recargar,
                child: ListView.builder(
                  itemCount: _viewModel.plantillas.length,
                  itemBuilder: (context, index) {
                    final plantilla = _viewModel.plantillas[index];
                    return ListTile(
                      leading: SizedBox.square(
                        dimension: 56,
                        child: Image.network(
                          plantilla.imagenUrl,
                          fit: BoxFit.cover,
                          errorBuilder: (context, error, stackTrace) =>
                              const Icon(Icons.broken_image_outlined),
                        ),
                      ),
                      title: Text(plantilla.nombre),
                      trailing: const Icon(Icons.chevron_right),
                      onTap: () => context.goNamed(
                        'plantilla',
                        pathParameters: {'id': plantilla.id},
                        queryParameters: _filtro,
                      ),
                    );
                  },
                ),
              ),
            },
          ),
        ),
      ],
    ),
  );
}
```

Qué hace cada parte:

- **`initState`** crea el ViewModel y empieza la carga una sola vez. `build` no crea nada: solo dibuja el estado actual.
- **`didUpdateWidget`** se ejecuta cuando el router reconstruye la pantalla con datos nuevos. Si ha cambiado la búsqueda, sustituimos el ViewModel por uno nuevo. Si no, conservamos el actual y no repetimos la petición.
- **`ListenableBuilder`** solo envuelve la parte que depende de la carga. El campo de búsqueda queda fuera, así que no se reconstruye cada vez que cambia el estado.
- **`switch`** devuelve un widget distinto para cada valor de `EstadoCarga`. Como el `enum` tiene cuatro valores y los cuatro están cubiertos, el analizador avisará si algún día añadimos un estado y olvidamos dibujarlo.
- **`RefreshIndicator`** ya lo conoces de [Gestos y actualización](../../../widgets/otros/gestos-y-actualizacion/). Su `onRefresh` necesita un `Future`: muestra su propio indicador hasta que `_recargar()` termina, y la lista sigue visible mientras tanto. Si la recarga falla, un `SnackBar` lo explica y la lista no desaparece.

## El editor sigue el mismo esquema

El editor también pasa a crear su ViewModel. La ruta le pasa el repositorio y el identificador:

`lib/ui/core/app_router.dart` (cambia el `builder` de la ruta `:id`)

```dart
builder: (context, state) => DetallePlantillaPantalla(
  repository: repository,
  id: state.pathParameters['id']!,
),
```

Con este cambio, `app_router.dart` ya no crea ViewModels: quita sus dos importaciones de `plantillas/view_models/`.

`lib/ui/plantillas/ui/detalle_plantilla_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../../core/ui/meme_vista.dart';
import '../view_models/detalle_plantilla_viewmodel.dart';

class DetallePlantillaPantalla extends StatefulWidget {
  const DetallePlantillaPantalla({
    super.key,
    required this.repository,
    required this.id,
  });

  final MemesRepository repository;
  final String id;

  @override
  State<DetallePlantillaPantalla> createState() =>
      _DetallePlantillaPantallaState();
}

class _DetallePlantillaPantallaState extends State<DetallePlantillaPantalla> {
  late DetallePlantillaViewModel _viewModel;
  final _superior = TextEditingController();
  final _inferior = TextEditingController();

  @override
  void initState() {
    super.initState();
    _viewModel = _crearViewModel()..cargar();
  }

  DetallePlantillaViewModel _crearViewModel() =>
      DetallePlantillaViewModel(widget.repository, widget.id);

  @override
  void didUpdateWidget(DetallePlantillaPantalla anterior) {
    super.didUpdateWidget(anterior);
    if (anterior.id != widget.id) {
      _viewModel.dispose();
      _viewModel = _crearViewModel()..cargar();
    }
  }

  @override
  void dispose() {
    _viewModel.dispose();
    _superior.dispose();
    _inferior.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Crear meme')),
    body: ListenableBuilder(
      listenable: Listenable.merge([_viewModel, _superior, _inferior]),
      builder: (context, _) => switch (_viewModel.estado) {
        EstadoCarga.cargando => const Center(
          child: CircularProgressIndicator(),
        ),
        EstadoCarga.vacio => EstadoVacio(
          icono: Icons.search_off,
          mensaje: 'No existe la plantilla ${widget.id}',
        ),
        EstadoCarga.error => EstadoError(
          mensaje: 'No se ha podido cargar la plantilla.',
          onReintentar: _viewModel.cargar,
        ),
        EstadoCarga.datos => ListView(
          padding: const EdgeInsets.all(16),
          children: [
            Text(
              _viewModel.plantilla!.nombre,
              style: Theme.of(context).textTheme.titleLarge,
            ),
            const SizedBox(height: 12),
            MemeVista(
              imagenUrl: _viewModel.plantilla!.imagenUrl,
              textoSuperior: _viewModel.textoMeme(_superior.text),
              textoInferior: _viewModel.textoMeme(_inferior.text),
            ),
            const SizedBox(height: 16),
            TextField(
              controller: _superior,
              maxLength: 60,
              decoration: const InputDecoration(labelText: 'Texto de arriba'),
            ),
            TextField(
              controller: _inferior,
              maxLength: 60,
              decoration: const InputDecoration(labelText: 'Texto de abajo'),
            ),
          ],
        ),
      },
    ),
  );
}
```

- **El ViewModel se crea en un método `_crearViewModel()`** porque lo necesitamos en dos sitios: `initState` y `didUpdateWidget`. Cuando el ViewModel reciba más parámetros, solo habrá que cambiarlo aquí.
- **`Listenable.merge`** une el ViewModel y los dos controladores: la pantalla se redibuja cuando llega la plantilla y con cada letra que se escribe.
- El estado `vacio` muestra el mensaje que ya tenía la pantalla: «No existe la plantilla 99».
- En el estado `datos`, `_viewModel.plantilla!` es seguro: el ViewModel solo pasa a `datos` cuando ha encontrado la plantilla.
- Para un único elemento basta un indicador circular; el esqueleto tiene más sentido en listas.

Continúa con [Acciones que tardan](../acciones-que-tardan/).
