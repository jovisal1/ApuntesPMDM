---
title: "Errores habituales y comprobaciones"
sidebar:
  order: 7
---

## Errores habituales

- **Olvidar `await`.** `db.insert(...)` sin `await` devuelve el `Future` y continúa. Si a continuación se recarga la lista, la inscripción todavía no está guardada. El analizador avisa con `unawaited_futures` si activas esa regla.
- **Abrir la base de datos en cada consulta.** Cada `openDatabase` cuesta tiempo. Ábrela una vez y reutiliza el `Future`, como hace `BaseDatosService.abrir()`.
- **Escribir los valores dentro del SQL.** Usa siempre `?` y `whereArgs`; concatenar texto permite la inyección SQL y falla con las comillas.
- **Cambiar `onCreate` sin subir la versión.** En los dispositivos donde la base de datos ya existe, el cambio no se aplica y las consultas fallan con «no such column».
- **Olvidar `PRAGMA foreign_keys = ON`.** Las claves ajenas no se comprueban y `ON DELETE CASCADE` no hace nada.
- **Confundir `db` y `txn` en una transacción.** Dentro de `db.transaction`, todas las operaciones usan `txn`.
- **`delete` sin `where`.** Borra todas las filas de la tabla.
- **Convertir mal los tipos.** Una fecha guardada con `toString()` en lugar de `toIso8601String()`, o un `id` leído como `String` cuando es `int`, falla al convertir la fila.
- **Probar en Chrome.** `sqflite` no funciona en la web sin configuración adicional; ejecuta en un emulador o un dispositivo.

## Comprobaciones

| Comprobación | Resultado esperado |
| --- | --- |
| Primera ejecución tras instalar | Los talleres y usuarios de ejemplo aparecen; se han cargado desde `onCreate`. |
| Inscribirse, cerrar la aplicación y volver a abrirla | La inscripción sigue en Mi cuenta. |
| Inscribirse dos veces en el mismo taller | No se duplica; el botón aparece desactivado. |
| Dos usuarios distintos | Cada uno ve solo sus inscripciones. |
| Cancelar una inscripción y reiniciar | No vuelve a aparecer. |
| Desinstalar e instalar de nuevo (sin copia de seguridad de Android activa, o con `allowBackup="false"`) | Se parte de los datos de ejemplo, sin inscripciones. |
| Subir la versión a 2 con datos guardados | `onUpgrade` añade la columna y las inscripciones anteriores se conservan. |
| `flutter analyze` | Sin errores. |

## Inspeccionar la base de datos

Si una consulta no devuelve lo que esperas, puedes mirar el contenido real de la base de datos:

- **Android Studio**: *View → Tool Windows → App Inspection → Database Inspector* muestra las tablas de la aplicación en ejecución y permite lanzar consultas.
- Desde el código, un `debugPrint(await db.rawQuery('SELECT * FROM inscripciones'))` temporal muestra las filas en la consola.

En el apartado siguiente, los talleres tendrán valoraciones que comparten todos los usuarios y que llegan desde un servidor.

Continúa con [Datos remotos](../../datos-remotos/).
