---
title: "Paquets i servicis"
description: "Ampliar una aplicació Flutter amb paquets i servicis externs: com triar-los i un servidor real amb Supabase."
sidebar:
  label: "Introducció"
  order: 1
---

Una aplicació quasi mai ho fa tot sola. Per a guardar dades en el núvol, mostrar un mapa o cobrar una reserva es recolza en dos tipus de peces:

- Un **paquet** és codi que afiges al teu projecte amb `flutter pub add`. S’executa en el telèfon, dins de la teua aplicació.
- Un **servici extern** és un programa que s’executa en un altre ordinador, normalment d’una empresa, i al qual la teua aplicació fa peticions.

Sovint van junts: el paquet `supabase_flutter` és la manera còmoda de parlar amb el servici Supabase.

## Com triar un paquet

En [pub.dev](https://pub.dev/) sol haver-hi diversos paquets per al mateix. Afegir-ne un significa confiar en el codi d’una altra persona, així que abans d’instal·lar-lo revisa la seua fitxa:

| Què mirar | Per què importa |
| --- | --- |
| **Plataformes** (Android, iOS, Web…) | Si no inclou la teua, no funcionarà. |
| **Editor verificat** i repositori | Indica qui el manté i on consultar els problemes coneguts. |
| **Data de l’última versió** | Un paquet abandonat pot deixar de funcionar amb les versions noves de Flutter. |
| **Punts i descàrregues** | Indiquen si l’usen altres projectes i si supera les comprovacions automàtiques de pub.dev. |
| **Llicència** | Diu si pots usar-lo en la teua aplicació i amb quines condicions. |
| Pestanya **Example** i apartat d’instal·lació | Mostra si cal canviar fitxers natius o demanar permisos. |

Si dos paquets servixen, tria el que resolga només el que necessites. Cada dependència ocupa espai i caldrà actualitzar-la.

## Com triar un servici

Un servici afig altres preguntes: quant costa i què inclou el pla gratuït?, quines dades dels usuaris rep?, què passa en l’aplicació si deixa de respondre?, quines claus necessita i quines són secretes?

L’última és la més important per a qui programa l’aplicació:

:::danger[Una clau secreta no va mai en l’aplicació]
Qualsevol pot descarregar un APK, obrir-lo i llegir els textos que conté. Una clau que estiga en el codi, encara que siga en un fitxer a banda, deixa de ser secreta. En l’aplicació només van les claus que el servici marca com a **públiques**.
:::

## L’arquitectura no canvia

Com en [Persistència](../persistencia/), només els **servicis** de la capa de dades coneixen el paquet i el proveïdor. Els repositoris convertixen el que reben en models del domini, i els ViewModels i les pantalles no saben d’on venen les dades. Si demà canvies de proveïdor, canvies eixos fitxers i res més.

## Activitat: compara dos paquets

Busca en pub.dev un paquet per a triar una imatge de la galeria. Compara `image_picker` amb un altre que trobes usant la taula anterior i escriu en dos o tres frases quin triaries i per què. Usarem `image_picker` en [La foto de perfil](./servidor-real/foto-de-perfil/): comprova aleshores si la teua anàlisi era encertada.

Comença per [Un servidor real](./servidor-real/).
