---
title: "Guardar i mostrar els teus mems"
sidebar:
  order: 5
---

Ja podem guardar mems en la base de dades; falta que l’usuari puga fer-ho des de l’aplicació. En acabar esta pàgina:

- L’editor tindrà el botó **Guardar en Mis memes**, o **Entra para guardar tus memes** si no hi ha sessió.
- **Mis memes** mostrarà la col·lecció de l’usuari amb el seu estat de càrrega, buit i error.
- Cada mem tindrà un botó per a esborrar-lo, amb confirmació.

## Un ViewModel compartit

Fins ara, cada pantalla creava el seu propi ViewModel en `initState`. Ací això no és suficient: l’editor **afig** mems i Mis memes els **mostra**, i les dos estan en branques diferents de la barra inferior. Com que `StatefulShellRoute` conserva cada branca, Mis memes no es torna a construir en canviar de pestanya: amb un ViewModel propi, continuaria mostrant la llista que va carregar la primera vegada i el mem acabat de guardar no apareixeria.

La solució és la mateixa que ja vam usar amb la sessió i el tema: un ViewModel que es crea una sola vegada en `main` i que reben les dos pantalles. Quan l’editor guarda, el ViewModel torna a llegir la llista i avisa; Mis memes, que l’escolta, es redibuixa.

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

- **`cargar(usuarioId)`** rep l’usuari, perquè el ViewModel viu més que qualsevol sessió. Si canvia d’usuari, comença de zero per a no mostrar ni un instant els mems d’una altra persona.
- **No avisa abans de l’`await`.** `cargar` es crida des d’`initState` de Mis memes, mentre Flutter construïx la pantalla. Avisar en eixe moment redibuixaria altres widgets en plena construcció, i Flutter ho impedix amb un error. La mateixa pantalla ja llegirà l’estat `cargando` en dibuixar-se.
- **Després de guardar o esborrar, tornem a carregar.** La llista que es veu és sempre la que hi ha en la base de dades, i no una còpia que podria desincronitzar-se.
- **`cargar()` no passa per `cargando`** quan ja hi ha dades: la llista s’actualitza sense desaparéixer, com la recàrrega de les plantilles.
- `guardar` i `borrar` tornen el text que es mostrarà; la pantalla decidix com mostrar-lo.
- No hi ha `dispose` ni `_desechado`: el ViewModel dura el mateix que l’aplicació.

## El botó de l’editor

L’editor necessita la sessió, per a saber qui guarda, i la col·lecció, per a guardar. Afig a `DetallePlantillaPantalla` els camps `final SesionViewModel sesion;` i `final ColeccionViewModel coleccion;`, amb els seus paràmetres `required` i les seues importacions, i també `import '../../core/redireccion_sesion.dart';` i `import 'package:go_router/go_router.dart';`.

Després, afig el mètode `_guardar` a l’estat de la pantalla:

`lib/ui/plantillas/ui/detalle_plantilla_pantalla.dart` (fragment)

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

Guardem el text ja transformat amb `textoMeme`: el mem es guarda tal com es veu en la vista prèvia, i Mis memes no necessita conéixer l’ajust de majúscules.

En `build`, l’`ListenableBuilder` escolta també la sessió i la col·lecció, i el botó va al final de la llista de l’estat `datos`, després del segon camp de text:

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

- **El botó es desactiva** mentre guarda i mentre els dos textos estan buits: un mem sense text no té gràcia.
- **Sense sessió**, el botó porta a Mis memes, que alhora porta al login. En entrar, l’usuari torna a Mis memes i pot tornar a la pestanya Plantillas.

## La pantalla Mis memes

`MisMemesPantalla` rep la col·lecció i demana els mems de l’usuari en crear-se.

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

- **El getter `_viewModel`** només dona un nom curt a `widget.coleccion`. La pantalla no crea el ViewModel ni l’allibera en `dispose`: no és seu.
- **`Card` amb `Clip.antiAlias`** retalla la imatge amb les cantonades arredonides de la targeta.
- **La data s’escriu com a dia/mes/any** a partir dels camps de `DateTime`. Flutter també pot formatar dates amb `MaterialLocalizations`, però mentre l’aplicació no configure la localització en espanyol, les escriu en anglés.
- **Esborrar demana confirmació**, amb etiquetes que diuen la conseqüència, com en [Diàlegs](../../../formularis-i-navegacio/navegacion/dialogos/).

## Connectar la col·lecció

En `main.dart`, crea la col·lecció després del repositori i passa-la al router:

`lib/main.dart` (fragment; afig la importació de `coleccion_viewmodel.dart`)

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

En `app_router.dart`, afig el paràmetre `required ColeccionViewModel coleccion` a `crearRouter` i passa’l a les dos pantalles:

`lib/ui/core/app_router.dart` (fragments)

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

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Sense sessió, obrir una plantilla | El botó diu **Entra para guardar tus memes** i porta al login. |
| Entrar amb Ana i obrir Mis memes | «Todavía no tienes memes…». |
| Crear un mem amb Futurama Fry i prémer **Guardar en Mis memes** | Apareix «Meme guardado en Mis memes»; en la pestanya Mis memes està el mem amb «Creado el» i la data de hui. |
| Prémer una altra vegada **Guardar en Mis memes** sense canviar el text | «Ya tenías este meme» i la llista no canvia. |
| Tancar l’aplicació completament i tornar a obrir Mis memes | El mem continua allí. |
| Crear un segon mem | Apareix el primer de la llista: el més recent va dalt. |
| Tancar sessió i entrar amb Pau | La seua llista està buida: no veu els mems d’Ana. |
| Esborrar un mem i triar **Conservar** | No canvia res. |
| Esborrar-lo i confirmar | Desapareix de la llista i no torna en reiniciar. |

Continua amb [Versions i migracions](../migraciones/).
