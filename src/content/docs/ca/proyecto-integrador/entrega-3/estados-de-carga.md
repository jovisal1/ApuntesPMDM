---
title: "Estats de càrrega"
description: "Estats de càrrega, buit i error i accions que tarden en la tercera entrega."
sidebar:
  order: 4
---

Amb les dades en un servidor o en una base de dades, cada pantalla espera. Mentrestant, l’usuari ha de saber què passa: si l’aplicació està treballant, si no hi ha dades o si alguna cosa ha fallat. Tot el que cal per a este apartat s’explica en [De la memòria a l’emmagatzematge](../../../persistencia/datos-asincronos/).

Cada ViewModel que carrega dades exposa un estat (carregant, dades, buit o error) i la pantalla en dibuixa un de diferent per a cada un. La pantalla crea el seu ViewModel una sola vegada i no repetix la petició en cada reconstrucció ([ViewModels que carreguen dades](../../../persistencia/datos-asincronos/viewmodels-que-cargan/)).

## Estats de cada pantalla

| Pantalla | Carregant | Buit | Error |
| --- | --- | --- | --- |
| Catàleg — `/espacios` | Esquelet amb la forma de la llista. | «No hi ha espais que coincidisquen amb la cerca», o el missatge equivalent si no n’hi ha cap. | Missatge i **Reintentar**. |
| Detall — `/espacios/:id` | Indicador. | «Espai no trobat», com en l’Entrega 2. | Missatge i **Reintentar**. |
| Les meues reserves — `/reservas` | Esquelet o indicador. | Missatge que explica que encara no hi ha reserves. | Missatge i **Reintentar**. |
| Recordatori — `/reservas/:id/recordatorio` | Indicador mentre llig la base de dades. | Formulari buit per a crear el recordatori. | Missatge i **Reintentar**. |

- L’estat d’error no mostra detalls tècnics; eixos van a la consola amb `debugPrint` ([Estats buit i error](../../../persistencia/datos-asincronos/estados-vacio-y-error/)).
- Els estats buit i error són components reutilitzables, no textos repetits en cada pantalla.
- **Reintentar** torna a passar per l’estat de càrrega, perquè l’usuari veja que s’està intentant de nou.

## Recàrrega del catàleg

S’explica en [Recàrrega i temps límit](../../../persistencia/datos-asincronos/recarga-y-tiempo-limite/).

| Situació | Comportament esperat |
| --- | --- |
| Lliscar el catàleg cap avall | Apareix l’indicador de recàrrega i la llista continua visible fins que arriben les dades noves. |
| La recàrrega falla | La llista es conserva i un avís explica que no s’ha pogut actualitzar. |
| Canviar de secció i tornar | El catàleg no es torna a carregar ni perd la seua posició. |

## Accions que tarden

S’explica en [Accions que tarden](../../../persistencia/datos-asincronos/acciones-que-tardan/).

| Botó | Mentre treballa | En acabar |
| --- | --- | --- |
| Entrar — `/acceso` | Es desactiva i mostra un indicador. | Obri la destinació o mostra l’error al costat dels camps. |
| Crear compte — `/registro` | Es desactiva i mostra un indicador. | Torna a Accés o mostra l’error. |
| Confirmar reserva — revisió | Es desactiva i mostra un indicador. | Obri la confirmació o mostra un missatge d’error. |
| Guardar recordatori | Es desactiva i mostra un indicador. | Torna al detall de la reserva o mostra un missatge d’error. |

Polsar diverses vegades seguides no repetix l’operació.

## Criteris comuns

- Cap pantalla no usa `context` després d’un `await` sense comprovar `mounted`.
- Cap ViewModel no avisa els seus oients després d’haver-se alliberat amb `dispose()`.
- Cap pantalla no es queda carregant indefinidament: tota petició té temps límit o acaba en error.

Continua amb [Possibles ampliacions](../ampliaciones/).
