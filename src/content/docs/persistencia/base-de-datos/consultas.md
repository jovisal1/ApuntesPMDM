---
title: "Consultar y modificar datos"
sidebar:
  order: 3
---

Con la base de datos creada, escribimos un servicio con las consultas que necesita MemeLab. El servicio trabaja con **filas**: `sqflite` devuelve cada fila como un `Map<String, Object?>`, donde la clave es el nombre de la columna. La conversión a modelos de dominio la hará el repositorio en la página siguiente.

## El servicio de consultas

`lib/data/services/memes_sqlite_service.dart`

```dart
import 'package:sqflite/sqflite.dart';
import 'base_datos_service.dart';

typedef Fila = Map<String, Object?>;

class MemesSqliteService {
  const MemesSqliteService(this._baseDatos);

  final BaseDatosService _baseDatos;

  Future<List<Fila>> leerPlantillas() async {
    final db = await _baseDatos.abrir();
    return db.query('plantillas', orderBy: 'nombre');
  }

  Future<Fila?> buscarUsuario(String apodo, String correo) async {
    final db = await _baseDatos.abrir();
    final filas = await db.query(
      'usuarios',
      where: 'apodo = ? AND correo = ?',
      whereArgs: [apodo.trim().toLowerCase(), correo.trim().toLowerCase()],
      limit: 1,
    );
    return filas.firstOrNull;
  }

  Future<Fila?> buscarUsuarioPorId(int id) async {
    final db = await _baseDatos.abrir();
    final filas = await db.query(
      'usuarios',
      where: 'id = ?',
      whereArgs: [id],
      limit: 1,
    );
    return filas.firstOrNull;
  }

  Future<List<Fila>> leerMemes(int usuarioId) async {
    final db = await _baseDatos.abrir();
    return db.rawQuery(
      '''
      SELECT m.id, m.texto_superior, m.texto_inferior, m.fecha,
             p.id AS plantilla_id, p.nombre, p.imagen_url
      FROM memes m
      JOIN plantillas p ON p.id = m.plantilla_id
      WHERE m.usuario_id = ?
      ORDER BY m.fecha DESC
    ''',
      [usuarioId],
    );
  }

  /// Devuelve el id del meme creado, o 0 si ya existía uno igual.
  Future<int> insertarMeme({
    required int usuarioId,
    required int plantillaId,
    required String textoSuperior,
    required String textoInferior,
    required DateTime fecha,
  }) async {
    final db = await _baseDatos.abrir();
    return db.insert('memes', {
      'usuario_id': usuarioId,
      'plantilla_id': plantillaId,
      'texto_superior': textoSuperior,
      'texto_inferior': textoInferior,
      'fecha': fecha.toIso8601String(),
    }, conflictAlgorithm: ConflictAlgorithm.ignore);
  }

  /// Devuelve el número de filas borradas.
  Future<int> borrarMeme(int id) async {
    final db = await _baseDatos.abrir();
    return db.delete('memes', where: 'id = ?', whereArgs: [id]);
  }
}
```

`typedef Fila` solo da un nombre corto al tipo `Map<String, Object?>` para que el código se lea mejor.

## Consultar con `query`

`query` construye un `SELECT` a partir de sus argumentos:

| Argumento | SQL equivalente |
| --- | --- |
| `'usuarios'` | `FROM usuarios` |
| `where: 'id = ?'` | `WHERE id = ?` |
| `whereArgs: [id]` | El valor de cada `?`, en orden |
| `orderBy: 'nombre'` | `ORDER BY nombre` |
| `limit: 1` | `LIMIT 1` |

Siempre devuelve una lista de filas, aunque solo haya una o ninguna. `firstOrNull` devuelve la primera o `null` si la lista está vacía.

## Por qué `?` y `whereArgs`

Nunca escribas los valores dentro del texto de la consulta:

```dart
// MAL: no lo hagas
db.rawQuery("SELECT * FROM usuarios WHERE correo = '$correo'");
```

Si alguien escribe en el campo de correo un texto como `' OR '1'='1`, la consulta cambiaría de significado y devolvería todos los usuarios. Es la **inyección SQL** que viste en primer curso. Con `?`, el valor viaja aparte y la base de datos lo trata siempre como un dato, nunca como parte de la instrucción. Además, no hay que preocuparse por las comillas de los textos de los memes, que las tendrán a menudo.

## Unir tablas con `rawQuery`

`query` trabaja con una sola tabla. Para un `JOIN` usamos **`rawQuery`**, que recibe la sentencia completa y la lista de valores de los `?`. En `leerMemes` unimos cada meme con su plantilla para obtener el nombre y la imagen; `AS plantilla_id` evita que las dos columnas `id` se confundan en el resultado.

