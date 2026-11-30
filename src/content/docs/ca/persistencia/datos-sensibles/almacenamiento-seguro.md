---
title: "Guardar en l’emmagatzematge segur"
sidebar:
  order: 2
---

Per a restaurar la sessió necessitem guardar el mínim que permeta reconstruir-la: l’identificador de l’usuari, l’identificador del taller triat i si va demanar recordatori. No guardem la fitxa completa: el nom, el telèfon o la localitat es tornaran a consultar en el repositori.

## Les dades que es guarden

Agrupem els tres valors en un **registre** (*record*) de Dart. Un registre és un grup de valors amb nom, sense necessitat de crear una classe, i és suficient per a passar estes dades del servici al repositori.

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

Què fa cada mètode:

- **`write(key:, value:)`** guarda un text amb una clau. Si la clau ja existia, substituïx el seu valor.
- **`read(key:)`** torna el text guardat o `null` si no existix. Si falta algun dels identificadors, considerem que no hi ha sessió guardada.
- **`delete(key:)`** esborra una clau. Esborrem només les nostres: `deleteAll()` també esborraria el que altres parts de l’aplicació hagueren guardat.
- **El `bool` es guarda com a text.** L’emmagatzematge segur només admet `String`, així que guardem `'true'` o `'false'` i el comparem en llegir.

La sintaxi `({String usuarioId, …})` declara el tipus del registre, i `(usuarioId: usuarioId, …)` crea un valor d’eixe tipus. Els seus camps es lligen com els d’un objecte: `sesion.usuarioId`.

## Errors habituals

- **Guardar la fitxa completa.** Com més dades personals guardes en el dispositiu, més s’exposa si algú hi accedix. Guarda identificadors i torna a consultar la resta.
- **Confiar en el que es llig.** L’usuari guardat pot haver deixat d’existir. Abans de restaurar la sessió, comprova-ho en el repositori, com farem en la pàgina següent.
- **Usar `deleteAll()` per a tancar la sessió.** Esborra també les claus d’altres funcions de l’aplicació.

Continua amb [Recordar la sessió](../recordar-la-sesion/).
