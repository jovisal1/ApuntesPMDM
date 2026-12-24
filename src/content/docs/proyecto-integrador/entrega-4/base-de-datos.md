---
title: "Base de datos y permisos"
description: "Tablas, relaciones y permisos en Supabase de la cuarta entrega."
sidebar:
  order: 2
---

Los datos que servía json-server pasan a una base de datos PostgreSQL en Supabase. Además de guardarlos, ahora el servidor decide quién puede hacer qué. Todo lo de este apartado se explica en [Leer una tabla](../../../paquetes-y-servicios/servidor-real/leer-una-tabla/) y [Escribir con permisos](../../../paquetes-y-servicios/servidor-real/escribir-con-permisos/).

## Tablas

Crea, al menos, estas tablas. Los nombres de las columnas son orientativos; las relaciones y las restricciones son obligatorias.

| Tabla | Columnas mínimas | Relaciones y restricciones |
| --- | --- | --- |
| `espacios` | `id`, las del catálogo y el detalle (nombre, ubicación, aforo, precio…) y `servicios` | `id` es UUID con valor por defecto. Aforo mayor que cero y precio no negativo, con `check`. `servicios` es `jsonb`. |
| `perfiles` | `id`, `nombre`, `foto_ruta` | `id` es clave ajena a `auth.users` con `on delete cascade`. |
| `reservas` | `id`, `usuario_id`, `espacio_id`, `inicio`, `fin`, los datos de la reserva, el total, `estado` y `servicios_contratados` | `usuario_id` tiene `default auth.uid()` y es clave ajena a `perfiles` con `on delete cascade`. `espacio_id` es clave ajena a `espacios`. `fin` posterior a `inicio`, con `check`. `servicios_contratados` es `jsonb`. |

- Las fechas con hora son `timestamptz`. Conviértelas a la hora local al leerlas y envíalas en hora universal (`fecha.toUtc().toIso8601String()`).
- Los **servicios contratados** guardan el nombre y el precio del momento de reservar, como en las entregas anteriores. Al estar en una columna `jsonb`, viajan con la reserva en una sola petición ([Datos que viajan juntos](../../../paquetes-y-servicios/servidor-real/escribir-con-permisos/#datos-que-viajan-juntos)).
- Inserta en SQL los espacios de ejemplo que tenías en `db.json`, con **UUID fijos** escritos por ti (por ejemplo, `00000000-0000-4000-8000-000000000001`). Así serán los mismos en cualquier proyecto donde se ejecute el archivo. Las reservas de ejemplo no se pueden insertar así, porque necesitan una cuenta: créalas desde la aplicación.

## Datos que siguen en memoria

Los comentarios y la disponibilidad de ejemplo apuntan a espacios y usuarios de las entregas anteriores (`e1`, `u2`…), que ya no existen. Si los mantienes en memoria:

- Cambia los identificadores de los espacios por los UUID fijos que has insertado.
- Guarda el nombre del autor junto a cada comentario de ejemplo, en lugar de buscarlo en el repositorio de usuarios. Las cuentas de otras personas ya no se pueden consultar.

El detalle de cada espacio debe seguir mostrando sus comentarios, su media y sus franjas.

## Permisos

Activa la seguridad por filas en **todas** las tablas, retira los permisos previos con `revoke all` y da solo los permisos de esta lista:

| Tabla | Sin sesión (`anon`) | Con sesión (`authenticated`) |
| --- | --- | --- |
| `espacios` | Consultar | Consultar |
| `perfiles` | Nada | Consultar el propio y cambiar solo `foto_ruta` |
| `reservas` | Nada | Consultar las propias y crear a su nombre |

- En Objetos perdidos, los perfiles eran públicos porque el tablón mostraba al autor. Aquí nadie necesita ver los de otras personas, así que son **privados** ([Filas privadas](../../../paquetes-y-servicios/servidor-real/escribir-con-permisos/#filas-privadas)).
- El `grant insert` de `reservas` enumera las columnas y **no** incluye `usuario_id`.
- El **estado** inicial lo pone la base de datos con un valor por defecto. No forma parte del `grant insert`.

:::note[El precio todavía lo calcula la aplicación]
El servidor acepta el total que recibe. Para esta entrega es suficiente, pero no lo sería si hubiera un pago de verdad: alguien podría enviar otro importe. Cuando haya que cobrar, el precio tendrá que calcularlo el servidor.
:::

## Consultas

| Operación | Resultado esperado |
| --- | --- |
| Catálogo | Los espacios con sus servicios disponibles. |
| Detalle de un espacio | Ese espacio, o `null` si no existe. |
| Mis reservas | Las del usuario, cada una con los datos de su espacio, en una sola consulta con la relación `espacios(…)`. |
| Detalle de una reserva | La reserva, o `null`. Si es de otra cuenta, el servidor tampoco la devuelve. En los dos casos se muestra «Reserva no disponible». |
| Confirmar una reserva | La reserva creada, con el identificador que ha generado el servidor. Encadena `.select()` después de `.insert()` para recibirla. |

Un identificador que no tiene forma de UUID, como el de `/espacios/abc`, hace que la consulta falle con el código `22P02`. Para el usuario es lo mismo que un espacio inexistente: devuelve `null` en ese caso.

## Servicios y repositorios

- Los servicios de Supabase reciben el cliente por el constructor y son los únicos que lo usan.
- Los DTO traducen las columnas de PostgreSQL y comprueban los campos obligatorios.
- Los repositorios de espacios, reservas y recordatorios cumplen los **mismos contratos** de la Entrega 3. El de usuarios se sustituye por uno de cuentas, como `CuentasRepository`, porque ahora hay contraseñas, sesión y foto. Si necesitas cambiar algún otro, explica por qué en el README.
- El `Usuario` de una reserva propia es el de la sesión: su correo no está en `perfiles`.
- Cada petición mantiene el tiempo límite de 10 segundos y los estados de error de la Entrega 3.

## Pruebas de permisos

Hazlas con dos cuentas, Ana y Pau, y anota el resultado en el README. Las que piden cambiar el código son temporales: deshazlas después.

| Prueba | Resultado esperado |
| --- | --- |
| Abrir el catálogo sin sesión | Se ven los espacios. |
| Entrar como Ana y crear una reserva | Aparece en Mis reservas y en la tabla, con su `usuario_id`. |
| Entrar como Pau y abrir Mis reservas | No aparece la de Ana. |
| Como Pau, abrir `/reservas/<id de la reserva de Ana>` | «Reserva no disponible». |
| Quitar del repositorio cualquier filtro por usuario y abrir Mis reservas como Pau | Sigue sin aparecer la de Ana: la protege el servidor. |
| Añadir `usuario_id` de Ana al JSON de la reserva y confirmar como Pau | Mensaje de error. No se crea ninguna reserva. |
| Intentar un `update` sobre `espacios` desde un servicio | Error `42501`. |
| Ejecutar los archivos SQL en un proyecto vacío, en el orden del README | La aplicación funciona con ese proyecto al cambiar la URL y la clave. |

El plan gratuito solo admite dos proyectos activos. Para la última prueba, pausa antes el de Objetos perdidos.

Continúa con [Cuentas y sesión](../cuentas/).
