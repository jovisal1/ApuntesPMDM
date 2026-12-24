---
title: "Escriure amb permisos"
sidebar:
  order: 7
---

El servidor ja sap qui fa cada petició. Ara podem permetre que els comptes publiquen objectes i els marquen com a tornats, amb dos regles: **ningú publica en nom d’un altre** i **cada compte només canvia el que és seu**.

## Per què no n’hi ha prou amb l’aplicació

La nostra pantalla només mostra **Marcar devuelto** en els objectes propis. Però l’URL i la clau pública estan dins de l’APK, i amb elles qualsevol pot enviar peticions sense usar la nostra aplicació. Les validacions i els botons amagats ajuden l’usuari; les regles que protegixen les dades han d’estar en el servidor.

![Dos controls abans d’escriure: la petició arriba amb el token d’Ana. Primer grant comprova si el seu rol pot actualitzar la columna devuelto; si no, error 42501. Després la política RLS comprova si autor_id és el compte del token; si no coincidix, no canvia cap fila i no hi ha error. Si passa els dos, la fila canvia.](../../../../../assets/paquetes-y-servicios/permisos-ca.svg)

## Els permisos

`servidor/4_escribir.sql`

```sql
-- Quién ha publicado cada objeto
alter table public.objetos
add column autor_id uuid default auth.uid()
  references public.perfiles (id) on delete set null;

-- Qué columnas puede escribir una cuenta
grant insert (titulo, lugar, descripcion) on public.objetos to authenticated;
grant update (devuelto) on public.objetos to authenticated;

-- Sobre qué filas
create policy "Cada cuenta publica en su nombre"
on public.objetos for insert
to authenticated
with check ((select auth.uid()) = autor_id);

create policy "Cada cuenta actualiza sus objetos"
on public.objetos for update
to authenticated
using ((select auth.uid()) = autor_id)
with check ((select auth.uid()) = autor_id);
```

- **`auth.uid()`** torna l’identificador del compte que fa la petició, llegit del seu token. L’aplicació no pot falsificar-lo.
- **`default auth.uid()`** ompli l’autor. L’aplicació ni tan sols l’envia. Els objectes que ja existien es queden amb `null`: són els de consergeria.
- **`grant insert (titulo, lugar, descripcion)`** dona permís sobre eixes columnes i no sobre les altres. Una petició que intente escriure `autor_id` o `publicado_en` rep un error.
- **`grant update (devuelto)`** deixa canviar només eixa columna. Ni tan sols l’autor pot modificar el títol.
- **`references public.perfiles`** relaciona les dos taules i ens permetrà demanar el nom de l’autor.

Les polítiques usen dos condicions que es confonen amb facilitat:

| Condició | Què comprova | S’usa en |
| --- | --- | --- |
| `using` | Les files que **ja existixen**: quines pot veure o canviar | `select`, `update`, `delete` |
| `with check` | La fila **com quedaria** després d’escriure | `insert`, `update` |

Escrivim `(select auth.uid())` entre parèntesis perquè PostgreSQL calcule el valor una vegada i no una per fila.

## El nom de l’autor

En relacionar les taules, una sola consulta pot portar cada objecte amb les dades del seu autor:

`lib/data/services/objetos_supabase_service.dart` (en `leerObjetos`)

```dart
        .select(
          'id, titulo, lugar, descripcion, devuelto, publicado_en, '
          'autor_id, autor:perfiles(nombre)',
        )
```

`autor:perfiles(nombre)` significa «seguix la relació amb `perfiles`, porta `nombre` i anomena-ho `autor`». En el JSON arriba com un objecte dins d’un altre, o `null` si no hi ha autor:

```json
{ "titulo": "Llaves", "autor_id": "7c9e…", "autor": { "nombre": "Ana" } }
```

`lib/data/models/objeto_dto.dart`

