---
title: "Mostrar i publicar valoracions"
sidebar:
  order: 5
---

El servici ja sap llegir i crear valoracions. Ara completem les capes de dalt, igual que amb la base de dades: un contracte i el seu repositori, un ViewModel amb els estats de càrrega i una secció en el detall del taller.

## El contracte i el repositori remot

`lib/domain/repositories/valoraciones_repository.dart`

```dart
import '../models/valoracion.dart';

abstract class ValoracionesRepository {
  /// Valoraciones de un taller, de la más reciente a la más antigua.
  Future<List<Valoracion>> obtenerValoraciones(String tallerId);

  /// Publica una valoración y devuelve la valoración creada.
  Future<Valoracion> valorar({
    required String tallerId,
    required String autor,
    required int puntuacion,
    required String comentario,
  });
}
```

El contracte no esmenta HTTP ni JSON. Si demà les valoracions vingueren d’un altre servici, només canviaria la implementació.

`lib/data/repositories/valoraciones_remote_repository.dart`

```dart
import '../../domain/models/valoracion.dart';
import '../../domain/repositories/valoraciones_repository.dart';
import '../models/valoracion_dto.dart';
import '../services/valoraciones_remote_service.dart';

class ValoracionesRemoteRepository implements ValoracionesRepository {
  const ValoracionesRemoteRepository(this._servicio);

  final ValoracionesRemoteService _servicio;

  @override
  Future<List<Valoracion>> obtenerValoraciones(String tallerId) async {
    final dtos = await _servicio.leerValoraciones(tallerId);
    return dtos.map(_aModelo).toList()
      ..sort((a, b) => b.fecha.compareTo(a.fecha));
  }

  @override
  Future<Valoracion> valorar({
    required String tallerId,
    required String autor,
    required int puntuacion,
    required String comentario,
  }) async {
    final creada = await _servicio.crearValoracion(
      NuevaValoracionDto(
        tallerId: tallerId,
        autor: autor,
        puntuacion: puntuacion,
        comentario: comentario,
        fecha: DateTime.now().toIso8601String(),
      ),
    );
    return _aModelo(creada);
  }

  Valoracion _aModelo(ValoracionDto dto) => Valoracion(
    id: dto.id,
    tallerId: dto.tallerId,
    autor: dto.autor,
    puntuacion: dto.puntuacion,
    comentario: dto.comentario,
    fecha: DateTime.parse(dto.fecha),
  );
}
```

- **`_aModelo`** convertix el DTO en model i, de passada, la data de text en `DateTime`. Si la data no té un format vàlid, `DateTime.parse` llança una `FormatException`, que també acaba en l’estat d’error.
- **L’ordre el decidix el repositori.** La pantalla rep la llista ja ordenada, com rebia els tallers ordenats de SQLite.
- **La data la posa el repositori**, no el formulari: l’usuari no l’escriu.

## El ViewModel

