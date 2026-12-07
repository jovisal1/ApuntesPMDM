---
title: "Una pantalla de càrrega en arrancar"
sidebar:
  order: 4
---

Ara `main` espera `restaurar()` abans de cridar `runApp`. Mentrestant, l’usuari només veu la pantalla d’inici nativa, quieta, sense cap explicació. Amb el servici simulat és quasi un segon, però quan la sessió es comprove contra una base de dades o un servidor l’espera es pot allargar, i una aplicació que no mostra res pareix penjada.

En esta pàgina arrancarem l’aplicació **de seguida** i mostrarem una pantalla de càrrega pròpia mentre es comprova la sessió. El repte és que el router no decidisca encara on anar: si ho fera, `/mis-memes` portaria al login encara que hi haguera una sessió guardada.

![Arrancada amb pantalla de càrrega: main crida runApp i després restaurar; mentre es comprova, redirect porta a /cargando; en acabar, SesionViewModel avisa, redirect s’executa de nou i porta a la ubicació demanada, que pot acabar en Login si no hi ha sessió.](../../../../../assets/persistencia/arranque-sesion-ca.svg)

Fitxers d’esta pàgina:

```text
lib/
  main.dart                                  ← restaura després de runApp
  ui/core/view_models/sesion_viewmodel.dart  ← estat comprobando
  ui/core/redireccion_sesion.dart            ← regla per a /cargando
  ui/core/ui/cargando_pantalla.dart          ← nou
  ui/core/app_router.dart                    ← ruta /cargando
```

## Un estat més en la sessió

Fins ara la sessió tenia dos estats: activa o no activa. Mentre es comprova el que hi ha guardat encara no sabem quin dels dos és, així que n’afegim un tercer: **comprobando**.

`lib/ui/core/view_models/sesion_viewmodel.dart` (fitxer complet)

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

- **`_comprobando` comença en `true`.** Des del primer moment, el router sap que encara no pot decidir.
- **`finally`** s’executa sempre. Si la lectura falla, la sessió queda sense restaurar, però `comprobando` passa a `false` igualment: l’aplicació continua sense sessió, i si el destí és protegit demana l’accés. Sense això, la pantalla de càrrega no desapareixeria mai.
- **`notifyListeners()`** avisa el router, que ja escolta la sessió amb `refreshListenable`.

## La regla de `redirect`

La política d’accés continua sent una funció pura. Afegim la ruta de càrrega i una regla que va **abans** que les altres:

`lib/ui/core/redireccion_sesion.dart` (fitxer complet)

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

Les regles noves, en paraules:

1. **Mentre es comprova** → ves a `/cargando` i guarda en `desde` on volies anar. Si ja estàs en `/cargando`, queda’t: tornar una altra vegada la mateixa ruta provocaria un bucle de redireccions.
2. **Comprovació acabada i en `/cargando`** → ves a la ubicació guardada en `desde`. Si és `/mis-memes` i no hi ha sessió, `redirect` s’executa de nou sobre eixa ubicació i la regla de sempre porta al login.

`destinoTrasCarga` no es fia de `desde`, per la mateixa raó que `destinoTrasLogin`: qualsevol pot escriure-ho en l’adreça.

## La pantalla de càrrega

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

En `app_router.dart`, afig la ruta al principi de `routes` i passa l’estat nou a `redireccionSesion`:

`lib/ui/core/app_router.dart` (fragments; afig `import 'ui/cargando_pantalla.dart';`)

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

## Arrancar sense esperar

En `main.dart`, lleva l’`await` de `restaurar()` i el seu `try` / `catch` (ara l’error el gestiona el ViewModel), i crida `restaurar()` **després** de `runApp`:

`lib/main.dart` (la funció `main`; les importacions no canvien)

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

El tema es continua esperant abans de `runApp`, perquè la pantalla de càrrega ja s’ha de dibuixar amb els colors triats, i llegir una preferència dura uns mil·lisegons. La sessió, en canvi, pot tardar: `runApp` dibuixa de seguida `/cargando` i, quan `restaurar()` acaba, el router porta al seu destí.

Quan la sessió es comprove contra la [base de dades local](../../base-de-datos/), `restaurar()` obrirà també la base de dades, perquè és la primera consulta. La pantalla de càrrega cobrirà les dos esperes sense canviar res.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Amb una sessió iniciada, canviar temporalment `espera` del servici a 3 segons i tornar a executar l’aplicació | Es veu «Preparando MemeLab…» uns segons i després les plantilles. Torna després el valor a 800 ms. |
| Entrar, tancar l’aplicació i tornar-la a obrir | Pantalla de càrrega i després les plantilles; Mis memes s’obri sense demanar l’accés. |
| Canviar temporalment `initialLocation: rutaMisMemes` en `crearRouter` i arrancar amb sessió guardada | Pantalla de càrrega i després Mis memes, no el login. |
| Amb el mateix canvi, arrancar sense sessió guardada | Pantalla de càrrega i després el login amb `from=/mis-memes`. Torna després `initialLocation` a `rutaPlantillas`. |
| Prémer un botó temporal que cride `context.go('/cargando?desde=https://otra.web')` | Porta a les plantilles. |

## Errors habituals

- **No cridar mai `restaurar()`.** `comprobando` es queda en `true` i l’aplicació no ix de la pantalla de càrrega.
- **Oblidar `refreshListenable: sesion`.** La sessió acaba de comprovar-se, però el router no se n’assabenta i no redirigix.
- **Redirigir a `/cargando` estant ja en `/cargando`.** go_router detecta el bucle i mostra un error de massa redireccions. Per això la primera regla torna `null` en eixe cas.
- **Posar el `notifyListeners()` final dins del `try`.** Si la lectura falla, ningú avisa el router i la càrrega no acaba. Va en `finally`.

Continua amb [Base de dades local](../../base-de-datos/).
