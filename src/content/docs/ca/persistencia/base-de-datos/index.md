---
title: "Base de dades local"
sidebar:
  label: "Introducció"
  order: 1
---

Les preferències servixen per a valors solts. Però quan les dades són **registres relacionats**, com les inscripcions de cada usuari a cada taller, necessitem poder consultar-los, filtrar-los, ordenar-los i relacionar-los entre si. Per a això usem una **base de dades**.

Ja coneixes les bases de dades relacionals de primer curs: taules, files, claus primàries, claus alienes i SQL. En Flutter usarem **SQLite**, una base de dades relacional completa que es guarda en un únic fitxer dins del dispositiu, sense servidor. Hi accedirem amb el paquet **`sqflite`**.

Seguint amb les comparacions: si les preferències eren notes adhesives, la base de dades és l’**arxivador de la secretaria**: cada fitxa està en la seua carpeta, cada carpeta té el seu índex i podem buscar «totes les inscripcions d’Ana» sense revisar-les una per una.

## Què guardarem

Fins ara, els usuaris i els tallers eixien d’un servici en memòria, i el catàleg no guardava cap inscripció. En acabar este apartat:

- Els **usuaris** i els **tallers** estaran en taules de la base de dades, carregats des de les dades d’exemple la primera vegada que s’obri l’aplicació.
- **Mi cuenta protegida** permetrà inscriure’s en el taller triat en iniciar sessió, mostrarà les **inscripcions** de l’usuari i permetrà cancel·lar-les.
- Tot es conservarà en tancar l’aplicació.

L’esquema té tres taules:

```text
usuarios                   inscripciones                     talleres
─────────────              ─────────────────────             ─────────
id        PK  ◄──────────  usuario_id   FK                   id      PK
nombre                     taller_id    FK  ──────────────►  titulo
apellidos                  id           PK (autoincrement)
correo    UNIQUE           fecha
telefono                   UNIQUE (usuario_id, taller_id)
localidad
```

Un usuari pot inscriure’s en diversos tallers i un taller pot tindre diversos usuaris: `inscripciones` és la taula que relaciona les dos. La restricció `UNIQUE (usuario_id, taller_id)` impedix que un usuari s’inscriga dos vegades en el mateix taller.

## Instal·lació

```bash
flutter pub add sqflite path
```

:::caution[Torna a executar l’aplicació]
`sqflite` inclou codi natiu d’Android i iOS. Després d’instal·lar-lo, atura l’aplicació i torna a executar `flutter run`: ni hot reload ni hot restart carreguen eixe codi, i la primera crida fallaria amb `MissingPluginException`.
:::

- **`sqflite`** obri la base de dades i executa les consultes.
- **`path`** unix carpetes i noms de fitxer de manera correcta en cada sistema operatiu.

:::note[Plataformes]
`sqflite` funciona en Android, iOS i macOS. En web, Windows o Linux necessita paquets addicionals. Per això en esta secció executem el catàleg en un emulador o en un dispositiu.
:::

Fitxers d’este apartat:

```text
lib/
  main.dart                                            ← usa el repositori SQLite
  data/services/base_datos_service.dart                ← nou: obertura, esquema i dades inicials
  data/services/inscripciones_sqlite_service.dart      ← nou: consultes
  data/repositories/inscripciones_sqlite_repository.dart ← nou
  data/repositories/inscripciones_local_repository.dart  ← mètodes d’inscripció en memòria
  domain/models/inscripcion.dart                       ← nou
  domain/repositories/inscripciones_repository.dart    ← mètodes d’inscripció
  ui/navegacion_avanzada/view_models/mis_inscripciones_viewmodel.dart ← nou
  ui/navegacion_avanzada/ui/cuenta_pantalla.dart
  ui/core/app_router.dart                              ← la ruta del compte passa el repositori
```

## Com treballarem

1. **[Obrir la base de dades i crear les taules](./abrir-y-crear/).** On es guarda el fitxer, com es crea l’esquema i com es carreguen les dades inicials.
2. **[Consultar i modificar dades](./consultas/).** Inserir, consultar, unir taules i esborrar, sempre amb paràmetres.
3. **[El repositori sobre la base de dades](./repositorio-sqlite/).** Convertir files en models de domini i substituir el repositori en memòria.
4. **[Mostrar les inscripcions](./mis-inscripciones/).** Un ViewModel i una pantalla que inscriuen, llisten i cancel·len.
5. **[Versions i migracions](./migraciones/).** Canviar l’esquema sense perdre les dades de qui ja té l’aplicació.
6. **[Errors habituals i comprovacions](./comprobaciones/).**

Comença per [Obrir la base de dades i crear les taules](./abrir-y-crear/).
