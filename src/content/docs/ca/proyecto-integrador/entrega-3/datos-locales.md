---
title: "Dades locals"
description: "Recordatoris en SQLite, preferències i sessió recordada de la tercera entrega."
sidebar:
  order: 2
---

Les dades principals de l’aplicació (espais, usuaris i reserves) estan en el servidor, com s’explica en [Dades remotes](../datos-remotos/). En el dispositiu es guarda el que només li interessa a qui usa este telèfon: els seus **recordatoris** de reserva, les seues preferències i la sessió iniciada. Cada tipus de dada va a l’emmagatzematge que li correspon, com s’explica en [Persistència](../../../persistencia/):

| Dada | On es guarda | Apunts |
| --- | --- | --- |
| Recordatoris i les seues tasques | Base de dades SQLite (`sqflite`) | [Base de dades local](../../../persistencia/base-de-datos/) |
| Últim filtre i tema | Preferències (`shared_preferences`) | [Preferències](../../../persistencia/preferencias/) |
| Sessió iniciada i correu recordat | Emmagatzematge segur (`flutter_secure_storage`) | [Dades sensibles](../../../persistencia/datos-sensibles/) |

Executa l’aplicació en un emulador o en un dispositiu físic: `sqflite` no funciona en Chrome sense configuració addicional.

## Recordatoris de reserva

Un **recordatori** ajuda l’usuari a preparar una reserva: quan vol que l’aplicació li ho recorde, una nota i una llista de tasques pendents («Portar el portàtil», «Confirmar els assistents»…). Cada reserva pròpia **futura** pot tindre, com a màxim, un recordatori. En una reserva que ja ha començat, el recordatori que tinguera es mostra només per a consultar-lo i marcar tasques, i no se’n pot crear un de nou.

Els recordatoris no s’envien al servidor: si l’usuari canvia de telèfon, els perd, i no passa res greu. Per això són un bon candidat per a la base de dades local.

### Esquema

Crea, almenys, estes taules. Els noms de les columnes són orientatius; les relacions i les restriccions són obligatòries.

| Taula | Columnes mínimes | Relacions i restriccions |
| --- | --- | --- |
| `recordatorios` | `id`, `usuario_id`, `reserva_id`, `fecha_aviso`, `nota` | `id TEXT PRIMARY KEY`. `UNIQUE(usuario_id, reserva_id)`: un recordatori per reserva i usuari. `usuario_id` i `reserva_id` **no** són claus alienes: els usuaris i les reserves estan en el servidor. |
| `tareas_recordatorio` | `id`, `recordatorio_id`, `texto`, `hecha` | `recordatorio_id` és clau aliena a `recordatorios` amb `ON DELETE CASCADE`. `hecha` és `INTEGER` amb 0 o 1, perquè SQLite no té tipus booleà. |

