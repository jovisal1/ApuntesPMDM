---
title: "Errors habituals i comprovacions"
sidebar:
  order: 9
---

## Errors habituals

- **Crear el `Future` dins de `build`.** `FutureBuilder(future: repository.obtenerTalleres(), …)` repetix la petició en cada reconstrucció, per exemple en obrir el teclat. Crea el `Future` una vegada, en l’estat o en el ViewModel.
- **Usar `context` després d’un `await` sense comprovar `mounted`.** Si l’usuari ha eixit de la pantalla mentre s’esperava, la navegació o el `SnackBar` fallaran.
- **Oblidar l’estat d’error.** Sense `try` / `catch`, un error deixa la pantalla carregant per sempre.
- **Buidar la llista en recarregar.** Si `recargar()` passa per `cargando`, el contingut desapareix i torna a aparéixer. Conserva les dades i deixa que l’indicador de recàrrega informe de l’espera.
- **Permetre polsar dos vegades.** Si el botó continua actiu mentre s’envia, es poden crear dos registres iguals.

## Provar

Fes **hot restart** i comprova:

| Situació | Resultat esperat |
| --- | --- |
| Obrir **Talleres con go_router** | Es veu l’esquelet durant quasi un segon i després la llista. |
| Buscar `zzz` | Esquelet i després «No hay talleres para esta búsqueda». |
| Lliscar la llista cap avall | Apareix l’indicador de recàrrega; la llista no desapareix. |
| Polsar un botó temporal que cride `context.go('/talleres/999')` | Un indicador i després «No existe el taller 999». |
| Obrir un taller des de la llista | Un indicador i després el títol del taller. |
| Obrir el formulari d’inscripció | Una barra de progrés davall del desplegable i després les opcions. |
| Polsar **Login** amb dades correctes | El botó es desactiva i mostra un indicador fins que s’obri la fitxa. |
| Afegir un `debugPrint('Buscando usuario')` en `buscarUsuario` del repositori i polsar **Login** diverses vegades seguides | En la consola apareix una sola vegada. Lleva després el `debugPrint`. |
| Canviar temporalment `espera` del servici a 15 segons i obrir **Talleres con go_router** | Passats 10 segons, el llistat mostra l’error amb **Reintentar** (el límit només està en eixe ViewModel). Torna després el valor a 800 ms. |

Continua amb [Preferències](../../preferencias/).

