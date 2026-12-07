---
title: "Recordar un ajust"
sidebar:
  order: 2
---

Començarem per l’interruptor **Texto en mayúsculas** d’Ajustes. Ara el seu valor viu en una variable de la pantalla, torna a estar activat cada vegada que s’obri l’aplicació i l’editor ni tan sols el consulta. En acabar esta pàgina, es conservarà i l’editor escriurà com l’usuari haja triat.

Seguirem la mateixa organització que amb les dades: el **servici** és l’únic que coneix `shared_preferences`, el **repositori** complix un contracte del domini i els **ViewModels** decidixen què mostrar.

## El servici de preferències

`lib/data/services/preferencias_service.dart`

```dart
import 'package:shared_preferences/shared_preferences.dart';

class PreferenciasService {
  PreferenciasService({SharedPreferencesAsync? preferencias})
    : _preferencias = preferencias ?? SharedPreferencesAsync();

  final SharedPreferencesAsync _preferencias;

  static const _claveMayusculas = 'texto_mayusculas';
  static const _claveBusqueda = 'ultima_busqueda_plantillas';

  Future<bool> leerMayusculas() async =>
      await _preferencias.getBool(_claveMayusculas) ?? true;

  Future<void> guardarMayusculas(bool valor) =>
      _preferencias.setBool(_claveMayusculas, valor);

  Future<String> leerUltimaBusqueda() async =>
      await _preferencias.getString(_claveBusqueda) ?? '';

  Future<void> guardarUltimaBusqueda(String valor) =>
      _preferencias.setString(_claveBusqueda, valor);
}
```

- **Les claus són constants.** Si escrivírem `'texto_mayusculas'` en diversos llocs, una errada crearia una altra preferència diferent sense que res fallara. Amb una constant privada, la clau només s’escriu una vegada.
- **`getBool` torna `bool?`.** La primera vegada que s’obri l’aplicació no hi ha cap valor guardat i el resultat és `null`. Amb `?? true` decidim el valor per defecte: majúscules, com en els mems clàssics.
- **`setBool` i `setString` tornen `Future<void>`.** L’escriptura acaba més tard; qui la cride pot esperar-la amb `await` si necessita saber que ja s’ha guardat.
- El constructor accepta un `SharedPreferencesAsync` opcional. En l’aplicació no el passem; en les proves permetria usar-ne un de simulat.

La cerca l’usarem en la pàgina següent; la deixem ja preparada.

## El contracte i el repositori

El contracte descriu els ajustos que l’aplicació pot llegir i guardar, sense mencionar el paquet.

`lib/domain/repositories/ajustes_repository.dart`

```dart
abstract class AjustesRepository {
  Future<bool> leerMayusculas();
  Future<void> guardarMayusculas(bool valor);
  Future<String> leerUltimaBusqueda();
  Future<void> guardarUltimaBusqueda(String valor);
}
```

`lib/data/repositories/ajustes_preferencias_repository.dart`

```dart
import '../../domain/repositories/ajustes_repository.dart';
import '../services/preferencias_service.dart';

class AjustesPreferenciasRepository implements AjustesRepository {
  const AjustesPreferenciasRepository(this._servicio);

  final PreferenciasService _servicio;

  @override
  Future<bool> leerMayusculas() => _servicio.leerMayusculas();

  @override
  Future<void> guardarMayusculas(bool valor) =>
      _servicio.guardarMayusculas(valor);

  @override
  Future<String> leerUltimaBusqueda() => _servicio.leerUltimaBusqueda();

  @override
  Future<void> guardarUltimaBusqueda(String valor) =>
      _servicio.guardarUltimaBusqueda(valor.trim());
}
```

Ací el repositori quasi només delega, perquè els ajustos no necessiten conversió. Tot i això, el mantenim: les pantalles dependran del contracte i no del paquet, i si demà els ajustos es guardaren en el servidor, només canviaria esta classe.

## El ViewModel d’Ajustes

`lib/ui/ajustes/view_models/ajustes_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/repositories/ajustes_repository.dart';

class AjustesViewModel extends ChangeNotifier {
  AjustesViewModel(this._ajustes);

  final AjustesRepository _ajustes;
  bool _mayusculas = true;
  bool _cargando = true;
  bool _desechado = false;

  bool get mayusculas => _mayusculas;
  bool get cargando => _cargando;

  Future<void> cargar() async {
    try {
      _mayusculas = await _ajustes.leerMayusculas();
    } catch (e) {
      // Si no se puede leer, seguimos con el valor por defecto.
      debugPrint('No se han podido leer los ajustes: $e');
    } finally {
      _cargando = false;
      if (!_desechado) notifyListeners();
    }
  }

  Future<void> cambiarMayusculas(bool valor) async {
    _mayusculas = valor;
    notifyListeners();
    await _ajustes.guardarMayusculas(valor);
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

En `cambiarMayusculas`, el ViewModel **actualitza primer la pantalla i després guarda**. L’interruptor respon a l’instant i l’escriptura acaba en segon pla. Per a un ajust com este és el més còmode; per a una operació important, com guardar un mem, esperarem que acabe abans de donar el canvi per fet.

## La pantalla d’Ajustes

La pantalla rep el repositori d’ajustos, crea el seu ViewModel en `initState` i l’allibera en `dispose`, igual que el llistat de plantilles.

`lib/ui/ajustes/ui/ajustes_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/repositories/ajustes_repository.dart';
import '../view_models/ajustes_viewmodel.dart';

