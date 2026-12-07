---
title: "Rutes i arrancada"
sidebar:
  order: 4
---

Falta unir les pantalles: una barra inferior amb quatre pestanyes, el mapa de rutes i el `main` que ho posa tot en marxa.

## La barra inferior

Les quatre pestanyes són branques d’un `StatefulShellRoute`, com en [Seccions amb barra inferior](../../../formularis-i-navegacio/navegacion-avanzada/secciones/). Cada branca conserva la seua pròpia pila: si deixes l’editor obert i vas a Ajustes, en tornar a Plantillas continues en l’editor.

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

## El mapa de rutes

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

Llegit de dalt a baix:

```text
/                        redirigix a /plantillas
/login                   Login (fora de la barra inferior)
Shell amb barra inferior
├── branca 0: /plantillas          Plantillas (?q= per a buscar)
│             └── /plantillas/:id  Editor
├── branca 1: /muro                Muro
├── branca 2: /mis-memes           Mis memes (protegida per redirect)
└── branca 3: /ajustes             Ajustes
```

- **`crearRouter` rep paràmetres amb nom.** Al llarg de la secció li passarem diversos repositoris i ViewModels; amb noms, cada crida es llig sense confusions.
- **La ruta `/` només redirigix.** Un `GoRoute` pot tindre `redirect` sense `builder`: qualsevol enllaç a l’arrel acaba en les plantilles.
- **Els ViewModels de Plantillas i de l’editor es creen en el `builder`** de cada ruta. Funciona mentre les dades estiguen en memòria; en [ViewModels que carreguen dades](../../datos-asincronos/viewmodels-que-cargan/) veurem per què cal canviar-ho.

## L’arrancada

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

El repositori és `const` perquè el servici i el repositori de partida no guarden res que canvie. La sessió i el router es creen una sola vegada, abans de `runApp`.

## Comprova la versió de partida

Executa `flutter analyze`, arranca l’aplicació en l’emulador i comprova:

| Acció | Resultat esperat |
| --- | --- |
| Obrir l’aplicació | Pestanya **Plantillas** amb huit plantilles i les seues miniatures. |
| Buscar `fry` | L’adreça passa a `/plantillas?q=fry` i només queda Futurama Fry. |
| Obrir **Futurama Fry** i escriure en els dos camps | La vista prèvia mostra el text en majúscules, amb vora negra, damunt de la imatge. |
| Anar a **Ajustes** i tornar a **Plantillas** | Continua obert l’editor amb el text escrit. |
| Prémer **Mis memes** | S’obri el login. |
| Entrar amb `ana` i `pau@memelab.es` | «No hay ningún usuario con ese apodo y ese correo». |
| Entrar amb `ana` i `ana@memelab.es` | S’obri Mis memes amb «¡Hola, Ana!». |
| Prémer la icona de tancar sessió | Torna al login. |
| Desactivar **Texto en mayúsculas**, tancar l’aplicació i tornar-la a obrir | L’interruptor torna a estar activat: encara no es guarda res. |

Fes el primer *commit* del repositori amb esta versió. A partir d’ací, cada apartat de la secció afig persistència a una part de MemeLab.

Continua amb [De la memòria a l’emmagatzematge](../../datos-asincronos/).
