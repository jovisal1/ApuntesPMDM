---
title: "Escribir con permisos"
sidebar:
  order: 7
---

El servidor ya sabe quién hace cada petición. Ahora podemos permitir que las cuentas publiquen objetos y los marquen como devueltos, con dos reglas: **nadie publica en nombre de otro** y **cada cuenta solo cambia lo suyo**.

## Por qué no basta con la aplicación

Nuestra pantalla solo enseña **Marcar devuelto** en los objetos propios. Pero la URL y la clave pública están dentro del APK, y con ellas cualquiera puede enviar peticiones sin usar nuestra aplicación. Las validaciones y los botones ocultos ayudan al usuario; las reglas que protegen los datos tienen que estar en el servidor.

![Dos controles antes de escribir: la petición llega con el token de Ana. Primero grant comprueba si su rol puede actualizar la columna devuelto; si no, error 42501. Después la política RLS comprueba si autor_id es la cuenta del token; si no coincide, no cambia ninguna fila y no hay error. Si pasa los dos, la fila cambia.](../../../../assets/paquetes-y-servicios/permisos-es.svg)

## Los permisos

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

- **`auth.uid()`** devuelve el identificador de la cuenta que hace la petición, leído de su token. La aplicación no puede falsificarlo.
- **`default auth.uid()`** rellena el autor. La aplicación ni siquiera lo envía. Los objetos que ya existían se quedan con `null`: son los de conserjería.
- **`grant insert (titulo, lugar, descripcion)`** da permiso sobre esas columnas y no sobre las demás. Una petición que intente escribir `autor_id` o `publicado_en` recibe un error.
- **`grant update (devuelto)`** deja cambiar solo esa columna. Ni siquiera el autor puede modificar el título.
- **`references public.perfiles`** relaciona las dos tablas y nos permitirá pedir el nombre del autor.

Las políticas usan dos condiciones que se confunden con facilidad:

| Condición | Qué comprueba | Se usa en |
| --- | --- | --- |
| `using` | Las filas que **ya existen**: cuáles puede ver o cambiar | `select`, `update`, `delete` |
| `with check` | La fila **como quedaría** después de escribir | `insert`, `update` |

Escribimos `(select auth.uid())` entre paréntesis para que PostgreSQL calcule el valor una vez y no una por fila.

## El nombre del autor

Al relacionar las tablas, una sola consulta puede traer cada objeto con los datos de su autor:

`lib/data/services/objetos_supabase_service.dart` (en `leerObjetos`)

```dart
        .select(
          'id, titulo, lugar, descripcion, devuelto, publicado_en, '
          'autor_id, autor:perfiles(nombre)',
        )
```

`autor:perfiles(nombre)` significa «sigue la relación con `perfiles`, trae `nombre` y llámalo `autor`». En el JSON llega como un objeto dentro de otro, o `null` si no hay autor:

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

`NuevoObjetoDto` lleva solo las tres columnas que tenemos permiso para escribir.

## Insertar y actualizar

`lib/data/services/objetos_supabase_service.dart` (añade estos métodos)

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

Una actualización que no encuentra filas **no es un error** en SQL: ha ido bien y ha cambiado cero filas. Y las filas que RLS no te deja cambiar, para ti, no existen. Si no lo comprobáramos, la aplicación diría «Marcado como devuelto» sin que hubiera pasado nada. Por eso pedimos con `.select('id')` las filas modificadas y miramos si hay alguna.

:::danger[Un `update` siempre lleva filtro]
Sin `.eq('id', id)`, la petición marcaría como devueltos **todos** los objetos de la cuenta. Con `delete` ocurre lo mismo.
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

### Recibir la fila creada

Aquí nos basta con recargar el tablón. Si necesitas la fila nueva, por ejemplo para abrir su detalle con el `id` que ha generado el servidor, pídela en la misma petición:

```dart
final fila = await _cliente
    .from('objetos')
    .insert(nuevo.toJson())
    .select('id, titulo')
    .single();
```

`single()` espera exactamente una fila. Para poder devolverla, la cuenta necesita también permiso de lectura sobre ella.

