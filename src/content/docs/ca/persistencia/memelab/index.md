---
title: "El projecte MemeLab"
sidebar:
  label: "Introducció"
  order: 1
---

**MemeLab** és l’aplicació amb què practicaràs tota la secció. És un projecte nou, independent del catàleg de widgets: crea’l en la seua pròpia carpeta i amb el seu propi repositori de Git.

Abans de guardar res, necessitem una aplicació que funcione. En este apartat muntaràs la seua **versió de partida**: totes les dades estan en memòria, com en les seccions anteriors, i encara no hi ha res nou per aprendre. Quasi tot el codi usa el que ja coneixes: models i DTO, un repositori amb contracte, ViewModels, un formulari, `go_router` amb una barra inferior i una ruta protegida. Per això l’explicarem poc: copia’l, llig-lo i comprova que entens cada peça.

## Què fa MemeLab

L’aplicació té quatre pestanyes en una barra inferior:

| Pestanya | Què fa en la versió de partida | Què farà en acabar la secció |
| --- | --- | --- |
| **Plantillas** | Llista de plantilles amb cerca. En tocar-ne una s’obri l’editor: escrius el text de dalt i el de baix i veus el mem a l’instant. | Carrega amb esquelet, recorda l’última cerca i guarda els teus mems. |
| **Muro** | Un text que anuncia el que vindrà. | Mostra els mems que publica tota la classe, des d’un servidor. |
| **Mis memes** | Ruta protegida: demana entrar amb un usuari d’exemple i saluda. | Llista els teus mems guardats en SQLite; pots esborrar-los o publicar-los en el mur. |
| **Ajustes** | Un interruptor **Texto en mayúsculas** que s’oblida en tancar. | Recorda l’interruptor i el tema clar o fosc. |

Les imatges de les plantilles són mems clàssics que es carreguen des d’[imgflip](https://imgflip.com/memetemplates) amb `Image.network`, així que l’emulador necessita connexió a Internet. Les imatges pertanyen als seus autors; ací només les usem com a exemple en classe.

## Crear el projecte

Des de la carpeta on guardes els teus projectes:

```bash
flutter create memelab
cd memelab
flutter pub add go_router
```

Esborra el contingut de `lib/main.dart` i la carpeta `test/` que genera `flutter create`: el test d’exemple prova un comptador que ja no existirà.

## Estructura de la versió de partida

```text
lib/
  main.dart                                        ← crea el repositori, la sessió i el router
  domain/
    models/plantilla.dart
    models/usuario.dart
    repositories/memes_repository.dart             ← contracte
  data/
    models/plantilla_dto.dart
    models/usuario_dto.dart
    services/memes_local_service.dart              ← dades d’exemple en memòria
    repositories/memes_local_repository.dart
  ui/
    core/
      app_router.dart                              ← mapa de rutes
      redireccion_sesion.dart                      ← política d’accés
      view_models/sesion_viewmodel.dart
      ui/menu_principal.dart                       ← barra inferior (shell)
      ui/meme_vista.dart                           ← dibuixa un mem
    plantillas/
      view_models/plantillas_viewmodel.dart
      view_models/detalle_plantilla_viewmodel.dart
      ui/plantillas_pantalla.dart
      ui/detalle_plantilla_pantalla.dart           ← l’editor
    acceso/
      view_models/login_viewmodel.dart
      ui/login_pantalla.dart
    mis_memes/ui/mis_memes_pantalla.dart
    muro/ui/muro_pantalla.dart
    ajustes/ui/ajustes_pantalla.dart
```

## Com treballarem

1. **[Dades i sessió](./datos-y-sesion/).** Models, DTO, el servici amb les dades d’exemple, el repositori, la sessió i la política d’accés.
2. **[Pantalles](./pantallas/).** El widget que dibuixa un mem, les plantilles i el seu editor, el login i les pestanyes Mis memes, Muro i Ajustes.
3. **[Rutes i arrancada](./rutas-y-arranque/).** La barra inferior, el mapa de rutes, `main.dart` i una llista de comprovacions.

Comença per [Dades i sessió](./datos-y-sesion/).
