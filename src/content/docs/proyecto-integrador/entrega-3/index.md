---
title: "Entrega 3"
description: "Datos remotos, persistencia local y estados de carga en la aplicación de reserva de espacios."
sidebar:
  order: 1
  label: "Enunciado y organización"
---

En esta tercera entrega ampliarás la aplicación de reserva de espacios de la [segunda entrega](../entrega-2/) con los contenidos de [Persistencia](../../persistencia/). Hasta ahora, los usuarios registrados y las reservas confirmadas desaparecían al cerrar la aplicación. Al terminar esta entrega, los espacios, los usuarios y las reservas estarán en un servidor; el dispositivo guardará los recordatorios de cada reserva, las preferencias y la sesión; y cada pantalla explicará qué ocurre mientras espera los datos o cuando no puede obtenerlos.

El trabajo se divide en tres partes:

1. **Datos locales:** guardar en el dispositivo los recordatorios de las reservas, las preferencias del usuario y la sesión iniciada.
2. **Datos remotos:** obtener y guardar los espacios, los usuarios y las reservas en una API servida con json-server.
3. **Estados de carga:** mostrar en cada pantalla la carga, el vacío y el error, y desactivar las acciones mientras trabajan.

## Qué debes demostrar

- Elegir dónde guardar cada dato según su importancia y su tipo: datos compartidos en el servidor, registros propios del dispositivo en SQLite, ajustes en preferencias y datos sensibles en el almacenamiento seguro.
- Consultar y crear datos en una API REST con `http`, convirtiendo el JSON en DTO y modelos de dominio.
- Guardar registros relacionados en una base de datos SQLite con `sqflite`, con su esquema, sus datos iniciales y transacciones.
- Mantener los contratos de los repositorios, de modo que las pantallas no sepan si los datos vienen del dispositivo o del servidor.
- Mostrar en cada pantalla los estados de carga, vacío y error, y permitir reintentar.

## Antes de empezar

Partirás de la aplicación que entregaste en la Entrega 2: rutas con `go_router`, formularios con ViewModels y repositorios en memoria. Los recorridos no cambian: cambiarás de dónde salen los datos y cómo espera la interfaz, y añadirás algunos elementos a las pantallas. El servidor será local; no se exige autenticación real ni publicar el servidor en Internet.

Algunos comportamientos de la Entrega 2 cambian:

- Los espacios, los usuarios y las reservas **están en el servidor**. Los usuarios creados en Registro y las reservas confirmadas se conservan al cerrar y volver a abrir la aplicación.
- Cada reserva propia futura puede tener un **recordatorio**, que se guarda solo en el dispositivo. El detalle de la reserva tiene el botón **Añadir recordatorio** o **Ver recordatorio**, y Mis reservas indica qué reservas lo tienen y avisa de los pendientes.
- Acceso tiene la casilla **Recordar mi correo**.
- Perfil tiene un selector de tema.
- El catálogo tiene, al menos, una búsqueda por nombre, aunque en la Entrega 2 fuera una ampliación.
- La sesión iniciada **se recuerda** entre ejecuciones hasta que el usuario la cierra.
- Los métodos de los repositorios devuelven `Future`, y cada pantalla muestra qué ocurre mientras espera.
- Los repositorios pasan a tener **contratos**. En las entregas anteriores eran clases concretas en `data/repositories/`. Ahora define cada contrato como clase abstracta en `domain/repositories/` (`EspaciosRepository`, `UsuariosRepository`, `ReservasRepository`, `RecordatoriosRepository`…) y nombra cada implementación según su fuente (`ReservasRemoteRepository`, `RecordatoriosSqliteRepository`…), como en [Un repositorio asíncrono](../../persistencia/datos-asincronos/repositorio-asincrono/).
- Añade las dependencias `http`, `sqflite`, `path`, `shared_preferences` y `flutter_secure_storage` en `pubspec.yaml`.

## Parte 1. Datos locales

### Recordatorios en SQLite

- Las tablas `recordatorios` y `tareas_recordatorio` guardan, para cada reserva propia futura, la fecha del aviso, una nota y una lista de tareas.
- En la primera ejecución se inserta un recordatorio de ejemplo, y no se repite en las siguientes.
- El esquema pasa de la versión 1 a la 2 con una migración que conserva los datos.
- El recordatorio y sus tareas se guardan en una **transacción**; marcar una tarea se conserva al reiniciar, y eliminar un recordatorio pide confirmación y borra también sus tareas.
- Mis reservas indica qué reservas tienen recordatorio y avisa de los recordatorios pendientes.

### Preferencias

- El catálogo tiene, al menos, una búsqueda por nombre, y recuerda la última búsqueda o filtro.
- Perfil permite elegir el tema claro, oscuro o el del sistema, y la aplicación se abre directamente con el tema elegido.

### Sesión recordada

- El identificador del usuario que inicia sesión se guarda en el almacenamiento seguro, y la sesión se restaura al arrancar si el usuario sigue existiendo en el servidor.
- Mientras se comprueba la sesión, la aplicación muestra una pantalla de carga y el router no redirige todavía.
- La casilla **Recordar mi correo** guarda el correo en el almacenamiento seguro.

