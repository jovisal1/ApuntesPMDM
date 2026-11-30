---
title: "Un repositorio asíncrono"
sidebar:
  order: 2
---

Empezamos por las capas de datos: primero el contrato, que describe lo que la aplicación puede pedir, y después el servicio y el repositorio que lo cumplen.

## El contrato devuelve `Future`

El contrato es lo primero que cambia, porque describe lo que la aplicación puede pedir. Al convertirlo en asíncrono, cualquier implementación (en memoria, en disco o remota) podrá cumplirlo.

`lib/domain/repositories/inscripciones_repository.dart`

```dart
import '../models/usuario_inscripcion.dart';
import '../models/taller.dart';

abstract class InscripcionesRepository {
  Future<List<Taller>> obtenerTalleres();
  Future<UsuarioInscripcion?> buscarUsuario(String nombre, String correo);
}
```

En cuanto guardes el archivo, el analizador marcará errores en la implementación y en los ViewModels. Es lo esperado: esas son exactamente las partes que tenemos que adaptar.

## El servicio simula la espera

Mientras la fuente siga en memoria, añadiremos una espera artificial con `Future.delayed`. Así veremos en pantalla cómo se comporta la aplicación cuando los datos tardan, sin necesitar todavía un servidor.

`lib/data/services/inscripciones_local_service.dart` (cambian las cabeceras de los métodos; los datos son los mismos)

```dart
class InscripcionesLocalService {
  const InscripcionesLocalService({
    this.espera = const Duration(milliseconds: 800),
  });

  /// Tiempo que simula una lectura lenta. Pon `Duration.zero` en las pruebas.
  final Duration espera;

  Future<List<UsuarioInscripcionDto>> leerUsuarios() async {
    await Future.delayed(espera);
    return const [
      // ... las mismas fichas de antes
    ];
  }

  Future<List<TallerDto>> leerTalleres() async {
    await Future.delayed(espera);
    return const [
      TallerDto(codigo: 10, etiqueta: 'Fotografía'),
      TallerDto(codigo: 20, etiqueta: 'Cerámica'),
      TallerDto(codigo: 30, etiqueta: 'Huerto urbano'),
    ];
  }
}
```

Un método marcado con `async` siempre devuelve un `Future`, aunque dentro escribamos `return` con una lista normal.

## El repositorio espera al servicio

Antes, el repositorio transformaba los datos en su constructor. Un constructor no puede usar `await`, así que la transformación pasa a los métodos. Cada método espera al servicio y convierte los DTO en modelos de dominio, igual que antes.

`lib/data/repositories/inscripciones_local_repository.dart`

```dart
import '../../domain/models/usuario_inscripcion.dart';
import '../../domain/models/taller.dart';
import '../../domain/repositories/inscripciones_repository.dart';
import '../services/inscripciones_local_service.dart';

class InscripcionesLocalRepository implements InscripcionesRepository {
  const InscripcionesLocalRepository(this._servicio);

  final InscripcionesLocalService _servicio;

  @override
  Future<List<Taller>> obtenerTalleres() async {
    final dtos = await _servicio.leerTalleres();
    return List.unmodifiable(
      dtos.map((dto) => Taller(id: dto.codigo.toString(), titulo: dto.etiqueta)),
    );
  }

  @override
  Future<UsuarioInscripcion?> buscarUsuario(String nombre, String correo) async {
    final nombreBuscado = nombre.trim().toLowerCase();
    final correoBuscado = correo.trim().toLowerCase();
    final dtos = await _servicio.leerUsuarios();
    for (final dto in dtos) {
      if (dto.nombrePila.toLowerCase() == nombreBuscado &&
          dto.email.toLowerCase() == correoBuscado) {
        return UsuarioInscripcion(
          id: dto.codigo.toString(),
          nombre: dto.nombrePila,
          apellidos: dto.apellidos,
          correo: dto.email,
          telefono: dto.telefono,
          localidad: dto.poblacion,
        );
      }
    }
    return null;
  }
}
```

Fíjate en que la búsqueda y la conversión son las mismas que antes. Solo ha cambiado **cuándo** se hacen: cuando llegan los datos, no al crear el repositorio.

:::caution[La aplicación todavía no compila]
Los ViewModels siguen tratando `obtenerTalleres()` como si devolviera una lista, así que el analizador marcará errores en ellos. Los resolvemos en la página siguiente.
:::

Continúa con [ViewModels que cargan datos](../viewmodels-que-cargan/).
