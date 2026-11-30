---
title: "Errors habituals i comprovacions"
sidebar:
  order: 6
---

Treballar amb un servidor afig errors que no depenen del codi de l’aplicació: el servidor pot estar parat, la xarxa pot no arribar o les dades poden canviar de format. Estes comprovacions repassen els dos costats.

## Errors habituals

- **Usar `localhost` en l’emulador.** Per a l’aplicació, `localhost` és el mateix telèfon. En l’emulador d’Android Studio, l’ordinador és `10.0.2.2`.
- **Oblidar el permís `INTERNET` en la versió publicada.** En desenvolupament funciona perquè està en el manifest de depuració, però l’aplicació instal·lada des d’un APK de publicació no es connecta.
- **Escriure l’adreça del servidor en diversos llocs.** En passar de l’emulador a un telèfon caldria buscar-la per tot el codi. Va només en `api_config.dart`.
- **No posar temps límit.** Si el servidor accepta la connexió però no respon, la pantalla es queda carregant indefinidament.
- **Comprovar només que no hi haja excepció.** `http` no llança cap excepció amb un `404` o un `500`: torna la resposta amb eixe codi. Cal comprovar `statusCode`.
- **Esperar `200` en crear.** json-server respon `201 Created` a un `POST` correcte.
- **Llegir `respuesta.body` amb text amb accents.** Si el servidor no indica la codificació, els accents ixen malament. Usa `utf8.decode(respuesta.bodyBytes)`.
- **Oblidar la capçalera `Content-Type`.** El servidor no interpreta el cos com a JSON i la valoració es crea buida o falla.
- **Escriure identificadors numèrics en `db.json`.** Si poses `"id": 1`, `json['id'] as String` falla. Usa text, com fa json-server amb els elements nous.
- **Convertir el JSON en la pantalla.** `jsonDecode` i `fromJson` són treball del servici i del DTO. La pantalla només rep models.
- **Mostrar el text de l’excepció a l’usuari.** `ClientException: Connection refused` no li diu res. El missatge explica què ha passat i el detall va a la consola.

## Provar

Amb json-server en marxa:

| Acció | Resultat esperat |
| --- | --- |
| Obrir el taller de Cerámica | Un indicador i després les valoracions de Pau i Ana, amb «4.5 de 5». |
| Obrir el taller de Huerto urbano | «Todavía no hay valoraciones…». |
| Publicar una valoració amb tots els camps | Apareix la primera de la llista, el comentari s’esborra i un avís confirma la publicació. |
| Obrir `servidor/db.json` | La valoració nova està al final, amb un `id` generat per json-server. |
| Tornar a obrir el taller | La valoració nova continua allí: està en el servidor. |
| Publicar sense nom o sense comentari | Els errors apareixen al costat dels camps i no es fa cap petició. |
| Polsar **Publicar valoración** diverses vegades seguides | Es crea una sola valoració. |
| `flutter analyze` | Sense errors. |

Amb json-server parat (<kbd>Ctrl</kbd>+<kbd>C</kbd>):

| Acció | Resultat esperat |
| --- | --- |
| Obrir un taller | El detall del taller es veu i la secció mostra l’error amb **Reintentar**. En la consola apareix el detall tècnic. |
| Arrancar json-server i polsar **Reintentar** | Apareixen les valoracions. |
| Publicar una valoració | Avís d’error. La llista no canvia i el formulari conserva el text. |

Canvis temporals per a provar els errors (desfés-los després):

| Canvi | Resultat esperat |
| --- | --- |
| `urlBaseApi = 'http://10.0.2.2:3001'` (port equivocat) | Error amb **Reintentar**. |
| En `db.json`, canviar `"puntuacion": 5` per `"puntuacion": "cinco"` en una valoració de Cerámica i reiniciar json-server | El taller de Cerámica mostra l’error; l’aplicació no es tanca. |
| En `leerValoraciones`, canviar l’adreça per `'$urlBaseApi/valoracions'` | Error amb **Reintentar**; en la consola, `ApiException` amb el codi `404`. |

## Fins on arriba esta secció

Amb açò has vist les quatre maneres de guardar dades: preferències, emmagatzematge segur, base de dades local i servidor. En una aplicació real, el servidor seria un servici propi amb `https` i autenticació, o un servici en el núvol com Supabase o Firebase, que oferixen base de dades, autenticació i SDK per a Flutter. L’arquitectura seria la mateixa: només canviarien els servicis i els repositoris.

Ara posa tot açò en pràctica en l’[Entrega 3 del projecte integrador](../../../proyecto-integrador/entrega-3/).
