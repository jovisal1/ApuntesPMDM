---
title: "Entrega 3"
description: "Dades remotes, persistència local i estats de càrrega en l’aplicació de reserva d’espais."
sidebar:
  order: 1
  label: "Enunciat i organització"
---

En esta tercera entrega ampliaràs l’aplicació de reserva d’espais de la [segona entrega](../entrega-2/) amb els continguts de [Persistència](../../persistencia/). Fins ara, els usuaris registrats i les reserves confirmades desapareixien en tancar l’aplicació. En acabar esta entrega, els espais, els usuaris i les reserves estaran en un servidor; el dispositiu guardarà els recordatoris de cada reserva, les preferències i la sessió; i cada pantalla explicarà què passa mentre espera les dades o quan no pot obtindre-les.

El treball es dividix en tres parts:

1. **Dades locals:** guardar en el dispositiu els recordatoris de les reserves, les preferències de l’usuari i la sessió iniciada.
2. **Dades remotes:** obtindre i guardar els espais, els usuaris i les reserves en una API servida amb json-server.
3. **Estats de càrrega:** mostrar en cada pantalla la càrrega, el buit i l’error, i desactivar les accions mentre treballen.

## Què has de demostrar

- Triar on guardar cada dada segons la seua importància i el seu tipus: dades compartides en el servidor, registres propis del dispositiu en SQLite, ajustos en preferències i dades sensibles en l’emmagatzematge segur.
- Consultar i crear dades en una API REST amb `http`, convertint el JSON en DTO i models de domini.
- Guardar registres relacionats en una base de dades SQLite amb `sqflite`, amb el seu esquema, les seues dades inicials i transaccions.
- Mantindre els contractes dels repositoris, de manera que les pantalles no sàpien si les dades venen del dispositiu o del servidor.
- Mostrar en cada pantalla els estats de càrrega, buit i error, i permetre reintentar.

## Abans de començar

Partiràs de l’aplicació que vas lliurar en l’Entrega 2: rutes amb `go_router`, formularis amb ViewModels i repositoris en memòria. Els recorreguts no canvien: canviaràs d’on ixen les dades i com espera la interfície, i afegiràs alguns elements a les pantalles. El servidor serà local; no s’exigix autenticació real ni publicar el servidor en Internet.

Alguns comportaments de l’Entrega 2 canvien:

- Els espais, els usuaris i les reserves **estan en el servidor**. Els usuaris creats en Registre i les reserves confirmades es conserven en tancar i tornar a obrir l’aplicació.
- Cada reserva pròpia futura pot tindre un **recordatori**, que es guarda només en el dispositiu. El detall de la reserva té el botó **Afegir recordatori** o **Veure recordatori**, i Les meues reserves indica quines reserves en tenen i avisa dels pendents.
- Accés té la casella **Recordar el meu correu**.
- Perfil té un selector de tema.
- El catàleg té, almenys, una cerca per nom, encara que en l’Entrega 2 fora una ampliació.
- La sessió iniciada **es recorda** entre execucions fins que l’usuari la tanca.
- Els mètodes dels repositoris tornen `Future`, i cada pantalla mostra què passa mentre espera.
- Els repositoris passen a tindre **contractes**. En les entregues anteriors eren classes concretes en `data/repositories/`. Ara definix cada contracte com a classe abstracta en `domain/repositories/` (`EspaciosRepository`, `UsuariosRepository`, `ReservasRepository`, `RecordatoriosRepository`…) i anomena cada implementació segons la seua font (`ReservasRemoteRepository`, `RecordatoriosSqliteRepository`…), com en [Un repositori asíncron](../../persistencia/datos-asincronos/repositorio-asincrono/).
- Afig les dependències `http`, `sqflite`, `path`, `shared_preferences` i `flutter_secure_storage` en `pubspec.yaml`.

## Part 1. Dades locals

### Recordatoris en SQLite

- Les taules `recordatorios` i `tareas_recordatorio` guarden, per a cada reserva pròpia futura, la data de l’avís, una nota i una llista de tasques.
- En la primera execució s’inserix un recordatori d’exemple, i no es repetix en les següents.
- L’esquema passa de la versió 1 a la 2 amb una migració que conserva les dades.
- El recordatori i les seues tasques es guarden en una **transacció**; marcar una tasca es conserva en reiniciar, i eliminar un recordatori demana confirmació i esborra també les seues tasques.
- Les meues reserves indica quines reserves tenen recordatori i avisa dels recordatoris pendents.

### Preferències

- El catàleg té, almenys, una cerca per nom, i recorda l’última cerca o filtre.
- Perfil permet triar el tema clar, fosc o el del sistema, i l’aplicació s’obri directament amb el tema triat.

### Sessió recordada

- L’identificador de l’usuari que inicia sessió es guarda en l’emmagatzematge segur, i la sessió es restaura en arrancar si l’usuari continua existint en el servidor.
- Mentre es comprova la sessió, l’aplicació mostra una pantalla de càrrega i el router encara no redirigix.
- La casella **Recordar el meu correu** guarda el correu en l’emmagatzematge segur.

