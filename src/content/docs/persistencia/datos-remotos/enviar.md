---
title: "Enviar datos"
sidebar:
  order: 4
---

Leer no basta: el usuario también publicará valoraciones. Para crear un elemento en el servidor se usa una petición **`POST`**, que lleva en su cuerpo el elemento en formato JSON. Es el camino inverso al de la página anterior: de un objeto Dart a JSON.

## Lo que enviamos todavía no tiene identificador

El identificador lo asigna el servidor al crear el elemento, así que lo que enviamos no lo lleva. Por eso usamos un DTO distinto para la valoración nueva, con un método **`toJson`** que la convierte en un mapa:

`lib/data/models/valoracion_dto.dart` (añade esta clase al final)

```dart
/// Valoración que todavía no existe en el servidor.
class NuevaValoracionDto {
  const NuevaValoracionDto({
    required this.tallerId,
    required this.autor,
    required this.puntuacion,
    required this.comentario,
    required this.fecha,
  });

  final String tallerId;
  final String autor;
  final int puntuacion;
  final String comentario;
  final String fecha;

  Map<String, dynamic> toJson() => {
    'tallerId': tallerId,
    'autor': autor,
    'puntuacion': puntuacion,
    'comentario': comentario,
    'fecha': fecha,
  };
}
```

Las claves de `toJson` deben ser exactamente las que espera el servidor y las que lee `fromJson`. Una errata (`'tallerID'`) crearía en el servidor un campo distinto, y al leerlo después `fromJson` fallaría.

## La petición `POST`

`lib/data/services/valoraciones_remote_service.dart` (añade este método)

```dart
  Future<ValoracionDto> crearValoracion(NuevaValoracionDto nueva) async {
    final url = Uri.parse('$urlBaseApi/valoraciones');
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
    return ValoracionDto.fromJson(
      jsonDecode(utf8.decode(respuesta.bodyBytes)) as Map<String, dynamic>,
    );
  }
```

- **`jsonEncode(nueva.toJson())`** convierte el mapa en el texto JSON que viaja en el cuerpo.
- **`'Content-Type': 'application/json'`** avisa al servidor de que el cuerpo es JSON. Sin esta cabecera, json-server no sabría interpretarlo.
- **`201 Created`** es el código que indica que se ha creado el elemento. Comprobar `200` aquí sería un error: el servidor respondería bien y la aplicación lo trataría como un fallo.
- **La respuesta trae el elemento creado**, ya con su `id`. Lo devolvemos como DTO para que la aplicación lo muestre sin volver a pedir la lista.

## Un elemento con sus datos relacionados

Si un elemento tiene datos que solo existen con él, como una reserva con sus servicios contratados, envíalos **juntos** en el mismo cuerpo, como una lista dentro del objeto. Por ejemplo, el cuerpo de un `POST /reservas` (no forma parte del catálogo):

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

json-server no tiene restricciones como el `UNIQUE` de SQLite: acepta dos usuarios con el mismo correo. Si un dato debe ser único, la aplicación lo comprueba antes de crear el elemento, con un `GET` filtrado (`/usuarios?correo=ana@correo.es`). Si la lista no está vacía, ya existe. Un servidor real haría esta comprobación él mismo.

Continúa con [Mostrar y publicar valoraciones](../valoraciones/).
