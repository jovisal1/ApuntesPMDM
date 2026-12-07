---
title: "Preferencias"
sidebar:
  label: "Introducción"
  order: 1
---

Hay datos pequeños que conviene recordar aunque no tengan nada que ver con los registros de la aplicación: si el usuario quiere el texto de sus memes en mayúsculas, qué buscó la última vez o qué tema prefiere. Son **preferencias**: valores sueltos, sin relaciones entre ellos, que se guardan con un nombre y se recuperan por ese nombre.

Piensa en las notas adhesivas del monitor: cada una tiene una etiqueta y un valor corto («impresora: planta 2»). Son perfectas para eso, pero nadie guardaría ahí la colección de memes de toda la clase.

## Qué guarda `shared_preferences`

El paquete **`shared_preferences`** guarda pares **clave-valor** en el almacenamiento del dispositivo. La clave es un texto; el valor puede ser de estos tipos:

| Tipo | Ejemplo |
| --- | --- |
| `bool` | `texto_mayusculas` → `true` |
| `int` | `veces_abierta` → `3` |
| `double` | `tamano_texto` → `1.2` |
| `String` | `ultima_busqueda_plantillas` → `fry` |
| `List<String>` | `plantillas_recientes` → `['7', '1']` |

| Guárdalo en preferencias | No lo guardes en preferencias |
| --- | --- |
| Ajustes de la interfaz: tema, mayúsculas, idioma | Identificadores de sesión, tokens o contraseñas |
| Último filtro u orden elegido | Datos personales completos de un usuario |
| Indicadores sencillos, como «ya ha visto la bienvenida» | Listas de registros que se consultan o relacionan |

Las preferencias se guardan sin cifrar. Para los datos sensibles usaremos el [almacenamiento seguro](../datos-sensibles/), y para los registros, la [base de datos local](../base-de-datos/).

## Instalación

Desde la carpeta del proyecto:

```bash
flutter pub add shared_preferences
```

:::caution[Vuelve a ejecutar la aplicación]
Este paquete incluye código nativo de Android e iOS. Después de instalarlo, detén la aplicación y vuelve a ejecutar `flutter run`: ni hot reload ni hot restart cargan ese código, y la primera llamada fallaría con `MissingPluginException`.
:::

El paquete ofrece dos formas de trabajar:

- **`SharedPreferencesAsync`**: cada lectura y cada escritura devuelven un `Future`. Es la que usaremos, porque encaja con los repositorios asíncronos que ya tenemos.
- **`SharedPreferencesWithCache`**: guarda una copia en memoria para leer al instante. Es útil cuando se leen muchos valores en `build`.

En código antiguo verás también `SharedPreferences.getInstance()`. Es la forma anterior del paquete; para código nuevo, usa una de las dos anteriores.

## El ejemplo de este apartado

Haremos que MemeLab recuerde tres cosas al cerrarlo y volver a abrirlo:

- El interruptor **Texto en mayúsculas** de Ajustes, que además decidirá cómo escribe el editor.
- La última búsqueda hecha en **Plantillas**.
- El tema claro, oscuro o el del sistema, elegido también en Ajustes.

Archivos de este apartado:

```text
lib/
  main.dart                                              ← crea el repositorio de ajustes
  data/services/preferencias_service.dart                ← nuevo
  data/repositories/ajustes_preferencias_repository.dart ← nuevo
  domain/repositories/ajustes_repository.dart            ← nuevo
  ui/core/app_router.dart                                ← pasa los ajustes a las pantallas
  ui/ajustes/view_models/ajustes_viewmodel.dart          ← nuevo
  ui/ajustes/ui/ajustes_pantalla.dart
  ui/plantillas/view_models/detalle_plantilla_viewmodel.dart ← lee el ajuste
  ui/plantillas/ui/detalle_plantilla_pantalla.dart
  ui/plantillas/ui/plantillas_pantalla.dart              ← guarda y recupera la búsqueda
  domain/models/modo_tema.dart                           ← nuevo
  ui/core/view_models/tema_viewmodel.dart                ← nuevo
  ui/core/aplicacion_memelab.dart                        ← nuevo
```

## Cómo vamos a trabajar

1. **[Recordar un ajuste](./ajustes/).** Servicio, contrato y repositorio de ajustes, una pantalla de Ajustes que recuerda su interruptor y un editor que lo respeta.
2. **[Recordar el último filtro](./ultimo-filtro/).** El listado de plantillas guarda la búsqueda y la recupera al abrirse sin filtro.
3. **[Recordar el tema](./tema/).** Un ajuste que usa toda la aplicación y que se lee antes de dibujar la primera pantalla.

Empieza por [Recordar un ajuste](./ajustes/).
