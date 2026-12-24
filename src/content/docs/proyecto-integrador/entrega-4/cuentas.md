---
title: "Cuentas y sesión"
description: "Registro, acceso con contraseña, acceso social y sesión recordada con Supabase en la cuarta entrega."
sidebar:
  order: 3
---

Acceso y Registro dejan de ser una demostración: el servidor comprueba quién es cada usuario. Se explica en [Cuentas y sesión](../../../paquetes-y-servicios/servidor-real/cuentas-y-sesion/).

Para la entrega, desactiva la confirmación del correo en el proyecto y explícalo en el README.

## Registro — `/registro`

| Campo | Validación |
| --- | --- |
| Nombre y apellidos | Obligatorio, de 2 a 60 caracteres, sin contar los espacios de los extremos. |
| Correo | Obligatorio y con formato válido. Se envía en minúsculas. |
| Contraseña | Al menos 8 caracteres. El texto se oculta y un botón permite mostrarlo. |
| Repetir contraseña | Igual que la anterior. Sustituye a la confirmación del correo. |
| Aceptación de condiciones | Marcada, como en la Entrega 2. |

| Situación | Comportamiento esperado |
| --- | --- |
| Datos correctos | Se crea la cuenta, el disparador crea su perfil y el usuario entra directamente en su destino. |
| Correo ya registrado | «Ya existe una cuenta con ese correo», y se conservan los valores. |
| Contraseña que el servidor considera débil | Un mensaje que pide otra más segura. |
| El servidor no responde | Mensaje de error, y se conservan los valores. |
| Pulsar Crear cuenta varias veces | Se envía una sola petición. |

El nombre viaja en los datos adicionales del registro. La aplicación **no** inserta el perfil: lo hace el disparador.

## Acceso — `/acceso`

| Situación | Comportamiento esperado |
| --- | --- |
| Correo y contraseña correctos | Abre el destino guardado o el catálogo. |
| Correo inexistente o contraseña incorrecta | El mismo mensaje en los dos casos: «El correo o la contraseña no son correctos». |
| **Recordar mi correo** marcada | Funciona como en la Entrega 3. Nunca se guarda la contraseña. |

El enlace a Registro y el de vuelta conservan el destino, como en las entregas anteriores.

## Acceso social

Se explica en [Acceso social](../../../paquetes-y-servicios/servidor-real/acceso-social/). Acceso y Registro ofrecen el mismo botón, por ejemplo **Continuar con Google**. Usa el proveedor que prefieras entre los que admite Supabase.

- La aplicación tiene un esquema propio, distinto del de Objetos perdidos, declarado en el manifiesto y en las **Redirect URLs** de Supabase.
- El disparador crea el perfil también en este caso, aunque el proveedor no envíe el nombre o sea demasiado largo. Adapta el límite del ejemplo al de tu tabla.
- Junto al botón se avisa de que, al continuar, se aceptan las condiciones, porque no se pasa por la casilla de Registro.
- El *Client secret* solo está en el panel de Supabase.

| Situación | Comportamiento esperado |
| --- | --- |
| Entrar por primera vez | Se abre el navegador y, al dar permiso, vuelve a la aplicación con la sesión iniciada. Se crea su perfil. |
| Entrar otra vez | Recupera la misma cuenta, con sus reservas y su foto. |
| Llegar desde una ruta protegida | Después de entrar, abre ese destino, si la aplicación ha seguido abierta. |
| Abandonar, entrar con contraseña y terminar después en el navegador | La aplicación muestra la cuenta del proveedor, nunca los datos de una con la sesión de otra. |
| Cancelar en la página del proveedor (si ya diste permiso, retíralo antes en su web) | Mensaje de error comprensible, y se puede volver a intentar. |
| Volver a la aplicación sin terminar | Los formularios siguen disponibles, sin ningún indicador de carga permanente. |
| Cerrar la aplicación y volver a abrirla | La sesión se recuerda igual que con contraseña. |
| **Recordar mi correo** | No interviene en este acceso. |

## Sesión

La sesión de Supabase se guarda en el almacenamiento seguro con una implementación de `LocalStorage`. Elimina el código que guardaba el identificador de usuario en la Entrega 3.

| Situación | Comportamiento esperado |
| --- | --- |
| Cerrar la aplicación y volver a abrirla | Pantalla de carga y después el destino, con la sesión iniciada. |
| Abrir una ruta protegida sin sesión | Pantalla de carga y después Acceso, conservando el destino. |
| La cuenta se ha borrado en el panel (pruébalo con una sin foto: Supabase no deja borrar cuentas con archivos) | La aplicación arranca sin sesión y borra la guardada. |
| El servidor no responde al arrancar | La aplicación sale de la pantalla de carga sin sesión, pero no borra la guardada. |
| Cerrar sesión | Se borra la sesión, pero no el correo recordado, y Mis reservas pide el acceso. |
| Entrar con otra cuenta en el mismo teléfono | No ve las reservas, los recordatorios ni la foto de la anterior. |

Los recordatorios siguen en SQLite. Guarda en `usuario_id` el identificador de la cuenta de Supabase.

## Errores

Cuando el servidor rechace el acceso o el registro, el servicio convierte la `AuthException` en una excepción del dominio con el motivo, como `CuentaException`. Así el ViewModel elige el mensaje sin importar `supabase_flutter`. Un fallo de conexión no es un rechazo: muestra un mensaje distinto, que invite a reintentar. El detalle técnico va a la consola; nunca escribas en ella la contraseña ni los tokens.

Continúa con [Imagen de perfil](../imagen-de-perfil/).
