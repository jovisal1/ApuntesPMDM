---
title: "Obrir la base de dades i crear les taules"
sidebar:
  order: 2
---

El primer és un servici que òbriga la base de dades. La primera vegada que s’execute l’aplicació, el fitxer no existirà: el servici el crearà, definirà les taules i inserirà les dades d’exemple. Les vegades següents, simplement l’obrirà.

## El servici de base de dades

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

## On està el fitxer

- **`getDatabasesPath()`** torna la carpeta on el sistema guarda les bases de dades d’esta aplicació. És una carpeta privada: altres aplicacions no la poden llegir.
- **`join`**, del paquet `path`, unix la carpeta i el nom amb el separador correcte. No concatenes rutes amb `/`.

## Com s’obri

**`openDatabase`** rep la ruta i tres dades importants:

- **`version`**: el número de versió de l’esquema. L’usarem en [Versions i migracions](../migraciones/) per a actualitzar la base de dades de qui ja té l’aplicació.
- **`onConfigure`**: s’executa cada vegada que s’obri, abans de res. SQLite **no comprova les claus alienes** si no s’activa amb `PRAGMA foreign_keys = ON`; sense esta línia, `REFERENCES` no tindria cap efecte.
- **`onCreate`**: s’executa **només la primera vegada**, quan el fitxer no existix. Ací creem les taules i carreguem les dades inicials.

Si `onCreate` acaba amb un error, el fitxer no queda creat a mitges: `sqflite` l’executa dins d’una transacció.

## Obrir una sola vegada

Obrir la base de dades costa temps, i obrir-la diverses vegades alhora pot donar problemes. Per això guardem el `Future` de l’obertura en `_apertura`:

```dart
Future<Database> abrir() => _apertura ??= _abrir();
```

L’operador **`??=`** assigna només si la variable és `null`. La primera crida comença l’obertura i guarda el seu `Future`; les següents, encara que arriben abans que acabe, reben eixe mateix `Future`. És la mateixa idea que crear el ViewModel una sola vegada en `initState`.

## L’esquema

Les tres sentències `CREATE TABLE` són SQL normal. Fixa’t en estos detalls:

| Fragment | Què aconseguix |
| --- | --- |
| `id INTEGER PRIMARY KEY` | Usuaris i plantilles conserven els codis de les dades d’exemple (1, 2, 3…). |
| `PRIMARY KEY AUTOINCREMENT` | Cada mem nou rep un identificador que no es reutilitza. |
| `apodo TEXT NOT NULL UNIQUE` i `correo … UNIQUE` | No hi pot haver dos usuaris amb el mateix sobrenom ni amb el mateix correu. Els guardem en minúscules per a comparar sense distingir majúscules. |
| `REFERENCES usuarios(id) ON DELETE CASCADE` | Si s’esborra un usuari, s’esborren els seus mems. |
| `REFERENCES plantillas(id)` | Un mem sempre usa una plantilla que existix. |
| `UNIQUE (usuario_id, plantilla_id, texto_superior, texto_inferior)` | Un usuari no pot guardar dos vegades el mateix mem. |
| `fecha TEXT` | SQLite no té tipus de data: guardem el text ISO 8601, com `2026-12-07T18:30:00.000`. |

SQLite no té tipus booleà: si el necessites, usa `INTEGER` amb 0 i 1.

## Dades inicials amb un lot

Per a carregar els usuaris i les plantilles d’exemple, reutilitzem el servici en memòria amb `espera: Duration.zero`: les dades fictícies continuen escrites en un únic lloc.

En lloc d’executar cada `insert` per separat, usem un **lot** (`batch`): acumula les operacions i les executa totes juntes amb `commit`. És més ràpid i, com que estem dins d’`onCreate`, o s’inserixen totes o cap. `noResult: true` indica que no necessitem els identificadors generats.

Continua amb [Consultar i modificar dades](../consultas/).
