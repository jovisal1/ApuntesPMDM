---
title: "Indicadores de carga"
sidebar:
  order: 5
---

Para indicar que algo se está cargando, Flutter ofrece dos indicadores de progreso:

- **`CircularProgressIndicator`**: un círculo que gira. Es adecuado cuando no sabemos qué forma tendrá el resultado o cuando la espera ocupa un espacio pequeño, como un botón.
- **`LinearProgressIndicator`**: una barra horizontal. Es adecuada para indicar que se está actualizando algo que ya se ve, sin ocultarlo.

Sin parámetros, los dos giran o avanzan sin fin, porque no sabemos cuánto falta. Se usan así:

```dart
const Center(child: CircularProgressIndicator())
const LinearProgressIndicator()
```

Ya usas el circular en `MemeVista` mientras llega cada imagen. Lo usaremos también en el editor y en los botones que trabajan.

Cuando sí sabemos qué forma tendrá el contenido, como la lista de plantillas, es mejor mostrar un **esqueleto**: unas cajas grises en el lugar de cada fila. El usuario ve dónde aparecerán los datos y la transición es más suave que un círculo que desaparece de golpe. Nuestro esqueleto imita cada fila del listado: un cuadrado para la miniatura y dos barras para el texto.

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

- **`ListView.builder` con `NeverScrollableScrollPhysics`**: el esqueleto ocupa el sitio de la lista, pero no se desplaza, porque no hay nada que ver.
- **`surfaceContainerHighest`** es un color del tema un poco más oscuro que el fondo, así que el esqueleto también se verá bien cuando añadamos el tema oscuro.

Continúa con [Recarga y tiempo límite](../recarga-y-tiempo-limite/).
