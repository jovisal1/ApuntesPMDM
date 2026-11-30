---
title: "De la memòria a l’emmagatzematge"
sidebar:
  label: "Introducció"
  order: 1
---

Abans de guardar res en disc o demanar-ho a un servidor, prepararem el codi per a **esperar**. Fins ara, `obtenerTalleres()` tornava la llista a l’instant perquè estava en memòria. Una base de dades o una API tarden a respondre, així que el repositori tornarà un **`Future`**: una promesa que la dada arribarà més tard.

En este pas encara no canviarem la font de dades. Simularem que tarda i adaptarem les capes que la consumixen. Després donarem a cada pantalla un aspecte per a cada moment de l’espera: mentre carrega, quan no hi ha dades i quan alguna cosa falla. Quan les dades vinguen d’una base de dades o d’un servidor, l’espera serà real i de vegades més llarga, i tot el que fem ací servirà igual.

Fitxers d’este pas:

```text
lib/
  domain/repositories/inscripciones_repository.dart      ← mètodes asíncrons
  data/services/inscripciones_local_service.dart         ← simula l’espera
  data/repositories/inscripciones_local_repository.dart  ← espera el servici
  ui/core/estado_carga.dart                              ← nou
  ui/core/ui/estado_vacio.dart                           ← nou
  ui/core/ui/estado_error.dart                           ← nou
  ui/core/ui/lista_esqueleto.dart                        ← nou
  ui/core/ruta_talleres.dart                             ← passa repositori i consulta
  ui/navegacion_avanzada/view_models/talleres_viewmodel.dart        ← càrrega, temps límit i recàrrega
  ui/navegacion_avanzada/view_models/detalle_taller_viewmodel.dart  ← càrrega
  ui/navegacion_avanzada/ui/talleres_pantalla.dart                  ← crea el seu ViewModel i mostra estats
  ui/navegacion_avanzada/ui/detalle_taller_pantalla.dart            ← ídem
  ui/inscripcion/view_models/inscripcion_viewmodel.dart             ← càrrega i login asíncron
  ui/inscripcion/ui/inscripcion_pantalla.dart                       ← botó Login mentre busca
  ui/inscripcion/ui/login_ruta_pantalla.dart                        ← carrega els tallers
  ui/inscripcion/ui/inscripcion_ejemplo_pantalla.dart               ← carrega els tallers
```

## Per què un `Future`

Flutter dibuixa la interfície i atén els tocs en un únic fil. Si una lectura bloquejara eixe fil durant un segon, l’aplicació es congelaria: ni animacions ni resposta als botons. Amb un `Future`, la lectura comença, el fil queda lliure i, quan arriba la dada, el codi que esperava amb `await` continua.

Ja vas utilitzar `async` i `await` en [Programació asíncrona](../../introduccion-a-flutter/el-lenguaje-dart/progracion-asincrona/) i en les [peticions HTTP](../../introduccion-a-flutter/el-lenguaje-dart/peticiones-http/) de Dart. Ara ho aplicarem a les capes de l’aplicació.

## Els quatre estats d’una pantalla

Pensa en un taulell de comandes. Mentre et preparen la comanda, et diuen «un moment»; si s’ha esgotat, t’ho diuen i t’oferixen una altra cosa; si s’ha espatlat la màquina, et demanen que ho tornes a intentar. El que no fan mai és quedar-se en silenci.

Una pantalla que obté dades ha de resoldre eixes mateixes situacions. Les representarem amb un `enum` anomenat `EstadoCarga`:

| Estat | Què veu l’usuari | Què pot fer |
| --- | --- | --- |
| `cargando` | Un indicador o un esquelet amb la forma del contingut. | Esperar o eixir. |
| `datos` | El contingut. | Usar-lo i, si cal, recarregar-lo. |
| `vacio` | Un missatge que explica per què no hi ha res. | Canviar la cerca o crear un element. |
| `error` | Un missatge comprensible, sense detalls tècnics. | Reintentar. |

![Diagrama d’estats: des de cargando es passa a datos si hi ha dades, a vacio si la llista està buida i a error si hi ha una excepció o s’esgota el temps límit; Reintentar torna d’error a cargando i Recarregar manté la llista visible en datos.](../../../../../assets/persistencia/estados-carga-ca.svg)

## Com treballarem

1. **[Un repositori asíncron](./repositorio-asincrono/).** El contracte torna `Future`, el servici simula l’espera i el repositori espera el servici.
2. **[ViewModels que carreguen dades](./viewmodels-que-cargan/).** Un estat per a cada moment de la càrrega, ViewModels amb `cargar()` i qui l’ha de cridar.
3. **[Estats buit i error](./estados-vacio-y-error/).** Components reutilitzables per a explicar que no hi ha dades o que alguna cosa ha fallat.
4. **[Indicadors de càrrega](./indicadores/).** Indicador circular, barra de progrés i esquelet amb la forma del contingut.
5. **[Recàrrega i temps límit](./recarga-y-tiempo-limite/).** Un ViewModel que no espera indefinidament i una pantalla que mostra cada estat.
6. **[Accions que tarden](./acciones-que-tardan/).** Botons que es desactiven i mostren progrés mentre treballen.
7. **[Alternativa: FutureBuilder](./future-builder/).** El widget de Flutter que espera un `Future`, comparat amb el ViewModel.
8. **[Errors habituals i comprovacions](./comprobaciones/).** El que sol fallar i com provar-ho.

Comença per [Un repositori asíncron](./repositorio-asincrono/).
