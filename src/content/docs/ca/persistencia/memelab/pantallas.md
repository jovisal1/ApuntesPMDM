---
title: "Pantalles"
sidebar:
  order: 3
---

Amb les dades preparades, creem les pantalles. Cada pestanya té la seua, amb el seu propi `Scaffold` i la seua `AppBar`.

## Dibuixar un mem

Un mem clàssic és una imatge amb un text blanc dalt i un altre baix, amb una vora negra perquè es llija sobre qualsevol fons. El dibuixarem en diverses pantalles, així que el convertim en un component:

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

- **`Stack`** col·loca els textos damunt de la imatge, com vas veure en [Capes amb Stack](../../../widgets/contenedores/capas-con-stack/). L’`Stack` pren la mida de la imatge, que és el seu únic fill sense posicionar.
- **`Positioned` amb `left` i `right`** estira cada text a tota l’amplària, i `TextAlign.center` el centra.
- **`loadingBuilder` i `errorBuilder`** d’`Image.network` mostren un indicador mentre arriba la imatge i una icona si no es pot descarregar, com en [Image](../../../widgets/basicos/image/).
- **Les quatre ombres** desplaçades dos píxels en diagonal dibuixen el contorn negre del text. `Shadow` és negra per defecte.

## Les plantilles

El ViewModel del llistat filtra les plantilles per la cerca que arriba en l’adreça (`?q=`). És una classe senzilla: calcula la llista en el constructor.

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

Buscar no canvia cap variable: navega a `/plantillas?q=…` i el router construïx la pantalla amb un ViewModel nou. En obrir una plantilla, la cerca viatja també en l’adreça del detall per a no perdre-la en tornar.

## L’editor

El detall d’una plantilla és l’editor del mem. El seu ViewModel busca la plantilla per l’identificador de l’adreça i prepara el text: de moment, sempre en majúscules.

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

- **Els dos `TextEditingController`** són de la pantalla i s’alliberen en `dispose`.
- **`Listenable.merge([_superior, _inferior])`**: un `TextEditingController` també és un `Listenable`, així que l’`ListenableBuilder` redibuixa la vista prèvia amb cada lletra que s’escriu.
- **`maxLength: 60`** limita el text i mostra el comptador de caràcters davall del camp.

## L’accés

El login usa un `Form` amb validació, com en [Formularis amb ViewModel](../../../formularis-i-navegacio/formulario-con-viewmodel/). No navega: avisa amb `onLogin` i el router decidix on anar.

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

El botó de tancar de l’`AppBar` torna a les plantilles: el login està fora de la barra inferior i no té una pantalla anterior a què tornar.

## Mis memes, Muro i Ajustes

En la versió de partida, estes tres pestanyes són senzilles. Les completaràs al llarg de la secció.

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

L’interruptor d’Ajustes guarda el seu valor en una variable de la pantalla: en tancar l’aplicació torna a estar activat, i encara no afecta l’editor. Ho arreglarem en [Preferències](../../preferencias/).

Continua amb [Rutes i arrancada](../rutas-y-arranque/).
