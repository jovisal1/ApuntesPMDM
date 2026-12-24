---
title: "Projecte Integrador"
description: "Projecte de PMDM per a aplicar els coneixements de l’assignatura amb una aplicació de reserva d’espais."
sidebar:
  label: "Introducció"
  order: 1
---

En el projecte integrador de PMDM desenvoluparàs una aplicació de reserva d’espais per a reunions, celebracions, tallers i altres activitats. Al llarg del curs ampliaràs la mateixa aplicació per a aplicar els continguts de l’assignatura i relacionar-los entre si.

L’aplicació ha d’acompanyar l’usuari des de la cerca d’un espai fins a la consulta de les seues reserves. Per a triar un local, necessita conéixer-ne la ubicació, l’aforament, l’equipament, les condicions d’ús i el preu. Durant el recorregut ha de quedar clar quin espai ha seleccionat, quins servicis ha triat i quin és l’import de la reserva.

## Com treballarem

Cada entrega partix del treball anterior i incorpora funcionalitats noves. Començaràs amb pantalles i dades locals; després afegiràs formularis, validació i una navegació més completa. Organitza el codi per a poder ampliar l’aplicació sense duplicar dades ni refer les pantalles en cada fase.

Separaràs les responsabilitats de presentació, domini i dades. També crearàs components per als elements visuals que es repetisquen, seguint el treball del catàleg de widgets. L’objectiu és que pugues explicar com es relacionen les dades, què fa cada part del codi i com respon l’aplicació a les accions de l’usuari.

Pots triar el nom, la identitat visual i la distribució de les pantalles. Les imatges i propostes de disseny servixen d’orientació. La teua solució ha de respectar els requisits de cada entrega i mantindre una aparença coherent en tota l’aplicació.

## Entregues del projecte

| Entrega | Treball principal |
| --- | --- |
| [Primera entrega](./entrega-1/) | Construir almenys set pantalles connectades, representar les dades amb models i obtindre-les mitjançant DTO, un servici local i repositoris. |
| [Segona entrega](./entrega-2/) | Configurar rutes amb `go_router` i desenvolupar els formularis d’accés, registre i reserva, amb validació, revisió i creació de reserves en memòria. |
| [Tercera entrega](./entrega-3/) | Obtindre i guardar espais, usuaris i reserves en una API amb json-server; guardar en el dispositiu els recordatoris (SQLite), les preferències i la sessió; i mostrar els estats de càrrega, buit i error. |
| [Quarta entrega](./entrega-4/) | Substituir json-server per Supabase: taules amb permisos en el servidor, comptes amb contrasenya o accés social, sessió segura i imatge de perfil. |

Consulta l’enunciat i els apartats de l’entrega que estigues desenvolupant. Allí trobaràs els requisits de les pantalles, els recorreguts que han de funcionar i les ampliacions opcionals.
