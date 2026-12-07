---
title: "Guardar en el almacenamiento seguro"
sidebar:
  order: 2
---

Para restaurar la sesión necesitamos guardar lo mínimo que permita reconstruirla: el **identificador del usuario**. No guardamos la ficha completa: el apodo, el nombre o el correo se volverán a consultar en el repositorio.

## El servicio de la sesión guardada

`lib/data/services/sesion_guardada_service.dart`

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class SesionGuardadaService {
  SesionGuardadaService({FlutterSecureStorage? almacen})
    : _almacen = almacen ?? const FlutterSecureStorage();

  final FlutterSecureStorage _almacen;

  static const _claveUsuario = 'sesion_usuario_id';

  Future<void> guardar(String usuarioId) =>
      _almacen.write(key: _claveUsuario, value: usuarioId);

  /// Devuelve el identificador guardado o `null` si no hay sesión.
  Future<String?> leer() => _almacen.read(key: _claveUsuario);

  Future<void> borrar() => _almacen.delete(key: _claveUsuario);
}
```

Qué hace cada método:

- **`write(key:, value:)`** guarda un texto con una clave. Si la clave ya existía, sustituye su valor.
- **`read(key:)`** devuelve el texto guardado o `null` si no existe. `null` significa que no hay sesión guardada.
- **`delete(key:)`** borra una clave. Borramos solo la nuestra: `deleteAll()` también borraría lo que otras partes de la aplicación hubieran guardado.
- **`const FlutterSecureStorage()`** usa las opciones por defecto de cada plataforma. El constructor del servicio admite otro almacén para poder sustituirlo en las pruebas, como hicimos con las preferencias.

Si necesitaras guardar varios valores de la sesión, por ejemplo un token y su fecha de caducidad, usarías una clave para cada uno y los leerías juntos en `leer()`. Los valores que no sean texto se convierten: un `bool` se guarda como `'true'` o `'false'` y se compara al leer.

## Errores habituales

- **Guardar la ficha completa.** Cuantos más datos personales guardes en el dispositivo, más se expone si alguien accede a él. Guarda identificadores y vuelve a consultar lo demás.
- **Confiar en lo que se lee.** El usuario guardado puede haber dejado de existir. Antes de restaurar la sesión, compruébalo en el repositorio, como haremos en la página siguiente.
- **Usar `deleteAll()` para cerrar sesión.** Borra también las claves de otras funciones de la aplicación.

Continúa con [Recordar la sesión](../recordar-la-sesion/).
