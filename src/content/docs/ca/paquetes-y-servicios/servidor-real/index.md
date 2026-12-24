---
title: "Un servidor real"
description: "Base de dades, comptes d’usuari, permisos i fitxers amb Supabase en l’aplicació Objetos perdidos."
sidebar:
  label: "Introducció"
  order: 1
---

En [Dades remotes](../../persistencia/datos-remotos/) vam usar json-server, un servidor de proves que s’executa en el teu ordinador. És perfecte per a aprendre a fer peticions, però no servix per a una aplicació de veritat: només funciona amb el teu ordinador encés, no sap qui fa cada petició i qualsevol pot llegir-ho i esborrar-ho tot.

En este apartat usarem **Supabase**, un servici en el núvol que ens dona un servidor amb tot això resolt. A canvi, apareix una tasca nova: decidir **qui pot fer què**.

## L’aplicació: Objetos perdidos

Construirem **Objetos perdidos**, el tauler de l’institut. Qualsevol pot veure què s’ha trobat, sense compte. Qui troba alguna cosa entra amb el seu compte i la publica. Quan apareix l’amo, qui la va publicar la marca com a tornada.

És un projecte nou. La seua versió de partida guarda les dades en memòria i, pas a pas, les portarem a Supabase.

## Què oferix Supabase

| Peça | Per a què servix | En Objetos perdidos |
| --- | --- | --- |
| **Base de dades** PostgreSQL | Taules relacionades, amb SQL | Els objectes i els perfils |
| **API de dades** | Llegir i escriure les taules per HTTPS | El que usa l’aplicació |
| **Auth** | Comptes, contrasenyes i sessions | Entrar i crear un compte, també amb Google |
| **Storage** | Guardar fitxers | Les fotos de perfil |

![Arquitectura amb Supabase: en el telèfon, la pantalla usa el ViewModel, este el repositori i este el servici. El servici envia per HTTPS la clau pública i el token de la sessió a tres peces de Supabase: Auth, l’API de dades i Storage. L’API de dades i Storage passen pels permisos abans d’arribar a la base de dades i als fitxers.](../../../../../assets/paquetes-y-servicios/arquitectura-ca.svg)

L’aplicació parla **directament** amb la base de dades a través de l’API: no hi ha enmig un programa nostre que revise les peticions. Per això els permisos s’escriuen en la mateixa base de dades, i són la part més important de l’apartat.

## Què canvia respecte a json-server

| | json-server | Supabase |
| --- | --- | --- |
| On està | En el teu ordinador | En el núvol, sempre amb la mateixa adreça |
| Dades | Un fitxer JSON sense regles | Taules amb tipus i restriccions |
| Qui fa la petició | No ho sap | Ho sap pel token de la sessió |
| Què es permet | Tot | El que diguen els permisos |
| En l’aplicació | Paquet `http` i adreces | Paquet `supabase_flutter` i mètodes |

Els contractes dels repositoris, els ViewModels i les pantalles continuaran igual, excepte en afegir la foto de perfil i l’accés social, que són funcions noves.

## Com treballarem

1. **[El projecte Objetos perdidos](./proyecto/).** Domini, dades en memòria i sessió de la versió de partida.
2. **[Pantalles i rutes](./pantallas/).** La interfície completa, per a no tornar a preocupar-nos-en.
3. **[Preparar Supabase](./preparar-supabase/).** Crear el projecte en el núvol i connectar l’aplicació.
4. **[Llegir una taula](./leer-una-tabla/).** Crear `objetos` amb SQL, donar permís de lectura i mostrar-la.
5. **[Comptes i sessió](./cuentas-y-sesion/).** Registre i accés amb contrasenya, perfils i sessió recordada.
6. **[Escriure amb permisos](./escribir-con-permisos/).** Publicar i marcar com a tornat, cada compte només el que és seu.
7. **[La foto de perfil](./foto-de-perfil/).** Triar una imatge i guardar-la en Storage.
8. **[Accés social](./acceso-social/).** Entrar amb un compte de Google, sense contrasenya nova.
9. **[Errors habituals i comprovacions](./comprobaciones/).** El que sol fallar i com provar-ho.

Quasi totes les pàgines acaben amb una **activitat** breu. No necessites haver-la fet per a continuar amb la següent.

Comença per [El projecte Objetos perdidos](./proyecto/).
