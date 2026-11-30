---
title: "Dades sensibles"
sidebar:
  label: "Introducció"
  order: 1
---

Algunes dades no han de quedar a la vista de qualsevol que accedisca als fitxers del dispositiu o a una còpia de seguretat: l’identificador d’una sessió, un token d’accés a un servidor o una clau d’una API. Són **dades sensibles**, i no es guarden en preferències.

Seguint amb la comparació anterior: les preferències són notes adhesives en el monitor; les dades sensibles van en una **caixa forta**. S’hi guarda poc i s’obri només quan cal, però qui s’emporte l’ordinador no pot llegir el que hi ha dins.

## Per què no usar preferències

`shared_preferences` guarda els valors **sense xifrar**. En Android, per exemple, acaben en un fitxer sense xifrar dins de la carpeta de l’aplicació. Amb un dispositiu amb permisos d’administrador, una còpia de seguretat o una eina de depuració, eixe fitxer es pot llegir.

El paquet **`flutter_secure_storage`** guarda els valors xifrats amb els mecanismes del sistema operatiu:

| Plataforma | On es guarda |
| --- | --- |
| Android | Xifrat amb una clau de l’Android Keystore |
| iOS i macOS | Keychain |
| Web | Emmagatzematge del navegador xifrat amb WebCrypto; menys protegit que en el mòbil |

El seu ús és paregut al de les preferències: claus de text i valors de text. Només admet `String`, així que els altres tipus es convertixen en guardar i en llegir.

## Què guardar i què no

| Guarda-ho en l’emmagatzematge segur | No ho guardes enlloc del dispositiu |
| --- | --- |
| Identificador de la sessió iniciada | Contrasenyes de l’usuari |
| Token d’accés o de refresc d’un servidor | Dades bancàries o de documents d’identitat |
| Claus que l’aplicació necessita per a un servici | Informació que no necessites perquè l’aplicació funcione |

:::caution[Guardar no és autenticar]
Recordar l’identificador d’un usuari permet **restaurar** la seua sessió, però no demostra qui és. En el nostre catàleg l’accés és de demostració, amb nom i correu. En una aplicació real, el servidor comprovaria les credencials i tornaria un token, i eixe token és el que es guardaria ací.
:::

## Instal·lació

```bash
flutter pub add flutter_secure_storage
```

:::caution[Torna a executar l’aplicació]
Este paquet inclou codi natiu d’Android i iOS. Després d’instal·lar-lo, atura l’aplicació i torna a executar `flutter run`: ni hot reload ni hot restart carreguen eixe codi, i la primera crida fallaria amb `MissingPluginException`.
:::

Si en compilar per a Android apareix un error que indica que el `minSdkVersion` és massa baix, puja’l en `android/app/build.gradle` (o `build.gradle.kts`) al valor que indique el missatge.

## L’exemple d’este apartat

Farem que **Mi cuenta protegida** recorde la sessió: si l’usuari inicia sessió i tanca l’aplicació, en tornar-la a obrir continuarà dins fins que polse **Cerrar sesión**.

Fitxers d’este apartat:

```text
lib/
  main.dart                                          ← restaura la sessió en arrancar
  data/services/sesion_guardada_service.dart         ← nou
  data/repositories/sesion_segura_repository.dart    ← nou
  domain/repositories/sesion_repository.dart         ← nou
  domain/repositories/inscripciones_repository.dart  ← buscarUsuarioPorId
  data/repositories/inscripciones_local_repository.dart
  ui/core/view_models/sesion_viewmodel.dart
  ui/core/redireccion_sesion.dart                    ← espera la sessió
  ui/core/ui/cargando_pantalla.dart                  ← nou
  ui/core/app_router.dart                            ← ruta /cargando
```

## Com treballarem

1. **[Guardar en l’emmagatzematge segur](./almacenamiento-seguro/).** Un servici que escriu, llig i esborra les dades de la sessió.
2. **[Recordar la sessió](./recordar-la-sesion/).** Un repositori que reconstruïx la sessió i un `SesionViewModel` que la restaura en arrancar.
3. **[Una pantalla de càrrega en arrancar](./pantalla-de-carga/).** L’aplicació arranca de seguida i el router espera a saber si hi ha sessió.

Comença per [Guardar en l’emmagatzematge segur](./almacenamiento-seguro/).
