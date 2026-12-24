---
title: "Errores habituales y comprobaciones"
sidebar:
  order: 10
---

Con un servidor real, muchos fallos no están en el código de la aplicación, sino en los permisos o en la configuración del proyecto. Esta página reúne los más frecuentes y una comprobación completa.

## De un síntoma a su causa

| Qué ves | Causa probable |
| --- | --- |
| Lista vacía, sin error, aunque la tabla tiene filas | Falta la política de `select`, o su condición no se cumple para esa cuenta. |
| `42501 permission denied for table …` | Falta el `grant` para ese rol, o estás escribiendo una columna sin permiso. |
| `42501 new row violates row-level security policy` | La fila no cumple el `with check` de la política. |
| La actualización no falla, pero nada cambia | La política de `update` no alcanza a esa fila. Comprueba las filas devueltas. |
| `PGRST205`: no encuentra la tabla | El nombre está mal escrito o la tabla no se ha creado en este proyecto. |
| «No se ha podido completar» al crear una cuenta | El disparador ha fallado o el correo no es válido. Mira **Logs → Auth**. |
| «Confirma tu correo antes de entrar.» | **Confirm email** sigue activado. |
| El panel no deja borrar una cuenta | Tiene archivos en Storage. Bórralos antes desde **Storage**. |
| Google muestra `redirect_uri_mismatch` | La dirección de **Authorized redirect URIs** no es exactamente la Callback URL de tu proyecto. Los cambios pueden tardar entre cinco minutos y unas horas en aplicarse. |
| Google muestra `admin_policy_enforced` | El administrador de esa cuenta, por ejemplo la del centro, no permite aplicaciones externas. Usa una personal. |
| Después de entrar en Google, el navegador se queda en una web | Falta `objetosperdidos://acceso` en las **Redirect URLs** o el `intent-filter` del manifiesto. |
| Al volver del navegador se abre el tablón y no el formulario (o un error de ruta, si tu aplicación no tiene la ruta `/`) | Falta `flutter_deeplinking_enabled` en `false`. |
| Todo falla con `Failed host lookup` | La URL está mal copiada, no hay Internet o el proyecto está pausado. |
| `MissingPluginException` | Falta detener la aplicación y volver a ejecutar `flutter run` después de instalar un paquete. |

## Errores habituales

- **Usar la clave secreta porque «así funciona».** Funciona porque se salta todos los permisos, también para quien la encuentre en el APK. Si te ha pasado, bórrala en **Settings → API Keys** y crea otra.
- **Escribir `using (true)` para quitarse un error de encima.** En un `update` o un `delete` permitiría que cualquier cuenta cambiara los datos de todas.
- **Probar solo desde el panel.** SQL Editor y Table Editor trabajan como administrador y no pasan por las políticas. Prueba siempre desde la aplicación y con dos cuentas.
- **Confiar en un identificador enviado por la aplicación.** El autor sale de `auth.uid()`, no de un campo.
- **Cambiar las tablas en el panel y no guardarlo.** Si no está en `servidor/*.sql`, nadie podrá recrear tu base de datos.
- **Llamar a `Supabase.instance` desde una pantalla.** El cliente se pasa a los servicios en `main`. Ningún archivo de `ui/` ni de `domain/` importa `supabase_flutter`.
- **Olvidar el permiso `INTERNET` en la versión publicada.** Añádelo en `android/app/src/main/AndroidManifest.xml`, como en [Preparar el servidor](../../../persistencia/datos-remotos/servidor/#permisos-de-red-en-android).

## Comprobación completa

Hazla con dos cuentas, Ana y Pau, y a ser posible con dos dispositivos.

| Acción | Resultado esperado |
| --- | --- |
| Instalar la aplicación y abrirla sin sesión | Se ve el tablón. |
| Pulsar **He encontrado algo** y entrar como Ana | Después de entrar se abre el formulario. |
| Publicar un objeto | Aparece el primero, con su nombre. |
| Abrir el tablón en otro dispositivo | Se ve el mismo objeto. |
| Marcarlo como devuelto | Los dos dispositivos lo muestran al recargar. |
| Poner una foto, cerrar la aplicación y abrirla | Siguen la sesión y la foto. |
| Cerrar sesión y entrar con Google | Vuelve a la aplicación con la sesión iniciada. |
| Repetir las pruebas que se saltan la interfaz de [Escribir con permisos](../escribir-con-permisos/#probar) | El servidor las rechaza. |
| Buscar `supabase` en `lib/ui` y `lib/domain` | Ningún resultado. |
| `flutter analyze` | Sin errores. |

Vuelve ahora a las preguntas de [Busca los límites](../pantallas/#actividad-busca-los-límites). ¿Qué ha cambiado en cada respuesta?

## Para practicar

1. **Comentarios.** Crea una tabla `comentarios` relacionada con `objetos` y con `perfiles`, para poder escribir «Creo que es mío» en un objeto. Decide y justifica quién puede leerlos, escribirlos y borrarlos.
2. **Una imagen del objeto.** Permite adjuntar una foto al publicar. Necesitarás otro bucket, una columna con la ruta y decidir qué ocurre si la foto se sube, pero la inserción falla.

Ahora aplica todo esto en la [Entrega 4 del proyecto integrador](../../../proyecto-integrador/entrega-4/).
