---
title: "Posibles ampliaciones"
description: "Mejoras opcionales de la cuarta entrega."
sidebar:
  order: 5
---

Estas mejoras son opcionales. Puedes incorporarlas después de completar los requisitos de las tres partes. Indica cuáles has desarrollado y añade a las pruebas del README las que comprueben sus permisos.

## Opiniones con imágenes

Guarda las opiniones en Supabase, con puntuación, texto y una imagen opcional en su propio bucket. Cualquiera puede leerlas; solo puede escribir una cuenta que haya reservado ese espacio, y cada cuenta edita o borra las suyas. Para mostrar el autor, necesitarás que su nombre sea público: decide cómo hacerlo y justifícalo.

## Cancelar reservas

Permite cancelar una reserva propia futura cambiando su estado a `cancelada`, con confirmación. Da permiso para actualizar solo esa columna y haz que la política compruebe que la reserva queda en ese estado, para que nadie pueda cambiarlo por otro.

## Disponibilidad en el servidor

Guarda la disponibilidad en Supabase y evita que dos cuentas reserven el mismo espacio a la misma hora. Como cada una solo ve sus reservas, la aplicación no puede comprobarlo: investiga las restricciones de exclusión (`exclude`) de PostgreSQL y muestra un mensaje cuando el servidor rechace la reserva.

## Cierre de sesión desde el servidor

Escucha `onAuthStateChange` para que la aplicación vuelva a Acceso cuando la sesión deje de ser válida, sin que ninguna pantalla conozca Supabase.

## Un segundo proveedor

Añade otro proveedor de acceso social. Comprueba qué ocurre si la misma persona entra con los dos usando el mismo correo, y explícalo en el README.

## Modificar el nombre

Permite editar el nombre desde Perfil, con validación. Decide qué permiso hay que añadir en la tabla `perfiles`.
