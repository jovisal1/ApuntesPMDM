---
title: "Recordar la sessió"
sidebar:
  order: 3
---

Amb el servici preparat, falta decidir **quan** es guarda la sessió, **quan** s’esborra i **com** es recupera en arrancar. Ho farem sense que les pantalles ni el router sàpien res de l’emmagatzematge segur: només canviaran el `SesionViewModel` i `main.dart`.

## Buscar un usuari pel seu identificador

En restaurar la sessió només tindrem l’identificador, així que el repositori d’inscripcions necessita una consulta nova. Afig-la al contracte:

`lib/domain/repositories/inscripciones_repository.dart`

```dart
abstract class InscripcionesRepository {
  Future<List<Taller>> obtenerTalleres();
  Future<UsuarioInscripcion?> buscarUsuario(String nombre, String correo);
  Future<UsuarioInscripcion?> buscarUsuarioPorId(String id);
}
```

I la seua implementació en `InscripcionesLocalRepository`, amb la mateixa conversió que `buscarUsuario`:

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

Si la conversió del DTO apareix ja en dos mètodes, convé traure-la a un mètode privat `_aDominio(UsuarioInscripcionDto dto)` i cridar-lo des dels dos.

## El contracte de la sessió

`lib/domain/repositories/sesion_repository.dart`

```dart
import '../models/datos_acceso.dart';

abstract class SesionRepository {
  Future<void> guardar(DatosAcceso acceso);
  Future<DatosAcceso?> restaurar();
  Future<void> borrar();
}
```

El contracte parla en termes del domini: guarda un `DatosAcceso` i torna un `DatosAcceso`. Que per dins es guarden tres textos xifrats és un detall de la implementació.

## El repositori reconstruïx la sessió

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

`restaurar()` no es fia del que s’ha guardat: comprova que l’usuari i el taller continuen existint. Si algun ha desaparegut, esborra la sessió guardada i torna `null`, i l’aplicació demanarà l’accés com sempre.

## El `SesionViewModel` guarda, esborra i restaura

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

`iniciarSesion` i `cerrarSesion` **avisen primer i guarden després**, com l’interruptor d’Ajuda. El router redirigix tan prompte com rep l’avís, sense esperar l’emmagatzematge.

Les pantalles no canvien: `LoginRutaPantalla` continua rebent `onLogin: sesion.iniciarSesion` i `CuentaPantalla`, `onSalir: sesion.cerrarSesion`. Una funció que torna `Future<void>` es pot passar on se n’espera una que no torna res.

## Restaurar abans d’arrancar

La sessió ha d’estar restaurada **abans** que el router decidisca la primera pantalla. Si no, una adreça com `/cuenta` portaria al login encara que hi haguera una sessió guardada. Per això `main` espera `restaurar()` abans de `runApp`:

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

- **`SesionViewModel`** ara rep el repositori de sessió. La resta de `main` és la mateixa que vam preparar per al [tema](../../preferencias/tema/).
- **`try` / `catch`**: si l’emmagatzematge falla, l’aplicació arranca igualment i demana l’accés. Sense això, una excepció abans de `runApp` deixaria la pantalla en blanc.
- Mentre es restaura, el sistema mostra la pantalla d’inici nativa. Amb el nostre servici simulat l’espera és de menys de dos segons. En la pàgina següent la substituirem per una pantalla de càrrega pròpia.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Iniciar sessió, tancar l’aplicació del tot i obrir **Mi cuenta protegida** | S’obri el compte directament, sense passar per Login. |
| Polsar **Cerrar sesión** i reiniciar | Mi cuenta protegida torna a demanar l’accés. |
| Iniciar sessió, canviar en el servici l’identificador d’eixe usuari i reiniciar | La sessió no es restaura i es demana l’accés. Desfés després el canvi. |
| En Android Studio, obrir **Device Explorer**, entrar en `data/data/<paquet de l’app>/files/datastore/` i obrir el fitxer de preferències | Apareixen `mostrar_consejos` i `ultima_busqueda_talleres`, però no `sesion_usuario_id`: està en l’emmagatzematge segur. |

## Errors habituals

- **Restaurar després de `runApp`.** El router decidix la primera pantalla sense sessió i porta al login.
- **Oblidar `WidgetsFlutterBinding.ensureInitialized()`.** L’aplicació falla en arrancar amb un error sobre el *binding*.
- **No esborrar en tancar la sessió.** La sessió «ressuscita» en reiniciar.
- **Confondre recordar amb autenticar.** Açò recorda qui va iniciar sessió en este dispositiu; no comprova cap credencial.
- **Les còpies de seguretat automàtiques d’Android.** Android pot restaurar els fitxers de l’aplicació en reinstal·lar-la, però no la clau que els desxifra, i la lectura falla amb una `InvalidKeyException`. La documentació de `flutter_secure_storage` recomana desactivar-les amb `android:allowBackup="false"` en l’etiqueta `<application>` d’`android/app/src/main/AndroidManifest.xml`. El `try` / `catch` de `main` evita que eixe error impedisca arrancar.

Continua amb [Una pantalla de càrrega en arrancar](../pantalla-de-carga/).