`StateError` llega al ViewModel como cualquier otro fallo, y el usuario ve «No se ha podido marcar».

## Filas privadas

El tablón es público, pero muchos datos no lo son: las reservas, los pedidos o los mensajes de cada persona. Para esos casos, la política de lectura también mira la cuenta, y `anon` no recibe ningún permiso. Por ejemplo, con una tabla `avisos` que no forma parte del proyecto:

```sql
grant select on public.avisos to authenticated;

create policy "Cada cuenta ve sus avisos"
on public.avisos for select
to authenticated
using ((select auth.uid()) = usuario_id);
```

La aplicación puede pedir `.from('avisos').select()` sin filtro y recibirá solo los suyos. Pedir por su `id` un aviso ajeno da el mismo resultado que pedir uno que no existe: con `maybeSingle()`, `null`.

Hay una excepción: si el texto que buscas no tiene forma de UUID, PostgreSQL no llega a buscar y responde con el código `22P02`. Cuando el identificador viene de una dirección que alguien puede escribir a mano, conviene tratarlo como «no existe»:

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

## Datos que viajan juntos

En [Enviar datos](../../../persistencia/datos-remotos/enviar/#un-elemento-con-sus-datos-relacionados) vimos que un elemento y los datos que solo existen con él deben enviarse en una petición. Dos `insert` en dos tablas son dos peticiones. La solución más sencilla es una columna **`jsonb`**, que guarda una lista o un objeto JSON dentro de la fila:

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

En SQL, el JSON se escribe entre comillas simples, por ejemplo para insertar datos iniciales. Y una regla `check` puede comparar dos columnas de la misma fila:

```sql
insert into public.pedidos (extras)
values ('[{"nombre": "Proyector", "precio_centimos": 1500}]');

alter table public.pedidos
add column recogida timestamptz,
add column entrega timestamptz,
add check (entrega > recogida);
```

Al leer `extras`, llega como `List<dynamic>` y se convierte igual que las [listas dentro del JSON](../../../persistencia/datos-remotos/consultar/#listas-dentro-del-json). Es buena opción cuando esos datos siempre se leen con su fila. Si hubiera que buscar o relacionar los extras por separado, les correspondería una tabla propia.

## Probar

Necesitas dos cuentas, Ana y Pau. Puedes usar dos emuladores o cerrar sesión entre pruebas.

| Acción | Resultado esperado |
| --- | --- |
| Entrar como Ana y publicar «Llaves» | Aparecen las primeras, con «Ana» como autora. En la tabla, `autor_id` es su identificador. |
| Entrar como Pau y deslizar el tablón | Ve las llaves, sin el botón **Marcar devuelto**. |
| Como Ana, marcar las llaves | Etiqueta **Devuelto**. Pau la ve al recargar. |
| Cambiar temporalmente `final esMio = …` por `final esMio = true;` en `ObjetosPantalla` y, como Pau, marcar un objeto de Ana | «No se ha podido marcar», y la fila no cambia. Deshaz después el cambio. |
| Añadir temporalmente `'autor_id': '<id de Ana>'` a `NuevoObjetoDto.toJson()` y publicar como Pau | «No se ha podido publicar el objeto»; en la consola, el código `42501`. Deshaz el cambio. |

Las dos últimas pruebas son las que de verdad comprueban tus permisos: se saltan la interfaz.

## Actividad: borrar lo propio

Permite que cada cuenta borre los objetos que ha publicado por error.

1. En SQL, da permiso de `delete` a `authenticated` y escribe una política para que solo alcance a las filas propias. ¿Necesita `using`, `with check` o las dos?
2. Añade `borrar(String objetoId)` al contrato, al servicio y al repositorio. Comprueba que se ha borrado alguna fila.
3. Añade el botón, con un diálogo de confirmación.

| Acción | Resultado esperado |
| --- | --- |
| Ana borra un objeto suyo | Pide confirmación y desaparece del tablón y de la tabla. |
| Pau intenta borrar uno de Ana, con `esMio` forzado a `true` | Aviso de error, y el objeto sigue ahí. |

Continúa con [La foto de perfil](../foto-de-perfil/).
