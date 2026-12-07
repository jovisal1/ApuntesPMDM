---
title: "Base de dades local"
sidebar:
  label: "Introducció"
  order: 1
---

Les preferències servixen per a valors solts. Però quan les dades són **registres relacionats**, com els mems que cada usuari crea a partir de cada plantilla, necessitem poder consultar-les, filtrar-les, ordenar-les i relacionar-les entre si. Per a això usem una **base de dades**.

Ja coneixes les bases de dades relacionals de primer curs: taules, files, claus primàries, claus alienes i SQL. En Flutter usarem **SQLite**, una base de dades relacional completa que es guarda en un únic fitxer dins del dispositiu, sense servidor. Hi accedirem amb el paquet **`sqflite`**.

Seguint amb les comparacions: si les preferències eren notes adhesives, la base de dades és l’**arxivador de la secretaria**: cada fitxa està en la seua carpeta, cada carpeta té el seu índex i podem buscar «tots els mems d’Ana» sense revisar-los un per un.

## Què guardarem

Fins ara, els usuaris i les plantilles eixien d’un servici en memòria, i MemeLab no guardava cap mem. En acabar este apartat:

- Els **usuaris** i les **plantilles** estaran en taules de la base de dades, carregats des de les dades d’exemple la primera vegada que s’obri l’aplicació.
- L’editor tindrà el botó **Guardar en Mis memes**, i la pestanya **Mis memes** mostrarà els **mems** de l’usuari i permetrà esborrar-los.
- Tot es conservarà en tancar l’aplicació.

L’esquema té tres taules:

```text
usuarios               memes                                   plantillas
──────────             ────────────────────────                ───────────
id      PK  ◄────────  usuario_id      FK                      id          PK
apodo   UNIQUE         plantilla_id    FK  ──────────────────► nombre
nombre                 id              PK (autoincremento)     imagen_url
correo  UNIQUE         texto_superior
                       texto_inferior
                       fecha
                       UNIQUE (usuario_id, plantilla_id,
                               texto_superior, texto_inferior)
```

Un usuari pot crear molts mems i una plantilla es pot usar en molts mems: `memes` relaciona les dos taules i guarda, a més, els textos i la data de cada creació. La restricció `UNIQUE` impedix que un usuari guarde dos vegades exactament el mateix mem.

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
`sqflite` funciona en Android, iOS i macOS. En web, Windows o Linux necessita paquets addicionals. Per això en esta secció executem MemeLab en un emulador o en un dispositiu.
:::

Fitxers d’este apartat:

```text
lib/
  main.dart                                          ← usa el repositori SQLite
  data/services/base_datos_service.dart              ← nou: obertura, esquema i dades inicials
  data/services/memes_sqlite_service.dart            ← nou: consultes
  data/repositories/memes_sqlite_repository.dart     ← nou
  data/repositories/memes_local_repository.dart      ← mètodes de mems en memòria
  domain/models/meme.dart                            ← nou
  domain/repositories/memes_repository.dart          ← mètodes de mems
  ui/core/view_models/coleccion_viewmodel.dart       ← nou
  ui/plantillas/ui/detalle_plantilla_pantalla.dart   ← botó Guardar en Mis memes
  ui/mis_memes/ui/mis_memes_pantalla.dart            ← llista de mems
  ui/core/app_router.dart                            ← passa la col·lecció a les pantalles
```

## Com treballarem

1. **[Obrir la base de dades i crear les taules](./abrir-y-crear/).** On es guarda el fitxer, com es crea l’esquema i com es carreguen les dades inicials.
2. **[Consultar i modificar dades](./consultas/).** Inserir, consultar, unir taules i esborrar, sempre amb paràmetres.
3. **[El repositori sobre la base de dades](./repositorio-sqlite/).** Convertir files en models de domini i substituir el repositori en memòria.
4. **[Guardar i mostrar els teus mems](./mis-memes/).** Un ViewModel compartit per l’editor i Mis memes, que guarda, llista i esborra.
5. **[Versions i migracions](./migraciones/).** Canviar l’esquema sense perdre les dades de qui ja té l’aplicació.
6. **[Errors habituals i comprovacions](./comprobaciones/).**

Comença per [Obrir la base de dades i crear les taules](./abrir-y-crear/).
