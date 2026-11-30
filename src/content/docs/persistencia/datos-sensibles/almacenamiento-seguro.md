---
title: "Guardar en el almacenamiento seguro"
sidebar:
  order: 2
---

Para restaurar la sesión necesitamos guardar lo mínimo que permita reconstruirla: el identificador del usuario, el identificador del taller elegido y si pidió recordatorio. No guardamos la ficha completa: el nombre, el teléfono o la localidad se volverán a consultar en el repositorio.

## Los datos que se guardan

Agrupamos los tres valores en un **registro** (*record*) de Dart. Un registro es un grupo de valores con nombre, sin necesidad de crear una clase, y es suficiente para pasar estos datos del servicio al repositorio.

`lib/data/services/sesion_guardada_service.dart`

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

/// Lo mínimo para reconstruir una sesión.
typedef SesionGuardada = ({String usuarioId, String tallerId, bool recordatorio});

class SesionGuardadaService {
  SesionGuardadaService({FlutterSecureStorage? almacen})
    : _almacen = almacen ?? const FlutterSecureStorage();

  final FlutterSecureStorage _almacen;

  static const _claveUsuario = 'sesion_usuario_id';
  static const _claveTaller = 'sesion_taller_id';
  static const _claveRecordatorio = 'sesion_recordatorio';

  Future<void> guardar(SesionGuardada sesion) async {
    await _almacen.write(key: _claveUsuario, value: sesion.usuarioId);
    await _almacen.write(key: _claveTaller, value: sesion.tallerId);
    await _almacen.write(key: _claveRecordatorio, value: sesion.recordatorio.toString());
  }

  Future<SesionGuardada?> leer() async {
    final usuarioId = await _almacen.read(key: _claveUsuario);
    final tallerId = await _almacen.read(key: _claveTaller);
    if (usuarioId == null || tallerId == null) return null;
    final recordatorio = await _almacen.read(key: _claveRecordatorio);
    return (usuarioId: usuarioId, tallerId: tallerId, recordatorio: recordatorio == 'true');
  }

  Future<void> borrar() async {
    await _almacen.delete(key: _claveUsuario);
    await _almacen.delete(key: _claveTaller);
    await _almacen.delete(key: _claveRecordatorio);
  }
}
```

Qué hace cada método:

- **`write(key:, value:)`** guarda un texto con una clave. Si la clave ya existía, sustituye su valor.
- **`read(key:)`** devuelve el texto guardado o `null` si no existe. Si falta alguno de los identificadores, consideramos que no hay sesión guardada.
- **`delete(key:)`** borra una clave. Borramos solo las nuestras: `deleteAll()` también borraría lo que otras partes de la aplicación hubieran guardado.
- **El `bool` se guarda como texto.** El almacenamiento seguro solo admite `String`, así que guardamos `'true'` o `'false'` y lo comparamos al leer.

La sintaxis `({String usuarioId, …})` declara el tipo del registro, y `(usuarioId: usuarioId, …)` crea un valor de ese tipo. Sus campos se leen como los de un objeto: `sesion.usuarioId`.

## Errores habituales

- **Guardar la ficha completa.** Cuantos más datos personales guardes en el dispositivo, más se expone si alguien accede a él. Guarda identificadores y vuelve a consultar lo demás.
- **Confiar en lo que se lee.** El usuario guardado puede haber dejado de existir. Antes de restaurar la sesión, compruébalo en el repositorio, como haremos en la página siguiente.
- **Usar `deleteAll()` para cerrar sesión.** Borra también las claves de otras funciones de la aplicación.

Continúa con [Recordar la sesión](../recordar-la-sesion/).