class AjustesPantalla extends StatefulWidget {
  const AjustesPantalla({super.key, required this.ajustes});

  final AjustesRepository ajustes;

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
      listenable: _viewModel,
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
        ],
      ),
    ),
  );
}
```

Mentre es llig la preferència, `onChanged` val `null` i l’interruptor apareix desactivat. Així l’usuari no pot canviar-lo abans de conéixer el seu valor guardat. La lectura és tan ràpida que normalment no s’aprecia.

## L’editor usa l’ajust

L’ajust només té sentit si l’editor el respecta. El ViewModel de l’editor rebrà també el repositori d’ajustos i llegirà el valor en carregar la plantilla:

`lib/ui/plantillas/view_models/detalle_plantilla_viewmodel.dart` (fitxer complet)

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/plantilla.dart';
import '../../../domain/repositories/ajustes_repository.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../../core/estado_carga.dart';

class DetallePlantillaViewModel extends ChangeNotifier {
  DetallePlantillaViewModel(this._repository, this._ajustes, this.id);

  final MemesRepository _repository;
  final AjustesRepository _ajustes;

  /// Identificador recibido en la URL (`/plantillas/:id`).
  final String id;

  EstadoCarga _estado = EstadoCarga.cargando;
  Plantilla? _plantilla;
  bool _mayusculas = true;
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  Plantilla? get plantilla => _plantilla;

  /// Aplica el ajuste de mayúsculas al texto escrito.
  String textoMeme(String texto) =>
      _mayusculas ? texto.trim().toUpperCase() : texto.trim();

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
    try {
      _mayusculas = await _ajustes.leerMayusculas();
    } catch (e) {
      debugPrint('No se ha podido leer el ajuste: $e');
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

- **Dos `try` separats.** Si falla la lectura de l’ajust, la plantilla es mostra igualment amb el valor per defecte. Un ajust no és motiu per a deixar l’editor en estat d’error.
- **`textoMeme`** ja no convertix sempre: depén de `_mayusculas`.

En la pantalla de l’editor, afig el camp `final AjustesRepository ajustes;` amb el seu paràmetre `required this.ajustes`, importa `ajustes_repository.dart` i passa’l en crear el ViewModel:

`lib/ui/plantillas/ui/detalle_plantilla_pantalla.dart` (fragment)

```dart
DetallePlantillaViewModel _crearViewModel() =>
    DetallePlantillaViewModel(widget.repository, widget.ajustes, widget.id);
```

Gràcies a `_crearViewModel()`, és l’únic lloc on canvia la creació del ViewModel.

## Connectar el repositori

`main.dart` crea el repositori d’ajustos una sola vegada i el passa al router:

`lib/main.dart` (fragment; afig les importacions d’`AjustesPreferenciasRepository` i `PreferenciasService`)

```dart
final ajustes = AjustesPreferenciasRepository(PreferenciasService());
final router = crearRouter(
  repository: repository,
  sesion: sesion,
  ajustes: ajustes,
);
```

En `app_router.dart`, afig el paràmetre `required AjustesRepository ajustes` a `crearRouter` (amb la seua importació) i passa’l a les dos pantalles que el necessiten. En Ajustes, lleva el `const`, perquè ara el widget rep un objecte creat en arrancar:

`lib/ui/core/app_router.dart` (fragments)

```dart
// Ruta :id
builder: (context, state) => DetallePlantillaPantalla(
  repository: repository,
  ajustes: ajustes,
  id: state.pathParameters['id']!,
),

// Ruta /ajustes
builder: (context, state) => AjustesPantalla(ajustes: ajustes),
```

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Desactivar **Texto en mayúsculas** i obrir una plantilla | L’editor escriu el text tal com el teclejes. |
| Tancar l’aplicació completament i tornar a obrir Ajustes | L’interruptor continua desactivat. |
| Activar-lo i reiniciar | Apareix activat i l’editor torna a escriure en majúscules. |
| Amb l’editor obert, canviar l’ajust en la pestanya Ajustes i tornar | L’editor obert conserva el valor que va llegir en obrir-se; en obrir una altra plantilla, usa el nou. |
| Desinstal·lar l’aplicació i instal·lar-la de nou (sense còpia de seguretat d’Android activa, o amb `allowBackup="false"`) | Torna al valor per defecte: activat. |

Continua amb [Recordar l’últim filtre](../ultimo-filtro/).
