---
title: "Recordar el tema"
sidebar:
  order: 4
---

El último ajuste de este apartado afecta a toda la aplicación: el **tema** claro u oscuro. Es una preferencia como las anteriores, pero con dos diferencias:

- No la usa una sola pantalla, sino `MaterialApp`, que está por encima de todas.
- Hay que conocerla **antes de dibujar la primera pantalla**. Si la leyéramos después, la aplicación se abriría en claro y, un instante más tarde, cambiaría a oscuro.

Flutter ya sabe dibujar los dos temas. `MaterialApp` recibe un tema claro (`theme`), uno oscuro (`darkTheme`) y un **`ThemeMode`** que decide cuál usar:

| `ThemeMode` | Qué tema se usa |
| --- | --- |
| `ThemeMode.system` | El que tenga elegido el dispositivo. Es el valor por defecto. |
| `ThemeMode.light` | Siempre el claro. |
| `ThemeMode.dark` | Siempre el oscuro. |

Nosotros guardaremos cuál de los tres ha elegido el usuario y se lo pasaremos a `MaterialApp`.

Archivos de esta página:

```text
lib/
  main.dart                                              ← carga el tema antes de runApp
  domain/models/modo_tema.dart                           ← nuevo
  domain/repositories/ajustes_repository.dart            ← leer y guardar el tema
  data/services/preferencias_service.dart                ← clave modo_tema
  data/repositories/ajustes_preferencias_repository.dart ← convierte texto ↔ ModoTema
  ui/core/view_models/tema_viewmodel.dart                ← nuevo
  ui/core/aplicacion_memelab.dart                        ← nuevo: MaterialApp con los dos temas
  ui/core/app_router.dart                                ← pasa el tema a Ajustes
  ui/ajustes/ui/ajustes_pantalla.dart                    ← selector de tema
```

## El modelo del dominio

`ThemeMode` pertenece a Flutter. El dominio no debe depender de la interfaz, así que definimos nuestro propio `enum` con las tres opciones:

`lib/domain/models/modo_tema.dart`

```dart
enum ModoTema { sistema, claro, oscuro }
```

## Servicio, contrato y repositorio

Las preferencias no guardan valores de un `enum`, pero sí textos. Guardaremos el **nombre** del valor (`'oscuro'`) y lo convertiremos al leer.

`lib/data/services/preferencias_service.dart` (añade la clave y dos métodos)

```dart
  static const _claveTema = 'modo_tema';

  Future<String?> leerModoTema() => _preferencias.getString(_claveTema);

  Future<void> guardarModoTema(String valor) =>
      _preferencias.setString(_claveTema, valor);
```

`lib/domain/repositories/ajustes_repository.dart` (añade dos métodos y `import '../models/modo_tema.dart';`)

```dart
  Future<ModoTema> leerModoTema();
  Future<void> guardarModoTema(ModoTema modo);
```

`lib/data/repositories/ajustes_preferencias_repository.dart` (añade dos métodos y `import '../../domain/models/modo_tema.dart';`)

```dart
  @override
  Future<ModoTema> leerModoTema() async {
    final nombre = await _servicio.leerModoTema();
    return ModoTema.values.asNameMap()[nombre] ?? ModoTema.sistema;
  }

  @override
  Future<void> guardarModoTema(ModoTema modo) =>
      _servicio.guardarModoTema(modo.name);
```

- **`modo.name`** devuelve el nombre del valor como texto: `ModoTema.oscuro.name` es `'oscuro'`.
- **`ModoTema.values.asNameMap()`** crea un mapa de nombre a valor: `{'sistema': ModoTema.sistema, 'claro': …}`. Si no hay nada guardado, o el texto no corresponde a ningún valor, el resultado es `null` y usamos `ModoTema.sistema`.

Esta conversión es justo el trabajo del repositorio: el servicio solo conoce textos y el resto de la aplicación solo conoce `ModoTema`.

## Un ViewModel para toda la aplicación

El tema no pertenece a una pantalla, así que su ViewModel vive en `ui/core`, junto al de la sesión, y se crea una sola vez en `main`.

