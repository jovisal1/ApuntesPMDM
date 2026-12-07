---
title: "Enviar datos"
sidebar:
  order: 4
---

Leer no basta: el usuario también publicará memes. Para crear un elemento en el servidor se usa una petición **`POST`**, que lleva en su cuerpo el elemento en formato JSON. Es el camino inverso al de la página anterior: de un objeto Dart a JSON.

## Lo que enviamos todavía no tiene identificador

El identificador lo asigna el servidor al crear el elemento, así que lo que enviamos no lo lleva. Por eso usamos un DTO distinto para la publicación nueva, con un método **`toJson`** que la convierte en un mapa:

`lib/data/models/publicacion_dto.dart` (añade esta clase al final)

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

Las claves de `toJson` deben ser exactamente las que espera el servidor y las que lee `fromJson`. Una errata (`'imagenURL'`) crearía en el servidor un campo distinto, y al leerlo después `fromJson` fallaría.

## La petición `POST`

`lib/data/services/muro_remote_service.dart` (añade este método)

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

- **`jsonEncode(nueva.toJson())`** convierte el mapa en el texto JSON que viaja en el cuerpo.
- **`'Content-Type': 'application/json'`** avisa al servidor de que el cuerpo es JSON. Sin esta cabecera, json-server no sabría interpretarlo.
- **`201 Created`** es el código que indica que se ha creado el elemento. Comprobar `200` aquí sería un error: el servidor respondería bien y la aplicación lo trataría como un fallo.
- **La respuesta trae el elemento creado**, ya con su `id`. Lo devolvemos como DTO para que la aplicación pueda usarlo sin volver a pedir la lista.

## Un elemento con sus datos relacionados

Si un elemento tiene datos que solo existen con él, como una reserva con sus servicios contratados, envíalos **juntos** en el mismo cuerpo, como una lista dentro del objeto. Por ejemplo, el cuerpo de un `POST /reservas` (no forma parte de MemeLab):

```json
{
  "usuarioId": "u1",
  "espacioId": "e1",
  "serviciosContratados": [
    { "nombre": "Proyector", "precioCentimos": 1500 }
  ]
}
```

Así el servidor recibe una sola petición y guarda el elemento entero o no guarda nada, igual que una transacción en SQLite. Con dos peticiones separadas, si fallara la segunda quedaría una reserva sin sus servicios. En el `toJson`, la lista se construye llamando al `toJson` de cada elemento: `'serviciosContratados': [for (final s in servicios) s.toJson()]`.

## Comprobar antes de crear

json-server no tiene restricciones como el `UNIQUE` de SQLite: acepta dos usuarios con el mismo correo, o el mismo meme publicado dos veces. Si un dato debe ser único, la aplicación lo comprueba antes de crear el elemento, con un `GET` filtrado (`/usuarios?correo=ana@memelab.es`). Si la lista no está vacía, ya existe. Un servidor real haría esta comprobación él mismo.

Continúa con [El muro de la clase](../muro/).
