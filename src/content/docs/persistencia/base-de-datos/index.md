---
title: "Base de datos local"
sidebar:
  label: "Introducción"
  order: 1
---

Las preferencias sirven para valores sueltos. Pero cuando los datos son **registros relacionados**, como los memes que cada usuario crea a partir de cada plantilla, necesitamos poder consultarlos, filtrarlos, ordenarlos y relacionarlos entre sí. Para eso usamos una **base de datos**.

Ya conoces las bases de datos relacionales de primer curso: tablas, filas, claves primarias, claves ajenas y SQL. En Flutter usaremos **SQLite**, una base de datos relacional completa que se guarda en un único archivo dentro del dispositivo, sin servidor. Accederemos a ella con el paquete **`sqflite`**.

Siguiendo con las comparaciones: si las preferencias eran notas adhesivas, la base de datos es el **archivador de la secretaría**: cada ficha está en su carpeta, cada carpeta tiene su índice y podemos buscar «todos los memes de Ana» sin revisar uno por uno.

## Qué guardaremos

Hasta ahora, los usuarios y las plantillas salían de un servicio en memoria, y MemeLab no guardaba ningún meme. Al terminar este apartado:

- Los **usuarios** y las **plantillas** estarán en tablas de la base de datos, cargados desde los datos de ejemplo la primera vez que se abre la aplicación.
- El editor tendrá el botón **Guardar en Mis memes**, y la pestaña **Mis memes** mostrará los **memes** del usuario y permitirá borrarlos.
- Todo se conservará al cerrar la aplicación.

El esquema tiene tres tablas:

```text
usuarios               memes                                   plantillas
──────────             ────────────────────────                ───────────
id      PK  ◄────────  usuario_id      FK                      id          PK
apodo   UNIQUE         plantilla_id    FK  ──────────────────► nombre
nombre                 id              PK (autoincremento)     imagen_url
correo  UNIQUE         texto_superior
                       texto_inferior
                       fecha
                       UNIQUE (usuario_id, plantilla_id,
                               texto_superior, texto_inferior)
```

Un usuario puede crear muchos memes y una plantilla puede usarse en muchos memes: `memes` relaciona las dos tablas y guarda, además, los textos y la fecha de cada creación. La restricción `UNIQUE` impide que un usuario guarde dos veces exactamente el mismo meme.

## Instalación

```bash
flutter pub add sqflite path
```

:::caution[Vuelve a ejecutar la aplicación]
`sqflite` incluye código nativo de Android e iOS. Después de instalarlo, detén la aplicación y vuelve a ejecutar `flutter run`: ni hot reload ni hot restart cargan ese código, y la primera llamada fallaría con `MissingPluginException`.
:::

- **`sqflite`** abre la base de datos y ejecuta las consultas.
- **`path`** une carpetas y nombres de archivo de forma correcta en cada sistema operativo.

:::note[Plataformas]
`sqflite` funciona en Android, iOS y macOS. En web, Windows o Linux necesita paquetes adicionales. Por eso en esta sección ejecutamos MemeLab en un emulador o en un dispositivo.
:::

Archivos de este apartado:

```text
lib/
  main.dart                                          ← usa el repositorio SQLite
  data/services/base_datos_service.dart              ← nuevo: apertura, esquema y datos iniciales
  data/services/memes_sqlite_service.dart            ← nuevo: consultas
  data/repositories/memes_sqlite_repository.dart     ← nuevo
  data/repositories/memes_local_repository.dart      ← métodos de memes en memoria
  domain/models/meme.dart                            ← nuevo
  domain/repositories/memes_repository.dart          ← métodos de memes
  ui/core/view_models/coleccion_viewmodel.dart       ← nuevo
  ui/plantillas/ui/detalle_plantilla_pantalla.dart   ← botón Guardar en Mis memes
  ui/mis_memes/ui/mis_memes_pantalla.dart            ← lista de memes
  ui/core/app_router.dart                            ← pasa la colección a las pantallas
```

## Cómo vamos a trabajar

1. **[Abrir la base de datos y crear las tablas](./abrir-y-crear/).** Dónde se guarda el archivo, cómo se crea el esquema y cómo se cargan los datos iniciales.
2. **[Consultar y modificar datos](./consultas/).** Insertar, consultar, unir tablas y borrar, siempre con parámetros.
3. **[El repositorio sobre la base de datos](./repositorio-sqlite/).** Convertir filas en modelos de dominio y sustituir el repositorio en memoria.
4. **[Guardar y mostrar tus memes](./mis-memes/).** Un ViewModel compartido por el editor y Mis memes, que guarda, lista y borra.
5. **[Versiones y migraciones](./migraciones/).** Cambiar el esquema sin perder los datos de quien ya tiene la aplicación.
6. **[Errores habituales y comprobaciones](./comprobaciones/).**

Empieza por [Abrir la base de datos y crear las tablas](./abrir-y-crear/).
