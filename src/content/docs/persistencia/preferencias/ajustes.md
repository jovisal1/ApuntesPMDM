---
title: "Recordar un ajuste"
sidebar:
  order: 2
---

Empezaremos por el interruptor **Mostrar consejos** de Ayuda. Ahora su valor vive en una variable de la pantalla y vuelve a `false` cada vez que se abre la aplicación. Al terminar esta página, se conservará.

Seguiremos la misma organización que con los datos: el **servicio** es el único que conoce `shared_preferences`, el **repositorio** cumple un contrato del dominio y el **ViewModel** decide qué mostrar.

## El servicio de preferencias

`lib/data/services/preferencias_service.dart`

```dart
import 'package:shared_preferences/shared_preferences.dart';

class PreferenciasService {
  PreferenciasService({SharedPreferencesAsync? preferencias})
    : _preferencias = preferencias ?? SharedPreferencesAsync();

  final SharedPreferencesAsync _preferencias;

  static const _claveConsejos = 'mostrar_consejos';
  static const _claveBusqueda = 'ultima_busqueda_talleres';

  Future<bool> leerMostrarConsejos() async =>
      await _preferencias.getBool(_claveConsejos) ?? false;

  Future<void> guardarMostrarConsejos(bool valor) =>
      _preferencias.setBool(_claveConsejos, valor);

  Future<String> leerUltimaBusqueda() async =>
      await _preferencias.getString(_claveBusqueda) ?? '';

  Future<void> guardarUltimaBusqueda(String valor) =>
      _preferencias.setString(_claveBusqueda, valor);
}
```

- **Las claves son constantes.** Si escribiéramos `'mostrar_consejos'` en varios sitios, una errata crearía otra preferencia distinta sin que nada fallara. Con una constante privada, la clave solo se escribe una vez.
- **`getBool` devuelve `bool?`.** La primera vez que se abre la aplicación no hay ningún valor guardado y el resultado es `null`. Con `?? false` decidimos el valor por defecto.
- **`setBool` y `setString` devuelven `Future<void>`.** La escritura termina más tarde; quien la llame puede esperarla con `await` si necesita saber que ya se ha guardado.
- El constructor acepta un `SharedPreferencesAsync` opcional. En la aplicación no lo pasamos; en las pruebas permitiría usar uno simulado.

## El contrato y el repositorio

El contrato describe los ajustes que la aplicación puede leer y guardar, sin mencionar el paquete.

`lib/domain/repositories/ajustes_repository.dart`

```dart
abstract class AjustesRepository {
  Future<bool> leerMostrarConsejos();
  Future<void> guardarMostrarConsejos(bool valor);
  Future<String> leerUltimaBusqueda();
  Future<void> guardarUltimaBusqueda(String valor);
}
```

`lib/data/repositories/ajustes_preferencias_repository.dart`

```dart
import '../../domain/repositories/ajustes_repository.dart';
import '../services/preferencias_service.dart';

class AjustesPreferenciasRepository implements AjustesRepository {
  const AjustesPreferenciasRepository(this._servicio);

  final PreferenciasService _servicio;

  @override
  Future<bool> leerMostrarConsejos() => _servicio.leerMostrarConsejos();

  @override
  Future<void> guardarMostrarConsejos(bool valor) =>
      _servicio.guardarMostrarConsejos(valor);

  @override
  Future<String> leerUltimaBusqueda() => _servicio.leerUltimaBusqueda();

  @override
  Future<void> guardarUltimaBusqueda(String valor) =>
      _servicio.guardarUltimaBusqueda(valor.trim());
}
```

Aquí el repositorio casi solo delega, porque los ajustes no necesitan conversión. Aun así, lo mantenemos: las pantallas dependerán del contrato y no del paquete, y si mañana los ajustes se guardaran en el servidor, solo cambiaría esta clase.

## El ViewModel de Ayuda

