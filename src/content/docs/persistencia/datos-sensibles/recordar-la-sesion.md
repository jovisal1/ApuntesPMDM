---
title: "Recordar la sesión"
sidebar:
  order: 3
---

Con el servicio preparado, falta decidir **cuándo** se guarda la sesión, **cuándo** se borra y **cómo** se recupera al arrancar. Lo haremos sin que las pantallas ni el router sepan nada del almacenamiento seguro: solo cambiarán el `SesionViewModel` y `main.dart`.

## Buscar un usuario por su identificador

Al restaurar la sesión solo tendremos el identificador, así que el repositorio de inscripciones necesita una consulta nueva. Añádela al contrato:

`lib/domain/repositories/inscripciones_repository.dart`

```dart
abstract class InscripcionesRepository {
  Future<List<Taller>> obtenerTalleres();
  Future<UsuarioInscripcion?> buscarUsuario(String nombre, String correo);
  Future<UsuarioInscripcion?> buscarUsuarioPorId(String id);
}
```

Y su implementación en `InscripcionesLocalRepository`, con la misma conversión que `buscarUsuario`:

```dart
@override
Future<UsuarioInscripcion?> buscarUsuarioPorId(String id) async {
  final dtos = await _servicio.leerUsuarios();
  for (final dto in dtos) {
    if (dto.codigo.toString() == id) {
      return UsuarioInscripcion(
        id: dto.codigo.toString(),
        nombre: dto.nombrePila,
        apellidos: dto.apellidos,
        correo: dto.email,
        telefono: dto.telefono,
        localidad: dto.poblacion,
      );
    }
  }
  return null;
}
```

Si la conversión del DTO aparece ya en dos métodos, conviene sacarla a un método privado `_aDominio(UsuarioInscripcionDto dto)` y llamarlo desde los dos.

## El contrato de la sesión

`lib/domain/repositories/sesion_repository.dart`

```dart
import '../models/datos_acceso.dart';

abstract class SesionRepository {
  Future<void> guardar(DatosAcceso acceso);
  Future<DatosAcceso?> restaurar();
  Future<void> borrar();
}
```

El contrato habla en términos del dominio: guarda un `DatosAcceso` y devuelve un `DatosAcceso`. Que por dentro se guarden tres textos cifrados es un detalle de la implementación.

## El repositorio reconstruye la sesión

`lib/data/repositories/sesion_segura_repository.dart`

```dart
import '../../domain/models/datos_acceso.dart';
import '../../domain/repositories/inscripciones_repository.dart';
import '../../domain/repositories/sesion_repository.dart';
import '../services/sesion_guardada_service.dart';

class SesionSeguraRepository implements SesionRepository {
  const SesionSeguraRepository(this._servicio, this._inscripciones);

  final SesionGuardadaService _servicio;
  final InscripcionesRepository _inscripciones;

  @override
  Future<void> guardar(DatosAcceso acceso) => _servicio.guardar((
    usuarioId: acceso.usuario.id,
    tallerId: acceso.taller.id,
    recordatorio: acceso.recordatorio,
  ));

  @override
  Future<DatosAcceso?> restaurar() async {
    final guardada = await _servicio.leer();
    if (guardada == null) return null;
    final usuario = await _inscripciones.buscarUsuarioPorId(guardada.usuarioId);
    final talleres = await _inscripciones.obtenerTalleres();
    final taller = talleres.where((t) => t.id == guardada.tallerId).firstOrNull;
    if (usuario == null || taller == null) {
      await _servicio.borrar();
      return null;
    }
    return DatosAcceso(usuario: usuario, taller: taller, recordatorio: guardada.recordatorio);
  }

  @override
  Future<void> borrar() => _servicio.borrar();
}
```

`restaurar()` no se fía de lo guardado: comprueba que el usuario y el taller siguen existiendo. Si alguno ha desaparecido, borra la sesión guardada y devuelve `null`, y la aplicación pedirá el acceso como siempre.

## El `SesionViewModel` guarda, borra y restaura

`lib/ui/core/view_models/sesion_viewmodel.dart`

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/models/datos_acceso.dart';
import '../../../domain/repositories/sesion_repository.dart';

class SesionViewModel extends ChangeNotifier {
  SesionViewModel(this._sesiones);

  final SesionRepository _sesiones;
  DatosAcceso? _acceso;

  DatosAcceso? get acceso => _acceso;
  bool get activa => _acceso != null;

