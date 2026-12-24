---
title: "Pantalles i rutes"
sidebar:
  order: 3
---

Completem la versió de partida amb la interfície. Excepte la de Perfil i la d’accés, que canviaran en afegir la foto i l’accés social, estes pantalles es quedaran com estan fins al final.

## Components comuns

Són els d’[Estats buit i error](../../../persistencia/datos-asincronos/estados-vacio-y-error/), sense canvis.

`lib/ui/core/estado_carga.dart`

```dart
enum EstadoCarga { cargando, datos, vacio, error }
```

`lib/ui/core/ui/estado_vacio.dart`

```dart
import 'package:flutter/material.dart';

class EstadoVacio extends StatelessWidget {
  const EstadoVacio({super.key, required this.icono, required this.mensaje});

  final IconData icono;
  final String mensaje;

  @override
  Widget build(BuildContext context) => Center(
    child: Padding(
      padding: const EdgeInsets.all(24),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(icono, size: 48, color: Theme.of(context).colorScheme.outline),
          const SizedBox(height: 12),
          Text(mensaje, textAlign: TextAlign.center),
        ],
      ),
    ),
  );
}
```

`lib/ui/core/ui/estado_error.dart`

```dart
import 'package:flutter/material.dart';

class EstadoError extends StatelessWidget {
  const EstadoError({
    super.key,
    required this.mensaje,
    required this.onReintentar,
  });

  final String mensaje;
  final VoidCallback onReintentar;

  @override
  Widget build(BuildContext context) => Center(
    child: Padding(
      padding: const EdgeInsets.all(24),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(
            Icons.cloud_off,
            size: 48,
            color: Theme.of(context).colorScheme.error,
          ),
          const SizedBox(height: 12),
          Text(mensaje, textAlign: TextAlign.center),
          const SizedBox(height: 16),
          FilledButton.icon(
            onPressed: onReintentar,
            icon: const Icon(Icons.refresh),
            label: const Text('Reintentar'),
          ),
        ],
      ),
    ),
  );
}
```

`lib/ui/core/ui/cargando_pantalla.dart`

```dart
import 'package:flutter/material.dart';

class CargandoPantalla extends StatelessWidget {
  const CargandoPantalla({super.key});

  @override
  Widget build(BuildContext context) =>
      const Scaffold(body: Center(child: CircularProgressIndicator()));
}
```

## El tauler

`lib/ui/objetos/view_models/objetos_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/objeto.dart';
import '../../../domain/repositories/objetos_repository.dart';
import '../../core/estado_carga.dart';

class ObjetosViewModel extends ChangeNotifier {
  ObjetosViewModel(this._repository);

  final ObjetosRepository _repository;

  EstadoCarga _estado = EstadoCarga.cargando;
  List<Objeto> _objetos = const [];
  bool _publicando = false;
  String? _marcando;

  EstadoCarga get estado => _estado;
  List<Objeto> get objetos => _objetos;
  bool get publicando => _publicando;

  /// `true` mientras se marca como devuelto ese objeto.
  bool marcando(String objetoId) => _marcando == objetoId;

  /// Primera carga y Reintentar: muestra el estado de carga.
  Future<void> cargar() async {
    _estado = EstadoCarga.cargando;
    notifyListeners();
    await recargar();
  }

  /// Conserva la lista visible. Devuelve `false` si ha fallado.
  Future<bool> recargar() async {
    var correcto = true;
    try {
      _objetos = await _repository.obtenerObjetos();
      _estado = _objetos.isEmpty ? EstadoCarga.vacio : EstadoCarga.datos;
    } catch (e) {
      debugPrint('No se han podido cargar los objetos: $e');
      correcto = false;
      if (_estado != EstadoCarga.datos) _estado = EstadoCarga.error;
    }
    notifyListeners();
    return correcto;
  }

  /// Devuelve `true` si el objeto se ha publicado.
  Future<bool> publicar({
    required String titulo,
    required String lugar,
    required String descripcion,
  }) async {
    if (_publicando) return false;
    _publicando = true;
    notifyListeners();
    try {
      await _repository.publicar(
        titulo: titulo,
        lugar: lugar,
        descripcion: descripcion,
      );
    } catch (e) {
      debugPrint('No se ha podido publicar el objeto: $e');
      return false;
    } finally {
      _publicando = false;
      notifyListeners();
    }
    await recargar();
    return true;
  }

  /// Devuelve `true` si el objeto ha quedado marcado como devuelto.
  Future<bool> marcarDevuelto(String objetoId) async {
    if (_marcando != null) return false;
    _marcando = objetoId;
    notifyListeners();
    try {
      await _repository.marcarDevuelto(objetoId);
      await recargar();
      return true;
    } catch (e) {
      debugPrint('No se ha podido marcar el objeto $objetoId: $e');
      return false;
    } finally {
      _marcando = null;
      notifyListeners();
    }
  }
}
```

