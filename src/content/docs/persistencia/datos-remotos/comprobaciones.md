---
title: "Errores habituales y comprobaciones"
sidebar:
  order: 6
---

Trabajar con un servidor añade fallos que no dependen del código de la aplicación: el servidor puede estar parado, la red puede no llegar o los datos pueden cambiar de formato. Estas comprobaciones repasan los dos lados.

## Errores habituales

- **Usar `localhost` en el emulador.** Para la aplicación, `localhost` es el propio teléfono. En el emulador de Android Studio, el ordenador es `10.0.2.2`.
- **Olvidar el permiso `INTERNET` en la versión publicada.** En desarrollo funciona porque está en el manifiesto de depuración, pero la aplicación instalada desde un APK de publicación no se conecta.
- **Escribir la dirección del servidor en varios sitios.** Al pasar del emulador a un teléfono habría que buscarla por todo el código. Va solo en `api_config.dart`.
- **No poner tiempo límite.** Si el servidor acepta la conexión pero no responde, la pantalla se queda cargando indefinidamente.
- **Comprobar solo que no haya excepción.** `http` no lanza ninguna excepción con un `404` o un `500`: devuelve la respuesta con ese código. Hay que comprobar `statusCode`.
- **Esperar `200` al crear.** json-server responde `201 Created` a un `POST` correcto.
- **Leer `respuesta.body` con texto en castellano.** Si el servidor no indica la codificación, las tildes salen mal. Usa `utf8.decode(respuesta.bodyBytes)`.
- **Olvidar la cabecera `Content-Type`.** El servidor no interpreta el cuerpo como JSON y la publicación se crea vacía o falla.
- **Escribir identificadores numéricos en `db.json`.** Si pones `"id": 1`, `json['id'] as String` falla. Usa texto, como hace json-server con los elementos nuevos.
- **Convertir el JSON en la pantalla.** `jsonDecode` y `fromJson` son trabajo del servicio y del DTO. La pantalla solo recibe modelos.
- **Mostrar el texto de la excepción al usuario.** `ClientException: Connection refused` no le dice nada. El mensaje explica qué ha pasado y el detalle va a la consola.

## Probar

Con json-server en marcha:

| Acción | Resultado esperado |
| --- | --- |
| Abrir el **Muro** | Un indicador y después los memes de Pau y de Ana, el más reciente primero. |
| En Mis memes, pulsar **Publicar en el muro** en un meme | El botón muestra un indicador y aparece «Publicado en el muro». |
| Abrir `servidor/db.json` | La publicación nueva está al final, con un `id` generado por json-server y tu apodo como autor. |
| Volver al Muro y deslizar hacia abajo | La publicación nueva aparece la primera. |
| Pulsar **Publicar en el muro** varias veces muy seguidas en el mismo meme | Mientras se envía, el botón está desactivado: se crea una sola publicación. |
| Vaciar la lista de `db.json` (`"publicaciones": []`), reiniciar json-server y recargar el muro | «El muro está vacío. ¡Publica el primer meme!». Recupera después los datos desde `db.inicial.json`. |
| `flutter analyze` | Sin errores. |

Con json-server parado (<kbd>Ctrl</kbd>+<kbd>C</kbd>):

| Acción | Resultado esperado |
| --- | --- |
| Abrir el Muro por primera vez | El error con **Reintentar**. En la consola aparece el detalle técnico. |
| Arrancar json-server y pulsar **Reintentar** | Aparecen las publicaciones. |
| Con el muro cargado, parar el servidor y deslizar hacia abajo | Aviso «No se ha podido actualizar el muro»; las publicaciones siguen visibles. |
| Publicar un meme | Aviso de error. El meme sigue en Mis memes. |

Cambios temporales para probar los errores (deshazlos después):

| Cambio | Resultado esperado |
| --- | --- |
| `urlBaseApi = 'http://10.0.2.2:3001'` (puerto equivocado) | Error con **Reintentar**. |
| En `db.json`, cambiar `"autor": "ana"` por `"autor": 5` y reiniciar json-server | El muro muestra el error; la aplicación no se cierra. |
| En `leerPublicaciones`, cambiar la dirección por `'$urlBaseApi/publicacions'` | Error con **Reintentar**; en la consola, `ApiException` con el código `404`. |

## Para practicar

1. Añade a cada publicación un contador de risas (`"risas": 0` en `db.json`) y un botón 😂 en el muro que lo incremente con una petición `PATCH /publicaciones/:id` y el cuerpo `{"risas": n}`. json-server responde `200` con la publicación actualizada.
2. Permite borrar tus propias publicaciones con `DELETE /publicaciones/:id`, solo cuando el autor coincide con tu apodo.

## Hasta dónde llega esta sección

Con esto has visto las cuatro formas de guardar datos: preferencias, almacenamiento seguro, base de datos local y servidor. En una aplicación real, el servidor sería un servicio propio con `https` y autenticación, o un servicio en la nube como Supabase o Firebase, que ofrecen base de datos, autenticación y SDK para Flutter. La arquitectura sería la misma: solo cambiarían los servicios y los repositorios.

Ahora pon todo esto en práctica en la [Entrega 3 del proyecto integrador](../../../proyecto-integrador/entrega-3/).
