---
title: "Consultar i modificar dades"
sidebar:
  order: 3
---

Amb la base de dades creada, escrivim un servici amb les consultes que necessita MemeLab. El servici treballa amb **files**: `sqflite` torna cada fila com un `Map<String, Object?>`, on la clau és el nom de la columna. La conversió a models de domini la farà el repositori en la pàgina següent.

## El servici de consultes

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

`typedef Fila` només dona un nom curt al tipus `Map<String, Object?>` perquè el codi es llija millor.

## Consultar amb `query`

`query` construïx un `SELECT` a partir dels seus arguments:

| Argument | SQL equivalent |
| --- | --- |
| `'usuarios'` | `FROM usuarios` |
| `where: 'id = ?'` | `WHERE id = ?` |
| `whereArgs: [id]` | El valor de cada `?`, en orde |
| `orderBy: 'nombre'` | `ORDER BY nombre` |
| `limit: 1` | `LIMIT 1` |

Sempre torna una llista de files, encara que només n’hi haja una o cap. `firstOrNull` torna la primera o `null` si la llista està buida.

## Per què `?` i `whereArgs`

No escrigues mai els valors dins del text de la consulta:

```dart
// MAL: no lo hagas
db.rawQuery("SELECT * FROM usuarios WHERE correo = '$correo'");
```

Si algú escriu en el camp de correu un text com `' OR '1'='1`, la consulta canviaria de significat i tornaria tots els usuaris. És la **injecció SQL** que vas veure en primer curs. Amb `?`, el valor viatja a banda i la base de dades el tracta sempre com una dada, mai com a part de la instrucció. A més, no cal preocupar-se per les cometes dels textos dels mems, que les tindran sovint.

## Unir taules amb `rawQuery`

`query` treballa amb una sola taula. Per a un `JOIN` usem **`rawQuery`**, que rep la sentència completa i la llista de valors dels `?`. En `leerMemes` unim cada mem amb la seua plantilla per a obtindre el nom i la imatge; `AS plantilla_id` evita que les dos columnes `id` es confonguen en el resultat.

## Inserir i esborrar

- **`insert(taula, valors)`** rep un mapa amb els noms de les columnes i torna l’`id` de la fila creada. Les columnes que no apareixen prenen el seu valor per defecte; `id` es genera sol gràcies a `AUTOINCREMENT`.
- **`conflictAlgorithm: ConflictAlgorithm.ignore`** indica què fer si s’incomplix una restricció `UNIQUE`: en lloc de llançar una excepció, no inserix res i torna 0. Així, guardar dos vegades el mateix mem no produïx un error.
- **`delete(taula, where:, whereArgs:)`** torna quantes files ha esborrat. Sense `where`, esborraria **totes** les files de la taula.
- **`update(taula, valors, where:, whereArgs:)`** funciona igual per a modificar files existents.

### Quan el valor repetit és un error

`ConflictAlgorithm.ignore` servix quan repetir no importa. Altres vegades l’usuari ho ha de saber: per exemple, en registrar un sobrenom que ja existix. En eixe cas, inserix sense `conflictAlgorithm` i captura l’excepció:

```dart
try {
  await db.insert('usuarios', fila);
  return true;
} on DatabaseException catch (e) {
  if (e.isUniqueConstraintError()) return false; // apodo o correo repetido
  rethrow; // cualquier otro error sigue siendo un error
}
```

`DatabaseException` és l’excepció de `sqflite` i `isUniqueConstraintError()` indica si la causa ha sigut una restricció `UNIQUE`. El repositori torna `false` i el ViewModel mostra un missatge en el formulari.

### Identificadors de text

En MemeLab, els identificadors són enters que genera SQLite. Si les teues dades ja usen identificadors de text, com `'u1'`, declara la columna com `id TEXT PRIMARY KEY` i genera tu el valor dels registres nous abans d’inserir-los, per exemple amb `'u${DateTime.now().microsecondsSinceEpoch}'`. Les claus alienes que apunten a eixa taula també seran `TEXT`.

## Transaccions

Quan diverses operacions s’han de fer juntes, s’agrupen en una **transacció**: si una falla, es desfan totes. Per exemple, per a substituir un mem per una versió corregida, esborrant l’antic i creant el nou:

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

Dins de la transacció s’usa **`txn`**, no `db`. Si usares `db`, l’operació quedaria fora de la transacció i a més es bloquejaria esperant que esta acabara.

### Un registre i les seues files relacionades

El cas més habitual és guardar un registre **pare** i diverses files **filles** que hi apunten. Pensa en una col·lecció de mems amb un nom («Memes de exámenes») i els mems que conté. Les files filles necessiten l’`id` de la col·lecció, que no existix fins que s’inserix. `txn.insert` el torna:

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

Si falla la inserció d’una fila filla, la transacció desfà també la col·lecció: mai no queda una col·lecció a mitges. En l’Entrega 3 usaràs este esquema per a guardar un recordatori junt amb les seues tasques. Si l’`id` del pare és de text, genera’l abans de la transacció i usa’l en les dos insercions.

## Comparar sense distingir majúscules

El sobrenom i el correu es guarden en minúscules en inserir-los, i `buscarUsuario` convertix a minúscules el que escriu l’usuari abans de comparar. Així la comparació és directa (`apodo = ?`) i funciona amb qualsevol caràcter.

Si hagueres de comparar columnes amb majúscules, SQLite oferix `LOWER(columna) = ?`, però eixa funció només convertix les lletres de l’alfabet anglés (ASCII): `LOWER('ÀNGEL')` torna `Àngel`, no `àngel`, i tampoc convertix la `Ç`. Per això és més segur guardar ja en minúscules els valors que es compararan.

Continua amb [El repositori sobre la base de dades](../repositorio-sqlite/).
