---
title: "Recarga y tiempo límite"
sidebar:
  order: 6
---

Ya tenemos los componentes para cada estado. En esta página los reunimos en las dos pantallas del ejemplo, el listado y el detalle de talleres, y añadimos dos protecciones que necesita cualquier pantalla que espera datos: no esperar indefinidamente y poder actualizar sin perder lo que se ve.

## Tiempo límite y recarga en el ViewModel

Antes de construir la pantalla, añadimos dos capacidades al ViewModel del listado:

- Un **tiempo límite**. Si la petición no responde en 10 segundos, la damos por fallida. Sin límite, una conexión colgada dejaría la pantalla cargando indefinidamente.
- Una **recarga que no vacía la pantalla**. Al deslizar hacia abajo para actualizar, los datos actuales se quedan visibles hasta que llegan los nuevos. Si la recarga falla, también se conservan y solo avisamos al usuario.

`lib/ui/navegacion_avanzada/view_models/talleres_viewmodel.dart` (sustituye `cargar()` por estos métodos)

```dart
  static const tiempoLimite = Duration(seconds: 10);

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
      final todos = await _repository.obtenerTalleres().timeout(tiempoLimite);
      final buscado = consulta.toLowerCase();
      _talleres = List.unmodifiable(
        todos.where((t) => t.titulo.toLowerCase().contains(buscado)),
      );
      _estado = _talleres.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (e) {
      debugPrint('No se han podido cargar los talleres: $e');
      correcto = false;
      // En una recarga con datos visibles, los conservamos.
      if (mostrarCarga || _talleres.isEmpty) _estado = EstadoCarga.error;
    }
    if (!_desechado) notifyListeners();
    return correcto;
  }
```

`cargar()` sigue devolviendo `Future<void>`: con `=>`, el `bool` de `_obtener` se descarta.

`timeout` envuelve el `Future`: si no se completa a tiempo, lanza una `TimeoutException`, que el `catch` convierte en el estado `error`. `debugPrint` deja el detalle técnico en la consola para quien desarrolla.

Aquí ponemos el límite en el ViewModel del listado para verlo en un solo sitio. En una aplicación real, todas las cargas necesitan un límite, y lo más cómodo es aplicarlo una sola vez en el servicio, sobre cada petición, en lugar de repetirlo en cada ViewModel. Lo haremos así con los datos remotos.

## La pantalla crea su ViewModel una sola vez

Hasta ahora, el `builder` de la ruta creaba el ViewModel y se lo pasaba a la pantalla. Con datos asíncronos eso es un problema: el router puede volver a ejecutar el `builder` en cualquier reconstrucción, y cada vez crearía un ViewModel nuevo y repetiría la petición.

Por eso, la ruta pasará el **repositorio** y la **consulta**, y la pantalla se encargará de crear su ViewModel en `initState`, cargarlo y liberarlo en `dispose`.

`lib/ui/core/ruta_talleres.dart` (cambia el `builder` del listado)

```dart
builder: (context, state) => TalleresPantalla(
  repository: repository,
  consulta: state.uri.queryParameters['q'] ?? '',
),
```

