---
title: "Datos remotos"
sidebar:
  label: "Introducción"
  order: 1
---

Hasta ahora, todo lo que guardaba el catálogo se quedaba en el dispositivo. Eso sirve para los datos de cada usuario, pero no para los que comparten todos: si Ana valora un taller en su teléfono, Pau no lo verá en el suyo. Para eso los datos tienen que estar en un **servidor** al que se conectan todas las copias de la aplicación.

En este apartado añadiremos al detalle de cada taller sus **valoraciones**: una puntuación de 1 a 5 y un comentario. Las valoraciones estarán en un servidor; la aplicación las pedirá al abrir el detalle y enviará las nuevas.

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
  domain/models/valoracion.dart                          ← nuevo
  domain/repositories/valoraciones_repository.dart       ← nuevo: contrato
  data/models/valoracion_dto.dart                        ← nuevo: fromJson y toJson
  data/services/api_config.dart                          ← nuevo: dirección del servidor
  data/services/valoraciones_remote_service.dart         ← nuevo: peticiones http
  data/repositories/valoraciones_remote_repository.dart  ← nuevo
  ui/navegacion_avanzada/view_models/valoraciones_viewmodel.dart ← nuevo
  ui/navegacion_avanzada/ui/valoraciones_seccion.dart    ← nuevo
  ui/navegacion_avanzada/ui/detalle_taller_pantalla.dart ← muestra la sección
  ui/core/ruta_talleres.dart                             ← pasa el repositorio
  ui/core/app_router.dart                                ← pasa el repositorio
```

## Cómo vamos a trabajar

1. **[Preparar el servidor](./servidor/).** Instalar json-server, crear `db.json`, probar las direcciones y conectar el emulador.
2. **[Consultar datos](./consultar/).** El modelo, el DTO con `fromJson` y un servicio que hace `GET` con tiempo límite y comprueba la respuesta.
3. **[Enviar datos](./enviar/).** `toJson` y una petición `POST` que crea una valoración.
4. **[Mostrar y publicar valoraciones](./valoraciones/).** Repositorio, ViewModel y una sección del detalle con los cuatro estados y un formulario.
5. **[Errores habituales y comprobaciones](./comprobaciones/).** Lo que suele fallar al trabajar con un servidor y cómo probarlo.

Empieza por [Preparar el servidor](./servidor/).
