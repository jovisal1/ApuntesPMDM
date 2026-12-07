---
title: "El repositorio sobre la base de datos"
sidebar:
  order: 4
---

El servicio devuelve filas; la aplicación trabaja con modelos de dominio. El repositorio hace la conversión y cumple el contrato, de modo que el resto de la aplicación no sepa que los datos vienen de SQLite. Al terminar esta página, solo cambiaremos la creación del repositorio en `main.dart` para pasar de la memoria a la base de datos.

## El modelo `Meme`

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

El modelo contiene la `Plantilla` completa, no solo su identificador: la pantalla necesitará su nombre y su imagen para dibujar el meme. Igual que en el resto del dominio, los identificadores son `String`, aunque en la base de datos sean enteros.

## El contrato se amplía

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

## El repositorio en memoria también cumple el contrato

El repositorio en memoria, `MemesLocalRepository`, ya no cumple el contrato y la aplicación no compila. No lo borres: sirve para hacer pruebas sin base de datos y para volver a él si algo falla. Añádele los tres métodos guardando los memes en una lista:

`lib/data/repositories/memes_local_repository.dart` (fragmentos; añade `import '../../domain/models/meme.dart';`)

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

Cada elemento de la lista es un *record* con dos campos: el usuario y su meme. `reversed` devuelve primero el más reciente, igual que hará la consulta SQL. Estos memes se pierden al cerrar la aplicación: para conservarlos está la base de datos.

Como el repositorio ya no es `const`, en `main.dart` cambia `const repository = …` por `final repository = MemesLocalRepository(const MemesLocalService());` hasta que lo sustituyas por el de SQLite al final de esta página.

## La implementación con SQLite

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

## Convertir filas en modelos

Cada valor de una fila es `Object?`, porque una columna puede contener texto, números o `NULL`. Para usarlo, lo convertimos al tipo que esperamos:

- **`f['nombre'] as String`** afirma que el valor es un texto. Si no lo fuera, por ejemplo porque la columna se llama de otra forma, la aplicación lanzaría un error al leerlo. Ese error aparece en cuanto se prueba la pantalla, no más tarde con datos equivocados.
- **`f['id'].toString()`** convierte el entero de la base de datos en el `String` que usa el dominio.
- **`DateTime.parse`** reconstruye la fecha a partir del texto ISO 8601 que guardamos.
- **`int.parse` / `int.tryParse`** hacen el camino contrario al consultar. En `buscarUsuarioPorId` usamos `tryParse`, porque el identificador viene del almacenamiento seguro y podría no ser un número; en ese caso, no hay usuario.

Las conversiones repetidas van a métodos privados (`_aPlantilla`, `_aUsuario`). Así, si cambia una columna, solo hay que corregir un sitio.

## Cambiar de implementación en `main`

En `main.dart`, sustituye la creación del repositorio:

```dart
final repository = MemesSqliteRepository(
  MemesSqliteService(BaseDatosService()),
);
```

Sustituye también las importaciones de `MemesLocalRepository` y `MemesLocalService` por las de `MemesSqliteRepository`, `MemesSqliteService` y `BaseDatosService`. Es el único cambio necesario fuera de la capa de datos. Las pantallas, el router y los ViewModels siguen recibiendo un `MemesRepository` y no saben que ahora detrás hay una base de datos. Esta es la ventaja de haber separado el contrato de su implementación.

Vuelve a ejecutar la aplicación. Las plantillas, el login y la sesión recordada deben funcionar igual que antes, con una diferencia visible: las plantillas aparecen ordenadas por nombre (Ancient Aliens, Bad Luck Brian, Disaster Girl…), porque la consulta usa `orderBy: 'nombre'`. Los datos ya salen de SQLite.

Continúa con [Guardar y mostrar tus memes](../mis-memes/).
