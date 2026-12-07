---
title: "Pantallas"
sidebar:
  order: 3
---

Con los datos preparados, creamos las pantallas. Cada pestaña tiene la suya, con su propio `Scaffold` y su `AppBar`.

## Dibujar un meme

Un meme clásico es una imagen con un texto blanco arriba y otro abajo, con un borde negro para que se lea sobre cualquier fondo. Lo dibujaremos en varias pantallas, así que lo convertimos en un componente:

`lib/ui/core/ui/meme_vista.dart`

```dart
import 'package:flutter/material.dart';

/// Una plantilla con el texto superior y el inferior encima.
class MemeVista extends StatelessWidget {
  const MemeVista({
    super.key,
    required this.imagenUrl,
    this.textoSuperior = '',
    this.textoInferior = '',
  });

  final String imagenUrl;
  final String textoSuperior;
  final String textoInferior;

  @override
  Widget build(BuildContext context) => Stack(
    children: [
      Image.network(
        imagenUrl,
        width: double.infinity,
        fit: BoxFit.fitWidth,
        loadingBuilder: (context, imagen, progreso) => progreso == null
            ? imagen
            : const AspectRatio(
                aspectRatio: 4 / 3,
                child: Center(child: CircularProgressIndicator()),
              ),
        errorBuilder: (context, error, stackTrace) => const AspectRatio(
          aspectRatio: 4 / 3,
          child: Center(child: Icon(Icons.broken_image_outlined, size: 48)),
        ),
      ),
      Positioned(top: 8, left: 8, right: 8, child: _TextoMeme(textoSuperior)),
      Positioned(bottom: 8, left: 8, right: 8, child: _TextoMeme(textoInferior)),
    ],
  );
}

class _TextoMeme extends StatelessWidget {
  const _TextoMeme(this.texto);

  final String texto;

  @override
  Widget build(BuildContext context) => Text(
    texto,
    textAlign: TextAlign.center,
    style: const TextStyle(
      color: Colors.white,
      fontSize: 26,
      fontWeight: FontWeight.w900,
      height: 1.1,
      // Cuatro sombras negras desplazadas dibujan el borde del texto.
      shadows: [
        Shadow(offset: Offset(-2, -2)),
        Shadow(offset: Offset(2, -2)),
        Shadow(offset: Offset(-2, 2)),
        Shadow(offset: Offset(2, 2)),
      ],
    ),
  );
}
```

- **`Stack`** coloca los textos encima de la imagen, como viste en [Capas con Stack](../../../widgets/contenedores/capas-con-stack/). El `Stack` toma el tamaño de la imagen, que es su único hijo sin posicionar.
- **`Positioned` con `left` y `right`** estira cada texto a todo el ancho, y `TextAlign.center` lo centra.
- **`loadingBuilder` y `errorBuilder`** de `Image.network` muestran un indicador mientras llega la imagen y un icono si no se puede descargar, como en [Image](../../../widgets/basicos/image/).
- **Las cuatro sombras** desplazadas dos píxeles en diagonal dibujan el contorno negro del texto. `Shadow` es negra por defecto.

## Las plantillas

El ViewModel del listado filtra las plantillas por la búsqueda que llega en la dirección (`?q=`). Es una clase sencilla: calcula la lista en el constructor.

`lib/ui/plantillas/view_models/plantillas_viewmodel.dart`

```dart
import '../../../domain/models/plantilla.dart';
import '../../../domain/repositories/memes_repository.dart';

class PlantillasViewModel {
  PlantillasViewModel(MemesRepository repository, {String consulta = ''})
    : consulta = consulta.trim(),
      plantillas = List.unmodifiable(
        repository.obtenerPlantillas().where(
          (p) => p.nombre.toLowerCase().contains(consulta.trim().toLowerCase()),
        ),
      );

  /// Texto de búsqueda recibido en `?q=`. Vacío si no hay filtro.
  final String consulta;
  final List<Plantilla> plantillas;
}
```