- Genera l’identificador dels recordatoris nous abans d’inserir-los ([Identificadors de text](../../../persistencia/base-de-datos/consultas/#identificadors-de-text)).
- Activa les claus alienes en obrir la base de dades, o l’esborrat en cascada no funcionarà ([Obrir la base de dades i crear les taules](../../../persistencia/base-de-datos/abrir-y-crear/)).
- Guarda les dates com a text ISO 8601, com en els apunts.
- Crea primer l’esquema en la **versió 1**, amb les tasques ordenades per `id`. Quan funcione, passa a la **versió 2** amb una migració en `onUpgrade` que afija a `tareas_recordatorio` la columna `orden INTEGER NOT NULL DEFAULT 0` ([Versions i migracions](../../../persistencia/base-de-datos/migraciones/)). Les tasques noves guarden la seua posició en `orden`, i la llista s’ordena per `orden` i després per `id`. `onCreate` crea directament la versió 2 en instal·lacions noves.
- Documenta en el README les taules, els seus camps i el que canvia en cada versió.

Crea el model de domini `Recordatorio`, amb la seua llista de `TareaRecordatorio`, i el contracte `RecordatoriosRepository` amb la seua implementació sobre SQLite. Les pantalles no coneixen les taules.

### Dades inicials

En la primera execució, inserix un recordatori d’exemple, amb dos o tres tasques i alguna sense fer, per a una reserva futura de l’usuari de la demostració en `db.json` (per exemple, `u1`). Si totes les seues reserves d’exemple ja han passat, afig en `db.json` una amb data futura. Posa la data d’avís de l’exemple en el passat, encara que el formulari no ho permetria, perquè l’avís de pendents es veja en iniciar sessió.

| Situació | Comportament esperat |
| --- | --- |
| Primera execució després d’instal·lar | Es crea la base de dades amb el recordatori d’exemple. |
| Execucions següents | No es torna a inserir: l’exemple no es duplica. |
| Desinstal·lar i instal·lar de nou (sense còpia de seguretat d’Android activa, o amb `allowBackup="false"`) | Torna a aparéixer només el recordatori d’exemple. |
| Executar la versió 1, crear un recordatori i actualitzar a la versió 2 sense desinstal·lar | El recordatori i les seues tasques es conserven, i les tasques apareixen en el mateix ordre. |

### Recordatori d’una reserva — `/reservas/:id/recordatorio`

Des del detall d’una reserva pròpia, el botó **Afegir recordatori** (només en reserves futures) o **Veure recordatori** (si ja existix) obri esta pantalla. Per a provar la creació, usa una reserva futura creada durant l’entrega. És una ruta protegida i aplica les mateixes comprovacions de propietat que `/reservas/:id`.

| Camp | Validació |
| --- | --- |
| Data i hora de l’avís | Obligatòria, posterior al moment actual i anterior a l’inici de la reserva. |
| Nota | Opcional, com a màxim 200 caràcters. |
| Tasques | Un únic camp **Nova tasca** amb un botó **Afegir**: el text ha de tindre d’1 a 60 caràcters sense comptar els espais dels extrems, i es valida en polsar **Afegir**. Les tasques afegides es mostren en una llista amb una casella (`CheckboxListTile`) i un botó per a llevar-les. Com a màxim, 10 tasques. |

| Situació | Comportament esperat |
| --- | --- |
| Guardar un recordatori nou | El recordatori i les seues tasques es guarden en una **transacció**: o es guarda tot o no es guarda res ([Un registre i les seues files relacionades](../../../persistencia/base-de-datos/consultas/#un-registre-i-les-seues-files-relacionades)). |
| Editar un recordatori i guardar | En una transacció, s’actualitza el recordatori i se substituïxen les seues tasques. |
| Marcar o desmarcar una tasca | S’actualitza a l’instant i es conserva en reiniciar. |
| Eliminar el recordatori | Demana confirmació. Si es confirma, s’esborren el recordatori i les seues tasques; si es cancel·la, no canvia res. |
| Polsar Guardar diverses vegades | Es guarda un sol recordatori. |
| Eixir amb canvis sense guardar | Demana confirmació, com els formularis de l’Entrega 2. |
| Tancar l’aplicació i tornar-la a obrir | El recordatori i l’estat de les seues tasques continuen allí. |
| Iniciar sessió amb un altre usuari en el mateix telèfon | No veu els recordatoris de l’anterior. |

### Recordatoris pendents — `/reservas`

Les meues reserves indica quines reserves tenen recordatori, per exemple amb una icona. Si algun recordatori ja ha arribat a la data d’avís i té tasques sense fer, es mostra un avís al principi de la llista, com «Tens 1 recordatori pendent», que porta a eixe recordatori.

| Situació | Comportament esperat |
| --- | --- |
| Cap recordatori no ha arribat a la seua data d’avís | No apareix l’avís. |
| Un recordatori ha arribat a la seua data d’avís i li queden tasques | Apareix l’avís amb el nombre de recordatoris pendents. |
| Es marquen totes les seues tasques com a fetes | Deixa de comptar com a pendent. |
| Una reserva amb recordatori ja no està en el servidor | El recordatori no es mostra. No és un error. |

Els avisos es mostren dins de l’aplicació; les notificacions del sistema són una [ampliació](../ampliaciones/).

## Preferències

| Preferència | Situació | Comportament esperat |
| --- | --- | --- |
| Últim filtre ([Recordar l’últim filtre](../../../persistencia/preferencias/ultimo-filtro/)) | Buscar en el catàleg, tancar l’aplicació i tornar a obrir el catàleg | S’aplica l’última cerca o filtre. |
| | Obrir el catàleg amb un filtre en l’adreça | Mana l’adreça, no la preferència. |
| Tema ([Recordar el tema](../../../persistencia/preferencias/tema/)) | Triar Fosc en Perfil | Tota l’aplicació canvia a l’instant. |
| | Tancar l’aplicació i tornar-la a obrir | S’obri directament en fosc, sense mostrar abans el tema clar. |
| | Triar Sistema | L’aplicació seguix el mode del dispositiu. |

El catàleg ha de tindre, almenys, una cerca per nom. Si en l’Entrega 2 vas afegir filtres o ordre com a ampliació, també es recorden. No guardes en preferències identificadors de sessió ni dades personals.

## Sessió recordada

Guarda en l’emmagatzematge segur l’identificador de l’usuari que inicia sessió ([Recordar la sessió](../../../persistencia/datos-sensibles/recordar-la-sesion/)). En arrancar, l’aplicació comprova en el servidor que l’usuari continua existint. Mentrestant, mostra una pantalla de càrrega i el router encara no decidix on anar ([Una pantalla de càrrega en arrancar](../../../persistencia/datos-sensibles/pantalla-de-carga/)).

| Situació | Comportament esperat |
| --- | --- |
| Iniciar sessió, tancar l’aplicació i tornar-la a obrir | Pantalla de càrrega i després el catàleg, amb la sessió iniciada. |
| Obrir directament una ruta protegida amb sessió guardada | Pantalla de càrrega i després eixa ruta, sense passar per Accés. |
| Obrir una ruta protegida sense sessió guardada | Pantalla de càrrega i després Accés, conservant la destinació. |
| L’usuari guardat ja no existix en el servidor | S’esborra la sessió guardada i es demana l’accés. |
| El servidor no respon en arrancar | L’aplicació ix de la pantalla de càrrega sense sessió, però no esborra la sessió guardada: en tornar-la a obrir amb el servidor en marxa, es restaura. |
| Tancar la sessió i tornar a obrir l’aplicació | Es demana l’accés. |

### Recordar el meu correu — `/acceso`

La pantalla d’accés té la casella **Recordar el meu correu**. El correu és una dada personal, així que es guarda en l’emmagatzematge segur, no en preferències ([Guardar en l’emmagatzematge segur](../../../persistencia/datos-sensibles/almacenamiento-seguro/)).

| Situació | Comportament esperat |
| --- | --- |
| Iniciar sessió amb la casella marcada | En tornar a Accés, encara que s’haja tancat l’aplicació, el correu apareix escrit i la casella marcada. |
| Iniciar sessió amb la casella desmarcada | S’esborra el correu guardat; la pròxima vegada el camp apareix buit. |
| Tancar la sessió | S’esborra la sessió, però no el correu recordat. |
| Arribar a Accés des de Registre | Prevalen el nom i el correu que precarrega el Registre, com en l’Entrega 2. |

Continua amb [Dades remotes](../datos-remotos/).
