---
title: "Recordar un ajuste"
sidebar:
  order: 2
---

Empezaremos por el interruptor **Texto en mayúsculas** de Ajustes. Ahora su valor vive en una variable de la pantalla, vuelve a estar activado cada vez que se abre la aplicación y el editor ni siquiera lo consulta. Al terminar esta página, se conservará y el editor escribirá como el usuario haya elegido.

Seguiremos la misma organización que con los datos: el **servicio** es el único que conoce `shared_preferences`, el **repositorio** cumple un contrato del dominio y los **ViewModels** deciden qué mostrar.

## El servicio de preferencias

`lib/data/services/preferencias_service.dart`

```dart
import 'package:shared_preferences/shared_preferences.dart';

class PreferenciasService {
  PreferenciasService({SharedPreferencesAsync? preferencias})
    : _preferencias = preferencias ?? SharedPreferencesAsync();

  final SharedPreferencesAsync _preferencias;

  static const _claveMayusculas = 'texto_mayusculas';
  static const _claveBusqueda = 'ultima_busqueda_plantillas';

  Future<bool> leerMayusculas() async =>
      await _preferencias.getBool(_claveMayusculas) ?? true;

  Future<void> guardarMayusculas(bool valor) =>
      _preferencias.setBool(_claveMayusculas, valor);

  Future<String> leerUltimaBusqueda() async =>
      await _preferencias.getString(_claveBusqueda) ?? '';

  Future<void> guardarUltimaBusqueda(String valor) =>
      _preferencias.setString(_claveBusqueda, valor);
}
```

- **Las claves son constantes.** Si escribiéramos `'texto_mayusculas'` en varios sitios, una errata crearía otra preferencia distinta sin que nada fallara. Con una constante privada, la clave solo se escribe una vez.
- **`getBool` devuelve `bool?`.** La primera vez que se abre la aplicación no hay ningún valor guardado y el resultado es `null`. Con `?? true` decidimos el valor por defecto: mayúsculas, como en los memes clásicos.
- **`setBool` y `setString` devuelven `Future<void>`.** La escritura termina más tarde; quien la llame puede esperarla con `await` si necesita saber que ya se ha guardado.
- El constructor acepta un `SharedPreferencesAsync` opcional. En la aplicación no lo pasamos; en las pruebas permitiría usar uno simulado.

La búsqueda la usaremos en la página siguiente; la dejamos ya preparada.

## El contrato y el repositorio

El contrato describe los ajustes que la aplicación puede leer y guardar, sin mencionar el paquete.

`lib/domain/repositories/ajustes_repository.dart`

```dart
abstract class AjustesRepository {
  Future<bool> leerMayusculas();
  Future<void> guardarMayusculas(bool valor);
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
  Future<bool> leerMayusculas() => _servicio.leerMayusculas();

  @override
  Future<void> guardarMayusculas(bool valor) =>
      _servicio.guardarMayusculas(valor);

  @override
  Future<String> leerUltimaBusqueda() => _servicio.leerUltimaBusqueda();

  @override
  Future<void> guardarUltimaBusqueda(String valor) =>
      _servicio.guardarUltimaBusqueda(valor.trim());
}
```

Aquí el repositorio casi solo delega, porque los ajustes no necesitan conversión. Aun así, lo mantenemos: las pantallas dependerán del contrato y no del paquete, y si mañana los ajustes se guardaran en el servidor, solo cambiaría esta clase.

## El ViewModel de Ajustes

`lib/ui/ajustes/view_models/ajustes_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/repositories/ajustes_repository.dart';

class AjustesViewModel extends ChangeNotifier {
  AjustesViewModel(this._ajustes);

  final AjustesRepository _ajustes;
  bool _mayusculas = true;
  bool _cargando = true;
  bool _desechado = false;

  bool get mayusculas => _mayusculas;
  bool get cargando => _cargando;

  Future<void> cargar() async {
    try {
      _mayusculas = await _ajustes.leerMayusculas();
    } catch (e) {
      // Si no se puede leer, seguimos con el valor por defecto.
      debugPrint('No se han podido leer los ajustes: $e');
    } finally {
      _cargando = false;
      if (!_desechado) notifyListeners();
    }
  }

  Future<void> cambiarMayusculas(bool valor) async {
    _mayusculas = valor;
    notifyListeners();
    await _ajustes.guardarMayusculas(valor);
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

En `cambiarMayusculas`, el ViewModel **actualiza primero la pantalla y después guarda**. El interruptor responde al instante y la escritura termina en segundo plano. Para un ajuste como este es lo más cómodo; para una operación importante, como guardar un meme, esperaremos a que termine antes de dar el cambio por hecho.

## La pantalla de Ajustes

La pantalla recibe el repositorio de ajustes, crea su ViewModel en `initState` y lo libera en `dispose`, igual que el listado de plantillas.

`lib/ui/ajustes/ui/ajustes_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/repositories/ajustes_repository.dart';
import '../view_models/ajustes_viewmodel.dart';

class AjustesPantalla extends StatefulWidget {
  const AjustesPantalla({super.key, required this.ajustes});

  final AjustesRepository ajustes;

  @override
  State<AjustesPantalla> createState() => _AjustesPantallaState();
}