En [Dades locals](./datos-locales/) trobaràs l’esquema mínim, els camps del recordatori i el comportament esperat en cada cas.

## Part 2. Dades remotes

- Un `db.json` amb els espais, els usuaris i les reserves se servix amb json-server des del teu ordinador.
- Els servicis remots consulten i creen dades amb `http`; els DTO tenen `fromJson` i els repositoris els convertixen en models de domini sense canviar els seus contractes.
- Registre comprova que el correu no existisca abans de crear l’usuari, i Confirmar reserva envia la reserva amb els seus servicis contractats en una sola petició.
- L’adreça base del servidor està en un únic lloc i el README explica quina usar en l’emulador, en Genymotion o en un dispositiu físic.
- Cada petició té un temps límit de 10 segons, i qualsevol error es convertix en un estat d’error comprensible.

En [Dades remotes](./datos-remotos/) tens les peticions, les adreces i la resposta esperada davant de cada error.

## Part 3. Estats de càrrega

- Catàleg, detall d’espai, Les meues reserves i Recordatori mostren un estat diferent mentre carreguen, quan no hi ha dades i quan falla la càrrega, amb **Reintentar**.
- El catàleg es pot recarregar lliscant cap avall, sense que la llista desaparega.
- Entrar, Crear compte, Confirmar reserva i Guardar recordatori es desactiven i mostren un indicador mentre treballen.

En [Estats de càrrega](./estados-de-carga/) es detalla què ha de mostrar cada pantalla.

## Arquitectura proposada

Mantín l’organització en `ui`, `domain` i `data`. L’arbre següent mostra només les peces noves o que canvien; els noms són orientatius.

```text
lib/
├── main.dart                                   ← carrega el tema, arranca i restaura la sessió
├── data/
│   ├── services/
│   │   ├── api_config.dart                     ← adreça base del servidor
│   │   ├── espacios_remote_service.dart        ← http + json-server
│   │   ├── usuarios_remote_service.dart
│   │   ├── reservas_remote_service.dart
│   │   ├── base_datos_service.dart             ← sqflite: obertura, esquema i dades inicials
│   │   ├── preferencias_service.dart           ← shared_preferences
│   │   └── sesion_guardada_service.dart        ← flutter_secure_storage
│   ├── models/…_dto.dart                       ← fromJson / toJson
│   └── repositories/
│       ├── espacios_remote_repository.dart
│       ├── usuarios_remote_repository.dart
│       ├── reservas_remote_repository.dart
│       └── recordatorios_sqlite_repository.dart
├── domain/
│   ├── models/recordatorio.dart                ← Recordatorio i TareaRecordatorio
│   └── repositories/…                          ← contractes amb Future
└── ui/
    ├── core/
    │   ├── estado_carga.dart
    │   ├── view_models/tema_viewmodel.dart
    │   └── ui/estado_vacio.dart, estado_error.dart, cargando_pantalla.dart
    └── recordatorio/                           ← pantalla i ViewModel del recordatori
servidor/db.json
```

| Element | Responsabilitat |
| --- | --- |
| **Servici** | Parla amb una tecnologia concreta: HTTP, SQLite, preferències o emmagatzematge segur. Treballa amb DTO o mapes i posa el temps límit de cada petició remota. |
| **Repositori** | Complix el contracte del domini, convertix DTO o files en models i amaga d’on venen les dades. |
| **ViewModel** | Crida els repositoris i gestiona `EstadoCarga` i els errors. |
| **Pantalla** | Crea el seu ViewModel una vegada, dibuixa cada estat i navega. |

## Com treballar les tres parts

Les parts s’han presentat per tipus de dada, però convé treballar-les en un altre ordre:

1. **Repositoris asíncrons.** Extrau els contractes, fes que tornen `Future` i simula una espera en els servicis en memòria. L’aplicació ha de continuar funcionant.
2. **Estats de càrrega.** Adapta les pantalles per a mostrar cada estat. Amb l’espera simulada, podràs comprovar-los abans de tindre servidor o base de dades.
3. **Dades remotes.** Prepara `db.json`, arranca json-server i substituïx els repositoris d’espais, usuaris i reserves pels remots.
4. **Dades locals.** Afig els recordatoris amb SQLite, les preferències i la sessió recordada.

Si seguixes este ordre, cada pas canvia una sola capa i l’aplicació compila en acabar cada un.

## Millores opcionals

Les millores opcionals es descriuen en [Possibles ampliacions](./ampliaciones/).

## Referències

[De la memòria a l’emmagatzematge](../../persistencia/datos-asincronos/): contractes asíncrons, ViewModels que carreguen dades, estats de càrrega, buit i error, recàrrega i accions que tarden.

[Preferències](../../persistencia/preferencias/): ajustos, últim filtre i tema.

[Dades sensibles](../../persistencia/datos-sensibles/): emmagatzematge segur, sessió recordada i pantalla de càrrega en arrancar.

[Base de dades local](../../persistencia/base-de-datos/): esquema, dades inicials, consultes, transaccions i migracions.

[Dades remotes](../../persistencia/datos-remotos/): json-server, peticions `GET` i `POST`, DTO amb `fromJson` i `toJson`, i errors de xarxa.
