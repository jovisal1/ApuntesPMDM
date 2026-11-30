---
title: "Mostrar y publicar valoraciones"
sidebar:
  order: 5
---

El servicio ya sabe leer y crear valoraciones. Ahora completamos las capas de arriba, igual que con la base de datos: un contrato y su repositorio, un ViewModel con los estados de carga y una sección en el detalle del taller.

## El contrato y el repositorio remoto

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

El contrato no menciona HTTP ni JSON. Si mañana las valoraciones vinieran de otro servicio, solo cambiaría la implementación.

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

- **`_aModelo`** convierte el DTO en modelo y, de paso, la fecha de texto en `DateTime`. Si la fecha no tiene un formato válido, `DateTime.parse` lanza una `FormatException`, que también acaba en el estado de error.
- **El orden lo decide el repositorio.** La pantalla recibe la lista ya ordenada, como recibía los talleres ordenados de SQLite.
- **La fecha la pone el repositorio**, no el formulario: el usuario no la escribe.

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

- **`cargar()`** es igual que en los [ViewModels que cargan datos](../../datos-asincronos/viewmodels-que-cargan/). No lleva `.timeout`, a diferencia del listado de [Recarga y tiempo límite](../../datos-asincronos/recarga-y-tiempo-limite/): el límite ya está en el servicio.
- **Tras publicar, no se vuelve a pedir la lista.** El servidor ha devuelto la valoración creada y la añadimos al principio. Así el usuario la ve al instante y nos ahorramos una petición.
- **Si publicar falla, la lista no cambia.** El usuario conserva lo que veía y el formulario conserva lo que había escrito.
- **`_enviando`** desactiva el botón y evita publicar dos veces la misma valoración si se pulsa repetidamente.

## La sección de valoraciones

Las valoraciones son una parte del detalle con su propia carga: el taller puede estar listo mientras las valoraciones todavía llegan, o fallar ellas solas. Por eso las mostramos en un widget aparte, con su propio ViewModel.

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

- **Los cuatro estados**, en pequeño: un indicador mientras llegan, un texto si no hay ninguna, el componente `EstadoError` con **Reintentar** y la lista.
- **El formulario sigue disponible aunque falle la carga.** Que no se puedan leer las valoraciones no impide intentar publicar una.
- **Los controladores son de la pantalla**, como en los formularios que ya conoces, y se liberan en `dispose` junto con el ViewModel.

## Conectar la sección

La sección necesita el repositorio de valoraciones, que llega desde `main` igual que los demás.

`lib/main.dart` (fragmento; añade los imports de `ValoracionesRemoteRepository` y `ValoracionesRemoteService`)

```dart
  final valoraciones = ValoracionesRemoteRepository(
    const ValoracionesRemoteService(),
  );
  final router = crearRouter(repository, sesion, ajustes, tema, valoraciones);
```

En `app_router.dart`, añade el parámetro `ValoracionesRepository valoraciones` a `crearRouter` y pásalo a `rutaTalleres`. En `ruta_talleres.dart`, `rutaTalleres` recibe también `ValoracionesRepository valoraciones` y se lo pasa al detalle. Los dos archivos necesitan la importación de `domain/repositories/valoraciones_repository.dart`.

`lib/ui/core/ruta_talleres.dart` (cambia el `builder` de la ruta `:id`)

```dart
builder: (context, state) => DetalleTallerPantalla(
  repository: repository,
  valoraciones: valoraciones,
  id: state.pathParameters['id']!,
),
```

En `DetalleTallerPantalla`, añade el campo `final ValoracionesRepository valoraciones;` con su parámetro `required this.valoraciones` y las importaciones de `valoraciones_repository.dart` y `valoraciones_seccion.dart`. Después, añade la sección al final de la lista del estado `datos`, tras el botón **Volver al listado**:

`lib/ui/navegacion_avanzada/ui/detalle_taller_pantalla.dart` (fragmento)

```dart
            const SizedBox(height: 32),
            ValoracionesSeccion(
              key: ValueKey(widget.id),
              repository: widget.valoraciones,
              tallerId: widget.id,
            ),
```

`ValueKey(widget.id)` hace que, si el detalle pasa a mostrar otro taller, Flutter cree una sección nueva con su propio ViewModel en lugar de conservar la del taller anterior.

Arranca json-server, vuelve a ejecutar la aplicación y abre el taller de Cerámica: después del indicador aparecerán las valoraciones de Ana y Pau, con «4.5 de 5».

Continúa con [Errores habituales y comprobaciones](../comprobaciones/).
