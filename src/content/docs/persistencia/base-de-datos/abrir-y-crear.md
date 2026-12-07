---
title: "Abrir la base de datos y crear las tablas"
sidebar:
  order: 2
---

Lo primero es un servicio que abra la base de datos. La primera vez que se ejecute la aplicación, el archivo no existirá: el servicio lo creará, definirá las tablas e insertará los datos de ejemplo. Las siguientes veces, simplemente lo abrirá.

## El servicio de base de datos

`lib/data/services/base_datos_service.dart`

```dart
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';
import 'memes_local_service.dart';

class BaseDatosService {
  BaseDatosService({this.nombreArchivo = 'memelab.db'});

  final String nombreArchivo;
  static const version = 1;

  Future<Database>? _apertura;

  /// Devuelve la base de datos, abriéndola solo la primera vez.
  Future<Database> abrir() => _apertura ??= _abrir();

  Future<Database> _abrir() async {
    final ruta = join(await getDatabasesPath(), nombreArchivo);
    return openDatabase(
      ruta,
      version: version,
      onConfigure: (db) => db.execute('PRAGMA foreign_keys = ON'),
      onCreate: _crear,
    );
  }

  Future<void> _crear(Database db, int version) async {
    await db.execute('''
      CREATE TABLE usuarios (
        id INTEGER PRIMARY KEY,
        apodo TEXT NOT NULL UNIQUE,
        nombre TEXT NOT NULL,
        correo TEXT NOT NULL UNIQUE
      )
    ''');
    await db.execute('''
      CREATE TABLE plantillas (
        id INTEGER PRIMARY KEY,
        nombre TEXT NOT NULL,
        imagen_url TEXT NOT NULL
      )
    ''');
    await db.execute('''
      CREATE TABLE memes (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        usuario_id INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
        plantilla_id INTEGER NOT NULL REFERENCES plantillas(id),
        texto_superior TEXT NOT NULL,
        texto_inferior TEXT NOT NULL,
        fecha TEXT NOT NULL,
        UNIQUE (usuario_id, plantilla_id, texto_superior, texto_inferior)
      )
    ''');
    await _insertarDatosIniciales(db);
  }

  Future<void> _insertarDatosIniciales(Database db) async {
    const origen = MemesLocalService(espera: Duration.zero);
    final lote = db.batch();
    for (final u in await origen.leerUsuarios()) {
      lote.insert('usuarios', {
        'id': u.codigo,
        'apodo': u.alias,
        'nombre': u.nombre,
        'correo': u.email.toLowerCase(),
      });
    }
    for (final p in await origen.leerPlantillas()) {
      lote.insert('plantillas', {
        'id': p.codigo,
        'nombre': p.titulo,
        'imagen_url': p.url,
      });
    }
    await lote.commit(noResult: true);
  }
}
```

## Dónde está el archivo

- **`getDatabasesPath()`** devuelve la carpeta donde el sistema guarda las bases de datos de esta aplicación. Es una carpeta privada: otras aplicaciones no pueden leerla.
- **`join`**, del paquete `path`, une la carpeta y el nombre con el separador correcto. No concatenes rutas con `/`.

## Cómo se abre

**`openDatabase`** recibe la ruta y tres datos importantes:

- **`version`**: el número de versión del esquema. Lo usaremos en [Versiones y migraciones](../migraciones/) para actualizar la base de datos de quien ya tiene la aplicación.
- **`onConfigure`**: se ejecuta cada vez que se abre, antes que nada. SQLite **no comprueba las claves ajenas** a menos que se active con `PRAGMA foreign_keys = ON`; sin esta línea, `REFERENCES` no tendría ningún efecto.
- **`onCreate`**: se ejecuta **solo la primera vez**, cuando el archivo no existe. Ahí creamos las tablas y cargamos los datos iniciales.

Si `onCreate` termina con un error, el archivo no queda creado a medias: `sqflite` lo ejecuta dentro de una transacción.

## Abrir una sola vez

Abrir la base de datos lleva tiempo, y abrirla varias veces a la vez puede dar problemas. Por eso guardamos el `Future` de la apertura en `_apertura`:

```dart
Future<Database> abrir() => _apertura ??= _abrir();
```

El operador **`??=`** asigna solo si la variable es `null`. La primera llamada empieza la apertura y guarda su `Future`; las siguientes, aunque lleguen antes de que termine, reciben ese mismo `Future`. Es la misma idea que crear el ViewModel una sola vez en `initState`.

## El esquema

Las tres sentencias `CREATE TABLE` son SQL normal. Fíjate en estos detalles:

| Fragmento | Qué consigue |
| --- | --- |
| `id INTEGER PRIMARY KEY` | Usuarios y plantillas conservan los códigos de los datos de ejemplo (1, 2, 3…). |
| `PRIMARY KEY AUTOINCREMENT` | Cada meme nuevo recibe un identificador que no se reutiliza. |
| `apodo TEXT NOT NULL UNIQUE` y `correo … UNIQUE` | No puede haber dos usuarios con el mismo apodo ni con el mismo correo. Los guardamos en minúsculas para comparar sin distinguir mayúsculas. |
| `REFERENCES usuarios(id) ON DELETE CASCADE` | Si se borra un usuario, se borran sus memes. |
| `REFERENCES plantillas(id)` | Un meme siempre usa una plantilla que existe. |
| `UNIQUE (usuario_id, plantilla_id, texto_superior, texto_inferior)` | Un usuario no puede guardar dos veces el mismo meme. |
| `fecha TEXT` | SQLite no tiene tipo de fecha: guardamos el texto ISO 8601, como `2026-12-07T18:30:00.000`. |

SQLite no tiene tipo booleano: si lo necesitas, usa `INTEGER` con 0 y 1.

## Datos iniciales con un lote

Para cargar los usuarios y las plantillas de ejemplo, reutilizamos el servicio en memoria con `espera: Duration.zero`: los datos ficticios siguen escritos en un único lugar.

En vez de ejecutar cada `insert` por separado, usamos un **lote** (`batch`): acumula las operaciones y las ejecuta todas juntas con `commit`. Es más rápido y, como estamos dentro de `onCreate`, o se insertan todas o ninguna. `noResult: true` indica que no necesitamos los identificadores generados.

Continúa con [Consultar y modificar datos](../consultas/).