Este ViewModel es crea una sola vegada en `main` i el compartixen el tauler i el formulari. Per això, en publicar, n’hi ha prou de recarregar la llista perquè el tauler mostre l’objecte nou.

`lib/ui/objetos/ui/objetos_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../domain/models/objeto.dart';
import '../../core/estado_carga.dart';
import '../../core/redireccion_sesion.dart';
import '../../core/ui/estado_error.dart';
import '../../core/ui/estado_vacio.dart';
import '../../core/view_models/sesion_viewmodel.dart';
import '../view_models/objetos_viewmodel.dart';

class ObjetosPantalla extends StatelessWidget {
  const ObjetosPantalla({
    super.key,
    required this.viewModel,
    required this.sesion,
  });

  final ObjetosViewModel viewModel;
  final SesionViewModel sesion;

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: const Text('Objetos perdidos'),
      actions: [
        IconButton(
          tooltip: 'Perfil',
          icon: const Icon(Icons.person_outline),
          onPressed: () => context.go(rutaPerfil),
        ),
      ],
    ),
    floatingActionButton: FloatingActionButton.extended(
      onPressed: () => context.go(rutaNuevoObjeto),
      icon: const Icon(Icons.add),
      label: const Text('He encontrado algo'),
    ),
    body: ListenableBuilder(
      listenable: Listenable.merge([viewModel, sesion]),
      builder: (context, _) => switch (viewModel.estado) {
        EstadoCarga.cargando => const Center(
          child: CircularProgressIndicator(),
        ),
        EstadoCarga.vacio => const EstadoVacio(
          icono: Icons.inventory_2_outlined,
          mensaje: 'No hay ningún objeto en el tablón.',
        ),
        EstadoCarga.error => EstadoError(
          mensaje: 'No se han podido cargar los objetos.',
          onReintentar: viewModel.cargar,
        ),
        EstadoCarga.datos => RefreshIndicator(
          onRefresh: () => _recargar(context),
          child: ListView(
            padding: const EdgeInsets.fromLTRB(16, 16, 16, 96),
            children: [
              for (final objeto in viewModel.objetos)
                _tarjeta(context, objeto),
            ],
          ),
        ),
      },
    ),
  );

  Widget _tarjeta(BuildContext context, Objeto objeto) {
    final esMio =
        objeto.autorId != null && objeto.autorId == sesion.usuario?.id;
    return Card(
      child: ListTile(
        title: Text(objeto.titulo),
        subtitle: Text(
          '${objeto.lugar} · ${objeto.autorNombre ?? 'Conserjería'}\n'
          '${objeto.descripcion}',
        ),
        isThreeLine: true,
        trailing: objeto.devuelto
            ? const Chip(label: Text('Devuelto'))
            : esMio
            ? TextButton(
                onPressed: viewModel.marcando(objeto.id)
                    ? null
                    : () => _marcar(context, objeto),
                child: const Text('Marcar devuelto'),
              )
            : null,
      ),
    );
  }

  Future<void> _recargar(BuildContext context) async {
    final correcto = await viewModel.recargar();
    if (!correcto && context.mounted) {
      _avisar(context, 'No se ha podido actualizar el tablón');
    }
  }

  Future<void> _marcar(BuildContext context, Objeto objeto) async {
    final correcto = await viewModel.marcarDevuelto(objeto.id);
    if (!context.mounted) return;
    _avisar(
      context,
      correcto ? 'Marcado como devuelto' : 'No se ha podido marcar',
    );
  }

  void _avisar(BuildContext context, String mensaje) => ScaffoldMessenger.of(
    context,
  ).showSnackBar(SnackBar(content: Text(mensaje)));
}
```

El botó **Marcar devuelto** només apareix en els objectes propis. Recorda esta idea, perquè tornarà: **amagar un botó no és un permís**, només evita que l’usuari intente una cosa que no pot fer. Qui ho ha d’impedir és el servidor.

