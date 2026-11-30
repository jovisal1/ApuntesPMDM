---
title: "Preparar el servidor"
sidebar:
  order: 2
---

Abans de tocar l’aplicació, posarem en marxa el servidor i comprovarem des del navegador que respon. Així, si alguna cosa falla després, sabrem que el problema està en l’aplicació i no en el servidor.

## Instal·lar i arrancar json-server

json-server funciona amb **Node.js**. Comprova que el tens instal·lat amb `node --version`; si no, instal·la la versió LTS des de [nodejs.org](https://nodejs.org/).

Crea en l’arrel del projecte `catalogo_widgets` una carpeta `servidor/` amb este fitxer:

`servidor/db.json`

```json
{
  "valoraciones": [
    {
      "id": "v1",
      "tallerId": "20",
      "autor": "Ana",
      "puntuacion": 5,
      "comentario": "Muy práctico: salí con dos cuencos hechos.",
      "fecha": "2026-11-20T18:30:00.000"
    },
    {
      "id": "v2",
      "tallerId": "20",
      "autor": "Pau",
      "puntuacion": 4,
      "comentario": "Bien explicado, aunque el grupo era grande.",
      "fecha": "2026-11-22T10:15:00.000"
    },
    {
      "id": "v3",
      "tallerId": "10",
      "autor": "Pau",
      "puntuacion": 3,
      "comentario": "Me faltó tiempo para practicar con la cámara.",
      "fecha": "2026-11-25T17:00:00.000"
    }
  ]
}
```

- Cada clau de l’objecte principal (`valoraciones`) és una **col·lecció**: json-server crea una adreça amb el seu nom.
- Els identificadors són text, igual que els dels tallers (`'10'`, `'20'`, `'30'`). json-server també genera identificadors de text per als elements nous.
- `tallerId` relaciona cada valoració amb el seu taller. El taller Huerto urbano (`'30'`) no té valoracions: ens servirà per a veure l’estat buit.

Des de la carpeta del projecte, arranca el servidor:

```bash
npx json-server servidor/db.json
```

`npx` descarrega json-server la primera vegada i l’executa. El terminal mostra l’adreça en què escolta, `http://localhost:3000`, i es queda ocupat mentre el servidor està en marxa. Per a parar-lo, polsa <kbd>Ctrl</kbd>+<kbd>C</kbd>.

:::caution[json-server modifica el fitxer]
Cada valoració que publiques des de l’aplicació s’escriu en `db.json`. Guarda una còpia del fitxer original (per exemple, `db.inicial.json`) per a poder tornar a les dades d’exemple.
:::

## Provar les adreces

Obri estes adreces en el navegador de l’ordinador:

| Adreça | Resultat esperat |
| --- | --- |
| `http://localhost:3000/valoraciones` | Les tres valoracions. |
| `http://localhost:3000/valoraciones?tallerId=20` | Només les dos de Cerámica. Així es **filtra** en json-server: `?camp=valor`. |
| `http://localhost:3000/valoraciones?tallerId=30` | Una llista buida, `[]`. No és un error: la petició ha anat bé i no hi ha dades. |
| `http://localhost:3000/valoraciones/v1` | Només la valoració `v1`. |
| `http://localhost:3000/valoraciones/v99` | Un error `Not Found`, amb el codi `404`. |

Les peticions `POST` no es poden fer escrivint una adreça. Les provarem des de l’aplicació.

## Connectar l’emulador amb l’ordinador

Per a l’aplicació, `localhost` és **el mateix dispositiu**, no el teu ordinador. L’emulador d’Android té una adreça especial que porta a l’ordinador en què s’executa:

| On s’executa l’aplicació | Adreça del servidor |
| --- | --- |
| Emulador d’Android Studio | `http://10.0.2.2:3000` |
| Genymotion | `http://10.0.3.2:3000` |
| Dispositiu físic en la mateixa xarxa wifi | `http://<IP del teu ordinador>:3000`, per exemple `http://192.168.1.35:3000` |

Per a conéixer la IP de l’ordinador, usa `ipconfig` en Windows, `ip addr` en Linux o `ipconfig getifaddr en0` en macOS, i busca l’adreça de la xarxa wifi o de cable. Pots comprovar-la obrint `http://<IP>:3000/valoraciones` en el navegador del telèfon. Si el telèfon no hi arriba, revisa que els dos estiguen en la mateixa xarxa i que el tallafoc de l’ordinador permeta el port 3000.

Guardarem l’adreça en un únic lloc, per a canviar-la sense buscar-la per tot el codi:

`lib/data/services/api_config.dart`

```dart
/// Dirección base del servidor. Cámbiala según dónde ejecutes la aplicación:
/// emulador de Android Studio: http://10.0.2.2:3000
/// Genymotion: http://10.0.3.2:3000
/// dispositivo físico: http://<IP del ordenador>:3000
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

json-server usa `http`, sense xifrar. Des d’Android 9, la xarxa nativa d’Android bloqueja eixe trànsit per defecte. El paquet `http` de Dart no hi passa, així que les peticions d’este apartat funcionen sense més canvis. Sí que el bloquejarien, per exemple, un `WebView` o un plugin que use la xarxa d’Android. Si ho necessites, permet-ho **només en desenvolupament**, en el manifest de depuració:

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
