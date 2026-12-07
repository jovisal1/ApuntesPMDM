---
title: "ViewModels que carreguen dades"
sidebar:
  order: 3
---

Amb el repositori asíncron, els ViewModels ja no poden calcular les seues dades en el constructor: un constructor no pot usar `await`. En esta pàgina els donarem un estat de càrrega i un mètode per a demanar les dades.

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

Distingir `vacio` d’`error` és important: «cap plantilla coincidix amb la cerca» i «no s’han pogut carregar les plantilles» demanen missatges i accions diferents.

## El ViewModel del llistat carrega les seues dades

Abans, `PlantillasViewModel` calculava la llista en el seu constructor. Ara tindrà un mètode `cargar()` que demana les dades, actualitza l’estat i avisa la vista. Per això passa a estendre `ChangeNotifier`, igual que el ViewModel del login.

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

Tres detalls d’este codi:

- **`try` / `catch`.** Si el repositori llança una excepció, la capturem i passem a l’estat `error`. Sense això, l’error es perdria i la pantalla es quedaria carregant per sempre.
- **El filtre no canvia.** La cerca per nom és la mateixa de la versió de partida; només s’aplica quan arriben les dades.
- **`_desechado`.** Mentre esperem, l’usuari pot eixir de la pantalla i el ViewModel s’allibera amb `dispose()`. Cridar `notifyListeners()` sobre un `ChangeNotifier` alliberat és un error de programació (en mode depuració, Flutter l’atura amb una asserció), així que ho comprovem abans d’avisar.

## El ViewModel de l’editor

El ViewModel de l’editor seguix el mateix patró. El seu estat `vacio` significa «no existix cap plantilla amb eixe identificador».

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

## El login espera el repositori

En `LoginViewModel`, `entrar()` passa a ser asíncron perquè espera la cerca de l’usuari. Afegim, a més, `enviando`, que indica que hi ha una cerca en curs.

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

- **`finally`** s’executa sempre, tant si `try` acaba bé com si es produïx un error, i també després d’un `return`. Així `_enviando` torna a `false` en tots els casos i el botó no es queda desactivat. En [Accions que tarden](../acciones-que-tardan/) l’usarem per a desactivar el botó **Entrar** mentre s’espera.
- El missatge d’error parla amb paraules de l’usuari. El detall tècnic va a la consola amb `debugPrint`.

Com que `entrar()` ara torna un `Future`, el mètode `_entrar` de la pantalla també espera. Després de l’`await`, comprova `mounted` abans d’usar el resultat, com vam fer amb els diàlegs:

`lib/ui/acceso/ui/login_pantalla.dart` (substituïx `_entrar`)

```dart
Future<void> _entrar() async {
  if (!_formKey.currentState!.validate()) return;
  final usuario = await _viewModel.entrar(_apodo.text, _correo.text);
  if (!mounted || usuario == null) return;
  widget.onLogin(usuario);
}
```

## Qui crida `cargar()`

Un ViewModel que carrega dades s’ha de crear **una sola vegada** per pantalla. Fins ara, el `builder` de cada ruta creava el ViewModel del llistat i el de l’editor. Amb dades asíncrones això és un problema: el router pot tornar a executar el `builder` en qualsevol reconstrucció, i cada vegada crearia un ViewModel nou i repetiria la petició.

Per això, la pantalla que el necessita el crearà en `initState`, cridarà `cargar()` i l’alliberarà en `dispose()`. És el mateix patró que ja usa `LoginPantalla`. L’aplicarem al llistat i a l’editor en [Recàrrega i temps límit](../recarga-y-tiempo-limite/), on a més decidirem què es mostra mentre s’espera.

## Comprova els canvis

Fes **hot restart** i prova:

| Acció | Resultat esperat en esta pàgina |
| --- | --- |
| Entrar amb `ana` i `ana@memelab.es` | Mis memes s’obri després d’una breu espera. |
| Obrir **Plantillas** | La llista està buida: encara ningú crida `cargar()`. Ho resolem en [Recàrrega i temps límit](../recarga-y-tiempo-limite/). |
| `flutter analyze` | Sense errors. |

L’espera ja existix, però la interfície encara no l’explica. Continua amb [Estats buit i error](../estados-vacio-y-error/).
