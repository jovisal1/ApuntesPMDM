---
title: "Errors habituals i comprovacions"
sidebar:
  order: 6
---

Treballar amb un servidor afig fallades que no depenen del codi de l’aplicació: el servidor pot estar aturat, la xarxa pot no arribar o les dades poden canviar de format. Estes comprovacions repassen els dos costats.

## Errors habituals

- **Usar `localhost` en l’emulador.** Per a l’aplicació, `localhost` és el mateix telèfon. En l’emulador d’Android Studio, l’ordinador és `10.0.2.2`.
- **Oblidar el permís `INTERNET` en la versió publicada.** En desenvolupament funciona perquè està en el manifest de depuració, però l’aplicació instal·lada des d’un APK de publicació no es connecta.
- **Escriure l’adreça del servidor en diversos llocs.** En passar de l’emulador a un telèfon caldria buscar-la per tot el codi. Va només en `api_config.dart`.
- **No posar temps límit.** Si el servidor accepta la connexió però no respon, la pantalla es queda carregant indefinidament.
- **Comprovar només que no hi haja excepció.** `http` no llança cap excepció amb un `404` o un `500`: torna la resposta amb eixe codi. Cal comprovar `statusCode`.
- **Esperar `200` en crear.** json-server respon `201 Created` a un `POST` correcte.
- **Llegir `respuesta.body` amb text amb accents.** Si el servidor no indica la codificació, els accents ixen malament. Usa `utf8.decode(respuesta.bodyBytes)`.
- **Oblidar la capçalera `Content-Type`.** El servidor no interpreta el cos com a JSON i la publicació es crea buida o falla.
- **Escriure identificadors numèrics en `db.json`.** Si poses `"id": 1`, `json['id'] as String` falla. Usa text, com fa json-server amb els elements nous.
- **Convertir el JSON en la pantalla.** `jsonDecode` i `fromJson` són treball del servici i del DTO. La pantalla només rep models.
- **Mostrar el text de l’excepció a l’usuari.** `ClientException: Connection refused` no li diu res. El missatge explica què ha passat i el detall va a la consola.

## Provar

Amb json-server en marxa:

| Acció | Resultat esperat |
| --- | --- |
| Obrir el **Muro** | Un indicador i després els mems de Pau i d’Ana, el més recent primer. |
| En Mis memes, prémer **Publicar en el muro** en un mem | El botó mostra un indicador i apareix «Publicado en el muro». |
| Obrir `servidor/db.json` | La publicació nova està al final, amb un `id` generat per json-server i el teu sobrenom com a autor. |
| Tornar al Muro i lliscar cap avall | La publicació nova apareix la primera. |
| Prémer **Publicar en el muro** diverses vegades molt seguides en el mateix mem | Mentre s’envia, el botó està desactivat: es crea una sola publicació. |
| Buidar la llista de `db.json` (`"publicaciones": []`), reiniciar json-server i recarregar el mur | «El muro está vacío. ¡Publica el primer meme!». Recupera després les dades des de `db.inicial.json`. |
| `flutter analyze` | Sense errors. |

Amb json-server aturat (<kbd>Ctrl</kbd>+<kbd>C</kbd>):

| Acció | Resultat esperat |
| --- | --- |
| Obrir el Muro per primera vegada | L’error amb **Reintentar**. En la consola apareix el detall tècnic. |
| Arrancar json-server i prémer **Reintentar** | Apareixen les publicacions. |
| Amb el mur carregat, aturar el servidor i lliscar cap avall | Avís «No se ha podido actualizar el muro»; les publicacions continuen visibles. |
| Publicar un mem | Avís d’error. El mem continua en Mis memes. |

Canvis temporals per a provar els errors (desfés-los després):

| Canvi | Resultat esperat |
| --- | --- |
| `urlBaseApi = 'http://10.0.2.2:3001'` (port equivocat) | Error amb **Reintentar**. |
| En `db.json`, canviar `"autor": "ana"` per `"autor": 5` i reiniciar json-server | El mur mostra l’error; l’aplicació no es tanca. |
| En `leerPublicaciones`, canviar l’adreça per `'$urlBaseApi/publicacions'` | Error amb **Reintentar**; en la consola, `ApiException` amb el codi `404`. |

## Per a practicar

1. Afig a cada publicació un comptador de rialles (`"risas": 0` en `db.json`) i un botó 😂 en el mur que l’incremente amb una petició `PATCH /publicaciones/:id` i el cos `{"risas": n}`. json-server respon `200` amb la publicació actualitzada.
2. Permet esborrar les teues pròpies publicacions amb `DELETE /publicaciones/:id`, només quan l’autor coincidix amb el teu sobrenom.

## Fins on arriba esta secció

Amb açò has vist les quatre maneres de guardar dades: preferències, emmagatzematge segur, base de dades local i servidor. En una aplicació real, el servidor seria un servici propi amb `https` i autenticació, o un servici en el núvol com Supabase o Firebase, que oferixen base de dades, autenticació i SDK per a Flutter. L’arquitectura seria la mateixa: només canviarien els servicis i els repositoris.

Ara posa tot açò en pràctica en el [Entrega 3 del projecte integrador](../../../proyecto-integrador/entrega-3/).
