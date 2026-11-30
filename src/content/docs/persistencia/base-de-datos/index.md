---
title: "Base de datos local"
sidebar:
  label: "Introducción"
  order: 1
---

Las preferencias sirven para valores sueltos. Pero cuando los datos son **registros relacionados**, como las inscripciones de cada usuario a cada taller, necesitamos poder consultarlos, filtrarlos, ordenarlos y relacionarlos entre sí. Para eso usamos una **base de datos**.

Ya conoces las bases de datos relacionales de primer curso: tablas, filas, claves primarias, claves ajenas y SQL. En Flutter usaremos **SQLite**, una base de datos relacional completa que se guarda en un único archivo dentro del dispositivo, sin servidor. Accederemos a ella con el paquete **`sqflite`**.

Siguiendo con las comparaciones: si las preferencias eran notas adhesivas, la base de datos es el **archivador de la secretaría**: cada ficha está en su carpeta, cada carpeta tiene su índice y podemos buscar «todas las inscripciones de Ana» sin revisar una por una.

## Qué guardaremos

Hasta ahora, los usuarios y los talleres salían de un servicio en memoria, y el catálogo no guardaba ninguna inscripción. Al terminar este apartado:

- Los **usuarios** y los **talleres** estarán en tablas de la base de datos, cargados desde los datos de ejemplo la primera vez que se abre la aplicación.
- **Mi cuenta protegida** permitirá inscribirse en el taller elegido al iniciar sesión, mostrará las **inscripciones** del usuario y permitirá cancelarlas.
- Todo se conservará al cerrar la aplicación.

El esquema tiene tres tablas:

```text
usuarios                   inscripciones                     talleres
─────────────              ─────────────────────             ─────────
id        PK  ◄──────────  usuario_id   FK                   id      PK
nombre                     taller_id    FK  ──────────────►  titulo
apellidos                  id           PK (autoincremento)
correo    UNIQUE           fecha
telefono                   UNIQUE (usuario_id, taller_id)
localidad
```

Un usuario puede inscribirse en varios talleres y un taller puede tener varios usuarios: `inscripciones` es la tabla que relaciona las dos. La restricción `UNIQUE (usuario_id, taller_id)` impide que un usuario se inscriba dos veces en el mismo taller.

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
`sqflite` funciona en Android, iOS y macOS. En web, Windows o Linux necesita paquetes adicionales. Por eso en esta sección ejecutamos el catálogo en un emulador o en un dispositivo.
:::

Archivos de este apartado:

```text
lib/
  main.dart                                            ← usa el repositorio SQLite
  data/services/base_datos_service.dart                ← nuevo: apertura, esquema y datos iniciales
  data/services/inscripciones_sqlite_service.dart      ← nuevo: consultas
  data/repositories/inscripciones_sqlite_repository.dart ← nuevo
  data/repositories/inscripciones_local_repository.dart  ← métodos de inscripción en memoria
  domain/models/inscripcion.dart                       ← nuevo
  domain/repositories/inscripciones_repository.dart    ← métodos de inscripción
  ui/navegacion_avanzada/view_models/mis_inscripciones_viewmodel.dart ← nuevo
  ui/navegacion_avanzada/ui/cuenta_pantalla.dart
  ui/core/app_router.dart                              ← la ruta de la cuenta pasa el repositorio
```

## Cómo vamos a trabajar

1. **[Abrir la base de datos y crear las tablas](./abrir-y-crear/).** Dónde se guarda el archivo, cómo se crea el esquema y cómo se cargan los datos iniciales.
2. **[Consultar y modificar datos](./consultas/).** Insertar, consultar, unir tablas y borrar, siempre con parámetros.
3. **[El repositorio sobre la base de datos](./repositorio-sqlite/).** Convertir filas en modelos de dominio y sustituir el repositorio en memoria.
4. **[Mostrar las inscripciones](./mis-inscripciones/).** Un ViewModel y una pantalla que inscriben, listan y cancelan.
5. **[Versiones y migraciones](./migraciones/).** Cambiar el esquema sin perder los datos de quien ya tiene la aplicación.
6. **[Errores habituales y comprobaciones](./comprobaciones/).**

Empieza por [Abrir la base de datos y crear las tablas](./abrir-y-crear/).
