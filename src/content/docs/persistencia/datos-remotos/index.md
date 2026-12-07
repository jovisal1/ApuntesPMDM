---
title: "Datos remotos"
sidebar:
  label: "Introducción"
  order: 1
---

Hasta ahora, todo lo que guardaba MemeLab se quedaba en el dispositivo. Eso sirve para la colección de cada usuario, pero no para lo que comparte toda la clase: si Ana publica un meme en su teléfono, Pau no lo verá en el suyo. Para eso los datos tienen que estar en un **servidor** al que se conectan todas las copias de la aplicación.

En este apartado daremos vida a la pestaña **Muro**: mostrará los memes publicados, de más reciente a más antiguo, y desde Mis memes podrás publicar los tuyos. Las publicaciones estarán en un servidor; la aplicación las pedirá al abrir el muro y enviará las nuevas.

![Recorrido de una petición: la pantalla pide los datos al ViewModel, el ViewModel al repositorio, y el repositorio al servicio, que hace la petición http a la dirección 10.0.2.2:3000 desde el emulador. En el ordenador, json-server la recibe, lee o escribe db.json y devuelve JSON. El servicio lo convierte en DTO y el repositorio en modelos.](../../../../assets/persistencia/datos-remotos-es.svg)

## Un servidor de pruebas: json-server

Construir un servidor real queda fuera de este módulo. Usaremos **json-server**, una herramienta que convierte un archivo JSON en una API REST completa: cada lista del archivo se convierte en una dirección que admite `GET`, `POST`, `PATCH` y `DELETE`, y los cambios se guardan en el propio archivo. Para la aplicación es igual que un servidor real: habla con él por HTTP y recibe JSON.

Ya conoces las peticiones HTTP, los códigos de estado y `fromJson` de [Peticiones HTTP](../../introduccion-a-flutter/el-lenguaje-dart/peticiones-http/). Aquí veremos cómo encajan en la arquitectura de la aplicación y qué hacer cuando la red falla.

## Qué cambia

| Capa | Antes | Ahora |
| --- | --- | --- |
| Servicio | Leía de memoria, preferencias o SQLite. | Hace peticiones HTTP con el paquete `http`. |
| DTO | Objetos Dart escritos en el código o filas de SQLite. | Se construyen a partir del JSON con `fromJson`, y se convierten en JSON con `toJson` para enviarlos. |
| Repositorio | Convierte filas en modelos. | Convierte DTO en modelos. El contrato no sabe que hay un servidor. |
| ViewModel y pantalla | Estados de carga, vacío y error. | Los mismos. Ahora el error es más frecuente: el servidor puede estar parado o tardar. |

Archivos de este apartado:

```text
servidor/db.json                                         ← nuevo: datos del servidor
lib/
  main.dart                                              ← crea el repositorio remoto
  domain/models/publicacion.dart                         ← nuevo
  domain/repositories/muro_repository.dart               ← nuevo: contrato
  data/models/publicacion_dto.dart                       ← nuevo: fromJson y toJson
  data/services/api_config.dart                          ← nuevo: dirección del servidor
  data/services/muro_remote_service.dart                 ← nuevo: peticiones http
  data/repositories/muro_remote_repository.dart          ← nuevo
  ui/muro/view_models/muro_viewmodel.dart                ← nuevo
  ui/muro/ui/muro_pantalla.dart                          ← muestra las publicaciones
  ui/core/view_models/coleccion_viewmodel.dart           ← publica en el muro
  ui/mis_memes/ui/mis_memes_pantalla.dart                ← botón Publicar en el muro
  ui/core/app_router.dart                                ← pasa el repositorio
```

## Cómo vamos a trabajar

1. **[Preparar el servidor](./servidor/).** Instalar json-server, crear `db.json`, probar las direcciones y conectar el emulador.
2. **[Consultar datos](./consultar/).** El modelo, el DTO con `fromJson` y un servicio que hace `GET` con tiempo límite y comprueba la respuesta.
3. **[Enviar datos](./enviar/).** `toJson` y una petición `POST` que crea una publicación.
4. **[El muro de la clase](./muro/).** Repositorio, ViewModel, la pestaña Muro con los cuatro estados y el botón para publicar desde Mis memes.
5. **[Errores habituales y comprobaciones](./comprobaciones/).** Lo que suele fallar al trabajar con un servidor y cómo probarlo.

Empieza por [Preparar el servidor](./servidor/).
