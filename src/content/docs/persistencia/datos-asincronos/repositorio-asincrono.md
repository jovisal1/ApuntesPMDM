---
title: "Un repositorio asíncrono"
sidebar:
  order: 2
---

Empezamos por las capas de datos: primero el contrato, que describe lo que la aplicación puede pedir, y después el servicio y el repositorio que lo cumplen.

## El contrato devuelve `Future`

El contrato es lo primero que cambia, porque describe lo que la aplicación puede pedir. Al convertirlo en asíncrono, cualquier implementación (en memoria, en disco o remota) podrá cumplirlo.

`lib/domain/repositories/memes_repository.dart`

```dart
import '../models/plantilla.dart';
import '../models/usuario.dart';

abstract class MemesRepository {
  Future<List<Plantilla>> obtenerPlantillas();
  Future<Usuario?> buscarUsuario(String apodo, String correo);
}
```

En cuanto guardes el archivo, el analizador marcará errores en la implementación y en los ViewModels. Es lo esperado: esas son exactamente las partes que tenemos que adaptar.

## El servicio simula la espera

Mientras la fuente siga en memoria, añadiremos una espera artificial con `Future.delayed`. Así veremos en pantalla cómo se comporta la aplicación cuando los datos tardan, sin necesitar todavía un servidor.

`lib/data/services/memes_local_service.dart` (cambian el constructor y las cabeceras de los métodos; los datos son los mismos)

```dart
class MemesLocalService {
  const MemesLocalService({
    this.espera = const Duration(milliseconds: 800),
  });

  /// Tiempo que simula una lectura lenta. Pon `Duration.zero` en las pruebas.
  final Duration espera;

  Future<List<UsuarioDto>> leerUsuarios() async {
    await Future.delayed(espera);
    return const [
      // ... los mismos tres usuarios de antes
    ];
  }

  Future<List<PlantillaDto>> leerPlantillas() async {
    await Future.delayed(espera);
    return const [
      // ... las mismas ocho plantillas de antes
    ];
  }
}
```

Un método marcado con `async` siempre devuelve un `Future`, aunque dentro escribamos `return` con una lista normal.

## El repositorio espera al servicio

Cada método del repositorio espera al servicio con `await` y después convierte los DTO en modelos de dominio, igual que antes.

`lib/data/repositories/memes_local_repository.dart` (los métodos `_aPlantilla` y `_aUsuario` no cambian)

```dart
class MemesLocalRepository implements MemesRepository {
  const MemesLocalRepository(this._servicio);

  final MemesLocalService _servicio;

  @override
  Future<List<Plantilla>> obtenerPlantillas() async {
    final dtos = await _servicio.leerPlantillas();
    return List.unmodifiable(dtos.map(_aPlantilla));
  }

  @override
  Future<Usuario?> buscarUsuario(String apodo, String correo) async {
    final apodoBuscado = apodo.trim().toLowerCase();
    final correoBuscado = correo.trim().toLowerCase();
    final dtos = await _servicio.leerUsuarios();
    for (final dto in dtos) {
      if (dto.alias == apodoBuscado && dto.email.toLowerCase() == correoBuscado) {
        return _aUsuario(dto);
      }
    }
    return null;
  }

  // ... _aPlantilla y _aUsuario como antes
}
```

Fíjate en que la búsqueda y la conversión son las mismas que antes. Solo ha cambiado **cuándo** se hacen: cuando llegan los datos.

:::caution[La aplicación todavía no compila]
Los ViewModels siguen tratando `obtenerPlantillas()` como si devolviera una lista, así que el analizador marcará errores en ellos. Los resolvemos en la página siguiente.
:::

Continúa con [ViewModels que cargan datos](../viewmodels-que-cargan/).
