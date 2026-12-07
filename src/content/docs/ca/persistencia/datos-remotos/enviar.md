---
title: "Enviar dades"
sidebar:
  order: 4
---

Llegir no és suficient: l’usuari també publicarà mems. Per a crear un element en el servidor s’usa una petició **`POST`**, que porta en el seu cos l’element en format JSON. És el camí invers al de la pàgina anterior: d’un objecte Dart a JSON.

## El que enviem encara no té identificador

L’identificador l’assigna el servidor en crear l’element, així que el que enviem no el porta. Per això usem un DTO diferent per a la publicació nova, amb un mètode **`toJson`** que la convertix en un mapa:

`lib/data/models/publicacion_dto.dart` (afig esta classe al final)

```dart
/// Publicación que todavía no existe en el servidor.
class NuevaPublicacionDto {
  const NuevaPublicacionDto({
    required this.autor,
    required this.imagenUrl,
    required this.textoSuperior,
    required this.textoInferior,
    required this.fecha,
  });

  final String autor;
  final String imagenUrl;
  final String textoSuperior;
  final String textoInferior;
  final String fecha;

  Map<String, dynamic> toJson() => {
    'autor': autor,
    'imagenUrl': imagenUrl,
    'textoSuperior': textoSuperior,
    'textoInferior': textoInferior,
    'fecha': fecha,
  };
}
```

Les claus de `toJson` han de ser exactament les que espera el servidor i les que llig `fromJson`. Una errada (`'imagenURL'`) crearia en el servidor un camp diferent, i en llegir-lo després `fromJson` fallaria.

## La petició `POST`

`lib/data/services/muro_remote_service.dart` (afig este mètode)

```dart
  Future<PublicacionDto> crearPublicacion(NuevaPublicacionDto nueva) async {
    final url = Uri.parse('$urlBaseApi/publicaciones');
    final respuesta = await http
        .post(
          url,
          headers: {'Content-Type': 'application/json'},
          body: jsonEncode(nueva.toJson()),
        )
        .timeout(tiempoLimiteApi);
    if (respuesta.statusCode != 201) {
      throw ApiException('POST $url devolvió ${respuesta.statusCode}');
    }
    return PublicacionDto.fromJson(
      jsonDecode(utf8.decode(respuesta.bodyBytes)) as Map<String, dynamic>,
    );
  }
```

- **`jsonEncode(nueva.toJson())`** convertix el mapa en el text JSON que viatja en el cos.
- **`'Content-Type': 'application/json'`** avisa el servidor que el cos és JSON. Sense esta capçalera, json-server no sabria interpretar-lo.
- **`201 Created`** és el codi que indica que s’ha creat l’element. Comprovar `200` ací seria un error: el servidor respondria bé i l’aplicació ho tractaria com una fallada.
- **La resposta porta l’element creat**, ja amb el seu `id`. El tornem com a DTO perquè l’aplicació puga usar-lo sense tornar a demanar la llista.

## Un element amb les seues dades relacionades

Si un element té dades que només existixen amb ell, com una reserva amb els seus servicis contractats, envia-les **juntes** en el mateix cos, com una llista dins de l’objecte. Per exemple, el cos d’un `POST /reservas` (no forma part de MemeLab):

```json
{
  "usuarioId": "u1",
  "espacioId": "e1",
  "serviciosContratados": [
    { "nombre": "Proyector", "precioCentimos": 1500 }
  ]
}
```

Així el servidor rep una sola petició i guarda l’element sencer o no guarda res, igual que una transacció en SQLite. Amb dos peticions separades, si fallara la segona quedaria una reserva sense els seus servicis. En el `toJson`, la llista es construïx cridant el `toJson` de cada element: `'serviciosContratados': [for (final s in servicios) s.toJson()]`.

## Comprovar abans de crear

json-server no té restriccions com l’`UNIQUE` de SQLite: accepta dos usuaris amb el mateix correu, o el mateix mem publicat dos vegades. Si una dada ha de ser única, l’aplicació ho comprova abans de crear l’element, amb un `GET` filtrat (`/usuarios?correo=ana@memelab.es`). Si la llista no està buida, ja existix. Un servidor real faria esta comprovació ell mateix.

Continua amb [El mur de la classe](../muro/).
