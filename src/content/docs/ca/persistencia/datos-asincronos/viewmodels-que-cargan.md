---
title: "ViewModels que carreguen dades"
sidebar:
  order: 3
---

Amb el repositori asíncron, els ViewModels ja no poden calcular les seues dades en el constructor. En esta pàgina els donarem un estat de càrrega i un mètode per a demanar les dades.

## Un estat per a cada moment de la càrrega

Mentre s’espera una dada, una pantalla pot estar en quatre situacions diferents. Les representem amb un `enum` que compartiran tots els ViewModels:

`lib/ui/core/estado_carga.dart`

```dart
/// Situación de una pantalla que obtiene datos.
enum EstadoCarga {
  /// La petición está en curso.
  cargando,

  /// Hay datos que mostrar.
  datos,

  /// La petición ha terminado bien, pero no hay ningún resultado.
  vacio,

  /// La petición ha fallado.
  error,
}
```

Distingir `vacio` d’`error` és important: «no hi ha tallers que coincidisquen amb la cerca» i «no s’han pogut carregar els tallers» demanen missatges i accions diferents.

## El ViewModel del llistat carrega les seues dades

Abans, `TalleresViewModel` calculava la llista en el seu constructor. Ara tindrà un mètode `cargar()` que demana les dades, actualitza l’estat i avisa la vista. Per això passa a estendre `ChangeNotifier`, igual que el ViewModel del formulari.

`lib/ui/navegacion_avanzada/view_models/talleres_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/taller.dart';
import '../../../domain/repositories/inscripciones_repository.dart';
import '../../core/estado_carga.dart';

class TalleresViewModel extends ChangeNotifier {
  TalleresViewModel(this._repository, {String consulta = ''})
    : consulta = consulta.trim();

  final InscripcionesRepository _repository;

  /// Texto de búsqueda recibido en `?q=`. Vacío si no hay filtro.
  final String consulta;

  EstadoCarga _estado = EstadoCarga.cargando;
  List<Taller> _talleres = const [];
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  List<Taller> get talleres => _talleres;

  Future<void> cargar() async {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    try {
      final todos = await _repository.obtenerTalleres();
      final buscado = consulta.toLowerCase();
      _talleres = List.unmodifiable(
        todos.where((t) => t.titulo.toLowerCase().contains(buscado)),
      );
      _estado = _talleres.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (_) {
      _estado = EstadoCarga.error;
    }
    if (!_desechado) notifyListeners();
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

Tres detalls d’este codi:

- **`try` / `catch`.** Si el repositori llança una excepció, la capturem i passem a l’estat `error`. Sense això, l’error es perdria i la pantalla es quedaria carregant per sempre.
- **El filtre no canvia.** La cerca per títol és la mateixa de [Navegació avançada](../../../formularis-i-navegacio/navegacion-avanzada/parametros-y-datos/); només s’aplica quan arriben les dades.
- **`_desechado`.** Mentre esperem, l’usuari pot eixir de la pantalla i el ViewModel s’allibera amb `dispose()`. Cridar `notifyListeners()` sobre un `ChangeNotifier` alliberat és un error de programació (en mode depuració, Flutter l’atura amb una asserció), així que ho comprovem abans d’avisar.

## El detall i el formulari

El ViewModel del detall seguix el mateix patró. El seu estat `vacio` significa «no existix cap taller amb eixe identificador».

`lib/ui/navegacion_avanzada/view_models/detalle_taller_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/taller.dart';
import '../../../domain/repositories/inscripciones_repository.dart';
import '../../core/estado_carga.dart';

class DetalleTallerViewModel extends ChangeNotifier {
  DetalleTallerViewModel(this._repository, this.id);

  final InscripcionesRepository _repository;

  /// Identificador recibido en la URL (`/talleres/:id`).
  final String id;

  EstadoCarga _estado = EstadoCarga.cargando;
  Taller? _taller;
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  Taller? get taller => _taller;

