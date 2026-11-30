---
title: "Mostrar las inscripciones"
sidebar:
  order: 5
---

Ya podemos guardar inscripciones; falta que el usuario pueda crearlas, verlas y cancelarlas. Lo haremos en **Mi cuenta protegida**, que ya muestra la ficha del usuario y el taller que eligió al iniciar sesión.

Al terminar, la cuenta tendrá:

- Un botón **Inscribirme en «Cerámica»** (o el taller elegido), desactivado si ya está inscrito.
- La lista **Mis inscripciones**, con su estado de carga, vacío y error.
- Un botón para cancelar cada inscripción, con confirmación.

## El ViewModel

`lib/ui/navegacion_avanzada/view_models/mis_inscripciones_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/inscripcion.dart';
import '../../../domain/repositories/inscripciones_repository.dart';
import '../../core/estado_carga.dart';

class MisInscripcionesViewModel extends ChangeNotifier {
  MisInscripcionesViewModel(this._repository, this.usuarioId);

  final InscripcionesRepository _repository;
  final String usuarioId;

  EstadoCarga _estado = EstadoCarga.cargando;
  List<Inscripcion> _inscripciones = const [];
  bool _enviando = false;
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  List<Inscripcion> get inscripciones => _inscripciones;
  bool get enviando => _enviando;

  bool estaInscrito(String tallerId) =>
      _inscripciones.any((i) => i.taller.id == tallerId);

  Future<void> cargar() async {
    try {
      _inscripciones = await _repository.obtenerInscripciones(usuarioId);
      _estado = _inscripciones.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (e) {
      debugPrint('No se han podido cargar las inscripciones: $e');
      _estado = EstadoCarga.error;
    }
    if (!_desechado) notifyListeners();
  }

  /// Devuelve un mensaje para mostrar al usuario.
  Future<String> inscribir(String tallerId) async {
    _enviando = true;
    notifyListeners();
    try {
      final creada = await _repository.inscribir(usuarioId, tallerId);
      await cargar();
      return creada ? 'Inscripción guardada' : 'Ya estabas inscrito en este taller';
    } catch (e) {
      debugPrint('No se ha podido guardar la inscripción: $e');
      return 'No se ha podido guardar la inscripción';
    } finally {
      _enviando = false;
      if (!_desechado) notifyListeners();
    }
  }

  /// Vuelve a pasar por `cargando` para que el usuario vea que se reintenta.
  Future<void> reintentar() {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    return cargar();
  }

  Future<String> cancelar(String inscripcionId) async {
    try {
      await _repository.cancelar(inscripcionId);
      return 'Inscripción cancelada';
    } catch (e) {
      debugPrint('No se ha podido cancelar la inscripción: $e');
      return 'No se ha podido cancelar la inscripción';
    } finally {
      await cargar();
    }
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

- **Después de inscribir o cancelar, volvemos a cargar.** La lista que se ve es siempre la que hay en la base de datos, y no una copia que podría desincronizarse.
- **`cargar()` no pasa por `cargando`** cuando ya hay datos: la lista se actualiza sin desaparecer, como la recarga del listado de talleres. Al crear el ViewModel, el estado inicial ya es `cargando`.
- **`finally`** se ejecuta siempre, tanto si `try` termina bien como si se produce un error, y también después de un `return`. Así `_enviando` vuelve a `false` en todos los casos.
- `inscribir` y `cancelar` devuelven el texto que se mostrará; la pantalla decide cómo mostrarlo.

## La pantalla de la cuenta

`CuentaPantalla` pasa a ser un `StatefulWidget` que recibe también el repositorio. Para centrarnos en las inscripciones, simplificamos la ficha: solo muestra el nombre, el correo y el botón de salir; el resto de datos que mostraba en [Acceso a rutas protegidas](../../../formularis-i-navegacio/navegacion-avanzada/rutas-protegidas/) puedes conservarlos si quieres. En la ruta `cuenta` de `app_router.dart`, pásale el repositorio:

```dart
return CuentaPantalla(
  repository: repository,
  acceso: acceso,
  onSalir: sesion.cerrarSesion,
);
```

`lib/ui/navegacion_avanzada/ui/cuenta_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/models/datos_acceso.dart';
import '../../../domain/models/inscripcion.dart';
import '../../../domain/repositories/inscripciones_repository.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../view_models/mis_inscripciones_viewmodel.dart';

class CuentaPantalla extends StatefulWidget {
  const CuentaPantalla({
    super.key,
    required this.repository,
    required this.acceso,
    required this.onSalir,
  });

  final InscripcionesRepository repository;
  final DatosAcceso acceso;
  final VoidCallback onSalir;

  @override
  State<CuentaPantalla> createState() => _CuentaPantallaState();
}

