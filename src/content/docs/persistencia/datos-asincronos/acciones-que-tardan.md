---
title: "Acciones que tardan"
sidebar:
  order: 7
---

Las esperas no solo aparecen al abrir una pantalla. Al pulsar **Login**, el ViewModel busca al usuario en el repositorio. Durante esa búsqueda:

- El botón debe **desactivarse**, para que no se envíe la misma petición varias veces.
- El usuario debe ver que su acción **se está procesando**.

## El botón Login

El ViewModel ya expone `enviando`. En `inscripcion_pantalla.dart`, cambia en el botón **Login** solo `onPressed` e `icon`:

`lib/ui/inscripcion/ui/inscripcion_pantalla.dart` (fragmento)

```dart
FilledButton.icon(
  onPressed: vm.enviando ? null : _login,
  icon: vm.enviando
      ? const SizedBox.square(
          dimension: 18,
          child: CircularProgressIndicator(strokeWidth: 2),
        )
      : const Icon(Icons.login),
  label: const Padding(
    padding: EdgeInsets.symmetric(vertical: 14),
    child: Text('Login'),
  ),
),
```

Un botón con `onPressed: null` se muestra desactivado y no responde. El indicador pequeño ocupa el lugar del icono, así que el botón no cambia de tamaño ni desplaza el resto del formulario.

## El desplegable de talleres

El desplegable también depende de una carga: `estadoTalleres`. Mientras vale `cargando`, mostramos una barra de progreso debajo del campo; si vale `error`, un aviso con un botón **Reintentar**. Añade estos elementos justo después del `DropdownButtonFormField`:

`lib/ui/inscripcion/ui/inscripcion_pantalla.dart` (fragmento; añade `import '../../core/estado_carga.dart';`)

```dart
if (vm.estadoTalleres == EstadoCarga.cargando)
  const Padding(
    padding: EdgeInsets.only(top: 4),
    child: LinearProgressIndicator(),
  ),
if (vm.estadoTalleres == EstadoCarga.error)
  Row(
    children: [
      const Expanded(child: Text('No se han podido cargar los talleres.')),
      TextButton(
        onPressed: vm.cargarTalleres,
        child: const Text('Reintentar'),
      ),
    ],
  ),
```

Los `if` dentro de una lista de hijos añaden el elemento solo cuando se cumple la condición. Mientras se cargan los talleres, el desplegable no tiene opciones, pero el usuario ve que llegarán.


Continúa con [Alternativa: FutureBuilder](../future-builder/).
