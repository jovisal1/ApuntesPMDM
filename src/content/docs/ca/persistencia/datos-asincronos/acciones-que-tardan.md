---
title: "Accions que tarden"
sidebar:
  order: 7
---

Les esperes no només apareixen en obrir una pantalla. En prémer **Entrar**, el ViewModel busca l’usuari en el repositori. Durant eixa cerca:

- El botó s’ha de **desactivar**, perquè no s’envie la mateixa petició diverses vegades.
- L’usuari ha de veure que la seua acció **s’està processant**.

## El botó Entrar

El ViewModel ja exposa `enviando`. En `login_pantalla.dart`, canvia en el botó **Entrar** només `onPressed` i `icon`:

`lib/ui/acceso/ui/login_pantalla.dart` (fragment)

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

Un botó amb `onPressed: null` es mostra desactivat i no respon. L’indicador xicotet ocupa el lloc de la icona, així que el botó no canvia de mida ni desplaça la resta del formulari.

El botó ja estava dins de l’`ListenableBuilder` que escolta el ViewModel, així que es redibuixa sol quan `enviando` canvia. Usarem este mateix patró en tots els botons que esperen: **Guardar en Mis memes** i **Publicar en el muro**.

Continua amb [Alternativa: FutureBuilder](../future-builder/).
