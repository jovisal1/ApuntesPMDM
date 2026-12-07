---
title: "El repositori sobre la base de dades"
sidebar:
  order: 4
---

El servici torna files; l’aplicació treballa amb models de domini. El repositori fa la conversió i complix el contracte, de manera que la resta de l’aplicació no sàpia que les dades venen de SQLite. En acabar esta pàgina, només canviarem la creació del repositori en `main.dart` per a passar de la memòria a la base de dades.

## El model `Meme`

`lib/domain/models/meme.dart`

```dart
import 'plantilla.dart';

class Meme {
  const Meme({
    required this.id,
    required this.plantilla,
    required this.textoSuperior,
    required this.textoInferior,
    required this.fecha,
  });

  final String id;
  final Plantilla plantilla;
  final String textoSuperior;
  final String textoInferior;
  final DateTime fecha;
}
```

El model conté la `Plantilla` completa, no només el seu identificador: la pantalla necessitarà el seu nom i la seua imatge per a dibuixar el mem. Igual que en la resta del domini, els identificadors són `String`, encara que en la base de dades siguen enters.

## El contracte s’amplia

`lib/domain/repositories/memes_repository.dart`

```dart
import '../models/meme.dart';
import '../models/plantilla.dart';
import '../models/usuario.dart';

abstract class MemesRepository {
  Future<List<Plantilla>> obtenerPlantillas();
  Future<Usuario?> buscarUsuario(String apodo, String correo);
  Future<Usuario?> buscarUsuarioPorId(String id);

  /// Memes del usuario, del más reciente al más antiguo.
  Future<List<Meme>> obtenerMemes(String usuarioId);

  /// Devuelve `false` si el usuario ya tenía un meme igual.
  Future<bool> guardarMeme({
    required String usuarioId,
    required String plantillaId,
    required String textoSuperior,
    required String textoInferior,
  });

  Future<void> borrarMeme(String memeId);
}
```

## El repositori en memòria també complix el contracte

El repositori en memòria, `MemesLocalRepository`, ja no complix el contracte i l’aplicació no compila. No l’esborres: servix per a fer proves sense base de dades i per a tornar-hi si alguna cosa falla. Afig-li els tres mètodes guardant els mems en una llista:

`lib/data/repositories/memes_local_repository.dart` (fragments; afig `import '../../domain/models/meme.dart';`)

```dart
class MemesLocalRepository implements MemesRepository {
  // Ya no puede ser `const`: guarda una lista que cambia.
  MemesLocalRepository(this._servicio);

  final MemesLocalService _servicio;
  final _memes = <({String usuarioId, Meme meme})>[];
  int _siguienteId = 1;

  // ... obtenerPlantillas, buscarUsuario y buscarUsuarioPorId no cambian

  @override
  Future<List<Meme>> obtenerMemes(String usuarioId) async => [
    for (final m in _memes.reversed)
      if (m.usuarioId == usuarioId) m.meme,
  ];

  @override
  Future<bool> guardarMeme({
    required String usuarioId,
    required String plantillaId,
    required String textoSuperior,
    required String textoInferior,
  }) async {
    final repetido = _memes.any(
      (m) =>
          m.usuarioId == usuarioId &&
          m.meme.plantilla.id == plantillaId &&
          m.meme.textoSuperior == textoSuperior &&
          m.meme.textoInferior == textoInferior,
    );
    if (repetido) return false;
    final plantillas = await obtenerPlantillas();
    _memes.add((
      usuarioId: usuarioId,
      meme: Meme(
        id: '${_siguienteId++}',
        plantilla: plantillas.firstWhere((p) => p.id == plantillaId),
        textoSuperior: textoSuperior,
        textoInferior: textoInferior,
        fecha: DateTime.now(),
      ),
    ));
    return true;
  }

  @override
  Future<void> borrarMeme(String memeId) async {
    _memes.removeWhere((m) => m.meme.id == memeId);
  }

  // ... _aPlantilla y _aUsuario como antes
}
```

Cada element de la llista és un *record* amb dos camps: l’usuari i el seu mem. `reversed` torna primer el més recent, igual que farà la consulta SQL. Estos mems es perden en tancar l’aplicació: per a conservar-los està la base de dades.

Com que el repositori ja no és `const`, en `main.dart` canvia `const repository = …` per `final repository = MemesLocalRepository(const MemesLocalService());` fins que el substituïsques pel de SQLite al final d’esta pàgina.

## La implementació amb SQLite

`lib/data/repositories/memes_sqlite_repository.dart`

