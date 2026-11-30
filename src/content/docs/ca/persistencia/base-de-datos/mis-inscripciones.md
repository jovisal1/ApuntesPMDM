---
title: "Mostrar les inscripcions"
sidebar:
  order: 5
---

Ja podem guardar inscripcions; falta que l’usuari puga crear-les, veure-les i cancel·lar-les. Ho farem en **Mi cuenta protegida**, que ja mostra la fitxa de l’usuari i el taller que va triar en iniciar sessió.

En acabar, el compte tindrà:

- Un botó **Inscribirme en «Cerámica»** (o el taller triat), desactivat si ja hi està inscrit.
- La llista **Mis inscripciones**, amb el seu estat de càrrega, buit i error.
- Un botó per a cancel·lar cada inscripció, amb confirmació.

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

- **Després d’inscriure o cancel·lar, tornem a carregar.** La llista que es veu és sempre la que hi ha en la base de dades, i no una còpia que podria desincronitzar-se.
- **`cargar()` no passa per `cargando`** quan ja hi ha dades: la llista s’actualitza sense desaparéixer, com la recàrrega del llistat de tallers. En crear el ViewModel, l’estat inicial ja és `cargando`.
- **`finally`** s’executa sempre, tant si `try` acaba bé com si es produïx un error, i també després d’un `return`. Així `_enviando` torna a `false` en tots els casos.
- `inscribir` i `cancelar` tornen el text que es mostrarà; la pantalla decidix com mostrar-lo.

## La pantalla del compte

`CuentaPantalla` passa a ser un `StatefulWidget` que rep també el repositori. Per a centrar-nos en les inscripcions, simplifiquem la fitxa: només mostra el nom, el correu i el botó d’eixir; la resta de dades que mostrava en [Accés a rutes protegides](../../../formularis-i-navegacio/navegacion-avanzada/rutas-protegidas/) pots conservar-les si vols. En la ruta `cuenta` d’`app_router.dart`, passa-li el repositori:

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

Què hi ha de nou en esta pantalla:

- **El botó d’inscripció té tres motius per a desactivar-se:** s’està guardant, encara no se sap si l’usuari ja està inscrit o ja ho està. L’etiqueta explica l’últim cas.
- **`...switch`** expandix en la llista de fills la llista de widgets que correspon a cada estat. Així l’estat de les inscripcions ocupa només la seua part de la pantalla i la resta del compte es veu sempre.
- **La data s’escriu com a dia/mes/any** a partir dels camps de `DateTime`. Flutter també pot formatar dates amb `MaterialLocalizations`, però mentre l’aplicació no configure la localització en castellà, les escriu en anglés.
- **La cancel·lació demana confirmació**, amb etiquetes que diuen la conseqüència, com en [Diàlegs](../../../formularis-i-navegacio/navegacion/dialogos/).

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Iniciar sessió amb Ana i el taller Cerámica | El compte mostra «Todavía no te has inscrito en ningún taller». |
| Polsar **Inscribirme en «Cerámica»** | Apareix «Inscripción guardada», la llista mostra Cerámica amb «Inscrito el» i la data de hui en format dia/mes/any, i el botó es desactiva. |
| Tancar l’aplicació del tot i tornar a obrir el compte | La inscripció continua allí. |
| Tancar la sessió, entrar amb Ana triant Fotografía i inscriure’s | La llista mostra els dos tallers, el més recent primer. |
| Entrar amb Pau | La seua llista està buida: no veu les inscripcions d’Ana. |
| Cancel·lar una inscripció i triar **Mantener** | No canvia res. |
| Cancel·lar-la i confirmar | Desapareix de la llista i no torna en reiniciar. |

Continua amb [Versions i migracions](../migraciones/).
