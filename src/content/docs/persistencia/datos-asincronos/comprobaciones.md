---
title: "Errores habituales y comprobaciones"
sidebar:
  order: 9
---

## Errores habituales

- **Crear el `Future` dentro de `build`.** `FutureBuilder(future: repository.obtenerTalleres(), …)` repite la petición en cada reconstrucción, por ejemplo al abrir el teclado. Crea el `Future` una vez, en el estado o en el ViewModel.
- **Usar `context` después de un `await` sin comprobar `mounted`.** Si el usuario ha salido de la pantalla mientras se esperaba, la navegación o el `SnackBar` fallarán.
- **Olvidar el estado de error.** Sin `try` / `catch`, un fallo deja la pantalla cargando para siempre.
- **Vaciar la lista al recargar.** Si `recargar()` pasa por `cargando`, el contenido desaparece y vuelve a aparecer. Conserva los datos y deja que el indicador de recarga informe de la espera.
- **Permitir pulsar dos veces.** Si el botón sigue activo mientras se envía, se pueden crear dos registros iguales.

## Probar

Haz **hot restart** y comprueba:

| Situación | Resultado esperado |
| --- | --- |
| Abrir **Talleres con go_router** | Se ve el esqueleto durante casi un segundo y después la lista. |
| Buscar `zzz` | Esqueleto y después «No hay talleres para esta búsqueda». |
| Deslizar la lista hacia abajo | Aparece el indicador de recarga; la lista no desaparece. |
| Pulsar un botón temporal que llame a `context.go('/talleres/999')` | Un indicador y después «No existe el taller 999». |
| Abrir un taller desde la lista | Un indicador y después el título del taller. |
| Abrir el formulario de inscripción | Una barra de progreso bajo el desplegable y después las opciones. |
| Pulsar **Login** con datos correctos | El botón se desactiva y muestra un indicador hasta que se abre la ficha. |
| Añadir un `debugPrint('Buscando usuario')` en `buscarUsuario` del repositorio y pulsar **Login** varias veces seguidas | En la consola aparece una sola vez. Quita después el `debugPrint`. |
| Cambiar temporalmente `espera` del servicio a 15 segundos y abrir **Talleres con go_router** | Pasados 10 segundos, el listado muestra el error con **Reintentar** (el límite solo está en ese ViewModel). Devuelve después el valor a 800 ms. |

Continúa con [Preferencias](../../preferencias/).

