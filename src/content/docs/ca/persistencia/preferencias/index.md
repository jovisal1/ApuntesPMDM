---
title: "Preferències"
sidebar:
  label: "Introducció"
  order: 1
---

Hi ha dades xicotetes que convé recordar encara que no tinguen res a veure amb els registres de l’aplicació: si l’usuari vol el text dels seus mems en majúscules, què va buscar l’última vegada o quin tema preferix. Són **preferències**: valors solts, sense relacions entre ells, que es guarden amb un nom i es recuperen per eixe nom.

Pensa en les notes adhesives del monitor: cada una té una etiqueta i un valor curt («impressora: planta 2»). Són perfectes per a això, però ningú guardaria allí la col·lecció de mems de tota la classe.

## Què guarda `shared_preferences`

El paquet **`shared_preferences`** guarda parells **clau-valor** en l’emmagatzematge del dispositiu. La clau és un text; el valor pot ser d’estos tipus:

| Tipus | Exemple |
| --- | --- |
| `bool` | `texto_mayusculas` → `true` |
| `int` | `veces_abierta` → `3` |
| `double` | `tamano_texto` → `1.2` |
| `String` | `ultima_busqueda_plantillas` → `fry` |
| `List<String>` | `plantillas_recientes` → `['7', '1']` |

| Guarda-ho en preferències | No ho guardes en preferències |
| --- | --- |
| Ajustos de la interfície: tema, majúscules, idioma | Identificadors de sessió, tokens o contrasenyes |
| Últim filtre o ordre triat | Dades personals completes d’un usuari |
| Indicadors senzills, com «ja ha vist la benvinguda» | Llistes de registres que es consulten o relacionen |

Les preferències es guarden sense xifrar. Per a les dades sensibles usarem l’[emmagatzematge segur](../datos-sensibles/), i per als registres, la [base de dades local](../base-de-datos/).

## Instal·lació

Des de la carpeta del projecte:

```bash
flutter pub add shared_preferences
```

:::caution[Torna a executar l’aplicació]
Este paquet inclou codi natiu d’Android i iOS. Després d’instal·lar-lo, atura l’aplicació i torna a executar `flutter run`: ni hot reload ni hot restart carreguen eixe codi, i la primera crida fallaria amb `MissingPluginException`.
:::

El paquet oferix dos maneres de treballar:

- **`SharedPreferencesAsync`**: cada lectura i cada escriptura tornen un `Future`. És la que usarem, perquè encaixa amb els repositoris asíncrons que ja tenim.
- **`SharedPreferencesWithCache`**: guarda una còpia en memòria per a llegir a l’instant. És útil quan es lligen molts valors en `build`.

En codi antic veuràs també `SharedPreferences.getInstance()`. És la forma anterior del paquet; per a codi nou, usa una de les dos anteriors.

## L’exemple d’este apartat

Farem que MemeLab recorde tres coses en tancar-lo i tornar-lo a obrir:

- L’interruptor **Texto en mayúsculas** d’Ajustes, que a més decidirà com escriu l’editor.
- L’última cerca feta en **Plantillas**.
- El tema clar, fosc o el del sistema, triat també en Ajustes.

Fitxers d’este apartat:

```text
lib/
  main.dart                                              ← crea el repositori d’ajustos
  data/services/preferencias_service.dart                ← nou
  data/repositories/ajustes_preferencias_repository.dart ← nou
  domain/repositories/ajustes_repository.dart            ← nou
  ui/core/app_router.dart                                ← passa els ajustos a les pantalles
  ui/ajustes/view_models/ajustes_viewmodel.dart          ← nou
  ui/ajustes/ui/ajustes_pantalla.dart
  ui/plantillas/view_models/detalle_plantilla_viewmodel.dart ← llig l’ajust
  ui/plantillas/ui/detalle_plantilla_pantalla.dart
  ui/plantillas/ui/plantillas_pantalla.dart              ← guarda i recupera la cerca
  domain/models/modo_tema.dart                           ← nou
  ui/core/view_models/tema_viewmodel.dart                ← nou
  ui/core/aplicacion_memelab.dart                        ← nou
```

## Com treballarem

1. **[Recordar un ajust](./ajustes/).** Servici, contracte i repositori d’ajustos, una pantalla d’Ajustes que recorda el seu interruptor i un editor que el respecta.
2. **[Recordar l’últim filtre](./ultimo-filtro/).** El llistat de plantilles guarda la cerca i la recupera en obrir-se sense filtre.
3. **[Recordar el tema](./tema/).** Un ajust que usa tota l’aplicació i que es llig abans de dibuixar la primera pantalla.

Comença per [Recordar un ajust](./ajustes/).
