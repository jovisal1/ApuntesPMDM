---
title: "Persistencia"
description: "Guardar datos entre ejecuciones en Flutter con un proyecto nuevo, MemeLab: preferencias, datos sensibles, base de datos local y datos remotos."
sidebar:
  label: "Introducción"
  order: 1
---

Hasta ahora, los datos de nuestras aplicaciones vivían **en memoria**: los repositorios devolvían listas escritas en el código y todo lo que el usuario creaba desaparecía al cerrar la aplicación. En esta sección aprenderás a **persistir** datos, es decir, a conservarlos entre ejecuciones, ya sea en el propio dispositivo o en un servidor.

Para practicarlo construiremos una aplicación nueva, **MemeLab**: eliges una plantilla de meme, escribes el texto de arriba y el de abajo, guardas tus creaciones y las publicas en un muro que comparte toda la clase. Empezarás con una versión que funciona en memoria y, apartado a apartado, harás que recuerde cada dato en el sitio adecuado.

![Mapa de MemeLab: la barra inferior tiene cuatro pestañas (Plantillas con su editor, Muro, Mis memes protegida por Login y Ajustes). Debajo, dónde se guarda cada dato al terminar la sección: el ajuste de mayúsculas, la última búsqueda y el tema en shared_preferences; la sesión en flutter_secure_storage; usuarios, plantillas y memes en SQLite; y las publicaciones del muro en json-server.](../../../assets/persistencia/memelab-mapa-es.svg)

:::note[Dónde ejecutar los ejemplos]
En esta sección ejecutaremos la aplicación en un **emulador Android** o en un **dispositivo físico**, no en Chrome. La base de datos local que usaremos (`sqflite`) no funciona en la web sin configuración adicional. Si lo necesitas, repasa [Preparación del entorno](../introduccion-a-flutter/preparacion-del-entorno/).
:::

## Qué significa persistir

Piensa en una libreta y en una pizarra. Lo que escribes en la pizarra (la memoria) es rápido de consultar, pero se borra al terminar la clase. Lo que escribes en la libreta (el almacenamiento) sigue ahí al día siguiente, aunque tardas un poco más en encontrarlo.

Esa diferencia tiene dos consecuencias que aparecerán en toda la sección:

- **Los datos ya no están disponibles al instante.** Leer del disco o pedirlos a un servidor lleva tiempo, así que los repositorios devolverán un `Future` y las pantallas tendrán que mostrar algo mientras esperan.
- **Las operaciones pueden fallar.** El servidor puede no responder o el formato de los datos puede no ser el esperado. La aplicación debe explicar el problema y permitir reintentar.

## Cómo elegir dónde guardar cada dato

No todos los datos se guardan igual. Antes de elegir una herramienta, hazte estas preguntas sobre el dato:

| Pregunta | Si la respuesta es sí… |
| --- | --- |
| ¿Es un valor simple, como un ajuste o un filtro? | Preferencias clave-valor. |
| ¿Es sensible, como un identificador de sesión o un token? | Almacenamiento seguro. |
| ¿Son registros relacionados que hay que consultar, filtrar u ordenar? | Base de datos local. |
| ¿Lo comparten varios usuarios o dispositivos? | Servidor remoto (API o servicio en la nube). |

En MemeLab usaremos una herramienta para cada caso:

| Tipo de dato | Ejemplo en MemeLab | Paquete |
| --- | --- | --- |
| Preferencias | Texto en mayúsculas, última búsqueda de plantillas, tema | `shared_preferences` |
| Datos sensibles | Identificador de la sesión iniciada | `flutter_secure_storage` |
| Registros relacionados | Los memes que crea cada usuario a partir de las plantillas | `sqflite` |
| Datos compartidos | Las publicaciones del muro de la clase | `http` |

:::caution[Guardar no es autenticar]
Guardar el correo o el identificador de un usuario en el dispositivo permite recordarlo, pero no demuestra que sea quien dice ser. La autenticación real necesita un servidor que compruebe las credenciales; en MemeLab el acceso es de demostración, con apodo y correo.
:::

## La arquitectura no cambia

MemeLab usa la misma separación en capas que ya conoces del [formulario](../formularis-i-navegacio/formulario-con-viewmodel/) y de [Navegación avanzada](../formularis-i-navegacio/navegacion-avanzada/), y es la que permite añadir persistencia sin rehacer las pantallas:

- Las **pantallas** muestran datos y estados, y piden acciones al ViewModel.
- Los **ViewModels** gestionan el estado de la pantalla y llaman a los repositorios.
- Los **repositorios** ocultan de dónde vienen los datos: memoria, disco o servidor.
- Los **servicios** son los únicos que hablan con la tecnología de almacenamiento.

Cambiaremos sobre todo los servicios y los repositorios. Las pantallas solo tendrán que aprender a esperar.

## Cómo vamos a trabajar

1. **[El proyecto MemeLab](./memelab/).** Crearás el proyecto y copiarás su versión de partida, con los datos en memoria, las pantallas y las rutas.
2. **[De memoria a almacenamiento](./datos-asincronos/).** Convertirás el repositorio en asíncrono, adaptarás los ViewModels para que carguen sus datos y darás a cada pantalla un aspecto para la carga, el vacío y el error.
3. **[Preferencias](./preferencias/).** Recordarás el ajuste de mayúsculas, la última búsqueda y el tema con `shared_preferences`.
4. **[Datos sensibles](./datos-sensibles/).** Recordarás la sesión con `flutter_secure_storage` y mostrarás una pantalla de carga mientras se restaura.
5. **[Base de datos local](./base-de-datos/).** Guardarás los memes de cada usuario con `sqflite`: tablas, relaciones, consultas, datos iniciales y migraciones.
6. **[Datos remotos](./datos-remotos/).** Publicarás memes en un muro compartido servido con json-server, con un repositorio remoto que usa `http`.

Empieza por [El proyecto MemeLab](./memelab/).
