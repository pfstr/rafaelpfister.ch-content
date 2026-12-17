---
title: "Proofpoint Essentials diciembre de 2026: límite para Archive Import y cinco correcciones"
navTitle: "Proofpoint Essentials 14.12.2026"
description: "La versión de Proofpoint Essentials del 14 de diciembre de 2026 limita los archivos EML individuales en Archive Import a 375 MB y corrige cinco errores, entre ellos problemas con Release & Approve y la fecha de caducidad de Azure Client Secret. No se requiere ninguna acción para la versión en sí; el permiso de Graph Mail-Advanced.ReadWrite.All de la versión de noviembre debe seguir añadiéndose antes de fin de año."
date: "2026-12-14"
kategorie: "Proofpoint"
timeToRead: "3 min de lectura"
themen:
  - proofpoint
  - microsoft-365-exchange
produkte:
  - "proofpoint-essentials"
  - "proofpoint-releases"
  - "exchange-online"
  - "entra"
protokolle:
  - "releases"
  - "apis"
slug: "proofpoint-essentials-diciembre-de-2026-limite-para-archive-import-y-cinco-correcciones"
translationId: article-4ca94bfdde66871d
translationOf: proofpoint-essentials-dezember-2026
url: https://rafaelpfister.ch/es/blog/proofpoint-essentials-diciembre-de-2026-limite-para-archive-import-y-cinco-correcciones
translationSourceHash: 131f5ca6acce0b589447f742fe8c1e59fe21038eb0f3a889142e8217b52af995
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T13:26:40.486Z
translationReview: automatic
---

# Proofpoint Essentials diciembre de 2026: límite para Archive Import y cinco correcciones

Proofpoint publicó el 14 de diciembre de 2026 las notas de la versión de Proofpoint Essentials, el servicio en la nube de seguridad del correo electrónico para pequeñas y medianas empresas. Según Proofpoint, la versión estará disponible para todos los clientes hasta el 18 de diciembre de 2026 y no requiere ninguna acción. Introduce un límite de tamaño de 375 MB por archivo EML en Archive Import y corrige cinco errores, entre ellos uno por el que las acciones masivas con Release & Approve podían añadir erróneamente direcciones del propio dominio a la Safe Senders List. Las notas de la versión no mencionan correcciones de seguridad con CVE. La versión está dirigida a administradores y socios que gestionan Proofpoint Essentials; no afecta a los operadores de Proofpoint Protection Server (PPS, local). Sigue pendiente el cambio de la versión del 12 de noviembre de 2026, descrito en el artículo sobre [Proofpoint Essentials noviembre de 2026](/blog/proofpoint-essentials-november-2026): One-Click Message Pull y Automatic Remediation requieren a partir del 1 de enero de 2027 el permiso de Microsoft Graph `Mail-Advanced.ReadWrite.All`.

## Versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| Versión del 14 de diciembre de 2026 | 14.12.2026 (distribución hasta el 18.12.2026) | Mejora y correcciones | Archivos EML en Archive Import de un máximo de 375 MB, cinco correcciones (Safe Senders List, importación CSV, detalles del registro, banner de error, fecha de caducidad de Azure Client Secret) |

## Archive Import: máximo de 375 MB por archivo EML

Según las notas de la versión, Archive Import tiene ahora un límite para archivos EML individuales: cada archivo puede tener un tamaño máximo de 375 MB. Las notas de la versión no indican cómo trata Proofpoint Essentials los archivos más grandes (a fecha de 14 de diciembre de 2026). Si planea importar datos antiguos, compruebe antes si hay archivos EML individuales que superen los 375 MB y trátelos por separado.

## Correcciones

Según Proofpoint, la versión corrige los siguientes errores:

- **Release & Approve como acción masiva:** Las direcciones del propio dominio podían añadirse erróneamente a la Safe Senders List. Tras la distribución de la versión, compruebe si la Safe Senders List de su organización contiene entradas con direcciones del propio dominio creadas mediante esta acción masiva y elimínelas si es necesario. Las notas de la versión no indican un paso específico para ello; no mencionan las entradas existentes.
- **Importación CSV:** La dirección principal de un usuario se repetía en las columnas de alias.
- **Detalles del registro:** En los mensajes con adjuntos, los detalles del registro mostraban «Attachment: none».
- **Integraciones:** Aparecía un banner de error aunque la integración se hubiera realizado correctamente.
- **Azure Client Secret:** La fecha de caducidad de Azure Client Secret coincide ahora tanto en la tabla de clientes como en la configuración de Azure con el secreto que Proofpoint Essentials utiliza realmente. Tras la distribución, utilice la fecha de caducidad mostrada para planificar la renovación del secreto en la aplicación Entra.

## Problemas conocidos

Las notas de la versión del 14 de diciembre de 2026 no mencionan problemas conocidos. Queda pendiente un punto del artículo anterior:

- **Permiso de Graph `Mail-Advanced.ReadWrite.All` (pendiente):** Según la versión del 12 de noviembre de 2026, One-Click Message Pull y Automatic Remediation necesitan este permiso de aplicación después del 1 de enero de 2027. Según Microsoft 365 Developer Blog, Microsoft aplicará a partir del 31 de diciembre de 2026 la restricción para editar propiedades confidenciales de mensajes enviados o recibidos mediante la API de Graph; la página no menciona ningún aplazamiento (a fecha de 14 de diciembre de 2026). La versión de diciembre no cambia nada al respecto. Los pasos para Microsoft Integration App y para las aplicaciones Entra creadas manualmente se describen en el artículo sobre [Proofpoint Essentials noviembre de 2026](/blog/proofpoint-essentials-november-2026).

## Procedimiento recomendado

No se requiere ninguna acción para la versión del 14 de diciembre de 2026; Proofpoint la distribuirá a todos los clientes hasta el 18 de diciembre de 2026. Si aún no lo ha hecho, añada el permiso `Mail-Advanced.ReadWrite.All` en la aplicación Entra para Proofpoint Essentials antes del 31 de diciembre de 2026 y solicite el consentimiento del administrador. Tras la distribución, compruebe la fecha de caducidad ahora mostrada correctamente de Azure Client Secret y revise la Safe Senders List en busca de entradas con direcciones del propio dominio. Antes de realizar un Archive Import, compruebe si algún archivo EML individual supera el límite de 375 MB.

## Fuentes

1.  [Proofpoint Essentials: notas de la versión](https://help.proofpoint.com/Essentials/Additional_Resources/Release_Notes): entradas del 14 de diciembre de 2026 (distribución hasta el 18 de diciembre de 2026, límite en Archive Import, cinco correcciones) y del 12 de noviembre de 2026 (permiso `Mail-Advanced.ReadWrite.All` a partir del 1 de enero de 2027).

2.  [Microsoft 365 Developer Blog: Graph API updates to sensitive email properties](https://devblogs.microsoft.com/microsoft365dev/graph-api-updates-to-sensitive-email-properties/): aplicación a partir del 31 de diciembre de 2026, permisos Mail-Advanced con consentimiento del administrador, sin aplazamiento indicado.
