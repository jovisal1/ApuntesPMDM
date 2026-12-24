---
title: "Paquetes y servicios"
description: "Ampliar una aplicación Flutter con paquetes y servicios externos: cómo elegirlos y un servidor real con Supabase."
sidebar:
  label: "Introducción"
  order: 1
---

Una aplicación casi nunca lo hace todo sola. Para guardar datos en la nube, enseñar un mapa o cobrar una reserva se apoya en dos tipos de piezas:

- Un **paquete** es código que añades a tu proyecto con `flutter pub add`. Se ejecuta en el teléfono, dentro de tu aplicación.
- Un **servicio externo** es un programa que se ejecuta en otro ordenador, normalmente de una empresa, y al que tu aplicación hace peticiones.

A menudo van juntos: el paquete `supabase_flutter` es la forma cómoda de hablar con el servicio Supabase.

## Cómo elegir un paquete

En [pub.dev](https://pub.dev/) suele haber varios paquetes para lo mismo. Añadir uno significa confiar en el código de otra persona, así que antes de instalarlo revisa su ficha:

| Qué mirar | Por qué importa |
| --- | --- |
| **Plataformas** (Android, iOS, Web…) | Si no incluye la tuya, no funcionará. |
| **Editor verificado** y repositorio | Indica quién lo mantiene y dónde consultar los problemas conocidos. |
| **Fecha de la última versión** | Un paquete abandonado puede dejar de funcionar con las versiones nuevas de Flutter. |
| **Puntos y descargas** | Indican si lo usan otros proyectos y si supera las comprobaciones automáticas de pub.dev. |
| **Licencia** | Dice si puedes usarlo en tu aplicación y con qué condiciones. |
| Pestaña **Example** y apartado de instalación | Muestra si hay que cambiar archivos nativos o pedir permisos. |

Si dos paquetes sirven, elige el que resuelva solo lo que necesitas. Cada dependencia ocupa espacio y habrá que actualizarla.

## Cómo elegir un servicio

Un servicio añade otras preguntas: ¿cuánto cuesta y qué incluye el plan gratuito?, ¿qué datos de los usuarios recibe?, ¿qué pasa en la aplicación si deja de responder?, ¿qué claves necesita y cuáles son secretas?

La última es la más importante para quien programa la aplicación:

:::danger[Una clave secreta nunca va en la aplicación]
Cualquiera puede descargar un APK, abrirlo y leer los textos que contiene. Una clave que esté en el código, aunque sea en un archivo aparte, deja de ser secreta. En la aplicación solo van las claves que el servicio marca como **públicas**.
:::

## La arquitectura no cambia

Como en [Persistencia](../persistencia/), solo los **servicios** de la capa de datos conocen el paquete y el proveedor. Los repositorios convierten lo que reciben en modelos del dominio, y los ViewModels y las pantallas no saben de dónde vienen los datos. Si mañana cambias de proveedor, cambias esos archivos y nada más.

## Actividad: compara dos paquetes

Busca en pub.dev un paquete para elegir una imagen de la galería. Compara `image_picker` con otro que encuentres usando la tabla anterior y escribe en dos o tres frases cuál elegirías y por qué. Usaremos `image_picker` en [La foto de perfil](./servidor-real/foto-de-perfil/): comprueba entonces si tu análisis era acertado.

Empieza por [Un servidor real](./servidor-real/).
