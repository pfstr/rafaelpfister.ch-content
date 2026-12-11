---
title: "PostHog restablece las Personal API Keys: cabecera de correo verificada, la notificación es auténtica"
navTitle: "Restablecimiento de clave de PostHog"
description: "PostHog informa a sus clientes por correo electrónico sobre un incidente de seguridad y restablece preventivamente las Personal API Keys. Hasta ahora no existe una comunicación pública del fabricante. La comprobación de la cabecera del correo muestra que SPF, DKIM y DMARC son válidos para posthog.com; la notificación es auténtica. El artículo incluye el texto, el análisis de las cabeceras, los cambios verificables públicamente en el repositorio de PostHog y los pasos necesarios."
date: "2026-12-09"
kategorie: "Vulnerabilidades de seguridad"
timeToRead: "7 min de lectura"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
  - "mail-header-analyzer"
protokolle:
  - "mail-auth"
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-restablece-las-personal-api-keys-cabecera-de-correo-verificada-la-notificacion-es"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/es/blog/posthog-restablece-las-personal-api-keys-cabecera-de-correo-verificada-la-notificacion-es
translationSourceHash: 7747bb6bb9e0c161f4ff7d429bee7eabae06ba4b8509f86c23899b43bd986bae
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:21:42.638Z
translationReview: automatic
---

# PostHog restablece las Personal API Keys: cabecera de correo verificada, la notificación es auténtica

Desde el 8 de diciembre de 2026, PostHog envía avisos de seguridad a sus clientes y restablece preventivamente las Personal API Keys. He recibido una de estas notificaciones y he comprobado su cabecera: está demostrado que el correo electrónico procede de la infraestructura de envío de PostHog. Hasta el 9 de diciembre de 2026 no he encontrado ninguna comunicación pública del fabricante sobre el incidente. Por tanto, los datos sobre el incidente proceden de la notificación a clientes y se identifican como tales.

## Lo más importante en resumen

| Característica | Información |
|---|---|
| Fuente | Notificación a clientes de PostHog por correo electrónico del 8 de diciembre de 2026, identificador interno INC-1107; sin advisory público (a 9 de diciembre de 2026) |
| Autenticidad | SPF, DKIM y DMARC son válidos para `posthog.com`; envío mediante Amazon SES, dirección de respuesta del equipo de seguridad de PostHog |
| Incidente según PostHog | El 16 de noviembre de 2026, un atacante pudo leer pequeñas partes de la memoria de servidores de PostHog a través de un error en una biblioteca de código abierto |
| Posiblemente afectado | Personal API Keys y otros datos de solicitudes procesadas en ese momento; sesiones de inicio de sesión que ya han expirado |
| Corregido según PostHog | en todos los servicios afectados hasta el 6 de diciembre de 2026, 21:29 UTC |
| Indicios de exfiltración | según PostHog, ninguno, ni para claves ni para eventos, Session Recordings u otros datos de producto |
| Consecuencia para clientes | las Personal API Keys restablecidas no son válidas; las integraciones que las utilizan fallarán hasta que se configure una nueva clave |
| No afectado | la Project API Key (`phc_…`); es pública y solo está destinada al envío de eventos |

## La notificación íntegra

