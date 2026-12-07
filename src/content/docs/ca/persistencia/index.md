---
title: "Persistència"
description: "Guardar dades entre execucions en Flutter amb un projecte nou, MemeLab: preferències, dades sensibles, base de dades local i dades remotes."
sidebar:
  label: "Introducció"
  order: 1
---

Fins ara, les dades de les nostres aplicacions vivien **en memòria**: els repositoris tornaven llistes escrites en el codi i tot el que creava l’usuari desapareixia en tancar l’aplicació. En esta secció aprendràs a **persistir** dades, és a dir, a conservar-les entre execucions, ja siga en el mateix dispositiu o en un servidor.

Per a practicar-ho construirem una aplicació nova, **MemeLab**: tries una plantilla de mem, escrius el text de dalt i el de baix, guardes les teues creacions i les publiques en un mur que comparteix tota la classe. Començaràs amb una versió que funciona en memòria i, apartat a apartat, faràs que recorde cada dada en el lloc adequat.

![Mapa de MemeLab: la barra inferior té quatre pestanyes (Plantillas amb el seu editor, Muro, Mis memes protegida per Login i Ajustes). Davall, on es guarda cada dada en acabar la secció: l’ajust de majúscules, l’última cerca i el tema en shared_preferences; la sessió en flutter_secure_storage; usuaris, plantilles i mems en SQLite; i les publicacions del mur en json-server.](../../../../assets/persistencia/memelab-mapa-ca.svg)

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

En MemeLab usarem una eina per a cada cas:

| Tipus de dada | Exemple en MemeLab | Paquet |
| --- | --- | --- |
| Preferències | Text en majúscules, última cerca de plantilles, tema | `shared_preferences` |
| Dades sensibles | Identificador de la sessió iniciada | `flutter_secure_storage` |
| Registres relacionats | Els mems que crea cada usuari a partir de les plantilles | `sqflite` |
| Dades compartides | Les publicacions del mur de la classe | `http` |

:::caution[Guardar no és autenticar]
Guardar el correu o l’identificador d’un usuari en el dispositiu permet recordar-lo, però no demostra que siga qui diu ser. L’autenticació real necessita un servidor que comprove les credencials; en MemeLab l’accés és de demostració, amb sobrenom i correu.
:::

## L’arquitectura no canvia

MemeLab usa la mateixa separació en capes que ja coneixes del [formulari](../formularis-i-navegacio/formulario-con-viewmodel/) i de [Navegació avançada](../formularis-i-navegacio/navegacion-avanzada/), i és la que permet afegir persistència sense refer les pantalles:

- Les **pantalles** mostren dades i estats, i demanen accions al ViewModel.
- Els **ViewModels** gestionen l’estat de la pantalla i criden els repositoris.
- Els **repositoris** amaguen d’on venen les dades: memòria, disc o servidor.
- Els **servicis** són els únics que parlen amb la tecnologia d’emmagatzematge.

Canviarem sobretot els servicis i els repositoris. Les pantalles només hauran d’aprendre a esperar.

## Com treballarem

1. **[El projecte MemeLab](./memelab/).** Crearàs el projecte i copiaràs la seua versió de partida, amb les dades en memòria, les pantalles i les rutes.
2. **[De la memòria a l’emmagatzematge](./datos-asincronos/).** Convertiràs el repositori en asíncron, adaptaràs els ViewModels perquè carreguen les seues dades i donaràs a cada pantalla un aspecte per a la càrrega, el buit i l’error.
3. **[Preferències](./preferencias/).** Recordaràs l’ajust de majúscules, l’última cerca i el tema amb `shared_preferences`.
4. **[Dades sensibles](./datos-sensibles/).** Recordaràs la sessió amb `flutter_secure_storage` i mostraràs una pantalla de càrrega mentre es restaura.
5. **[Base de dades local](./base-de-datos/).** Guardaràs els mems de cada usuari amb `sqflite`: taules, relacions, consultes, dades inicials i migracions.
6. **[Dades remotes](./datos-remotos/).** Publicaràs mems en un mur compartit servit amb json-server, amb un repositori remot que usa `http`.

Comença per [El projecte MemeLab](./memelab/).