`lib/ui/navegacion_avanzada/ui/talleres_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../domain/repositories/inscripciones_repository.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../../core/ui/lista_esqueleto.dart';
import '../view_models/talleres_viewmodel.dart';

class TalleresPantalla extends StatefulWidget {
  const TalleresPantalla({super.key, required this.repository, required this.consulta});

  final InscripcionesRepository repository;
  final String consulta;

  @override
  State<TalleresPantalla> createState() => _TalleresPantallaState();
}

class _TalleresPantallaState extends State<TalleresPantalla> {
  late TalleresViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = TalleresViewModel(widget.repository, consulta: widget.consulta)..cargar();
  }

  @override
  void didUpdateWidget(TalleresPantalla anterior) {
    super.didUpdateWidget(anterior);
    if (anterior.consulta != widget.consulta) {
      _viewModel.dispose();
      _viewModel = TalleresViewModel(widget.repository, consulta: widget.consulta)..cargar();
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
    context.goNamed('talleres', queryParameters: {if (consulta.isNotEmpty) 'q': consulta});
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: const Text('Talleres'),
      actions: [
        IconButton(
          tooltip: 'Catálogo',
          icon: const Icon(Icons.home_outlined),
          onPressed: () => context.go('/'),
        ),
      ],
    ),
    body: Column(
      children: [
        Padding(
          padding: const EdgeInsets.all(16),
          child: TextFormField(
            key: ValueKey(widget.consulta),
            initialValue: widget.consulta,
            decoration: const InputDecoration(
              labelText: 'Buscar por título',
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
                    ? 'Todavía no hay talleres'
                    : 'No hay talleres para esta búsqueda',
              ),
              EstadoCarga.error => EstadoError(
                mensaje: 'No se han podido cargar los talleres.',
                onReintentar: _viewModel.cargar,
              ),
              EstadoCarga.datos => RefreshIndicator(
                onRefresh: _recargar,
                child: ListView.builder(
                  itemCount: _viewModel.talleres.length,
                  itemBuilder: (context, index) {
                    final taller = _viewModel.talleres[index];
                    return ListTile(
                      title: Text(taller.titulo),
                      subtitle: Text('Identificador: ${taller.id}'),
                      trailing: const Icon(Icons.chevron_right),
                      onTap: () => context.goNamed(
                        'taller',
                        pathParameters: {'id': taller.id},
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

## El detalle sigue el mismo esquema

La pantalla del detalle también pasa a crear su ViewModel. La ruta le pasa el repositorio y el identificador:

`lib/ui/core/ruta_talleres.dart` (cambia el `builder` de la ruta `:id`)

```dart
builder: (context, state) => DetalleTallerPantalla(
  repository: repository,
  id: state.pathParameters['id']!,
),
```

Con este cambio, `ruta_talleres.dart` ya no crea ViewModels: puedes quitar sus dos importaciones de `view_models/`.

`lib/ui/navegacion_avanzada/ui/detalle_taller_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../domain/repositories/inscripciones_repository.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../view_models/detalle_taller_viewmodel.dart';

class DetalleTallerPantalla extends StatefulWidget {
  const DetalleTallerPantalla({
    super.key,
    required this.repository,
    required this.id,
  });

  final InscripcionesRepository repository;
  final String id;

  @override
  State<DetalleTallerPantalla> createState() => _DetalleTallerPantallaState();
}

class _DetalleTallerPantallaState extends State<DetalleTallerPantalla> {
  late DetalleTallerViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = DetalleTallerViewModel(widget.repository, widget.id)..cargar();
  }

  @override
  void didUpdateWidget(DetalleTallerPantalla anterior) {
    super.didUpdateWidget(anterior);
    if (anterior.id != widget.id) {
      _viewModel.dispose();
      _viewModel = DetalleTallerViewModel(widget.repository, widget.id)..cargar();
    }
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  void _volver() {
    if (context.canPop()) {
      context.pop();
    } else {
      context.go('/talleres');
    }
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Detalle del taller')),
    body: ListenableBuilder(
      listenable: _viewModel,
      builder: (context, _) => switch (_viewModel.estado) {
        EstadoCarga.cargando => const Center(child: CircularProgressIndicator()),
        EstadoCarga.vacio => EstadoVacio(
          icono: Icons.search_off,
          mensaje: 'No existe el taller ${widget.id}',
        ),
        EstadoCarga.error => EstadoError(
          mensaje: 'No se ha podido cargar el taller.',
          onReintentar: _viewModel.cargar,
        ),
        EstadoCarga.datos => ListView(
          padding: const EdgeInsets.all(24),
          children: [
            Text(
              _viewModel.taller!.titulo,
              style: Theme.of(context).textTheme.headlineSmall,
            ),
            Text('Identificador: ${_viewModel.taller!.id}'),
            const SizedBox(height: 8),
            Text('Ubicación actual: ${GoRouterState.of(context).uri}'),
            const SizedBox(height: 24),
            FilledButton(
              onPressed: _volver,
              child: const Text('Volver al listado'),
            ),
          ],
        ),
      },
    ),
  );
}
```

- El estado `vacio` muestra el mensaje que ya tenía la pantalla: «No existe el taller 999».
- En el estado `datos`, `_viewModel.taller!` es seguro: el ViewModel solo pasa a `datos` cuando ha encontrado el taller.
- Para un único elemento basta un indicador circular; el esqueleto tiene más sentido en listas.


Continúa con [Acciones que tardan](../acciones-que-tardan/).
