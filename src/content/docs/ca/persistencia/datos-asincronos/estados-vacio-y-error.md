---
title: "Estats buit i error"
sidebar:
  order: 4
---

Els ViewModels ja saben esperar; ara les pantalles han d’explicar cada estat. Comencem pels estats buit i error, que apareixeran en quasi totes les pestanyes de MemeLab, així que els convertim en components, igual que `MemeVista`.

Els dos s’assemblen, però no signifiquen el mateix:

| | Buit | Error |
| --- | --- | --- |
| Què ha passat | La càrrega ha anat bé, però no hi ha res per mostrar. | La càrrega ha fallat. |
| Què necessita l’usuari | Entendre per què no hi ha res («Ninguna plantilla coincide con la búsqueda»). | Saber que no és culpa seua i poder tornar a intentar-ho. |
| Acció | Cap en el component: la pantalla ja oferix la seua, com canviar la cerca. | Un botó **Reintentar**. |

Per això `EstadoVacio` rep una icona i un missatge, i `EstadoError` rep un missatge i la funció que s’executa en prémer **Reintentar**.

`lib/ui/core/ui/estado_vacio.dart`

```dart
import 'package:flutter/material.dart';

class EstadoVacio extends StatelessWidget {
  const EstadoVacio({super.key, required this.icono, required this.mensaje});

  final IconData icono;
  final String mensaje;

  @override
  Widget build(BuildContext context) => Center(
    child: Padding(
      padding: const EdgeInsets.all(24),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(icono, size: 48, color: Theme.of(context).colorScheme.outline),
          const SizedBox(height: 12),
          Text(mensaje, textAlign: TextAlign.center),
        ],
      ),
    ),
  );
}
```

`lib/ui/core/ui/estado_error.dart`

```dart
import 'package:flutter/material.dart';

class EstadoError extends StatelessWidget {
  const EstadoError({
    super.key,
    required this.mensaje,
    required this.onReintentar,
  });

  final String mensaje;
  final VoidCallback onReintentar;

  @override
  Widget build(BuildContext context) => Center(
    child: Padding(
      padding: const EdgeInsets.all(24),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(
            Icons.cloud_off,
            size: 48,
            color: Theme.of(context).colorScheme.error,
          ),
          const SizedBox(height: 12),
          Text(mensaje, textAlign: TextAlign.center),
          const SizedBox(height: 16),
          FilledButton.icon(
            onPressed: onReintentar,
            icon: const Icon(Icons.refresh),
            label: const Text('Reintentar'),
          ),
        ],
      ),
    ),
  );
}
```

El missatge d’error explica què ha passat amb paraules de l’usuari («No se han podido cargar las plantillas»), no amb el text de l’excepció. El detall tècnic, si el necessites, es mostra en la consola amb `debugPrint`.

Els usarem en [Recàrrega i temps límit](../recarga-y-tiempo-limite/), dins d’un `switch` sobre l’estat del ViewModel.

Continua amb [Indicadors de càrrega](../indicadores/).
