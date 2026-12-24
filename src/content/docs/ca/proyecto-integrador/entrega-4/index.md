---
title: "Entrega 4"
description: "Servidor real amb Supabase: base de dades amb permisos, comptes amb contrasenya i accés social, i imatge de perfil en l’aplicació de reserva d’espais."
sidebar:
  order: 1
  label: "Enunciat i organització"
---

En esta quarta entrega portaràs l’aplicació de reserva d’espais de la [tercera entrega](../entrega-3/) a un servidor real, amb els continguts d’[Un servidor real](../../paquetes-y-servicios/servidor-real/). Fins ara, les dades estaven en un json-server del teu ordinador, i per a entrar n’hi havia prou d’escriure un nom i un correu. En acabar, els espais i les reserves estaran en Supabase, cada usuari tindrà un compte, amb contrasenya o amb accés social. Només podrà veure les seues pròpies reserves i podrà posar una foto en el seu perfil.

El treball es dividix en tres parts:

1. **Base de dades i permisos:** crear les taules en Supabase, decidir qui pot llegir i escriure cada una i substituir els servicis de json-server.
2. **Comptes i sessió:** registre i accés amb contrasenya, accés social, i sessió recordada amb els tokens de Supabase.
3. **Imatge de perfil:** triar una imatge de la galeria, pujar-la a Storage i mostrar-la.

## Què has de demostrar

- Dissenyar taules de PostgreSQL amb tipus, restriccions i relacions, i documentar-les en fitxers SQL.
- Protegir les dades en el servidor amb permisos per taula, per columna i per fila, sense dependre del que amague la interfície.
- Autenticar els usuaris amb un servici extern i guardar la seua sessió de manera segura.
- Integrar un proveïdor extern d’identitat i tornar el control a l’aplicació amb un enllaç propi.
- Distingir una clau pública d’una secreta, i saber quina pot anar en l’aplicació.
- Seleccionar una imatge del dispositiu, pujar-la a un servici de fitxers i tractar les fallades de cada pas.
- Canviar de proveïdor de dades conservant els contractes i les pantalles que no ho necessiten.

## Abans de començar

Partiràs de l’aplicació que vas lliurar en l’Entrega 3: contractes amb `Future`, repositoris remots, estats de càrrega, recordatoris en SQLite, preferències i sessió recordada. Usa un projecte de Supabase nou, diferent del d’Objetos perdidos, i comprova que estiga actiu quan s’haja de corregir.

Alguns comportaments de l’Entrega 3 canvien:

- **json-server desapareix.** Els espais, els usuaris i les reserves estan en Supabase. Ja no fan falta `db.json`, l’adreça base ni el paquet `http`.
- **Accés i Registre demanen contrasenya.** Accés deixa de comparar el nom i el correu: usa el correu i la contrasenya. L’aplicació no guarda contrasenyes enlloc.
- **En Registre**, la confirmació del correu se substituïx per la de la contrasenya. L’acceptació de condicions es manté.
- **Registre inicia la sessió.** En crear el compte, l’usuari entra directament i va a la seua destinació, sense tornar a Accés. Desapareixen l’avís «Compte creat» i la precàrrega de dades en Accés.
- **Accés i Registre tenen un botó per a entrar amb un proveïdor extern**, com GitHub o Google.
- **El correu únic el comprova el servidor**, no l’aplicació.
- **La sessió guardada és la de Supabase**, amb els seus tokens. Substituïx l’identificador d’usuari que guardaves en l’emmagatzematge segur. La casella **Recordar el meu correu** es manté.
- **Els identificadors són UUID** que genera el servidor. Els recordatoris de reserves antigues deixen de mostrar-se, i no és un error. El recordatori d’exemple ja no és necessari.
- **Perfil** mostra la foto de l’usuari i permet canviar-la.
- Afig les dependències `supabase_flutter` i `image_picker`.

