---
title: "Consultar dades"
sidebar:
  order: 3
---

Comencem per llegir: demanar al servidor les valoracions d’un taller i convertir-les en objectes que l’aplicació entenga. Ho farem de baix a dalt, com amb la base de dades: primer el model del domini, després el DTO i finalment el servici que fa la petició.

## El model del domini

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

És la valoració tal com l’usen les pantalles: amb la data com a `DateTime`, no com a text.

## El DTO: del JSON a Dart

El servidor envia cada valoració com un objecte JSON. El **DTO** (objecte de transferència de dades) representa exactament eixe format, i el seu constructor `fromJson` el convertix en un objecte Dart.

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

- **`json['id'] as String`** comprova el tipus. Si el camp falta (`null`) o té un altre tipus, llança un error en eixe moment, en lloc de deixar un valor incorrecte que fallaria més tard en una pantalla. El ViewModel el convertirà en l’estat d’error.
- **El DTO no convertix la data.** El seu treball és reflectir el JSON; convertir-lo en un model del domini és treball del repositori.

### Llistes dins del JSON

Si un objecte JSON conté una llista d’objectes, com un espai amb els seus servicis, el DTO també té una llista de DTO, i `fromJson` convertix cada element cridant el `fromJson` de la seua classe:

```dart
servicios: [
  for (final s in json['servicios'] as List<dynamic>)
    ServicioDto.fromJson(s as Map<String, dynamic>),
],
```

Si falta la llista o algun element no té el format esperat, l’`as` falla igual que amb un camp simple i la pantalla mostra l’estat d’error.

## El servici: la petició `GET`

El servici és l’única classe que sap que existix un servidor. Rep l’identificador del taller, fa la petició i torna DTO.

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

Pas a pas:

1. **`Uri.parse(...).replace(queryParameters: ...)`** construïx `http://10.0.2.2:3000/valoraciones?tallerId=20`. `queryParameters` codifica els valors per nosaltres: si tingueren espais o accents, l’adreça continuaria sent vàlida.
2. **`.timeout(tiempoLimiteApi)`** posa el límit de 10 segons ací, en el servici, per a totes les peticions. Els ViewModels no han de recordar posar-lo. Quan un repositori passe a usar un servici remot, lleva el `.timeout` que vas posar en el seu ViewModel en [Recàrrega i temps límit](../../datos-asincronos/recarga-y-tiempo-limite/).
3. **`statusCode != 200`**: el servidor ha respost, però no amb les dades. Llancem la nostra pròpia excepció amb la petició i el codi, que apareixeran en la consola.
4. **`utf8.decode(respuesta.bodyBytes)`** convertix els bytes de la resposta en text com a UTF-8. Amb `respuesta.body`, `http` usa la codificació que indique el servidor, i si no n’indica cap, els accents i la `ñ` eixirien malament.
5. **`jsonDecode(...) as List<dynamic>`** convertix el text en una llista. Si el servidor no torna una llista, l’`as` falla i també acaba en l’estat d’error.

## Què pot fallar

A més del cas correcte, una petició pot fallar de quatre maneres. El servici no captura cap excepció: les deixa pujar perquè el ViewModel decidisca què mostrar.

| Què passa | Com arriba | Exemple |
| --- | --- | --- |
| Tot va bé | `200` i una llista de valoracions | La llista, encara que estiga buida. |
| El servidor respon una altra cosa | `ApiException` | `500` per un error del servidor, o `404` perquè l’adreça està mal escrita. |
| No hi ha resposta | `ClientException`, del paquet `http` | El servidor està parat o l’adreça base és incorrecta. |
| La resposta tarda | `TimeoutException` | El servidor no contesta en 10 segons. |
| El JSON no és l’esperat | `FormatException` o `TypeError` | Falta un camp o té un altre tipus. |

Per a l’usuari, tots els errors són el mateix estat d’error amb **Reintentar**. Per a qui desenvolupa, el missatge de la consola diu quin ha sigut.

## Un element que pot no existir

En demanar **un** element pel seu identificador, el `404` és una resposta normal: significa «no existix», igual que una consulta de SQLite que no troba files. En eixe cas el servici torna `null` en lloc de llançar una excepció:

`lib/data/services/valoraciones_remote_service.dart` (mètode opcional; en el catàleg no l’usarem)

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

La diferència importa. Si en restaurar una sessió el servidor respon `404`, l’usuari ja no existix i cal esborrar la sessió guardada. Si no respon, no sabem res i el més prudent és conservar-la per a la pròxima vegada. `null` i excepció permeten distingir els dos casos, com ja feia `SesionSeguraRepository` en [Recordar la sessió](../../datos-sensibles/recordar-la-sesion/).

Continua amb [Enviar dades](../enviar/).
