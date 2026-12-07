---
title: "Errores habituales y comprobaciones"
sidebar:
  order: 9
---

## Errores habituales

- **Crear el `Future` dentro de `build`.** `FutureBuilder(future: repository.obtenerPlantillas(), …)` repite la petición en cada reconstrucción, por ejemplo al abrir el teclado. Crea el `Future` una vez, en el estado o en el ViewModel.
- **Crear el ViewModel en el `builder` de la ruta.** Cada reconstrucción del router crea otro ViewModel y repite la carga. La pantalla lo crea en `initState`.
- **Usar `context` después de un `await` sin comprobar `mounted`.** Si el usuario ha salido de la pantalla mientras se esperaba, la navegación o el `SnackBar` fallarán.
- **Olvidar el estado de error.** Sin `try` / `catch`, un fallo deja la pantalla cargando para siempre.
- **Vaciar la lista al recargar.** Si `recargar()` pasa por `cargando`, el contenido desaparece y vuelve a aparecer. Conserva los datos y deja que el indicador de recarga informe de la espera.
- **Permitir pulsar dos veces.** Si el botón sigue activo mientras trabaja, se repite la misma petición.

## Probar

Haz **hot restart** y comprueba:

| Situación | Resultado esperado |
| --- | --- |
| Abrir **Plantillas** | Se ve el esqueleto durante casi un segundo y después la lista. |
| Buscar `zzz` | Esqueleto y después «Ninguna plantilla coincide con la búsqueda». |
| Deslizar la lista hacia abajo | Aparece el indicador de recarga; la lista no desaparece. |
| Abrir una plantilla | Un indicador y después el editor. |
| Pulsar un botón temporal que llame a `context.go('/plantillas/99')` | Un indicador y después «No existe la plantilla 99». |
| Pulsar **Entrar** con datos correctos | El botón se desactiva y muestra un indicador hasta que se abre Mis memes. |
| Añadir un `debugPrint('Buscando usuario')` en `buscarUsuario` del repositorio y pulsar **Entrar** varias veces seguidas | En la consola aparece una sola vez. Quita después el `debugPrint`. |
| Cambiar temporalmente `espera` del servicio a 15 segundos y abrir **Plantillas** | Pasados 10 segundos, el listado muestra el error con **Reintentar** (el límite solo está en ese ViewModel). Devuelve después el valor a 800 ms. |
| `flutter analyze` | Sin errores. |

Continúa con [Preferencias](../../preferencias/).