`lib/ui/objetos/ui/nuevo_objeto_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../core/redireccion_sesion.dart';
import '../view_models/objetos_viewmodel.dart';

class NuevoObjetoPantalla extends StatefulWidget {
  const NuevoObjetoPantalla({super.key, required this.viewModel});

  final ObjetosViewModel viewModel;

  @override
  State<NuevoObjetoPantalla> createState() => _NuevoObjetoPantallaState();
}

class _NuevoObjetoPantallaState extends State<NuevoObjetoPantalla> {
  final _formulario = GlobalKey<FormState>();
  final _titulo = TextEditingController();
  final _lugar = TextEditingController();
  final _descripcion = TextEditingController();

  @override
  void dispose() {
    _titulo.dispose();
    _lugar.dispose();
    _descripcion.dispose();
    super.dispose();
  }

  Future<void> _publicar() async {
    if (!_formulario.currentState!.validate()) return;
    final publicado = await widget.viewModel.publicar(
      titulo: _titulo.text.trim(),
      lugar: _lugar.text.trim(),
      descripcion: _descripcion.text.trim(),
    );
    if (!mounted) return;
    if (publicado) {
      context.go(rutaObjetos);
    } else {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('No se ha podido publicar el objeto')),
      );
    }
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('He encontrado algo')),
    body: Form(
      key: _formulario,
      child: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          TextFormField(
            controller: _titulo,
            maxLength: 60,
            decoration: const InputDecoration(labelText: 'Qué es'),
            validator: (valor) => (valor ?? '').trim().length < 3
                ? 'Escribe al menos 3 caracteres'
                : null,
          ),
          TextFormField(
            controller: _lugar,
            maxLength: 60,
            decoration: const InputDecoration(labelText: 'Dónde estaba'),
            validator: (valor) =>
                (valor ?? '').trim().isEmpty ? 'Indica el lugar' : null,
          ),
          TextFormField(
            controller: _descripcion,
            maxLength: 200,
            maxLines: 3,
            decoration: const InputDecoration(labelText: 'Descripción'),
          ),
          const SizedBox(height: 16),
          ListenableBuilder(
            listenable: widget.viewModel,
            builder: (context, _) => FilledButton(
              onPressed: widget.viewModel.publicando ? null : _publicar,
              child: Text(
                widget.viewModel.publicando ? 'Publicando…' : 'Publicar',
              ),
            ),
          ),
        ],
      ),
    ),
  );
}
```

## Entrar i crear un compte

Una sola pantalla servix per a les dos accions; el ViewModel recorda en quin mode està.

`lib/ui/acceso/view_models/acceso_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/repositories/cuentas_repository.dart';
import '../../core/view_models/sesion_viewmodel.dart';

class AccesoViewModel extends ChangeNotifier {
  AccesoViewModel(this._sesion);

  final SesionViewModel _sesion;
  bool _registro = false;
  bool _trabajando = false;
  String? _error;
  bool _desechado = false;

  /// `true` si el formulario crea una cuenta; `false` si entra en una.
  bool get registro => _registro;
  bool get trabajando => _trabajando;
  String? get error => _error;

  void cambiarModo() {
    _registro = !_registro;
    _error = null;
    notifyListeners();
  }

  Future<void> enviar({
    required String nombre,
    required String correo,
    required String contrasena,
  }) async {
    if (_trabajando) return;
    _trabajando = true;
    _error = null;
    notifyListeners();
    try {
      if (_registro) {
        await _sesion.crearCuenta(
          nombre: nombre.trim(),
          correo: correo.trim().toLowerCase(),
          contrasena: contrasena,
        );
      } else {
        await _sesion.entrar(
          correo: correo.trim().toLowerCase(),
          contrasena: contrasena,
        );
      }
    } on CuentaException catch (e) {
      _error = _mensaje(e.motivo);
    } catch (e) {
      debugPrint('No se ha podido completar el acceso: $e');
      _error = 'No se ha podido conectar. Inténtalo de nuevo.';
    }
    _trabajando = false;
    if (!_desechado) notifyListeners();
  }

  String _mensaje(MotivoCuenta motivo) => switch (motivo) {
    MotivoCuenta.credenciales => 'El correo o la contraseña no son correctos.',
    MotivoCuenta.correoEnUso => 'Ya existe una cuenta con ese correo.',
    MotivoCuenta.contrasenaDebil => 'Elige una contraseña más segura.',
    MotivoCuenta.confirmacionPendiente =>
      'Confirma tu correo antes de entrar.',
    MotivoCuenta.otro => 'No se ha podido completar. Inténtalo de nuevo.',
  };

  @override
  void dispose() {
    _desechado = true;
    super.dispose();
  }
}
```

