---
title: "Recordar la sesión"
sidebar:
  order: 3
---

Con el servicio preparado, falta decidir **cuándo** se guarda la sesión, **cuándo** se borra y **cómo** se recupera al arrancar. Lo haremos sin que las pantallas ni el router sepan nada del almacenamiento seguro: solo cambiarán el `SesionViewModel` y `main.dart`.

## Buscar un usuario por su identificador

Al restaurar la sesión solo tendremos el identificador, así que el repositorio de memes necesita una consulta nueva. Añádela al contrato:

`lib/domain/repositories/memes_repository.dart`

```dart
abstract class MemesRepository {
  Future<List<Plantilla>> obtenerPlantillas();
  Future<Usuario?> buscarUsuario(String apodo, String correo);
  Future<Usuario?> buscarUsuarioPorId(String id);
}
```

Y su implementación en `MemesLocalRepository`, con la misma conversión que `buscarUsuario`:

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

## El contrato de la sesión

`lib/domain/repositories/sesion_repository.dart`

```dart
import '../models/usuario.dart';

abstract class SesionRepository {
  Future<void> guardar(Usuario usuario);
  Future<Usuario?> restaurar();
  Future<void> borrar();
}
```

El contrato habla en términos del dominio: guarda un `Usuario` y devuelve un `Usuario`. Que por dentro solo se guarde su identificador cifrado es un detalle de la implementación.

## El repositorio reconstruye la sesión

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

`restaurar()` no se fía de lo guardado: comprueba que el usuario sigue existiendo. Si ha desaparecido, borra la sesión guardada y devuelve `null`, y la aplicación pedirá el acceso como siempre.

## El `SesionViewModel` guarda, borra y restaura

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

`iniciarSesion` y `cerrarSesion` **avisan primero y guardan después**, como el interruptor de Ajustes. El router redirige en cuanto recibe el aviso, sin esperar al almacenamiento.

Las pantallas no cambian: `LoginPantalla` sigue recibiendo `onLogin: sesion.iniciarSesion` y `MisMemesPantalla`, `onSalir: sesion.cerrarSesion`. Una función que devuelve `Future<void>` se puede pasar donde se espera una que no devuelve nada.

## Restaurar antes de arrancar

La sesión debe estar restaurada **antes** de que el router decida la primera pantalla. Si no, una dirección como `/mis-memes` llevaría al login aunque hubiera una sesión guardada. Por eso `main` espera a `restaurar()` antes de `runApp`:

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

- **`SesionViewModel`** ahora recibe el repositorio de sesión. El resto de `main` es el mismo que preparamos para [el tema](../../preferencias/tema/).
- **`try` / `catch`**: si el almacenamiento falla, la aplicación arranca igualmente y pide el acceso. Sin él, una excepción antes de `runApp` dejaría la pantalla en blanco.
- Mientras se restaura, el sistema muestra la pantalla de inicio nativa. Con nuestro servicio simulado la espera es de casi un segundo. En la página siguiente la sustituiremos por una pantalla de carga propia.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Entrar, cerrar la aplicación por completo, volver a abrirla y pulsar **Mis memes** | Se abre Mis memes directamente, sin pasar por el login. |
| Pulsar **Cerrar sesión** y reiniciar | Mis memes vuelve a pedir el acceso. |
| Entrar con Lucía, cambiar en el servicio el `codigo` de Lucía a `33` y reiniciar | La sesión no se restaura y se pide el acceso. Deshaz después el cambio. |
| En Android Studio, abrir **Device Explorer**, entrar en `data/data/<paquete de la app>/files/datastore/` y abrir el archivo de preferencias | Aparecen `texto_mayusculas` y `ultima_busqueda_plantillas`, pero no `sesion_usuario_id`: está en el almacenamiento seguro. |

## Errores habituales

- **Restaurar después de `runApp`.** El router decide la primera pantalla sin sesión y lleva al login.
- **Olvidar `WidgetsFlutterBinding.ensureInitialized()`.** La aplicación falla al arrancar con un error sobre el *binding*.
- **No borrar al cerrar sesión.** La sesión «resucita» al reiniciar.
- **Confundir recordar con autenticar.** Esto recuerda quién entró en este dispositivo; no comprueba ninguna credencial.
- **Las copias de seguridad automáticas de Android.** Android puede restaurar los archivos de la aplicación al reinstalarla, pero no la clave que los descifra, y la lectura falla. La documentación de `flutter_secure_storage` recomienda desactivarlas con `android:allowBackup="false"` en la etiqueta `<application>` de `android/app/src/main/AndroidManifest.xml`. El `try` / `catch` de `main` evita que ese fallo impida arrancar.

Continúa con [Una pantalla de carga al arrancar](../pantalla-de-carga/).
