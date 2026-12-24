---
title: "Comptes i sessió"
description: "Registre, accés amb contrasenya, accés social i sessió recordada amb Supabase en la quarta entrega."
sidebar:
  order: 3
---

Accés i Registre deixen de ser una demostració: el servidor comprova qui és cada usuari. S’explica en [Comptes i sessió](../../../paquetes-y-servicios/servidor-real/cuentas-y-sesion/).

Per a l’entrega, desactiva la confirmació del correu en el projecte i explica-ho en el README.

## Registre — `/registro`

| Camp | Validació |
| --- | --- |
| Nom i cognoms | Obligatori, de 2 a 60 caràcters, sense comptar els espais dels extrems. |
| Correu | Obligatori i amb format vàlid. S’envia en minúscules. |
| Contrasenya | Almenys 8 caràcters. El text s’amaga i un botó permet mostrar-lo. |
| Repetir contrasenya | Igual que l’anterior. Substituïx la confirmació del correu. |
| Acceptació de condicions | Marcada, com en l’Entrega 2. |

| Situació | Comportament esperat |
| --- | --- |
| Dades correctes | Es crea el compte, el disparador crea el seu perfil i l’usuari entra directament en la seua destinació. |
| Correu ja registrat | «Ja existix un compte amb eixe correu», i es conserven els valors. |
| Contrasenya que el servidor considera dèbil | Un missatge que en demana una altra més segura. |
| El servidor no respon | Missatge d’error, i es conserven els valors. |
| Prémer Crear compte diverses vegades | S’envia una sola petició. |

El nom viatja en les dades addicionals del registre. L’aplicació **no** inserix el perfil: ho fa el disparador.

## Accés — `/acceso`

| Situació | Comportament esperat |
| --- | --- |
| Correu i contrasenya correctes | Obri la destinació guardada o el catàleg. |
| Correu inexistent o contrasenya incorrecta | El mateix missatge en els dos casos: «El correu o la contrasenya no són correctes». |
| **Recordar el meu correu** marcada | Funciona com en l’Entrega 3. No es guarda mai la contrasenya. |

L’enllaç a Registre i el de tornada conserven la destinació, com en les entregues anteriors.

## Accés social

S’explica en [Accés social](../../../paquetes-y-servicios/servidor-real/acceso-social/). Accés i Registre oferixen el mateix botó, per exemple **Continuar amb Google**. Usa el proveïdor que preferisques entre els que admet Supabase.

- L’aplicació té un esquema propi, diferent del d’Objetos perdidos, declarat en el manifest i en les **Redirect URLs** de Supabase.
- El disparador crea el perfil també en este cas, encara que el proveïdor no envie el nom o siga massa llarg. Adapta el límit de l’exemple al de la teua taula.
- Al costat del botó s’avisa que, en continuar, s’accepten les condicions, perquè no es passa per la casella de Registre.
- El *Client secret* només està en el panell de Supabase.

| Situació | Comportament esperat |
| --- | --- |
| Entrar per primera vegada | S’obri el navegador i, en donar permís, torna a l’aplicació amb la sessió iniciada. Es crea el seu perfil. |
| Entrar una altra vegada | Recupera el mateix compte, amb les seues reserves i la seua foto. |
| Arribar des d’una ruta protegida | Després d’entrar, obri eixa destinació, si l’aplicació ha continuat oberta. |
| Abandonar, entrar amb contrasenya i acabar després en el navegador | L’aplicació mostra el compte del proveïdor, mai les dades d’un amb la sessió d’un altre. |
| Cancel·lar en la pàgina del proveïdor (si ja has donat permís, retira’l abans en la seua web) | Missatge d’error comprensible, i es pot tornar a intentar. |
| Tornar a l’aplicació sense acabar | Els formularis continuen disponibles, sense cap indicador de càrrega permanent. |
| Tancar l’aplicació i tornar a obrir-la | La sessió es recorda igual que amb contrasenya. |
| **Recordar el meu correu** | No intervé en este accés. |

## Sessió

La sessió de Supabase es guarda en l’emmagatzematge segur amb una implementació de `LocalStorage`. Elimina el codi que guardava l’identificador d’usuari en l’Entrega 3.

| Situació | Comportament esperat |
| --- | --- |
| Tancar l’aplicació i tornar a obrir-la | Pantalla de càrrega i després la destinació, amb la sessió iniciada. |
| Obrir una ruta protegida sense sessió | Pantalla de càrrega i després Accés, conservant la destinació. |
| El compte s’ha esborrat en el panell (prova-ho amb un sense foto: Supabase no deixa esborrar comptes amb fitxers) | L’aplicació arranca sense sessió i esborra la guardada. |
| El servidor no respon en arrancar | L’aplicació ix de la pantalla de càrrega sense sessió, però no esborra la guardada. |
| Tancar la sessió | S’esborra la sessió, però no el correu recordat, i Les meues reserves demana l’accés. |
| Entrar amb un altre compte en el mateix telèfon | No veu les reserves, els recordatoris ni la foto de l’anterior. |

Els recordatoris continuen en SQLite. Guarda en `usuario_id` l’identificador del compte de Supabase.

## Errors

Quan el servidor rebutge l’accés o el registre, el servici convertix l’`AuthException` en una excepció del domini amb el motiu, com `CuentaException`. Així el ViewModel tria el missatge sense importar `supabase_flutter`. Una fallada de connexió no és un rebuig: mostra un missatge diferent, que convide a reintentar. El detall tècnic va a la consola; no hi escrigues mai la contrasenya ni els tokens.

Continua amb [Imatge de perfil](../imagen-de-perfil/).
