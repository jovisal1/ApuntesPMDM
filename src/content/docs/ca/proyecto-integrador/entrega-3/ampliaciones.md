---
title: "Possibles ampliacions"
description: "Millores opcionals de la tercera entrega."
sidebar:
  order: 5
---

Estes millores són opcionals. Pots incorporar-les després de completar els requisits de dades locals, dades remotes i estats de càrrega. Indica quines has desenvolupat i comprova que s’integren amb la resta de l’aplicació.

## Catàleg sense connexió

Guarda també en SQLite l’última resposta del servidor. Si el servidor no respon, mostra eixos espais en lloc de l’error i indica que poden no estar actualitzats.

## Comentaris i disponibilitat en el servidor

Servix també els comentaris i la disponibilitat des de json-server, amb el seu propi servici i repositori remots, i aplica els mateixos estats de càrrega en el detall.

## Notificacions del sistema

Mostra els recordatoris com a notificacions del sistema en la seua data d’avís, encara que l’aplicació estiga tancada, amb un paquet com `flutter_local_notifications`. En eliminar o canviar un recordatori, cancel·la o reprograma la seua notificació.

## Cancel·lar reserves

Permet cancel·lar una reserva pròpia des del seu detall, amb confirmació, amb una petició `PATCH` que canvie el seu estat a `cancelada`, com en l’ampliació de l’Entrega 2: la reserva es conserva en Les meues reserves. Decidix què passa amb el seu recordatori i documenta-ho en el README.

## Esborrar les dades del dispositiu

Afig en Perfil una opció **Esborrar les dades d’este dispositiu** que elimine els recordatoris, les preferències i la sessió guardada, amb un diàleg de confirmació que explique que no es pot desfer.

## Autenticació real

Substituïx l’accés per nom i correu per una autenticació real amb un servici en el núvol, com Supabase o Firebase. El token que torne el servici es guarda en l’emmagatzematge segur, no en preferències.
