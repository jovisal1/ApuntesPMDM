---
title: "Una pantalla de carga al arrancar"
sidebar:
  order: 4
---

Ahora `main` espera a `restaurar()` antes de llamar a `runApp`. Mientras tanto, el usuario solo ve la pantalla de inicio nativa, quieta, sin ninguna explicación. Con el servicio simulado es casi un segundo, pero cuando la sesión se compruebe contra una base de datos o un servidor la espera puede alargarse, y una aplicación que no muestra nada parece colgada.

En esta página arrancaremos la aplicación **enseguida** y mostraremos una pantalla de carga propia mientras se comprueba la sesión. El reto es que el router no decida todavía adónde ir: si lo hiciera, `/mis-memes` llevaría al login aunque hubiera una sesión guardada.

![Arranque con pantalla de carga: main llama a runApp y después a restaurar; mientras se comprueba, redirect lleva a /cargando; al terminar, SesionViewModel avisa, redirect se vuelve a ejecutar y lleva a la ubicación pedida, que puede acabar en Login si no hay sesión.](../../../../assets/persistencia/arranque-sesion-es.svg)

Archivos de esta página:

```text
lib/
  main.dart                                  ← restaura después de runApp
  ui/core/view_models/sesion_viewmodel.dart  ← estado comprobando
  ui/core/redireccion_sesion.dart            ← regla para /cargando
  ui/core/ui/cargando_pantalla.dart          ← nuevo
  ui/core/app_router.dart                    ← ruta /cargando
```

## Un estado más en la sesión

Hasta ahora la sesión tenía dos estados: activa o no activa. Mientras se comprueba lo guardado no sabemos todavía cuál de los dos es, así que añadimos un tercero: **comprobando**.

`lib/ui/core/view_models/sesion_viewmodel.dart` (archivo completo)

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/usuario.dart';
import '../../../domain/repositories/sesion_repository.dart';

class SesionViewModel extends ChangeNotifier {
  SesionViewModel(this._sesiones);

  final SesionRepository _sesiones;
  Usuario? _usuario;
  bool _comprobando = true;

  Usuario? get usuario => _usuario;
  bool get activa => _usuario != null;

  /// `true` hasta que termina `restaurar()`.
  bool get comprobando => _comprobando;

  Future<void> iniciarSesion(Usuario usuario) async {
    _usuario = usuario;
    notifyListeners();
    await _sesiones.guardar(usuario);
  }

  Future<void> cerrarSesion() async {
    _usuario = null;
    notifyListeners();
    await _sesiones.borrar();
  }

  /// Recupera la sesión guardada, si existe. Se llama una vez al arrancar.
  Future<void> restaurar() async {
    try {
      _usuario = await _sesiones.restaurar();
    } catch (e) {
      debugPrint('No se ha podido restaurar la sesión: $e');
    } finally {
      _comprobando = false;
      notifyListeners();
    }
  }
}
```

- **`_comprobando` empieza en `true`.** Desde el primer momento, el router sabe que todavía no puede decidir.
- **`finally`** se ejecuta siempre. Si la lectura falla, la sesión queda sin restaurar, pero `comprobando` pasa a `false` igualmente: la aplicación continúa sin sesión, y si el destino es protegido pide el acceso. Sin él, la pantalla de carga no desaparecería nunca.
- **`notifyListeners()`** avisa al router, que ya escucha a la sesión con `refreshListenable`.

## La regla de `redirect`

La política de acceso sigue siendo una función pura. Añadimos la ruta de carga y una regla que va **antes** que las demás:

`lib/ui/core/redireccion_sesion.dart` (archivo completo)

```dart
const rutaPlantillas = '/plantillas';
const rutaLogin = '/login';
const rutaMisMemes = '/mis-memes';
const rutaCargando = '/cargando';

/// Rutas que exigen sesión. Para proteger otra, basta con añadirla aquí.
const rutasProtegidas = {rutaMisMemes};

/// Quita la barra final para que `/mis-memes/` y `/mis-memes` se traten igual.
String _normalizar(String path) =>
    path.length > 1 && path.endsWith('/')
    ? path.substring(0, path.length - 1)
    : path;

bool esRutaProtegida(Uri ubicacion) =>
    rutasProtegidas.contains(_normalizar(ubicacion.path));

/// Destino tras el login. Solo acepta rutas protegidas internas;
/// cualquier otro valor lleva a Mis memes.
String destinoTrasLogin(String? from) {
  final uri = Uri.tryParse(from ?? '');
  if (uri != null &&
      !uri.hasScheme &&
      !uri.hasAuthority &&
      uri.fragment.isEmpty &&
      esRutaProtegida(uri)) {
    return uri.toString();
  }
  return rutaMisMemes;
}

/// Destino al terminar la carga. Solo acepta rutas internas.
String destinoTrasCarga(String? desde) {
  final uri = Uri.tryParse(desde ?? '');
  if (uri != null &&
      !uri.hasScheme &&
      !uri.hasAuthority &&
      uri.path.startsWith('/') &&
      _normalizar(uri.path) != rutaCargando) {
    return uri.toString();
  }
  return rutaPlantillas;
}

