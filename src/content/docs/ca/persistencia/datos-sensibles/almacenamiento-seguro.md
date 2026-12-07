---
title: "Guardar en l’emmagatzematge segur"
sidebar:
  order: 2
---

Per a restaurar la sessió necessitem guardar el mínim que permeta reconstruir-la: l’**identificador de l’usuari**. No guardem la fitxa completa: el sobrenom, el nom o el correu es tornaran a consultar en el repositori.

## El servici de la sessió guardada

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

Què fa cada mètode:

- **`write(key:, value:)`** guarda un text amb una clau. Si la clau ja existia, substituïx el seu valor.
- **`read(key:)`** torna el text guardat o `null` si no existix. `null` significa que no hi ha sessió guardada.
- **`delete(key:)`** esborra una clau. Esborrem només la nostra: `deleteAll()` també esborraria el que altres parts de l’aplicació hagueren guardat.
- **`const FlutterSecureStorage()`** usa les opcions per defecte de cada plataforma. El constructor del servici admet un altre magatzem per a poder substituir-lo en les proves, com vam fer amb les preferències.

Si necessitares guardar diversos valors de la sessió, per exemple un token i la seua data de caducitat, usaries una clau per a cada un i els llegiries junts en `leer()`. Els valors que no siguen text es convertixen: un `bool` es guarda com `'true'` o `'false'` i es compara en llegir.

## Errors habituals

- **Guardar la fitxa completa.** Com més dades personals guardes en el dispositiu, més s’exposen si algú hi accedix. Guarda identificadors i torna a consultar la resta.
- **Confiar en el que es llig.** L’usuari guardat pot haver deixat d’existir. Abans de restaurar la sessió, comprova-ho en el repositori, com farem en la pàgina següent.
- **Usar `deleteAll()` per a tancar sessió.** Esborra també les claus d’altres funcions de l’aplicació.

Continua amb [Recordar la sessió](../recordar-la-sesion/).