`lib/ui/acceso/ui/acceso_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../core/view_models/sesion_viewmodel.dart';
import '../view_models/acceso_viewmodel.dart';

class AccesoPantalla extends StatefulWidget {
  const AccesoPantalla({super.key, required this.sesion});

  final SesionViewModel sesion;

  @override
  State<AccesoPantalla> createState() => _AccesoPantallaState();
}

class _AccesoPantallaState extends State<AccesoPantalla> {
  late final AccesoViewModel _viewModel;
  final _formulario = GlobalKey<FormState>();
  final _nombre = TextEditingController();
  final _correo = TextEditingController();
  final _contrasena = TextEditingController();
  bool _oculta = true;

  @override
  void initState() {
    super.initState();
    _viewModel = AccesoViewModel(widget.sesion);
  }

  @override
  void dispose() {
    _viewModel.dispose();
    _nombre.dispose();
    _correo.dispose();
    _contrasena.dispose();
    super.dispose();
  }

  void _enviar() {
    if (!_formulario.currentState!.validate()) return;
    _viewModel.enviar(
      nombre: _nombre.text,
      correo: _correo.text,
      contrasena: _contrasena.text,
    );
  }

  @override
  Widget build(BuildContext context) => ListenableBuilder(
    listenable: _viewModel,
    builder: (context, _) {
      final registro = _viewModel.registro;
      final error = _viewModel.error;
      return Scaffold(
        appBar: AppBar(title: Text(registro ? 'Crear cuenta' : 'Entrar')),
        body: Form(
          key: _formulario,
          child: ListView(
            padding: const EdgeInsets.all(16),
            children: [
              if (registro)
                TextFormField(
                  controller: _nombre,
                  maxLength: 40,
                  decoration: const InputDecoration(labelText: 'Nombre'),
                  validator: (valor) => (valor ?? '').trim().length < 2
                      ? 'Escribe tu nombre'
                      : null,
                ),
              TextFormField(
                controller: _correo,
                keyboardType: TextInputType.emailAddress,
                decoration: const InputDecoration(labelText: 'Correo'),
                validator: (valor) => (valor ?? '').contains('@')
                    ? null
                    : 'Escribe un correo válido',
              ),
              TextFormField(
                controller: _contrasena,
                obscureText: _oculta,
                decoration: InputDecoration(
                  labelText: 'Contraseña',
                  suffixIcon: IconButton(
                    tooltip: _oculta ? 'Mostrar' : 'Ocultar',
                    icon: Icon(
                      _oculta ? Icons.visibility : Icons.visibility_off,
                    ),
                    onPressed: () => setState(() => _oculta = !_oculta),
                  ),
                ),
                validator: (valor) => (valor ?? '').length < 8
                    ? 'Escribe al menos 8 caracteres'
                    : null,
              ),
              if (error != null)
                Padding(
                  padding: const EdgeInsets.only(top: 16),
                  child: Text(
                    error,
                    style: TextStyle(
                      color: Theme.of(context).colorScheme.error,
                    ),
                  ),
                ),
              const SizedBox(height: 24),
              FilledButton(
                onPressed: _viewModel.trabajando ? null : _enviar,
                child: _viewModel.trabajando
                    ? const SizedBox.square(
                        dimension: 18,
                        child: CircularProgressIndicator(strokeWidth: 2),
                      )
                    : Text(registro ? 'Crear cuenta' : 'Entrar'),
              ),
              TextButton(
                onPressed: _viewModel.trabajando
                    ? null
                    : _viewModel.cambiarModo,
                child: Text(registro ? 'Ya tengo cuenta' : 'Crear una cuenta'),
              ),
            ],
          ),
        ),
      );
    },
  );
}
```

La pantalla no navega en acabar. Quan la sessió canvia, el router torna a executar `redirect` i porta a la destinació guardada en `desde`.

## El perfil

`lib/ui/perfil/ui/perfil_pantalla.dart`

```dart
import 'package:flutter/material.dart';
import '../../core/view_models/sesion_viewmodel.dart';

class PerfilPantalla extends StatelessWidget {
  const PerfilPantalla({super.key, required this.sesion});

  final SesionViewModel sesion;

  @override
  Widget build(BuildContext context) {
    final usuario = sesion.usuario;
    if (usuario == null) return const SizedBox.shrink();
    return Scaffold(
      appBar: AppBar(title: const Text('Perfil')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          ListTile(
            leading: const Icon(Icons.person_outline),
            title: Text(usuario.nombre),
            subtitle: Text(usuario.correo),
          ),
          const SizedBox(height: 16),
          OutlinedButton.icon(
            onPressed: sesion.cerrarSesion,
            icon: const Icon(Icons.logout),
            label: const Text('Cerrar sesión'),
          ),
        ],
      ),
    );
  }
}
```