class _CuentaPantallaState extends State<CuentaPantalla> {
  late final MisInscripcionesViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = MisInscripcionesViewModel(widget.repository, widget.acceso.usuario.id)..cargar();
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  Future<void> _inscribir() async {
    final mensaje = await _viewModel.inscribir(widget.acceso.taller.id);
    if (!mounted) return;
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(mensaje)));
  }

  Future<void> _cancelar(Inscripcion inscripcion) async {
    final confirmar = await showDialog<bool>(
      context: context,
      builder: (dialogContext) => AlertDialog(
        title: const Text('¿Cancelar la inscripción?'),
        content: Text('Dejarás de estar inscrito en ${inscripcion.taller.titulo}.'),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(dialogContext).pop(false),
            child: const Text('Mantener'),
          ),
          FilledButton(
            onPressed: () => Navigator.of(dialogContext).pop(true),
            child: const Text('Cancelar inscripción'),
          ),
        ],
      ),
    );
    if (confirmar != true) return;
    final mensaje = await _viewModel.cancelar(inscripcion.id);
    if (!mounted) return;
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(mensaje)));
  }

  @override
  Widget build(BuildContext context) {
    final usuario = widget.acceso.usuario;
    final taller = widget.acceso.taller;
    return Scaffold(
      appBar: AppBar(title: const Text('Mi cuenta')),
      body: ListenableBuilder(
        listenable: _viewModel,
        builder: (context, _) => ListView(
          padding: const EdgeInsets.all(24),
          children: [
            Text('¡Hola, ${usuario.nombreCompleto}!',
                style: Theme.of(context).textTheme.headlineSmall),
            const SizedBox(height: 8),
            Text('Correo: ${usuario.correo}'),
            const SizedBox(height: 24),
            FilledButton.icon(
              onPressed: _viewModel.enviando ||
                      _viewModel.estado == EstadoCarga.cargando ||
                      _viewModel.estaInscrito(taller.id)
                  ? null
                  : _inscribir,
              icon: _viewModel.enviando
                  ? const SizedBox.square(
                      dimension: 18,
                      child: CircularProgressIndicator(strokeWidth: 2),
                    )
                  : const Icon(Icons.how_to_reg),
              label: Text(_viewModel.estaInscrito(taller.id)
                  ? 'Ya estás inscrito en «${taller.titulo}»'
                  : 'Inscribirme en «${taller.titulo}»'),
            ),
            const SizedBox(height: 24),
            Text('Mis inscripciones', style: Theme.of(context).textTheme.titleMedium),
            const SizedBox(height: 8),
            ...switch (_viewModel.estado) {
              EstadoCarga.cargando => [const LinearProgressIndicator()],
              EstadoCarga.vacio => [
                const EstadoVacio(
                  icono: Icons.event_busy,
                  mensaje: 'Todavía no te has inscrito en ningún taller',
                ),
              ],
              EstadoCarga.error => [
                EstadoError(
                  mensaje: 'No se han podido cargar tus inscripciones.',
                  onReintentar: _viewModel.reintentar,
                ),
              ],
              EstadoCarga.datos => [
                for (final inscripcion in _viewModel.inscripciones)
                  ListTile(
                    contentPadding: EdgeInsets.zero,
                    title: Text(inscripcion.taller.titulo),
                    subtitle: Text(
                      'Inscrito el ${inscripcion.fecha.day}/'
                      '${inscripcion.fecha.month}/${inscripcion.fecha.year}',
                    ),
                    trailing: IconButton(
                      tooltip: 'Cancelar inscripción',
                      icon: const Icon(Icons.delete_outline),
                      onPressed: () => _cancelar(inscripcion),
                    ),
                  ),
              ],
            },
            const SizedBox(height: 24),
            OutlinedButton.icon(
              onPressed: widget.onSalir,
              icon: const Icon(Icons.logout),
              label: const Text('Cerrar sesión'),
            ),
          ],
        ),
      ),
    );
  }
}
```

Qué hay de nuevo en esta pantalla:

- **El botón de inscripción tiene tres motivos para desactivarse:** se está guardando, todavía no se sabe si el usuario ya está inscrito o ya lo está. La etiqueta explica el último caso.
- **`...switch`** expande en la lista de hijos la lista de widgets que corresponde a cada estado. Así el estado de las inscripciones ocupa solo su parte de la pantalla y el resto de la cuenta se ve siempre.
- **La fecha se escribe como día/mes/año** a partir de los campos de `DateTime`. Flutter también puede formatear fechas con `MaterialLocalizations`, pero mientras la aplicación no configure la localización en español, las escribe en inglés.
- **La cancelación pide confirmación**, con etiquetas que dicen la consecuencia, como en [Diálogos](../../../formularis-i-navegacio/navegacion/dialogos/).

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Iniciar sesión con Ana y el taller Cerámica | La cuenta muestra «Todavía no te has inscrito en ningún taller». |
| Pulsar **Inscribirme en «Cerámica»** | Aparece «Inscripción guardada», la lista muestra Cerámica con «Inscrito el» y la fecha de hoy en formato día/mes/año, y el botón se desactiva. |
| Cerrar la aplicación por completo y volver a abrir la cuenta | La inscripción sigue ahí. |
| Cerrar sesión, entrar con Ana eligiendo Fotografía e inscribirse | La lista muestra los dos talleres, el más reciente primero. |
| Entrar con Pau | Su lista está vacía: no ve las inscripciones de Ana. |
| Cancelar una inscripción y elegir **Mantener** | No cambia nada. |
| Cancelarla y confirmar | Desaparece de la lista y no vuelve al reiniciar. |

Continúa con [Versiones y migraciones](../migraciones/).
