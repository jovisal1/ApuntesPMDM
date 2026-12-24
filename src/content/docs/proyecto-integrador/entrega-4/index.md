---
title: "Entrega 4"
description: "Servidor real con Supabase: base de datos con permisos, cuentas con contraseña y acceso social, e imagen de perfil en la aplicación de reserva de espacios."
sidebar:
  order: 1
  label: "Enunciado y organización"
---

En esta cuarta entrega llevarás la aplicación de reserva de espacios de la [tercera entrega](../entrega-3/) a un servidor real, con los contenidos de [Un servidor real](../../paquetes-y-servicios/servidor-real/). Hasta ahora, los datos estaban en un json-server de tu ordenador, y para entrar bastaba con escribir un nombre y un correo. Al terminar, los espacios y las reservas estarán en Supabase, cada usuario tendrá una cuenta, con contraseña o con acceso social. Solo podrá ver sus propias reservas y podrá poner una foto en su perfil.

El trabajo se divide en tres partes:

1. **Base de datos y permisos:** crear las tablas en Supabase, decidir quién puede leer y escribir cada una y sustituir los servicios de json-server.
2. **Cuentas y sesión:** registro y acceso con contraseña, acceso social, y sesión recordada con los tokens de Supabase.
3. **Imagen de perfil:** elegir una imagen de la galería, subirla a Storage y mostrarla.

## Qué debes demostrar

- Diseñar tablas de PostgreSQL con tipos, restricciones y relaciones, y documentarlas en archivos SQL.
- Proteger los datos en el servidor con permisos por tabla, por columna y por fila, sin depender de lo que oculte la interfaz.
- Autenticar a los usuarios con un servicio externo y guardar su sesión de forma segura.
- Integrar un proveedor externo de identidad y devolver el control a la aplicación con un enlace propio.
- Distinguir una clave pública de una secreta, y saber cuál puede ir en la aplicación.
- Seleccionar una imagen del dispositivo, subirla a un servicio de archivos y tratar los fallos de cada paso.
- Cambiar de proveedor de datos conservando los contratos y las pantallas que no lo necesitan.

## Antes de empezar

Partirás de la aplicación que entregaste en la Entrega 3: contratos con `Future`, repositorios remotos, estados de carga, recordatorios en SQLite, preferencias y sesión recordada. Usa un proyecto de Supabase nuevo, distinto del de Objetos perdidos, y comprueba que esté activo cuando se vaya a corregir.

Algunos comportamientos de la Entrega 3 cambian:

- **json-server desaparece.** Los espacios, los usuarios y las reservas están en Supabase. Ya no hacen falta `db.json`, la dirección base ni el paquete `http`.
- **Acceso y Registro piden contraseña.** Acceso deja de comparar el nombre y el correo: usa el correo y la contraseña. La aplicación no guarda contraseñas en ningún sitio.
- **En Registro**, la confirmación del correo se sustituye por la de la contraseña. La aceptación de condiciones se mantiene.
- **Registro inicia la sesión.** Al crear la cuenta, el usuario entra directamente y va a su destino, sin volver a Acceso. Desaparecen el aviso «Cuenta creada» y la precarga de datos en Acceso.
- **Acceso y Registro tienen un botón para entrar con un proveedor externo**, como Google o GitHub.
- **El correo único lo comprueba el servidor**, no la aplicación.
- **La sesión guardada es la de Supabase**, con sus tokens. Sustituye al identificador de usuario que guardabas en el almacenamiento seguro. La casilla **Recordar mi correo** se mantiene.
- **Los identificadores son UUID** que genera el servidor. Los recordatorios de reservas antiguas dejan de mostrarse, y no es un error. El recordatorio de ejemplo ya no es necesario.
- **Perfil** muestra la foto del usuario y permite cambiarla.
- Añade las dependencias `supabase_flutter` e `image_picker`.