La resta es conserva: rutes, formularis de reserva, recordatoris, preferències i estats de càrrega continuen complint els requisits de les entregues anteriors. Els comentaris i la disponibilitat poden continuar en memòria, amb els canvis que s’expliquen en [Dades que continuen en memòria](./base-de-datos/#dades-que-continuen-en-memòria).

## Part 1. Base de dades i permisos

- Les taules `espacios`, `perfiles` i `reservas` tenen tipus, restriccions i relacions, i la seguretat per files activada.
- Qualsevol pot consultar els espais sense iniciar sessió. Ningú pot modificar-los des de l’aplicació.
- Cada compte veu i crea només les seues pròpies reserves, i el servidor ho garantix.
- La reserva i els seus servicis contractats es guarden en una sola petició.
- Els fitxers SQL estan en `servidor/` i permeten recrear la base de dades en un projecte buit.

En [Base de dades i permisos](./base-de-datos/) trobaràs les taules, els permisos i les proves.

## Part 2. Comptes i sessió

- Registre crea un compte amb nom, correu i contrasenya, i un disparador crea el seu perfil.
- Accés comprova el correu i la contrasenya en el servidor, i mostra missatges comprensibles.
- Es pot entrar amb un proveïdor extern, sense contrasenya, i tornar a la destinació que s’havia demanat.
- La sessió es recorda entre execucions i es guarda en l’emmagatzematge segur.
- Les rutes protegides i la pantalla de càrrega continuen funcionant com en l’Entrega 3.

En [Comptes i sessió](./cuentas/) es detallen els formularis i el comportament en cada cas.

## Part 3. Imatge de perfil

- Perfil permet triar una imatge de la galeria, que es reduïx i es puja a Storage.
- Cada compte només pot escriure en la seua pròpia carpeta.
- Si alguna cosa falla, el perfil conserva la foto anterior.

En [Imatge de perfil](./imagen-de-perfil/) tens els requisits i les proves.

## Arquitectura proposada

Mantín l’organització en `ui`, `domain` i `data`. L’arbre mostra només les peces noves o que canvien; els noms són orientatius.

```text
servidor/
├── 1_espacios.sql                              ← taula, permisos i dades d’exemple
├── 2_perfiles.sql                              ← perfils i disparador
├── 3_reservas.sql                              ← reserves i els seus permisos
└── 4_fotos.sql                                 ← bucket i polítiques
android/app/src/main/AndroidManifest.xml        ← esquema propi per a l’accés social
lib/
├── main.dart                                   ← inicia Supabase i passa el client als servicis
├── data/
│   ├── services/
│   │   ├── supabase_config.dart                ← URL, clau pública i temps límit
│   │   ├── sesion_segura_storage.dart          ← sessió en l’emmagatzematge segur
│   │   ├── espacios_supabase_service.dart
│   │   ├── cuentas_supabase_service.dart       ← Auth i perfils
│   │   ├── reservas_supabase_service.dart
│   │   └── fotos_supabase_service.dart         ← Storage
│   ├── models/…_dto.dart                       ← columnes de PostgreSQL
│   └── repositories/…_supabase_repository.dart
├── domain/
│   ├── models/usuario.dart                     ← afig la foto
│   └── repositories/…                          ← els que ja tens; canvia el d’usuaris
└── ui/
    ├── acceso/, registro/                      ← contrasenya i botó d’accés social
    └── perfil/                                 ← foto i el seu ViewModel
```

`supabase_flutter` només s’importa en `main.dart` i en `data/services/`.

## Com treballar les tres parts

1. **Espais.** Crea la taula, inserix les teues dades d’exemple i substituïx el repositori d’espais. El catàleg i el detall han de funcionar sense sessió.
2. **Comptes.** Crea els perfils, canvia els formularis d’Accés i Registre i substituïx la sessió guardada. Quan funcione amb contrasenya, afig l’accés social.
3. **Reserves.** Crea la taula i els seus permisos. Necessita els comptes, perquè cada reserva pertany a un.
4. **Imatge de perfil.** Crea el bucket i afig la foto.
5. **Neteja.** Esborra els servicis de json-server, `db.json` i les dependències que ja no uses, i actualitza el README.

Els usuaris i les reserves depenen els uns dels altres, així que entre els passos 2 i 3 Les meues reserves pot no funcionar. Fes un *commit* en acabar cada pas.

## README

Explica com crear el projecte de Supabase (quins ajustos canviar i en quin ordre executar els fitxers SQL), què conté cada taula i, en una taula, qui pot llegir, crear, modificar i esborrar en cada una. Indica dos comptes de prova amb dades inventades, quin proveïdor extern has usat i quines adreces cal configurar.

:::danger[La clau secreta no s’entrega]
Abans de cada *commit*, comprova que en el repositori només està la clau pública (`sb_publishable_…`). Tampoc hi pot estar el *Client secret* del proveïdor extern, que només va en el panell de Supabase. Si alguna vegada has pujat la secreta, esborrar-la del fitxer no basta, perquè continua en l’historial de Git: anul·la-la en el panell de Supabase, o en la web del proveïdor si és el *Client secret*, i crea’n una altra.
:::

## Millores opcionals

Les millores opcionals es descriuen en [Possibles ampliacions](./ampliaciones/).

## Referències

[Preparar Supabase](../../paquetes-y-servicios/servidor-real/preparar-supabase/): projecte, claus i connexió.

[Llegir una taula](../../paquetes-y-servicios/servidor-real/leer-una-tabla/): taules, `grant`, polítiques de lectura, DTO i servici.

[Comptes i sessió](../../paquetes-y-servicios/servidor-real/cuentas-y-sesion/): perfils, disparador, registre, accés i sessió segura.

[Escriure amb permisos](../../paquetes-y-servicios/servidor-real/escribir-con-permisos/): autor, permisos per columna i per fila, files privades i dades `jsonb`.

[La foto de perfil](../../paquetes-y-servicios/servidor-real/foto-de-perfil/): `image_picker`, buckets i ordre dels passos.

[Accés social](../../paquetes-y-servicios/servidor-real/acceso-social/): OAuth, adreces de tornada, esquema propi i `Stream` de sessions.

[Errors habituals i comprovacions](../../paquetes-y-servicios/servidor-real/comprobaciones/): d’un símptoma a la seua causa.
