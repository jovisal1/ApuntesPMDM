---
title: "Dades remotes"
description: "Espais, usuaris i reserves en un servidor local amb json-server en la tercera entrega."
sidebar:
  order: 3
---

Les dades principals de l’aplicació deixen d’estar en memòria i passen a un servidor: els **espais**, els **usuaris** i les **reserves**. Així, un usuari registrat o una reserva confirmada es conserven encara que es tanque l’aplicació, i els veurien igual altres dispositius connectats al mateix servidor.

El servidor serà local: un fitxer `db.json` servit amb **json-server** en el teu ordinador. Les pantalles no canvien: cada repositori manté el seu contracte i només canvia la seua implementació. Tot el que cal per a este apartat s’explica en [Dades remotes](../../../persistencia/datos-remotos/) dels apunts.

## El servidor

- Crea una carpeta `servidor/` en el repositori amb un `db.json` que continga tres col·leccions a partir de les teues dades fictícies:
  - `espacios`, amb les dades que mostren el catàleg i el detall i els seus **servicis disponibles** niats;
  - `usuarios`, amb l’identificador, el nom i el correu en minúscules (mai contrasenyes);
  - `reservas`, amb l’identificador de l’usuari i de l’espai, les dades de la reserva i els seus **servicis contractats** niats, cada un amb el nom i el preu del moment de reservar.
- Servix-lo amb json-server (necessites Node.js):

  ```bash
  npx json-server servidor/db.json
  ```

- Els comentaris i la disponibilitat poden continuar en memòria. Servir-los també des del servidor és una [ampliació](../ampliaciones/).
- Explica en el README com arrancar el servidor i què conté cada col·lecció ([Preparar el servidor](../../../persistencia/datos-remotos/servidor/)).

json-server guarda en `db.json` els canvis que rep. Conserva una còpia del fitxer original per a poder tornar a les dades d’exemple.

## Peticions

Les rutes exactes poden variar; documenta en el README les que uses.

| Operació | Petició | Resultat esperat |
| --- | --- | --- |
| Catàleg | `GET /espacios` | La llista d’espais amb els seus servicis disponibles. |
| Detall | `GET /espacios/:id` | Eixe espai, o `404` si no existix ([Un element que pot no existir](../../../persistencia/datos-remotos/consultar/#un-element-que-pot-no-existir)). |
| Accés | `GET /usuarios?correo=…` | Una llista amb l’usuari d’eixe correu, o buida. L’aplicació compara a més el nom. |
| Restaurar la sessió | `GET /usuarios/:id` | L’usuari, o `404` si ja no existix. |
| Registre | `GET /usuarios?correo=…` i, si no existix, `POST /usuarios` | L’usuari creat, amb l’identificador que assigna el servidor. |
| Les meues reserves | `GET /reservas?usuarioId=…` | Només les reserves d’eixe usuari. |
| Detall d’una reserva | `GET /reservas/:id` | La reserva, o `404`. Si no existix o pertany a un altre usuari, l’aplicació mostra «Reserva no disponible», com en l’Entrega 2. |
| Confirmar una reserva | `POST /reservas` | La reserva creada, amb els seus servicis contractats. |

- **El correu únic el comprova l’aplicació** ([Comprovar abans de crear](../../../persistencia/datos-remotos/enviar/#comprovar-abans-de-crear)). json-server no té restriccions `UNIQUE`: abans de crear un usuari, busca si ja n’existix un amb eixe correu en minúscules i, si existix, mostra l’error en el formulari.
- **La reserva i els seus servicis viatgen en una sola petició** ([Un element amb les seues dades relacionades](../../../persistencia/datos-remotos/enviar/#un-element-amb-les-seues-dades-relacionades)). En enviar-los junts en el cos del `POST`, el servidor guarda la reserva sencera o no guarda res; no pot quedar una reserva sense els seus extres.
- **L’autor de la reserva és sempre l’usuari de la sessió.** El ViewModel no el pren de cap camp del formulari.

## Adreça del servidor

L’adreça base està en **un únic lloc** del codi, per exemple una constant compartida pels servicis remots. El README indica quina usar en cada cas:

| On s’executa l’aplicació | Adreça base (amb el port per defecte) |
| --- | --- |
| Emulador d’Android Studio | `http://10.0.2.2:3000` |
| Genymotion | `http://10.0.3.2:3000` |
| Dispositiu físic en la mateixa xarxa | `http://<IP del teu ordinador>:3000` |

El servidor usa `http`, no `https`. El paquet `http` funciona així sense canvis; si alguna part de la teua aplicació usa la xarxa nativa d’Android (per exemple, un `WebView`), permet `http` només en el manifest de depuració ([Permisos de xarxa en Android](../../../persistencia/datos-remotos/servidor/#permisos-de-xarxa-en-android)).

## Servicis, DTO i repositoris

- Els **servicis remots** (espais, usuaris i reserves) fan les peticions amb el paquet `http`. Són les úniques classes que coneixen l’adreça del servidor.
- Els **DTO** tenen un constructor `fromJson` que comprova els camps que necessites ([Consultar dades](../../../persistencia/datos-remotos/consultar/)) i, els que s’envien, un mètode `toJson` ([Enviar dades](../../../persistencia/datos-remotos/enviar/)).
- Els **repositoris remots** ([Mostrar i publicar valoracions](../../../persistencia/datos-remotos/valoraciones/)) convertixen els DTO en els models de domini que ja uses (`Espacio`, `Usuario`, `Reserva`, `ServicioContratado`…) i complixen els seus contractes.
- Per a mostrar una reserva, el repositori de reserves obté el seu espai a través del repositori d’espais, igual que en l’Entrega 1 resolia les relacions.
- Les pantalles i els ViewModels no importen `http` ni coneixen l’adreça del servidor.

## Errors de xarxa

Cada petició té un temps límit de 10 segons, posat en els servicis ([Consultar dades](../../../persistencia/datos-remotos/consultar/#què-pot-fallar)). Qualsevol error es convertix en un estat d’error comprensible; el detall tècnic només apareix en la consola.

| Situació | Comportament esperat |
| --- | --- |
| Servidor parat en obrir una pantalla | Estat d’error amb **Reintentar**. En arrancar el servidor i polsar **Reintentar**, apareixen les dades. |
| Servidor parat en confirmar una reserva | La revisió mostra un missatge d’error i conserva les dades per a tornar a intentar-ho. No es crea cap reserva. |
| Servidor parat en registrar-se o en entrar | El formulari mostra un missatge d’error i conserva els valors. |
| El servidor tarda més de 10 segons | Estat d’error, sense esperar indefinidament. |
| Resposta diferent de `200` o `201`, excepte els `404` previstos | Estat d’error. |
| `404` en demanar un espai | El detall mostra «Espai no trobat», com en l’Entrega 2. |
| JSON amb un camp obligatori absent o d’un altre tipus | Estat d’error; l’aplicació no es tanca. |
| Adreça base equivocada | Estat d’error. En corregir-la en el seu únic lloc, tot funciona. |

Continua amb [Estats de càrrega](../estados-de-carga/).
