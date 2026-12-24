---
title: "Imagen de perfil"
description: "Selección, subida y permisos de la foto de perfil en la cuarta entrega."
sidebar:
  order: 4
---

Perfil muestra la foto del usuario y permite cambiarla. Se explica en [La foto de perfil](../../../paquetes-y-servicios/servidor-real/foto-de-perfil/).

## Almacenamiento

- Un bucket público `avatares`, con un límite de 2 MB que solo admite JPEG y PNG.
- Cada foto está en una carpeta con el identificador de su cuenta y un nombre distinto cada vez.
- Las políticas permiten a cada cuenta subir, consultar y borrar solo en su carpeta.
- `perfiles.foto_ruta` guarda la ruta dentro del bucket, no la dirección completa.
- El bucket y sus políticas están en un archivo SQL de `servidor/`.

## Perfil — `/perfil`

| Situación | Comportamiento esperado |
| --- | --- |
| El usuario no tiene foto | Se muestra la inicial de su nombre o un icono. |
| Pulsar **Cambiar la foto** | Se abre el selector de imágenes del sistema, sin pedir permisos. |
| Cancelar la selección | No cambia nada ni aparece ningún aviso. |
| Elegir una imagen | Se reduce antes de subirla (512 píxeles de lado como máximo). El botón se desactiva y muestra que está trabajando. |
| La subida termina | La foto cambia sin salir de la pantalla y aparece un aviso. |
| La subida falla o no hay conexión | Aviso de error, y se conserva la foto anterior. |
| Cambiar la foto varias veces | En la carpeta de la cuenta queda un solo archivo. |
| La foto no se puede descargar | Se muestra la inicial o el icono; la pantalla no falla. |
| Cerrar la aplicación y volver a abrirla | La foto sigue ahí. |
| Salir de Perfil mientras se sube | No hay errores en la consola por usar una pantalla cerrada. |

## Prueba de permisos

Cambia temporalmente la carpeta de destino por la de otra cuenta e intenta subir una foto. El servidor debe rechazarla. Anota el resultado en el README junto a las demás [pruebas de permisos](../base-de-datos/#pruebas-de-permisos).

Usa en la entrega dibujos o imágenes sin personas: el bucket es público.

Continúa con [Posibles ampliaciones](../ampliaciones/).
