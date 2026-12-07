---
title: "Recordar la sessió"
sidebar:
  order: 3
---

Amb el servici preparat, falta decidir **quan** es guarda la sessió, **quan** s’esborra i **com** es recupera en arrancar. Ho farem sense que les pantalles ni el router sàpien res de l’emmagatzematge segur: només canviaran el `SesionViewModel` i `main.dart`.

## Buscar un usuari pel seu identificador

En restaurar la sessió només tindrem l’identificador, així que el repositori de mems necessita una consulta nova. Afig-la al contracte:

`lib/domain/repositories/memes_repository.dart`

```dart
abstract class MemesRepository {
  Future<List<Plantilla>> obtenerPlantillas();
  Future<Usuario?> buscarUsuario(String apodo, String correo);
  Future<Usuario?> buscarUsuarioPorId(String id);
}
```

I la seua implementació en `MemesLocalRepository`, amb la mateixa conversió que `buscarUsuario`:

```dart
@override
Future<Usuario?> buscarUsuarioPorId(String id) async {
  final dtos = await _servicio.leerUsuarios();
  for (final dto in dtos) {
    if (dto.codigo.toString() == id) return _aUsuario(dto);
  }
  return null;
}
```

## El contracte de la sessió

`lib/domain/repositories/sesion_repository.dart`

```dart
import '../models/usuario.dart';

abstract class SesionRepository {
  Future<void> guardar(Usuario usuario);
  Future<Usuario?> restaurar();
  Future<void> borrar();
}
```

El contracte parla en termes del domini: guarda un `Usuario` i torna un `Usuario`. Que per dins només es guarde el seu identificador xifrat és un detall de la implementació.

## El repositori reconstruïx la sessió

`lib/data/repositories/sesion_segura_repository.dart`

```dart
import '../../domain/models/usuario.dart';
import '../../domain/repositories/memes_repository.dart';
import '../../domain/repositories/sesion_repository.dart';
import '../services/sesion_guardada_service.dart';

class SesionSeguraRepository implements SesionRepository {
  const SesionSeguraRepository(this._servicio, this._memes);

  final SesionGuardadaService _servicio;
  final MemesRepository _memes;

  @override
  Future<void> guardar(Usuario usuario) => _servicio.guardar(usuario.id);

  @override
  Future<Usuario?> restaurar() async {
    final usuarioId = await _servicio.leer();
    if (usuarioId == null) return null;
    final usuario = await _memes.buscarUsuarioPorId(usuarioId);
    if (usuario == null) {
      await _servicio.borrar();
      return null;
    }
    return usuario;
  }

  @override
  Future<void> borrar() => _servicio.borrar();
}
```

`restaurar()` no es fia del que hi ha guardat: comprova que l’usuari continua existint. Si ha desaparegut, esborra la sessió guardada i torna `null`, i l’aplicació demanarà l’accés com sempre.

## El `SesionViewModel` guarda, esborra i restaura

`lib/ui/core/view_models/sesion_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/usuario.dart';
import '../../../domain/repositories/sesion_repository.dart';

class SesionViewModel extends ChangeNotifier {
  SesionViewModel(this._sesiones);

  final SesionRepository _sesiones;
  Usuario? _usuario;

  Usuario? get usuario => _usuario;
  bool get activa => _usuario != null;

  Future<void> iniciarSesion(Usuario usuario) async {
    _usuario = usuario;
    notifyListeners();
    await _sesiones.guardar(usuario);
  }

  Future<void> cerrarSesion() async {
    _usuario = null;
    notifyListeners();
    await _sesiones.borrar();
  }

  /// Recupera la sesión guardada, si existe. Se llama una vez al arrancar.
  Future<void> restaurar() async {
    _usuario = await _sesiones.restaurar();
    notifyListeners();
  }
}
```

`iniciarSesion` i `cerrarSesion` **avisen primer i guarden després**, com l’interruptor d’Ajustes. El router redirigix tan prompte com rep l’avís, sense esperar l’emmagatzematge.

