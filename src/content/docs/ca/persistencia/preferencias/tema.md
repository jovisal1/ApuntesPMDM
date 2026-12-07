---
title: "Recordar el tema"
sidebar:
  order: 4
---

L’últim ajust d’este apartat afecta tota l’aplicació: el **tema** clar o fosc. És una preferència com les anteriors, però amb dos diferències:

- No la usa una sola pantalla, sinó `MaterialApp`, que està per damunt de totes.
- Cal conéixer-la **abans de dibuixar la primera pantalla**. Si la llegírem després, l’aplicació s’obriria en clar i, un instant més tard, canviaria a fosc.

Flutter ja sap dibuixar els dos temes. `MaterialApp` rep un tema clar (`theme`), un de fosc (`darkTheme`) i un **`ThemeMode`** que decidix quin usar:

| `ThemeMode` | Quin tema s’usa |
| --- | --- |
| `ThemeMode.system` | El que tinga triat el dispositiu. És el valor per defecte. |
| `ThemeMode.light` | Sempre el clar. |
| `ThemeMode.dark` | Sempre el fosc. |

Nosaltres guardarem quin dels tres ha triat l’usuari i li’l passarem a `MaterialApp`.

Fitxers d’esta pàgina:

```text
lib/
  main.dart                                              ← carrega el tema abans de runApp
  domain/models/modo_tema.dart                           ← nou
  domain/repositories/ajustes_repository.dart            ← llegir i guardar el tema
  data/services/preferencias_service.dart                ← clau modo_tema
  data/repositories/ajustes_preferencias_repository.dart ← convertix text ↔ ModoTema
  ui/core/view_models/tema_viewmodel.dart                ← nou
  ui/core/aplicacion_memelab.dart                        ← nou: MaterialApp amb els dos temes
  ui/core/app_router.dart                                ← passa el tema a Ajustes
  ui/ajustes/ui/ajustes_pantalla.dart                    ← selector de tema
```

## El model del domini

`ThemeMode` pertany a Flutter. El domini no ha de dependre de la interfície, així que definim el nostre propi `enum` amb les tres opcions:

`lib/domain/models/modo_tema.dart`

```dart
enum ModoTema { sistema, claro, oscuro }
```

## Servici, contracte i repositori

Les preferències no guarden valors d’un `enum`, però sí textos. Guardarem el **nom** del valor (`'oscuro'`) i el convertirem en llegir.

`lib/data/services/preferencias_service.dart` (afig la clau i dos mètodes)

```dart
  static const _claveTema = 'modo_tema';

  Future<String?> leerModoTema() => _preferencias.getString(_claveTema);

  Future<void> guardarModoTema(String valor) =>
      _preferencias.setString(_claveTema, valor);
```

`lib/domain/repositories/ajustes_repository.dart` (afig dos mètodes i `import '../models/modo_tema.dart';`)

```dart
  Future<ModoTema> leerModoTema();
  Future<void> guardarModoTema(ModoTema modo);
```

`lib/data/repositories/ajustes_preferencias_repository.dart` (afig dos mètodes i `import '../../domain/models/modo_tema.dart';`)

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

- **`modo.name`** torna el nom del valor com a text: `ModoTema.oscuro.name` és `'oscuro'`.
- **`ModoTema.values.asNameMap()`** crea un mapa de nom a valor: `{'sistema': ModoTema.sistema, 'claro': …}`. Si no hi ha res guardat, o el text no correspon a cap valor, el resultat és `null` i usem `ModoTema.sistema`.

Esta conversió és justament el treball del repositori: el servici només coneix textos i la resta de l’aplicació només coneix `ModoTema`.

## Un ViewModel per a tota l’aplicació

El tema no pertany a una pantalla, així que el seu ViewModel viu en `ui/core`, al costat del de la sessió, i es crea una sola vegada en `main`.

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

- **`themeMode`** traduïx el nostre `ModoTema` al `ThemeMode` que entén Flutter. És l’únic lloc on es mesclen els dos.
- **`cambiar`** avisa primer i guarda després, com l’interruptor de majúscules: el tema canvia a l’instant.
- Si la lectura falla, continuem amb `ModoTema.sistema`. Un tema no és motiu perquè l’aplicació no arranque.

## `MaterialApp` escolta el tema

`MaterialApp.router` s’ha de reconstruir quan canvia el tema. L’embolcallem en un `ListenableBuilder` dins d’un widget propi, perquè `main` continue sent curt:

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

- **`ColorScheme.fromSeed`** genera tots els colors a partir d’un. Amb `brightness: Brightness.dark` genera la versió fosca del mateix color, així que els dos temes es reconeixen com de la mateixa aplicació.
- **El router es rep ja creat.** Si el creàrem dins de `builder`, cada canvi de tema crearia un altre router i l’aplicació tornaria a la primera pantalla.

## Carregar el tema abans d’arrancar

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

- **`Future<void> main() async`**: `main` també pot ser asíncrona. Així espera `tema.cargar()` abans de cridar `runApp`, i la primera pantalla ja es dibuixa amb el tema triat.
- **`WidgetsFlutterBinding.ensureInitialized()`**: els paquets que parlen amb el sistema operatiu, com `shared_preferences`, necessiten que Flutter estiga inicialitzat. `runApp` ho fa per nosaltres, però ací els usem abans de cridar-lo.
- Mentre es llig la preferència, el sistema mostra la pantalla d’inici nativa. La lectura dura uns mil·lisegons, així que no s’aprecia.

## Triar el tema en Ajustes

En `app_router.dart`, afig el paràmetre `required TemaViewModel tema` a `crearRouter` i passa’l a la pantalla d’Ajustes:

```dart
builder: (context, state) => AjustesPantalla(ajustes: ajustes, tema: tema),
```

`AjustesPantalla` rep el tema, escolta els dos ViewModels i afig el selector al final de la llista:

`lib/ui/ajustes/ui/ajustes_pantalla.dart` (fitxer complet)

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

- **`SegmentedButton`** mostra diverses opcions excloents unides en una sola barra, com els botons de ràdio però més compactes. `selected` és un conjunt (`Set`) perquè el widget també admet selecció múltiple; ací sempre té un únic element.
- **`Listenable.merge`** combina dos `Listenable` en un: la llista es reconstruïx quan canvia qualsevol dels dos ViewModels.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Obrir Ajustes i triar **Oscuro** | Tota l’aplicació canvia al tema fosc a l’instant. |
| Tancar l’aplicació completament i tornar-la a obrir | S’obri directament en fosc, sense mostrar abans el tema clar. |
| Triar **Sistema** i canviar el mode fosc en els ajustos del dispositiu | L’aplicació seguix el dispositiu. |
| Canviar el tema amb l’editor obert en la pestanya Plantillas | El tema canvia i l’editor conserva el text: el router no s’ha tornat a crear. |

## Errors habituals

- **Carregar el tema després de `runApp`.** L’aplicació s’obri amb el tema per defecte i canvia un instant després.
- **Crear el router dins del `builder` de `ListenableBuilder`.** Cada canvi de tema perd la navegació i torna a la primera pantalla.
- **Usar `ThemeMode` en el domini o en el servici.** El domini no depén de Flutter; la conversió es fa en el ViewModel.
- **Oblidar `darkTheme`.** Sense tema fosc, `ThemeMode.dark` no té res per mostrar i l’aplicació continua en clar.

Continua amb [Dades sensibles](../../datos-sensibles/).
