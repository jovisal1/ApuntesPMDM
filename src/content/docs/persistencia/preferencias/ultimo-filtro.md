---
title: "Recordar el último filtro"
sidebar:
  order: 3
---

El listado de talleres guarda su búsqueda en la dirección (`/talleres?q=cer`), como vimos en [Navegación avanzada](../../../formularis-i-navegacio/navegacion-avanzada/parametros-y-datos/). Pero al cerrar la aplicación, la dirección se pierde y el listado vuelve a mostrarlo todo. Ahora haremos que recuerde la última búsqueda.

La regla será sencilla:

- Cada vez que el usuario busca, guardamos el texto, aunque esté vacío.
- Si el listado se abre **sin** `?q=` y hay una búsqueda guardada, navegamos a la dirección con esa búsqueda.
- Si se abre **con** `?q=`, manda la dirección: un enlace siempre muestra lo que indica.
- Si la ubicación es un **detalle** (`/talleres/20`), tampoco recuperamos nada. El listado también se construye debajo del detalle, aunque no se vea, y si navegara a `/talleres?q=…` sacaría al usuario del taller que ha abierto.

## La pantalla recibe los ajustes

El listado necesita el repositorio de ajustes, así que lo recibe igual que el de inscripciones. En `ruta_talleres.dart`, el `builder` del listado queda así:

`lib/ui/core/ruta_talleres.dart` (fragmento; añade `import '../../domain/repositories/ajustes_repository.dart';`)

```dart
builder: (context, state) => TalleresPantalla(
  repository: repository,
  ajustes: ajustes,
  consulta: state.uri.queryParameters['q'] ?? '',
  // true solo si la ubicación es el propio listado, no un detalle
  recuperarBusqueda: state.uri.path == state.matchedLocation,
),
```

`state.matchedLocation` es la parte de la dirección que corresponde a esta ruta (`/talleres`), y `state.uri.path` es la dirección completa. Solo coinciden cuando no hay un detalle encima.

`rutaTalleres` recibe también `AjustesRepository ajustes` como parámetro, y `crearRouter` se lo pasa al construir las rutas.

## Guardar y recuperar la búsqueda

En `talleres_pantalla.dart`, añade los campos `ajustes` y `recuperarBusqueda` al widget y cambia `initState` y `_buscar`:

`lib/ui/navegacion_avanzada/ui/talleres_pantalla.dart` (fragmentos; añade `import 'dart:async';` y `import '../../../domain/repositories/ajustes_repository.dart';`)

```dart
class TalleresPantalla extends StatefulWidget {
  const TalleresPantalla({
    super.key,
    required this.repository,
    required this.ajustes,
    required this.consulta,
    required this.recuperarBusqueda,
  });

  final InscripcionesRepository repository;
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
  _viewModel = TalleresViewModel(widget.repository, consulta: widget.consulta);
  _iniciar();
}

Future<void> _iniciar() async {
  if (widget.recuperarBusqueda && widget.consulta.isEmpty) {
    final guardada = await widget.ajustes.leerUltimaBusqueda();
    if (!mounted) return;
    if (guardada.isNotEmpty) {
      context.goNamed('talleres', queryParameters: {'q': guardada});
      return;
    }
  }
  _viewModel.cargar();
}

void _buscar(String texto) {
  final consulta = texto.trim();
  unawaited(widget.ajustes.guardarUltimaBusqueda(consulta));
  context.goNamed('talleres', queryParameters: {if (consulta.isNotEmpty) 'q': consulta});
}
```

Cómo funciona:

- **`initState` ya no llama a `cargar()` directamente.** Antes de cargar, `_iniciar` comprueba si hay que recuperar una búsqueda. Como `initState` no puede ser `async`, la espera va en un método aparte.
- **Si hay búsqueda guardada, navegamos y no cargamos.** El router reconstruye la pantalla con la consulta nueva, `didUpdateWidget` crea el ViewModel de esa búsqueda y lo carga. Mientras tanto, el ViewModel inicial sigue en estado `cargando` y se ve el esqueleto.
- **`mounted` después del `await`.** Si el usuario sale de la pantalla mientras se lee la preferencia, no navegamos.
- **`_buscar` no espera a que se guarde.** La búsqueda se muestra enseguida y la preferencia se escribe en segundo plano. **`unawaited`**, de `dart:async`, deja claro que no esperar es una decisión y no un olvido. Si la escritura fallara, solo se perdería la búsqueda guardada.
- **Una búsqueda vacía también se guarda.** Si el usuario borra el filtro, la próxima vez verá todos los talleres, que es lo que eligió.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Buscar `cer`, cerrar la aplicación y volver a abrir Talleres | Se abre `/talleres?q=cer`, con el campo relleno y solo Cerámica. |
| Borrar el texto, buscar y reiniciar | Se muestran todos los talleres. |
| Con una búsqueda guardada distinta, pulsar un botón temporal que llame a `context.go('/talleres?q=foto')` | Manda la dirección: se busca `foto`. |
| Con `cer` guardado, pulsar un botón temporal que llame a `context.go('/talleres/20')` | Se ve el detalle de Cerámica; no vuelve al listado. |
| Buscar `cer` y abrir un taller | El detalle conserva `?q=cer`, como antes. |

## Errores habituales

- **Recuperar la búsqueda debajo de un detalle.** Sin `recuperarBusqueda`, abrir un taller desde un enlace lleva al listado filtrado en lugar de al taller.
- **Escribir la clave en varios sitios.** Una errata (`ultima_busqueda` y `ultima_busqueda_taller`) crea dos preferencias distintas. Usa constantes en el servicio.
- **Olvidar el valor por defecto.** La primera vez no hay nada guardado y la lectura devuelve `null`.
- **Guardar estructuras complejas como texto.** Convertir una lista de objetos en un `String` para guardarla en preferencias funciona, pero no permite consultarla ni relacionarla. Esos datos van a la [base de datos](../../base-de-datos/).
- **Guardar datos sensibles.** Las preferencias no se cifran. Lo vemos en el apartado siguiente, [Datos sensibles](../../datos-sensibles/).

Continúa con [Recordar el tema](../tema/).
