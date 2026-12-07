---
title: "Estados vacío y error"
sidebar:
  order: 4
---

Los ViewModels ya saben esperar; ahora las pantallas tienen que explicar cada estado. Empezamos por los estados vacío y error, que aparecerán en casi todas las pestañas de MemeLab, así que los convertimos en componentes, igual que `MemeVista`.

Los dos se parecen, pero no significan lo mismo:

| | Vacío | Error |
| --- | --- | --- |
| Qué ha pasado | La carga ha ido bien, pero no hay nada que mostrar. | La carga ha fallado. |
| Qué necesita el usuario | Entender por qué no hay nada («Ninguna plantilla coincide con la búsqueda»). | Saber que no es culpa suya y poder volver a intentarlo. |
| Acción | Ninguna en el componente: la pantalla ya ofrece la suya, como cambiar la búsqueda. | Un botón **Reintentar**. |

Por eso `EstadoVacio` recibe un icono y un mensaje, y `EstadoError` recibe un mensaje y la función que se ejecuta al pulsar **Reintentar**.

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

El mensaje de error explica qué ha pasado con palabras del usuario («No se han podido cargar las plantillas»), no con el texto de la excepción. El detalle técnico, si lo necesitas, se muestra en la consola con `debugPrint`.

Los usaremos en [Recarga y tiempo límite](../recarga-y-tiempo-limite/), dentro de un `switch` sobre el estado del ViewModel.

Continúa con [Indicadores de carga](../indicadores/).
