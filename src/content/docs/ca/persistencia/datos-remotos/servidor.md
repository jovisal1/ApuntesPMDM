---
title: "Preparar el servidor"
sidebar:
  order: 2
---

Abans de tocar l’aplicació, posarem en marxa el servidor i comprovarem des del navegador que respon. Així, si alguna cosa falla després, sabrem que el problema està en l’aplicació i no en el servidor.

## Instal·lar i arrancar json-server

json-server funciona amb **Node.js**. Comprova que el tens instal·lat amb `node --version`; si no, instal·la la versió LTS des de [nodejs.org](https://nodejs.org/).

Crea en l’arrel del projecte `memelab` una carpeta `servidor/` amb este fitxer:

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

- Cada clau de l’objecte principal (`publicaciones`) és una **col·lecció**: json-server crea una adreça amb el seu nom.
- Els identificadors són text (`"p1"`, `"p2"`). json-server també genera identificadors de text per als elements nous.
- Cada publicació guarda l’adreça de la imatge i els dos textos ja escrits. Així el mur no depén de les plantilles de cada telèfon: es dibuixa només amb el que arriba del servidor.

Des de la carpeta del projecte, arranca el servidor:

```bash
npx json-server servidor/db.json
```

`npx` descarrega json-server la primera vegada i l’executa. El terminal mostra l’adreça en què escolta, `http://localhost:3000`, i es queda ocupat mentre el servidor està en marxa. Per a aturar-lo, prem <kbd>Ctrl</kbd>+<kbd>C</kbd>.

:::caution[json-server modifica el fitxer]
Cada mem que publiques des de l’aplicació s’escriu en `db.json`. Guarda una còpia del fitxer original (per exemple, `db.inicial.json`) per a poder tornar a les dades d’exemple.
:::

## Provar les adreces

Obri estes adreces en el navegador de l’ordinador:

| Adreça | Resultat esperat |
| --- | --- |
| `http://localhost:3000/publicaciones` | Les dos publicacions. |
| `http://localhost:3000/publicaciones?autor=pau` | Només la de Pau. Així es **filtra** en json-server: `?camp=valor`. |
| `http://localhost:3000/publicaciones?autor=lucia` | Una llista buida, `[]`. No és un error: la petició ha anat bé i no hi ha dades. |
| `http://localhost:3000/publicaciones/p1` | Només la publicació `p1`. |
| `http://localhost:3000/publicaciones/p99` | Un error `Not Found`, amb el codi `404`. |

Les peticions `POST` no es poden fer escrivint una adreça. Les provarem des de l’aplicació.

## Connectar l’emulador amb l’ordinador

Per a l’aplicació, `localhost` és **el mateix dispositiu**, no el teu ordinador. L’emulador d’Android té una adreça especial que porta a l’ordinador en què s’executa:

| On s’executa l’aplicació | Adreça del servidor |
| --- | --- |
| Emulador d’Android Studio | `http://10.0.2.2:3000` |
| Genymotion | `http://10.0.3.2:3000` |
| Dispositiu físic en la mateixa xarxa wifi | `http://<IP del teu ordinador>:3000`, per exemple `http://192.168.1.35:3000` |

Per a conéixer la IP de l’ordinador, usa `ipconfig` en Windows, `ip addr` en Linux o `ipconfig getifaddr en0` en macOS, i busca l’adreça de la xarxa wifi o de cable. Pots comprovar-la obrint `http://<IP>:3000/publicaciones` en el navegador del telèfon. Si el telèfon no hi arriba, revisa que els dos estiguen en la mateixa xarxa i que el tallafoc de l’ordinador permeta el port 3000.

:::tip[Un mur per a tota la classe]
Si tots els telèfons apunten a la IP del mateix ordinador, per exemple el del professor, tota la classe compartirà un únic mur.
:::

Guardarem l’adreça en un únic lloc, per a canviar-la sense buscar-la per tot el codi:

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

## Permisos de xarxa en Android

Per a usar la xarxa, una aplicació Android necessita el permís **`INTERNET`**. Flutter ja l’inclou en el manifest de depuració (`android/app/src/debug/AndroidManifest.xml`), perquè el necessita per a depurar, així que en desenvolupament no has de fer res. Per a la versió publicada caldria afegir-lo també en `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

### Permetre `http` en desenvolupament

json-server usa `http`, sense xifrar. Des d’Android 9, la xarxa nativa d’Android bloqueja eixe trànsit per defecte. El paquet `http` de Dart no passa per ella, així que les peticions d’este apartat funcionen sense més canvis. Sí que el bloquejarien, per exemple, un `WebView` o un connector que use la xarxa d’Android. Si ho necessites, permet-ho **només en desenvolupament**, en el manifest de depuració:

`android/app/src/debug/AndroidManifest.xml` (afig l’etiqueta `<application>`)

```xml
<application android:usesCleartextTraffic="true"/>
```

Així la versió publicada continua exigint `https`, que és el que usaria un servidor real. Després de canviar un manifest, atura l’aplicació i torna a executar-la amb `flutter run`.

## Instal·lar el paquet `http`

```bash
flutter pub add http
```

Després d’instal·lar-lo, atura l’aplicació i torna a executar-la amb `flutter run`, per a assegurar-te que carrega el paquet nou.

Continua amb [Consultar dades](../consultar/).
