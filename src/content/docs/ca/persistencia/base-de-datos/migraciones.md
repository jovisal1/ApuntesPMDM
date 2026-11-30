---
title: "Versions i migracions"
sidebar:
  order: 6
---

Imagina que ja has publicat l’aplicació i centenars de persones tenen inscripcions guardades. En la versió següent vols guardar també si cada inscripció té recordatori. Si et limites a afegir la columna en `onCreate`, no passarà res en els seus dispositius: `onCreate` només s’executa quan el fitxer **no existix**, i en els seus mòbils ja existix.

Per a canviar l’esquema d’una base de dades que ja té dades s’usa una **migració**: un conjunt d’instruccions que porta la base de dades d’una versió a la següent sense perdre el que conté.

## Com decidix `sqflite` què executar

`openDatabase` compara la versió que li passem amb la que té guardada el fitxer:

| Situació | Què s’executa |
| --- | --- |
| El fitxer no existix | `onCreate`, amb l’esquema complet de la versió actual |
| El fitxer té una versió menor | `onUpgrade`, amb la versió anterior i la nova |
| El fitxer té la mateixa versió | Res: només s’obri |
| El fitxer té una versió major | `onDowngrade`, si l’hem definit; si no, no s’executa res: es guarda la versió menor i l’esquema i les dades queden com estaven |

Per això cal mantindre **els dos camins**: `onCreate` crea directament l’última versió per a qui instal·la per primera vegada, i `onUpgrade` transforma la versió anterior per a qui actualitza.

## Afegir una columna en la versió 2

En `base_datos_service.dart`, puja la versió i afig `onUpgrade`:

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
      'ALTER TABLE inscripciones ADD COLUMN recordatorio INTEGER NOT NULL DEFAULT 0',
    );
  }
}
```

I en `_crear`, la taula `inscripciones` inclou ja la columna nova:

```sql
CREATE TABLE inscripciones (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  usuario_id INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
  taller_id INTEGER NOT NULL REFERENCES talleres(id),
  fecha TEXT NOT NULL,
  recordatorio INTEGER NOT NULL DEFAULT 0,
  UNIQUE (usuario_id, taller_id)
)
```

- **`ALTER TABLE … ADD COLUMN`** afig la columna sense tocar les files existents. `DEFAULT 0` dona un valor a les inscripcions que ja estaven guardades.
- **`if (anterior < 2)`** permet encadenar migracions. Quan arribe la versió 3, s’afig un `if (anterior < 3)` davall. Qui actualitze des de la versió 1 executarà els dos blocs en ordre; qui vinga de la 2, només el segon.
- **`INTEGER` amb 0 i 1** representa un booleà, perquè SQLite no té eixe tipus. En llegir, el repositori el convertiria amb `f['recordatorio'] == 1`.
- `onUpgrade` també s’executa dins d’una transacció: si una instrucció falla, la base de dades es queda en la versió anterior i `openDatabase` llança una excepció.

SQLite només permet algunes modificacions amb `ALTER TABLE`: afegir columnes i canviar el nom de taules i, en versions recents, canviar el nom de columnes (des de la 3.25) i eliminar-les (des de la 3.35). La versió de SQLite depén de la d’Android, així que en dispositius antics eixes dos operacions poden no estar disponibles. Per a canviar el tipus d’una columna, o canviar-li el nom o eliminar-la en eixos dispositius, es crea una taula nova, es copien les dades amb `INSERT INTO … SELECT …`, s’esborra l’antiga i es canvia el nom de la nova.

## Durant el desenvolupament

Mentre desenvolupes, és habitual canviar l’esquema moltes vegades. Per a començar de zero:

- **Desinstal·la l’aplicació** de l’emulador o del dispositiu i torna a executar-la. S’esborren la base de dades, les preferències i l’emmagatzematge segur.
- O esborra només la base de dades des del codi, per exemple amb un botó temporal:

```dart
await deleteDatabase(join(await getDatabasesPath(), 'catalogo.db'));
```

Abans de lliurar o publicar, comprova els dos camins: instal·la des de zero (s’executa `onCreate`) i instal·la la versió nova damunt de l’anterior amb dades (s’executa `onUpgrade`).

Continua amb [Errors habituals i comprovacions](../comprobaciones/).
