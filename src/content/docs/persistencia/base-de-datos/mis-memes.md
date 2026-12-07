---
title: "Guardar y mostrar tus memes"
sidebar:
  order: 5
---

Ya podemos guardar memes en la base de datos; falta que el usuario pueda hacerlo desde la aplicación. Al terminar esta página:

- El editor tendrá el botón **Guardar en Mis memes**, o **Entra para guardar tus memes** si no hay sesión.
- **Mis memes** mostrará la colección del usuario con su estado de carga, vacío y error.
- Cada meme tendrá un botón para borrarlo, con confirmación.

## Un ViewModel compartido

Hasta ahora, cada pantalla creaba su propio ViewModel en `initState`. Aquí eso no basta: el editor **añade** memes y Mis memes los **muestra**, y las dos están en ramas distintas de la barra inferior. Como `StatefulShellRoute` conserva cada rama, Mis memes no se vuelve a construir al cambiar de pestaña: con un ViewModel propio, seguiría mostrando la lista que cargó la primera vez y el meme recién guardado no aparecería.

La solución es la misma que ya usamos con la sesión y el tema: un ViewModel que se crea una sola vez en `main` y que reciben las dos pantallas. Cuando el editor guarda, el ViewModel vuelve a leer la lista y avisa; Mis memes, que lo escucha, se redibuja.

`lib/ui/core/view_models/coleccion_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/meme.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../estado_carga.dart';

/// Memes del usuario. Lo comparten el editor, que guarda memes nuevos,
/// y Mis memes, que los muestra.
class ColeccionViewModel extends ChangeNotifier {
  ColeccionViewModel(this._repository);

  final MemesRepository _repository;

  String? _usuarioId;
  EstadoCarga _estado = EstadoCarga.cargando;
  List<Meme> _memes = const [];
  bool _guardando = false;

  EstadoCarga get estado => _estado;
  List<Meme> get memes => _memes;
  bool get guardando => _guardando;

  /// Carga los memes del usuario. Si es otro usuario, empieza de cero.
  Future<void> cargar(String usuarioId) async {
    if (usuarioId != _usuarioId) {
      // No avisamos aquí: se llama desde initState, mientras se construye
      // la pantalla, y esa pantalla ya leerá este estado al dibujarse.
      _usuarioId = usuarioId;
      _memes = const [];
      _estado = EstadoCarga.cargando;
    }
    try {
      _memes = await _repository.obtenerMemes(usuarioId);
      _estado = _memes.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (e) {
      debugPrint('No se han podido cargar los memes: $e');
      _estado = EstadoCarga.error;
    }
    notifyListeners();
  }

  /// Vuelve a pasar por `cargando` para que el usuario vea que se reintenta.
  Future<void> reintentar() async {
    final usuarioId = _usuarioId;
    if (usuarioId == null) return;
    _estado = EstadoCarga.cargando;
    notifyListeners();
    await cargar(usuarioId);
  }

  /// Devuelve un mensaje para mostrar al usuario.
  Future<String> guardar({
    required String usuarioId,
    required String plantillaId,
    required String textoSuperior,
    required String textoInferior,
  }) async {
    _guardando = true;
    notifyListeners();
    try {
      final creado = await _repository.guardarMeme(
        usuarioId: usuarioId,
        plantillaId: plantillaId,
        textoSuperior: textoSuperior,
        textoInferior: textoInferior,
      );
      await cargar(usuarioId);
      return creado ? 'Meme guardado en Mis memes' : 'Ya tenías este meme';
    } catch (e) {
      debugPrint('No se ha podido guardar el meme: $e');
      return 'No se ha podido guardar el meme';
    } finally {
      _guardando = false;
      notifyListeners();
    }
  }

  /// Devuelve un mensaje para mostrar al usuario.
  Future<String> borrar(String memeId) async {
    try {
      await _repository.borrarMeme(memeId);
      return 'Meme borrado';
    } catch (e) {
      debugPrint('No se ha podido borrar el meme: $e');
      return 'No se ha podido borrar el meme';
    } finally {
      final usuarioId = _usuarioId;
      if (usuarioId != null) await cargar(usuarioId);
    }
  }
}
```

- **`cargar(usuarioId)`** recibe el usuario, porque el ViewModel vive más que cualquier sesión. Si cambia de usuario, empieza de cero para no mostrar ni un instante los memes de otra persona.
- **No avisa antes del `await`.** `cargar` se llama desde `initState` de Mis memes, mientras Flutter construye la pantalla. Avisar en ese momento redibujaría otros widgets en plena construcción, y Flutter lo impide con un error. La propia pantalla ya leerá el estado `cargando` al dibujarse.
- **Después de guardar o borrar, volvemos a cargar.** La lista que se ve es siempre la que hay en la base de datos, y no una copia que podría desincronizarse.
- **`cargar()` no pasa por `cargando`** cuando ya hay datos: la lista se actualiza sin desaparecer, como la recarga de las plantillas.
- `guardar` y `borrar` devuelven el texto que se mostrará; la pantalla decide cómo mostrarlo.
- No hay `dispose` ni `_desechado`: el ViewModel dura lo mismo que la aplicación.

