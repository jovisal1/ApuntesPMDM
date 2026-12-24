---
title: "El proyecto Objetos perdidos"
sidebar:
  order: 2
---

Empezamos con una aplicación completa que guarda los datos en memoria. No hay nada nuevo que aprender en ella: usa los contratos asíncronos, los estados de carga, el formulario y las rutas protegidas que ya conoces. Cópiala, léela y comprueba que entiendes cada pieza.

## Crear el proyecto

```bash
flutter create objetos_perdidos
cd objetos_perdidos
flutter pub add go_router
```

Borra el contenido de `lib/main.dart` y la carpeta `test/` que genera `flutter create`. El proyecto no se podrá ejecutar hasta que terminemos la página siguiente, donde están las pantallas y `main.dart`.

```text
lib/
  main.dart
  domain/
    models/objeto.dart
    models/usuario.dart
    repositories/objetos_repository.dart        ← contrato
    repositories/cuentas_repository.dart        ← contrato
  data/
    services/memoria_service.dart               ← hace de servidor
    repositories/objetos_memoria_repository.dart
    repositories/cuentas_memoria_repository.dart
  ui/
    core/                                       ← rutas, sesión y componentes comunes
    objetos/                                    ← tablón y formulario
    acceso/                                     ← entrar y crear cuenta
    perfil/
```

## El dominio

`lib/domain/models/objeto.dart`

```dart
class Objeto {
  const Objeto({
    required this.id,
    required this.titulo,
    required this.lugar,
    required this.descripcion,
    required this.devuelto,
    required this.publicadoEn,
    this.autorId,
    this.autorNombre,
  });

  final String id;
  final String titulo;
  final String lugar;
  final String descripcion;
  final bool devuelto;
  final DateTime publicadoEn;

  /// `null` en los objetos que registra la conserjería.
  final String? autorId;
  final String? autorNombre;
}
```

`lib/domain/models/usuario.dart`

```dart
class Usuario {
  const Usuario({required this.id, required this.nombre, required this.correo});

  final String id;
  final String nombre;
  final String correo;
}
```

`autorId` puede ser `null`: algunos objetos los registra la conserjería, que no tiene cuenta. En los demás, sirve para saber si el objeto es del usuario que ha entrado.

`lib/domain/repositories/objetos_repository.dart`

```dart
import '../models/objeto.dart';

abstract class ObjetosRepository {
  /// Objetos del tablón, del más reciente al más antiguo.
  Future<List<Objeto>> obtenerObjetos();

  /// Publica un objeto en nombre del usuario que ha iniciado sesión.
  Future<void> publicar({
    required String titulo,
    required String lugar,
    required String descripcion,
  });

  /// Marca como devuelto un objeto publicado por el usuario actual.
  Future<void> marcarDevuelto(String objetoId);
}
```

Fíjate en que `publicar` **no recibe el autor**. El contrato dice «en nombre del usuario que ha iniciado sesión», y averiguar quién es será trabajo del servidor. Si lo enviara la pantalla, podría mentir.

`lib/domain/repositories/cuentas_repository.dart`

```dart
import '../models/usuario.dart';

enum MotivoCuenta {
  credenciales,
  correoEnUso,
  contrasenaDebil,
  confirmacionPendiente,
  otro,
}

/// El servidor ha rechazado el acceso o el registro.
class CuentaException implements Exception {
  const CuentaException(this.motivo);
  final MotivoCuenta motivo;

  @override
  String toString() => 'CuentaException: ${motivo.name}';
}

abstract class CuentasRepository {
  Future<Usuario> entrar({required String correo, required String contrasena});

  Future<Usuario> crearCuenta({
    required String nombre,
    required String correo,
    required String contrasena,
  });

  /// Usuario de la sesión guardada, o `null` si no hay ninguna.
  Future<Usuario?> restaurar();

  Future<void> salir();
}
```

`CuentaException` traduce los rechazos del servidor a motivos que entiende el dominio. Así la pantalla podrá decir «Ya existe una cuenta con ese correo» sin conocer los códigos de error de ningún proveedor.

## Los datos en memoria

`lib/data/services/memoria_service.dart`