`lib/ui/plantillas/ui/plantillas_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../view_models/plantillas_viewmodel.dart';

class PlantillasPantalla extends StatelessWidget {
  const PlantillasPantalla({super.key, required this.viewModel});

  final PlantillasViewModel viewModel;

  void _buscar(BuildContext context, String texto) {
    final consulta = texto.trim();
    context.goNamed(
      'plantillas',
      queryParameters: {if (consulta.isNotEmpty) 'q': consulta},
    );
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Plantillas')),
    body: Column(
      children: [
        Padding(
          padding: const EdgeInsets.all(16),
          child: TextFormField(
            key: ValueKey(viewModel.consulta),
            initialValue: viewModel.consulta,
            decoration: const InputDecoration(
              labelText: 'Buscar plantilla',
              prefixIcon: Icon(Icons.search),
              border: OutlineInputBorder(),
            ),
            textInputAction: TextInputAction.search,
            onFieldSubmitted: (texto) => _buscar(context, texto),
          ),
        ),
        Expanded(
          child: ListView.builder(
            itemCount: viewModel.plantillas.length,
            itemBuilder: (context, index) {
              final plantilla = viewModel.plantillas[index];
              return ListTile(
                leading: SizedBox.square(
                  dimension: 56,
                  child: Image.network(
                    plantilla.imagenUrl,
                    fit: BoxFit.cover,
                    errorBuilder: (context, error, stackTrace) =>
                        const Icon(Icons.broken_image_outlined),
                  ),
                ),
                title: Text(plantilla.nombre),
                trailing: const Icon(Icons.chevron_right),
                onTap: () => context.goNamed(
                  'plantilla',
                  pathParameters: {'id': plantilla.id},
                  queryParameters: {
                    if (viewModel.consulta.isNotEmpty) 'q': viewModel.consulta,
                  },
                ),
              );
            },
          ),
        ),
      ],
    ),
  );
}
```

Buscar no cambia ninguna variable: navega a `/plantillas?q=…` y el router construye la pantalla con un ViewModel nuevo. Al abrir una plantilla, la búsqueda viaja también en la dirección del detalle para no perderla al volver.

## El editor

El detalle de una plantilla es el editor del meme. Su ViewModel busca la plantilla por el identificador de la dirección y prepara el texto: de momento, siempre en mayúsculas.

`lib/ui/plantillas/view_models/detalle_plantilla_viewmodel.dart`

```dart
import '../../../domain/models/plantilla.dart';
import '../../../domain/repositories/memes_repository.dart';

class DetallePlantillaViewModel {
  DetallePlantillaViewModel(MemesRepository repository, this.id)
    : plantilla = repository
          .obtenerPlantillas()
          .where((p) => p.id == id)
          .firstOrNull;

  /// Identificador recibido en la URL (`/plantillas/:id`).
  final String id;

  /// `null` si no existe ninguna plantilla con ese identificador.
  final Plantilla? plantilla;

  /// El texto del meme, en mayúsculas como en los memes clásicos.
  String textoMeme(String texto) => texto.trim().toUpperCase();
}
```

`lib/ui/plantillas/ui/detalle_plantilla_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../core/ui/meme_vista.dart';
import '../view_models/detalle_plantilla_viewmodel.dart';

class DetallePlantillaPantalla extends StatefulWidget {
  const DetallePlantillaPantalla({super.key, required this.viewModel});

  final DetallePlantillaViewModel viewModel;

  @override
  State<DetallePlantillaPantalla> createState() =>
      _DetallePlantillaPantallaState();
}

class _DetallePlantillaPantallaState extends State<DetallePlantillaPantalla> {
  final _superior = TextEditingController();
  final _inferior = TextEditingController();

  @override
  void dispose() {
    _superior.dispose();
    _inferior.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final viewModel = widget.viewModel;
    final plantilla = viewModel.plantilla;
    return Scaffold(
      appBar: AppBar(title: const Text('Crear meme')),
      body: plantilla == null
          ? Center(child: Text('No existe la plantilla ${viewModel.id}'))
          : ListenableBuilder(
              listenable: Listenable.merge([_superior, _inferior]),
              builder: (context, _) => ListView(
                padding: const EdgeInsets.all(16),
                children: [
                  Text(
                    plantilla.nombre,
                    style: Theme.of(context).textTheme.titleLarge,
                  ),
                  const SizedBox(height: 12),
                  MemeVista(
                    imagenUrl: plantilla.imagenUrl,
                    textoSuperior: viewModel.textoMeme(_superior.text),
                    textoInferior: viewModel.textoMeme(_inferior.text),
                  ),
                  const SizedBox(height: 16),
                  TextField(
                    controller: _superior,
                    maxLength: 60,
                    decoration: const InputDecoration(
                      labelText: 'Texto de arriba',
                    ),
                  ),
                  TextField(
                    controller: _inferior,
                    maxLength: 60,
                    decoration: const InputDecoration(
                      labelText: 'Texto de abajo',
                    ),
                  ),
                ],
              ),
            ),
    );
  }
}
```

