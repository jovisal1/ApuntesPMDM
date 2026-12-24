---
title: "Leer una tabla"
sidebar:
  order: 5
---

El tablón va a salir de la base de datos. Lo haremos de abajo arriba: primero la tabla, luego el permiso para leerla y, por último, el DTO, el servicio y el repositorio.

## Crear la tabla

En el panel, abre **SQL Editor** y ejecuta:

`servidor/1_objetos.sql`

```sql
-- La tabla
create table public.objetos (
  id uuid primary key default gen_random_uuid(),
  titulo text not null check (char_length(titulo) between 3 and 60),
  lugar text not null check (char_length(lugar) between 1 and 60),
  descripcion text not null default '',
  devuelto boolean not null default false,
  publicado_en timestamptz not null default now()
);

-- Datos de ejemplo
insert into public.objetos (titulo, lugar, descripcion) values
  ('Paraguas negro', 'Entrada principal', 'Tiene el mango de madera.'),
  ('Calculadora científica', 'Aula 12', 'Estaba debajo de una mesa.');
```

Ya conoces SQL por la [base de datos local](../../../persistencia/base-de-datos/). PostgreSQL es más estricto que SQLite y tiene más tipos:

| Columna | Qué tiene de nuevo |
| --- | --- |
| `id uuid … default gen_random_uuid()` | Un **UUID** es un identificador de texto prácticamente irrepetible. Lo genera el servidor, no la aplicación. |
| `check (char_length(titulo) between 3 and 60)` | Una regla que el servidor comprueba siempre, aunque la petición no venga de nuestro formulario. |
| `devuelto boolean` | PostgreSQL sí tiene tipo booleano. |
| `publicado_en timestamptz default now()` | Fecha y hora con zona horaria. La pone el reloj del servidor, igual para todos los teléfonos. |

Guarda cada fragmento de SQL en una carpeta `servidor/` del proyecto (`1_objetos.sql`, `2_leer.sql`…). Es la documentación de tu base de datos y te permitirá volver a crearla.

## Dar permiso para leerla

La tabla existe, pero la aplicación todavía no puede verla. En un proyecto nuevo de Supabase, las tablas están cerradas a la API hasta que decimos lo contrario, y para abrirlas hay **dos permisos distintos**:

1. **`grant`**: qué puede hacerse con la tabla (consultar, insertar…) y quién puede.
2. **Una política RLS**: sobre qué filas. **RLS** (*Row Level Security*) es la seguridad por filas de PostgreSQL.

«Quién» es uno de estos dos **roles**:

| Rol | Cuándo se usa |
| --- | --- |
| `anon` | La petición llega sin sesión iniciada. |
| `authenticated` | La petición lleva el token de una cuenta. |

`servidor/2_leer.sql`

```sql
-- Activa la seguridad por filas
alter table public.objetos enable row level security;

-- Parte de cero: retira los permisos que pudiera tener
revoke all on public.objetos from anon, authenticated;

-- Permiso sobre la tabla: se puede consultar
grant select on public.objetos to anon, authenticated;

-- Regla sobre las filas: se ven todas
create policy "Cualquiera ve los objetos"
on public.objetos for select
to anon, authenticated
using (true);
```

- **`enable row level security`** activa el control por filas. Desde ese momento, sin políticas no se ve ninguna fila.
- **`revoke all`** retira cualquier permiso previo. En proyectos antiguos, o con la exposición automática activada, las tablas nacen con todos los permisos concedidos, y nuestros `grant` no limitarían nada.
- **`using (true)`** es la condición que debe cumplir cada fila. `true` significa «todas»: el tablón es público.

Cuando falta uno de los dos permisos, el resultado es diferente. Te ahorrará mucho tiempo saber reconocerlo:

| Qué falta | Qué recibe la aplicación |
| --- | --- |
| El `grant` | Un error con el código `42501`: `permission denied for table objetos`. |
| La política | **Ningún error**: una lista vacía. |

## El DTO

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
  });

  final String id;
  final String titulo;
  final String lugar;
  final String descripcion;
  final bool devuelto;

  /// Fecha en formato ISO 8601, tal como llega del servidor.
  final String publicadoEn;

  factory ObjetoDto.fromJson(Map<String, dynamic> json) => ObjetoDto(
    id: json['id'] as String,
    titulo: json['titulo'] as String,
    lugar: json['lugar'] as String,
    descripcion: json['descripcion'] as String,
    devuelto: json['devuelto'] as bool,
    publicadoEn: json['publicado_en'] as String,
  );
}
```

Es igual que los de [Consultar datos](../../../persistencia/datos-remotos/consultar/). Las columnas de PostgreSQL se escriben con guiones bajos, `publicado_en`, y el DTO las traduce al estilo de Dart.

## El servicio

`lib/data/services/objetos_supabase_service.dart`

```dart
import 'package:supabase_flutter/supabase_flutter.dart';
import '../models/objeto_dto.dart';
import 'supabase_config.dart';

