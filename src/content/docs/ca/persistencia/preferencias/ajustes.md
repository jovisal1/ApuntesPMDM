---
title: "Recordar un ajust"
sidebar:
  order: 2
---

Començarem per l’interruptor **Mostrar consejos** d’Ajuda. Ara el seu valor viu en una variable de la pantalla i torna a `false` cada vegada que s’obri l’aplicació. En acabar esta pàgina, es conservarà.

Seguirem la mateixa organització que amb les dades: el **servici** és l’únic que coneix `shared_preferences`, el **repositori** complix un contracte del domini i el **ViewModel** decidix què es mostra.

## El servici de preferències

`lib/data/services/preferencias_service.dart`

```dart
import 'package:shared_preferences/shared_preferences.dart';

class PreferenciasService {
  PreferenciasService({SharedPreferencesAsync? preferencias})
    : _preferencias = preferencias ?? SharedPreferencesAsync();

  final SharedPreferencesAsync _preferencias;

  static const _claveConsejos = 'mostrar_consejos';
  static const _claveBusqueda = 'ultima_busqueda_talleres';

  Future<bool> leerMostrarConsejos() async =>
      await _preferencias.getBool(_claveConsejos) ?? false;

  Future<void> guardarMostrarConsejos(bool valor) =>
      _preferencias.setBool(_claveConsejos, valor);

  Future<String> leerUltimaBusqueda() async =>
      await _preferencias.getString(_claveBusqueda) ?? '';

  Future<void> guardarUltimaBusqueda(String valor) =>
      _preferencias.setString(_claveBusqueda, valor);
}
```

- **Les claus són constants.** Si escrivírem `'mostrar_consejos'` en diversos llocs, una errata crearia una altra preferència diferent sense que res fallara. Amb una constant privada, la clau només s’escriu una vegada.
- **`getBool` torna `bool?`.** La primera vegada que s’obri l’aplicació no hi ha cap valor guardat i el resultat és `null`. Amb `?? false` decidim el valor per defecte.
- **`setBool` i `setString` tornen `Future<void>`.** L’escriptura acaba més tard; qui la cride pot esperar-la amb `await` si necessita saber que ja s’ha guardat.
- El constructor accepta un `SharedPreferencesAsync` opcional. En l’aplicació no el passem; en les proves permetria usar-ne un de simulat.

## El contracte i el repositori

El contracte descriu els ajustos que l’aplicació pot llegir i guardar, sense esmentar el paquet.

`lib/domain/repositories/ajustes_repository.dart`

```dart
abstract class AjustesRepository {
  Future<bool> leerMostrarConsejos();
  Future<void> guardarMostrarConsejos(bool valor);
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
  Future<bool> leerMostrarConsejos() => _servicio.leerMostrarConsejos();

  @override
  Future<void> guardarMostrarConsejos(bool valor) =>
      _servicio.guardarMostrarConsejos(valor);

  @override
  Future<String> leerUltimaBusqueda() => _servicio.leerUltimaBusqueda();

  @override
  Future<void> guardarUltimaBusqueda(String valor) =>
      _servicio.guardarUltimaBusqueda(valor.trim());
}
```

Ací el repositori quasi només delega, perquè els ajustos no necessiten conversió. Tot i això, el mantenim: les pantalles dependran del contracte i no del paquet, i si demà els ajustos es guardaren en el servidor, només canviaria esta classe.

## El ViewModel d’Ajuda

`lib/ui/navegacion_avanzada/view_models/ayuda_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/repositories/ajustes_repository.dart';

class AyudaViewModel extends ChangeNotifier {
  AyudaViewModel(this._ajustes);

  final AjustesRepository _ajustes;
  bool _mostrarConsejos = false;
  bool _cargando = true;
  bool _desechado = false;

  bool get mostrarConsejos => _mostrarConsejos;
  bool get cargando => _cargando;

  Future<void> cargar() async {
    try {
      _mostrarConsejos = await _ajustes.leerMostrarConsejos();
    } catch (e) {
      // Si no se puede leer, seguimos con el valor por defecto.
      debugPrint('No se han podido leer los ajustes: $e');
    } finally {
      _cargando = false;
      if (!_desechado) notifyListeners();
    }
  }

  Future<void> cambiarMostrarConsejos(bool valor) async {
    _mostrarConsejos = valor;
    notifyListeners();
    await _ajustes.guardarMostrarConsejos(valor);
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

En `cambiarMostrarConsejos`, el ViewModel **actualitza primer la pantalla i després guarda**. L’interruptor respon a l’instant i l’escriptura acaba en segon pla. Per a un ajust com este és el més còmode; per a una operació important, com confirmar una reserva, esperaríem que acabara abans de donar el canvi per fet.

## La pantalla d’Ajuda

La pantalla rep el repositori d’ajustos, crea el seu ViewModel en `initState` i l’allibera en `dispose`, igual que el llistat de tallers.

`lib/ui/navegacion_avanzada/ui/ayuda_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../domain/repositories/ajustes_repository.dart';
import '../view_models/ayuda_viewmodel.dart';

class AyudaPantalla extends StatefulWidget {
  const AyudaPantalla({super.key, required this.ajustes});

  final AjustesRepository ajustes;

  @override
  State<AyudaPantalla> createState() => _AyudaPantallaState();
}

class _AyudaPantallaState extends State<AyudaPantalla> {
  late final AyudaViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = AyudaViewModel(widget.ajustes)..cargar();
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: const Text('Ayuda'),
      actions: [
        IconButton(
          tooltip: 'Catálogo',
          icon: const Icon(Icons.home_outlined),
          onPressed: () => context.go('/'),
        ),
      ],
    ),
    body: ListenableBuilder(
      listenable: _viewModel,
      builder: (context, _) => ListView(
        children: [
          SwitchListTile(
            title: const Text('Mostrar consejos'),
            value: _viewModel.mostrarConsejos,
            onChanged: _viewModel.cargando ? null : _viewModel.cambiarMostrarConsejos,
          ),
          if (_viewModel.mostrarConsejos)
            const Padding(
              padding: EdgeInsets.all(16),
              child: Text('Elige un taller para consultar su detalle.'),
            ),
        ],
      ),
    ),
  );
}
```

Mentre es llig la preferència, `onChanged` val `null` i l’interruptor apareix desactivat. Així l’usuari no pot canviar-lo abans de conéixer el seu valor guardat. La lectura és tan ràpida que normalment no s’aprecia.

## Connectar el repositori

`main.dart` crea el repositori d’ajustos una sola vegada i el passa al router, igual que el d’inscripcions:

```dart
final ajustes = AjustesPreferenciasRepository(PreferenciasService());
final router = crearRouter(repository, sesion, ajustes);
```

En `app_router.dart`, afig el paràmetre `AjustesRepository ajustes` a `crearRouter` i passa’l en la ruta `/ayuda` de la branca de la barra inferior. Lleva el `const`, perquè ara el widget rep un objecte creat en arrancar:

```dart
builder: (context, state) => AyudaPantalla(ajustes: ajustes),
```

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Activar **Mostrar consejos** i tornar al catàleg | En obrir Ajuda de nou, l’interruptor continua activat. |
| Activar l’interruptor, tancar l’aplicació del tot i tornar-la a obrir | Continua activat. |
| Desactivar-lo i reiniciar | Apareix desactivat. |
| Desinstal·lar l’aplicació i instal·lar-la de nou (sense còpia de seguretat d’Android activa, o amb `allowBackup="false"`) | Torna al valor per defecte: desactivat. |

Continua amb [Recordar l’últim filtre](../ultimo-filtro/).
