---
title: "Alternativa: FutureBuilder"
sidebar:
  order: 8
---

Flutter incluye un widget que espera un `Future` y se reconstruye cuando cambia: **`FutureBuilder`**. Es útil para pantallas sencillas sin ViewModel, como una pantalla de información que lee un dato una vez.

Este fragmento es solo un ejemplo para comparar; **no lo copies en MemeLab**: en la aplicación usamos la versión con ViewModel de los apartados anteriores.

```dart
class _AcercaDeState extends State<AcercaDe> {
  late final Future<List<Plantilla>> _plantillas =
      widget.repository.obtenerPlantillas();

  @override
  Widget build(BuildContext context) => FutureBuilder<List<Plantilla>>(
    future: _plantillas,
    builder: (context, snapshot) {
      if (snapshot.connectionState != ConnectionState.done) {
        return const Center(child: CircularProgressIndicator());
      }
      if (snapshot.hasError) {
        return const Center(child: Text('No se han podido cargar las plantillas.'));
      }
      return Text('MemeLab tiene ${snapshot.data!.length} plantillas.');
    },
  );
}
```

- **`future`** recibe el `Future` que hay que esperar. Se crea en el estado (`late final`), no dentro de `build`.
- **`snapshot`** es un `AsyncSnapshot`: indica en qué punto está la espera (`connectionState`), si hay datos (`hasData`, `data`) y si ha fallado (`hasError`, `error`).

| | `FutureBuilder` | ViewModel + `ListenableBuilder` |
| --- | --- | --- |
| Código necesario | Poco | Algo más |
| Recargar o reintentar | Hay que crear otro `Future` y llamar a `setState` | Un método del ViewModel |
| Tiempo límite, filtros, errores propios | En la pantalla | En el ViewModel |
| Probar la lógica sin interfaz | Difícil | Sencillo |

En MemeLab y en el proyecto usaremos ViewModels. Existe también `StreamBuilder`, que funciona igual que `FutureBuilder` pero con datos que llegan varias veces (un `Stream`). En este curso no lo necesitaremos.

Continúa con [Errores habituales y comprobaciones](../comprobaciones/).