En [Datos locales](./datos-locales/) encontrarás el esquema mínimo, los campos del recordatorio y el comportamiento esperado en cada caso.

## Parte 2. Datos remotos

- Un `db.json` con los espacios, los usuarios y las reservas se sirve con json-server desde tu ordenador.
- Los servicios remotos consultan y crean datos con `http`; los DTO tienen `fromJson` y los repositorios los convierten en modelos de dominio sin cambiar sus contratos.
- Registro comprueba que el correo no exista antes de crear el usuario, y Confirmar reserva envía la reserva con sus servicios contratados en una sola petición.
- La dirección base del servidor está en un único lugar y el README explica cuál usar en el emulador, en Genymotion o en un dispositivo físico.
- Cada petición tiene un tiempo límite de 10 segundos, y cualquier fallo se convierte en un estado de error comprensible.

En [Datos remotos](./datos-remotos/) tienes las peticiones, las direcciones y la respuesta esperada ante cada error.

## Parte 3. Estados de carga

- Catálogo, detalle de espacio, Mis reservas y Recordatorio muestran un estado distinto mientras cargan, cuando no hay datos y cuando falla la carga, con **Reintentar**.
- El catálogo se puede recargar deslizando hacia abajo, sin que la lista desaparezca.
- Entrar, Crear cuenta, Confirmar reserva y Guardar recordatorio se desactivan y muestran un indicador mientras trabajan.

En [Estados de carga](./estados-de-carga/) se detalla qué debe mostrar cada pantalla.

## Arquitectura propuesta

Mantén la organización en `ui`, `domain` y `data`. El árbol siguiente muestra solo las piezas nuevas o que cambian; los nombres son orientativos.

```text
lib/
├── main.dart                                   ← carga el tema, arranca y restaura la sesión
├── data/
│   ├── services/
│   │   ├── api_config.dart                     ← dirección base del servidor
│   │   ├── espacios_remote_service.dart        ← http + json-server
│   │   ├── usuarios_remote_service.dart
│   │   ├── reservas_remote_service.dart
│   │   ├── base_datos_service.dart             ← sqflite: apertura, esquema y datos iniciales
│   │   ├── preferencias_service.dart           ← shared_preferences
│   │   └── sesion_guardada_service.dart        ← flutter_secure_storage
│   ├── models/…_dto.dart                       ← fromJson / toJson
│   └── repositories/
│       ├── espacios_remote_repository.dart
│       ├── usuarios_remote_repository.dart
│       ├── reservas_remote_repository.dart
│       └── recordatorios_sqlite_repository.dart
├── domain/
│   ├── models/recordatorio.dart                ← Recordatorio y TareaRecordatorio
│   └── repositories/…                          ← contratos con Future
└── ui/
    ├── core/
    │   ├── estado_carga.dart
    │   ├── view_models/tema_viewmodel.dart
    │   └── ui/estado_vacio.dart, estado_error.dart, cargando_pantalla.dart
    └── recordatorio/                           ← pantalla y ViewModel del recordatorio
servidor/db.json
```

| Elemento | Responsabilidad |
| --- | --- |
| **Servicio** | Habla con una tecnología concreta: HTTP, SQLite, preferencias o almacenamiento seguro. Trabaja con DTO o mapas y pone el tiempo límite de cada petición remota. |
| **Repositorio** | Cumple el contrato del dominio, convierte DTO o filas en modelos y oculta de dónde vienen los datos. |
| **ViewModel** | Llama a los repositorios y gestiona `EstadoCarga` y los errores. |
| **Pantalla** | Crea su ViewModel una vez, dibuja cada estado y navega. |

## Cómo trabajar las tres partes

Las partes se han presentado por tipo de dato, pero conviene trabajarlas en otro orden:

1. **Repositorios asíncronos.** Extrae los contratos, haz que devuelvan `Future` y simula una espera en los servicios en memoria. La aplicación debe seguir funcionando.
2. **Estados de carga.** Adapta las pantallas para mostrar cada estado. Con la espera simulada, podrás comprobarlos antes de tener servidor o base de datos.
3. **Datos remotos.** Prepara `db.json`, arranca json-server y sustituye los repositorios de espacios, usuarios y reservas por los remotos.
4. **Datos locales.** Añade los recordatorios con SQLite, las preferencias y la sesión recordada.

Si sigues este orden, cada paso cambia una sola capa y la aplicación compila al terminar cada uno.

## Mejoras opcionales

Las mejoras opcionales se describen en [Posibles ampliaciones](./ampliaciones/).

## Referencias

[De memoria a almacenamiento](../../persistencia/datos-asincronos/): contratos asíncronos, ViewModels que cargan datos, estados de carga, vacío y error, recarga y acciones que tardan.

[Preferencias](../../persistencia/preferencias/): ajustes, último filtro y tema.

[Datos sensibles](../../persistencia/datos-sensibles/): almacenamiento seguro, sesión recordada y pantalla de carga al arrancar.

[Base de datos local](../../persistencia/base-de-datos/): esquema, datos iniciales, consultas, transacciones y migraciones.

[Datos remotos](../../persistencia/datos-remotos/): json-server, peticiones `GET` y `POST`, DTO con `fromJson` y `toJson`, y errores de red.