## El botón del editor

El editor necesita la sesión, para saber quién guarda, y la colección, para guardar. Añade a `DetallePlantillaPantalla` los campos `final SesionViewModel sesion;` y `final ColeccionViewModel coleccion;`, con sus parámetros `required` y sus importaciones, y también `import '../../core/redireccion_sesion.dart';` y `import 'package:go_router/go_router.dart';`.

Después, añade el método `_guardar` al estado de la pantalla:

`lib/ui/plantillas/ui/detalle_plantilla_pantalla.dart` (fragmento)

```dart
Future<void> _guardar() async {
  final usuario = widget.sesion.usuario;
  if (usuario == null) return;
  final mensaje = await widget.coleccion.guardar(
    usuarioId: usuario.id,
    plantillaId: widget.id,
    textoSuperior: _viewModel.textoMeme(_superior.text),
    textoInferior: _viewModel.textoMeme(_inferior.text),
  );
  if (!mounted) return;
  ScaffoldMessenger.of(
    context,
  ).showSnackBar(SnackBar(content: Text(mensaje)));
}
```

Guardamos el texto ya transformado con `textoMeme`: el meme se guarda tal como se ve en la vista previa, y Mis memes no necesita conocer el ajuste de mayúsculas.

En `build`, el `ListenableBuilder` escucha también a la sesión y a la colección, y el botón va al final de la lista del estado `datos`, después del segundo campo de texto:

```dart
listenable: Listenable.merge([
  _viewModel,
  _superior,
  _inferior,
  widget.sesion,
  widget.coleccion,
]),
```

```dart
const SizedBox(height: 8),
if (widget.sesion.activa)
  FilledButton.icon(
    onPressed:
        widget.coleccion.guardando ||
            (_superior.text.trim().isEmpty &&
                _inferior.text.trim().isEmpty)
        ? null
        : _guardar,
    icon: widget.coleccion.guardando
        ? const SizedBox.square(
            dimension: 18,
            child: CircularProgressIndicator(strokeWidth: 2),
          )
        : const Icon(Icons.save_alt),
    label: const Text('Guardar en Mis memes'),
  )
else
  OutlinedButton.icon(
    onPressed: () => context.go(rutaMisMemes),
    icon: const Icon(Icons.login),
    label: const Text('Entra para guardar tus memes'),
  ),
```

- **El botón se desactiva** mientras guarda y mientras los dos textos están vacíos: un meme sin texto no tiene gracia.
- **Sin sesión**, el botón lleva a Mis memes, que a su vez lleva al login. Al entrar, el usuario vuelve a Mis memes y puede regresar a la pestaña Plantillas.

## La pantalla Mis memes

`MisMemesPantalla` recibe la colección y pide los memes del usuario al crearse.

