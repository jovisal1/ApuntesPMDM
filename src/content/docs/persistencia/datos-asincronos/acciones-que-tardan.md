---
title: "Acciones que tardan"
sidebar:
  order: 7
---

Las esperas no solo aparecen al abrir una pantalla. Al pulsar **Entrar**, el ViewModel busca al usuario en el repositorio. Durante esa búsqueda:

- El botón debe **desactivarse**, para que no se envíe la misma petición varias veces.
- El usuario debe ver que su acción **se está procesando**.

## El botón Entrar

El ViewModel ya expone `enviando`. En `login_pantalla.dart`, cambia en el botón **Entrar** solo `onPressed` e `icon`:

`lib/ui/acceso/ui/login_pantalla.dart` (fragmento)

```dart
FilledButton.icon(
  onPressed: _viewModel.enviando ? null : _entrar,
  icon: _viewModel.enviando
      ? const SizedBox.square(
          dimension: 18,
          child: CircularProgressIndicator(strokeWidth: 2),
        )
      : const Icon(Icons.login),
  label: const Text('Entrar'),
),
```

Un botón con `onPressed: null` se muestra desactivado y no responde. El indicador pequeño ocupa el lugar del icono, así que el botón no cambia de tamaño ni desplaza el resto del formulario.

El botón ya estaba dentro del `ListenableBuilder` que escucha al ViewModel, así que se redibuja solo cuando `enviando` cambia. Usaremos este mismo patrón en todos los botones que esperan: **Guardar en Mis memes** y **Publicar en el muro**.

Continúa con [Alternativa: FutureBuilder](../future-builder/).