`lib/ui/navegacion_avanzada/view_models/valoraciones_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/valoracion.dart';
import '../../../domain/repositories/valoraciones_repository.dart';
import '../../core/estado_carga.dart';

class ValoracionesViewModel extends ChangeNotifier {
  ValoracionesViewModel(this._repository, this.tallerId);

  final ValoracionesRepository _repository;
  final String tallerId;

  EstadoCarga _estado = EstadoCarga.cargando;
  List<Valoracion> _valoraciones = [];
  bool _enviando = false;
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  List<Valoracion> get valoraciones => _valoraciones;
  bool get enviando => _enviando;

  /// Media de las puntuaciones, o `null` si no hay ninguna.
  double? get media => _valoraciones.isEmpty
      ? null
      : _valoraciones.map((v) => v.puntuacion).reduce((a, b) => a + b) /
            _valoraciones.length;

  Future<void> cargar() async {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    try {
      _valoraciones = await _repository.obtenerValoraciones(tallerId);
      _estado = _valoraciones.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (e) {
      debugPrint('No se han podido cargar las valoraciones: $e');
      _estado = EstadoCarga.error;
    }
    if (!_desechado) notifyListeners();
  }

  /// Publica una valoración. Devuelve `false` si no se ha podido.
  Future<bool> valorar({
    required String autor,
    required int puntuacion,
    required String comentario,
  }) async {
    if (_enviando) return false;
    _enviando = true;
    notifyListeners();
    try {
      final creada = await _repository.valorar(
        tallerId: tallerId,
        autor: autor,
        puntuacion: puntuacion,
        comentario: comentario,
      );
      _valoraciones = [creada, ..._valoraciones];
      _estado = EstadoCarga.datos;
      return true;
    } catch (e) {
      debugPrint('No se ha podido publicar la valoración: $e');
      return false;
    } finally {
      _enviando = false;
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

- **`cargar()`** és igual que en els [ViewModels que carreguen dades](../../datos-asincronos/viewmodels-que-cargan/). No porta `.timeout`, a diferència del llistat de [Recàrrega i temps límit](../../datos-asincronos/recarga-y-tiempo-limite/): el límit ja està en el servici.
- **Després de publicar, no es torna a demanar la llista.** El servidor ha tornat la valoració creada i l’afegim al principi. Així l’usuari la veu a l’instant i ens estalviem una petició.
- **Si publicar falla, la llista no canvia.** L’usuari conserva el que veia i el formulari conserva el que havia escrit.
- **`_enviando`** desactiva el botó i evita publicar dos vegades la mateixa valoració si es polsa repetidament.

## La secció de valoracions

Les valoracions són una part del detall amb la seua pròpia càrrega: el taller pot estar llest mentre les valoracions encara arriben, o fallar elles soles. Per això les mostrem en un widget a banda, amb el seu propi ViewModel.

`lib/ui/navegacion_avanzada/ui/valoraciones_seccion.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/repositories/valoraciones_repository.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../view_models/valoraciones_viewmodel.dart';

class ValoracionesSeccion extends StatefulWidget {
  const ValoracionesSeccion({
    super.key,
    required this.repository,
    required this.tallerId,
  });

  final ValoracionesRepository repository;
  final String tallerId;

  @override
  State<ValoracionesSeccion> createState() => _ValoracionesSeccionState();
}

class _ValoracionesSeccionState extends State<ValoracionesSeccion> {
  late final ValoracionesViewModel _viewModel;
  final _formKey = GlobalKey<FormState>();
  final _autor = TextEditingController();
  final _comentario = TextEditingController();
  int _puntuacion = 5;

  @override
  void initState() {
    super.initState();
    _viewModel = ValoracionesViewModel(widget.repository, widget.tallerId)
      ..cargar();
  }

  @override
  void dispose() {
    _viewModel.dispose();
    _autor.dispose();
    _comentario.dispose();
    super.dispose();
  }

