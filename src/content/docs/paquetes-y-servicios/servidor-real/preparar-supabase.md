---
title: "Preparar Supabase"
sidebar:
  order: 4
---

Vamos a crear el servidor y a conectar la aplicación con él. Al terminar esta página, la aplicación se verá igual que antes, pero ya sabrá a qué proyecto conectarse.

## Crear el proyecto en la nube

1. Entra en [supabase.com](https://supabase.com/) y crea una cuenta.
2. Crea un proyecto llamado `objetos-perdidos`. Elige una región europea: cuanto más cerca, menos tarda cada petición.
3. Genera la contraseña de la base de datos y guárdala en un gestor de contraseñas. La aplicación **no** la usará nunca.
4. Si el formulario ofrece **Automatically expose new tables**, déjalo desactivado. Decidiremos nosotros qué tablas ve la aplicación.
5. Espera a que el proyecto termine de crearse.

:::caution[El plan gratuito se pausa]
El plan gratuito permite dos proyectos activos y pausa los que pasan una semana sin usarse. Los datos se conservan durante un año: entra en el panel y pulsa **Resume project**. Hazlo con tiempo antes de una clase o de una entrega.
:::

## Desactivar la confirmación del correo

Por defecto, quien crea una cuenta tiene que pulsar un enlace que recibe por correo. El servicio de correo incluido en Supabase es solo para pruebas: envía muy pocos mensajes por hora y únicamente a los miembros del proyecto. Para practicar, desactívalo en **Authentication → Sign In / Providers → Email → Confirm email**.

Una aplicación publicada debería tener la confirmación activada y un servicio de correo propio. Sin ella, cualquiera puede registrarse con un correo que no es suyo.

## Las dos claves

Pulsa **Connect** en la barra superior del panel. Necesitas dos datos: la **URL del proyecto** y la **clave pública** (*publishable key*). En **Settings → API Keys** verás que hay otra:

| Clave | Empieza por | Qué permite | Dónde va |
| --- | --- | --- | --- |
| **Pública** | `sb_publishable_` | Solo lo que digan los permisos | En la aplicación |
| **Secreta** | `sb_secret_` | Todo, saltándose los permisos por filas | Solo en un servidor propio |

La clave pública identifica el proyecto, no a una persona. Es como la dirección de un edificio: saberla permite llegar a la puerta, no entrar en los pisos. La secreta es la llave maestra.

En tutoriales antiguos verás las claves `anon` y `service_role`. Son las versiones anteriores de la pública y la secreta.

## Conectar la aplicación

```bash
flutter pub add supabase_flutter
```

Este paquete incluye código nativo, así que después de instalarlo detén la aplicación y vuelve a ejecutar `flutter run`.

`lib/data/services/supabase_config.dart`

```dart
// Datos de conexión de tu proyecto: cópialos del diálogo Connect.
const urlSupabase = 'https://TU_PROYECTO.supabase.co';

/// Clave pública. La clave secreta (sb_secret_…) nunca va en la aplicación.
const clavePublicaSupabase = 'sb_publishable_TU_CLAVE';

/// Tiempo máximo de espera de cada petición.
const tiempoLimite = Duration(seconds: 10);
```

Sustituye los dos valores por los tuyos. Están en un único lugar, como la dirección de json-server, y puedes subirlos al repositorio porque los dos son públicos.

`lib/main.dart` (fragmento; añade las importaciones de `supabase_flutter` y `supabase_config.dart`)

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Supabase.initialize(
    url: urlSupabase,
    publishableKey: clavePublicaSupabase,
  );

  final memoria = MemoriaService();
  // ... el resto, como antes
}
```

- **`Supabase.initialize`** prepara el cliente y recupera la sesión que hubiera guardada. Se espera antes de `runApp` porque todo lo demás depende de él.
- **`Supabase.instance.client`** será el objeto con el que hagamos las peticiones. Lo usaremos solo en `main`, para pasárselo a los servicios.

## Probar

| Acción | Resultado esperado |
| --- | --- |
| Ejecutar la aplicación | Funciona igual que antes, con los datos en memoria. |
| Mirar la consola | No hay errores de Supabase. |

Todavía no hemos hecho ninguna petición, así que una URL mal copiada no fallará hasta la página siguiente.

Continúa con [Leer una tabla](../leer-una-tabla/).
