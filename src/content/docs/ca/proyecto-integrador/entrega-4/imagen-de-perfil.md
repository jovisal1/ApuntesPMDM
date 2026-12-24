---
title: "Imatge de perfil"
description: "Selecció, pujada i permisos de la foto de perfil en la quarta entrega."
sidebar:
  order: 4
---

Perfil mostra la foto de l’usuari i permet canviar-la. S’explica en [La foto de perfil](../../../paquetes-y-servicios/servidor-real/foto-de-perfil/).

## Emmagatzematge

- Un bucket públic `avatares`, amb un límit de 2 MB que només admet JPEG i PNG.
- Cada foto està en una carpeta amb l’identificador del seu compte i un nom diferent cada vegada.
- Les polítiques permeten a cada compte pujar, consultar i esborrar només en la seua carpeta.
- `perfiles.foto_ruta` guarda la ruta dins del bucket, no l’adreça completa.
- El bucket i les seues polítiques estan en un fitxer SQL de `servidor/`.

## Perfil — `/perfil`

| Situació | Comportament esperat |
| --- | --- |
| L’usuari no té foto | Es mostra la inicial del seu nom o una icona. |
| Prémer **Canviar la foto** | S’obri el selector d’imatges del sistema, sense demanar permisos. |
| Cancel·lar la selecció | No canvia res ni apareix cap avís. |
| Triar una imatge | Es reduïx abans de pujar-la (512 píxels de costat com a màxim). El botó es desactiva i mostra que està treballant. |
| La pujada acaba | La foto canvia sense eixir de la pantalla i apareix un avís. |
| La pujada falla o no hi ha connexió | Avís d’error, i es conserva la foto anterior. |
| Canviar la foto diverses vegades | En la carpeta del compte queda un sol fitxer. |
| La foto no es pot descarregar | Es mostra la inicial o la icona; la pantalla no falla. |
| Tancar l’aplicació i tornar a obrir-la | La foto continua ahí. |
| Eixir de Perfil mentre es puja | No hi ha errors en la consola per usar una pantalla tancada. |

## Prova de permisos

Canvia temporalment la carpeta de destinació per la d’un altre compte i intenta pujar una foto. El servidor l’ha de rebutjar. Anota el resultat en el README al costat de les altres [proves de permisos](../base-de-datos/#proves-de-permisos).

Usa en l’entrega dibuixos o imatges sense persones: el bucket és públic.

Continua amb [Possibles ampliacions](../ampliaciones/).