```dart
import '../../domain/models/objeto.dart';
import '../../domain/models/usuario.dart';

/// Hace de servidor mientras no tenemos uno: todo se pierde al cerrar.
class MemoriaService {
  static const _espera = Duration(milliseconds: 600);

  final List<({Usuario usuario, String contrasena})> cuentas = [
    (
      usuario: const Usuario(id: 'u1', nombre: 'Ana', correo: 'ana@insti.es'),
      contrasena: 'ana12345',
    ),
  ];

  final List<Objeto> objetos = [
    Objeto(
      id: 'o1',
      titulo: 'Paraguas negro',
      lugar: 'Entrada principal',
      descripcion: 'Tiene el mango de madera.',
      devuelto: false,
      publicadoEn: DateTime(2027, 1, 11, 8, 30),
    ),
    Objeto(
      id: 'o2',
      titulo: 'Calculadora científica',
      lugar: 'Aula 12',
      descripcion: 'Estaba debajo de una mesa.',
      devuelto: false,
      publicadoEn: DateTime(2027, 1, 12, 13, 15),
      autorId: 'u1',
      autorNombre: 'Ana',
    ),
  ];

  /// Usuario que ha iniciado sesión.
  Usuario? actual;

  Future<void> esperar() => Future<void>.delayed(_espera);
}
```

Este servicio guarda directamente modelos del dominio, sin DTO, porque lo sustituiremos muy pronto. Guardar una contraseña en el código, como aquí, solo es aceptable en datos inventados: con Supabase, la aplicación no guardará ninguna.

`lib/data/repositories/objetos_memoria_repository.dart`

```dart
import '../../domain/models/objeto.dart';
import '../../domain/repositories/objetos_repository.dart';
import '../services/memoria_service.dart';

class ObjetosMemoriaRepository implements ObjetosRepository {
  const ObjetosMemoriaRepository(this._servicio);

  final MemoriaService _servicio;

  @override
  Future<List<Objeto>> obtenerObjetos() async {
    await _servicio.esperar();
    return [..._servicio.objetos]
      ..sort((a, b) => b.publicadoEn.compareTo(a.publicadoEn));
  }

  @override
  Future<void> publicar({
    required String titulo,
    required String lugar,
    required String descripcion,
  }) async {
    await _servicio.esperar();
    final autor = _servicio.actual;
    if (autor == null) throw StateError('No hay ninguna sesión iniciada');
    _servicio.objetos.add(
      Objeto(
        id: 'o${_servicio.objetos.length + 1}',
        titulo: titulo,
        lugar: lugar,
        descripcion: descripcion,
        devuelto: false,
        publicadoEn: DateTime.now(),
        autorId: autor.id,
        autorNombre: autor.nombre,
      ),
    );
  }

  @override
  Future<void> marcarDevuelto(String objetoId) async {
    await _servicio.esperar();
    final indice = _servicio.objetos.indexWhere((o) => o.id == objetoId);
    if (indice == -1) throw StateError('El objeto $objetoId no existe');
    final objeto = _servicio.objetos[indice];
    _servicio.objetos[indice] = Objeto(
      id: objeto.id,
      titulo: objeto.titulo,
      lugar: objeto.lugar,
      descripcion: objeto.descripcion,
      devuelto: true,
      publicadoEn: objeto.publicadoEn,
      autorId: objeto.autorId,
      autorNombre: objeto.autorNombre,
    );
  }
}
```

`lib/data/repositories/cuentas_memoria_repository.dart`

```dart
import '../../domain/models/usuario.dart';
import '../../domain/repositories/cuentas_repository.dart';
import '../services/memoria_service.dart';

class CuentasMemoriaRepository implements CuentasRepository {
  const CuentasMemoriaRepository(this._servicio);

  final MemoriaService _servicio;

  @override
  Future<Usuario> entrar({
    required String correo,
    required String contrasena,
  }) async {
    await _servicio.esperar();
    for (final cuenta in _servicio.cuentas) {
      if (cuenta.usuario.correo == correo && cuenta.contrasena == contrasena) {
        return _servicio.actual = cuenta.usuario;
      }
    }
    throw const CuentaException(MotivoCuenta.credenciales);
  }

  @override
  Future<Usuario> crearCuenta({
    required String nombre,
    required String correo,
    required String contrasena,
  }) async {
    await _servicio.esperar();
    if (_servicio.cuentas.any((c) => c.usuario.correo == correo)) {
      throw const CuentaException(MotivoCuenta.correoEnUso);
    }
    final usuario = Usuario(
      id: 'u${_servicio.cuentas.length + 1}',
      nombre: nombre,
      correo: correo,
    );
    _servicio.cuentas.add((usuario: usuario, contrasena: contrasena));
    return _servicio.actual = usuario;
  }

  @override
  Future<Usuario?> restaurar() async => _servicio.actual;

  @override
  Future<void> salir() async => _servicio.actual = null;
}
```