  Future<void> iniciarSesion(DatosAcceso acceso) async {
    _acceso = acceso;
    notifyListeners();
    await _sesiones.guardar(acceso);
  }

  Future<void> cerrarSesion() async {
    _acceso = null;
    notifyListeners();
    await _sesiones.borrar();
  }

  /// Recupera la sesión guardada, si existe. Se llama una vez al arrancar.
  Future<void> restaurar() async {
    _acceso = await _sesiones.restaurar();
    notifyListeners();
  }
}
```

`iniciarSesion` y `cerrarSesion` **avisan primero y guardan después**, como el interruptor de Ayuda. El router redirige en cuanto recibe el aviso, sin esperar al almacenamiento.

Las pantallas no cambian: `LoginRutaPantalla` sigue recibiendo `onLogin: sesion.iniciarSesion` y `CuentaPantalla`, `onSalir: sesion.cerrarSesion`. Una función que devuelve `Future<void>` se puede pasar donde se espera una que no devuelve nada.

## Restaurar antes de arrancar

La sesión debe estar restaurada **antes** de que el router decida la primera pantalla. Si no, una dirección como `/cuenta` llevaría al login aunque hubiera una sesión guardada. Por eso `main` espera a `restaurar()` antes de `runApp`:

`lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'data/repositories/ajustes_preferencias_repository.dart';
import 'data/repositories/inscripciones_local_repository.dart';
import 'data/repositories/sesion_segura_repository.dart';
import 'data/services/inscripciones_local_service.dart';
import 'data/services/preferencias_service.dart';
import 'data/services/sesion_guardada_service.dart';
import 'ui/core/aplicacion_catalogo.dart';
import 'ui/core/app_router.dart';
import 'ui/core/view_models/sesion_viewmodel.dart';
import 'ui/core/view_models/tema_viewmodel.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final repository = InscripcionesLocalRepository(const InscripcionesLocalService());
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
  final router = crearRouter(repository, sesion, ajustes, tema);
  runApp(AplicacionCatalogo(router: router, tema: tema));
}
```

- **`SesionViewModel`** ahora recibe el repositorio de sesión. El resto de `main` es el mismo que preparamos para [el tema](../../preferencias/tema/).
- **`try` / `catch`**: si el almacenamiento falla, la aplicación arranca igualmente y pide el acceso. Sin él, una excepción antes de `runApp` dejaría la pantalla en blanco.
- Mientras se restaura, el sistema muestra la pantalla de inicio nativa. Con nuestro servicio simulado la espera es de menos de dos segundos. En la página siguiente la sustituiremos por una pantalla de carga propia.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Iniciar sesión, cerrar la aplicación por completo y abrir **Mi cuenta protegida** | Se abre la cuenta directamente, sin pasar por Login. |
| Pulsar **Cerrar sesión** y reiniciar | Mi cuenta protegida vuelve a pedir el acceso. |
| Iniciar sesión, cambiar en el servicio el identificador de ese usuario y reiniciar | La sesión no se restaura y se pide el acceso. Deshaz después el cambio. |
| En Android Studio, abrir **Device Explorer**, entrar en `data/data/<paquete de la app>/files/datastore/` y abrir el archivo de preferencias | Aparecen `mostrar_consejos` y `ultima_busqueda_talleres`, pero no `sesion_usuario_id`: está en el almacenamiento seguro. |

## Errores habituales

- **Restaurar después de `runApp`.** El router decide la primera pantalla sin sesión y lleva al login.
- **Olvidar `WidgetsFlutterBinding.ensureInitialized()`.** La aplicación falla al arrancar con un error sobre el *binding*.
- **No borrar al cerrar sesión.** La sesión «resucita» al reiniciar.
- **Confundir recordar con autenticar.** Esto recuerda quién inició sesión en este dispositivo; no comprueba ninguna credencial.
- **Las copias de seguridad automáticas de Android.** Android puede restaurar los archivos de la aplicación al reinstalarla, pero no la clave que los descifra, y la lectura falla con una `InvalidKeyException`. La documentación de `flutter_secure_storage` recomienda desactivarlas con `android:allowBackup="false"` en la etiqueta `<application>` de `android/app/src/main/AndroidManifest.xml`. El `try` / `catch` de `main` evita que ese fallo impida arrancar.

Continúa con [Una pantalla de carga al arrancar](../pantalla-de-carga/).
