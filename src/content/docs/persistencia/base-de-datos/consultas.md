---
title: "Consultar y modificar datos"
sidebar:
  order: 3
---

Con la base de datos creada, escribimos un servicio con las consultas que necesita el catálogo. El servicio trabaja con **filas**: `sqflite` devuelve cada fila como un `Map<String, Object?>`, donde la clave es el nombre de la columna. La conversión a modelos de dominio la hará el repositorio en la página siguiente.

## El servicio de consultas

`lib/data/services/inscripciones_sqlite_service.dart`

```dart
import 'package:sqflite/sqflite.dart';
import 'base_datos_service.dart';

typedef Fila = Map<String, Object?>;

class InscripcionesSqliteService {
  const InscripcionesSqliteService(this._baseDatos);

  final BaseDatosService _baseDatos;

  Future<List<Fila>> leerTalleres() async {
    final db = await _baseDatos.abrir();
    return db.query('talleres', orderBy: 'titulo');
  }

  Future<Fila?> buscarUsuario(String nombre, String correo) async {
    final db = await _baseDatos.abrir();
    final filas = await db.query(
      'usuarios',
      where: 'LOWER(nombre) = ? AND correo = ?',
      whereArgs: [nombre.trim().toLowerCase(), correo.trim().toLowerCase()],
      limit: 1,
    );
    return filas.firstOrNull;
  }

  Future<Fila?> buscarUsuarioPorId(int id) async {
    final db = await _baseDatos.abrir();
    final filas = await db.query('usuarios', where: 'id = ?', whereArgs: [id], limit: 1);
    return filas.firstOrNull;
  }

  Future<List<Fila>> leerInscripciones(int usuarioId) async {
    final db = await _baseDatos.abrir();
    return db.rawQuery('''
      SELECT i.id, i.fecha, t.id AS taller_id, t.titulo
      FROM inscripciones i
      JOIN talleres t ON t.id = i.taller_id
      WHERE i.usuario_id = ?
      ORDER BY i.fecha DESC
    ''', [usuarioId]);
  }

  /// Devuelve el id de la inscripción creada, o 0 si ya existía.
  Future<int> insertarInscripcion(int usuarioId, int tallerId, DateTime fecha) async {
    final db = await _baseDatos.abrir();
    return db.insert(
      'inscripciones',
      {'usuario_id': usuarioId, 'taller_id': tallerId, 'fecha': fecha.toIso8601String()},
      conflictAlgorithm: ConflictAlgorithm.ignore,
    );
  }

  /// Devuelve el número de filas borradas.
  Future<int> borrarInscripcion(int id) async {
    final db = await _baseDatos.abrir();
    return db.delete('inscripciones', where: 'id = ?', whereArgs: [id]);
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
| `orderBy: 'titulo'` | `ORDER BY titulo` |
| `limit: 1` | `LIMIT 1` |

Siempre devuelve una lista de filas, aunque solo haya una o ninguna. `firstOrNull` devuelve la primera o `null` si la lista está vacía.

## Por qué `?` y `whereArgs`

Nunca escribas los valores dentro del texto de la consulta:

```dart
// MAL: no lo hagas
db.rawQuery("SELECT * FROM usuarios WHERE correo = '$correo'");
```

Si alguien escribe en el campo de correo un texto como `' OR '1'='1`, la consulta cambiaría de significado y devolvería todos los usuarios. Es la **inyección SQL** que viste en primer curso. Con `?`, el valor viaja aparte y la base de datos lo trata siempre como un dato, nunca como parte de la instrucción. Además, no hay que preocuparse por las comillas ni por los acentos.

## Unir tablas con `rawQuery`

`query` trabaja con una sola tabla. Para un `JOIN` usamos **`rawQuery`**, que recibe la sentencia completa y la lista de valores de los `?`. En `leerInscripciones` unimos cada inscripción con su taller para obtener el título; `AS taller_id` evita que las dos columnas `id` se confundan en el resultado.

## Insertar y borrar

- **`insert(tabla, valores)`** recibe un mapa con los nombres de las columnas y devuelve el `id` de la fila creada. Las columnas que no aparecen toman su valor por defecto; `id` se genera solo gracias a `AUTOINCREMENT`.
- **`conflictAlgorithm: ConflictAlgorithm.ignore`** indica qué hacer si se incumple una restricción `UNIQUE`: en lugar de lanzar una excepción, no inserta nada y devuelve 0. Así, inscribirse dos veces en el mismo taller no produce un error.
- **`delete(tabla, where:, whereArgs:)`** devuelve cuántas filas ha borrado. Sin `where`, borraría **todas** las filas de la tabla.
- **`update(tabla, valores, where:, whereArgs:)`** funciona igual para modificar filas existentes.

### Cuando el valor repetido es un error

`ConflictAlgorithm.ignore` sirve cuando repetir no importa. Otras veces el usuario tiene que saberlo: por ejemplo, al registrar un correo que ya existe. En ese caso, inserta sin `conflictAlgorithm` y captura la excepción:

```dart
try {
  await db.insert('usuarios', fila);
  return true;
} on DatabaseException catch (e) {
  if (e.isUniqueConstraintError()) return false; // correo repetido
  rethrow; // cualquier otro error sigue siendo un error
}
```

`DatabaseException` es la excepción de `sqflite` y `isUniqueConstraintError()` indica si la causa ha sido una restricción `UNIQUE`. El repositorio devuelve `false` y el ViewModel muestra un mensaje en el formulario.

### Identificadores de texto

En el catálogo, los identificadores son enteros que genera SQLite. Si tus datos ya usan identificadores de texto, como `'u1'`, declara la columna como `id TEXT PRIMARY KEY` y genera tú el valor de los registros nuevos antes de insertarlos, por ejemplo con `'u${DateTime.now().microsecondsSinceEpoch}'`. Las claves ajenas que apunten a esa tabla también serán `TEXT`.

## Transacciones

Cuando varias operaciones deben hacerse juntas, se agrupan en una **transacción**: si una falla, se deshacen todas. Por ejemplo, para cambiar a un usuario de taller borrando una inscripción y creando otra:

```dart
await db.transaction((txn) async {
  await txn.delete('inscripciones', where: 'id = ?', whereArgs: [inscripcionAnterior]);
  await txn.insert('inscripciones', {'usuario_id': usuarioId, 'taller_id': tallerNuevo, 'fecha': ahora});
});
```

Dentro de la transacción se usa **`txn`**, no `db`. Si usaras `db`, la operación quedaría fuera de la transacción y además se bloquearía esperando a que esta terminara.

### Un registro y sus filas relacionadas

El caso más habitual es guardar un registro **padre** y varias filas **hijas** que apuntan a él. Piensa en un pedido de una cafetería con sus líneas: un café, una tostada… Las líneas necesitan el `id` del pedido, que no existe hasta que se inserta. `txn.insert` lo devuelve:

```dart
await db.transaction((txn) async {
  final pedidoId = await txn.insert('pedidos', {
    'usuario_id': usuarioId,
    'fecha': DateTime.now().toIso8601String(),
  });
  for (final linea in lineas) {
    await txn.insert('lineas_pedido', {
      'pedido_id': pedidoId,
      'producto': linea.producto,
      'precio_centimos': linea.precioCentimos,
    });
  }
});
```

Si falla la inserción de una línea, la transacción deshace también el pedido: nunca queda un pedido a medias. En la Entrega 3 usarás este esquema para guardar un recordatorio junto con sus tareas. Si el `id` del padre es de texto, genéralo antes de la transacción y úsalo en las dos inserciones.

## Comparar sin distinguir mayúsculas

`LOWER(nombre) = ?` compara el nombre en minúsculas. La función `LOWER` de SQLite solo convierte las letras del alfabeto inglés (ASCII): `LOWER('ÁNGEL')` devuelve `Ángel`, no `ángel`, y tampoco convierte la `Ñ`. Por eso el correo se guarda ya en minúsculas al insertarlo y se compara directamente. Para los nombres de los datos de ejemplo, sin mayúsculas acentuadas, es suficiente.

Continúa con [El repositorio sobre la base de datos](../repositorio-sqlite/).