  Future<void> _publicar() async {
    if (!_formKey.currentState!.validate()) return;
    final publicada = await _viewModel.valorar(
      autor: _autor.text.trim(),
      puntuacion: _puntuacion,
      comentario: _comentario.text.trim(),
    );
    if (!mounted) return;
    if (publicada) _comentario.clear();
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text(
          publicada
              ? 'Valoración publicada'
              : 'No se ha podido publicar la valoración. Inténtalo de nuevo.',
        ),
      ),
    );
  }

  String? _obligatorio(String? valor, String mensaje) =>
      (valor == null || valor.trim().isEmpty) ? mensaje : null;

  @override
  Widget build(BuildContext context) => ListenableBuilder(
    listenable: _viewModel,
    builder: (context, _) => Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        Text(
          _viewModel.media == null
              ? 'Valoraciones'
              : 'Valoraciones · ${_viewModel.media!.toStringAsFixed(1)} de 5',
          style: Theme.of(context).textTheme.titleMedium,
        ),
        const SizedBox(height: 8),
        switch (_viewModel.estado) {
          EstadoCarga.cargando => const Padding(
            padding: EdgeInsets.all(16),
            child: Center(child: CircularProgressIndicator()),
          ),
          EstadoCarga.vacio => const Text(
            'Todavía no hay valoraciones. Sé la primera persona en valorar este taller.',
          ),
          EstadoCarga.error => EstadoError(
            mensaje: 'No se han podido cargar las valoraciones.',
            onReintentar: _viewModel.cargar,
          ),
          EstadoCarga.datos => Column(
            children: [
              for (final valoracion in _viewModel.valoraciones)
                ListTile(
                  contentPadding: EdgeInsets.zero,
                  leading: CircleAvatar(child: Text('${valoracion.puntuacion}')),
                  title: Text(valoracion.autor),
                  subtitle: Text(valoracion.comentario),
                ),
            ],
          ),
        },
        const SizedBox(height: 16),
        Form(
          key: _formKey,
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              TextFormField(
                controller: _autor,
                decoration: const InputDecoration(labelText: 'Tu nombre'),
                validator: (v) => _obligatorio(v, 'Escribe tu nombre'),
              ),
              const SizedBox(height: 8),
              DropdownButtonFormField<int>(
                initialValue: _puntuacion,
                decoration: const InputDecoration(labelText: 'Puntuación'),
                items: [
                  for (var p = 5; p >= 1; p--)
                    DropdownMenuItem(value: p, child: Text('$p de 5')),
                ],
                onChanged: (p) => setState(() => _puntuacion = p ?? _puntuacion),
              ),
              const SizedBox(height: 8),
              TextFormField(
                controller: _comentario,
                maxLength: 200,
                decoration: const InputDecoration(labelText: 'Comentario'),
                validator: (v) => _obligatorio(v, 'Escribe un comentario'),
              ),
              FilledButton.icon(
                onPressed: _viewModel.enviando ? null : _publicar,
                icon: _viewModel.enviando
                    ? const SizedBox.square(
                        dimension: 18,
                        child: CircularProgressIndicator(strokeWidth: 2),
                      )
                    : const Icon(Icons.send),
                label: const Text('Publicar valoración'),
              ),
            ],
          ),
        ),
      ],
    ),
  );
}
```

- **Els quatre estats**, en versió reduïda: un indicador mentre arriben, un text si no n’hi ha cap, el component `EstadoError` amb **Reintentar** i la llista.
- **El formulari continua disponible encara que falle la càrrega.** Que no es puguen llegir les valoracions no impedix intentar publicar-ne una.
- **Els controladors són de la pantalla**, com en els formularis que ja coneixes, i s’alliberen en `dispose` junt amb el ViewModel.

## Connectar la secció

La secció necessita el repositori de valoracions, que arriba des de `main` igual que els altres.

`lib/main.dart` (fragment; afig els imports de `ValoracionesRemoteRepository` i `ValoracionesRemoteService`)

```dart
  final valoraciones = ValoracionesRemoteRepository(
    const ValoracionesRemoteService(),
  );
  final router = crearRouter(repository, sesion, ajustes, tema, valoraciones);
```

En `app_router.dart`, afig el paràmetre `ValoracionesRepository valoraciones` a `crearRouter` i passa’l a `rutaTalleres`. En `ruta_talleres.dart`, `rutaTalleres` rep també `ValoracionesRepository valoraciones` i el passa al detall. Els dos fitxers necessiten la importació de `domain/repositories/valoraciones_repository.dart`.

`lib/ui/core/ruta_talleres.dart` (canvia el `builder` de la ruta `:id`)

```dart
builder: (context, state) => DetalleTallerPantalla(
  repository: repository,
  valoraciones: valoraciones,
  id: state.pathParameters['id']!,
),
```

En `DetalleTallerPantalla`, afig el camp `final ValoracionesRepository valoraciones;` amb el seu paràmetre `required this.valoraciones` i les importacions de `valoraciones_repository.dart` i `valoraciones_seccion.dart`. Després, afig la secció al final de la llista de l’estat `datos`, després del botó **Volver al listado**:

`lib/ui/navegacion_avanzada/ui/detalle_taller_pantalla.dart` (fragment)

```dart
            const SizedBox(height: 32),
            ValoracionesSeccion(
              key: ValueKey(widget.id),
              repository: widget.valoraciones,
              tallerId: widget.id,
            ),
```

`ValueKey(widget.id)` fa que, si el detall passa a mostrar un altre taller, Flutter cree una secció nova amb el seu propi ViewModel en lloc de conservar la del taller anterior.

Arranca json-server, torna a executar l’aplicació i obri el taller de Cerámica: després de l’indicador apareixeran les valoracions d’Ana i Pau, amb «4.5 de 5».

Continua amb [Errors habituals i comprovacions](../comprobaciones/).
