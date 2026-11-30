---
title: "El repositorio sobre la base de datos"
sidebar:
  order: 4
---

El servicio devuelve filas; la aplicación trabaja con modelos de dominio. El repositorio hace la conversión y cumple el contrato, de modo que el resto de la aplicación no sepa que los datos vienen de SQLite. Al terminar esta página, solo cambiaremos la creación del repositorio en `main.dart` para pasar de la memoria a la base de datos.

## El modelo `Inscripcion`

`lib/domain/models/inscripcion.dart`

```dart
import 'taller.dart';

class Inscripcion {
  const Inscripcion({required this.id, required this.taller, required this.fecha});

  final String id;
  final Taller taller;
  final DateTime fecha;
}
```

El modelo contiene el `Taller` completo, no solo su identificador: la pantalla necesitará el título. Igual que en el resto del dominio, los identificadores son `String`, aunque en la base de datos sean enteros.

## El contrato se amplía

`lib/domain/repositories/inscripciones_repository.dart`

```dart
import '../models/inscripcion.dart';
import '../models/taller.dart';
import '../models/usuario_inscripcion.dart';

abstract class InscripcionesRepository {
  Future<List<Taller>> obtenerTalleres();
  Future<UsuarioInscripcion?> buscarUsuario(String nombre, String correo);
  Future<UsuarioInscripcion?> buscarUsuarioPorId(String id);

  Future<List<Inscripcion>> obtenerInscripciones(String usuarioId);

  /// Devuelve `false` si el usuario ya estaba inscrito en ese taller.
  Future<bool> inscribir(String usuarioId, String tallerId);

  Future<void> cancelar(String inscripcionId);
}
```

## El repositorio en memoria también cumple el contrato

El repositorio en memoria, `InscripcionesLocalRepository`, ya no cumple el contrato y la aplicación no compila. No lo borres: lo sigue usando `InscripcionEjemploPantalla`, la demostración del formulario del catálogo, y además sirve para hacer pruebas sin base de datos. Añádele los tres métodos guardando las inscripciones en una lista:

`lib/data/repositories/inscripciones_local_repository.dart` (fragmentos; añade `import '../../domain/models/inscripcion.dart';`)

```dart
class InscripcionesLocalRepository implements InscripcionesRepository {
  // Ya no puede ser `const`: guarda una lista que cambia.
  InscripcionesLocalRepository(this._servicio);

  final InscripcionesLocalService _servicio;
  final _inscripciones = <({String usuarioId, Inscripcion inscripcion})>[];
  int _siguienteId = 1;

  // ... obtenerTalleres, buscarUsuario y buscarUsuarioPorId no cambian

  @override
  Future<List<Inscripcion>> obtenerInscripciones(String usuarioId) async => [
    for (final i in _inscripciones.reversed)
      if (i.usuarioId == usuarioId) i.inscripcion,
  ];

  @override
  Future<bool> inscribir(String usuarioId, String tallerId) async {
    final repetida = _inscripciones.any(
      (i) => i.usuarioId == usuarioId && i.inscripcion.taller.id == tallerId,
    );
    if (repetida) return false;
    final talleres = await obtenerTalleres();
    _inscripciones.add((
      usuarioId: usuarioId,
      inscripcion: Inscripcion(
        id: '${_siguienteId++}',
        taller: talleres.firstWhere((t) => t.id == tallerId),
        fecha: DateTime.now(),
      ),
    ));
    return true;
  }

  @override
  Future<void> cancelar(String inscripcionId) async {
    _inscripciones.removeWhere((i) => i.inscripcion.id == inscripcionId);
  }
}
```

Cada elemento de la lista es un *record* con dos campos: el usuario y su inscripción. `reversed` devuelve primero la más reciente, igual que hará la consulta SQL. Estas inscripciones se pierden al cerrar la aplicación: para conservarlas está la base de datos.

## La implementación con SQLite

`lib/data/repositories/inscripciones_sqlite_repository.dart`