  Future<void> cargar() async {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    try {
      final talleres = await _repository.obtenerTalleres();
      _taller = talleres.where((t) => t.id == id).firstOrNull;
      _estado = _taller == null ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (_) {
      _estado = EstadoCarga.error;
    }
    if (!_desechado) notifyListeners();
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

En el ViewModel del formulari canvien dos coses: els tallers del desplegable es carreguen amb un mètode, i `login()` passa a ser asíncron perquè espera la cerca de l’usuari. Substituïx estes parts d’`InscripcionViewModel`; la resta del fitxer no canvia.

`lib/ui/inscripcion/view_models/inscripcion_viewmodel.dart` (fragments; afig també `import '../../core/estado_carga.dart';`)

```dart
class InscripcionViewModel extends ChangeNotifier {
  InscripcionViewModel(this._repository);

  final InscripcionesRepository _repository;
  List<Taller> _talleres = const [];
  EstadoCarga _estadoTalleres = EstadoCarga.cargando;
  bool _enviando = false;
  bool _desechado = false;
  // ... _nombre, _correo, _tallerId, _recordatorio y _error como antes

  List<Taller> get talleres => _talleres;
  EstadoCarga get estadoTalleres => _estadoTalleres;
  bool get enviando => _enviando;

  Future<void> cargarTalleres() async {
    _estadoTalleres = EstadoCarga.cargando;
    notifyListeners();
    try {
      _talleres = await _repository.obtenerTalleres();
      _estadoTalleres =
          _talleres.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (_) {
      _estadoTalleres = EstadoCarga.error;
    }
    if (!_desechado) notifyListeners();
  }

  Future<DatosAcceso?> login() async {
    if (validarNombre(_nombre) != null ||
        validarCorreo(_correo) != null ||
        validarTaller(_tallerId) != null) {
      _error = 'Revisa el nombre, el correo y el taller';
      notifyListeners();
      return null;
    }
    _enviando = true;
    _error = null;
    notifyListeners();
    try {
      final usuario = await _repository.buscarUsuario(_nombre, _correo);
      if (usuario == null) {
        _error = 'No hay un usuario de ejemplo con ese nombre y correo';
        return null;
      }
      return DatosAcceso(
        usuario: usuario,
        taller: _talleres.firstWhere((t) => t.id == _tallerId),
        recordatorio: _recordatorio,
      );
    } catch (e) {
      debugPrint('No se ha podido buscar el usuario: $e');
      _error = 'No se ha podido comprobar el acceso. Inténtalo de nuevo.';
      return null;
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

`enviando` indica que hi ha una cerca en curs. El bloc **`finally`** s’executa sempre, tant si `try` acaba bé com si es produïx un error, i també després d’un `return`: així `_enviando` torna a `false` en tots els casos i el botó no es queda desactivat. En [Accions que tarden](../acciones-que-tardan/) l’usarem per a desactivar el botó **Login** mentre s’espera.

## Qui crida `cargar()`

Un ViewModel que carrega dades s’ha de crear **una sola vegada** per pantalla. Si el creàrem dins de `build` o en el `builder` d’una ruta, cada reconstrucció crearia un altre ViewModel i repetiria la petició.

Per això, la pantalla que el necessita el crea en `initState`, crida `cargar()` i l’allibera en `dispose()`. És el mateix patró que ja usaven `InscripcionEjemploPantalla` i `LoginRutaPantalla` amb el formulari. En les dos, afig la càrrega en crear el ViewModel. Cada una obté el repositori d’una manera diferent:

`lib/ui/inscripcion/ui/login_ruta_pantalla.dart` (fragment): rep el repositori des de la ruta.

```dart
@override
void initState() {
  super.initState();
  _viewModel = InscripcionViewModel(widget.repository)..cargarTalleres();
}
```

`lib/ui/inscripcion/ui/inscripcion_ejemplo_pantalla.dart` (fragment): crea el repositori ella mateixa.

```dart
@override
void initState() {
  super.initState();
  final repository = InscripcionesLocalRepository(
    const InscripcionesLocalService(),
  );
  _viewModel = InscripcionViewModel(repository)..cargarTalleres();
}
```

L’operador de cascada (`..`) crida `cargarTalleres()` sobre l’objecte acabat de crear, i a `_viewModel` s’assigna el mateix objecte. No esperem amb `await`: la pantalla es dibuixa de seguida i s’actualitzarà quan arriben els tallers.

Com que el login ara torna un `Future`, el mètode `_login` de la pantalla també espera. Després de l’`await`, comprova `mounted` abans d’usar `context`, com vam fer amb els diàlegs:

```dart
Future<void> _login() async {
  // ... validación del Form como antes
  final resultado = await widget.viewModel.login();
  if (!mounted || resultado == null) return;
  widget.onLogin(resultado);
}
```

Les pantalles del llistat i del detall seguiran este mateix patró en [Recàrrega i temps límit](../recarga-y-tiempo-limite/), on a més decidirem què es mostra mentre s’espera.

## Comprova els canvis

Fes **hot restart** i obri les tres demostracions:

| Acció | Resultat esperat en esta pàgina |
| --- | --- |
| Obrir el formulari d’inscripció | Durant quasi un segon, el desplegable de tallers està buit; després apareixen les opcions. |
| Polsar **Login** amb dades correctes | La fitxa s’obri després d’una breu espera. |
| Obrir **Talleres con go_router** | El llistat mostra «No hay talleres para esta búsqueda» i el detall «No existe el taller 20»: encara ningú no crida `cargar()`. Ho resolem en [Recàrrega i temps límit](../recarga-y-tiempo-limite/). |
| `flutter analyze` | Sense errors. |

L’espera ja existix, però la interfície encara no l’explica. Durant quasi un segon l’usuari veu una llista buida i no sap si l’aplicació està treballant, si no hi ha dades o si alguna cosa ha fallat. Continua amb [Estats buit i error](../estados-vacio-y-error/).