`lib/ui/mis_memes/ui/mis_memes_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/models/meme.dart';
import '../../../domain/models/usuario.dart';
import '../../core/estado_carga.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../../core/ui/meme_vista.dart';
import '../../core/view_models/coleccion_viewmodel.dart';

class MisMemesPantalla extends StatefulWidget {
  const MisMemesPantalla({
    super.key,
    required this.coleccion,
    required this.usuario,
    required this.onSalir,
  });

  final ColeccionViewModel coleccion;
  final Usuario usuario;
  final VoidCallback onSalir;

  @override
  State<MisMemesPantalla> createState() => _MisMemesPantallaState();
}

class _MisMemesPantallaState extends State<MisMemesPantalla> {
  ColeccionViewModel get _viewModel => widget.coleccion;

  @override
  void initState() {
    super.initState();
    _viewModel.cargar(widget.usuario.id);
  }

  void _avisar(String mensaje) {
    if (!mounted) return;
    ScaffoldMessenger.of(
      context,
    ).showSnackBar(SnackBar(content: Text(mensaje)));
  }

  Future<void> _borrar(Meme meme) async {
    final confirmar = await showDialog<bool>(
      context: context,
      builder: (dialogContext) => AlertDialog(
        title: const Text('¿Borrar el meme?'),
        content: Text(
          'Desaparecerá de tu colección el meme de ${meme.plantilla.nombre}.',
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(dialogContext).pop(false),
            child: const Text('Conservar'),
          ),
          FilledButton(
            onPressed: () => Navigator.of(dialogContext).pop(true),
            child: const Text('Borrar meme'),
          ),
        ],
      ),
    );
    if (confirmar != true) return;
    _avisar(await _viewModel.borrar(meme.id));
  }

  String _fecha(DateTime f) => '${f.day}/${f.month}/${f.year}';

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: Text('Memes de @${widget.usuario.apodo}'),
      actions: [
        IconButton(
          tooltip: 'Cerrar sesión',
          icon: const Icon(Icons.logout),
          onPressed: widget.onSalir,
        ),
      ],
    ),
    body: ListenableBuilder(
      listenable: _viewModel,
      builder: (context, _) => switch (_viewModel.estado) {
        EstadoCarga.cargando => const Center(
          child: CircularProgressIndicator(),
        ),
        EstadoCarga.vacio => const EstadoVacio(
          icono: Icons.sentiment_satisfied_alt,
          mensaje:
              'Todavía no tienes memes. Elige una plantilla y crea el primero.',
        ),
        EstadoCarga.error => EstadoError(
          mensaje: 'No se han podido cargar tus memes.',
          onReintentar: _viewModel.reintentar,
        ),
        EstadoCarga.datos => ListView(
          padding: const EdgeInsets.all(16),
          children: [
            for (final meme in _viewModel.memes)
              Card(
                clipBehavior: Clip.antiAlias,
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.stretch,
                  children: [
                    MemeVista(
                      imagenUrl: meme.plantilla.imagenUrl,
                      textoSuperior: meme.textoSuperior,
                      textoInferior: meme.textoInferior,
                    ),
                    ListTile(
                      title: Text(meme.plantilla.nombre),
                      subtitle: Text('Creado el ${_fecha(meme.fecha)}'),
                      trailing: IconButton(
                        tooltip: 'Borrar meme',
                        icon: const Icon(Icons.delete_outline),
                        onPressed: () => _borrar(meme),
                      ),
                    ),
                  ],
                ),
              ),
          ],
        ),
      },
    ),
  );
}
```

- **El getter `_viewModel`** solo da un nombre corto a `widget.coleccion`. La pantalla no crea el ViewModel ni lo libera en `dispose`: no es suyo.
- **`Card` con `Clip.antiAlias`** recorta la imagen con las esquinas redondeadas de la tarjeta.
- **La fecha se escribe como día/mes/año** a partir de los campos de `DateTime`. Flutter también puede formatear fechas con `MaterialLocalizations`, pero mientras la aplicación no configure la localización en español, las escribe en inglés.
- **Borrar pide confirmación**, con etiquetas que dicen la consecuencia, como en [Diálogos](../../../formularis-i-navegacio/navegacion/dialogos/).

## Conectar la colección

En `main.dart`, crea la colección después del repositorio y pásala al router:

`lib/main.dart` (fragmento; añade la importación de `coleccion_viewmodel.dart`)

```dart
final coleccion = ColeccionViewModel(repository);
final router = crearRouter(
  repository: repository,
  sesion: sesion,
  ajustes: ajustes,
  tema: tema,
  coleccion: coleccion,
);
```

En `app_router.dart`, añade el parámetro `required ColeccionViewModel coleccion` a `crearRouter` y pásalo a las dos pantallas:

`lib/ui/core/app_router.dart` (fragmentos)

```dart
// Ruta :id
builder: (context, state) => DetallePlantillaPantalla(
  repository: repository,
  ajustes: ajustes,
  sesion: sesion,
  coleccion: coleccion,
  id: state.pathParameters['id']!,
),

// Ruta /mis-memes
return MisMemesPantalla(
  coleccion: coleccion,
  usuario: usuario,
  onSalir: sesion.cerrarSesion,
);
```

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Sin sesión, abrir una plantilla | El botón dice **Entra para guardar tus memes** y lleva al login. |
| Entrar con Ana y abrir Mis memes | «Todavía no tienes memes…». |
| Crear un meme con Futurama Fry y pulsar **Guardar en Mis memes** | Aparece «Meme guardado en Mis memes»; en la pestaña Mis memes está el meme con «Creado el» y la fecha de hoy. |
| Pulsar otra vez **Guardar en Mis memes** sin cambiar el texto | «Ya tenías este meme» y la lista no cambia. |
| Cerrar la aplicación por completo y volver a abrir Mis memes | El meme sigue ahí. |
| Crear un segundo meme | Aparece el primero de la lista: el más reciente va arriba. |
| Cerrar sesión y entrar con Pau | Su lista está vacía: no ve los memes de Ana. |
| Borrar un meme y elegir **Conservar** | No cambia nada. |
| Borrarlo y confirmar | Desaparece de la lista y no vuelve al reiniciar. |

Continúa con [Versiones y migraciones](../migraciones/).