## Les rutes i l’arrancada

`lib/ui/core/app_router.dart`

```dart
import 'package:go_router/go_router.dart';
import '../acceso/ui/acceso_pantalla.dart';
import '../objetos/ui/nuevo_objeto_pantalla.dart';
import '../objetos/ui/objetos_pantalla.dart';
import '../objetos/view_models/objetos_viewmodel.dart';
import '../perfil/ui/perfil_pantalla.dart';
import 'redireccion_sesion.dart';
import 'ui/cargando_pantalla.dart';
import 'view_models/sesion_viewmodel.dart';

GoRouter crearRouter({
  required SesionViewModel sesion,
  required ObjetosViewModel objetos,
}) => GoRouter(
  initialLocation: rutaObjetos,
  refreshListenable: sesion,
  redirect: (context, state) => redireccionSesion(
    comprobando: sesion.comprobando,
    sesionActiva: sesion.activa,
    ubicacion: state.uri,
  ),
  routes: [
    GoRoute(
      path: rutaCargando,
      builder: (context, state) => const CargandoPantalla(),
    ),
    GoRoute(
      path: rutaObjetos,
      builder: (context, state) =>
          ObjetosPantalla(viewModel: objetos, sesion: sesion),
      routes: [
        GoRoute(
          path: 'nuevo',
          builder: (context, state) => NuevoObjetoPantalla(viewModel: objetos),
        ),
        GoRoute(
          path: 'acceso',
          builder: (context, state) => AccesoPantalla(sesion: sesion),
        ),
        GoRoute(
          path: 'perfil',
          builder: (context, state) => PerfilPantalla(sesion: sesion),
        ),
      ],
    ),
  ],
);
```

`nuevo`, `acceso` i `perfil` són rutes filles del tauler, així que la fletxa de la barra superior hi torna sempre.

`lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'data/repositories/cuentas_memoria_repository.dart';
import 'data/repositories/objetos_memoria_repository.dart';
import 'data/services/memoria_service.dart';
import 'ui/core/app_router.dart';
import 'ui/core/view_models/sesion_viewmodel.dart';
import 'ui/objetos/view_models/objetos_viewmodel.dart';

void main() {
  final memoria = MemoriaService();
  final sesion = SesionViewModel(CuentasMemoriaRepository(memoria));
  final objetos = ObjetosViewModel(ObjetosMemoriaRepository(memoria));
  final router = crearRouter(sesion: sesion, objetos: objetos);
  runApp(
    MaterialApp.router(
      debugShowCheckedModeBanner: false,
      title: 'Objetos perdidos',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
      ),
      routerConfig: router,
    ),
  );
  sesion.restaurar();
  objetos.cargar();
}
```

## Comprova la versió de partida

| Acció | Resultat esperat |
| --- | --- |
| Obrir l’aplicació | Un indicador i després dos objectes: la calculadora d’Ana i el paraigua de Conserjería. |
| Prémer **He encontrado algo** | S’obri **Entrar**, perquè no hi ha sessió. |
| Entrar amb `ana@insti.es` i `otra12345` | «El correo o la contraseña no son correctos.» |
| Entrar amb `ana@insti.es` i `ana12345` | S’obri el formulari per a publicar. |
| Publicar «Llaves» en «Patio» | Torna al tauler i les claus apareixen les primeres. |
| Prémer **Marcar devuelto** en les claus | Apareix l’etiqueta **Devuelto**. El paraigua no té eixe botó. |
| Tancar l’aplicació i tornar a obrir-la | S’ha perdut tot: ni sessió ni claus. |

Fes el primer *commit* amb esta versió.

## Activitat: busca els límits

Sense escriure codi, respon a estes preguntes sobre la versió de partida. Hi tornarem en [Errors habituals i comprovacions](../comprobaciones/).

1. Si dos companys obrin l’aplicació en els seus telèfons, veuen els mateixos objectes?
2. Quina línia impedix que Ana marque com a tornat el paraigua? Està en la pantalla o en el repositori?
3. Què passaria si algú cridara `marcarDevuelto('o1')` des d’una altra part del codi?

Continua amb [Preparar Supabase](../preparar-supabase/).