```dart
class ObjetoDto {
  const ObjetoDto({
    required this.id,
    required this.titulo,
    required this.lugar,
    required this.descripcion,
    required this.devuelto,
    required this.publicadoEn,
    this.autorId,
    this.autorNombre,
  });

  final String id;
  final String titulo;
  final String lugar;
  final String descripcion;
  final bool devuelto;

  /// Fecha en formato ISO 8601, tal como llega del servidor.
  final String publicadoEn;
  final String? autorId;
  final String? autorNombre;

  factory ObjetoDto.fromJson(Map<String, dynamic> json) {
    final autor = json['autor'] as Map<String, dynamic>?;
    return ObjetoDto(
      id: json['id'] as String,
      titulo: json['titulo'] as String,
      lugar: json['lugar'] as String,
      descripcion: json['descripcion'] as String,
      devuelto: json['devuelto'] as bool,
      publicadoEn: json['publicado_en'] as String,
      autorId: json['autor_id'] as String?,
      autorNombre: autor?['nombre'] as String?,
    );
  }
}

/// Objeto que todavía no existe en el servidor.
class NuevoObjetoDto {
  const NuevoObjetoDto({
    required this.titulo,
    required this.lugar,
    required this.descripcion,
  });

  final String titulo;
  final String lugar;
  final String descripcion;

  Map<String, dynamic> toJson() => {
    'titulo': titulo,
    'lugar': lugar,
    'descripcion': descripcion,
  };
}
```

`NuevoObjetoDto` porta només les tres columnes que tenim permís per a escriure.

## Inserir i actualitzar

`lib/data/services/objetos_supabase_service.dart` (afig estos mètodes)

```dart
  Future<void> crearObjeto(NuevoObjetoDto nuevo) => _cliente
      .from('objetos')
      .insert(nuevo.toJson())
      .timeout(tiempoLimite);

  /// Devuelve `false` si ninguna fila ha cambiado.
  Future<bool> marcarDevuelto(String id) async {
    final filas = await _cliente
        .from('objetos')
        .update({'devuelto': true})
        .eq('id', id)
        .select('id')
        .timeout(tiempoLimite);
    return filas.isNotEmpty;
  }
```

Una actualització que no troba files **no és un error** en SQL: ha anat bé i ha canviat zero files. I les files que RLS no et deixa canviar, per a tu, no existixen. Si no ho comprovàrem, l’aplicació diria «Marcado como devuelto» sense que haguera passat res. Per això demanem amb `.select('id')` les files modificades i mirem si n’hi ha alguna.

:::danger[Un `update` sempre porta filtre]
Sense `.eq('id', id)`, la petició marcaria com a tornats **tots** els objectes del compte. Amb `delete` ocorre el mateix.
:::

`lib/data/repositories/objetos_supabase_repository.dart`

```dart
import '../../domain/models/objeto.dart';
import '../../domain/repositories/objetos_repository.dart';
import '../models/objeto_dto.dart';
import '../services/objetos_supabase_service.dart';

class ObjetosSupabaseRepository implements ObjetosRepository {
  const ObjetosSupabaseRepository(this._servicio);

  final ObjetosSupabaseService _servicio;

  @override
  Future<List<Objeto>> obtenerObjetos() async {
    final dtos = await _servicio.leerObjetos();
    return dtos.map(_aModelo).toList();
  }

  @override
  Future<void> publicar({
    required String titulo,
    required String lugar,
    required String descripcion,
  }) => _servicio.crearObjeto(
    NuevoObjetoDto(titulo: titulo, lugar: lugar, descripcion: descripcion),
  );

  @override
  Future<void> marcarDevuelto(String objetoId) async {
    final cambiado = await _servicio.marcarDevuelto(objetoId);
    if (!cambiado) throw StateError('Ninguna fila ha cambiado');
  }

  Objeto _aModelo(ObjetoDto dto) => Objeto(
    id: dto.id,
    titulo: dto.titulo,
    lugar: dto.lugar,
    descripcion: dto.descripcion,
    devuelto: dto.devuelto,
    publicadoEn: DateTime.parse(dto.publicadoEn).toLocal(),
    autorId: dto.autorId,
    autorNombre: dto.autorNombre,
  );
}
```

### Rebre la fila creada

Ací n’hi ha prou de recarregar el tauler. Si necessites la fila nova, per exemple per a obrir el seu detall amb l’`id` que ha generat el servidor, demana-la en la mateixa petició:

```dart
final fila = await _cliente
    .from('objetos')
    .insert(nuevo.toJson())
    .select('id, titulo')
    .single();
```

`single()` espera exactament una fila. Per a poder tornar-la, el compte necessita també permís de lectura sobre ella.

`StateError` arriba al ViewModel com qualsevol altra fallada, i l’usuari veu «No se ha podido marcar».

## Files privades

El tauler és públic, però moltes dades no ho són: les reserves, les comandes o els missatges de cada persona. Per a eixos casos, la política de lectura també mira el compte, i `anon` no rep cap permís. Per exemple, amb una taula `avisos` que no forma part del projecte:

