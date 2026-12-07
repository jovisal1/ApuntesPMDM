---
title: "El proyecto MemeLab"
sidebar:
  label: "Introducción"
  order: 1
---

**MemeLab** es la aplicación con la que practicarás toda la sección. Es un proyecto nuevo, independiente del catálogo de widgets: créalo en su propia carpeta y con su propio repositorio de Git.

Antes de guardar nada, necesitamos una aplicación que funcione. En este apartado montarás su **versión de partida**: todos los datos están en memoria, como en las secciones anteriores, y no hay nada nuevo que aprender todavía. Casi todo el código usa lo que ya conoces: modelos y DTO, un repositorio con contrato, ViewModels, un formulario, `go_router` con una barra inferior y una ruta protegida. Por eso lo explicaremos poco: cópialo, léelo y comprueba que entiendes cada pieza.

## Qué hace MemeLab

La aplicación tiene cuatro pestañas en una barra inferior:

| Pestaña | Qué hace en la versión de partida | Qué hará al terminar la sección |
| --- | --- | --- |
| **Plantillas** | Lista de plantillas con búsqueda. Al tocar una se abre el editor: escribes el texto de arriba y el de abajo y ves el meme al instante. | Carga con esqueleto, recuerda la última búsqueda y guarda tus memes. |
| **Muro** | Un texto que anuncia lo que vendrá. | Muestra los memes que publica toda la clase, desde un servidor. |
| **Mis memes** | Ruta protegida: pide entrar con un usuario de ejemplo y saluda. | Lista tus memes guardados en SQLite; puedes borrarlos o publicarlos en el muro. |
| **Ajustes** | Un interruptor **Texto en mayúsculas** que se olvida al cerrar. | Recuerda el interruptor y el tema claro u oscuro. |

Las imágenes de las plantillas son memes clásicos que se cargan desde [imgflip](https://imgflip.com/memetemplates) con `Image.network`, así que el emulador necesita conexión a Internet. Las imágenes pertenecen a sus autores; aquí solo las usamos como ejemplo en clase.

## Crear el proyecto

Desde la carpeta donde guardes tus proyectos:

```bash
flutter create memelab
cd memelab
flutter pub add go_router
```

Borra el contenido de `lib/main.dart` y la carpeta `test/` que genera `flutter create`: el test de ejemplo prueba un contador que ya no existirá.

## Estructura de la versión de partida

```text
lib/
  main.dart                                        ← crea el repositorio, la sesión y el router
  domain/
    models/plantilla.dart
    models/usuario.dart
    repositories/memes_repository.dart             ← contrato
  data/
    models/plantilla_dto.dart
    models/usuario_dto.dart
    services/memes_local_service.dart              ← datos de ejemplo en memoria
    repositories/memes_local_repository.dart
  ui/
    core/
      app_router.dart                              ← mapa de rutas
      redireccion_sesion.dart                      ← política de acceso
      view_models/sesion_viewmodel.dart
      ui/menu_principal.dart                       ← barra inferior (shell)
      ui/meme_vista.dart                           ← dibuja un meme
    plantillas/
      view_models/plantillas_viewmodel.dart
      view_models/detalle_plantilla_viewmodel.dart
      ui/plantillas_pantalla.dart
      ui/detalle_plantilla_pantalla.dart           ← el editor
    acceso/
      view_models/login_viewmodel.dart
      ui/login_pantalla.dart
    mis_memes/ui/mis_memes_pantalla.dart
    muro/ui/muro_pantalla.dart
    ajustes/ui/ajustes_pantalla.dart
```

## Cómo vamos a trabajar

1. **[Datos y sesión](./datos-y-sesion/).** Modelos, DTO, el servicio con los datos de ejemplo, el repositorio, la sesión y la política de acceso.
2. **[Pantallas](./pantallas/).** El widget que dibuja un meme, las plantillas y su editor, el login y las pestañas Mis memes, Muro y Ajustes.
3. **[Rutas y arranque](./rutas-y-arranque/).** La barra inferior, el mapa de rutas, `main.dart` y una lista de comprobaciones.

Empieza por [Datos y sesión](./datos-y-sesion/).