```dart
import '../../domain/models/meme.dart';
import '../../domain/models/plantilla.dart';
import '../../domain/models/usuario.dart';
import '../../domain/repositories/memes_repository.dart';
import '../services/memes_sqlite_service.dart';

class MemesSqliteRepository implements MemesRepository {
  const MemesSqliteRepository(this._servicio);

  final MemesSqliteService _servicio;

  @override
  Future<List<Plantilla>> obtenerPlantillas() async {
    final filas = await _servicio.leerPlantillas();
    return List.unmodifiable(filas.map(_aPlantilla));
  }

  @override
  Future<Usuario?> buscarUsuario(String apodo, String correo) async {
    final fila = await _servicio.buscarUsuario(apodo, correo);
    return fila == null ? null : _aUsuario(fila);
  }

  @override
  Future<Usuario?> buscarUsuarioPorId(String id) async {
    final numero = int.tryParse(id);
    if (numero == null) return null;
    final fila = await _servicio.buscarUsuarioPorId(numero);
    return fila == null ? null : _aUsuario(fila);
  }

  @override
  Future<List<Meme>> obtenerMemes(String usuarioId) async {
    final filas = await _servicio.leerMemes(int.parse(usuarioId));
    return List.unmodifiable(
      filas.map(
        (f) => Meme(
          id: f['id'].toString(),
          plantilla: Plantilla(
            id: f['plantilla_id'].toString(),
            nombre: f['nombre'] as String,
            imagenUrl: f['imagen_url'] as String,
          ),
          textoSuperior: f['texto_superior'] as String,
          textoInferior: f['texto_inferior'] as String,
          fecha: DateTime.parse(f['fecha'] as String),
        ),
      ),
    );
  }

  @override
  Future<bool> guardarMeme({
    required String usuarioId,
    required String plantillaId,
    required String textoSuperior,
    required String textoInferior,
  }) async {
    final id = await _servicio.insertarMeme(
      usuarioId: int.parse(usuarioId),
      plantillaId: int.parse(plantillaId),
      textoSuperior: textoSuperior,
      textoInferior: textoInferior,
      fecha: DateTime.now(),
    );
    return id > 0;
  }

  @override
  Future<void> borrarMeme(String memeId) =>
      _servicio.borrarMeme(int.parse(memeId));

  Plantilla _aPlantilla(Fila f) => Plantilla(
    id: f['id'].toString(),
    nombre: f['nombre'] as String,
    imagenUrl: f['imagen_url'] as String,
  );

  Usuario _aUsuario(Fila f) => Usuario(
    id: f['id'].toString(),
    apodo: f['apodo'] as String,
    nombre: f['nombre'] as String,
    correo: f['correo'] as String,
  );
}
```

## Convertir files en models

Cada valor d’una fila és `Object?`, perquè una columna pot contindre text, números o `NULL`. Per a usar-lo, el convertim al tipus que esperem:

- **`f['nombre'] as String`** afirma que el valor és un text. Si no ho fora, per exemple perquè la columna es diu d’una altra manera, l’aplicació llançaria un error en llegir-lo. Eixe error apareix tan prompte com es prova la pantalla, no més tard amb dades equivocades.
- **`f['id'].toString()`** convertix l’enter de la base de dades en el `String` que usa el domini.
- **`DateTime.parse`** reconstruïx la data a partir del text ISO 8601 que guardem.
- **`int.parse` / `int.tryParse`** fan el camí contrari en consultar. En `buscarUsuarioPorId` usem `tryParse`, perquè l’identificador ve de l’emmagatzematge segur i podria no ser un número; en eixe cas, no hi ha usuari.

Les conversions repetides van a mètodes privats (`_aPlantilla`, `_aUsuario`). Així, si canvia una columna, només cal corregir un lloc.

## Canviar d’implementació en `main`

En `main.dart`, substituïx la creació del repositori:

```dart
final repository = MemesSqliteRepository(
  MemesSqliteService(BaseDatosService()),
);
```

Substituïx també les importacions de `MemesLocalRepository` i `MemesLocalService` per les de `MemesSqliteRepository`, `MemesSqliteService` i `BaseDatosService`. És l’únic canvi necessari fora de la capa de dades. Les pantalles, el router i els ViewModels continuen rebent un `MemesRepository` i no saben que ara darrere hi ha una base de dades. Este és l’avantatge d’haver separat el contracte de la seua implementació.

Torna a executar l’aplicació. Les plantilles, el login i la sessió recordada han de funcionar igual que abans, amb una diferència visible: les plantilles apareixen ordenades per nom (Ancient Aliens, Bad Luck Brian, Disaster Girl…), perquè la consulta usa `orderBy: 'nombre'`. Les dades ja ixen de SQLite.

Continua amb [Guardar i mostrar els teus mems](../mis-memes/).
