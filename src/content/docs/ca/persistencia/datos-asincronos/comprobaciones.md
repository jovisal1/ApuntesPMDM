---
title: "Errors habituals i comprovacions"
sidebar:
  order: 9
---

## Errors habituals

- **Crear el `Future` dins de `build`.** `FutureBuilder(future: repository.obtenerPlantillas(), …)` repetix la petició en cada reconstrucció, per exemple en obrir el teclat. Crea el `Future` una vegada, en l’estat o en el ViewModel.
- **Crear el ViewModel en el `builder` de la ruta.** Cada reconstrucció del router crea un altre ViewModel i repetix la càrrega. La pantalla el crea en `initState`.
- **Usar `context` després d’un `await` sense comprovar `mounted`.** Si l’usuari ha eixit de la pantalla mentre s’esperava, la navegació o el `SnackBar` fallaran.
- **Oblidar l’estat d’error.** Sense `try` / `catch`, una fallada deixa la pantalla carregant per sempre.
- **Buidar la llista en recarregar.** Si `recargar()` passa per `cargando`, el contingut desapareix i torna a aparéixer. Conserva les dades i deixa que l’indicador de recàrrega informe de l’espera.
- **Permetre prémer dos vegades.** Si el botó continua actiu mentre treballa, es repetix la mateixa petició.

## Provar

Fes **hot restart** i comprova:

| Situació | Resultat esperat |
| --- | --- |
| Obrir **Plantillas** | Es veu l’esquelet durant quasi un segon i després la llista. |
| Buscar `zzz` | Esquelet i després «Ninguna plantilla coincide con la búsqueda». |
| Lliscar la llista cap avall | Apareix l’indicador de recàrrega; la llista no desapareix. |
| Obrir una plantilla | Un indicador i després l’editor. |
| Prémer un botó temporal que cride `context.go('/plantillas/99')` | Un indicador i després «No existe la plantilla 99». |
| Prémer **Entrar** amb dades correctes | El botó es desactiva i mostra un indicador fins que s’obri Mis memes. |
| Afegir un `debugPrint('Buscando usuario')` en `buscarUsuario` del repositori i prémer **Entrar** diverses vegades seguides | En la consola apareix una sola vegada. Lleva després el `debugPrint`. |
| Canviar temporalment `espera` del servici a 15 segons i obrir **Plantillas** | Passats 10 segons, el llistat mostra l’error amb **Reintentar** (el límit només està en eixe ViewModel). Torna després el valor a 800 ms. |
| `flutter analyze` | Sense errors. |

Continua amb [Preferències](../../preferencias/).