```dart
import '../../domain/models/inscripcion.dart';
import '../../domain/models/taller.dart';
import '../../domain/models/usuario_inscripcion.dart';
import '../../domain/repositories/inscripciones_repository.dart';
import '../services/inscripciones_sqlite_service.dart';

class InscripcionesSqliteRepository implements InscripcionesRepository {
  const InscripcionesSqliteRepository(this._servicio);

  final InscripcionesSqliteService _servicio;

  @override
  Future<List<Taller>> obtenerTalleres() async {
    final filas = await _servicio.leerTalleres();
    return List.unmodifiable(filas.map(_aTaller));
  }

  @override
  Future<UsuarioInscripcion?> buscarUsuario(String nombre, String correo) async {
    final fila = await _servicio.buscarUsuario(nombre, correo);
    return fila == null ? null : _aUsuario(fila);
  }

  @override
  Future<UsuarioInscripcion?> buscarUsuarioPorId(String id) async {
    final numero = int.tryParse(id);
    if (numero == null) return null;
    final fila = await _servicio.buscarUsuarioPorId(numero);
    return fila == null ? null : _aUsuario(fila);
  }

  @override
  Future<List<Inscripcion>> obtenerInscripciones(String usuarioId) async {
    final filas = await _servicio.leerInscripciones(int.parse(usuarioId));
    return List.unmodifiable(filas.map(
      (f) => Inscripcion(
        id: f['id'].toString(),
        taller: Taller(id: f['taller_id'].toString(), titulo: f['titulo'] as String),
        fecha: DateTime.parse(f['fecha'] as String),
      ),
    ));
  }

  @override
  Future<bool> inscribir(String usuarioId, String tallerId) async {
    final id = await _servicio.insertarInscripcion(
      int.parse(usuarioId),
      int.parse(tallerId),
      DateTime.now(),
    );
    return id > 0;
  }

  @override
  Future<void> cancelar(String inscripcionId) =>
      _servicio.borrarInscripcion(int.parse(inscripcionId));

  Taller _aTaller(Fila f) => Taller(id: f['id'].toString(), titulo: f['titulo'] as String);

  UsuarioInscripcion _aUsuario(Fila f) => UsuarioInscripcion(
    id: f['id'].toString(),
    nombre: f['nombre'] as String,
    apellidos: f['apellidos'] as String,
    correo: f['correo'] as String,
    telefono: f['telefono'] as String,
    localidad: f['localidad'] as String,
  );
}
```

## Convertir filas en modelos

Cada valor de una fila es `Object?`, porque una columna puede contener texto, números o `NULL`. Para usarlo, lo convertimos al tipo que esperamos:

- **`f['titulo'] as String`** afirma que el valor es un texto. Si no lo fuera, por ejemplo porque la columna se llama de otra forma, la aplicación lanzaría un error al leerlo. Ese error aparece en cuanto se prueba la pantalla, no más tarde con datos equivocados.
- **`f['id'].toString()`** convierte el entero de la base de datos en el `String` que usa el dominio.
- **`DateTime.parse`** reconstruye la fecha a partir del texto ISO 8601 que guardamos.
- **`int.parse` / `int.tryParse`** hacen el camino contrario al consultar. En `buscarUsuarioPorId` usamos `tryParse`, porque el identificador viene del almacenamiento seguro y podría no ser un número; en ese caso, no hay usuario.

Las conversiones repetidas van a métodos privados (`_aTaller`, `_aUsuario`). Así, si cambia una columna, solo hay que corregir un sitio.

## Cambiar de implementación en `main`

En `main.dart`, sustituye la creación del repositorio:

```dart
final baseDatos = BaseDatosService();
final repository = InscripcionesSqliteRepository(InscripcionesSqliteService(baseDatos));
```

Añade también las importaciones de `InscripcionesSqliteRepository`, `InscripcionesSqliteService` y `BaseDatosService`. Es el único cambio necesario fuera de la capa de datos. Las pantallas, el router y los ViewModels siguen recibiendo un `InscripcionesRepository` y no saben que ahora detrás hay una base de datos. Esta es la ventaja de haber separado el contrato de su implementación desde la unidad de formularios.

Vuelve a ejecutar la aplicación. El catálogo, el formulario y Mi cuenta protegida deben funcionar igual que antes, con una diferencia visible: los talleres aparecen ordenados por título (Cerámica, Fotografía, Huerto urbano), porque la consulta usa `orderBy: 'titulo'`. Los datos ya salen de SQLite.

Continúa con [Mostrar las inscripciones](../mis-inscripciones/).
