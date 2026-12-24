---
title: "Base de dades i permisos"
description: "Taules, relacions i permisos en Supabase de la quarta entrega."
sidebar:
  order: 2
---

Les dades que servia json-server passen a una base de dades PostgreSQL en Supabase. A més de guardar-les, ara el servidor decidix qui pot fer què. Tot el d’este apartat s’explica en [Llegir una taula](../../../paquetes-y-servicios/servidor-real/leer-una-tabla/) i [Escriure amb permisos](../../../paquetes-y-servicios/servidor-real/escribir-con-permisos/).

## Taules

Crea, almenys, estes taules. Els noms de les columnes són orientatius; les relacions i les restriccions són obligatòries.

| Taula | Columnes mínimes | Relacions i restriccions |
| --- | --- | --- |
| `espacios` | `id`, les del catàleg i el detall (nom, ubicació, aforament, preu…) i `servicios` | `id` és UUID amb valor per defecte. Aforament major que zero i preu no negatiu, amb `check`. `servicios` és `jsonb`. |
| `perfiles` | `id`, `nombre`, `foto_ruta` | `id` és clau aliena a `auth.users` amb `on delete cascade`. |
| `reservas` | `id`, `usuario_id`, `espacio_id`, `inicio`, `fin`, les dades de la reserva, el total, `estado` i `servicios_contratados` | `usuario_id` té `default auth.uid()` i és clau aliena a `perfiles` amb `on delete cascade`. `espacio_id` és clau aliena a `espacios`. `fin` posterior a `inicio`, amb `check`. `servicios_contratados` és `jsonb`. |

- Les dates amb hora són `timestamptz`. Convertix-les a l’hora local en llegir-les i envia-les en hora universal (`fecha.toUtc().toIso8601String()`).
- Els **servicis contractats** guarden el nom i el preu del moment de reservar, com en les entregues anteriors. En estar en una columna `jsonb`, viatgen amb la reserva en una sola petició ([Dades que viatgen juntes](../../../paquetes-y-servicios/servidor-real/escribir-con-permisos/#dades-que-viatgen-juntes)).
- Inserix en SQL els espais d’exemple que tenies en `db.json`, amb **UUID fixos** escrits per tu (per exemple, `00000000-0000-4000-8000-000000000001`). Així seran els mateixos en qualsevol projecte on s’execute el fitxer. Les reserves d’exemple no es poden inserir així, perquè necessiten un compte: crea-les des de l’aplicació.

## Dades que continuen en memòria

Els comentaris i la disponibilitat d’exemple apunten a espais i usuaris de les entregues anteriors (`e1`, `u2`…), que ja no existixen. Si els mantens en memòria:

- Canvia els identificadors dels espais pels UUID fixos que has inserit.
- Guarda el nom de l’autor al costat de cada comentari d’exemple, en lloc de buscar-lo en el repositori d’usuaris. Els comptes d’altres persones ja no es poden consultar.

El detall de cada espai ha de continuar mostrant els seus comentaris, la seua mitjana i les seues franges.

## Permisos

Activa la seguretat per files en **totes** les taules, retira els permisos previs amb `revoke all` i dona només els permisos d’esta llista:

| Taula | Sense sessió (`anon`) | Amb sessió (`authenticated`) |
| --- | --- | --- |
| `espacios` | Consultar | Consultar |
| `perfiles` | Res | Consultar el propi i canviar només `foto_ruta` |
| `reservas` | Res | Consultar les pròpies i crear al seu nom |

- En Objetos perdidos, els perfils eren públics perquè el tauler mostrava l’autor. Ací ningú necessita veure els d’altres persones, així que són **privats** ([Files privades](../../../paquetes-y-servicios/servidor-real/escribir-con-permisos/#files-privades)).
- El `grant insert` de `reservas` enumera les columnes i **no** inclou `usuario_id`.
- L’**estat** inicial el posa la base de dades amb un valor per defecte. No forma part del `grant insert`.

:::note[El preu encara el calcula l’aplicació]
El servidor accepta el total que rep. Per a esta entrega és suficient, però no ho seria si hi haguera un pagament de veritat: algú podria enviar un altre import. Quan calga cobrar, el preu l’haurà de calcular el servidor.
:::

## Consultes

| Operació | Resultat esperat |
| --- | --- |
| Catàleg | Els espais amb els seus servicis disponibles. |
| Detall d’un espai | Eixe espai, o `null` si no existix. |
| Les meues reserves | Les de l’usuari, cada una amb les dades del seu espai, en una sola consulta amb la relació `espacios(…)`. |
| Detall d’una reserva | La reserva, o `null`. Si és d’un altre compte, el servidor tampoc la torna. En els dos casos es mostra «Reserva no disponible». |
| Confirmar una reserva | La reserva creada, amb l’identificador que ha generat el servidor. Encadena `.select()` després d’`.insert()` per a rebre-la. |

Un identificador que no té forma d’UUID, com el de `/espacios/abc`, fa que la consulta falle amb el codi `22P02`. Per a l’usuari és el mateix que un espai inexistent: torna `null` en eixe cas.

## Servicis i repositoris

- Els servicis de Supabase reben el client pel constructor i són els únics que l’usen.
- Els DTO traduïxen les columnes de PostgreSQL i comproven els camps obligatoris.
- Els repositoris d’espais, reserves i recordatoris complixen els **mateixos contractes** de l’Entrega 3. El d’usuaris se substituïx per un de comptes, com `CuentasRepository`, perquè ara hi ha contrasenyes, sessió i foto. Si necessites canviar-ne algun altre, explica per què en el README.
- L’`Usuario` d’una reserva pròpia és el de la sessió: el seu correu no està en `perfiles`.
- Cada petició manté el temps límit de 10 segons i els estats d’error de l’Entrega 3.

## Proves de permisos

Fes-les amb dos comptes, Ana i Pau, i anota el resultat en el README. Les que demanen canviar el codi són temporals: desfés-les després.

| Prova | Resultat esperat |
| --- | --- |
| Obrir el catàleg sense sessió | Es veuen els espais. |
| Entrar com a Ana i crear una reserva | Apareix en Les meues reserves i en la taula, amb el seu `usuario_id`. |
| Entrar com a Pau i obrir Les meues reserves | No apareix la d’Ana. |
| Com a Pau, obrir `/reservas/<id de la reserva d’Ana>` | «Reserva no disponible». |
| Llevar del repositori qualsevol filtre per usuari i obrir Les meues reserves com a Pau | Continua sense aparéixer la d’Ana: la protegix el servidor. |
| Afegir `usuario_id` d’Ana al JSON de la reserva i confirmar com a Pau | Missatge d’error. No es crea cap reserva. |
| Intentar un `update` sobre `espacios` des d’un servici | Error `42501`. |
| Executar els fitxers SQL en un projecte buit, en l’ordre del README | L’aplicació funciona amb eixe projecte en canviar l’URL i la clau. |

El pla gratuït només admet dos projectes actius. Per a l’última prova, pausa abans el d’Objetos perdidos.

Continua amb [Comptes i sessió](../cuentas/).
