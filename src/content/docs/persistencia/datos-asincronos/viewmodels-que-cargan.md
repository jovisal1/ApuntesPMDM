---
title: "ViewModels que cargan datos"
sidebar:
  order: 3
---

Con el repositorio asíncrono, los ViewModels ya no pueden calcular sus datos en el constructor: un constructor no puede usar `await`. En esta página les daremos un estado de carga y un método para pedir los datos.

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

Distinguir `vacio` de `error` es importante: «ninguna plantilla coincide con la búsqueda» y «no se han podido cargar las plantillas» piden mensajes y acciones diferentes.

## El ViewModel del listado carga sus datos

Antes, `PlantillasViewModel` calculaba la lista en su constructor. Ahora tendrá un método `cargar()` que pide los datos, actualiza el estado y avisa a la vista. Por eso pasa a extender `ChangeNotifier`, igual que el ViewModel del login.

`lib/ui/plantillas/view_models/plantillas_viewmodel.dart`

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

  EstadoCarga _estado = EstadoCarga.cargando;
  List<Plantilla> _plantillas = const [];
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  List<Plantilla> get plantillas => _plantillas;

  Future<void> cargar() async {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    try {
      final todas = await _repository.obtenerPlantillas();
      final buscado = consulta.toLowerCase();
      _plantillas = List.unmodifiable(
        todas.where((p) => p.nombre.toLowerCase().contains(buscado)),
      );
      _estado = _plantillas.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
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
- **El filtro no cambia.** La búsqueda por nombre es la misma de la versión de partida; solo se aplica cuando llegan los datos.
- **`_desechado`.** Mientras esperamos, el usuario puede salir de la pantalla y el ViewModel se libera con `dispose()`. Llamar a `notifyListeners()` sobre un `ChangeNotifier` liberado es un error de programación (en modo depuración, Flutter lo detiene con una aserción), así que lo comprobamos antes de avisar.

## El ViewModel del editor

El ViewModel del editor sigue el mismo patrón. Su estado `vacio` significa «no existe ninguna plantilla con ese identificador».

`lib/ui/plantillas/view_models/detalle_plantilla_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/plantilla.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../../core/estado_carga.dart';

class DetallePlantillaViewModel extends ChangeNotifier {
  DetallePlantillaViewModel(this._repository, this.id);

  final MemesRepository _repository;

  /// Identificador recibido en la URL (`/plantillas/:id`).
  final String id;

  EstadoCarga _estado = EstadoCarga.cargando;
  Plantilla? _plantilla;
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  Plantilla? get plantilla => _plantilla;

  /// El texto del meme, en mayúsculas como en los memes clásicos.
  String textoMeme(String texto) => texto.trim().toUpperCase();

  Future<void> cargar() async {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    try {
      final plantillas = await _repository.obtenerPlantillas();
      _plantilla = plantillas.where((p) => p.id == id).firstOrNull;
      _estado = _plantilla == null ? EstadoCarga.vacio : EstadoCarga.datos;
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

## El login espera al repositorio

En `LoginViewModel`, `entrar()` pasa a ser asíncrono porque espera la búsqueda del usuario. Añadimos además `enviando`, que indica que hay una búsqueda en curso.

`lib/ui/acceso/view_models/login_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/usuario.dart';
import '../../../domain/repositories/memes_repository.dart';

class LoginViewModel extends ChangeNotifier {
  LoginViewModel(this._repository);

  final MemesRepository _repository;
  String? _error;
  bool _enviando = false;
  bool _desechado = false;

  /// Mensaje del último intento fallido, o `null`.
  String? get error => _error;
  bool get enviando => _enviando;

  String? validarApodo(String? valor) =>
      (valor == null || valor.trim().isEmpty) ? 'Escribe tu apodo' : null;

  String? validarCorreo(String? valor) {
    final correo = valor?.trim() ?? '';
    if (correo.isEmpty) return 'Escribe tu correo';
    if (!correo.contains('@')) return 'El correo no es válido';
    return null;
  }

  /// Busca al usuario. Devuelve `null` si no existe o si ha fallado.
  Future<Usuario?> entrar(String apodo, String correo) async {
    _enviando = true;
    _error = null;
    notifyListeners();
    try {
      final usuario = await _repository.buscarUsuario(apodo, correo);
      if (usuario == null) {
        _error = 'No hay ningún usuario con ese apodo y ese correo';
      }
      return usuario;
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

- **`finally`** se ejecuta siempre, tanto si `try` termina bien como si se produce un error, y también después de un `return`. Así `_enviando` vuelve a `false` en todos los casos y el botón no se queda desactivado. En [Acciones que tardan](../acciones-que-tardan/) lo usaremos para desactivar el botón **Entrar** mientras se espera.
- El mensaje de error habla con palabras del usuario. El detalle técnico va a la consola con `debugPrint`.

Como `entrar()` ahora devuelve un `Future`, el método `_entrar` de la pantalla también espera. Después del `await`, comprueba `mounted` antes de usar el resultado, como hicimos con los diálogos:

`lib/ui/acceso/ui/login_pantalla.dart` (sustituye `_entrar`)

```dart
Future<void> _entrar() async {
  if (!_formKey.currentState!.validate()) return;
  final usuario = await _viewModel.entrar(_apodo.text, _correo.text);
  if (!mounted || usuario == null) return;
  widget.onLogin(usuario);
}
```

## Quién llama a `cargar()`

Un ViewModel que carga datos debe crearse **una sola vez** por pantalla. Hasta ahora, el `builder` de cada ruta creaba el ViewModel del listado y el del editor. Con datos asíncronos eso es un problema: el router puede volver a ejecutar el `builder` en cualquier reconstrucción, y cada vez crearía un ViewModel nuevo y repetiría la petición.

Por eso, la pantalla que lo necesita lo creará en `initState`, llamará a `cargar()` y lo liberará en `dispose()`. Es el mismo patrón que ya usa `LoginPantalla`. Lo aplicaremos al listado y al editor en [Recarga y tiempo límite](../recarga-y-tiempo-limite/), donde además decidiremos qué se muestra mientras se espera.

## Comprueba los cambios

Haz **hot restart** y prueba:

| Acción | Resultado esperado en esta página |
| --- | --- |
| Entrar con `ana` y `ana@memelab.es` | Mis memes se abre tras una breve espera. |
| Abrir **Plantillas** | La lista está vacía: todavía nadie llama a `cargar()`. Lo resolvemos en [Recarga y tiempo límite](../recarga-y-tiempo-limite/). |
| `flutter analyze` | Sin errores. |

La espera ya existe, pero la interfaz todavía no la explica. Continúa con [Estados vacío y error](../estados-vacio-y-error/).
