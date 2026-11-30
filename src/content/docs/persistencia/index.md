---
title: "Persistencia"
description: "Guardar datos entre ejecuciones en Flutter: preferencias, datos sensibles, base de datos local y datos remotos."
sidebar:
  label: "Introducción"
  order: 1
---

Hasta ahora, los datos de nuestras aplicaciones vivían **en memoria**: los repositorios devolvían listas escritas en el código y las inscripciones o reservas que creábamos desaparecían al cerrar la aplicación. En esta sección aprenderás a **persistir** datos, es decir, a conservarlos entre ejecuciones, ya sea en el propio dispositivo o en un servidor.

Trabajaremos en el proyecto **`catalogo_widgets`**, sobre los talleres, los usuarios y la arquitectura por capas que ya conoces del [formulario](../formularis-i-navegacio/formulario-con-viewmodel/) y de [Navegación avanzada](../formularis-i-navegacio/navegacion-avanzada/).

:::note[De qué versión del ejemplo partimos]
Partimos del [ejemplo integrado de Navegación avanzada](../formularis-i-navegacio/navegacion-avanzada/ejemplo-integrado/), en el que `main.dart` crea los repositorios y se los pasa a `crearRouter`. Si hiciste la ampliación [Organizar las dependencias](../formularis-i-navegacio/navegacion-avanzada/dependencias/), registra los repositorios nuevos en `MultiProvider` y obtenlos con `context.read` en lugar de añadir parámetros a `crearRouter`. Cuando en [Recordar el tema](./preferencias/tema/) aparezca `AplicacionCatalogo`, tu `MultiProvider` la envolverá a ella.
:::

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

En esta sección usaremos una herramienta para cada caso:

| Tipo de dato | Ejemplo en el catálogo | Paquete |
| --- | --- | --- |
| Preferencias | Mostrar consejos, último filtro de búsqueda | `shared_preferences` |
| Datos sensibles | Identificador de la sesión iniciada | `flutter_secure_storage` |
| Registros relacionados | Inscripciones de un usuario a talleres | `sqflite` |
| Datos compartidos | Valoraciones de los talleres, publicadas en un servidor | `http` |

:::caution[Guardar no es autenticar]
Guardar el correo o el identificador de un usuario en el dispositivo permite recordarlo, pero no demuestra que sea quien dice ser. La autenticación real necesita un servidor que compruebe las credenciales; en el proyecto integrador se plantea como ampliación.
:::

## La arquitectura no cambia

La separación en capas que ya utilizas es la que permite añadir persistencia sin rehacer las pantallas:

- Las **pantallas** muestran datos y estados, y piden acciones al ViewModel.
- Los **ViewModels** gestionan el estado de la pantalla y llaman a los repositorios.
- Los **repositorios** ocultan de dónde vienen los datos: memoria, disco o servidor.
- Los **servicios** son los únicos que hablan con la tecnología de almacenamiento.

Cambiaremos sobre todo los servicios y los repositorios. Las pantallas solo tendrán que aprender a esperar.

## Cómo vamos a trabajar

1. **[De memoria a almacenamiento](./datos-asincronos/).** Convertirás el repositorio en asíncrono, adaptarás los ViewModels para que carguen sus datos y darás a cada pantalla un aspecto para la carga, el vacío y el error, con indicadores, reintentos y acciones que tardan.
2. **[Preferencias](./preferencias/).** Recordarás un ajuste, el último filtro y el tema con `shared_preferences`.
3. **[Datos sensibles](./datos-sensibles/).** Verás qué no guardar en preferencias, recordarás la sesión con `flutter_secure_storage` y mostrarás una pantalla de carga mientras se restaura.
4. **[Base de datos local](./base-de-datos/).** Guardarás las inscripciones con `sqflite`: tablas, relaciones, consultas, datos iniciales y migraciones.
5. **[Datos remotos](./datos-remotos/).** Consultarás y publicarás valoraciones de los talleres en una API servida con json-server, con un repositorio remoto que usa `http`.

Empieza por [De memoria a almacenamiento](./datos-asincronos/).