```sql
grant select on public.avisos to authenticated;

create policy "Cada cuenta ve sus avisos"
on public.avisos for select
to authenticated
using ((select auth.uid()) = usuario_id);
```

L’aplicació pot demanar `.from('avisos').select()` sense filtre i rebrà només els seus. Demanar pel seu `id` un avís d’un altre compte dona el mateix resultat que demanar-ne un que no existix: amb `maybeSingle()`, `null`.

Hi ha una excepció: si el text que busques no té forma d’UUID, PostgreSQL no arriba a buscar i respon amb el codi `22P02`. Quan l’identificador ve d’una adreça que algú pot escriure a mà, convé tractar-lo com a «no existix»:

```dart
Future<AvisoDto?> leerAviso(String id) async {
  try {
    final fila = await _cliente
        .from('avisos')
        .select('id, texto')
        .eq('id', id)
        .maybeSingle();
    return fila == null ? null : AvisoDto.fromJson(fila);
  } on PostgrestException catch (e) {
    if (e.code == '22P02') return null; // no tiene forma de UUID
    rethrow;
  }
}
```

## Dades que viatgen juntes

En [Enviar dades](../../../persistencia/datos-remotos/enviar/#un-element-amb-les-seues-dades-relacionades) vam veure que un element i les dades que només existixen amb ell s’han d’enviar en una petició. Dos `insert` en dos taules són dos peticions. La solució més senzilla és una columna **`jsonb`**, que guarda una llista o un objecte JSON dins de la fila:

```sql
alter table public.pedidos
add column extras jsonb not null default '[]';
```

```dart
await _cliente.from('pedidos').insert({
  'extras': [
    {'nombre': 'Proyector', 'precio_centimos': 1500},
  ],
});
```

En SQL, el JSON s’escriu entre cometes simples, per exemple per a inserir dades inicials. I una regla `check` pot comparar dos columnes de la mateixa fila:

```sql
insert into public.pedidos (extras)
values ('[{"nombre": "Proyector", "precio_centimos": 1500}]');

alter table public.pedidos
add column recogida timestamptz,
add column entrega timestamptz,
add check (entrega > recogida);
```

En llegir `extras`, arriba com a `List<dynamic>` i es convertix igual que les [llistes dins del JSON](../../../persistencia/datos-remotos/consultar/#llistes-dins-del-json). És bona opció quan eixes dades sempre es lligen amb la seua fila. Si calguera buscar o relacionar els extres per separat, els correspondria una taula pròpia.

## Provar

Necessites dos comptes, Ana i Pau. Pots usar dos emuladors o tancar la sessió entre proves.

| Acció | Resultat esperat |
| --- | --- |
| Entrar com a Ana i publicar «Llaves» | Apareixen les primeres, amb «Ana» com a autora. En la taula, `autor_id` és el seu identificador. |
| Entrar com a Pau i lliscar el tauler | Veu les claus, sense el botó **Marcar devuelto**. |
| Com a Ana, marcar les claus | Etiqueta **Devuelto**. Pau la veu en recarregar. |
| Canviar temporalment `final esMio = …` per `final esMio = true;` en `ObjetosPantalla` i, com a Pau, marcar un objecte d’Ana | «No se ha podido marcar», i la fila no canvia. Desfés després el canvi. |
| Afegir temporalment `'autor_id': '<id de Ana>'` a `NuevoObjetoDto.toJson()` i publicar com a Pau | «No se ha podido publicar el objeto»; en la consola, el codi `42501`. Desfés el canvi. |

Les dos últimes proves són les que de veritat comproven els teus permisos: se salten la interfície.

## Activitat: esborrar el que és propi

Permet que cada compte esborre els objectes que ha publicat per error.

1. En SQL, dona permís de `delete` a `authenticated` i escriu una política perquè només arribe a les files pròpies. Necessita `using`, `with check` o les dos?
2. Afig `borrar(String objetoId)` al contracte, al servici i al repositori. Comprova que s’ha esborrat alguna fila.
3. Afig el botó, amb un diàleg de confirmació.

| Acció | Resultat esperat |
| --- | --- |
| Ana esborra un objecte seu | Demana confirmació i desapareix del tauler i de la taula. |
| Pau intenta esborrar-ne un d’Ana, amb `esMio` forçat a `true` | Avís d’error, i l’objecte continua ahí. |

Continua amb [La foto de perfil](../foto-de-perfil/).