Lo demás se conserva: rutas, formularios de reserva, recordatorios, preferencias y estados de carga siguen cumpliendo los requisitos de las entregas anteriores. Los comentarios y la disponibilidad pueden seguir en memoria, con los cambios que se explican en [Datos que siguen en memoria](./base-de-datos/#datos-que-siguen-en-memoria).

## Parte 1. Base de datos y permisos

- Las tablas `espacios`, `perfiles` y `reservas` tienen tipos, restricciones y relaciones, y la seguridad por filas activada.
- Cualquiera puede consultar los espacios sin iniciar sesión. Nadie puede modificarlos desde la aplicación.
- Cada cuenta ve y crea solo sus propias reservas, y el servidor lo garantiza.
- La reserva y sus servicios contratados se guardan en una sola petición.
- Los archivos SQL están en `servidor/` y permiten recrear la base de datos en un proyecto vacío.

En [Base de datos y permisos](./base-de-datos/) encontrarás las tablas, los permisos y las pruebas.

## Parte 2. Cuentas y sesión

- Registro crea una cuenta con nombre, correo y contraseña, y un disparador crea su perfil.
- Acceso comprueba el correo y la contraseña en el servidor, y muestra mensajes comprensibles.
- Se puede entrar con un proveedor externo, sin contraseña, y volver al destino que se había pedido.
- La sesión se recuerda entre ejecuciones y se guarda en el almacenamiento seguro.
- Las rutas protegidas y la pantalla de carga siguen funcionando como en la Entrega 3.

En [Cuentas y sesión](./cuentas/) se detallan los formularios y el comportamiento en cada caso.

## Parte 3. Imagen de perfil

- Perfil permite elegir una imagen de la galería, que se reduce y se sube a Storage.
- Cada cuenta solo puede escribir en su propia carpeta.
- Si algo falla, el perfil conserva la foto anterior.

En [Imagen de perfil](./imagen-de-perfil/) tienes los requisitos y las pruebas.

## Arquitectura propuesta

Mantén la organización en `ui`, `domain` y `data`. El árbol muestra solo las piezas nuevas o que cambian; los nombres son orientativos.

```text
servidor/
├── 1_espacios.sql                              ← tabla, permisos y datos de ejemplo
├── 2_perfiles.sql                              ← perfiles y disparador
├── 3_reservas.sql                              ← reservas y sus permisos
└── 4_fotos.sql                                 ← bucket y políticas
android/app/src/main/AndroidManifest.xml        ← esquema propio para el acceso social
lib/
├── main.dart                                   ← inicia Supabase y pasa el cliente a los servicios
├── data/
│   ├── services/
│   │   ├── supabase_config.dart                ← URL, clave pública y tiempos límite
│   │   ├── sesion_segura_storage.dart          ← sesión en el almacenamiento seguro
│   │   ├── espacios_supabase_service.dart
│   │   ├── cuentas_supabase_service.dart       ← Auth y perfiles
│   │   ├── reservas_supabase_service.dart
│   │   └── fotos_supabase_service.dart         ← Storage
│   ├── models/…_dto.dart                       ← columnas de PostgreSQL
│   └── repositories/…_supabase_repository.dart
├── domain/
│   ├── models/usuario.dart                     ← añade la foto
│   └── repositories/…                          ← los que ya tienes; cambia el de usuarios
└── ui/
    ├── acceso/, registro/                      ← contraseña y botón de acceso social
    └── perfil/                                 ← foto y su ViewModel
```

`supabase_flutter` solo se importa en `main.dart` y en `data/services/`.

## Cómo trabajar las tres partes

1. **Espacios.** Crea la tabla, inserta tus datos de ejemplo y sustituye el repositorio de espacios. El catálogo y el detalle deben funcionar sin sesión.
2. **Cuentas.** Crea los perfiles, cambia los formularios de Acceso y Registro y sustituye la sesión guardada. Cuando funcione con contraseña, añade el acceso social.
3. **Reservas.** Crea la tabla y sus permisos. Necesita las cuentas, porque cada reserva pertenece a una.
4. **Imagen de perfil.** Crea el bucket y añade la foto.
5. **Limpieza.** Borra los servicios de json-server, `db.json` y las dependencias que ya no uses, y actualiza el README.

Los usuarios y las reservas dependen unos de otros, así que entre los pasos 2 y 3 Mis reservas puede no funcionar. Haz un *commit* al terminar cada paso.

## README

Explica cómo crear el proyecto de Supabase (qué ajustes cambiar y en qué orden ejecutar los archivos SQL), qué contiene cada tabla y, en una tabla, quién puede leer, crear, modificar y borrar en cada una. Indica dos cuentas de prueba con datos inventados, qué proveedor externo has usado y qué direcciones hay que configurar.

:::danger[La clave secreta no se entrega]
Antes de cada *commit*, comprueba que en el repositorio solo está la clave pública (`sb_publishable_…`). Tampoco puede estar el *Client secret* del proveedor externo, que solo va en el panel de Supabase. Si alguna vez has subido la secreta, borrarla del archivo no basta, porque sigue en el historial de Git: anúlala en el panel de Supabase, o en la web del proveedor si es el *Client secret*, y crea otra.
:::

## Mejoras opcionales

Las mejoras opcionales se describen en [Posibles ampliaciones](./ampliaciones/).

## Referencias

[Preparar Supabase](../../paquetes-y-servicios/servidor-real/preparar-supabase/): proyecto, claves y conexión.

[Leer una tabla](../../paquetes-y-servicios/servidor-real/leer-una-tabla/): tablas, `grant`, políticas de lectura, DTO y servicio.

[Cuentas y sesión](../../paquetes-y-servicios/servidor-real/cuentas-y-sesion/): perfiles, disparador, registro, acceso y sesión segura.

[Escribir con permisos](../../paquetes-y-servicios/servidor-real/escribir-con-permisos/): autor, permisos por columna y por fila, filas privadas y datos `jsonb`.

[La foto de perfil](../../paquetes-y-servicios/servidor-real/foto-de-perfil/): `image_picker`, buckets y orden de los pasos.

[Acceso social](../../paquetes-y-servicios/servidor-real/acceso-social/): OAuth, direcciones de vuelta, esquema propio y `Stream` de sesiones.

[Errores habituales y comprobaciones](../../paquetes-y-servicios/servidor-real/comprobaciones/): de un síntoma a su causa.
