---
title: "Consultar datos"
sidebar:
  order: 3
---

Empezamos por leer: pedir al servidor las valoraciones de un taller y convertirlas en objetos que la aplicación entienda. Lo haremos de abajo arriba, como con la base de datos: primero el modelo del dominio, luego el DTO y por último el servicio que hace la petición.

## El modelo del dominio

`lib/domain/models/valoracion.dart`

```dart
class Valoracion {
  const Valoracion({
    required this.id,
    required this.tallerId,
    required this.autor,
    required this.puntuacion,
    required this.comentario,
    required this.fecha,
  });

  final String id;
  final String tallerId;
  final String autor;

  /// De 1 a 5.
  final int puntuacion;
  final String comentario;
  final DateTime fecha;
}
```

Es la valoración tal como la usan las pantallas: con la fecha como `DateTime`, no como texto.

## El DTO: del JSON a Dart

El servidor envía cada valoración como un objeto JSON. El **DTO** (objeto de transferencia de datos) representa exactamente ese formato, y su constructor `fromJson` lo convierte en un objeto Dart.

`lib/data/models/valoracion_dto.dart`

```dart
class ValoracionDto {
  const ValoracionDto({
    required this.id,
    required this.tallerId,
    required this.autor,
    required this.puntuacion,
    required this.comentario,
    required this.fecha,
  });

  final String id;
  final String tallerId;
  final String autor;
  final int puntuacion;
  final String comentario;

  /// Fecha en formato ISO 8601, tal como llega en el JSON.
  final String fecha;

  factory ValoracionDto.fromJson(Map<String, dynamic> json) => ValoracionDto(
    id: json['id'] as String,
    tallerId: json['tallerId'] as String,
    autor: json['autor'] as String,
    puntuacion: json['puntuacion'] as int,
    comentario: json['comentario'] as String,
    fecha: json['fecha'] as String,
  );
}
```

- **`json['id'] as String`** comprueba el tipo. Si el campo falta (`null`) o tiene otro tipo, lanza un error en ese momento, en lugar de dejar un valor incorrecto que fallaría más tarde en una pantalla. El ViewModel lo convertirá en el estado de error.
- **El DTO no convierte la fecha.** Su trabajo es reflejar el JSON; convertirlo en un modelo del dominio es trabajo del repositorio.

### Listas dentro del JSON

Si un objeto JSON contiene una lista de objetos, como un espacio con sus servicios, el DTO también tiene una lista de DTO, y `fromJson` convierte cada elemento llamando al `fromJson` de su clase:

```dart
servicios: [
  for (final s in json['servicios'] as List<dynamic>)
    ServicioDto.fromJson(s as Map<String, dynamic>),
],
```

Si falta la lista o algún elemento no tiene el formato esperado, el `as` falla igual que con un campo simple y la pantalla muestra el estado de error.

## El servicio: la petición `GET`

El servicio es la única clase que sabe que existe un servidor. Recibe el identificador del taller, hace la petición y devuelve DTO.

`lib/data/services/valoraciones_remote_service.dart`

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/valoracion_dto.dart';
import 'api_config.dart';

/// Error de la API: el servidor ha respondido, pero no lo esperado.
class ApiException implements Exception {
  const ApiException(this.mensaje);
  final String mensaje;

  @override
  String toString() => 'ApiException: $mensaje';
}

class ValoracionesRemoteService {
  const ValoracionesRemoteService();

  Future<List<ValoracionDto>> leerValoraciones(String tallerId) async {
    final url = Uri.parse('$urlBaseApi/valoraciones')
        .replace(queryParameters: {'tallerId': tallerId});
    final respuesta = await http.get(url).timeout(tiempoLimiteApi);
    if (respuesta.statusCode != 200) {
      throw ApiException('GET $url devolvió ${respuesta.statusCode}');
    }
    final datos = jsonDecode(utf8.decode(respuesta.bodyBytes)) as List<dynamic>;
    return [
      for (final elemento in datos)
        ValoracionDto.fromJson(elemento as Map<String, dynamic>),
    ];
  }
}
```

Paso a paso:

1. **`Uri.parse(...).replace(queryParameters: ...)`** construye `http://10.0.2.2:3000/valoraciones?tallerId=20`. `queryParameters` codifica los valores por nosotros: si tuvieran espacios o tildes, la dirección seguiría siendo válida.
2. **`.timeout(tiempoLimiteApi)`** pone el límite de 10 segundos aquí, en el servicio, para todas las peticiones. Los ViewModels no tienen que acordarse de ponerlo. Cuando un repositorio pase a usar un servicio remoto, quita el `.timeout` que pusiste en su ViewModel en [Recarga y tiempo límite](../../datos-asincronos/recarga-y-tiempo-limite/).
3. **`statusCode != 200`**: el servidor ha respondido, pero no con los datos. Lanzamos nuestra propia excepción con la petición y el código, que aparecerán en la consola.
4. **`utf8.decode(respuesta.bodyBytes)`** convierte los bytes de la respuesta en texto como UTF-8. Con `respuesta.body`, `http` usa la codificación que indique el servidor, y si no indica ninguna, las tildes y la `ñ` saldrían mal.
5. **`jsonDecode(...) as List<dynamic>`** convierte el texto en una lista. Si el servidor no devuelve una lista, el `as` falla y también acaba en el estado de error.

## Qué puede fallar

Además del caso correcto, una petición puede fallar de cuatro formas. El servicio no captura ninguna excepción: las deja subir para que el ViewModel decida qué mostrar.

| Qué ocurre | Cómo llega | Ejemplo |
| --- | --- | --- |
| Todo va bien | `200` y una lista de valoraciones | La lista, aunque esté vacía. |
| El servidor responde otra cosa | `ApiException` | `500` por un error del servidor, o `404` porque la dirección está mal escrita. |
| No hay respuesta | `ClientException`, del paquete `http` | El servidor está parado o la dirección base es incorrecta. |
| La respuesta tarda | `TimeoutException` | El servidor no contesta en 10 segundos. |
| El JSON no es el esperado | `FormatException` o `TypeError` | Falta un campo o tiene otro tipo. |

Para el usuario, todos los fallos son el mismo estado de error con **Reintentar**. Para quien desarrolla, el mensaje de la consola dice cuál ha sido.

## Un elemento que puede no existir

Al pedir **un** elemento por su identificador, el `404` es una respuesta normal: significa «no existe», igual que una consulta de SQLite que no encuentra filas. En ese caso el servicio devuelve `null` en lugar de lanzar una excepción:

`lib/data/services/valoraciones_remote_service.dart` (método opcional; en el catálogo no lo usaremos)

```dart
  Future<ValoracionDto?> leerValoracion(String id) async {
    final url = Uri.parse('$urlBaseApi/valoraciones/$id');
    final respuesta = await http.get(url).timeout(tiempoLimiteApi);
    if (respuesta.statusCode == 404) return null; // no existe
    if (respuesta.statusCode != 200) {
      throw ApiException('GET $url devolvió ${respuesta.statusCode}');
    }
    return ValoracionDto.fromJson(
      jsonDecode(utf8.decode(respuesta.bodyBytes)) as Map<String, dynamic>,
    );
  }
```

La diferencia importa. Si al restaurar una sesión el servidor responde `404`, el usuario ya no existe y hay que borrar la sesión guardada. Si no responde, no sabemos nada y lo prudente es conservarla para la próxima vez. `null` y excepción permiten distinguir los dos casos, como ya hacía `SesionSeguraRepository` en [Recordar la sesión](../../datos-sensibles/recordar-la-sesion/).

Continúa con [Enviar datos](../enviar/).