class ObjetosSupabaseService {
  const ObjetosSupabaseService(this._cliente);

  final SupabaseClient _cliente;

  Future<List<ObjetoDto>> leerObjetos() async {
    final filas = await _cliente
        .from('objetos')
        .select('id, titulo, lugar, descripcion, devuelto, publicado_en')
        .order('publicado_en', ascending: false)
        .timeout(tiempoLimite);
    return [for (final fila in filas) ObjetoDto.fromJson(fila)];
  }
}
```

La consulta se construye encadenando métodos, y cada uno equivale a una parte de una sentencia SQL:

| Método | SQL |
| --- | --- |
| `.from('objetos')` | `FROM objetos` |
| `.select('id, titulo')` | `SELECT id, titulo` |
| `.eq('devuelto', false)` | `WHERE devuelto = false` |
| `.order('publicado_en', ascending: false)` | `ORDER BY publicado_en DESC` |
| `.limit(20)` | `LIMIT 20` |

- **No hay `jsonDecode` ni `statusCode`.** El paquete los gestiona: devuelve una lista de mapas o lanza una `PostgrestException` con el código y el mensaje del servidor.
- **Pedimos las columnas por su nombre.** Con `.select()` llegarían todas, también las que se añadan en el futuro.
- **El tiempo límite sigue siendo cosa nuestra**, y sigue estando en el servicio.

## El repositorio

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
  }) => throw UnimplementedError('Pendiente: Escribir con permisos');

  @override
  Future<void> marcarDevuelto(String objetoId) =>
      throw UnimplementedError('Pendiente: Escribir con permisos');

  Objeto _aModelo(ObjetoDto dto) => Objeto(
    id: dto.id,
    titulo: dto.titulo,
    lugar: dto.lugar,
    descripcion: dto.descripcion,
    devuelto: dto.devuelto,
    publicadoEn: DateTime.parse(dto.publicadoEn).toLocal(),
  );
}
```

- **`.toLocal()`** convierte la fecha del servidor, que llega en hora universal, a la hora del teléfono.
- **`UnimplementedError`** marca lo que falta. Hasta [Escribir con permisos](../escribir-con-permisos/), publicar mostrará el aviso de error.

## Conectar el tablón

`lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';
import 'data/repositories/cuentas_memoria_repository.dart';
import 'data/repositories/objetos_supabase_repository.dart';
import 'data/services/memoria_service.dart';
import 'data/services/objetos_supabase_service.dart';
import 'data/services/supabase_config.dart';
import 'ui/core/app_router.dart';
import 'ui/core/view_models/sesion_viewmodel.dart';
import 'ui/objetos/view_models/objetos_viewmodel.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Supabase.initialize(
    url: urlSupabase,
    publishableKey: clavePublicaSupabase,
  );
  final cliente = Supabase.instance.client;

  final sesion = SesionViewModel(CuentasMemoriaRepository(MemoriaService()));
  final objetos = ObjetosViewModel(
    ObjetosSupabaseRepository(ObjetosSupabaseService(cliente)),
  );
  final router = crearRouter(sesion: sesion, objetos: objetos);
  runApp(
    MaterialApp.router(
      debugShowCheckedModeBanner: false,
      title: 'Objetos perdidos',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
      ),
      routerConfig: router,
    ),
  );
  sesion.restaurar();
  objetos.cargar();
}
```

Las cuentas siguen en memoria; el tablón ya no. Ni `ObjetosViewModel` ni las pantallas han cambiado.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Abrir la aplicación | Los dos objetos, los dos de Conserjería. |
| En el panel, **Table Editor → objetos**, añadir una fila y deslizar el tablón hacia abajo | Aparece el objeto nuevo. |
| Activar el modo avión y abrir la aplicación | El error con **Reintentar**, como mucho a los 10 segundos. |
| Ejecutar `drop policy "Cualquiera ve los objetos" on public.objetos;` y recargar | «No hay ningún objeto en el tablón.» y ningún error. |
| Ejecutar además `revoke select on public.objetos from anon;` y reiniciar la aplicación | El error con **Reintentar**; en la consola, el código `42501`. |

Para deshacer las dos últimas pruebas, vuelve a ejecutar el `grant` y el `create policy` de `2_leer.sql`.

## Actividad: solo lo pendiente

Añade a la barra superior del tablón un interruptor **Solo sin devolver**.

1. Añade al contrato `obtenerObjetos({bool soloPendientes = false})`.
2. En el servicio, aplica el filtro **en la consulta**, no sobre la lista ya recibida. Los filtros van después de `.select()` y antes de `.order()`.
3. Marca un objeto como devuelto desde Table Editor para probarlo.

| Acción | Resultado esperado |
| --- | --- |
| Activar el interruptor | Desaparece el objeto devuelto. |
| Desactivarlo | Vuelve a aparecer. |

¿Por qué es mejor filtrar en el servidor si el tablón llegara a tener miles de objetos?

Continúa con [Cuentas y sesión](../cuentas-y-sesion/).
