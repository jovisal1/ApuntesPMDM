---
title: "Un repositori asíncron"
sidebar:
  order: 2
---

Comencem per les capes de dades: primer el contracte, que descriu el que l’aplicació pot demanar, i després el servici i el repositori que el complixen.

## El contracte torna `Future`

El contracte és el primer que canvia, perquè descriu el que l’aplicació pot demanar. En convertir-lo en asíncron, qualsevol implementació (en memòria, en disc o remota) podrà complir-lo.

`lib/domain/repositories/memes_repository.dart`

```dart
import '../models/plantilla.dart';
import '../models/usuario.dart';

abstract class MemesRepository {
  Future<List<Plantilla>> obtenerPlantillas();
  Future<Usuario?> buscarUsuario(String apodo, String correo);
}
```

Tan prompte com guardes el fitxer, l’analitzador marcarà errors en la implementació i en els ViewModels. És l’esperat: eixes són exactament les parts que hem d’adaptar.

## El servici simula l’espera

Mentre la font continue en memòria, afegirem una espera artificial amb `Future.delayed`. Així veurem en pantalla com es comporta l’aplicació quan les dades tarden, sense necessitar encara un servidor.

`lib/data/services/memes_local_service.dart` (canvien el constructor i les capçaleres dels mètodes; les dades són les mateixes)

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

Un mètode marcat amb `async` sempre torna un `Future`, encara que dins escriguem `return` amb una llista normal.

## El repositori espera el servici

Cada mètode del repositori espera el servici amb `await` i després convertix els DTO en models de domini, igual que abans.

`lib/data/repositories/memes_local_repository.dart` (els mètodes `_aPlantilla` i `_aUsuario` no canvien)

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

Fixa’t que la cerca i la conversió són les mateixes que abans. Només ha canviat **quan** es fan: quan arriben les dades.

:::caution[L’aplicació encara no compila]
Els ViewModels continuen tractant `obtenerPlantillas()` com si tornara una llista, així que l’analitzador marcarà errors en ells. Els resolem en la pàgina següent.
:::

Continua amb [ViewModels que carreguen dades](../viewmodels-que-cargan/).
