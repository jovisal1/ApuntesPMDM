---
title: "Versiones y migraciones"
sidebar:
  order: 6
---

Imagina que ya has publicado MemeLab y cientos de personas tienen memes guardados. En la siguiente versión quieres permitir marcar memes como **favoritos**. Si te limitas a añadir la columna en `onCreate`, no pasará nada en sus dispositivos: `onCreate` solo se ejecuta cuando el archivo **no existe**, y en sus móviles ya existe.

Para cambiar el esquema de una base de datos que ya tiene datos se usa una **migración**: un conjunto de instrucciones que lleva la base de datos de una versión a la siguiente sin perder lo que contiene.

## Cómo decide `sqflite` qué ejecutar

`openDatabase` compara la versión que le pasamos con la que tiene guardada el archivo:

| Situación | Qué se ejecuta |
| --- | --- |
| El archivo no existe | `onCreate`, con el esquema completo de la versión actual |
| El archivo tiene una versión menor | `onUpgrade`, con la versión anterior y la nueva |
| El archivo tiene la misma versión | Nada: solo se abre |
| El archivo tiene una versión mayor | `onDowngrade`, si lo hemos definido; si no, no se ejecuta nada: se guarda la versión menor y el esquema y los datos quedan como estaban |

Por eso hay que mantener **los dos caminos**: `onCreate` crea directamente la última versión para quien instala por primera vez, y `onUpgrade` transforma la versión anterior para quien actualiza.

## Añadir una columna en la versión 2

En `base_datos_service.dart`, sube la versión y añade `onUpgrade`:

```dart
static const version = 2;

Future<Database> _abrir() async {
  final ruta = join(await getDatabasesPath(), nombreArchivo);
  return openDatabase(
    ruta,
    version: version,
    onConfigure: (db) => db.execute('PRAGMA foreign_keys = ON'),
    onCreate: _crear,
    onUpgrade: _actualizar,
  );
}

Future<void> _actualizar(Database db, int anterior, int nueva) async {
  if (anterior < 2) {
    await db.execute(
      'ALTER TABLE memes ADD COLUMN favorito INTEGER NOT NULL DEFAULT 0',
    );
  }
}
```

Y en `_crear`, la tabla `memes` incluye ya la columna nueva:

```sql
CREATE TABLE memes (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  usuario_id INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
  plantilla_id INTEGER NOT NULL REFERENCES plantillas(id),
  texto_superior TEXT NOT NULL,
  texto_inferior TEXT NOT NULL,
  fecha TEXT NOT NULL,
  favorito INTEGER NOT NULL DEFAULT 0,
  UNIQUE (usuario_id, plantilla_id, texto_superior, texto_inferior)
)
```

- **`ALTER TABLE … ADD COLUMN`** añade la columna sin tocar las filas existentes. `DEFAULT 0` da un valor a los memes que ya estaban guardados.
- **`if (anterior < 2)`** permite encadenar migraciones. Cuando llegue la versión 3, se añade un `if (anterior < 3)` debajo. Quien actualice desde la versión 1 ejecutará los dos bloques en orden; quien venga de la 2, solo el segundo.
- **`INTEGER` con 0 y 1** representa un booleano, porque SQLite no tiene ese tipo. Al leer, el repositorio lo convertiría con `f['favorito'] == 1`.
- `onUpgrade` también se ejecuta dentro de una transacción: si una instrucción falla, la base de datos se queda en la versión anterior y `openDatabase` lanza una excepción.

En esta sección solo añadimos la columna; usarla para marcar favoritos queda como práctica en [Errores habituales y comprobaciones](../comprobaciones/).

SQLite solo permite algunas modificaciones con `ALTER TABLE`: añadir columnas y renombrar tablas y, en versiones recientes, renombrar columnas (desde la 3.25) y eliminarlas (desde la 3.35). La versión de SQLite depende de la de Android, así que en dispositivos antiguos esas dos operaciones pueden no estar disponibles. Para cambiar el tipo de una columna, o renombrarla o eliminarla en esos dispositivos, se crea una tabla nueva, se copian los datos con `INSERT INTO … SELECT …`, se borra la antigua y se renombra la nueva.

## Durante el desarrollo

Mientras desarrollas, es habitual cambiar el esquema muchas veces. Para empezar de cero:

- **Desinstala la aplicación** del emulador o del dispositivo y vuelve a ejecutarla. Se borran la base de datos, las preferencias y el almacenamiento seguro.
- O borra solo la base de datos desde el código, por ejemplo con un botón temporal:

```dart
await deleteDatabase(join(await getDatabasesPath(), 'memelab.db'));
```

Antes de entregar o publicar, comprueba los dos caminos: instala desde cero (se ejecuta `onCreate`) e instala la versión nueva encima de la anterior con datos (se ejecuta `onUpgrade`).

Continúa con [Errores habituales y comprobaciones](../comprobaciones/).
