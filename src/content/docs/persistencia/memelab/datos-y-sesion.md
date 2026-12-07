---
title: "Datos y sesión"
sidebar:
  order: 2
---

Empezamos por las capas que no dibujan nada: el dominio, los datos y el estado de la sesión. Todo funciona en memoria y de forma **síncrona**, igual que en [Datos por capas](../../../formularis-i-navegacio/formulario-con-viewmodel/datos-por-capas/).

## Los modelos del dominio

Una **plantilla** es la imagen de partida de un meme. Un **usuario** es una de las personas de ejemplo que pueden entrar en la aplicación.

`lib/domain/models/plantilla.dart`

```dart
class Plantilla {
  const Plantilla({
    required this.id,
    required this.nombre,
    required this.imagenUrl,
  });

  final String id;
  final String nombre;
  final String imagenUrl;
}
```

`lib/domain/models/usuario.dart`

```dart
class Usuario {
  const Usuario({
    required this.id,
    required this.apodo,
    required this.nombre,
    required this.correo,
  });

  final String id;
  final String apodo;
  final String nombre;
  final String correo;
}
```

El **apodo** es el nombre corto que se verá en el muro (`@ana`). Lo usaremos, junto con el correo, para entrar.

## Los DTO y el servicio

El servicio simula una fuente de datos externa con sus propios nombres de campo (`codigo`, `titulo`, `alias`…). Los DTO reflejan ese formato y el repositorio lo convertirá en modelos del dominio.

`lib/data/models/plantilla_dto.dart`

```dart
class PlantillaDto {
  const PlantillaDto({
    required this.codigo,
    required this.titulo,
    required this.url,
  });

  final int codigo;
  final String titulo;
  final String url;
}
```

`lib/data/models/usuario_dto.dart`

```dart
class UsuarioDto {
  const UsuarioDto({
    required this.codigo,
    required this.alias,
    required this.nombre,
    required this.email,
  });

  final int codigo;
  final String alias;
  final String nombre;
  final String email;
}
```

`lib/data/services/memes_local_service.dart`

```dart
import '../models/plantilla_dto.dart';
import '../models/usuario_dto.dart';

class MemesLocalService {
  const MemesLocalService();

  List<UsuarioDto> leerUsuarios() => const [
    UsuarioDto(codigo: 1, alias: 'ana', nombre: 'Ana', email: 'ana@memelab.es'),
    UsuarioDto(codigo: 2, alias: 'pau', nombre: 'Pau', email: 'pau@memelab.es'),
    UsuarioDto(codigo: 3, alias: 'lucia', nombre: 'Lucía', email: 'lucia@memelab.es'),
  ];

  List<PlantillaDto> leerPlantillas() => const [
    PlantillaDto(codigo: 1, titulo: 'One Does Not Simply', url: 'https://i.imgflip.com/1bij.jpg'),
    PlantillaDto(codigo: 2, titulo: 'Disaster Girl', url: 'https://i.imgflip.com/23ls.jpg'),
    PlantillaDto(codigo: 3, titulo: 'Ancient Aliens', url: 'https://i.imgflip.com/26am.jpg'),
    PlantillaDto(codigo: 4, titulo: 'Bad Luck Brian', url: 'https://i.imgflip.com/1bip.jpg'),
    PlantillaDto(codigo: 5, titulo: 'Roll Safe', url: 'https://i.imgflip.com/1h7in3.jpg'),
    PlantillaDto(codigo: 6, titulo: 'Hide the Pain Harold', url: 'https://i.imgflip.com/gk5el.jpg'),
    PlantillaDto(codigo: 7, titulo: 'Futurama Fry', url: 'https://i.imgflip.com/1bgw.jpg'),
    PlantillaDto(codigo: 8, titulo: 'Waiting Skeleton', url: 'https://i.imgflip.com/2fm6x.jpg'),
  ];
}
```