`lib/ui/core/view_models/tema_viewmodel.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/models/modo_tema.dart';
import '../../../domain/repositories/ajustes_repository.dart';

class TemaViewModel extends ChangeNotifier {
  TemaViewModel(this._ajustes);

  final AjustesRepository _ajustes;
  ModoTema _modo = ModoTema.sistema;

  ModoTema get modo => _modo;

  ThemeMode get themeMode => switch (_modo) {
    ModoTema.sistema => ThemeMode.system,
    ModoTema.claro => ThemeMode.light,
    ModoTema.oscuro => ThemeMode.dark,
  };

  /// Lee el tema guardado. Se llama una vez, antes de runApp.
  Future<void> cargar() async {
    try {
      _modo = await _ajustes.leerModoTema();
    } catch (e) {
      debugPrint('No se ha podido leer el tema: $e');
    }
    notifyListeners();
  }

  Future<void> cambiar(ModoTema modo) async {
    _modo = modo;
    notifyListeners();
    await _ajustes.guardarModoTema(modo);
  }
}
```

- **`themeMode`** traduce nuestro `ModoTema` al `ThemeMode` que entiende Flutter. Es el único sitio donde se mezclan los dos.
- **`cambiar`** avisa primero y guarda después, como el interruptor de mayúsculas: el tema cambia al instante.
- Si la lectura falla, seguimos con `ModoTema.sistema`. Un tema no es motivo para que la aplicación no arranque.

## `MaterialApp` escucha el tema

`MaterialApp.router` tiene que reconstruirse cuando cambia el tema. Lo envolvemos en un `ListenableBuilder` dentro de un widget propio, para que `main` siga siendo corto:

`lib/ui/core/aplicacion_memelab.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import 'view_models/tema_viewmodel.dart';

class AplicacionMemeLab extends StatelessWidget {
  const AplicacionMemeLab({
    super.key,
    required this.router,
    required this.tema,
  });

  final GoRouter router;
  final TemaViewModel tema;

  @override
  Widget build(BuildContext context) => ListenableBuilder(
    listenable: tema,
    builder: (context, _) => MaterialApp.router(
      debugShowCheckedModeBanner: false,
      title: 'MemeLab',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepOrange),
      ),
      darkTheme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.deepOrange,
          brightness: Brightness.dark,
        ),
      ),
      themeMode: tema.themeMode,
      routerConfig: router,
    ),
  );
}
```

- **`ColorScheme.fromSeed`** genera todos los colores a partir de uno. Con `brightness: Brightness.dark` genera la versión oscura del mismo color, así que los dos temas se reconocen como de la misma aplicación.
- **El router se recibe ya creado.** Si lo creáramos dentro de `builder`, cada cambio de tema crearía otro router y la aplicación volvería a la primera pantalla.

## Cargar el tema antes de arrancar

`lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'data/repositories/ajustes_preferencias_repository.dart';
import 'data/repositories/memes_local_repository.dart';
import 'data/services/memes_local_service.dart';
import 'data/services/preferencias_service.dart';
import 'ui/core/aplicacion_memelab.dart';
import 'ui/core/app_router.dart';
import 'ui/core/view_models/sesion_viewmodel.dart';
import 'ui/core/view_models/tema_viewmodel.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  const repository = MemesLocalRepository(MemesLocalService());
  final sesion = SesionViewModel();
  final ajustes = AjustesPreferenciasRepository(PreferenciasService());
  final tema = TemaViewModel(ajustes);
  await tema.cargar();
  final router = crearRouter(
    repository: repository,
    sesion: sesion,
    ajustes: ajustes,
    tema: tema,
  );
  runApp(AplicacionMemeLab(router: router, tema: tema));
}
```

- **`Future<void> main() async`**: `main` también puede ser asíncrona. Así espera a `tema.cargar()` antes de llamar a `runApp`, y la primera pantalla ya se dibuja con el tema elegido.
- **`WidgetsFlutterBinding.ensureInitialized()`**: los paquetes que hablan con el sistema operativo, como `shared_preferences`, necesitan que Flutter esté inicializado. `runApp` lo hace por nosotros, pero aquí los usamos antes de llamarlo.
- Mientras se lee la preferencia, el sistema muestra la pantalla de inicio nativa. La lectura dura unos milisegundos, así que no se aprecia.

