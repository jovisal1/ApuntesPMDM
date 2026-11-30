---
title: "El repositori sobre la base de dades"
sidebar:
  order: 4
---

El servici torna files; l’aplicació treballa amb models de domini. El repositori fa la conversió i complix el contracte, de manera que la resta de l’aplicació no sàpia que les dades venen de SQLite. En acabar esta pàgina, només canviarem la creació del repositori en `main.dart` per a passar de la memòria a la base de dades.

## El model `Inscripcion`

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

El model conté el `Taller` complet, no només el seu identificador: la pantalla necessitarà el títol. Igual que en la resta del domini, els identificadors són `String`, encara que en la base de dades siguen enters.

## El contracte s’amplia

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

## El repositori en memòria també complix el contracte

El repositori en memòria, `InscripcionesLocalRepository`, ja no complix el contracte i l’aplicació no compila. No l’esborres: el continua usant `InscripcionEjemploPantalla`, la demostració del formulari del catàleg, i a més servix per a fer proves sense base de dades. Afig-li els tres mètodes guardant les inscripcions en una llista:

`lib/data/repositories/inscripciones_local_repository.dart` (fragments; afig `import '../../domain/models/inscripcion.dart';`)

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

Cada element de la llista és un *record* amb dos camps: l’usuari i la seua inscripció. `reversed` torna primer la més recent, igual que farà la consulta SQL. Estes inscripcions es perden en tancar l’aplicació: per a conservar-les hi ha la base de dades.

## La implementació amb SQLite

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

## Convertir files en models

Cada valor d’una fila és `Object?`, perquè una columna pot contindre text, números o `NULL`. Per a usar-lo, el convertim al tipus que esperem:

- **`f['titulo'] as String`** afirma que el valor és un text. Si no ho fora, per exemple perquè la columna es diu d’una altra manera, l’aplicació llançaria un error en llegir-lo. Eixe error apareix tan prompte com es prova la pantalla, no més tard amb dades equivocades.
- **`f['id'].toString()`** convertix l’enter de la base de dades en el `String` que usa el domini.
- **`DateTime.parse`** reconstruïx la data a partir del text ISO 8601 que guardem.
- **`int.parse` / `int.tryParse`** fan el camí contrari en consultar. En `buscarUsuarioPorId` usem `tryParse`, perquè l’identificador ve de l’emmagatzematge segur i podria no ser un número; en eixe cas, no hi ha usuari.

Les conversions repetides van a mètodes privats (`_aTaller`, `_aUsuario`). Així, si canvia una columna, només cal corregir un lloc.

## Canviar d’implementació en `main`

En `main.dart`, substituïx la creació del repositori:

```dart
final baseDatos = BaseDatosService();
final repository = InscripcionesSqliteRepository(InscripcionesSqliteService(baseDatos));
```

Afig també les importacions d’`InscripcionesSqliteRepository`, `InscripcionesSqliteService` i `BaseDatosService`. És l’únic canvi necessari fora de la capa de dades. Les pantalles, el router i els ViewModels continuen rebent un `InscripcionesRepository` i no saben que ara darrere hi ha una base de dades. Este és l’avantatge d’haver separat el contracte de la seua implementació des de la unitat de formularis.

Torna a executar l’aplicació. El catàleg, el formulari i Mi cuenta protegida han de funcionar igual que abans, amb una diferència visible: els tallers apareixen ordenats per títol (Cerámica, Fotografía, Huerto urbano), perquè la consulta usa `orderBy: 'titulo'`. Les dades ja ixen de SQLite.

Continua amb [Mostrar les inscripcions](../mis-inscripciones/).
