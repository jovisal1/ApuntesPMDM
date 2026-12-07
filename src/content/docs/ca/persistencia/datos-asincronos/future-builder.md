---
title: "Alternativa: FutureBuilder"
sidebar:
  order: 8
---

Flutter inclou un widget que espera un `Future` i es reconstruïx quan canvia: **`FutureBuilder`**. És útil per a pantalles senzilles sense ViewModel, com una pantalla d’informació que llig una dada una vegada.

Este fragment és només un exemple per a comparar; **no el copies en MemeLab**: en l’aplicació usem la versió amb ViewModel dels apartats anteriors.

```dart
class _AcercaDeState extends State<AcercaDe> {
  late final Future<List<Plantilla>> _plantillas =
      widget.repository.obtenerPlantillas();

  @override
  Widget build(BuildContext context) => FutureBuilder<List<Plantilla>>(
    future: _plantillas,
    builder: (context, snapshot) {
      if (snapshot.connectionState != ConnectionState.done) {
        return const Center(child: CircularProgressIndicator());
      }
      if (snapshot.hasError) {
        return const Center(child: Text('No se han podido cargar las plantillas.'));
      }
      return Text('MemeLab tiene ${snapshot.data!.length} plantillas.');
    },
  );
}
```

- **`future`** rep el `Future` que cal esperar. Es crea en l’estat (`late final`), no dins de `build`.
- **`snapshot`** és un `AsyncSnapshot`: indica en quin punt està l’espera (`connectionState`), si hi ha dades (`hasData`, `data`) i si ha fallat (`hasError`, `error`).

| | `FutureBuilder` | ViewModel + `ListenableBuilder` |
| --- | --- | --- |
| Codi necessari | Poc | Una mica més |
| Recarregar o reintentar | Cal crear un altre `Future` i cridar `setState` | Un mètode del ViewModel |
| Temps límit, filtres, errors propis | En la pantalla | En el ViewModel |
| Provar la lògica sense interfície | Difícil | Senzill |

En MemeLab i en el projecte usarem ViewModels. Existix també `StreamBuilder`, que funciona igual que `FutureBuilder` però amb dades que arriben diverses vegades (un `Stream`). En este curs no el necessitarem.

Continua amb [Errors habituals i comprovacions](../comprobaciones/).
