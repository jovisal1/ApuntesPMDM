---
title: "Persistència"
description: "Guardar dades entre execucions en Flutter: preferències, dades sensibles, base de dades local i dades remotes."
sidebar:
  label: "Introducció"
  order: 1
---

Fins ara, les dades de les nostres aplicacions vivien **en memòria**: els repositoris tornaven llistes escrites en el codi i les inscripcions o reserves que creàvem desapareixien en tancar l’aplicació. En esta secció aprendràs a **persistir** dades, és a dir, a conservar-les entre execucions, ja siga en el mateix dispositiu o en un servidor.

Treballarem en el projecte **`catalogo_widgets`**, sobre els tallers, els usuaris i l’arquitectura per capes que ja coneixes del [formulari](../formularis-i-navegacio/formulario-con-viewmodel/) i de [Navegació avançada](../formularis-i-navegacio/navegacion-avanzada/).

:::note[De quina versió de l’exemple partim]
Partim de l’[exemple integrat de Navegació avançada](../formularis-i-navegacio/navegacion-avanzada/ejemplo-integrado/), en què `main.dart` crea els repositoris i els passa a `crearRouter`. Si vas fer l’ampliació [Organitzar les dependències](../formularis-i-navegacio/navegacion-avanzada/dependencias/), registra els repositoris nous en `MultiProvider` i obtín-los amb `context.read` en lloc d’afegir paràmetres a `crearRouter`. Quan en [Recordar el tema](./preferencias/tema/) aparega `AplicacionCatalogo`, el teu `MultiProvider` l’embolcallarà.
:::

:::note[On executar els exemples]
En esta secció executarem l’aplicació en un **emulador Android** o en un **dispositiu físic**, no en Chrome. La base de dades local que usarem (`sqflite`) no funciona en la web sense configuració addicional. Si ho necessites, repassa [Preparació de l’entorn](../introduccion-a-flutter/preparacion-del-entorno/).
:::

## Què significa persistir

Pensa en una llibreta i en una pissarra. El que escrius en la pissarra (la memòria) és ràpid de consultar, però s’esborra en acabar la classe. El que escrius en la llibreta (l’emmagatzematge) continua allí l’endemà, encara que tardes un poc més a trobar-ho.

Eixa diferència té dos conseqüències que apareixeran en tota la secció:

- **Les dades ja no estan disponibles a l’instant.** Llegir del disc o demanar-les a un servidor costa temps, així que els repositoris tornaran un `Future` i les pantalles hauran de mostrar alguna cosa mentre esperen.
- **Les operacions poden fallar.** El servidor pot no respondre o el format de les dades pot no ser l’esperat. L’aplicació ha d’explicar el problema i permetre reintentar.

## Com triar on guardar cada dada

No totes les dades es guarden igual. Abans de triar una eina, fes-te estes preguntes sobre la dada:

| Pregunta | Si la resposta és sí… |
| --- | --- |
| És un valor simple, com un ajust o un filtre? | Preferències clau-valor. |
| És sensible, com un identificador de sessió o un token? | Emmagatzematge segur. |
| Són registres relacionats que cal consultar, filtrar o ordenar? | Base de dades local. |
| La compartixen diversos usuaris o dispositius? | Servidor remot (API o servici en el núvol). |

En esta secció usarem una eina per a cada cas:

| Tipus de dada | Exemple en el catàleg | Paquet |
| --- | --- | --- |
| Preferències | Mostrar consells, últim filtre de cerca | `shared_preferences` |
| Dades sensibles | Identificador de la sessió iniciada | `flutter_secure_storage` |
| Registres relacionats | Inscripcions d’un usuari a tallers | `sqflite` |
| Dades compartides | Valoracions dels tallers, publicades en un servidor | `http` |

:::caution[Guardar no és autenticar]
Guardar el correu o l’identificador d’un usuari en el dispositiu permet recordar-lo, però no demostra que siga qui diu ser. L’autenticació real necessita un servidor que comprove les credencials; en el projecte integrador es planteja com a ampliació.
:::

## L’arquitectura no canvia

La separació en capes que ja utilitzes és la que permet afegir persistència sense refer les pantalles:

- Les **pantalles** mostren dades i estats, i demanen accions al ViewModel.
- Els **ViewModels** gestionen l’estat de la pantalla i criden els repositoris.
- Els **repositoris** amaguen d’on venen les dades: memòria, disc o servidor.
- Els **servicis** són els únics que parlen amb la tecnologia d’emmagatzematge.

Canviarem sobretot els servicis i els repositoris. Les pantalles només hauran d’aprendre a esperar.

## Com treballarem

1. **[De la memòria a l’emmagatzematge](./datos-asincronos/).** Convertiràs el repositori en asíncron, adaptaràs els ViewModels perquè carreguen les seues dades i donaràs a cada pantalla un aspecte per a la càrrega, el buit i l’error, amb indicadors, reintents i accions que tarden.
2. **[Preferències](./preferencias/).** Recordaràs un ajust, l’últim filtre i el tema amb `shared_preferences`.
3. **[Dades sensibles](./datos-sensibles/).** Veuràs què no s’ha de guardar en preferències, recordaràs la sessió amb `flutter_secure_storage` i mostraràs una pantalla de càrrega mentre es restaura.
4. **[Base de dades local](./base-de-datos/).** Guardaràs les inscripcions amb `sqflite`: taules, relacions, consultes, dades inicials i migracions.
5. **[Dades remotes](./datos-remotos/).** Consultaràs i publicaràs valoracions dels tallers en una API servida amb json-server, amb un repositori remot que usa `http`.

Comença per [De la memòria a l’emmagatzematge](./datos-asincronos/).
