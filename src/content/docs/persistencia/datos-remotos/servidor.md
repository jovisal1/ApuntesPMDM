---
title: "Preparar el servidor"
sidebar:
  order: 2
---

Antes de tocar la aplicación, pondremos en marcha el servidor y comprobaremos desde el navegador que responde. Así, si algo falla después, sabremos que el problema está en la aplicación y no en el servidor.

## Instalar y arrancar json-server

json-server funciona con **Node.js**. Comprueba que lo tienes instalado con `node --version`; si no, instala la versión LTS desde [nodejs.org](https://nodejs.org/).

Crea en la raíz del proyecto `memelab` una carpeta `servidor/` con este archivo:

`servidor/db.json`

```json
{
  "publicaciones": [
    {
      "id": "p1",
      "autor": "ana",
      "imagenUrl": "https://i.imgflip.com/1bij.jpg",
      "textoSuperior": "UNO NO SIMPLEMENTE",
      "textoInferior": "ENTREGA SIN HACER FLUTTER ANALYZE",
      "fecha": "2026-11-20T18:30:00.000"
    },
    {
      "id": "p2",
      "autor": "pau",
      "imagenUrl": "https://i.imgflip.com/2fm6x.jpg",
      "textoSuperior": "YO ESPERANDO",
      "textoInferior": "A QUE TERMINE EL GRADLE",
      "fecha": "2026-11-22T10:15:00.000"
    }
  ]
}
```

- Cada clave del objeto principal (`publicaciones`) es una **colección**: json-server crea una dirección con su nombre.
- Los identificadores son texto (`"p1"`, `"p2"`). json-server también genera identificadores de texto para los elementos nuevos.
- Cada publicación guarda la dirección de la imagen y los dos textos ya escritos. Así el muro no depende de las plantillas de cada teléfono: se dibuja solo con lo que llega del servidor.

Desde la carpeta del proyecto, arranca el servidor:

```bash
npx json-server servidor/db.json
```

`npx` descarga json-server la primera vez y lo ejecuta. El terminal muestra la dirección en la que escucha, `http://localhost:3000`, y se queda ocupado mientras el servidor está en marcha. Para pararlo, pulsa <kbd>Ctrl</kbd>+<kbd>C</kbd>.

:::caution[json-server modifica el archivo]
Cada meme que publiques desde la aplicación se escribe en `db.json`. Guarda una copia del archivo original (por ejemplo, `db.inicial.json`) para poder volver a los datos de ejemplo.
:::

## Probar las direcciones

Abre estas direcciones en el navegador del ordenador:

| Dirección | Resultado esperado |
| --- | --- |
| `http://localhost:3000/publicaciones` | Las dos publicaciones. |
| `http://localhost:3000/publicaciones?autor=pau` | Solo la de Pau. Así se **filtra** en json-server: `?campo=valor`. |
| `http://localhost:3000/publicaciones?autor=lucia` | Una lista vacía, `[]`. No es un error: la petición ha ido bien y no hay datos. |
| `http://localhost:3000/publicaciones/p1` | Solo la publicación `p1`. |
| `http://localhost:3000/publicaciones/p99` | Un error `Not Found`, con el código `404`. |

Las peticiones `POST` no se pueden hacer escribiendo una dirección. Las probaremos desde la aplicación.

## Conectar el emulador con el ordenador

Para la aplicación, `localhost` es **el propio dispositivo**, no tu ordenador. El emulador de Android tiene una dirección especial que lleva al ordenador en el que se ejecuta:

| Dónde se ejecuta la aplicación | Dirección del servidor |
| --- | --- |
| Emulador de Android Studio | `http://10.0.2.2:3000` |
| Genymotion | `http://10.0.3.2:3000` |
| Dispositivo físico en la misma red wifi | `http://<IP de tu ordenador>:3000`, por ejemplo `http://192.168.1.35:3000` |

Para conocer la IP del ordenador, usa `ipconfig` en Windows, `ip addr` en Linux o `ipconfig getifaddr en0` en macOS, y busca la dirección de la red wifi o de cable. Puedes comprobarla abriendo `http://<IP>:3000/publicaciones` en el navegador del teléfono. Si el teléfono no llega, revisa que los dos estén en la misma red y que el cortafuegos del ordenador permita el puerto 3000.

:::tip[Un muro para toda la clase]
Si todos los teléfonos apuntan a la IP del mismo ordenador, por ejemplo el del profesor, toda la clase compartirá un único muro.
:::

Guardaremos la dirección en un único sitio, para cambiarla sin buscarla por todo el código:

`lib/data/services/api_config.dart`

```dart
// Dirección base del servidor. Cámbiala según dónde ejecutes la aplicación:
// emulador de Android Studio: http://10.0.2.2:3000
// Genymotion: http://10.0.3.2:3000
// dispositivo físico: http://IP_DEL_ORDENADOR:3000
const urlBaseApi = 'http://10.0.2.2:3000';

/// Tiempo máximo de espera de cada petición.
const tiempoLimiteApi = Duration(seconds: 10);
```

## Permisos de red en Android

Para usar la red, una aplicación Android necesita el permiso **`INTERNET`**. Flutter ya lo incluye en el manifiesto de depuración (`android/app/src/debug/AndroidManifest.xml`), porque lo necesita para depurar, así que en desarrollo no tienes que hacer nada. Para la versión publicada habría que añadirlo también en `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

### Permitir `http` en desarrollo

json-server usa `http`, sin cifrar. Desde Android 9, la red nativa de Android bloquea ese tráfico por defecto. El paquete `http` de Dart no pasa por ella, así que las peticiones de este apartado funcionan sin más cambios. Sí lo bloquearían, por ejemplo, un `WebView` o un plugin que use la red de Android. Si lo necesitas, permítelo **solo en desarrollo**, en el manifiesto de depuración:

`android/app/src/debug/AndroidManifest.xml` (añade la etiqueta `<application>`)

```xml
<application android:usesCleartextTraffic="true"/>
```

Así la versión publicada sigue exigiendo `https`, que es lo que usaría un servidor real. Después de cambiar un manifiesto, detén la aplicación y vuelve a ejecutarla con `flutter run`.

## Instalar el paquete `http`

```bash
flutter pub add http
```

Después de instalarlo, detén la aplicación y vuelve a ejecutarla con `flutter run`, para asegurarte de que carga el paquete nuevo.

Continúa con [Consultar datos](../consultar/).
