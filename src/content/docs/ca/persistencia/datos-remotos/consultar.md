---
title: "Consultar dades"
sidebar:
  order: 3
---

Comencem per llegir: demanar al servidor les publicacions del mur i convertir-les en objectes que l’aplicació entenga. Ho farem de baix a dalt, com amb la base de dades: primer el model del domini, després el DTO i finalment el servici que fa la petició.

## El model del domini

`lib/domain/models/publicacion.dart`

```dart
class Publicacion {
  const Publicacion({
    required this.id,
    required this.autor,
    required this.imagenUrl,
    required this.textoSuperior,
    required this.textoInferior,
    required this.fecha,
  });

  final String id;
  final String autor;
  final String imagenUrl;
  final String textoSuperior;
  final String textoInferior;
  final DateTime fecha;
}
```

És la publicació tal com la usen les pantalles: amb la data com a `DateTime`, no com a text. L’`autor` és el sobrenom de qui la va publicar.

## El DTO: del JSON a Dart

El servidor envia cada publicació com un objecte JSON. El **DTO** (objecte de transferència de dades) representa exactament eixe format, i el seu constructor `fromJson` el convertix en un objecte Dart.

`lib/data/models/publicacion_dto.dart`

```dart
class PublicacionDto {
  const PublicacionDto({
    required this.id,
    required this.autor,
    required this.imagenUrl,
    required this.textoSuperior,
    required this.textoInferior,
    required this.fecha,
  });

  final String id;
  final String autor;
  final String imagenUrl;
  final String textoSuperior;
  final String textoInferior;

  /// Fecha en formato ISO 8601, tal como llega en el JSON.
  final String fecha;

  factory PublicacionDto.fromJson(Map<String, dynamic> json) => PublicacionDto(
    id: json['id'] as String,
    autor: json['autor'] as String,
    imagenUrl: json['imagenUrl'] as String,
    textoSuperior: json['textoSuperior'] as String,
    textoInferior: json['textoInferior'] as String,
    fecha: json['fecha'] as String,
  );
}
```

- **`json['id'] as String`** comprova el tipus. Si el camp falta (`null`) o té un altre tipus, llança un error en eixe moment, en lloc de deixar un valor incorrecte que fallaria més tard en una pantalla. El ViewModel el convertirà en l’estat d’error.
- **Les claus del JSON** (`imagenUrl`, `textoSuperior`…) han de coincidir lletra a lletra amb les de `db.json`.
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

El servici és l’única classe que sap que existix un servidor. Fa la petició i torna DTO.

`lib/data/services/muro_remote_service.dart`

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/publicacion_dto.dart';
import 'api_config.dart';

/// Error de la API: el servidor ha respondido, pero no lo esperado.
class ApiException implements Exception {
  const ApiException(this.mensaje);
  final String mensaje;

  @override
  String toString() => 'ApiException: $mensaje';
}

class MuroRemoteService {
  const MuroRemoteService();

  Future<List<PublicacionDto>> leerPublicaciones() async {
    final url = Uri.parse('$urlBaseApi/publicaciones');
    final respuesta = await http.get(url).timeout(tiempoLimiteApi);
    if (respuesta.statusCode != 200) {
      throw ApiException('GET $url devolvió ${respuesta.statusCode}');
    }
    final datos = jsonDecode(utf8.decode(respuesta.bodyBytes)) as List<dynamic>;
    return [
      for (final elemento in datos)
        PublicacionDto.fromJson(elemento as Map<String, dynamic>),
    ];
  }
}
```

Pas a pas:

1. **`Uri.parse('$urlBaseApi/publicaciones')`** construïx `http://10.0.2.2:3000/publicaciones`. Si necessitares filtrar, `Uri.parse(...).replace(queryParameters: {'autor': apodo})` afegiria `?autor=…` i codificaria els valors per nosaltres: amb espais o accents, l’adreça continuaria sent vàlida.
2. **`.timeout(tiempoLimiteApi)`** posa el límit de 10 segons ací, en el servici, per a totes les peticions. Els ViewModels no han de recordar posar-lo.
3. **`statusCode != 200`**: el servidor ha respost, però no amb les dades. Llancem la nostra pròpia excepció amb la petició i el codi, que apareixeran en la consola.
4. **`utf8.decode(respuesta.bodyBytes)`** convertix els bytes de la resposta en text com a UTF-8. Amb `respuesta.body`, `http` usa la codificació que indique el servidor, i si no n’indica cap, els accents i la `ç` dels mems eixirien malament.
5. **`jsonDecode(...) as List<dynamic>`** convertix el text en una llista. Si el servidor no torna una llista, l’`as` falla i també acaba en l’estat d’error.

## Què pot fallar

A més del cas correcte, una petició pot fallar de quatre maneres. El servici no captura cap excepció: les deixa pujar perquè el ViewModel decidisca què mostrar.

| Què passa | Com arriba | Exemple |
| --- | --- | --- |
| Tot va bé | `200` i una llista de publicacions | La llista, encara que estiga buida. |
| El servidor respon una altra cosa | `ApiException` | `500` per un error del servidor, o `404` perquè l’adreça està mal escrita. |
| No hi ha resposta | `ClientException`, del paquet `http` | El servidor està aturat o l’adreça base és incorrecta. |
| La resposta tarda | `TimeoutException` | El servidor no contesta en 10 segons. |
| El JSON no és l’esperat | `FormatException` o `TypeError` | Falta un camp o té un altre tipus. |

Per a l’usuari, totes les fallades són el mateix estat d’error amb **Reintentar**. Per a qui desenvolupa, el missatge de la consola diu quina ha sigut.

## Un element que pot no existir

En demanar **un** element pel seu identificador, el `404` és una resposta normal: significa «no existix», igual que una consulta de SQLite que no troba files. En eixe cas el servici torna `null` en lloc de llançar una excepció:

`lib/data/services/muro_remote_service.dart` (mètode opcional; en MemeLab no l’usarem)

```dart
  Future<PublicacionDto?> leerPublicacion(String id) async {
    final url = Uri.parse('$urlBaseApi/publicaciones/$id');
    final respuesta = await http.get(url).timeout(tiempoLimiteApi);
    if (respuesta.statusCode == 404) return null; // no existe
    if (respuesta.statusCode != 200) {
      throw ApiException('GET $url devolvió ${respuesta.statusCode}');
    }
    return PublicacionDto.fromJson(
      jsonDecode(utf8.decode(respuesta.bodyBytes)) as Map<String, dynamic>,
    );
  }
```

La diferència importa. Si en restaurar una sessió el servidor respon `404`, l’usuari ja no existix i cal esborrar la sessió guardada. Si no respon, no sabem res i el prudent és conservar-la per a la pròxima vegada. `null` i excepció permeten distingir els dos casos, com ja feia `SesionSeguraRepository` en [Recordar la sessió](../../datos-sensibles/recordar-la-sesion/).

Continua amb [Enviar dades](../enviar/).
