---
title: "Estados de carga"
description: "Estados de carga, vacío y error y acciones que tardan en la tercera entrega."
sidebar:
  order: 4
---

Con los datos en un servidor o en una base de datos, cada pantalla espera. Mientras tanto, el usuario debe saber qué ocurre: si la aplicación está trabajando, si no hay datos o si algo ha fallado. Todo lo de este apartado se explica en [De memoria a almacenamiento](../../../persistencia/datos-asincronos/).

Cada ViewModel que carga datos expone un estado (cargando, datos, vacío o error) y la pantalla dibuja uno distinto para cada uno. La pantalla crea su ViewModel una sola vez y no repite la petición en cada reconstrucción ([ViewModels que cargan datos](../../../persistencia/datos-asincronos/viewmodels-que-cargan/)).

## Estados de cada pantalla

| Pantalla | Cargando | Vacío | Error |
| --- | --- | --- | --- |
| Catálogo — `/espacios` | Esqueleto con la forma de la lista. | «No hay espacios que coincidan con la búsqueda», o el mensaje equivalente si no hay ninguno. | Mensaje y **Reintentar**. |
| Detalle — `/espacios/:id` | Indicador. | «Espacio no encontrado», como en la Entrega 2. | Mensaje y **Reintentar**. |
| Mis reservas — `/reservas` | Esqueleto o indicador. | Mensaje que explica que todavía no hay reservas. | Mensaje y **Reintentar**. |
| Recordatorio — `/reservas/:id/recordatorio` | Indicador mientras lee la base de datos. | Formulario vacío para crear el recordatorio. | Mensaje y **Reintentar**. |

- El estado de error no muestra detalles técnicos; esos van a la consola con `debugPrint` ([Estados vacío y error](../../../persistencia/datos-asincronos/estados-vacio-y-error/)).
- Los estados vacío y error son componentes reutilizables, no textos repetidos en cada pantalla.
- **Reintentar** vuelve a pasar por el estado de carga, para que el usuario vea que se está intentando de nuevo.

## Recarga del catálogo

Se explica en [Recarga y tiempo límite](../../../persistencia/datos-asincronos/recarga-y-tiempo-limite/).

| Situación | Comportamiento esperado |
| --- | --- |
| Deslizar el catálogo hacia abajo | Aparece el indicador de recarga y la lista sigue visible hasta que llegan los datos nuevos. |
| La recarga falla | La lista se conserva y un aviso explica que no se ha podido actualizar. |
| Cambiar de sección y volver | El catálogo no se vuelve a cargar ni pierde su posición. |

## Acciones que tardan

Se explica en [Acciones que tardan](../../../persistencia/datos-asincronos/acciones-que-tardan/).

| Botón | Mientras trabaja | Al terminar |
| --- | --- | --- |
| Entrar — `/acceso` | Se desactiva y muestra un indicador. | Abre el destino o muestra el error junto a los campos. |
| Crear cuenta — `/registro` | Se desactiva y muestra un indicador. | Vuelve a Acceso o muestra el error. |
| Confirmar reserva — revisión | Se desactiva y muestra un indicador. | Abre la confirmación o muestra un mensaje de error. |
| Guardar recordatorio | Se desactiva y muestra un indicador. | Vuelve al detalle de la reserva o muestra un mensaje de error. |

Pulsar varias veces seguidas no repite la operación.

## Criterios comunes

- Ninguna pantalla usa `context` después de un `await` sin comprobar `mounted`.
- Ningún ViewModel avisa a sus oyentes después de haberse liberado con `dispose()`.
- Ninguna pantalla se queda cargando indefinidamente: toda petición tiene tiempo límite o termina en error.

Continúa con [Posibles ampliaciones](../ampliaciones/).
