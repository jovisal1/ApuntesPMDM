---
title: "Recordar l’últim filtre"
sidebar:
  order: 3
---

El llistat de tallers guarda la seua cerca en l’adreça (`/talleres?q=cer`), com vam veure en [Navegació avançada](../../../formularis-i-navegacio/navegacion-avanzada/parametros-y-datos/). Però en tancar l’aplicació, l’adreça es perd i el llistat torna a mostrar-ho tot. Ara farem que recorde l’última cerca.

La regla serà senzilla:

- Cada vegada que l’usuari busca, guardem el text, encara que estiga buit.
- Si el llistat s’obri **sense** `?q=` i hi ha una cerca guardada, naveguem a l’adreça amb eixa cerca.
- Si s’obri **amb** `?q=`, mana l’adreça: un enllaç sempre mostra el que indica.
- Si la ubicació és un **detall** (`/talleres/20`), tampoc no recuperem res. El llistat també es construïx davall del detall, encara que no es veja, i si navegara a `/talleres?q=…` trauria l’usuari del taller que ha obert.

## La pantalla rep els ajustos

El llistat necessita el repositori d’ajustos, així que el rep igual que el d’inscripcions. En `ruta_talleres.dart`, el `builder` del llistat queda així:

`lib/ui/core/ruta_talleres.dart` (fragment; afig `import '../../domain/repositories/ajustes_repository.dart';`)

```dart
builder: (context, state) => TalleresPantalla(
  repository: repository,
  ajustes: ajustes,
  consulta: state.uri.queryParameters['q'] ?? '',
  // true solo si la ubicación es el propio listado, no un detalle
  recuperarBusqueda: state.uri.path == state.matchedLocation,
),
```

`state.matchedLocation` és la part de l’adreça que correspon a esta ruta (`/talleres`), i `state.uri.path` és l’adreça completa. Només coincidixen quan no hi ha un detall damunt.

`rutaTalleres` rep també `AjustesRepository ajustes` com a paràmetre, i `crearRouter` l’hi passa en construir les rutes.

## Guardar i recuperar la cerca

En `talleres_pantalla.dart`, afig els camps `ajustes` i `recuperarBusqueda` al widget i canvia `initState` i `_buscar`:

`lib/ui/navegacion_avanzada/ui/talleres_pantalla.dart` (fragments; afig `import 'dart:async';` i `import '../../../domain/repositories/ajustes_repository.dart';`)

```dart
class TalleresPantalla extends StatefulWidget {
  const TalleresPantalla({
    super.key,
    required this.repository,
    required this.ajustes,
    required this.consulta,
    required this.recuperarBusqueda,
  });

  final InscripcionesRepository repository;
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
  _viewModel = TalleresViewModel(widget.repository, consulta: widget.consulta);
  _iniciar();
}

Future<void> _iniciar() async {
  if (widget.recuperarBusqueda && widget.consulta.isEmpty) {
    final guardada = await widget.ajustes.leerUltimaBusqueda();
    if (!mounted) return;
    if (guardada.isNotEmpty) {
      context.goNamed('talleres', queryParameters: {'q': guardada});
      return;
    }
  }
  _viewModel.cargar();
}

void _buscar(String texto) {
  final consulta = texto.trim();
  unawaited(widget.ajustes.guardarUltimaBusqueda(consulta));
  context.goNamed('talleres', queryParameters: {if (consulta.isNotEmpty) 'q': consulta});
}
```

Com funciona:

- **`initState` ja no crida `cargar()` directament.** Abans de carregar, `_iniciar` comprova si cal recuperar una cerca. Com que `initState` no pot ser `async`, l’espera va en un mètode a banda.
- **Si hi ha una cerca guardada, naveguem i no carreguem.** El router reconstruïx la pantalla amb la consulta nova, `didUpdateWidget` crea el ViewModel d’eixa cerca i el carrega. Mentrestant, el ViewModel inicial continua en l’estat `cargando` i es veu l’esquelet.
- **`mounted` després de l’`await`.** Si l’usuari ix de la pantalla mentre es llig la preferència, no naveguem.
- **`_buscar` no espera que es guarde.** La cerca es mostra de seguida i la preferència s’escriu en segon pla. **`unawaited`**, de `dart:async`, deixa clar que no esperar és una decisió i no un oblit. Si l’escriptura fallara, només es perdria la cerca guardada.
- **Una cerca buida també es guarda.** Si l’usuari esborra el filtre, la pròxima vegada veurà tots els tallers, que és el que va triar.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Buscar `cer`, tancar l’aplicació i tornar a obrir Tallers | S’obri `/talleres?q=cer`, amb el camp emplenat i només Cerámica. |
| Esborrar el text, buscar i reiniciar | Es mostren tots els tallers. |
| Amb una cerca guardada diferent, polsar un botó temporal que cride `context.go('/talleres?q=foto')` | Mana l’adreça: es busca `foto`. |
| Amb `cer` guardat, polsar un botó temporal que cride `context.go('/talleres/20')` | Es veu el detall de Cerámica; no torna al llistat. |
| Buscar `cer` i obrir un taller | El detall conserva `?q=cer`, com abans. |

## Errors habituals

- **Recuperar la cerca davall d’un detall.** Sense `recuperarBusqueda`, obrir un taller des d’un enllaç porta al llistat filtrat en lloc del taller.
- **Escriure la clau en diversos llocs.** Una errata (`ultima_busqueda` i `ultima_busqueda_taller`) crea dos preferències diferents. Usa constants en el servici.
- **Oblidar el valor per defecte.** La primera vegada no hi ha res guardat i la lectura torna `null`.
- **Guardar estructures complexes com a text.** Convertir una llista d’objectes en un `String` per a guardar-la en preferències funciona, però no permet consultar-la ni relacionar-la. Eixes dades van a la [base de dades](../../base-de-datos/).
- **Guardar dades sensibles.** Les preferències no es xifren. Ho veurem en l’apartat següent, [Dades sensibles](../../datos-sensibles/).

Continua amb [Recordar el tema](../tema/).
