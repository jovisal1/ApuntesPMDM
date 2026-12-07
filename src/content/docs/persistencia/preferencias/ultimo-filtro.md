---
title: "Recordar el último filtro"
sidebar:
  order: 3
---

El listado de plantillas guarda su búsqueda en la dirección (`/plantillas?q=fry`), como viste en [Parámetros y datos](../../../formularis-i-navegacio/navegacion-avanzada/parametros-y-datos/). Pero al cerrar la aplicación, la dirección se pierde y el listado vuelve a mostrarlo todo. Ahora haremos que recuerde la última búsqueda.

La regla será sencilla:

- Cada vez que el usuario busca, guardamos el texto, aunque esté vacío.
- Si el listado se abre **sin** `?q=` y hay una búsqueda guardada, navegamos a la dirección con esa búsqueda.
- Si se abre **con** `?q=`, manda la dirección: un enlace siempre muestra lo que indica.
- Si la ubicación es un **editor** (`/plantillas/7`), tampoco recuperamos nada. El listado también se construye debajo del editor, aunque no se vea, y si navegara a `/plantillas?q=…` sacaría al usuario del meme que está creando.

## La pantalla recibe los ajustes

El listado necesita el repositorio de ajustes, así que lo recibe igual que el de memes. En `app_router.dart`, el `builder` del listado queda así:

`lib/ui/core/app_router.dart` (fragmento)

```dart
builder: (context, state) => PlantillasPantalla(
  repository: repository,
  ajustes: ajustes,
  consulta: state.uri.queryParameters['q'] ?? '',
  // true solo si la ubicación es el propio listado
  recuperarBusqueda: state.uri.path == state.matchedLocation,
),
```

`state.matchedLocation` es la parte de la dirección que corresponde a esta ruta (`/plantillas`), y `state.uri.path` es la dirección completa. Solo coinciden cuando no hay un editor encima.

## Guardar y recuperar la búsqueda

En `plantillas_pantalla.dart`, añade los campos `ajustes` y `recuperarBusqueda` al widget y cambia `initState` y `_buscar`:

`lib/ui/plantillas/ui/plantillas_pantalla.dart` (fragmentos; añade `import 'dart:async';` y `import '../../../domain/repositories/ajustes_repository.dart';`)

```dart
class PlantillasPantalla extends StatefulWidget {
  const PlantillasPantalla({
    super.key,
    required this.repository,
    required this.ajustes,
    required this.consulta,
    required this.recuperarBusqueda,
  });

  final MemesRepository repository;
  final AjustesRepository ajustes;
  final String consulta;
  final bool recuperarBusqueda;
  // ... createState como antes
}
```

```dart
@override
void initState() {
  super.initState();
  _viewModel = PlantillasViewModel(
    widget.repository,
    consulta: widget.consulta,
  );
  _iniciar();
}

Future<void> _iniciar() async {
  if (widget.recuperarBusqueda && widget.consulta.isEmpty) {
    final guardada = await widget.ajustes.leerUltimaBusqueda();
    if (!mounted) return;
    if (guardada.isNotEmpty) {
      context.goNamed('plantillas', queryParameters: {'q': guardada});
      return;
    }
  }
  _viewModel.cargar();
}

void _buscar(String texto) {
  final consulta = texto.trim();
  unawaited(widget.ajustes.guardarUltimaBusqueda(consulta));
  context.goNamed(
    'plantillas',
    queryParameters: {if (consulta.isNotEmpty) 'q': consulta},
  );
}
```

Cómo funciona:

- **`initState` ya no llama a `cargar()` directamente.** Antes de cargar, `_iniciar` comprueba si hay que recuperar una búsqueda. Como `initState` no puede ser `async`, la espera va en un método aparte.
- **Si hay búsqueda guardada, navegamos y no cargamos.** El router reconstruye la pantalla con la consulta nueva, `didUpdateWidget` crea el ViewModel de esa búsqueda y lo carga. Mientras tanto, el ViewModel inicial sigue en estado `cargando` y se ve el esqueleto.
- **`mounted` después del `await`.** Si el usuario sale de la pantalla mientras se lee la preferencia, no navegamos.
- **`_buscar` no espera a que se guarde.** La búsqueda se muestra enseguida y la preferencia se escribe en segundo plano. **`unawaited`**, de `dart:async`, deja claro que no esperar es una decisión y no un olvido. Si la escritura fallara, solo se perdería la búsqueda guardada.
- **Una búsqueda vacía también se guarda.** Si el usuario borra el filtro, la próxima vez verá todas las plantillas, que es lo que eligió.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Buscar `fry`, cerrar la aplicación y volver a abrirla | Se abre `/plantillas?q=fry`, con el campo relleno y solo Futurama Fry. |
| Borrar el texto, buscar y reiniciar | Se muestran todas las plantillas. |
| Con una búsqueda guardada distinta, pulsar un botón temporal que llame a `context.go('/plantillas?q=brian')` | Manda la dirección: se busca `brian`. |
| Con `fry` guardado, pulsar un botón temporal que llame a `context.go('/plantillas/2')` | Se abre el editor de Disaster Girl; no vuelve al listado. |
| Buscar `fry` y abrir la plantilla | El editor conserva `?q=fry`, como antes. |

## Errores habituales

- **Recuperar la búsqueda debajo de un editor.** Sin `recuperarBusqueda`, abrir una plantilla desde un enlace lleva al listado filtrado en lugar de al editor.
- **Escribir la clave en varios sitios.** Una errata (`ultima_busqueda` y `ultima_busqueda_plantilla`) crea dos preferencias distintas. Usa constantes en el servicio.
- **Olvidar el valor por defecto.** La primera vez no hay nada guardado y la lectura devuelve `null`.
- **Guardar estructuras complejas como texto.** Convertir una lista de memes en un `String` para guardarla en preferencias funciona, pero no permite consultarla ni relacionarla. Esos datos van a la [base de datos](../../base-de-datos/).
- **Guardar datos sensibles.** Las preferencias no se cifran. Lo vemos en el apartado siguiente, [Datos sensibles](../../datos-sensibles/).

Continúa con [Recordar el tema](../tema/).
