---
title: "Llegir una taula"
sidebar:
  order: 5
---

El tauler eixirà de la base de dades. Ho farem de baix cap amunt: primer la taula, després el permís per a llegir-la i, per últim, el DTO, el servici i el repositori.

## Crear la taula

En el panell, obri **SQL Editor** i executa:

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

Ja coneixes SQL per la [base de dades local](../../../persistencia/base-de-datos/). PostgreSQL és més estricte que SQLite i té més tipus:

| Columna | Què té de nou |
| --- | --- |
| `id uuid … default gen_random_uuid()` | Un **UUID** és un identificador de text pràcticament irrepetible. El genera el servidor, no l’aplicació. |
| `check (char_length(titulo) between 3 and 60)` | Una regla que el servidor comprova sempre, encara que la petició no vinga del nostre formulari. |
| `devuelto boolean` | PostgreSQL sí que té tipus booleà. |
| `publicado_en timestamptz default now()` | Data i hora amb zona horària. La posa el rellotge del servidor, igual per a tots els telèfons. |

Guarda cada fragment de SQL en una carpeta `servidor/` del projecte (`1_objetos.sql`, `2_leer.sql`…). És la documentació de la teua base de dades i et permetrà tornar a crear-la.

## Donar permís per a llegir-la

La taula existix, però l’aplicació encara no pot veure-la. En un projecte nou de Supabase, les taules estan tancades a l’API fins que diem el contrari, i per a obrir-les hi ha **dos permisos diferents**:

1. **`grant`**: què es pot fer amb la taula (consultar, inserir…) i qui pot fer-ho.
2. **Una política RLS**: sobre quines files. **RLS** (*Row Level Security*) és la seguretat per files de PostgreSQL.

«Qui» és un d’estos dos **rols**:

| Rol | Quan s’usa |
| --- | --- |
| `anon` | La petició arriba sense sessió iniciada. |
| `authenticated` | La petició porta el token d’un compte. |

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

- **`enable row level security`** activa el control per files. Des d’eixe moment, sense polítiques no es veu cap fila.
- **`revoke all`** retira qualsevol permís previ. En projectes antics, o amb l’exposició automàtica activada, les taules naixen amb tots els permisos concedits, i els nostres `grant` no limitarien res.
- **`using (true)`** és la condició que ha de complir cada fila. `true` significa «totes»: el tauler és públic.

Quan falta un dels dos permisos, el resultat és diferent. T’estalviarà molt de temps saber reconéixer-ho:

| Què falta | Què rep l’aplicació |
| --- | --- |
| El `grant` | Un error amb el codi `42501`: `permission denied for table objetos`. |
| La política | **Cap error**: una llista buida. |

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

És igual que els de [Consultar dades](../../../persistencia/datos-remotos/consultar/). Les columnes de PostgreSQL s’escriuen amb guions baixos, `publicado_en`, i el DTO les traduïx a l’estil de Dart.

## El servici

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

La consulta es construïx encadenant mètodes, i cada un equival a una part d’una sentència SQL:

| Mètode | SQL |
| --- | --- |
| `.from('objetos')` | `FROM objetos` |
| `.select('id, titulo')` | `SELECT id, titulo` |
| `.eq('devuelto', false)` | `WHERE devuelto = false` |
| `.order('publicado_en', ascending: false)` | `ORDER BY publicado_en DESC` |
| `.limit(20)` | `LIMIT 20` |

- **No hi ha `jsonDecode` ni `statusCode`.** El paquet els gestiona: torna una llista de mapes o llança una `PostgrestException` amb el codi i el missatge del servidor.
- **Demanem les columnes pel seu nom.** Amb `.select()` arribarien totes, també les que s’afigen en el futur.
- **El temps límit continua sent cosa nostra**, i continua estant en el servici.

## El repositori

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

- **`.toLocal()`** convertix la data del servidor, que arriba en hora universal, a l’hora del telèfon.
- **`UnimplementedError`** marca el que falta. Fins a [Escriure amb permisos](../escribir-con-permisos/), publicar mostrarà l’avís d’error.

## Connectar el tauler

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

Els comptes continuen en memòria; el tauler ja no. Ni `ObjetosViewModel` ni les pantalles han canviat.

## Provar

| Acció | Resultat esperat |
| --- | --- |
| Obrir l’aplicació | Els dos objectes, tots dos de Conserjería. |
| En el panell, **Table Editor → objetos**, afegir una fila i lliscar el tauler cap avall | Apareix l’objecte nou. |
| Activar el mode avió i obrir l’aplicació | L’error amb **Reintentar**, com a molt als 10 segons. |
| Executar `drop policy "Cualquiera ve los objetos" on public.objetos;` i recarregar | «No hay ningún objeto en el tablón.» i cap error. |
| Executar a més `revoke select on public.objetos from anon;` i reiniciar l’aplicació | L’error amb **Reintentar**; en la consola, el codi `42501`. |

Per a desfer les dos últimes proves, torna a executar el `grant` i el `create policy` de `2_leer.sql`.

## Activitat: només el pendent

Afig a la barra superior del tauler un interruptor **Solo sin devolver**.

1. Afig al contracte `obtenerObjetos({bool soloPendientes = false})`.
2. En el servici, aplica el filtre **en la consulta**, no sobre la llista ja rebuda. Els filtres van després de `.select()` i abans de `.order()`.
3. Marca un objecte com a tornat des de Table Editor per a provar-ho.

| Acció | Resultat esperat |
| --- | --- |
| Activar l’interruptor | Desapareix l’objecte tornat. |
| Desactivar-lo | Torna a aparéixer. |

Per què és millor filtrar en el servidor si el tauler arribara a tindre milers d’objectes?

Continua amb [Comptes i sessió](../cuentas-y-sesion/).