/// Política de acceso: devuelve otra ubicación o `null` para continuar.
String? redireccionSesion({
  required bool comprobando,
  required bool sesionActiva,
  required Uri ubicacion,
}) {
  final enCarga = _normalizar(ubicacion.path) == rutaCargando;
  if (comprobando) {
    if (enCarga) return null;
    return Uri(
      path: rutaCargando,
      queryParameters: {'desde': ubicacion.toString()},
    ).toString();
  }
  if (enCarga) return destinoTrasCarga(ubicacion.queryParameters['desde']);
  if (!sesionActiva && esRutaProtegida(ubicacion)) {
    return Uri(
      path: rutaLogin,
      queryParameters: {'from': ubicacion.toString()},
    ).toString();
  }
  if (sesionActiva && _normalizar(ubicacion.path) == rutaLogin) {
    return destinoTrasLogin(ubicacion.queryParameters['from']);
  }
  return null;
}
```

Las reglas nuevas, en palabras:

1. **Mientras se comprueba** → ve a `/cargando` y guarda en `desde` adónde querías ir. Si ya estás en `/cargando`, quédate: devolver otra vez la misma ruta provocaría un bucle de redirecciones.
2. **Comprobación terminada y en `/cargando`** → ve a la ubicación guardada en `desde`. Si es `/mis-memes` y no hay sesión, `redirect` se vuelve a ejecutar sobre esa ubicación y la regla de siempre lleva al login.

`destinoTrasCarga` no se fía de `desde`, por la misma razón que `destinoTrasLogin`: cualquiera puede escribirlo en la dirección.

## La pantalla de carga

`lib/ui/core/ui/cargando_pantalla.dart`

```dart
import 'package:flutter/material.dart';

class CargandoPantalla extends StatelessWidget {
  const CargandoPantalla({super.key});

  @override
  Widget build(BuildContext context) => const Scaffold(
    body: Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          CircularProgressIndicator(),
          SizedBox(height: 16),
          Text('Preparando MemeLab…'),
        ],
      ),
    ),
  );
}
```

En `app_router.dart`, añade la ruta al principio de `routes` y pasa el estado nuevo a `redireccionSesion`:

`lib/ui/core/app_router.dart` (fragmentos; añade `import 'ui/cargando_pantalla.dart';`)

```dart
  redirect: (context, state) => redireccionSesion(
    comprobando: sesion.comprobando,
    sesionActiva: sesion.activa,
    ubicacion: state.uri,
  ),
  routes: [
    GoRoute(path: '/', redirect: (context, state) => rutaPlantillas),
    GoRoute(
      path: rutaCargando,
      name: 'cargando',
      builder: (context, state) => const CargandoPantalla(),
    ),
    // ... el resto de rutas, sin cambios
  ],
```

## Arrancar sin esperar

En `main.dart`, quita el `await` de `restaurar()` y su `try` / `catch` (ahora el error lo gestiona el ViewModel), y llama a `restaurar()` **después** de `runApp`:

`lib/main.dart` (la función `main`; las importaciones no cambian)

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  const repository = MemesLocalRepository(MemesLocalService());
  final sesion = SesionViewModel(
    SesionSeguraRepository(SesionGuardadaService(), repository),
  );
  final ajustes = AjustesPreferenciasRepository(PreferenciasService());
  final tema = TemaViewModel(ajustes);
  await tema.cargar();
  final router = crearRouter(
    repository: repository,
    sesion: sesion,
    ajustes: ajustes,
    tema: tema,
  );
  runApp(AplicacionMemeLab(router: router, tema: tema));
  sesion.restaurar();
}
```

El tema se sigue esperando antes de `runApp`, porque la pantalla de carga ya debe dibujarse con los colores elegidos, y leer una preferencia dura unos milisegundos. La sesión, en cambio, puede tardar: `runApp` dibuja enseguida `/cargando` y, cuando `restaurar()` termina, el router lleva a su destino.

Cuando la sesión se compruebe contra la [base de datos local](../../base-de-datos/), `restaurar()` abrirá también la base de datos, porque es la primera consulta. La pantalla de carga cubrirá las dos esperas sin cambiar nada.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Con una sesión iniciada, cambiar temporalmente `espera` del servicio a 3 segundos y volver a ejecutar la aplicación | Se ve «Preparando MemeLab…» unos segundos y después las plantillas. Devuelve después el valor a 800 ms. |
| Entrar, cerrar la aplicación y volver a abrirla | Pantalla de carga y después las plantillas; Mis memes se abre sin pedir el acceso. |
| Cambiar temporalmente `initialLocation: rutaMisMemes` en `crearRouter` y arrancar con sesión guardada | Pantalla de carga y después Mis memes, no el login. |
| Con el mismo cambio, arrancar sin sesión guardada | Pantalla de carga y después el login con `from=/mis-memes`. Devuelve después `initialLocation` a `rutaPlantillas`. |
| Pulsar un botón temporal que llame a `context.go('/cargando?desde=https://otra.web')` | Lleva a las plantillas. |

## Errores habituales

- **No llamar nunca a `restaurar()`.** `comprobando` se queda en `true` y la aplicación no sale de la pantalla de carga.
- **Olvidar `refreshListenable: sesion`.** La sesión termina de comprobarse, pero el router no se entera y no redirige.
- **Redirigir a `/cargando` estando ya en `/cargando`.** go_router detecta el bucle y muestra un error de demasiadas redirecciones. Por eso la primera regla devuelve `null` en ese caso.
- **Poner el `notifyListeners()` final dentro del `try`.** Si la lectura falla, nadie avisa al router y la carga no termina. Va en `finally`.

Continúa con [Base de datos local](../../base-de-datos/).
