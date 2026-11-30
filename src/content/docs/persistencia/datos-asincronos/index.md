---
title: "De memoria a almacenamiento"
sidebar:
  label: "Introducción"
  order: 1
---

Antes de guardar nada en disco o pedirlo a un servidor, prepararemos el código para **esperar**. Hasta ahora, `obtenerTalleres()` devolvía la lista al instante porque estaba en memoria. Una base de datos o una API tardan en responder, así que el repositorio devolverá un **`Future`**: una promesa de que el dato llegará más tarde.

En este paso no cambiaremos todavía la fuente de datos. Simularemos que tarda y adaptaremos las capas que la consumen. Después daremos a cada pantalla un aspecto para cada momento de la espera: mientras carga, cuando no hay datos y cuando algo falla. Cuando los datos vengan de una base de datos o de un servidor, la espera será real y a veces más larga, y todo lo que hagamos aquí servirá igual.

Archivos de este paso:

```text
lib/
  domain/repositories/inscripciones_repository.dart      ← métodos asíncronos
  data/services/inscripciones_local_service.dart         ← simula la espera
  data/repositories/inscripciones_local_repository.dart  ← espera al servicio
  ui/core/estado_carga.dart                              ← nuevo
  ui/core/ui/estado_vacio.dart                           ← nuevo
  ui/core/ui/estado_error.dart                           ← nuevo
  ui/core/ui/lista_esqueleto.dart                        ← nuevo
  ui/core/ruta_talleres.dart                             ← pasa repositorio y consulta
  ui/navegacion_avanzada/view_models/talleres_viewmodel.dart        ← carga, tiempo límite y recarga
  ui/navegacion_avanzada/view_models/detalle_taller_viewmodel.dart  ← carga
  ui/navegacion_avanzada/ui/talleres_pantalla.dart                  ← crea su ViewModel y muestra estados
  ui/navegacion_avanzada/ui/detalle_taller_pantalla.dart            ← ídem
  ui/inscripcion/view_models/inscripcion_viewmodel.dart             ← carga y login asíncrono
  ui/inscripcion/ui/inscripcion_pantalla.dart                       ← botón Login mientras busca
  ui/inscripcion/ui/login_ruta_pantalla.dart                        ← carga los talleres
  ui/inscripcion/ui/inscripcion_ejemplo_pantalla.dart               ← carga los talleres
```

## Por qué un `Future`

Flutter dibuja la interfaz y atiende los toques en un único hilo. Si una lectura bloqueara ese hilo durante un segundo, la aplicación se congelaría: ni animaciones ni respuesta a los botones. Con un `Future`, la lectura empieza, el hilo queda libre y, cuando el dato llega, el código que estaba esperando con `await` continúa.

Ya utilizaste `async` y `await` en [Programación asíncrona](../../introduccion-a-flutter/el-lenguaje-dart/progracion-asincrona/) y en las [peticiones HTTP](../../introduccion-a-flutter/el-lenguaje-dart/peticiones-http/) de Dart. Ahora lo aplicaremos a las capas de la aplicación.

## Los cuatro estados de una pantalla

Piensa en un mostrador de pedidos. Mientras preparan tu pedido, te dicen «en un momento»; si se ha agotado, te lo dicen y te ofrecen otra cosa; si se ha estropeado la máquina, te piden que vuelvas a intentarlo. Lo que nunca hacen es quedarse en silencio.

Una pantalla que obtiene datos tiene que resolver esas mismas situaciones. Las representaremos con un `enum` llamado `EstadoCarga`:

| Estado | Qué ve el usuario | Qué puede hacer |
| --- | --- | --- |
| `cargando` | Un indicador o un esqueleto con la forma del contenido. | Esperar o salir. |
| `datos` | El contenido. | Usarlo y, si procede, recargarlo. |
| `vacio` | Un mensaje que explica por qué no hay nada. | Cambiar la búsqueda o crear un elemento. |
| `error` | Un mensaje comprensible, sin detalles técnicos. | Reintentar. |

![Diagrama de estados: desde cargando se pasa a datos si hay datos, a vacio si la lista está vacía y a error si hay una excepción o se agota el tiempo límite; Reintentar vuelve de error a cargando y Recargar mantiene la lista visible en datos.](../../../../assets/persistencia/estados-carga-es.svg)

## Cómo vamos a trabajar

1. **[Un repositorio asíncrono](./repositorio-asincrono/).** El contrato devuelve `Future`, el servicio simula la espera y el repositorio espera al servicio.
2. **[ViewModels que cargan datos](./viewmodels-que-cargan/).** Un estado para cada momento de la carga, ViewModels con `cargar()` y quién debe llamarlo.
3. **[Estados vacío y error](./estados-vacio-y-error/).** Componentes reutilizables para explicar que no hay datos o que algo ha fallado.
4. **[Indicadores de carga](./indicadores/).** Indicador circular, barra de progreso y esqueleto con la forma del contenido.
5. **[Recarga y tiempo límite](./recarga-y-tiempo-limite/).** Un ViewModel que no espera indefinidamente y una pantalla que muestra cada estado.
6. **[Acciones que tardan](./acciones-que-tardan/).** Botones que se desactivan y muestran progreso mientras trabajan.
7. **[Alternativa: FutureBuilder](./future-builder/).** El widget de Flutter que espera un `Future`, comparado con el ViewModel.
8. **[Errores habituales y comprobaciones](./comprobaciones/).** Lo que suele fallar y cómo probarlo.

Empieza por [Un repositorio asíncrono](./repositorio-asincrono/).