## La sesión

`lib/ui/core/view_models/sesion_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/usuario.dart';
import '../../../domain/repositories/cuentas_repository.dart';

class SesionViewModel extends ChangeNotifier {
  SesionViewModel(this._cuentas);

  final CuentasRepository _cuentas;
  Usuario? _usuario;
  bool _comprobando = true;

  Usuario? get usuario => _usuario;
  bool get activa => _usuario != null;

  /// `true` hasta que termina `restaurar()`.
  bool get comprobando => _comprobando;

  /// Recupera la sesión guardada, si existe. Se llama una vez al arrancar.
  Future<void> restaurar() async {
    try {
      _usuario = await _cuentas.restaurar();
    } catch (e) {
      debugPrint('No se ha podido restaurar la sesión: $e');
    } finally {
      _comprobando = false;
      notifyListeners();
    }
  }

  Future<void> entrar({
    required String correo,
    required String contrasena,
  }) async {
    _usuario = await _cuentas.entrar(correo: correo, contrasena: contrasena);
    notifyListeners();
  }

  Future<void> crearCuenta({
    required String nombre,
    required String correo,
    required String contrasena,
  }) async {
    _usuario = await _cuentas.crearCuenta(
      nombre: nombre,
      correo: correo,
      contrasena: contrasena,
    );
    notifyListeners();
  }

  Future<void> cerrarSesion() async {
    _usuario = null;
    notifyListeners();
    try {
      await _cuentas.salir();
    } catch (e) {
      debugPrint('No se ha podido avisar al servidor del cierre: $e');
    }
  }
}
```

Es el mismo esquema de [Una pantalla de carga al arrancar](../../../persistencia/datos-sensibles/pantalla-de-carga/), con el estado **comprobando** mientras se restaura la sesión. La diferencia es que `entrar` y `crearCuenta` llaman al repositorio y, si este falla, dejan subir la excepción para que la gestione el formulario.

`lib/ui/core/redireccion_sesion.dart`

```dart
const rutaObjetos = '/';
const rutaNuevoObjeto = '/nuevo';
const rutaPerfil = '/perfil';
const rutaAcceso = '/acceso';
const rutaCargando = '/cargando';

/// Rutas que exigen sesión.
const rutasProtegidas = {rutaNuevoObjeto, rutaPerfil};

/// Solo acepta destinos conocidos de la propia aplicación.
String _destinoSeguro(String? destino) =>
    destino == rutaObjetos || rutasProtegidas.contains(destino)
    ? destino!
    : rutaObjetos;

/// Política de acceso: devuelve otra ubicación o `null` para continuar.
String? redireccionSesion({
  required bool comprobando,
  required bool sesionActiva,
  required Uri ubicacion,
}) {
  final ruta = ubicacion.path;
  final desde = ubicacion.queryParameters['desde'];
  if (comprobando) {
    if (ruta == rutaCargando) return null;
    return Uri(path: rutaCargando, queryParameters: {'desde': ruta}).toString();
  }
  if (ruta == rutaCargando) return _destinoSeguro(desde);
  if (!sesionActiva && rutasProtegidas.contains(ruta)) {
    return Uri(path: rutaAcceso, queryParameters: {'desde': ruta}).toString();
  }
  if (sesionActiva && ruta == rutaAcceso) return _destinoSeguro(desde);
  return null;
}
```

El tablón, `/`, es público. Publicar y ver el perfil exigen sesión: sin ella, la política lleva a `/acceso` y recuerda en `desde` adónde ibas.

Continúa con [Pantallas y rutas](../pantallas/).
