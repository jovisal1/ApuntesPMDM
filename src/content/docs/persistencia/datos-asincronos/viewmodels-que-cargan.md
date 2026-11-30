---
title: "ViewModels que cargan datos"
sidebar:
  order: 3
---

Con el repositorio asíncrono, los ViewModels ya no pueden calcular sus datos en el constructor. En esta página les daremos un estado de carga y un método para pedir los datos.

## Un estado para cada momento de la carga

Mientras se espera un dato, una pantalla puede estar en cuatro situaciones distintas. Las representamos con un `enum` que compartirán todos los ViewModels:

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

Distinguir `vacio` de `error` es importante: «no hay talleres que coincidan con la búsqueda» y «no se han podido cargar los talleres» piden mensajes y acciones diferentes.

## El ViewModel del listado carga sus datos

Antes, `TalleresViewModel` calculaba la lista en su constructor. Ahora tendrá un método `cargar()` que pide los datos, actualiza el estado y avisa a la vista. Por eso pasa a extender `ChangeNotifier`, igual que el ViewModel del formulario.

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

Tres detalles de este código:

- **`try` / `catch`.** Si el repositorio lanza una excepción, la capturamos y pasamos al estado `error`. Sin ella, el error se perdería y la pantalla se quedaría cargando para siempre.
- **El filtro no cambia.** La búsqueda por título es la misma de [Navegación avanzada](../../../formularis-i-navegacio/navegacion-avanzada/parametros-y-datos/); solo se aplica cuando llegan los datos.
- **`_desechado`.** Mientras esperamos, el usuario puede salir de la pantalla y el ViewModel se libera con `dispose()`. Llamar a `notifyListeners()` sobre un `ChangeNotifier` liberado es un error de programación (en modo depuración, Flutter lo detiene con una aserción), así que lo comprobamos antes de avisar.

## El detalle y el formulario

El ViewModel del detalle sigue el mismo patrón. Su estado `vacio` significa «no existe ningún taller con ese identificador».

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

En el ViewModel del formulario cambian dos cosas: los talleres del desplegable se cargan con un método, y `login()` pasa a ser asíncrono porque espera la búsqueda del usuario. Sustituye estas partes de `InscripcionViewModel`; el resto del archivo no cambia.

`lib/ui/inscripcion/view_models/inscripcion_viewmodel.dart` (fragmentos; añade también `import '../../core/estado_carga.dart';`)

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

`enviando` indica que hay una búsqueda en curso. El bloque **`finally`** se ejecuta siempre, tanto si `try` termina bien como si se produce un error, y también después de un `return`: así `_enviando` vuelve a `false` en todos los casos y el botón no se queda desactivado. En [Acciones que tardan](../acciones-que-tardan/) lo usaremos para desactivar el botón **Login** mientras se espera.

## Quién llama a `cargar()`

Un ViewModel que carga datos debe crearse **una sola vez** por pantalla. Si lo creáramos dentro de `build` o en el `builder` de una ruta, cada reconstrucción crearía otro ViewModel y repetiría la petición.

Por eso, la pantalla que lo necesita lo crea en `initState`, llama a `cargar()` y lo libera en `dispose()`. Es el mismo patrón que ya usaban `InscripcionEjemploPantalla` y `LoginRutaPantalla` con el formulario. En las dos, añade la carga al crear el ViewModel. Cada una obtiene el repositorio de una forma distinta:

`lib/ui/inscripcion/ui/login_ruta_pantalla.dart` (fragmento): recibe el repositorio desde la ruta.

```dart
@override
void initState() {
  super.initState();
  _viewModel = InscripcionViewModel(widget.repository)..cargarTalleres();
}
```

`lib/ui/inscripcion/ui/inscripcion_ejemplo_pantalla.dart` (fragmento): crea el repositorio ella misma.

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

El operador de cascada (`..`) llama a `cargarTalleres()` sobre el objeto recién creado, y a `_viewModel` se le asigna el propio objeto. No esperamos con `await`: la pantalla se dibuja enseguida y se actualizará cuando lleguen los talleres.

Como el login ahora devuelve un `Future`, el método `_login` de la pantalla también espera. Después del `await`, comprueba `mounted` antes de usar `context`, como hicimos con los diálogos:

```dart
Future<void> _login() async {
  // ... validación del Form como antes
  final resultado = await widget.viewModel.login();
  if (!mounted || resultado == null) return;
  widget.onLogin(resultado);
}
```

Las pantallas del listado y del detalle seguirán este mismo patrón en [Recarga y tiempo límite](../recarga-y-tiempo-limite/), donde además decidiremos qué se muestra mientras se espera.

## Comprueba los cambios

Haz **hot restart** y abre las tres demostraciones:

| Acción | Resultado esperado en esta página |
| --- | --- |
| Abrir el formulario de inscripción | Durante casi un segundo, el desplegable de talleres está vacío; después aparecen las opciones. |
| Pulsar **Login** con datos correctos | La ficha se abre tras una breve espera. |
| Abrir **Talleres con go_router** | El listado muestra «No hay talleres para esta búsqueda» y el detalle «No existe el taller 20»: todavía nadie llama a `cargar()`. Lo resolvemos en [Recarga y tiempo límite](../recarga-y-tiempo-limite/). |
| `flutter analyze` | Sin errores. |

La espera ya existe, pero la interfaz todavía no la explica. Durante casi un segundo el usuario ve una lista vacía y no sabe si la aplicación está trabajando, si no hay datos o si algo ha fallado. Continúa con [Estados vacío y error](../estados-vacio-y-error/).
