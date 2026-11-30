---
title: "Preferencias"
sidebar:
  label: "Introducción"
  order: 1
---

Hay datos pequeños que conviene recordar aunque no tengan nada que ver con los registros de la aplicación: si el usuario quiere ver consejos, qué buscó la última vez o qué tema prefiere. Son **preferencias**: valores sueltos, sin relaciones entre ellos, que se guardan con un nombre y se recuperan por ese nombre.

Piensa en las notas adhesivas del monitor: cada una tiene una etiqueta y un valor corto («impresora: planta 2»). Son perfectas para eso, pero nadie guardaría ahí la lista de alumnos de un curso.

## Qué guarda `shared_preferences`

El paquete **`shared_preferences`** guarda pares **clave-valor** en el almacenamiento del dispositivo. La clave es un texto; el valor puede ser de estos tipos:

| Tipo | Ejemplo |
| --- | --- |
| `bool` | `mostrar_consejos` → `true` |
| `int` | `veces_abierta` → `3` |
| `double` | `tamano_texto` → `1.2` |
| `String` | `ultima_busqueda_talleres` → `cer` |
| `List<String>` | `talleres_recientes` → `['20', '10']` |

| Guárdalo en preferencias | No lo guardes en preferencias |
| --- | --- |
| Ajustes de la interfaz: tema, consejos, idioma | Identificadores de sesión, tokens o contraseñas |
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

Haremos que el catálogo recuerde tres cosas al cerrarlo y volver a abrirlo:

- El interruptor **Mostrar consejos** de la pantalla Ayuda.
- La última búsqueda hecha en **Talleres con go_router**.
- El tema claro, oscuro o el del sistema, elegido también en Ayuda.

Archivos de este apartado:

```text
lib/
  main.dart                                              ← crea el repositorio de ajustes
  data/services/preferencias_service.dart                ← nuevo
  data/repositories/ajustes_preferencias_repository.dart ← nuevo
  domain/repositories/ajustes_repository.dart            ← nuevo
  ui/core/app_router.dart                                ← pasa los ajustes a las pantallas
  ui/navegacion_avanzada/view_models/ayuda_viewmodel.dart ← nuevo
  ui/navegacion_avanzada/ui/ayuda_pantalla.dart
  ui/core/ruta_talleres.dart                             ← pasa los ajustes al listado
  ui/navegacion_avanzada/ui/talleres_pantalla.dart
  domain/models/modo_tema.dart                           ← nuevo
  ui/core/view_models/tema_viewmodel.dart                ← nuevo
  ui/core/aplicacion_catalogo.dart                       ← nuevo
```

## Cómo vamos a trabajar

1. **[Recordar un ajuste](./ajustes/).** Servicio, contrato y repositorio de ajustes, y una pantalla de Ayuda que recuerda su interruptor.
2. **[Recordar el último filtro](./ultimo-filtro/).** El listado de talleres guarda la búsqueda y la recupera al abrirse sin filtro.
3. **[Recordar el tema](./tema/).** Un ajuste que usa toda la aplicación y que se lee antes de dibujar la primera pantalla.

Empieza por [Recordar un ajuste](./ajustes/).
