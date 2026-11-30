---
title: "Datos sensibles"
sidebar:
  label: "Introducción"
  order: 1
---

Algunos datos no deben quedar a la vista de cualquiera que acceda a los archivos del dispositivo o a una copia de seguridad: el identificador de una sesión, un token de acceso a un servidor o una clave de una API. Son **datos sensibles**, y no se guardan en preferencias.

Siguiendo con la comparación anterior: las preferencias son notas adhesivas en el monitor; los datos sensibles van en una **caja fuerte**. Se guarda poco y se abre solo cuando hace falta, pero quien se lleve el ordenador no puede leer lo que hay dentro.

## Por qué no usar preferencias

`shared_preferences` guarda los valores **sin cifrar**. En Android, por ejemplo, terminan en un archivo sin cifrar dentro de la carpeta de la aplicación. Con un dispositivo con permisos de administrador, una copia de seguridad o una herramienta de depuración, ese archivo se puede leer.

El paquete **`flutter_secure_storage`** guarda los valores cifrados con los mecanismos del sistema operativo:

| Plataforma | Dónde se guarda |
| --- | --- |
| Android | Cifrado con una clave del Android Keystore |
| iOS y macOS | Keychain |
| Web | Almacenamiento del navegador cifrado con WebCrypto; menos protegido que en móvil |

Su uso es parecido al de las preferencias: claves de texto y valores de texto. Solo admite `String`, así que otros tipos se convierten al guardar y al leer.

## Qué guardar y qué no

| Guárdalo en almacenamiento seguro | No lo guardes en ningún sitio del dispositivo |
| --- | --- |
| Identificador de la sesión iniciada | Contraseñas del usuario |
| Token de acceso o de refresco de un servidor | Datos bancarios o de documentos de identidad |
| Claves que la aplicación necesita para un servicio | Información que no necesitas para que la aplicación funcione |

:::caution[Guardar no es autenticar]
Recordar el identificador de un usuario permite **restaurar** su sesión, pero no demuestra quién es. En nuestro catálogo el acceso es de demostración, con nombre y correo. En una aplicación real, el servidor comprobaría las credenciales y devolvería un token, y ese token es lo que se guardaría aquí.
:::

## Instalación

```bash
flutter pub add flutter_secure_storage
```

:::caution[Vuelve a ejecutar la aplicación]
Este paquete incluye código nativo de Android e iOS. Después de instalarlo, detén la aplicación y vuelve a ejecutar `flutter run`: ni hot reload ni hot restart cargan ese código, y la primera llamada fallaría con `MissingPluginException`.
:::

Si al compilar para Android aparece un error que indica que el `minSdkVersion` es demasiado bajo, súbelo en `android/app/build.gradle` (o `build.gradle.kts`) al valor que indique el mensaje.

## El ejemplo de este apartado

Haremos que **Mi cuenta protegida** recuerde la sesión: si el usuario inicia sesión y cierra la aplicación, al volver a abrirla seguirá dentro hasta que pulse **Cerrar sesión**.

Archivos de este apartado:

```text
lib/
  main.dart                                          ← restaura la sesión al arrancar
  data/services/sesion_guardada_service.dart         ← nuevo
  data/repositories/sesion_segura_repository.dart    ← nuevo
  domain/repositories/sesion_repository.dart         ← nuevo
  domain/repositories/inscripciones_repository.dart  ← buscarUsuarioPorId
  data/repositories/inscripciones_local_repository.dart
  ui/core/view_models/sesion_viewmodel.dart
  ui/core/redireccion_sesion.dart                    ← espera a la sesión
  ui/core/ui/cargando_pantalla.dart                  ← nuevo
  ui/core/app_router.dart                            ← ruta /cargando
```

## Cómo vamos a trabajar

1. **[Guardar en el almacenamiento seguro](./almacenamiento-seguro/).** Un servicio que escribe, lee y borra los datos de la sesión.
2. **[Recordar la sesión](./recordar-la-sesion/).** Un repositorio que reconstruye la sesión y un `SesionViewModel` que la restaura al arrancar.
3. **[Una pantalla de carga al arrancar](./pantalla-de-carga/).** La aplicación arranca enseguida y el router espera a saber si hay sesión.

Empieza por [Guardar en el almacenamiento seguro](./almacenamiento-seguro/).