## Elegir el tema en Ajustes

En `app_router.dart`, añade el parámetro `required TemaViewModel tema` a `crearRouter` y pásalo a la pantalla de Ajustes:

```dart
builder: (context, state) => AjustesPantalla(ajustes: ajustes, tema: tema),
```

`AjustesPantalla` recibe el tema, escucha a los dos ViewModels y añade el selector al final de la lista:

`lib/ui/ajustes/ui/ajustes_pantalla.dart` (archivo completo)

```dart
import 'package:flutter/material.dart';
import '../../../domain/models/modo_tema.dart';
import '../../../domain/repositories/ajustes_repository.dart';
import '../../core/view_models/tema_viewmodel.dart';
import '../view_models/ajustes_viewmodel.dart';

class AjustesPantalla extends StatefulWidget {
  const AjustesPantalla({super.key, required this.ajustes, required this.tema});

  final AjustesRepository ajustes;
  final TemaViewModel tema;

  @override
  State<AjustesPantalla> createState() => _AjustesPantallaState();
}

class _AjustesPantallaState extends State<AjustesPantalla> {
  late final AjustesViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = AjustesViewModel(widget.ajustes)..cargar();
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Ajustes')),
    body: ListenableBuilder(
      listenable: Listenable.merge([_viewModel, widget.tema]),
      builder: (context, _) => ListView(
        children: [
          SwitchListTile(
            title: const Text('Texto en mayúsculas'),
            subtitle: const Text('Como en los memes clásicos'),
            value: _viewModel.mayusculas,
            onChanged: _viewModel.cargando
                ? null
                : _viewModel.cambiarMayusculas,
          ),
          const ListTile(title: Text('Tema')),
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 16),
            child: SegmentedButton<ModoTema>(
              segments: const [
                ButtonSegment(
                  value: ModoTema.sistema,
                  label: Text('Sistema'),
                  icon: Icon(Icons.brightness_auto),
                ),
                ButtonSegment(
                  value: ModoTema.claro,
                  label: Text('Claro'),
                  icon: Icon(Icons.light_mode),
                ),
                ButtonSegment(
                  value: ModoTema.oscuro,
                  label: Text('Oscuro'),
                  icon: Icon(Icons.dark_mode),
                ),
              ],
              selected: {widget.tema.modo},
              onSelectionChanged: (seleccion) =>
                  widget.tema.cambiar(seleccion.first),
            ),
          ),
        ],
      ),
    ),
  );
}
```

- **`SegmentedButton`** muestra varias opciones excluyentes unidas en una sola barra, como los botones de radio pero más compactos. `selected` es un conjunto (`Set`) porque el widget también admite selección múltiple; aquí siempre tiene un único elemento.
- **`Listenable.merge`** combina dos `Listenable` en uno: la lista se reconstruye cuando cambia cualquiera de los dos ViewModels.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Abrir Ajustes y elegir **Oscuro** | Toda la aplicación cambia al tema oscuro al instante. |
| Cerrar la aplicación por completo y volver a abrirla | Se abre directamente en oscuro, sin mostrar antes el tema claro. |
| Elegir **Sistema** y cambiar el modo oscuro en los ajustes del dispositivo | La aplicación sigue al dispositivo. |
| Cambiar el tema con el editor abierto en la pestaña Plantillas | El tema cambia y el editor conserva el texto: el router no se ha vuelto a crear. |

## Errores habituales

- **Cargar el tema después de `runApp`.** La aplicación se abre con el tema por defecto y cambia un instante después.
- **Crear el router dentro del `builder` de `ListenableBuilder`.** Cada cambio de tema pierde la navegación y vuelve a la primera pantalla.
- **Usar `ThemeMode` en el dominio o en el servicio.** El dominio no depende de Flutter; la conversión se hace en el ViewModel.
- **Olvidar `darkTheme`.** Sin tema oscuro, `ThemeMode.dark` no tiene nada que mostrar y la aplicación sigue en claro.

Continúa con [Datos sensibles](../../datos-sensibles/).