## Insertar y borrar

- **`insert(tabla, valores)`** recibe un mapa con los nombres de las columnas y devuelve el `id` de la fila creada. Las columnas que no aparecen toman su valor por defecto; `id` se genera solo gracias a `AUTOINCREMENT`.
- **`conflictAlgorithm: ConflictAlgorithm.ignore`** indica qué hacer si se incumple una restricción `UNIQUE`: en lugar de lanzar una excepción, no inserta nada y devuelve 0. Así, guardar dos veces el mismo meme no produce un error.
- **`delete(tabla, where:, whereArgs:)`** devuelve cuántas filas ha borrado. Sin `where`, borraría **todas** las filas de la tabla.
- **`update(tabla, valores, where:, whereArgs:)`** funciona igual para modificar filas existentes.

### Cuando el valor repetido es un error

`ConflictAlgorithm.ignore` sirve cuando repetir no importa. Otras veces el usuario tiene que saberlo: por ejemplo, al registrar un apodo que ya existe. En ese caso, inserta sin `conflictAlgorithm` y captura la excepción:

```dart
try {
  await db.insert('usuarios', fila);
  return true;
} on DatabaseException catch (e) {
  if (e.isUniqueConstraintError()) return false; // apodo o correo repetido
  rethrow; // cualquier otro error sigue siendo un error
}
```

`DatabaseException` es la excepción de `sqflite` y `isUniqueConstraintError()` indica si la causa ha sido una restricción `UNIQUE`. El repositorio devuelve `false` y el ViewModel muestra un mensaje en el formulario.

### Identificadores de texto

En MemeLab, los identificadores son enteros que genera SQLite. Si tus datos ya usan identificadores de texto, como `'u1'`, declara la columna como `id TEXT PRIMARY KEY` y genera tú el valor de los registros nuevos antes de insertarlos, por ejemplo con `'u${DateTime.now().microsecondsSinceEpoch}'`. Las claves ajenas que apunten a esa tabla también serán `TEXT`.

## Transacciones

Cuando varias operaciones deben hacerse juntas, se agrupan en una **transacción**: si una falla, se deshacen todas. Por ejemplo, para sustituir un meme por una versión corregida, borrando el antiguo y creando el nuevo:

```dart
await db.transaction((txn) async {
  await txn.delete('memes', where: 'id = ?', whereArgs: [memeAnterior]);
  await txn.insert('memes', {
    'usuario_id': usuarioId,
    'plantilla_id': plantillaId,
    'texto_superior': textoSuperior,
    'texto_inferior': textoInferior,
    'fecha': DateTime.now().toIso8601String(),
  });
});
```

Dentro de la transacción se usa **`txn`**, no `db`. Si usaras `db`, la operación quedaría fuera de la transacción y además se bloquearía esperando a que esta terminara.

### Un registro y sus filas relacionadas

El caso más habitual es guardar un registro **padre** y varias filas **hijas** que apuntan a él. Piensa en una colección de memes con un nombre («Memes de exámenes») y los memes que contiene. Las filas hijas necesitan el `id` de la colección, que no existe hasta que se inserta. `txn.insert` lo devuelve:

```dart
await db.transaction((txn) async {
  final coleccionId = await txn.insert('colecciones', {
    'usuario_id': usuarioId,
    'nombre': 'Memes de exámenes',
  });
  for (final memeId in memesElegidos) {
    await txn.insert('memes_coleccion', {
      'coleccion_id': coleccionId,
      'meme_id': memeId,
    });
  }
});
```

Si falla la inserción de una fila hija, la transacción deshace también la colección: nunca queda una colección a medias. En la Entrega 3 usarás este esquema para guardar un recordatorio junto con sus tareas. Si el `id` del padre es de texto, genéralo antes de la transacción y úsalo en las dos inserciones.

## Comparar sin distinguir mayúsculas

El apodo y el correo se guardan en minúsculas al insertarlos, y `buscarUsuario` convierte a minúsculas lo que escribe el usuario antes de comparar. Así la comparación es directa (`apodo = ?`) y funciona con cualquier carácter.

Si tuvieras que comparar columnas con mayúsculas, SQLite ofrece `LOWER(columna) = ?`, pero esa función solo convierte las letras del alfabeto inglés (ASCII): `LOWER('ÁNGEL')` devuelve `Ángel`, no `ángel`, y tampoco convierte la `Ñ`. Por eso es más seguro guardar ya en minúsculas los valores que se van a comparar.

Continúa con [El repositorio sobre la base de datos](../repositorio-sqlite/).
