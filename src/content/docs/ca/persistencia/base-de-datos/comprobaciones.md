---
title: "Errors habituals i comprovacions"
sidebar:
  order: 7
---

## Errors habituals

- **Oblidar `await`.** `db.insert(...)` sense `await` torna el `Future` i continua. Si a continuació es recarrega la llista, el mem encara no està guardat. L’analitzador avisa amb `unawaited_futures` si actives eixa regla.
- **Obrir la base de dades en cada consulta.** Cada `openDatabase` costa temps. Obri-la una vegada i reutilitza el `Future`, com fa `BaseDatosService.abrir()`.
- **Escriure els valors dins de l’SQL.** Usa sempre `?` i `whereArgs`; concatenar text permet la injecció SQL i falla amb les cometes, molt habituals en els textos dels mems.
- **Canviar `onCreate` sense pujar la versió.** En els dispositius on la base de dades ja existix, el canvi no s’aplica i les consultes fallen amb «no such column».
- **Oblidar `PRAGMA foreign_keys = ON`.** Les claus alienes no es comproven i `ON DELETE CASCADE` no fa res.
- **Confondre `db` i `txn` en una transacció.** Dins de `db.transaction`, totes les operacions usen `txn`.
- **`delete` sense `where`.** Esborra totes les files de la taula.
- **Convertir malament els tipus.** Una data guardada amb `toString()` en lloc de `toIso8601String()`, o un `id` llegit com a `String` quan és `int`, falla en convertir la fila.
- **Donar a cada pantalla la seua pròpia còpia de dades compartides.** Si l’editor i Mis memes tingueren ViewModels diferents, el mem guardat no apareixeria fins a reiniciar. Les dades que canvien en una pestanya i es veuen en una altra van en un ViewModel compartit.
- **Provar en Chrome.** `sqflite` no funciona en la web sense configuració addicional; executa en un emulador o un dispositiu.

## Comprovacions

| Comprovació | Resultat esperat |
| --- | --- |
| Primera execució després d’instal·lar | Les plantilles i els usuaris d’exemple apareixen; s’han carregat des d’`onCreate`. |
| Guardar un mem, tancar l’aplicació i tornar-la a obrir | El mem continua en Mis memes. |
| Guardar dos vegades el mateix mem | No es duplica: «Ya tenías este meme». |
| Dos usuaris diferents | Cada un veu només els seus mems. |
| Esborrar un mem i reiniciar | No torna a aparéixer. |
| Desinstal·lar i instal·lar de nou (sense còpia de seguretat d’Android activa, o amb `allowBackup="false"`) | Es partix de les dades d’exemple, sense mems. |
| Pujar la versió a 2 amb mems guardats | `onUpgrade` afig la columna i els mems anteriors es conserven. |
| `flutter analyze` | Sense errors. |

## Inspeccionar la base de dades

Si una consulta no torna el que esperes, pots mirar el contingut real de la base de dades:

- **Android Studio**: *View → Tool Windows → App Inspection → Database Inspector* mostra les taules de l’aplicació en execució i permet llançar consultes.
- Des del codi, un `debugPrint('${await db.rawQuery('SELECT * FROM memes')}')` temporal mostra les files en la consola.

## Per a practicar

1. Usa la columna `favorito` de la versió 2: afig al contracte un mètode `marcarFavorito(String memeId, bool favorito)`, fes que `Meme` tinga un camp `favorito` i mostra en cada targeta de Mis memes un `IconButton` amb una estrela.
2. Afig a Mis memes un filtre **Solo favoritos**: un paràmetre de `leerMemes` que, quan està actiu, afig `AND m.favorito = 1` a la consulta.

En l’apartat següent, els mems eixiran del telèfon: els publicaràs en un mur que comparteix tota la classe.

Continua amb [Dades remotes](../../datos-remotos/).