Las direcciones de las imágenes son las de las plantillas en imgflip. Si alguna dejara de funcionar, cámbiala por otra de [imgflip.com/memetemplates](https://imgflip.com/memetemplates): abre la plantilla, pulsa con el botón derecho sobre la imagen y copia su dirección.

## El contrato y el repositorio

`lib/domain/repositories/memes_repository.dart`

```dart
import '../models/plantilla.dart';
import '../models/usuario.dart';

abstract class MemesRepository {
  List<Plantilla> obtenerPlantillas();
  Usuario? buscarUsuario(String apodo, String correo);
}
```

`lib/data/repositories/memes_local_repository.dart`

```dart
import '../../domain/models/plantilla.dart';
import '../../domain/models/usuario.dart';
import '../../domain/repositories/memes_repository.dart';
import '../models/plantilla_dto.dart';
import '../models/usuario_dto.dart';
import '../services/memes_local_service.dart';

class MemesLocalRepository implements MemesRepository {
  const MemesLocalRepository(this._servicio);

  final MemesLocalService _servicio;

  @override
  List<Plantilla> obtenerPlantillas() =>
      List.unmodifiable(_servicio.leerPlantillas().map(_aPlantilla));

  @override
  Usuario? buscarUsuario(String apodo, String correo) {
    final apodoBuscado = apodo.trim().toLowerCase();
    final correoBuscado = correo.trim().toLowerCase();
    for (final dto in _servicio.leerUsuarios()) {
      if (dto.alias == apodoBuscado && dto.email.toLowerCase() == correoBuscado) {
        return _aUsuario(dto);
      }
    }
    return null;
  }

  Plantilla _aPlantilla(PlantillaDto dto) => Plantilla(
    id: dto.codigo.toString(),
    nombre: dto.titulo,
    imagenUrl: dto.url,
  );

  Usuario _aUsuario(UsuarioDto dto) => Usuario(
    id: dto.codigo.toString(),
    apodo: dto.alias,
    nombre: dto.nombre,
    correo: dto.email,
  );
}
```

- **`_aPlantilla` y `_aUsuario`** convierten cada DTO en su modelo. El código numérico pasa a ser un identificador de texto, como en el resto del dominio.
- **`buscarUsuario`** compara el apodo y el correo sin distinguir mayúsculas ni espacios al principio o al final. Si no encuentra a nadie, devuelve `null`.

## La sesión

La sesión es un ViewModel compartido que guarda el usuario que ha entrado y avisa cuando cambia, igual que en [Acceso a rutas protegidas](../../../formularis-i-navegacio/navegacion-avanzada/rutas-protegidas/).

`lib/ui/core/view_models/sesion_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/usuario.dart';

class SesionViewModel extends ChangeNotifier {
  Usuario? _usuario;

  Usuario? get usuario => _usuario;
  bool get activa => _usuario != null;

  void iniciarSesion(Usuario usuario) {
    _usuario = usuario;
    notifyListeners();
  }

  void cerrarSesion() {
    _usuario = null;
    notifyListeners();
  }
}
```

## La política de acceso

La pestaña **Mis memes** solo está disponible con la sesión iniciada. La regla vive en una función pura, como ya hiciste en Navegación avanzada:

`lib/ui/core/redireccion_sesion.dart`

```dart
const rutaPlantillas = '/plantillas';
const rutaLogin = '/login';
const rutaMisMemes = '/mis-memes';

/// Rutas que exigen sesión. Para proteger otra, basta con añadirla aquí.
const rutasProtegidas = {rutaMisMemes};

/// Quita la barra final para que `/mis-memes/` y `/mis-memes` se traten igual.
String _normalizar(String path) =>
    path.length > 1 && path.endsWith('/')
    ? path.substring(0, path.length - 1)
    : path;

bool esRutaProtegida(Uri ubicacion) =>
    rutasProtegidas.contains(_normalizar(ubicacion.path));

/// Destino tras el login. Solo acepta rutas protegidas internas;
/// cualquier otro valor lleva a Mis memes.
String destinoTrasLogin(String? from) {
  final uri = Uri.tryParse(from ?? '');
  if (uri != null &&
      !uri.hasScheme &&
      !uri.hasAuthority &&
      uri.fragment.isEmpty &&
      esRutaProtegida(uri)) {
    return uri.toString();
  }
  return rutaMisMemes;
}

/// Política de acceso: devuelve otra ubicación o `null` para continuar.
String? redireccionSesion({
  required bool sesionActiva,
  required Uri ubicacion,
}) {
  if (!sesionActiva && esRutaProtegida(ubicacion)) {
    return Uri(
      path: rutaLogin,
      queryParameters: {'from': ubicacion.toString()},
    ).toString();
  }
  if (sesionActiva && _normalizar(ubicacion.path) == rutaLogin) {
    return destinoTrasLogin(ubicacion.queryParameters['from']);
  }
  return null;
}
```

- Sin sesión, `/mis-memes` lleva a `/login?from=/mis-memes`.
- Con sesión, `/login` lleva al destino guardado en `from`, solo si es una ruta protegida de la propia aplicación.

Continúa con [Pantallas](../pantallas/).
