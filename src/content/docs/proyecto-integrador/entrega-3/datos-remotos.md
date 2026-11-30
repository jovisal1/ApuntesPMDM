---
title: "Datos remotos"
description: "Espacios, usuarios y reservas en un servidor local con json-server en la tercera entrega."
sidebar:
  order: 3
---

Los datos principales de la aplicación dejan de estar en memoria y pasan a un servidor: los **espacios**, los **usuarios** y las **reservas**. Así, un usuario registrado o una reserva confirmada se conservan aunque se cierre la aplicación, y los verían igual otros dispositivos conectados al mismo servidor.

El servidor será local: un archivo `db.json` servido con **json-server** en tu ordenador. Las pantallas no cambian: cada repositorio mantiene su contrato y solo cambia su implementación. Todo lo de este apartado se explica en [Datos remotos](../../../persistencia/datos-remotos/) de los apuntes.

## El servidor

- Crea una carpeta `servidor/` en el repositorio con un `db.json` que contenga tres colecciones a partir de tus datos ficticios:
  - `espacios`, con los datos que muestran el catálogo y el detalle y sus **servicios disponibles** anidados;
  - `usuarios`, con el identificador, el nombre y el correo en minúsculas (nunca contraseñas);
  - `reservas`, con el identificador del usuario y del espacio, los datos de la reserva y sus **servicios contratados** anidados, cada uno con el nombre y el precio del momento de reservar.
- Sírvelo con json-server (necesitas Node.js):

  ```bash
  npx json-server servidor/db.json
  ```

- Los comentarios y la disponibilidad pueden seguir en memoria. Servirlos también desde el servidor es una [ampliación](../ampliaciones/).
- Explica en el README cómo arrancar el servidor y qué contiene cada colección ([Preparar el servidor](../../../persistencia/datos-remotos/servidor/)).

json-server guarda en `db.json` los cambios que recibe. Conserva una copia del archivo original para poder volver a los datos de ejemplo.

## Peticiones

Las rutas exactas pueden variar; documenta en el README las que uses.

| Operación | Petición | Resultado esperado |
| --- | --- | --- |
| Catálogo | `GET /espacios` | La lista de espacios con sus servicios disponibles. |
| Detalle | `GET /espacios/:id` | Ese espacio, o `404` si no existe ([Un elemento que puede no existir](../../../persistencia/datos-remotos/consultar/#un-elemento-que-puede-no-existir)). |
| Acceso | `GET /usuarios?correo=…` | Una lista con el usuario de ese correo, o vacía. La aplicación compara además el nombre. |
| Restaurar la sesión | `GET /usuarios/:id` | El usuario, o `404` si ya no existe. |
| Registro | `GET /usuarios?correo=…` y, si no existe, `POST /usuarios` | El usuario creado, con el identificador que asigna el servidor. |
| Mis reservas | `GET /reservas?usuarioId=…` | Solo las reservas de ese usuario. |
| Detalle de una reserva | `GET /reservas/:id` | La reserva, o `404`. Si no existe o pertenece a otro usuario, la aplicación muestra «Reserva no disponible», como en la Entrega 2. |
| Confirmar una reserva | `POST /reservas` | La reserva creada, con sus servicios contratados. |

- **El correo único lo comprueba la aplicación** ([Comprobar antes de crear](../../../persistencia/datos-remotos/enviar/#comprobar-antes-de-crear)). json-server no tiene restricciones `UNIQUE`: antes de crear un usuario, busca si ya existe uno con ese correo en minúsculas y, si existe, muestra el error en el formulario.
- **La reserva y sus servicios viajan en una sola petición** ([Un elemento con sus datos relacionados](../../../persistencia/datos-remotos/enviar/#un-elemento-con-sus-datos-relacionados)). Al enviarlos juntos en el cuerpo del `POST`, el servidor guarda la reserva entera o no guarda nada; no puede quedar una reserva sin sus extras.
- **El autor de la reserva es siempre el usuario de la sesión.** El ViewModel no lo toma de ningún campo del formulario.

## Dirección del servidor

La dirección base está en **un único lugar** del código, por ejemplo una constante compartida por los servicios remotos. El README indica cuál usar en cada caso:

| Dónde se ejecuta la aplicación | Dirección base (con el puerto por defecto) |
| --- | --- |
| Emulador de Android Studio | `http://10.0.2.2:3000` |
| Genymotion | `http://10.0.3.2:3000` |
| Dispositivo físico en la misma red | `http://<IP de tu ordenador>:3000` |

El servidor usa `http`, no `https`. El paquete `http` funciona así sin cambios; si alguna parte de tu aplicación usa la red nativa de Android (por ejemplo, un `WebView`), permite `http` solo en el manifiesto de depuración ([Permisos de red en Android](../../../persistencia/datos-remotos/servidor/#permisos-de-red-en-android)).

## Servicios, DTO y repositorios

- Los **servicios remotos** (espacios, usuarios y reservas) hacen las peticiones con el paquete `http`. Son las únicas clases que conocen la dirección del servidor.
- Los **DTO** tienen un constructor `fromJson` que comprueba los campos que necesitas ([Consultar datos](../../../persistencia/datos-remotos/consultar/)) y, los que se envían, un método `toJson` ([Enviar datos](../../../persistencia/datos-remotos/enviar/)).
- Los **repositorios remotos** ([Mostrar y publicar valoraciones](../../../persistencia/datos-remotos/valoraciones/)) convierten los DTO en los modelos de dominio que ya usas (`Espacio`, `Usuario`, `Reserva`, `ServicioContratado`…) y cumplen sus contratos.
- Para mostrar una reserva, el repositorio de reservas obtiene su espacio a través del repositorio de espacios, igual que en la Entrega 1 resolvía las relaciones.
- Las pantallas y los ViewModels no importan `http` ni conocen la dirección del servidor.

## Errores de red

Cada petición tiene un tiempo límite de 10 segundos, puesto en los servicios ([Consultar datos](../../../persistencia/datos-remotos/consultar/#qué-puede-fallar)). Cualquier fallo se convierte en un estado de error comprensible; el detalle técnico solo aparece en la consola.

| Situación | Comportamiento esperado |
| --- | --- |
| Servidor parado al abrir una pantalla | Estado de error con **Reintentar**. Al arrancar el servidor y pulsar **Reintentar**, aparecen los datos. |
| Servidor parado al confirmar una reserva | La revisión muestra un mensaje de error y conserva los datos para volver a intentarlo. No se crea ninguna reserva. |
| Servidor parado al registrarse o al entrar | El formulario muestra un mensaje de error y conserva los valores. |
| El servidor tarda más de 10 segundos | Estado de error, sin esperar indefinidamente. |
| Respuesta distinta de `200` o `201`, salvo los `404` previstos | Estado de error. |
| `404` al pedir un espacio | El detalle muestra «Espacio no encontrado», como en la Entrega 2. |
| JSON con un campo obligatorio ausente o de otro tipo | Estado de error; la aplicación no se cierra. |
| Dirección base equivocada | Estado de error. Al corregirla en su único lugar, todo funciona. |

Continúa con [Estados de carga](../estados-de-carga/).
