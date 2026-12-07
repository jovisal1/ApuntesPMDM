---
title: "Indicadors de càrrega"
sidebar:
  order: 5
---

Per a indicar que alguna cosa s’està carregant, Flutter oferix dos indicadors de progrés:

- **`CircularProgressIndicator`**: un cercle que gira. És adequat quan no sabem quina forma tindrà el resultat o quan l’espera ocupa un espai xicotet, com un botó.
- **`LinearProgressIndicator`**: una barra horitzontal. És adequada per a indicar que s’està actualitzant una cosa que ja es veu, sense amagar-la.

Sense paràmetres, els dos giren o avancen sense fi, perquè no sabem quant en falta. S’usen així:

```dart
const Center(child: CircularProgressIndicator())
const LinearProgressIndicator()
```

Ja uses el circular en `MemeVista` mentre arriba cada imatge. L’usarem també en l’editor i en els botons que treballen.

Quan sí que sabem quina forma tindrà el contingut, com la llista de plantilles, és millor mostrar un **esquelet**: unes caixes grises en el lloc de cada fila. L’usuari veu on apareixeran les dades i la transició és més suau que un cercle que desapareix de colp. El nostre esquelet imita cada fila del llistat: un quadrat per a la miniatura i dos barres per al text.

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
        padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
        child: Row(
          children: [
            caja(56, 56),
            const SizedBox(width: 16),
            Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [caja(160, 16), const SizedBox(height: 8), caja(90, 12)],
            ),
          ],
        ),
      ),
    );
  }
}
```

- **`ListView.builder` amb `NeverScrollableScrollPhysics`**: l’esquelet ocupa el lloc de la llista, però no es desplaça, perquè no hi ha res a veure.
- **`surfaceContainerHighest`** és un color del tema un poc més fosc que el fons, així que l’esquelet també es veurà bé quan afegim el tema fosc.

Continua amb [Recàrrega i temps límit](../recarga-y-tiempo-limite/).