- **Los dos `TextEditingController`** son de la pantalla y se liberan en `dispose`.
- **`Listenable.merge([_superior, _inferior])`**: un `TextEditingController` también es un `Listenable`, así que el `ListenableBuilder` redibuja la vista previa con cada letra que se escribe.
- **`maxLength: 60`** limita el texto y muestra el contador de caracteres bajo el campo.

## El acceso

El login usa un `Form` con validación, como en [Formularios con ViewModel](../../../formularis-i-navegacio/formulario-con-viewmodel/). No navega: avisa con `onLogin` y el router decide adónde ir.

`lib/ui/acceso/view_models/login_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/usuario.dart';
import '../../../domain/repositories/memes_repository.dart';

class LoginViewModel extends ChangeNotifier {
  LoginViewModel(this._repository);

  final MemesRepository _repository;
  String? _error;

  /// Mensaje del último intento fallido, o `null`.
  String? get error => _error;

  String? validarApodo(String? valor) =>
      (valor == null || valor.trim().isEmpty) ? 'Escribe tu apodo' : null;

  String? validarCorreo(String? valor) {
    final correo = valor?.trim() ?? '';
    if (correo.isEmpty) return 'Escribe tu correo';
    if (!correo.contains('@')) return 'El correo no es válido';
    return null;
  }

  /// Busca al usuario. Devuelve `null` si no existe.
  Usuario? entrar(String apodo, String correo) {
    final usuario = _repository.buscarUsuario(apodo, correo);
    _error = usuario == null
        ? 'No hay ningún usuario con ese apodo y ese correo'
        : null;
    notifyListeners();
    return usuario;
  }
}
```

