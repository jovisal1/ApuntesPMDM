---
title: "Recordar l’últim filtre"
sidebar:
  order: 3
---

El llistat de plantilles guarda la seua cerca en l’adreça (`/plantillas?q=fry`), com vas veure en [Paràmetres i dades](../../../formularis-i-navegacio/navegacion-avanzada/parametros-y-datos/). Però en tancar l’aplicació, l’adreça es perd i el llistat torna a mostrar-ho tot. Ara farem que recorde l’última cerca.

La regla serà senzilla:

- Cada vegada que l’usuari busca, guardem el text, encara que estiga buit.
- Si el llistat s’obri **sense** `?q=` i hi ha una cerca guardada, naveguem a l’adreça amb eixa cerca.
- Si s’obri **amb** `?q=`, mana l’adreça: un enllaç sempre mostra el que indica.
- Si la ubicació és un **editor** (`/plantillas/7`), tampoc no recuperem res. El llistat també es construïx davall de l’editor, encara que no es veja, i si navegara a `/plantillas?q=…` trauria l’usuari del mem que està creant.

## La pantalla rep els ajustos

El llistat necessita el repositori d’ajustos, així que el rep igual que el de mems. En `app_router.dart`, el `builder` del llistat queda així:

`lib/ui/core/app_router.dart` (fragment)

```dart
builder: (context, state) => PlantillasPantalla(
  repository: repository,
  ajustes: ajustes,
  consulta: state.uri.queryParameters['q'] ?? '',
  // true solo si la ubicación es el propio listado
  recuperarBusqueda: state.uri.path == state.matchedLocation,
),
```

`state.matchedLocation` és la part de l’adreça que correspon a esta ruta (`/plantillas`), i `state.uri.path` és l’adreça completa. Només coincidixen quan no hi ha un editor damunt.

## Guardar i recuperar la cerca

En `plantillas_pantalla.dart`, afig els camps `ajustes` i `recuperarBusqueda` al widget i canvia `initState` i `_buscar`:

`lib/ui/plantillas/ui/plantillas_pantalla.dart` (fragments; afig `import 'dart:async';` i `import '../../../domain/repositories/ajustes_repository.dart';`)

```dart
class PlantillasPantalla extends StatefulWidget {
  const PlantillasPantalla({
    super.key,
    required this.repository,
    required this.ajustes,
    required this.consulta,
    required this.recuperarBusqueda,
  });

  final MemesRepository repository;
  final AjustesRepository ajustes;
  final String consulta;
  final bool recuperarBusqueda;
  // ... createState como antes
}
```

```dart
@override
void initState() {
  super.initState();
  _viewModel = PlantillasViewModel(
    widget.repository,
    consulta: widget.consulta,
  );
  _iniciar();
}

Future<void> _iniciar() async {
  if (widget.recuperarBusqueda && widget.consulta.isEmpty) {
    final guardada = await widget.ajustes.leerUltimaBusqueda();
    if (!mounted) return;
    if (guardada.isNotEmpty) {
      context.goNamed('plantillas', queryParameters: {'q': guardada});
      return;
    }
  }
  _viewModel.cargar();
}

void _buscar(String texto) {
  final consulta = texto.trim();
  unawaited(widget.ajustes.guardarUltimaBusqueda(consulta));
  context.goNamed(
    'plantillas',
    queryParameters: {if (consulta.isNotEmpty) 'q': consulta},
  );
}
```

Com funciona:

- **`initState` ja no crida `cargar()` directament.** Abans de carregar, `_iniciar` comprova si cal recuperar una cerca. Com que `initState` no pot ser `async`, l’espera va en un mètode a banda.
- **Si hi ha cerca guardada, naveguem i no carreguem.** El router reconstruïx la pantalla amb la consulta nova, `didUpdateWidget` crea el ViewModel d’eixa cerca i el carrega. Mentrestant, el ViewModel inicial continua en estat `cargando` i es veu l’esquelet.
- **`mounted` després de l’`await`.** Si l’usuari ix de la pantalla mentre es llig la preferència, no naveguem.
- **`_buscar` no espera que es guarde.** La cerca es mostra de seguida i la preferència s’escriu en segon pla. **`unawaited`**, de `dart:async`, deixa clar que no esperar és una decisió i no un oblit. Si l’escriptura fallara, només es perdria la cerca guardada.
- **Una cerca buida també es guarda.** Si l’usuari esborra el filtre, la pròxima vegada veurà totes les plantilles, que és el que va triar.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Buscar `fry`, tancar l’aplicació i tornar-la a obrir | S’obri `/plantillas?q=fry`, amb el camp omplit i només Futurama Fry. |
| Esborrar el text, buscar i reiniciar | Es mostren totes les plantilles. |
| Amb una cerca guardada diferent, prémer un botó temporal que cride `context.go('/plantillas?q=brian')` | Mana l’adreça: es busca `brian`. |
| Amb `fry` guardat, prémer un botó temporal que cride `context.go('/plantillas/2')` | S’obri l’editor de Disaster Girl; no torna al llistat. |
| Buscar `fry` i obrir la plantilla | L’editor conserva `?q=fry`, com abans. |

## Errors habituals

- **Recuperar la cerca davall d’un editor.** Sense `recuperarBusqueda`, obrir una plantilla des d’un enllaç porta al llistat filtrat en lloc de a l’editor.
- **Escriure la clau en diversos llocs.** Una errada (`ultima_busqueda` i `ultima_busqueda_plantilla`) crea dos preferències diferents. Usa constants en el servici.
- **Oblidar el valor per defecte.** La primera vegada no hi ha res guardat i la lectura torna `null`.
- **Guardar estructures complexes com a text.** Convertir una llista de mems en un `String` per a guardar-la en preferències funciona, però no permet consultar-la ni relacionar-la. Eixes dades van a la [base de dades](../../base-de-datos/).
- **Guardar dades sensibles.** Les preferències no es xifren. Ho veiem en l’apartat següent, [Dades sensibles](../../datos-sensibles/).

Continua amb [Recordar el tema](../tema/).
