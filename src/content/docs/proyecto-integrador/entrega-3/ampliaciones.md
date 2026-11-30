---
title: "Posibles ampliaciones"
description: "Mejoras opcionales de la tercera entrega."
sidebar:
  order: 5
---

Estas mejoras son opcionales. Puedes incorporarlas después de completar los requisitos de datos locales, datos remotos y estados de carga. Indica cuáles has desarrollado y comprueba que se integren con el resto de la aplicación.

## Catálogo sin conexión

Guarda también en SQLite la última respuesta del servidor. Si el servidor no responde, muestra esos espacios en lugar del error e indica que pueden no estar actualizados.

## Comentarios y disponibilidad en el servidor

Sirve también los comentarios y la disponibilidad desde json-server, con su propio servicio y repositorio remotos, y aplica los mismos estados de carga en el detalle.

## Notificaciones del sistema

Muestra los recordatorios como notificaciones del sistema en su fecha de aviso, aunque la aplicación esté cerrada, con un paquete como `flutter_local_notifications`. Al eliminar o cambiar un recordatorio, cancela o reprograma su notificación.

## Cancelar reservas

Permite cancelar una reserva propia desde su detalle, con confirmación, con una petición `PATCH` que cambie su estado a `cancelada`, como en la ampliación de la Entrega 2: la reserva se conserva en Mis reservas. Decide qué pasa con su recordatorio y documéntalo en el README.

## Borrar los datos del dispositivo

Añade en Perfil una opción **Borrar los datos de este dispositivo** que elimine los recordatorios, las preferencias y la sesión guardada, con un diálogo de confirmación que explique que no se puede deshacer.

## Autenticación real

Sustituye el acceso por nombre y correo por una autenticación real con un servicio en la nube, como Supabase o Firebase. El token que devuelva el servicio se guarda en el almacenamiento seguro, no en preferencias.
