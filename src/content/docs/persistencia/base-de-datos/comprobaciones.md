---
title: "Errores habituales y comprobaciones"
sidebar:
  order: 7
---

## Errores habituales

- **Olvidar `await`.** `db.insert(...)` sin `await` devuelve el `Future` y continúa. Si a continuación se recarga la lista, el meme todavía no está guardado. El analizador avisa con `unawaited_futures` si activas esa regla.
- **Abrir la base de datos en cada consulta.** Cada `openDatabase` cuesta tiempo. Ábrela una vez y reutiliza el `Future`, como hace `BaseDatosService.abrir()`.
- **Escribir los valores dentro del SQL.** Usa siempre `?` y `whereArgs`; concatenar texto permite la inyección SQL y falla con las comillas, muy habituales en los textos de los memes.
- **Cambiar `onCreate` sin subir la versión.** En los dispositivos donde la base de datos ya existe, el cambio no se aplica y las consultas fallan con «no such column».
- **Olvidar `PRAGMA foreign_keys = ON`.** Las claves ajenas no se comprueban y `ON DELETE CASCADE` no hace nada.
- **Confundir `db` y `txn` en una transacción.** Dentro de `db.transaction`, todas las operaciones usan `txn`.
- **`delete` sin `where`.** Borra todas las filas de la tabla.
- **Convertir mal los tipos.** Una fecha guardada con `toString()` en lugar de `toIso8601String()`, o un `id` leído como `String` cuando es `int`, falla al convertir la fila.
- **Dar a cada pantalla su propia copia de datos compartidos.** Si el editor y Mis memes tuvieran ViewModels distintos, el meme guardado no aparecería hasta reiniciar. Los datos que cambian en una pestaña y se ven en otra van en un ViewModel compartido.
- **Probar en Chrome.** `sqflite` no funciona en la web sin configuración adicional; ejecuta en un emulador o un dispositivo.

## Comprobaciones

| Comprobación | Resultado esperado |
| --- | --- |
| Primera ejecución tras instalar | Las plantillas y los usuarios de ejemplo aparecen; se han cargado desde `onCreate`. |
| Guardar un meme, cerrar la aplicación y volver a abrirla | El meme sigue en Mis memes. |
| Guardar dos veces el mismo meme | No se duplica: «Ya tenías este meme». |
| Dos usuarios distintos | Cada uno ve solo sus memes. |
| Borrar un meme y reiniciar | No vuelve a aparecer. |
| Desinstalar e instalar de nuevo (sin copia de seguridad de Android activa, o con `allowBackup="false"`) | Se parte de los datos de ejemplo, sin memes. |
| Subir la versión a 2 con memes guardados | `onUpgrade` añade la columna y los memes anteriores se conservan. |
| `flutter analyze` | Sin errores. |

## Inspeccionar la base de datos

Si una consulta no devuelve lo que esperas, puedes mirar el contenido real de la base de datos:

- **Android Studio**: *View → Tool Windows → App Inspection → Database Inspector* muestra las tablas de la aplicación en ejecución y permite lanzar consultas.
- Desde el código, un `debugPrint('${await db.rawQuery('SELECT * FROM memes')}')` temporal muestra las filas en la consola.

## Para practicar

1. Usa la columna `favorito` de la versión 2: añade al contrato un método `marcarFavorito(String memeId, bool favorito)`, haz que `Meme` tenga un campo `favorito` y muestra en cada tarjeta de Mis memes un `IconButton` con una estrella.
2. Añade a Mis memes un filtro **Solo favoritos**: un parámetro de `leerMemes` que, cuando está activo, añade `AND m.favorito = 1` a la consulta.

En el apartado siguiente, los memes saldrán del teléfono: los publicarás en un muro que comparte toda la clase.

Continúa con [Datos remotos](../../datos-remotos/).
