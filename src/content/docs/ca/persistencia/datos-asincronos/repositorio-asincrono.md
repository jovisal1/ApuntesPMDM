---
title: "Un repositori asíncron"
sidebar:
  order: 2
---

Comencem per les capes de dades: primer el contracte, que descriu el que l’aplicació pot demanar, i després el servici i el repositori que el complixen.

## El contracte torna `Future`

El contracte és el primer que canvia, perquè descriu el que l’aplicació pot demanar. En convertir-lo en asíncron, qualsevol implementació (en memòria, en disc o remota) podrà complir-lo.

`lib/domain/repositories/inscripciones_repository.dart`

```dart
import '../models/usuario_inscripcion.dart';
import '../models/taller.dart';

abstract class InscripcionesRepository {
  Future<List<Taller>> obtenerTalleres();
  Future<UsuarioInscripcion?> buscarUsuario(String nombre, String correo);
}
```

Tan prompte com guardes el fitxer, l’analitzador marcarà errors en la implementació i en els ViewModels. És l’esperat: eixes són exactament les parts que hem d’adaptar.

## El servici simula l’espera

Mentre la font continue en memòria, afegirem una espera artificial amb `Future.delayed`. Així veurem en pantalla com es comporta l’aplicació quan les dades tarden, sense necessitar encara un servidor.

`lib/data/services/inscripciones_local_service.dart` (canvien les capçaleres dels mètodes; les dades són les mateixes)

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

Un mètode marcat amb `async` sempre torna un `Future`, encara que dins escrivim `return` amb una llista normal.

## El repositori espera el servici

Abans, el repositori transformava les dades en el seu constructor. Un constructor no pot usar `await`, així que la transformació passa als mètodes. Cada mètode espera el servici i convertix els DTO en models de domini, igual que abans.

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

Fixa’t que la cerca i la conversió són les mateixes que abans. Només ha canviat **quan** es fan: quan arriben les dades, no en crear el repositori.

:::caution[L’aplicació encara no compila]
Els ViewModels continuen tractant `obtenerTalleres()` com si tornara una llista, així que l’analitzador hi marcarà errors. Els resolem en la pàgina següent.
:::

Continua amb [ViewModels que carreguen dades](../viewmodels-que-cargan/).
