---
title: "Un servidor real"
description: "Base de datos, cuentas de usuario, permisos y archivos con Supabase en la aplicación Objetos perdidos."
sidebar:
  label: "Introducción"
  order: 1
---

En [Datos remotos](../../persistencia/datos-remotos/) usamos json-server, un servidor de pruebas que se ejecuta en tu ordenador. Es perfecto para aprender a hacer peticiones, pero no sirve para una aplicación de verdad: solo funciona con tu ordenador encendido, no sabe quién hace cada petición y cualquiera puede leerlo y borrarlo todo.

En este apartado usaremos **Supabase**, un servicio en la nube que nos da un servidor con todo eso resuelto. A cambio, aparece una tarea nueva: decidir **quién puede hacer qué**.

## La aplicación: Objetos perdidos

Construiremos **Objetos perdidos**, el tablón del instituto. Cualquiera puede ver qué se ha encontrado, sin cuenta. Quien encuentra algo entra con su cuenta y lo publica. Cuando aparece el dueño, quien lo publicó lo marca como devuelto.

Es un proyecto nuevo. Su versión de partida guarda los datos en memoria y, paso a paso, los llevaremos a Supabase.

## Qué ofrece Supabase

| Pieza | Para qué sirve | En Objetos perdidos |
| --- | --- | --- |
| **Base de datos** PostgreSQL | Tablas relacionadas, con SQL | Los objetos y los perfiles |
| **API de datos** | Leer y escribir las tablas por HTTPS | Lo que usa la aplicación |
| **Auth** | Cuentas, contraseñas y sesiones | Entrar y crear una cuenta, también con Google |
| **Storage** | Guardar archivos | Las fotos de perfil |

![Arquitectura con Supabase: en el teléfono, la pantalla usa el ViewModel, este el repositorio y este el servicio. El servicio envía por HTTPS la clave pública y el token de la sesión a tres piezas de Supabase: Auth, la API de datos y Storage. La API de datos y Storage pasan por los permisos antes de llegar a la base de datos y a los archivos.](../../../../assets/paquetes-y-servicios/arquitectura-es.svg)

La aplicación habla **directamente** con la base de datos a través de la API: no hay en medio un programa nuestro que revise las peticiones. Por eso los permisos se escriben en la propia base de datos, y son la parte más importante del apartado.

## Qué cambia respecto a json-server

| | json-server | Supabase |
| --- | --- | --- |
| Dónde está | En tu ordenador | En la nube, siempre con la misma dirección |
| Datos | Un archivo JSON sin reglas | Tablas con tipos y restricciones |
| Quién hace la petición | No lo sabe | Lo sabe por el token de la sesión |
| Qué se permite | Todo | Lo que digan los permisos |
| En la aplicación | Paquete `http` y direcciones | Paquete `supabase_flutter` y métodos |

Los contratos de los repositorios, los ViewModels y las pantallas seguirán igual, salvo al añadir la foto de perfil y el acceso social, que son funciones nuevas.

## Cómo vamos a trabajar

1. **[El proyecto Objetos perdidos](./proyecto/).** Dominio, datos en memoria y sesión de la versión de partida.
2. **[Pantallas y rutas](./pantallas/).** La interfaz completa, para no volver a preocuparnos de ella.
3. **[Preparar Supabase](./preparar-supabase/).** Crear el proyecto en la nube y conectar la aplicación.
4. **[Leer una tabla](./leer-una-tabla/).** Crear `objetos` con SQL, dar permiso de lectura y mostrarla.
5. **[Cuentas y sesión](./cuentas-y-sesion/).** Registro y acceso con contraseña, perfiles y sesión recordada.
6. **[Escribir con permisos](./escribir-con-permisos/).** Publicar y marcar como devuelto, cada cuenta solo lo suyo.
7. **[La foto de perfil](./foto-de-perfil/).** Elegir una imagen y guardarla en Storage.
8. **[Acceso social](./acceso-social/).** Entrar con una cuenta de Google, sin contraseña nueva.
9. **[Errores habituales y comprobaciones](./comprobaciones/).** Lo que suele fallar y cómo probarlo.

Casi todas las páginas terminan con una **actividad** breve. No necesitas haberla hecho para continuar con la siguiente.

Empieza por [El proyecto Objetos perdidos](./proyecto/).
