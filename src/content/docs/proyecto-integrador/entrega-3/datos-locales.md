---
title: "Datos locales"
description: "Recordatorios en SQLite, preferencias y sesión recordada de la tercera entrega."
sidebar:
  order: 2
---

Los datos principales de la aplicación (espacios, usuarios y reservas) están en el servidor, como se explica en [Datos remotos](../datos-remotos/). En el dispositivo se guarda lo que solo le interesa a quien usa este teléfono: sus **recordatorios** de reserva, sus preferencias y la sesión iniciada. Cada tipo de dato va al almacenamiento que le corresponde, como se explica en [Persistencia](../../../persistencia/):

| Dato | Dónde se guarda | Apuntes |
| --- | --- | --- |
| Recordatorios y sus tareas | Base de datos SQLite (`sqflite`) | [Base de datos local](../../../persistencia/base-de-datos/) |
| Último filtro y tema | Preferencias (`shared_preferences`) | [Preferencias](../../../persistencia/preferencias/) |
| Sesión iniciada y correo recordado | Almacenamiento seguro (`flutter_secure_storage`) | [Datos sensibles](../../../persistencia/datos-sensibles/) |

Ejecuta la aplicación en un emulador o en un dispositivo físico: `sqflite` no funciona en Chrome sin configuración adicional.

## Recordatorios de reserva

Un **recordatorio** ayuda al usuario a preparar una reserva: cuándo quiere que la aplicación se lo recuerde, una nota y una lista de tareas pendientes («Llevar el portátil», «Confirmar los asistentes»…). Cada reserva propia **futura** puede tener, como máximo, un recordatorio. En una reserva que ya ha empezado, el recordatorio que tuviera se muestra solo para consultar y marcar tareas, y no se puede crear uno nuevo.

Los recordatorios no se envían al servidor: si el usuario cambia de teléfono, los pierde, y no pasa nada grave. Por eso son un buen candidato para la base de datos local.

### Esquema

Crea, al menos, estas tablas. Los nombres de las columnas son orientativos; las relaciones y las restricciones son obligatorias.

| Tabla | Columnas mínimas | Relaciones y restricciones |
| --- | --- | --- |
| `recordatorios` | `id`, `usuario_id`, `reserva_id`, `fecha_aviso`, `nota` | `id TEXT PRIMARY KEY`. `UNIQUE(usuario_id, reserva_id)`: un recordatorio por reserva y usuario. `usuario_id` y `reserva_id` **no** son claves ajenas: los usuarios y las reservas están en el servidor. |
| `tareas_recordatorio` | `id`, `recordatorio_id`, `texto`, `hecha` | `recordatorio_id` es clave ajena a `recordatorios` con `ON DELETE CASCADE`. `hecha` es `INTEGER` con 0 o 1, porque SQLite no tiene tipo booleano. |

