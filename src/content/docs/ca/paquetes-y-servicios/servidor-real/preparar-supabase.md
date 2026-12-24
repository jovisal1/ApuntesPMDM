---
title: "Preparar Supabase"
sidebar:
  order: 4
---

Crearem el servidor i hi connectarem l’aplicació. En acabar esta pàgina, l’aplicació es veurà igual que abans, però ja sabrà a quin projecte connectar-se.

## Crear el projecte en el núvol

1. Entra en [supabase.com](https://supabase.com/) i crea un compte.
2. Crea un projecte anomenat `objetos-perdidos`. Tria una regió europea: com més prop, menys tarda cada petició.
3. Genera la contrasenya de la base de dades i guarda-la en un gestor de contrasenyes. L’aplicació **no** la usarà mai.
4. Si el formulari oferix **Automatically expose new tables**, deixa-ho desactivat. Decidirem nosaltres quines taules veu l’aplicació.
5. Espera que el projecte acabe de crear-se.

:::caution[El pla gratuït es pausa]
El pla gratuït permet dos projectes actius i pausa els que passen una setmana sense usar-se. Les dades es conserven durant un any: entra en el panell i prem **Resume project**. Fes-ho amb temps abans d’una classe o d’una entrega.
:::

## Desactivar la confirmació del correu

Per defecte, qui crea un compte ha de prémer un enllaç que rep per correu. El servici de correu inclòs en Supabase és només per a proves: envia molt pocs missatges per hora i únicament als membres del projecte. Per a practicar, desactiva-la en **Authentication → Sign In / Providers → Email → Confirm email**.

Una aplicació publicada hauria de tindre la confirmació activada i un servici de correu propi. Sense ella, qualsevol pot registrar-se amb un correu que no és seu.

## Les dos claus

Prem **Connect** en la barra superior del panell. Necessites dos dades: l’**URL del projecte** i la **clau pública** (*publishable key*). En **Settings → API Keys** veuràs que n’hi ha una altra:

| Clau | Comença per | Què permet | On va |
| --- | --- | --- | --- |
| **Pública** | `sb_publishable_` | Només el que diguen els permisos | En l’aplicació |
| **Secreta** | `sb_secret_` | Tot, saltant-se els permisos per files | Només en un servidor propi |

La clau pública identifica el projecte, no una persona. És com l’adreça d’un edifici: saber-la permet arribar a la porta, no entrar en els pisos. La secreta és la clau mestra.

En tutorials antics veuràs les claus `anon` i `service_role`. Són les versions anteriors de la pública i la secreta.

## Connectar l’aplicació

```bash
flutter pub add supabase_flutter
```

Este paquet inclou codi natiu, així que després d’instal·lar-lo atura l’aplicació i torna a executar `flutter run`.

`lib/data/services/supabase_config.dart`

```dart
// Datos de conexión de tu proyecto: cópialos del diálogo Connect.
const urlSupabase = 'https://TU_PROYECTO.supabase.co';

/// Clave pública. La clave secreta (sb_secret_…) nunca va en la aplicación.
const clavePublicaSupabase = 'sb_publishable_TU_CLAVE';

/// Tiempo máximo de espera de cada petición.
const tiempoLimite = Duration(seconds: 10);
```

Substituïx els dos valors pels teus. Estan en un únic lloc, com l’adreça de json-server, i pots pujar-los al repositori perquè els dos són públics.

`lib/main.dart` (fragment; afig les importacions de `supabase_flutter` i `supabase_config.dart`)

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Supabase.initialize(
    url: urlSupabase,
    publishableKey: clavePublicaSupabase,
  );

  final memoria = MemoriaService();
  // ... el resto, como antes
}
```

- **`Supabase.initialize`** prepara el client i recupera la sessió que hi haguera guardada. S’espera abans de `runApp` perquè tota la resta en depén.
- **`Supabase.instance.client`** serà l’objecte amb què farem les peticions. L’usarem només en `main`, per a passar-lo als servicis.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Executar l’aplicació | Funciona igual que abans, amb les dades en memòria. |
| Mirar la consola | No hi ha errors de Supabase. |

Encara no hem fet cap petició, així que una URL mal copiada no fallarà fins a la pàgina següent.

Continua amb [Llegir una taula](../leer-una-tabla/).
