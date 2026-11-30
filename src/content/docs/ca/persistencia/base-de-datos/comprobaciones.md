---
title: "Errors habituals i comprovacions"
sidebar:
  order: 7
---

## Errors habituals

- **Oblidar `await`.** `db.insert(...)` sense `await` torna el `Future` i continua. Si a continuació es recarrega la llista, la inscripció encara no està guardada. L’analitzador avisa amb `unawaited_futures` si actives eixa regla.
- **Obrir la base de dades en cada consulta.** Cada `openDatabase` costa temps. Obri-la una vegada i reutilitza el `Future`, com fa `BaseDatosService.abrir()`.
- **Escriure els valors dins de l’SQL.** Usa sempre `?` i `whereArgs`; concatenar text permet la injecció SQL i falla amb les cometes.
- **Canviar `onCreate` sense pujar la versió.** En els dispositius on la base de dades ja existix, el canvi no s’aplica i les consultes fallen amb «no such column».
- **Oblidar `PRAGMA foreign_keys = ON`.** Les claus alienes no es comproven i `ON DELETE CASCADE` no fa res.
- **Confondre `db` i `txn` en una transacció.** Dins de `db.transaction`, totes les operacions usen `txn`.
- **`delete` sense `where`.** Esborra totes les files de la taula.
- **Convertir malament els tipus.** Una data guardada amb `toString()` en lloc de `toIso8601String()`, o un `id` llegit com a `String` quan és `int`, falla en convertir la fila.
- **Provar en Chrome.** `sqflite` no funciona en la web sense configuració addicional; executa en un emulador o un dispositiu.

## Comprovacions

| Comprovació | Resultat esperat |
| --- | --- |
| Primera execució després d’instal·lar | Apareixen els tallers i usuaris d’exemple; s’han carregat des d’`onCreate`. |
| Inscriure’s, tancar l’aplicació i tornar-la a obrir | La inscripció continua en Mi cuenta. |
| Inscriure’s dos vegades en el mateix taller | No es duplica; el botó apareix desactivat. |
| Dos usuaris diferents | Cada un veu només les seues inscripcions. |
| Cancel·lar una inscripció i reiniciar | No torna a aparéixer. |
| Desinstal·lar i instal·lar de nou (sense còpia de seguretat d’Android activa, o amb `allowBackup="false"`) | Es partix de les dades d’exemple, sense inscripcions. |
| Pujar la versió a 2 amb dades guardades | `onUpgrade` afig la columna i les inscripcions anteriors es conserven. |
| `flutter analyze` | Sense errors. |

## Inspeccionar la base de dades

Si una consulta no torna el que esperes, pots mirar el contingut real de la base de dades:

- **Android Studio**: *View → Tool Windows → App Inspection → Database Inspector* mostra les taules de l’aplicació en execució i permet llançar consultes.
- Des del codi, un `debugPrint(await db.rawQuery('SELECT * FROM inscripciones'))` temporal mostra les files en la consola.

En l’apartat següent, els tallers tindran valoracions que compartixen tots els usuaris i que arriben des d’un servidor.

Continua amb [Dades remotes](../../datos-remotos/).