- Genera el identificador de los recordatorios nuevos antes de insertarlos ([Identificadores de texto](../../../persistencia/base-de-datos/consultas/#identificadores-de-texto)).
- Activa las claves ajenas al abrir la base de datos, o el borrado en cascada no funcionará ([Abrir la base de datos y crear las tablas](../../../persistencia/base-de-datos/abrir-y-crear/)).
- Guarda las fechas como texto ISO 8601, como en los apuntes.
- Crea primero el esquema en la **versión 1**, con las tareas ordenadas por `id`. Cuando funcione, pasa a la **versión 2** con una migración en `onUpgrade` que añada a `tareas_recordatorio` la columna `orden INTEGER NOT NULL DEFAULT 0` ([Versiones y migraciones](../../../persistencia/base-de-datos/migraciones/)). Las tareas nuevas guardan su posición en `orden`, y la lista se ordena por `orden` y después por `id`. `onCreate` crea directamente la versión 2 en instalaciones nuevas.
- Documenta en el README las tablas, sus campos y lo que cambia en cada versión.

Crea el modelo de dominio `Recordatorio`, con su lista de `TareaRecordatorio`, y el contrato `RecordatoriosRepository` con su implementación sobre SQLite. Las pantallas no conocen las tablas.

### Datos iniciales

En la primera ejecución, inserta un recordatorio de ejemplo, con dos o tres tareas y alguna sin hacer, para una reserva futura del usuario de la demostración en `db.json` (por ejemplo, `u1`). Si todas sus reservas de ejemplo ya han pasado, añade en `db.json` una con fecha futura. Pon la fecha de aviso del ejemplo en el pasado, aunque el formulario no lo permitiría, para que el aviso de pendientes se vea al iniciar sesión.

| Situación | Comportamiento esperado |
| --- | --- |
| Primera ejecución tras instalar | Se crea la base de datos con el recordatorio de ejemplo. |
| Ejecuciones siguientes | No se vuelve a insertar: el ejemplo no se duplica. |
| Desinstalar e instalar de nuevo (sin copia de seguridad de Android activa, o con `allowBackup="false"`) | Vuelve a aparecer solo el recordatorio de ejemplo. |
| Ejecutar la versión 1, crear un recordatorio y actualizar a la versión 2 sin desinstalar | El recordatorio y sus tareas se conservan, y las tareas aparecen en el mismo orden. |

### Recordatorio de una reserva — `/reservas/:id/recordatorio`

Desde el detalle de una reserva propia, el botón **Añadir recordatorio** (solo en reservas futuras) o **Ver recordatorio** (si ya existe) abre esta pantalla. Para probar la creación, usa una reserva futura creada durante la entrega. Es una ruta protegida y aplica las mismas comprobaciones de propiedad que `/reservas/:id`.

| Campo | Validación |
| --- | --- |
| Fecha y hora del aviso | Obligatoria, posterior al momento actual y anterior al inicio de la reserva. |
| Nota | Opcional, como máximo 200 caracteres. |
| Tareas | Un único campo **Nueva tarea** con un botón **Añadir**: el texto debe tener de 1 a 60 caracteres sin contar los espacios de los extremos, y se valida al pulsar **Añadir**. Las tareas añadidas se muestran en una lista con una casilla (`CheckboxListTile`) y un botón para quitarlas. Como máximo, 10 tareas. |

| Situación | Comportamiento esperado |
| --- | --- |
| Guardar un recordatorio nuevo | El recordatorio y sus tareas se guardan en una **transacción**: o se guarda todo o no se guarda nada ([Un registro y sus filas relacionadas](../../../persistencia/base-de-datos/consultas/#un-registro-y-sus-filas-relacionadas)). |
| Editar un recordatorio y guardar | En una transacción, se actualiza el recordatorio y se sustituyen sus tareas. |
| Marcar o desmarcar una tarea | Se actualiza al instante y se conserva al reiniciar. |
| Eliminar el recordatorio | Pide confirmación. Si se confirma, se borran el recordatorio y sus tareas; si se cancela, no cambia nada. |
| Pulsar Guardar varias veces | Se guarda un solo recordatorio. |
| Salir con cambios sin guardar | Pide confirmación, como los formularios de la Entrega 2. |
| Cerrar la aplicación y volver a abrirla | El recordatorio y el estado de sus tareas siguen ahí. |
| Iniciar sesión con otro usuario en el mismo teléfono | No ve los recordatorios del anterior. |

### Recordatorios pendientes — `/reservas`

Mis reservas indica qué reservas tienen recordatorio, por ejemplo con un icono. Si algún recordatorio ya ha llegado a su fecha de aviso y tiene tareas sin hacer, se muestra un aviso al principio de la lista, como «Tienes 1 recordatorio pendiente», que lleva a ese recordatorio.

| Situación | Comportamiento esperado |
| --- | --- |
| Ningún recordatorio ha llegado a su aviso | No aparece el aviso. |
| Un recordatorio ha llegado a su aviso y le quedan tareas | Aparece el aviso con el número de recordatorios pendientes. |
| Se marcan todas sus tareas como hechas | Deja de contar como pendiente. |
| Una reserva con recordatorio ya no está en el servidor | El recordatorio no se muestra. No es un error. |

Los avisos se muestran dentro de la aplicación; las notificaciones del sistema son una [ampliación](../ampliaciones/).

## Preferencias

| Preferencia | Situación | Comportamiento esperado |
| --- | --- | --- |
| Último filtro ([Recordar el último filtro](../../../persistencia/preferencias/ultimo-filtro/)) | Buscar en el catálogo, cerrar la aplicación y volver a abrir el catálogo | Se aplica la última búsqueda o filtro. |
| | Abrir el catálogo con un filtro en la dirección | Manda la dirección, no la preferencia. |
| Tema ([Recordar el tema](../../../persistencia/preferencias/tema/)) | Elegir Oscuro en Perfil | Toda la aplicación cambia al instante. |
| | Cerrar la aplicación y volver a abrirla | Se abre directamente en oscuro, sin mostrar antes el tema claro. |
| | Elegir Sistema | La aplicación sigue el modo del dispositivo. |

El catálogo debe tener, al menos, una búsqueda por nombre. Si en la Entrega 2 añadiste filtros u orden como ampliación, también se recuerdan. No guardes en preferencias identificadores de sesión ni datos personales.

## Sesión recordada

Guarda en el almacenamiento seguro el identificador del usuario que inicia sesión ([Recordar la sesión](../../../persistencia/datos-sensibles/recordar-la-sesion/)). Al arrancar, la aplicación comprueba en el servidor que el usuario sigue existiendo. Mientras tanto, muestra una pantalla de carga y el router no decide todavía adónde ir ([Una pantalla de carga al arrancar](../../../persistencia/datos-sensibles/pantalla-de-carga/)).

| Situación | Comportamiento esperado |
| --- | --- |
| Iniciar sesión, cerrar la aplicación y volver a abrirla | Pantalla de carga y después el catálogo, con la sesión iniciada. |
| Abrir directamente una ruta protegida con sesión guardada | Pantalla de carga y después esa ruta, sin pasar por Acceso. |
| Abrir una ruta protegida sin sesión guardada | Pantalla de carga y después Acceso, conservando el destino. |
| El usuario guardado ya no existe en el servidor | Se borra la sesión guardada y se pide el acceso. |
| El servidor no responde al arrancar | La aplicación sale de la pantalla de carga sin sesión, pero no borra la sesión guardada: al volver a abrirla con el servidor en marcha, se restaura. |
| Cerrar sesión y volver a abrir la aplicación | Se pide el acceso. |

### Recordar mi correo — `/acceso`

La pantalla de acceso tiene la casilla **Recordar mi correo**. El correo es un dato personal, así que se guarda en el almacenamiento seguro, no en preferencias ([Guardar en el almacenamiento seguro](../../../persistencia/datos-sensibles/almacenamiento-seguro/)).

| Situación | Comportamiento esperado |
| --- | --- |
| Iniciar sesión con la casilla marcada | Al volver a Acceso, aunque se haya cerrado la aplicación, el correo aparece escrito y la casilla marcada. |
| Iniciar sesión con la casilla desmarcada | Se borra el correo guardado; la próxima vez el campo aparece vacío. |
| Cerrar sesión | Se borra la sesión, pero no el correo recordado. |
| Llegar a Acceso desde Registro | Prevalecen el nombre y el correo que precarga el Registro, como en la Entrega 2. |

Continúa con [Datos remotos](../datos-remotos/).
