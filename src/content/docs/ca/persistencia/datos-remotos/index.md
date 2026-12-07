---
title: "Dades remotes"
sidebar:
  label: "Introducció"
  order: 1
---

Fins ara, tot el que guardava MemeLab es quedava en el dispositiu. Això servix per a la col·lecció de cada usuari, però no per al que comparteix tota la classe: si Ana publica un mem en el seu telèfon, Pau no el veurà en el seu. Per a això les dades han d’estar en un **servidor** al qual es connecten totes les còpies de l’aplicació.

En este apartat donarem vida a la pestanya **Muro**: mostrarà els mems publicats, del més recent al més antic, i des de Mis memes podràs publicar els teus. Les publicacions estaran en un servidor; l’aplicació les demanarà en obrir el mur i enviarà les noves.

![Recorregut d’una petició: la pantalla demana les dades al ViewModel, el ViewModel al repositori, i el repositori al servici, que fa la petició http a l’adreça 10.0.2.2:3000 des de l’emulador. En l’ordinador, json-server la rep, llig o escriu db.json i torna JSON. El servici el convertix en DTO i el repositori en models.](../../../../../assets/persistencia/datos-remotos-ca.svg)

## Un servidor de proves: json-server

Construir un servidor real queda fora d’este mòdul. Usarem **json-server**, una eina que convertix un fitxer JSON en una API REST completa: cada llista del fitxer es convertix en una adreça que admet `GET`, `POST`, `PATCH` i `DELETE`, i els canvis es guarden en el mateix fitxer. Per a l’aplicació és igual que un servidor real: hi parla per HTTP i rep JSON.

Ja coneixes les peticions HTTP, els codis d’estat i `fromJson` de [Peticions HTTP](../../introduccion-a-flutter/el-lenguaje-dart/peticiones-http/). Ací veurem com encaixen en l’arquitectura de l’aplicació i què fer quan la xarxa falla.

## Què canvia

| Capa | Abans | Ara |
| --- | --- | --- |
| Servici | Llegia de memòria, preferències o SQLite. | Fa peticions HTTP amb el paquet `http`. |
| DTO | Objectes Dart escrits en el codi o files de SQLite. | Es construïxen a partir del JSON amb `fromJson`, i es convertixen en JSON amb `toJson` per a enviar-los. |
| Repositori | Convertix files en models. | Convertix DTO en models. El contracte no sap que hi ha un servidor. |
| ViewModel i pantalla | Estats de càrrega, buit i error. | Els mateixos. Ara l’error és més freqüent: el servidor pot estar aturat o tardar. |

Fitxers d’este apartat:

```text
servidor/db.json                                         ← nou: dades del servidor
lib/
  main.dart                                              ← crea el repositori remot
  domain/models/publicacion.dart                         ← nou
  domain/repositories/muro_repository.dart               ← nou: contracte
  data/models/publicacion_dto.dart                       ← nou: fromJson i toJson
  data/services/api_config.dart                          ← nou: adreça del servidor
  data/services/muro_remote_service.dart                 ← nou: peticions http
  data/repositories/muro_remote_repository.dart          ← nou
  ui/muro/view_models/muro_viewmodel.dart                ← nou
  ui/muro/ui/muro_pantalla.dart                          ← mostra les publicacions
  ui/core/view_models/coleccion_viewmodel.dart           ← publica en el mur
  ui/mis_memes/ui/mis_memes_pantalla.dart                ← botó Publicar en el muro
  ui/core/app_router.dart                                ← passa el repositori
```

## Com treballarem

1. **[Preparar el servidor](./servidor/).** Instal·lar json-server, crear `db.json`, provar les adreces i connectar l’emulador.
2. **[Consultar dades](./consultar/).** El model, el DTO amb `fromJson` i un servici que fa `GET` amb temps límit i comprova la resposta.
3. **[Enviar dades](./enviar/).** `toJson` i una petició `POST` que crea una publicació.
4. **[El mur de la classe](./muro/).** Repositori, ViewModel, la pestanya Muro amb els quatre estats i el botó per a publicar des de Mis memes.
5. **[Errors habituals i comprovacions](./comprobaciones/).** El que sol fallar en treballar amb un servidor i com provar-ho.

Comença per [Preparar el servidor](./servidor/).
