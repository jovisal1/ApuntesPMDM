---
title: "El projecte Objetos perdidos"
sidebar:
  order: 2
---

Comencem amb una aplicació completa que guarda les dades en memòria. No hi ha res nou que aprendre en ella: usa els contractes asíncrons, els estats de càrrega, el formulari i les rutes protegides que ja coneixes. Copia-la, llig-la i comprova que entens cada peça.

## Crear el projecte

```bash
flutter create objetos_perdidos
cd objetos_perdidos
flutter pub add go_router
```

Esborra el contingut de `lib/main.dart` i la carpeta `test/` que genera `flutter create`. El projecte no es podrà executar fins que acabem la pàgina següent, on estan les pantalles i `main.dart`.

```text
lib/
  main.dart
  domain/
    models/objeto.dart
    models/usuario.dart
    repositories/objetos_repository.dart        ← contracte
    repositories/cuentas_repository.dart        ← contracte
  data/
    services/memoria_service.dart               ← fa de servidor
    repositories/objetos_memoria_repository.dart
    repositories/cuentas_memoria_repository.dart
  ui/
    core/                                       ← rutes, sessió i components comuns
    objetos/                                    ← tauler i formulari
    acceso/                                     ← entrar i crear un compte
    perfil/
```

## El domini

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

`autorId` pot ser `null`: alguns objectes els registra la consergeria, que no té compte. En els altres, servix per a saber si l’objecte és de l’usuari que ha entrat.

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

Fixa’t que `publicar` **no rep l’autor**. El contracte diu «en nom de l’usuari que ha iniciat sessió», i esbrinar qui és serà treball del servidor. Si l’enviara la pantalla, podria mentir.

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

`CuentaException` traduïx els rebutjos del servidor a motius que entén el domini. Així la pantalla podrà dir «Ya existe una cuenta con ese correo» sense conéixer els codis d’error de cap proveïdor.

## Les dades en memòria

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

Este servici guarda directament models del domini, sense DTO, perquè el substituirem molt prompte. Guardar una contrasenya en el codi, com ací, només és acceptable amb dades inventades: amb Supabase, l’aplicació no en guardarà cap.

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

## La sessió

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

És el mateix esquema d’[Una pantalla de càrrega en arrancar](../../../persistencia/datos-sensibles/pantalla-de-carga/), amb l’estat **comprovant** mentre es restaura la sessió. La diferència és que `entrar` i `crearCuenta` criden el repositori i, si este falla, deixen pujar l’excepció perquè la gestione el formulari.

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

El tauler, `/`, és públic. Publicar i veure el perfil exigixen sessió: sense ella, la política porta a `/acceso` i recorda en `desde` on anaves.

Continua amb [Pantalles i rutes](../pantallas/).