class _AjustesPantallaState extends State<AjustesPantalla> {
  late final AjustesViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = AjustesViewModel(widget.ajustes)..cargar();
  }

  @override
  void dispose() {
    _viewModel.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Ajustes')),
    body: ListenableBuilder(
      listenable: _viewModel,
      builder: (context, _) => ListView(
        children: [
          SwitchListTile(
            title: const Text('Texto en mayúsculas'),
            subtitle: const Text('Como en los memes clásicos'),
            value: _viewModel.mayusculas,
            onChanged: _viewModel.cargando
                ? null
                : _viewModel.cambiarMayusculas,
          ),
        ],
      ),
    ),
  );
}
```

Mientras se lee la preferencia, `onChanged` vale `null` y el interruptor aparece desactivado. Así el usuario no puede cambiarlo antes de conocer su valor guardado. La lectura es tan rápida que normalmente no se aprecia.

## El editor usa el ajuste

El ajuste solo tiene sentido si el editor lo respeta. El ViewModel del editor recibirá también el repositorio de ajustes y leerá el valor al cargar la plantilla:

`lib/ui/plantillas/view_models/detalle_plantilla_viewmodel.dart` (archivo completo)

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/plantilla.dart';
import '../../../domain/repositories/ajustes_repository.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../../core/estado_carga.dart';

class DetallePlantillaViewModel extends ChangeNotifier {
  DetallePlantillaViewModel(this._repository, this._ajustes, this.id);

  final MemesRepository _repository;
  final AjustesRepository _ajustes;

  /// Identificador recibido en la URL (`/plantillas/:id`).
  final String id;

  EstadoCarga _estado = EstadoCarga.cargando;
  Plantilla? _plantilla;
  bool _mayusculas = true;
  bool _desechado = false;

  EstadoCarga get estado => _estado;
  Plantilla? get plantilla => _plantilla;

  /// Aplica el ajuste de mayúsculas al texto escrito.
  String textoMeme(String texto) =>
      _mayusculas ? texto.trim().toUpperCase() : texto.trim();

  Future<void> cargar() async {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    try {
      final plantillas = await _repository.obtenerPlantillas();
      _plantilla = plantillas.where((p) => p.id == id).firstOrNull;
      _estado = _plantilla == null ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (_) {
      _estado = EstadoCarga.error;
    }
    try {
      _mayusculas = await _ajustes.leerMayusculas();
    } catch (e) {
      debugPrint('No se ha podido leer el ajuste: $e');
    }
    if (!_desechado) notifyListeners();
  }

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

- **Dos `try` separados.** Si falla la lectura del ajuste, la plantilla se muestra igualmente con el valor por defecto. Un ajuste no es motivo para dejar el editor en estado de error.
- **`textoMeme`** ya no convierte siempre: depende de `_mayusculas`.

En la pantalla del editor, añade el campo `final AjustesRepository ajustes;` con su parámetro `required this.ajustes`, importa `ajustes_repository.dart` y pásalo al crear el ViewModel:

`lib/ui/plantillas/ui/detalle_plantilla_pantalla.dart` (fragmento)

```dart
DetallePlantillaViewModel _crearViewModel() =>
    DetallePlantillaViewModel(widget.repository, widget.ajustes, widget.id);
```

Gracias a `_crearViewModel()`, es el único sitio donde cambia la creación del ViewModel.

## Conectar el repositorio

`main.dart` crea el repositorio de ajustes una sola vez y lo pasa al router:

`lib/main.dart` (fragmento; añade las importaciones de `AjustesPreferenciasRepository` y `PreferenciasService`)

```dart
final ajustes = AjustesPreferenciasRepository(PreferenciasService());
final router = crearRouter(
  repository: repository,
  sesion: sesion,
  ajustes: ajustes,
);
```

En `app_router.dart`, añade el parámetro `required AjustesRepository ajustes` a `crearRouter` (con su importación) y pásalo a las dos pantallas que lo necesitan. En Ajustes, quita el `const`, porque ahora el widget recibe un objeto creado al arrancar:

`lib/ui/core/app_router.dart` (fragmentos)

```dart
// Ruta :id
builder: (context, state) => DetallePlantillaPantalla(
  repository: repository,
  ajustes: ajustes,
  id: state.pathParameters['id']!,
),

// Ruta /ajustes
builder: (context, state) => AjustesPantalla(ajustes: ajustes),
```

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Desactivar **Texto en mayúsculas** y abrir una plantilla | El editor escribe el texto tal como lo tecleas. |
| Cerrar la aplicación por completo y volver a abrir Ajustes | El interruptor sigue desactivado. |
| Activarlo y reiniciar | Aparece activado y el editor vuelve a escribir en mayúsculas. |
| Con el editor abierto, cambiar el ajuste en la pestaña Ajustes y volver | El editor abierto conserva el valor que leyó al abrirse; al abrir otra plantilla, usa el nuevo. |
| Desinstalar la aplicación e instalarla de nuevo (sin copia de seguridad de Android activa, o con `allowBackup="false"`) | Vuelve al valor por defecto: activado. |

Continúa con [Recordar el último filtro](../ultimo-filtro/).
