---
title: "Consultar i modificar dades"
sidebar:
  order: 3
---

Amb la base de dades creada, escrivim un servici amb les consultes que necessita el catàleg. El servici treballa amb **files**: `sqflite` torna cada fila com un `Map<String, Object?>`, on la clau és el nom de la columna. La conversió a models de domini la farà el repositori en la pàgina següent.

## El servici de consultes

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

`typedef Fila` només dona un nom curt al tipus `Map<String, Object?>` perquè el codi es llija millor.

## Consultar amb `query`

`query` construïx un `SELECT` a partir dels seus arguments:

| Argument | SQL equivalent |
| --- | --- |
| `'usuarios'` | `FROM usuarios` |
| `where: 'id = ?'` | `WHERE id = ?` |
| `whereArgs: [id]` | El valor de cada `?`, en ordre |
| `orderBy: 'titulo'` | `ORDER BY titulo` |
| `limit: 1` | `LIMIT 1` |

Sempre torna una llista de files, encara que només n’hi haja una o cap. `firstOrNull` torna la primera o `null` si la llista està buida.

## Per què `?` i `whereArgs`

No escrigues mai els valors dins del text de la consulta:

```dart
// MAL: no lo hagas
db.rawQuery("SELECT * FROM usuarios WHERE correo = '$correo'");
```

Si algú escriu en el camp de correu un text com `' OR '1'='1`, la consulta canviaria de significat i tornaria tots els usuaris. És la **injecció SQL** que vas veure en primer curs. Amb `?`, el valor viatja a banda i la base de dades el tracta sempre com una dada, mai com a part de la instrucció. A més, no cal preocupar-se per les cometes ni pels accents.

## Unir taules amb `rawQuery`

`query` treballa amb una sola taula. Per a un `JOIN` usem **`rawQuery`**, que rep la sentència completa i la llista de valors dels `?`. En `leerInscripciones` unim cada inscripció amb el seu taller per a obtindre el títol; `AS taller_id` evita que les dos columnes `id` es confonguen en el resultat.

## Inserir i esborrar

- **`insert(tabla, valores)`** rep un mapa amb els noms de les columnes i torna l’`id` de la fila creada. Les columnes que no apareixen prenen el seu valor per defecte; `id` es genera sol gràcies a `AUTOINCREMENT`.
- **`conflictAlgorithm: ConflictAlgorithm.ignore`** indica què fer si s’incomplix una restricció `UNIQUE`: en lloc de llançar una excepció, no inserix res i torna 0. Així, inscriure’s dos vegades en el mateix taller no produïx un error.
- **`delete(tabla, where:, whereArgs:)`** torna quantes files ha esborrat. Sense `where`, esborraria **totes** les files de la taula.
- **`update(tabla, valores, where:, whereArgs:)`** funciona igual per a modificar files existents.

### Quan el valor repetit és un error

`ConflictAlgorithm.ignore` servix quan repetir no importa. Altres vegades l’usuari ho ha de saber: per exemple, en registrar un correu que ja existix. En eixe cas, inserix sense `conflictAlgorithm` i captura l’excepció:

```dart
try {
  await db.insert('usuarios', fila);
  return true;
} on DatabaseException catch (e) {
  if (e.isUniqueConstraintError()) return false; // correo repetido
  rethrow; // cualquier otro error sigue siendo un error
}
```

`DatabaseException` és l’excepció de `sqflite` i `isUniqueConstraintError()` indica si la causa ha sigut una restricció `UNIQUE`. El repositori torna `false` i el ViewModel mostra un missatge en el formulari.

### Identificadors de text

En el catàleg, els identificadors són enters que genera SQLite. Si les teues dades ja usen identificadors de text, com `'u1'`, declara la columna com `id TEXT PRIMARY KEY` i genera tu el valor dels registres nous abans d’inserir-los, per exemple amb `'u${DateTime.now().microsecondsSinceEpoch}'`. Les claus alienes que apunten a eixa taula també seran `TEXT`.

## Transaccions

Quan diverses operacions s’han de fer juntes, s’agrupen en una **transacció**: si una falla, es desfan totes. Per exemple, per a canviar un usuari de taller esborrant una inscripció i creant-ne una altra:

```dart
await db.transaction((txn) async {
  await txn.delete('inscripciones', where: 'id = ?', whereArgs: [inscripcionAnterior]);
  await txn.insert('inscripciones', {'usuario_id': usuarioId, 'taller_id': tallerNuevo, 'fecha': ahora});
});
```

Dins de la transacció s’usa **`txn`**, no `db`. Si usares `db`, l’operació quedaria fora de la transacció i, a més, es bloquejaria esperant que esta acabara.

### Un registre i les seues files relacionades

El cas més habitual és guardar un registre **pare** i diverses files **filles** que hi apunten. Pensa en una comanda d’una cafeteria amb les seues línies: un café, una torrada… Les línies necessiten l’`id` de la comanda, que no existix fins que s’inserix. `txn.insert` el torna:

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

Si falla la inserció d’una línia, la transacció desfà també la comanda: mai no queda una comanda a mitges. En l’Entrega 3 usaràs este esquema per a guardar un recordatori junt amb les seues tasques. Si l’`id` del pare és de text, genera’l abans de la transacció i usa’l en les dos insercions.

## Comparar sense distingir majúscules

`LOWER(nombre) = ?` compara el nom en minúscules. La funció `LOWER` de SQLite només convertix les lletres de l’alfabet anglés (ASCII): `LOWER('ÁNGEL')` torna `Ángel`, no `ángel`, i tampoc no convertix la `Ñ`. Per això el correu es guarda ja en minúscules en inserir-lo i es compara directament. Per als noms de les dades d’exemple, sense majúscules accentuades, és suficient.

Continua amb [El repositori sobre la base de dades](../repositorio-sqlite/).
