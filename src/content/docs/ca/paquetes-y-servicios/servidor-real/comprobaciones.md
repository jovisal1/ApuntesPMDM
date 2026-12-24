---
title: "Errors habituals i comprovacions"
sidebar:
  order: 10
---

Amb un servidor real, moltes fallades no estan en el codi de l’aplicació, sinó en els permisos o en la configuració del projecte. Esta pàgina reunix les més freqüents i una comprovació completa.

## D’un símptoma a la seua causa

| Què veus | Causa probable |
| --- | --- |
| Llista buida, sense error, encara que la taula té files | Falta la política de `select`, o la seua condició no es complix per a eixe compte. |
| `42501 permission denied for table …` | Falta el `grant` per a eixe rol, o estàs escrivint una columna sense permís. |
| `42501 new row violates row-level security policy` | La fila no complix el `with check` de la política. |
| L’actualització no falla, però no canvia res | La política d’`update` no arriba a eixa fila. Comprova les files tornades. |
| `PGRST205`: no troba la taula | El nom està mal escrit o la taula no s’ha creat en este projecte. |
| «No se ha podido completar» en crear un compte | El disparador ha fallat o el correu no és vàlid. Mira **Logs → Auth**. |
| «Confirma tu correo antes de entrar.» | **Confirm email** continua activat. |
| El panell no deixa esborrar un compte | Té fitxers en Storage. Esborra’ls abans des de **Storage**. |
| Google mostra `redirect_uri_mismatch` | L’adreça d’**Authorized redirect URIs** no és exactament la Callback URL del teu projecte. Els canvis poden tardar entre cinc minuts i unes hores a aplicar-se. |
| Google mostra `admin_policy_enforced` | L’administrador d’eixe compte, per exemple el del centre, no permet aplicacions externes. Usa’n un de personal. |
| Després d’entrar en Google, el navegador es queda en una web | Falta `objetosperdidos://acceso` en les **Redirect URLs** o l’`intent-filter` del manifest. |
| En tornar del navegador s’obri el tauler i no el formulari (o un error de ruta, si la teua aplicació no té la ruta `/`) | Falta `flutter_deeplinking_enabled` en `false`. |
| Tot falla amb `Failed host lookup` | L’URL està mal copiada, no hi ha Internet o el projecte està pausat. |
| `MissingPluginException` | Falta aturar l’aplicació i tornar a executar `flutter run` després d’instal·lar un paquet. |

## Errors habituals

- **Usar la clau secreta perquè «així funciona».** Funciona perquè se salta tots els permisos, també per a qui la trobe en l’APK. Si t’ha passat, esborra-la en **Settings → API Keys** i crea’n una altra.
- **Escriure `using (true)` per a llevar-se un error de damunt.** En un `update` o un `delete` permetria que qualsevol compte canviara les dades de tots.
- **Provar només des del panell.** SQL Editor i Table Editor treballen com a administrador i no passen per les polítiques. Prova sempre des de l’aplicació i amb dos comptes.
- **Confiar en un identificador enviat per l’aplicació.** L’autor ix d’`auth.uid()`, no d’un camp.
- **Canviar les taules en el panell i no guardar-ho.** Si no està en `servidor/*.sql`, ningú podrà recrear la teua base de dades.
- **Cridar `Supabase.instance` des d’una pantalla.** El client es passa als servicis en `main`. Cap fitxer de `ui/` ni de `domain/` importa `supabase_flutter`.
- **Oblidar el permís `INTERNET` en la versió publicada.** Afig-lo en `android/app/src/main/AndroidManifest.xml`, com en [Preparar el servidor](../../../persistencia/datos-remotos/servidor/#permisos-de-xarxa-en-android).

## Comprovació completa

Fes-la amb dos comptes, Ana i Pau, i si pot ser amb dos dispositius.

| Acció | Resultat esperat |
| --- | --- |
| Instal·lar l’aplicació i obrir-la sense sessió | Es veu el tauler. |
| Prémer **He encontrado algo** i entrar com a Ana | Després d’entrar s’obri el formulari. |
| Publicar un objecte | Apareix el primer, amb el seu nom. |
| Obrir el tauler en un altre dispositiu | Es veu el mateix objecte. |
| Marcar-lo com a tornat | Els dos dispositius ho mostren en recarregar. |
| Posar una foto, tancar l’aplicació i obrir-la | Continuen la sessió i la foto. |
| Tancar la sessió i entrar amb Google | Torna a l’aplicació amb la sessió iniciada. |
| Repetir les proves que se salten la interfície d’[Escriure amb permisos](../escribir-con-permisos/#provar) | El servidor les rebutja. |
| Buscar `supabase` en `lib/ui` i `lib/domain` | Cap resultat. |
| `flutter analyze` | Sense errors. |

Torna ara a les preguntes de [Busca els límits](../pantallas/#activitat-busca-els-límits). Què ha canviat en cada resposta?

## Per a practicar

1. **Comentaris.** Crea una taula `comentarios` relacionada amb `objetos` i amb `perfiles`, per a poder escriure «Crec que és meu» en un objecte. Decidix i justifica qui pot llegir-los, escriure’ls i esborrar-los.
2. **Una imatge de l’objecte.** Permet adjuntar una foto en publicar. Necessitaràs un altre bucket, una columna amb la ruta i decidir què ocorre si la foto es puja, però la inserció falla.

Ara aplica tot açò en l’[Entrega 4 del projecte integrador](../../../proyecto-integrador/entrega-4/).
