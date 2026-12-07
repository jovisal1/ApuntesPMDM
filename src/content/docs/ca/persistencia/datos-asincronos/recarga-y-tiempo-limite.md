---
title: "Recàrrega i temps límit"
sidebar:
  order: 6
---

Ja tenim els components per a cada estat. En esta pàgina els reunim en el llistat de plantilles i en l’editor, i afegim dos proteccions que necessita qualsevol pantalla que espera dades: no esperar indefinidament i poder actualitzar sense perdre el que es veu.

## Temps límit i recàrrega en el ViewModel

Abans de construir la pantalla, afegim dos capacitats al ViewModel del llistat:

- Un **temps límit**. Si la petició no respon en 10 segons, la donem per fallida. Sense límit, una connexió penjada deixaria la pantalla carregant indefinidament.
- Una **recàrrega que no buida la pantalla**. En lliscar cap avall per a actualitzar, les dades actuals es queden visibles fins que arriben les noves. Si la recàrrega falla, també es conserven i només avisem l’usuari.

`lib/ui/plantillas/view_models/plantillas_viewmodel.dart` (fitxer complet)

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

`cargar()` continua tornant `Future<void>`: amb `=>`, el `bool` de `_obtener` es descarta.

`timeout` embolcalla el `Future`: si no es completa a temps, llança una `TimeoutException`, que el `catch` convertix en l’estat `error`. `debugPrint` deixa el detall tècnic en la consola per a qui desenvolupa.

Ací posem el límit en el ViewModel del llistat per a veure’l en un sol lloc. En una aplicació real, totes les càrregues necessiten un límit, i el més còmode és aplicar-lo una sola vegada en el servici, sobre cada petició, en lloc de repetir-lo en cada ViewModel. Ho farem així amb les dades remotes.

## La pantalla crea el seu ViewModel una sola vegada

La ruta ja no crea el ViewModel: passa el **repositori** i la **consulta**, i la pantalla s’encarrega de crear el seu ViewModel en `initState`, carregar-lo i alliberar-lo en `dispose`.

`lib/ui/core/app_router.dart` (canvia el `builder` de `/plantillas`)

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

Què fa cada part:

- **`initState`** crea el ViewModel i comença la càrrega una sola vegada. `build` no crea res: només dibuixa l’estat actual.
- **`didUpdateWidget`** s’executa quan el router reconstruïx la pantalla amb dades noves. Si ha canviat la cerca, substituïm el ViewModel per un de nou. Si no, conservem l’actual i no repetim la petició.
- **`ListenableBuilder`** només embolcalla la part que depén de la càrrega. El camp de cerca queda fora, així que no es reconstruïx cada vegada que canvia l’estat.
- **`switch`** torna un widget diferent per a cada valor d’`EstadoCarga`. Com que l’`enum` té quatre valors i els quatre estan coberts, l’analitzador avisarà si algun dia afegim un estat i oblidem dibuixar-lo.
- **`RefreshIndicator`** ja el coneixes de [Gestos i actualització](../../../widgets/otros/gestos-y-actualizacion/). El seu `onRefresh` necessita un `Future`: mostra el seu propi indicador fins que `_recargar()` acaba, i la llista continua visible mentrestant. Si la recàrrega falla, un `SnackBar` ho explica i la llista no desapareix.

## L’editor seguix el mateix esquema

L’editor també passa a crear el seu ViewModel. La ruta li passa el repositori i l’identificador:

`lib/ui/core/app_router.dart` (canvia el `builder` de la ruta `:id`)

```dart
builder: (context, state) => DetallePlantillaPantalla(
  repository: repository,
  id: state.pathParameters['id']!,
),
```

Amb este canvi, `app_router.dart` ja no crea ViewModels: lleva les seues dos importacions de `plantillas/view_models/`.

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

- **El ViewModel es crea en un mètode `_crearViewModel()`** perquè el necessitem en dos llocs: `initState` i `didUpdateWidget`. Quan el ViewModel reba més paràmetres, només caldrà canviar-lo ací.
- **`Listenable.merge`** unix el ViewModel i els dos controladors: la pantalla es redibuixa quan arriba la plantilla i amb cada lletra que s’escriu.
- L’estat `vacio` mostra el missatge que ja tenia la pantalla: «No existe la plantilla 99».
- En l’estat `datos`, `_viewModel.plantilla!` és segur: el ViewModel només passa a `datos` quan ha trobat la plantilla.
- Per a un únic element n’hi ha prou amb un indicador circular; l’esquelet té més sentit en llistes.

Continua amb [Accions que tarden](../acciones-que-tardan/).