![Aviso de seguridad de PostHog por correo electrónico con el título «We're resetting your API key»: el 16 de noviembre, un atacante habría leído pequeñas partes de la memoria del servidor mediante un error en una biblioteca de terceros; la Personal API Key se restablecerá preventivamente y el error se habría corregido hasta el 6 de diciembre a las 21:29 UTC](../images/posthog-key-reset-mail.png)

## Lo que comunica PostHog

Según la notificación, PostHog utiliza una biblioteca de código abierto para establecer conexiones con las bases de datos de los clientes. Un error en esta biblioteca permitió a una base de datos controlada por el atacante leer pequeñas partes de la memoria de los servidores de PostHog. Esta memoria podía contener Personal API Keys y otros datos de solicitudes procesadas simultáneamente. Según sus propias declaraciones, PostHog bloqueó las cuentas del atacante y restablece todas las claves utilizadas durante el período en cuestión. Debería enviarse un correo electrónico independiente por cada clave restablecida.

PostHog recomienda tres pasos: sustituir las claves restablecidas, cambiar preventivamente las contraseñas y las claves de las fuentes de datos conectadas y revisar el Activity Log de la organización en busca de cambios desconocidos.

La biblioteca, un número CVE y el número de clientes afectados no se mencionan en la notificación. El incidente todavía no figura en la página de Security Advisories del manual de PostHog.

## ¿Es auténtico el correo electrónico? Comprobación de la cabecera

Un correo electrónico con el contenido «incidente de seguridad, renueve las API Keys» también es una plantilla de phishing habitual. Mientras el fabricante no confirme públicamente el incidente, la autenticidad solo puede verificarse en la cabecera y en la propia aplicación. Estas son las líneas relevantes de la cabecera de la notificación, con el destinatario y la persona remitente eliminados:

```text
Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
 54.240.14.43) smtp.mailfrom=feedback.posthog.com; dkim=pass (signature was
 verified) header.d=posthog.com;dkim=pass (signature was verified)
 header.d=amazonses.com;dmarc=pass action=none
 header.from=posthog.com;compauth=pass reason=100
Received: from a14-43.smtp-out.amazonses.com (54.240.14.43) by
 ...mail.protection.outlook.com with Microsoft SMTP Server
 (version=TLS1_3, cipher=TLS_AES_256_GCM_SHA384);
 Tue, 8 Dec 2026 21:12:43 +0000
DKIM-Signature: v=1; a=rsa-sha256; q=dns/txt; c=relaxed/simple;
	s=ko7criftaufkxyak4pe4mulhgiqmgb6e; d=posthog.com; t=1796764362;
	h=From:Reply-To:To:Subject:MIME-Version:Content-Type:Message-ID:Date;
From: ... <...@posthog.com>
Reply-To: security@posthog.com
Return-Path: ...@feedback.posthog.com
```

| Punto de comprobación | Hallazgo | Evaluación |
|---|---|---|
| DKIM | `dkim=pass` con `header.d=posthog.com`; la firma cubre `From`, `Reply-To`, `Subject`, `Date` y `Message-ID` | El mensaje fue firmado con una clave cuya parte pública está publicada en el DNS de `posthog.com`. El dominio coincide con el dominio del remitente (alignment). |
| Selector DKIM | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` es un CNAME a `…dkim.amazonses.com` | Easy DKIM de Amazon SES: solo quien administra la zona DNS de `posthog.com` puede establecer esta entrada. |
| SPF | `spf=pass` para `feedback.posthog.com`; el registro SPF es `v=spf1 include:amazonses.com -all` | El remitente del sobre es un subdominio de `posthog.com`, lo que basta para el alignment en modo `aspf=r`. |
| DMARC | `dmarc=pass`; la política de `posthog.com` es `p=quarantine; sp=reject` | Un mensaje falsificado con el remitente `posthog.com` no habría superado la comprobación DMARC y habría sido enviado a cuarentena. |
| Servidor de entrega | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, el nombre vuelve a resolver a la misma IP | Envío mediante Amazon SES, región `us-east-1` (según `Message-ID` y `Feedback-ID`). |
| Marca de tiempo | DKIM `t=1796764362` corresponde al 8 de diciembre de 2026, 21:12:42 UTC, idéntica a la cabecera `Date`; entrega un segundo después | sin anomalías |
| Dirección de respuesta | `Reply-To: security@posthog.com` | Las respuestas se envían a PostHog y no a un dominio ajeno. |
| Enlaces | todos los enlaces apuntan a `app.posthog.com` y `posthog.com` | ninguna referencia a un dominio ajeno |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | Microsoft lo clasificó como autenticado y no como spam |

El resultado: el correo electrónico fue enviado a través de la infraestructura de envío de PostHog y firmado con la clave DKIM del dominio `posthog.com`. No es phishing. La comprobación de la cabecera prueba el origen del mensaje, pero no los hechos descritos; para ello, PostHog sigue siendo la única fuente.

## Lo que puede verificarse públicamente

En el repositorio público `PostHog/posthog` se observan varios cambios en las fuentes del Data Warehouse alrededor del momento de la corrección indicado. Encajan temporal y materialmente con la notificación. PostHog no establece ninguna relación; la atribución es mi valoración.

| Hora (UTC) | Cambio |
|---|---|
| 3 de diciembre de 2026 | FreeTDS publica dos advisories sobre errores de memoria al procesar respuestas del servidor, corregidos en la versión 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 de diciembre de 2026, 18:26 | PR #148798: flag que permite pausar todas las sincronizaciones de un tipo de fuente |
| 7 de diciembre de 2026, 10:08 | PR #148862: la fuente MSSQL utiliza ahora `python-tds` en lugar de `pymssql` y FreeTDS |
| 7 de diciembre de 2026, 15:31 | PR #149029: tratamiento más estricto de las conexiones MSSQL |
| 8 de diciembre de 2026, 22:56 | PR #149766: el secreto de una fuente debe volver a introducirse si cambian la URL o el puerto |

FreeTDS es la biblioteca C mediante la cual `pymssql` se comunica con Microsoft SQL Server. El advisory GHSA-p7hq-f8v8-57jp describe una lectura fuera de los límites del búfer que puede activar un servidor preparado. Esto coincide con el patrón descrito por PostHog. No está confirmado que se trate exactamente de este error.

## Qué claves están afectadas

PostHog distingue dos tipos de claves que a menudo se confunden.

| Clave | Prefijo | Finalidad | Afectada por el restablecimiento |
|---|---|---|---|
| Project API Key | `phc_` | Enviar eventos; aparece en el snippet del sitio web o la aplicación y es públicamente visible | no |
| Personal API Key | `phx_` | Acceso de lectura y escritura a la API en nombre de un usuario, limitado por scopes | sí, si se utilizó durante el período en cuestión |

El daño que sería posible con una Personal API Key filtrada depende de sus scopes. Una clave con un único scope de lectura solo permite esas consultas. Una clave con acceso completo permite todo lo que el propio usuario puede hacer, incluidos cambios en proyectos, miembros y Feature Flags.

## Medidas

1. **Comprobar las claves en PostHog:** En Settings, Personal API keys puede ver qué claves existen y cuándo se utilizaron por última vez. Elimine las claves que ya no pueda identificar.
2. **Inventariar los lugares de uso:** Busque todos los lugares en los que esté almacenada una Personal API Key: CI secrets, almacenes de secretos de plataformas cloud, archivos `.env`, scripts en servidores, herramientas de BI e integraciones de terceros.
3. **Crear una nueva clave con el scope mínimo:** Limite la nueva clave a los scopes y proyectos que realmente necesita cada integración. PostHog muestra el valor una sola vez. Guárdelo directamente en el almacén de secretos y no en el código.
4. **Probar la integración:** La API rechaza una clave restablecida con el estado 401. Tras el reemplazo, compruebe que cada integración vuelve a recibir datos.
5. **Comprobar el Activity Log:** Revise el período desde el 16 de noviembre de 2026 en busca de cambios que no pueda atribuir: nuevos miembros, nuevas Personal API Keys, Destinations o exportaciones modificadas.
6. **Cambiar las credenciales de las fuentes de datos conectadas:** Si ha conectado fuentes de datos externas en el Data Warehouse, cambie sus contraseñas y claves. Estas credenciales se almacenan en PostHog y forman parte de los datos procesados en las solicitudes.

## Detectar fallos silenciosos

Una clave restablecida no siempre se detecta de inmediato. Las integraciones que solo generan un aviso ante un resultado determinado dejan de generar avisos con una clave no válida, y esto no se distingue de un período sin hallazgos. Por ello, compruebe en cada trabajo programado que utilice la API de PostHog si un error de autenticación (estado 401 o 403) activa una notificación propia. Un proveedor puede revocar una clave en cualquier momento, ya sea por un incidente, una filtración detectada o una fecha de expiración.

## Evaluación en materia de protección de datos (Suiza)

En esta constelación, PostHog es un encargado del tratamiento. Conforme al art. 24, párr. 3 de la Ley Federal de Protección de Datos (LPD), el encargado del tratamiento debe comunicar al responsable una violación de la seguridad de los datos lo antes posible. Con la notificación, PostHog cumple esta obligación.

El responsable debe evaluar por sí mismo si es necesaria una notificación al PFPDT. El art. 24, párr. 1 LPD la exige cuando es probable que la violación entrañe un alto riesgo para la personalidad o los derechos fundamentales de las personas afectadas. Son determinantes los datos accesibles con la clave y la cuestión de si existen indicios de acceso. Documente por escrito la evaluación con fecha y justificación. Para los responsables que también están sujetos al RGPD, se aplica el art. 33 RGPD, con un plazo de 72 horas y un umbral de notificación inferior.

## Fuentes

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): Lista de los advisories publicados; el incidente no figura allí a 9 de diciembre de 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes y autenticación.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): Procedimiento mediante el cual PostHog revoca las claves detectadas e informa al propietario.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Lectura y escritura fuera de los límites al procesar Compute Results, corregidas en 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Escritura en la pila con valores NUMERIC con precisión de 75 a 77, corregida en 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flag para pausar todas las sincronizaciones de un tipo de fuente.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Cambio de la fuente MSSQL de pymssql y FreeTDS a python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): Tratamiento más estricto de las conexiones MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): Nueva introducción del secreto cuando cambian la URL o el puerto de una fuente.

10.  [Fedlex: Ley Federal de Protección de Datos (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Notificación de violaciones de la seguridad de los datos.
