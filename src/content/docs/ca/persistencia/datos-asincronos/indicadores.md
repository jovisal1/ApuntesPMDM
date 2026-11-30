---
title: "Indicadors de càrrega"
sidebar:
  order: 5
---

Per a indicar que alguna cosa s’està carregant, Flutter oferix dos indicadors de progrés:

- **`CircularProgressIndicator`**: un cercle que gira. És adequat quan no sabem quina forma tindrà el resultat o quan l’espera ocupa un espai xicotet, com un botó.
- **`LinearProgressIndicator`**: una barra horitzontal. És adequada per a indicar que s’està actualitzant alguna cosa que ja es veu, sense amagar-la.

Sense paràmetres, els dos giren o avancen sense fi, perquè no sabem quant falta. S’usen així:

```dart
const Center(child: CircularProgressIndicator())
const LinearProgressIndicator()
```

Usarem el circular en el detall d’un taller i en els botons que treballen, i la barra davall del desplegable del formulari.

Quan sí que sabem quina forma tindrà el contingut, com una llista, és millor mostrar un **esquelet**: unes caixes grises en el lloc de cada fila. L’usuari veu on apareixeran les dades i la transició és més suau que un cercle que desapareix de colp.

`lib/ui/core/ui/lista_esqueleto.dart`

```dart
import 'package:flutter/material.dart';

class ListaEsqueleto extends StatelessWidget {
  const ListaEsqueleto({super.key, this.filas = 6});

  final int filas;

  @override
  Widget build(BuildContext context) {
    final color = Theme.of(context).colorScheme.surfaceContainerHighest;
    Widget caja(double ancho, double alto) => Container(
      width: ancho,
      height: alto,
      decoration: BoxDecoration(
        color: color,
        borderRadius: BorderRadius.circular(6),
      ),
    );
    return ListView.builder(
      physics: const NeverScrollableScrollPhysics(),
      itemCount: filas,
      itemBuilder: (context, index) => Padding(
        padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [caja(180, 16), const SizedBox(height: 8), caja(110, 12)],
        ),
      ),
    );
  }
}
```

- **`ListView.builder` amb `NeverScrollableScrollPhysics`**: l’esquelet ocupa el lloc de la llista, però no es desplaça, perquè no hi ha res a veure.
- **`surfaceContainerHighest`** és un color del tema un poc més fosc que el fons, així que l’esquelet també es veu bé en el tema fosc.

Continua amb [Recàrrega i temps límit](../recarga-y-tiempo-limite/).
