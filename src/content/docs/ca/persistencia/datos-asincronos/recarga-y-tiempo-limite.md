---
title: "Recàrrega i temps límit"
sidebar:
  order: 6
---

Ja tenim els components per a cada estat. En esta pàgina els reunim en les dos pantalles de l’exemple, el llistat i el detall de tallers, i afegim dos proteccions que necessita qualsevol pantalla que espera dades: no esperar indefinidament i poder actualitzar sense perdre el que es veu.

## Temps límit i recàrrega en el ViewModel

Abans de construir la pantalla, afegim dos capacitats al ViewModel del llistat:

- Un **temps límit**. Si la petició no respon en 10 segons, la donem per fallida. Sense límit, una connexió penjada deixaria la pantalla carregant indefinidament.
- Una **recàrrega que no buida la pantalla**. En lliscar cap avall per a actualitzar, les dades actuals es queden visibles fins que arriben les noves. Si la recàrrega falla, també es conserven i només avisem l’usuari.

`lib/ui/navegacion_avanzada/view_models/talleres_viewmodel.dart` (substituïx `cargar()` per estos mètodes)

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

`cargar()` continua tornant `Future<void>`: amb `=>`, el `bool` d’`_obtener` es descarta.

`timeout` embolcalla el `Future`: si no es completa a temps, llança una `TimeoutException`, que el `catch` convertix en l’estat `error`. `debugPrint` deixa el detall tècnic en la consola per a qui desenvolupa.

Ací posem el límit en el ViewModel del llistat per a veure’l en un sol lloc. En una aplicació real, totes les càrregues necessiten un límit, i el més còmode és aplicar-lo una sola vegada en el servici, sobre cada petició, en lloc de repetir-lo en cada ViewModel. Ho farem així amb les dades remotes.

## La pantalla crea el seu ViewModel una sola vegada

Fins ara, el `builder` de la ruta creava el ViewModel i el passava a la pantalla. Amb dades asíncrones això és un problema: el router pot tornar a executar el `builder` en qualsevol reconstrucció, i cada vegada crearia un ViewModel nou i repetiria la petició.

Per això, la ruta passarà el **repositori** i la **consulta**, i la pantalla s’encarregarà de crear el seu ViewModel en `initState`, carregar-lo i alliberar-lo en `dispose`.

`lib/ui/core/ruta_talleres.dart` (canvia el `builder` del llistat)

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

Què fa cada part:

- **`initState`** crea el ViewModel i comença la càrrega una sola vegada. `build` no crea res: només dibuixa l’estat actual.
- **`didUpdateWidget`** s’executa quan el router reconstruïx la pantalla amb dades noves. Si ha canviat la cerca, substituïm el ViewModel per un de nou. Si no, conservem l’actual i no repetim la petició.
- **`ListenableBuilder`** només embolcalla la part que depén de la càrrega. El camp de cerca queda fora, així que no es reconstruïx cada vegada que canvia l’estat.
- **`switch`** torna un widget diferent per a cada valor d’`EstadoCarga`. Com que l’`enum` té quatre valors i els quatre estan coberts, l’analitzador avisarà si algun dia afegim un estat i oblidem dibuixar-lo.
- **`RefreshIndicator`** ja el coneixes de [Gestos i actualització](../../../widgets/otros/gestos-y-actualizacion/). El seu `onRefresh` necessita un `Future`: mostra el seu propi indicador fins que `_recargar()` acaba, i la llista continua visible mentrestant. Si la recàrrega falla, un `SnackBar` ho explica i la llista no desapareix.

## El detall seguix el mateix esquema

La pantalla del detall també passa a crear el seu ViewModel. La ruta li passa el repositori i l’identificador:

`lib/ui/core/ruta_talleres.dart` (canvia el `builder` de la ruta `:id`)

```dart
builder: (context, state) => DetalleTallerPantalla(
  repository: repository,
  id: state.pathParameters['id']!,
),
```

Amb este canvi, `ruta_talleres.dart` ja no crea ViewModels: pots llevar les dos importacions de `view_models/`.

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

- L’estat `vacio` mostra el missatge que ja tenia la pantalla: «No existe el taller 999».
- En l’estat `datos`, `_viewModel.taller!` és segur: el ViewModel només passa a `datos` quan ha trobat el taller.
- Per a un únic element n’hi ha prou amb un indicador circular; l’esquelet té més sentit en llistes.


Continua amb [Accions que tarden](../acciones-que-tardan/).
