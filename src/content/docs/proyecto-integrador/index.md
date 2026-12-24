---
title: "Proyecto Integrador"
description: "Proyecto de PMDM para aplicar los conocimientos de la asignatura mediante una aplicación de reserva de espacios."
sidebar:
  label: "Introducción"
  order: 1
---

En el proyecto integrador de PMDM desarrollarás una aplicación de reserva de espacios para reuniones, celebraciones, talleres y otras actividades. A lo largo del curso ampliarás la misma aplicación para aplicar los contenidos de la asignatura y relacionarlos entre sí.

La aplicación debe acompañar al usuario desde la búsqueda de un espacio hasta la consulta de sus reservas. Para elegir un local, necesita conocer su ubicación, aforo, equipamiento, condiciones de uso y precio. Durante el recorrido debe quedar claro qué espacio ha seleccionado, qué servicios ha elegido y cuál es el importe de su reserva.

## Cómo trabajaremos

Cada entrega parte del trabajo anterior e incorpora nuevas funcionalidades. Comenzarás con pantallas y datos locales; después añadirás formularios, validación y una navegación más completa. Organiza el código para poder ampliar la aplicación sin duplicar datos ni rehacer las pantallas en cada fase.

Separarás las responsabilidades de presentación, dominio y datos. También crearás componentes para los elementos visuales que se repitan, siguiendo el trabajo del catálogo de widgets. El objetivo es que puedas explicar cómo se relacionan los datos, qué hace cada parte del código y cómo responde la aplicación a las acciones del usuario.

Puedes elegir el nombre, la identidad visual y la distribución de las pantallas. Las imágenes y propuestas de diseño sirven de orientación. Tu solución debe respetar los requisitos de cada entrega y mantener una apariencia coherente en toda la aplicación.

## Entregas del proyecto

| Entrega | Trabajo principal |
| --- | --- |
| [Primera entrega](./entrega-1/) | Construir al menos siete pantallas conectadas, representar los datos con modelos y obtenerlos mediante DTO, un servicio local y repositorios. |
| [Segunda entrega](./entrega-2/) | Configurar rutas con `go_router` y desarrollar los formularios de acceso, registro y reserva, con validación, revisión y creación de reservas en memoria. |
| [Tercera entrega](./entrega-3/) | Obtener y guardar espacios, usuarios y reservas en una API con json-server; guardar en el dispositivo los recordatorios (SQLite), las preferencias y la sesión; y mostrar los estados de carga, vacío y error. |
| [Cuarta entrega](./entrega-4/) | Sustituir json-server por Supabase: tablas con permisos en el servidor, cuentas con contraseña o acceso social, sesión segura e imagen de perfil. |

Consulta el enunciado y los apartados de la entrega que estés desarrollando. Allí encontrarás los requisitos de las pantallas, los recorridos que deben funcionar y las ampliaciones opcionales.
