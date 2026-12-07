---
title: "Rutas y arranque"
sidebar:
  order: 4
---

Falta unir las pantallas: una barra inferior con cuatro pestañas, el mapa de rutas y el `main` que lo pone todo en marcha.

## La barra inferior

Las cuatro pestañas son ramas de un `StatefulShellRoute`, como en [Secciones con barra inferior](../../../formularis-i-navegacio/navegacion-avanzada/secciones/). Cada rama conserva su propia pila: si dejas el editor abierto y vas a Ajustes, al volver a Plantillas sigues en el editor.

`lib/ui/core/ui/menu_principal.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

class MenuPrincipal extends StatelessWidget {
  const MenuPrincipal({super.key, required this.navigationShell});

  final StatefulNavigationShell navigationShell;

  @override
  Widget build(BuildContext context) => Scaffold(
    body: navigationShell,
    bottomNavigationBar: NavigationBar(
      selectedIndex: navigationShell.currentIndex,
      onDestinationSelected: (index) => navigationShell.goBranch(
        index,
        initialLocation: index == navigationShell.currentIndex,
      ),
      destinations: const [
        NavigationDestination(
          icon: Icon(Icons.photo_library_outlined),
          label: 'Plantillas',
        ),
        NavigationDestination(icon: Icon(Icons.public), label: 'Muro'),
        NavigationDestination(
          icon: Icon(Icons.collections_bookmark_outlined),
          label: 'Mis memes',
        ),
        NavigationDestination(
          icon: Icon(Icons.settings_outlined),
          label: 'Ajustes',
        ),
      ],
    ),
  );
}
```

## El mapa de rutas

`lib/ui/core/app_router.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../domain/repositories/memes_repository.dart';
import '../acceso/ui/login_pantalla.dart';
import '../ajustes/ui/ajustes_pantalla.dart';
import '../mis_memes/ui/mis_memes_pantalla.dart';
import '../muro/ui/muro_pantalla.dart';
import '../plantillas/ui/detalle_plantilla_pantalla.dart';
import '../plantillas/ui/plantillas_pantalla.dart';
import '../plantillas/view_models/detalle_plantilla_viewmodel.dart';
import '../plantillas/view_models/plantillas_viewmodel.dart';
import 'redireccion_sesion.dart';
import 'ui/menu_principal.dart';
import 'view_models/sesion_viewmodel.dart';

GoRouter crearRouter({
  required MemesRepository repository,
  required SesionViewModel sesion,
}) => GoRouter(
  initialLocation: rutaPlantillas,
  refreshListenable: sesion,
  redirect: (context, state) =>
      redireccionSesion(sesionActiva: sesion.activa, ubicacion: state.uri),
  routes: [
    GoRoute(path: '/', redirect: (context, state) => rutaPlantillas),
    GoRoute(
      path: rutaLogin,
      name: 'login',
      builder: (context, state) =>
          LoginPantalla(repository: repository, onLogin: sesion.iniciarSesion),
    ),
    StatefulShellRoute.indexedStack(
      builder: (context, state, navigationShell) =>
          MenuPrincipal(navigationShell: navigationShell),
      branches: [
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: rutaPlantillas,
              name: 'plantillas',
              builder: (context, state) => PlantillasPantalla(
                viewModel: PlantillasViewModel(
                  repository,
                  consulta: state.uri.queryParameters['q'] ?? '',
                ),
              ),
              routes: [
                GoRoute(
                  path: ':id',
                  name: 'plantilla',
                  builder: (context, state) => DetallePlantillaPantalla(
                    viewModel: DetallePlantillaViewModel(
                      repository,
                      state.pathParameters['id']!,
                    ),
                  ),
                ),
              ],
            ),
          ],
        ),
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: '/muro',
              name: 'muro',
              builder: (context, state) => const MuroPantalla(),
            ),
          ],
        ),
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: rutaMisMemes,
              name: 'mis-memes',
              builder: (context, state) {
                final usuario = sesion.usuario;
                if (usuario == null) return const SizedBox.shrink();
                return MisMemesPantalla(
                  usuario: usuario,
                  onSalir: sesion.cerrarSesion,
                );
              },
            ),
          ],
        ),
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: '/ajustes',
              name: 'ajustes',
              builder: (context, state) => const AjustesPantalla(),
            ),
          ],
        ),
      ],
    ),
  ],
);
```

Leído de arriba abajo:

```text
/                        redirige a /plantillas
/login                   Login (fuera de la barra inferior)
Shell con barra inferior
├── rama 0: /plantillas          Plantillas (?q= para buscar)
│           └── /plantillas/:id  Editor
├── rama 1: /muro                Muro
├── rama 2: /mis-memes           Mis memes (protegida por redirect)
└── rama 3: /ajustes             Ajustes
```

- **`crearRouter` recibe parámetros con nombre.** A lo largo de la sección le pasaremos varios repositorios y ViewModels; con nombres, cada llamada se lee sin confusiones.
- **La ruta `/` solo redirige.** Un `GoRoute` puede tener `redirect` sin `builder`: cualquier enlace a la raíz acaba en las plantillas.
- **Los ViewModels de Plantillas y del editor se crean en el `builder`** de cada ruta. Funciona mientras los datos estén en memoria; en [ViewModels que cargan datos](../../datos-asincronos/viewmodels-que-cargan/) veremos por qué hay que cambiarlo.

## El arranque

`lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'data/repositories/memes_local_repository.dart';
import 'data/services/memes_local_service.dart';
import 'ui/core/app_router.dart';
import 'ui/core/view_models/sesion_viewmodel.dart';

void main() {
  const repository = MemesLocalRepository(MemesLocalService());
  final sesion = SesionViewModel();
  final router = crearRouter(repository: repository, sesion: sesion);
  runApp(
    MaterialApp.router(
      debugShowCheckedModeBanner: false,
      title: 'MemeLab',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepOrange),
      ),
      routerConfig: router,
    ),
  );
}
```

El repositorio es `const` porque el servicio y el repositorio de partida no guardan nada que cambie. La sesión y el router se crean una sola vez, antes de `runApp`.

## Comprueba la versión de partida

Ejecuta `flutter analyze`, arranca la aplicación en el emulador y comprueba:

| Acción | Resultado esperado |
| --- | --- |
| Abrir la aplicación | Pestaña **Plantillas** con ocho plantillas y sus miniaturas. |
| Buscar `fry` | La dirección pasa a `/plantillas?q=fry` y solo queda Futurama Fry. |
| Abrir **Futurama Fry** y escribir en los dos campos | La vista previa muestra el texto en mayúsculas, con borde negro, encima de la imagen. |
| Ir a **Ajustes** y volver a **Plantillas** | Sigue abierto el editor con el texto escrito. |
| Pulsar **Mis memes** | Se abre el login. |
| Entrar con `ana` y `pau@memelab.es` | «No hay ningún usuario con ese apodo y ese correo». |
| Entrar con `ana` y `ana@memelab.es` | Se abre Mis memes con «¡Hola, Ana!». |
| Pulsar el icono de cerrar sesión | Vuelve al login. |
| Desactivar **Texto en mayúsculas**, cerrar la aplicación y volver a abrirla | El interruptor vuelve a estar activado: todavía no se guarda nada. |

Haz el primer *commit* del repositorio con esta versión. A partir de aquí, cada apartado de la sección añade persistencia a una parte de MemeLab.

Continúa con [De memoria a almacenamiento](../../datos-asincronos/).