`lib/ui/navegacion_avanzada/view_models/ayuda_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/repositories/ajustes_repository.dart';

class AyudaViewModel extends ChangeNotifier {
  AyudaViewModel(this._ajustes);

  final AjustesRepository _ajustes;
  bool _mostrarConsejos = false;
  bool _cargando = true;
  bool _desechado = false;

  bool get mostrarConsejos => _mostrarConsejos;
  bool get cargando => _cargando;

  Future<void> cargar() async {
    try {
      _mostrarConsejos = await _ajustes.leerMostrarConsejos();
    } catch (e) {
      // Si no se puede leer, seguimos con el valor por defecto.
      debugPrint('No se han podido leer los ajustes: $e');
    } finally {
      _cargando = false;
      if (!_desechado) notifyListeners();
    }
  }

  Future<void> cambiarMostrarConsejos(bool valor) async {
    _mostrarConsejos = valor;
    notifyListeners();
    await _ajustes.guardarMostrarConsejos(valor);
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

En `cambiarMostrarConsejos`, el ViewModel **actualiza primero la pantalla y después guarda**. El interruptor responde al instante y la escritura termina en segundo plano. Para un ajuste como este es lo más cómodo; para una operación importante, como confirmar una reserva, esperaríamos a que terminara antes de dar el cambio por hecho.

## La pantalla de Ayuda

La pantalla recibe el repositorio de ajustes, crea su ViewModel en `initState` y lo libera en `dispose`, igual que el listado de talleres.

`lib/ui/navegacion_avanzada/ui/ayuda_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../domain/repositories/ajustes_repository.dart';
import '../view_models/ayuda_viewmodel.dart';

class AyudaPantalla extends StatefulWidget {
  const AyudaPantalla({super.key, required this.ajustes});

  final AjustesRepository ajustes;

  @override
  State<AyudaPantalla> createState() => _AyudaPantallaState();
}

class _AyudaPantallaState extends State<AyudaPantalla> {
  late final AyudaViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = AyudaViewModel(widget.ajustes)..cargar();
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: const Text('Ayuda'),
      actions: [
        IconButton(
          tooltip: 'Catálogo',
          icon: const Icon(Icons.home_outlined),
          onPressed: () => context.go('/'),
        ),
      ],
    ),
    body: ListenableBuilder(
      listenable: _viewModel,
      builder: (context, _) => ListView(
        children: [
          SwitchListTile(
            title: const Text('Mostrar consejos'),
            value: _viewModel.mostrarConsejos,
            onChanged: _viewModel.cargando ? null : _viewModel.cambiarMostrarConsejos,
          ),
          if (_viewModel.mostrarConsejos)
            const Padding(
              padding: EdgeInsets.all(16),
              child: Text('Elige un taller para consultar su detalle.'),
            ),
        ],
      ),
    ),
  );
}
```

Mientras se lee la preferencia, `onChanged` vale `null` y el interruptor aparece desactivado. Así el usuario no puede cambiarlo antes de conocer su valor guardado. La lectura es tan rápida que normalmente no se aprecia.

## Conectar el repositorio

`main.dart` crea el repositorio de ajustes una sola vez y lo pasa al router, igual que el de inscripciones:

```dart
final ajustes = AjustesPreferenciasRepository(PreferenciasService());
final router = crearRouter(repository, sesion, ajustes);
```

En `app_router.dart`, añade el parámetro `AjustesRepository ajustes` a `crearRouter` y pásalo en la ruta `/ayuda` de la rama de la barra inferior. Quita el `const`, porque ahora el widget recibe un objeto creado al arrancar:

```dart
builder: (context, state) => AyudaPantalla(ajustes: ajustes),
```

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Activar **Mostrar consejos** y volver al catálogo | Al abrir Ayuda de nuevo, el interruptor sigue activado. |
| Activar el interruptor, cerrar la aplicación por completo y volver a abrirla | Sigue activado. |
| Desactivarlo y reiniciar | Aparece desactivado. |
| Desinstalar la aplicación e instalarla de nuevo (sin copia de seguridad de Android activa, o con `allowBackup="false"`) | Vuelve al valor por defecto: desactivado. |

Continúa con [Recordar el último filtro](../ultimo-filtro/).