Les pantalles no canvien: `LoginPantalla` continua rebent `onLogin: sesion.iniciarSesion` i `MisMemesPantalla`, `onSalir: sesion.cerrarSesion`. Una funció que torna `Future<void>` es pot passar on s’espera una que no torna res.

## Restaurar abans d’arrancar

La sessió ha d’estar restaurada **abans** que el router decidisca la primera pantalla. Si no, una adreça com `/mis-memes` portaria al login encara que hi haguera una sessió guardada. Per això `main` espera `restaurar()` abans de `runApp`:

`lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'data/repositories/ajustes_preferencias_repository.dart';
import 'data/repositories/memes_local_repository.dart';
import 'data/repositories/sesion_segura_repository.dart';
import 'data/services/memes_local_service.dart';
import 'data/services/preferencias_service.dart';
import 'data/services/sesion_guardada_service.dart';
import 'ui/core/aplicacion_memelab.dart';
import 'ui/core/app_router.dart';
import 'ui/core/view_models/sesion_viewmodel.dart';
import 'ui/core/view_models/tema_viewmodel.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  const repository = MemesLocalRepository(MemesLocalService());
  final sesion = SesionViewModel(
    SesionSeguraRepository(SesionGuardadaService(), repository),
  );
  try {
    await sesion.restaurar();
  } catch (e) {
    // Si no se puede leer, arrancamos sin sesión.
    debugPrint('No se ha podido restaurar la sesión: $e');
  }
  final ajustes = AjustesPreferenciasRepository(PreferenciasService());
  final tema = TemaViewModel(ajustes);
  await tema.cargar();
  final router = crearRouter(
    repository: repository,
    sesion: sesion,
    ajustes: ajustes,
    tema: tema,
  );
  runApp(AplicacionMemeLab(router: router, tema: tema));
}
```

- **`SesionViewModel`** ara rep el repositori de sessió. La resta de `main` és la mateixa que vam preparar per al [tema](../../preferencias/tema/).
- **`try` / `catch`**: si l’emmagatzematge falla, l’aplicació arranca igualment i demana l’accés. Sense això, una excepció abans de `runApp` deixaria la pantalla en blanc.
- Mentre es restaura, el sistema mostra la pantalla d’inici nativa. Amb el nostre servici simulat l’espera és de quasi un segon. En la pàgina següent la substituirem per una pantalla de càrrega pròpia.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Entrar, tancar l’aplicació completament, tornar-la a obrir i prémer **Mis memes** | S’obri Mis memes directament, sense passar pel login. |
| Prémer **Cerrar sesión** i reiniciar | Mis memes torna a demanar l’accés. |
| Entrar amb Lucía, canviar en el servici el `codigo` de Lucía a `33` i reiniciar | La sessió no es restaura i es demana l’accés. Desfés després el canvi. |
| En Android Studio, obrir **Device Explorer**, entrar en `data/data/<paquet de l’app>/files/datastore/` i obrir el fitxer de preferències | Apareixen `texto_mayusculas` i `ultima_busqueda_plantillas`, però no `sesion_usuario_id`: està en l’emmagatzematge segur. |

## Errors habituals

- **Restaurar després de `runApp`.** El router decidix la primera pantalla sense sessió i porta al login.
- **Oblidar `WidgetsFlutterBinding.ensureInitialized()`.** L’aplicació falla en arrancar amb un error sobre el *binding*.
- **No esborrar en tancar sessió.** La sessió «ressuscita» en reiniciar.
- **Confondre recordar amb autenticar.** Açò recorda qui va entrar en este dispositiu; no comprova cap credencial.
- **Les còpies de seguretat automàtiques d’Android.** Android pot restaurar els fitxers de l’aplicació en reinstal·lar-la, però no la clau que els desxifra, i la lectura falla. La documentació de `flutter_secure_storage` recomana desactivar-les amb `android:allowBackup="false"` en l’etiqueta `<application>` d’`android/app/src/main/AndroidManifest.xml`. El `try` / `catch` de `main` evita que eixa fallada impedisca arrancar.

Continua amb [Una pantalla de càrrega en arrancar](../pantalla-de-carga/).