`lib/ui/acceso/ui/login_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../domain/models/usuario.dart';
import '../../../domain/repositories/memes_repository.dart';
import '../../core/redireccion_sesion.dart';
import '../view_models/login_viewmodel.dart';

class LoginPantalla extends StatefulWidget {
  const LoginPantalla({
    super.key,
    required this.repository,
    required this.onLogin,
  });

  final MemesRepository repository;
  final ValueChanged<Usuario> onLogin;

  @override
  State<LoginPantalla> createState() => _LoginPantallaState();
}

class _LoginPantallaState extends State<LoginPantalla> {
  late final LoginViewModel _viewModel;
  final _formKey = GlobalKey<FormState>();
  final _apodo = TextEditingController();
  final _correo = TextEditingController();

  @override
  void initState() {
    super.initState();
    _viewModel = LoginViewModel(widget.repository);
  }

  @override
  void dispose() {
    _viewModel.dispose();
    _apodo.dispose();
    _correo.dispose();
    super.dispose();
  }

  void _entrar() {
    if (!_formKey.currentState!.validate()) return;
    final usuario = _viewModel.entrar(_apodo.text, _correo.text);
    if (usuario != null) widget.onLogin(usuario);
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: const Text('Entrar en MemeLab'),
      leading: IconButton(
        tooltip: 'Volver a las plantillas',
        icon: const Icon(Icons.close),
        onPressed: () => context.go(rutaPlantillas),
      ),
    ),
    body: ListenableBuilder(
      listenable: _viewModel,
      builder: (context, _) => Form(
        key: _formKey,
        child: ListView(
          padding: const EdgeInsets.all(24),
          children: [
            TextFormField(
              controller: _apodo,
              decoration: const InputDecoration(
                labelText: 'Apodo',
                prefixIcon: Icon(Icons.alternate_email),
              ),
              validator: _viewModel.validarApodo,
            ),
            const SizedBox(height: 12),
            TextFormField(
              controller: _correo,
              keyboardType: TextInputType.emailAddress,
              decoration: const InputDecoration(
                labelText: 'Correo',
                prefixIcon: Icon(Icons.mail_outline),
              ),
              validator: _viewModel.validarCorreo,
            ),
            const SizedBox(height: 16),
            if (_viewModel.error != null)
              Padding(
                padding: const EdgeInsets.only(bottom: 16),
                child: Text(
                  _viewModel.error!,
                  style: TextStyle(color: Theme.of(context).colorScheme.error),
                ),
              ),
            FilledButton.icon(
              onPressed: _entrar,
              icon: const Icon(Icons.login),
              label: const Text('Entrar'),
            ),
            const SizedBox(height: 24),
            const Text(
              'Usuarios de ejemplo: ana / ana@memelab.es, '
              'pau / pau@memelab.es, lucia / lucia@memelab.es',
            ),
          ],
        ),
      ),
    ),
  );
}
```

El botón de cerrar de la `AppBar` vuelve a las plantillas: el login está fuera de la barra inferior y no tiene una pantalla anterior a la que volver.

## Mis memes, Muro y Ajustes

En la versión de partida, estas tres pestañas son sencillas. Las completarás a lo largo de la sección.

`lib/ui/mis_memes/ui/mis_memes_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../../domain/models/usuario.dart';

class MisMemesPantalla extends StatelessWidget {
  const MisMemesPantalla({
    super.key,
    required this.usuario,
    required this.onSalir,
  });

  final Usuario usuario;
  final VoidCallback onSalir;

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: Text('Memes de @${usuario.apodo}'),
      actions: [
        IconButton(
          tooltip: 'Cerrar sesión',
          icon: const Icon(Icons.logout),
          onPressed: onSalir,
        ),
      ],
    ),
    body: Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Text(
          '¡Hola, ${usuario.nombre}! Aquí guardarás los memes que crees.',
          textAlign: TextAlign.center,
        ),
      ),
    ),
  );
}
```

`lib/ui/muro/ui/muro_pantalla.dart`

```dart
import 'package:flutter/material.dart';

class MuroPantalla extends StatelessWidget {
  const MuroPantalla({super.key});

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Muro de la clase')),
    body: const Center(
      child: Padding(
        padding: EdgeInsets.all(24),
        child: Text(
          'Aquí verás los memes que publique toda la clase.',
          textAlign: TextAlign.center,
        ),
      ),
    ),
  );
}
```

`lib/ui/ajustes/ui/ajustes_pantalla.dart`

```dart
import 'package:flutter/material.dart';

class AjustesPantalla extends StatefulWidget {
  const AjustesPantalla({super.key});

  @override
  State<AjustesPantalla> createState() => _AjustesPantallaState();
}

class _AjustesPantallaState extends State<AjustesPantalla> {
  bool _mayusculas = true;

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Ajustes')),
    body: ListView(
      children: [
        SwitchListTile(
          title: const Text('Texto en mayúsculas'),
          subtitle: const Text('Como en los memes clásicos'),
          value: _mayusculas,
          onChanged: (valor) => setState(() => _mayusculas = valor),
        ),
      ],
    ),
  );
}
```

El interruptor de Ajustes guarda su valor en una variable de la pantalla: al cerrar la aplicación vuelve a estar activado, y todavía no afecta al editor. Lo arreglaremos en [Preferencias](../../preferencias/).

Continúa con [Rutas y arranque](../rutas-y-arranque/).
