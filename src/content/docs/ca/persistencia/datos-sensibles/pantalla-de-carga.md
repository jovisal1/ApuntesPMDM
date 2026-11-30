---
title: "Una pantalla de càrrega en arrancar"
sidebar:
  order: 4
---

Ara `main` espera `restaurar()` abans de cridar `runApp`. Mentrestant, l’usuari només veu la pantalla d’inici nativa, quieta, sense cap explicació. Amb el servici simulat són menys de dos segons, però quan la sessió es comprove contra una base de dades o un servidor l’espera pot allargar-se, i una aplicació que no mostra res pareix penjada.

En esta pàgina arrancarem l’aplicació **de seguida** i mostrarem una pantalla de càrrega pròpia mentre es comprova la sessió. El repte és que el router no decidisca encara on anar: si ho fera, `/cuenta` portaria al login encara que hi haguera una sessió guardada.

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

Fins ara la sessió tenia dos estats: activa o no activa. Mentre es comprova el que s’ha guardat encara no sabem quin dels dos és, així que n’afegim un tercer: **comprobando**.

`lib/ui/core/view_models/sesion_viewmodel.dart` (fragments)

```dart
  bool _comprobando = true;

  /// `true` hasta que termina `restaurar()`.
  bool get comprobando => _comprobando;

  /// Recupera la sesión guardada, si existe. Se llama una vez al arrancar.
  Future<void> restaurar() async {
    try {
      _acceso = await _sesiones.restaurar();
    } catch (e) {
      debugPrint('No se ha podido restaurar la sesión: $e');
    } finally {
      _comprobando = false;
      notifyListeners();
    }
  }
```

- **`_comprobando` comença en `true`.** Des del primer moment, el router sap que encara no pot decidir.
- **`finally`** s’executa sempre. Si la lectura falla, la sessió queda sense restaurar, però `comprobando` passa a `false` igualment: l’aplicació continua sense sessió, i si la destinació és protegida demana l’accés. Sense això, la pantalla de càrrega no desapareixeria mai.
- **`notifyListeners()`** avisa el router, que ja escolta la sessió amb `refreshListenable`.

## La regla de `redirect`

La política d’accés continua sent una funció pura. Afegim la ruta de càrrega i una regla que va **abans** que les altres:

`lib/ui/core/redireccion_sesion.dart` (fragments)

```dart
const rutaCargando = '/cargando';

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
  return '/';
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
  // ... las dos reglas de antes, sin cambios
}
```

Les regles noves, en paraules:

1. **Mentre es comprova** → ves a `/cargando` i guarda en `desde` on volies anar. Si ja estàs en `/cargando`, queda-t’hi: tornar una altra vegada la mateixa ruta provocaria un bucle de redireccions.
2. **Comprovació acabada i en `/cargando`** → ves a la ubicació guardada en `desde`. Si és `/cuenta` i no hi ha sessió, `redirect` s’executa de nou sobre eixa ubicació i la regla de sempre porta a Login.

`destinoTrasCarga` no es fia de `desde`, per la mateixa raó que `destinoTrasLogin`: qualsevol pot escriure’l en l’adreça.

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
          Text('Preparando la aplicación…'),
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

`lib/main.dart` (la funció `main`; els imports no canvien)

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final repository = InscripcionesLocalRepository(const InscripcionesLocalService());
  final sesion = SesionViewModel(
    SesionSeguraRepository(SesionGuardadaService(), repository),
  );
  final ajustes = AjustesPreferenciasRepository(PreferenciasService());
  final tema = TemaViewModel(ajustes);
  await tema.cargar();
  final router = crearRouter(repository, sesion, ajustes, tema);
  runApp(AplicacionCatalogo(router: router, tema: tema));
  sesion.restaurar();
}
```

El tema es continua esperant abans de `runApp`, perquè la pantalla de càrrega ja s’ha de dibuixar amb els colors triats, i llegir una preferència dura uns mil·lisegons. La sessió, en canvi, pot tardar: `runApp` dibuixa de seguida `/cargando` i, quan `restaurar()` acaba, el router porta a la destinació.

Quan la sessió es comprove contra la [base de dades local](../../base-de-datos/), `restaurar()` obrirà també la base de dades, perquè és la primera consulta. La pantalla de càrrega cobrirà les dos esperes sense canviar res.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Amb una sessió iniciada, canviar temporalment `espera` del servici a 3 segons i tornar a executar l’aplicació | Es veu «Preparando la aplicación…» uns segons i després el catàleg. Torna després el valor a 800 ms. |
| Iniciar sessió, tancar l’aplicació i tornar-la a obrir | Pantalla de càrrega i després el catàleg; Mi cuenta protegida s’obri sense demanar l’accés. |
| Canviar temporalment `initialLocation: '/cuenta'` en `crearRouter` i arrancar amb sessió guardada | Pantalla de càrrega i després Mi cuenta, no Login. |
| Amb el mateix canvi, arrancar sense sessió guardada | Pantalla de càrrega i després Login amb `from=/cuenta`. Torna després `initialLocation` a `'/'`. |
| Polsar un botó temporal que cride `context.go('/cargando?desde=https://otra.web')` | Porta al catàleg. |

## Errors habituals

- **No cridar mai `restaurar()`.** `comprobando` es queda en `true` i l’aplicació no ix de la pantalla de càrrega.
- **Oblidar `refreshListenable: sesion`.** La sessió acaba de comprovar-se, però el router no se n’assabenta i no redirigix.
- **Redirigir a `/cargando` estant ja en `/cargando`.** go_router detecta el bucle i mostra un error de massa redireccions. Per això la primera regla torna `null` en eixe cas.
- **Posar el `notifyListeners()` final dins del `try`.** Si la lectura falla, ningú no avisa el router i la càrrega no acaba. Va en `finally`.

Continua amb [Base de dades local](../../base-de-datos/).
