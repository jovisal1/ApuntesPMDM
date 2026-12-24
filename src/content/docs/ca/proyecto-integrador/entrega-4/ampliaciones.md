---
title: "Possibles ampliacions"
description: "Millores opcionals de la quarta entrega."
sidebar:
  order: 5
---

Estes millores són opcionals. Pots incorporar-les després de completar els requisits de les tres parts. Indica quines has desenvolupat i afig a les proves del README les que en comproven els permisos.

## Opinions amb imatges

Guarda les opinions en Supabase, amb puntuació, text i una imatge opcional en el seu propi bucket. Qualsevol pot llegir-les; només pot escriure un compte que haja reservat eixe espai, i cada compte edita o esborra les seues. Per a mostrar l’autor, necessitaràs que el seu nom siga públic: decidix com fer-ho i justifica-ho.

## Cancel·lar reserves

Permet cancel·lar una reserva pròpia futura canviant el seu estat a `cancelada`, amb confirmació. Dona permís per a actualitzar només eixa columna i fes que la política comprove que la reserva queda en eixe estat, perquè ningú puga canviar-lo per un altre.

## Disponibilitat en el servidor

Guarda la disponibilitat en Supabase i evita que dos comptes reserven el mateix espai a la mateixa hora. Com que cada un només veu les seues reserves, l’aplicació no pot comprovar-ho: investiga les restriccions d’exclusió (`exclude`) de PostgreSQL i mostra un missatge quan el servidor rebutge la reserva.

## Tancament de sessió des del servidor

Escolta `onAuthStateChange` perquè l’aplicació torne a Accés quan la sessió deixe de ser vàlida, sense que cap pantalla conega Supabase.

## Un segon proveïdor

Afig un altre proveïdor d’accés social. Comprova què ocorre si la mateixa persona entra amb els dos usant el mateix correu, i explica-ho en el README.

## Modificar el nom

Permet editar el nom des de Perfil, amb validació. Decidix quin permís cal afegir en la taula `perfiles`.
