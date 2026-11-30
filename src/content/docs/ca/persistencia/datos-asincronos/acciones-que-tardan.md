---
title: "Accions que tarden"
sidebar:
  order: 7
---

Les esperes no apareixen només en obrir una pantalla. En polsar **Login**, el ViewModel busca l’usuari en el repositori. Durant eixa cerca:

- El botó s’ha de **desactivar**, perquè no s’envie la mateixa petició diverses vegades.
- L’usuari ha de veure que la seua acció **s’està processant**.

## El botó Login

El ViewModel ja exposa `enviando`. En `inscripcion_pantalla.dart`, canvia en el botó **Login** només `onPressed` i `icon`:

`lib/ui/inscripcion/ui/inscripcion_pantalla.dart` (fragment)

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

Un botó amb `onPressed: null` es mostra desactivat i no respon. L’indicador xicotet ocupa el lloc de la icona, així que el botó no canvia de grandària ni desplaça la resta del formulari.

## El desplegable de tallers

El desplegable també depén d’una càrrega: `estadoTalleres`. Mentre val `cargando`, mostrem una barra de progrés davall del camp; si val `error`, un avís amb un botó **Reintentar**. Afig estos elements just després del `DropdownButtonFormField`:

`lib/ui/inscripcion/ui/inscripcion_pantalla.dart` (fragment; afig `import '../../core/estado_carga.dart';`)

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

Els `if` dins d’una llista de fills afigen l’element només quan es complix la condició. Mentre es carreguen els tallers, el desplegable no té opcions, però l’usuari veu que arribaran.


Continua amb [Alternativa: FutureBuilder](../future-builder/).
