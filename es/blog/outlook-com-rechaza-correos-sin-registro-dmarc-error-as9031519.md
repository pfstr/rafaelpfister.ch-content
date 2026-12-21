---
title: "Outlook.com rechazó correos sin registro DMARC: error AS9031519"
navTitle: "Outlook.com: AS9031519"
description: "Del 5 al 9 de noviembre de 2026, Outlook.com, Hotmail y Live rechazaron mensajes de dominios sin registro DMARC con 550 5.7.1 y el añadido AS9031519, incluso con poco volumen de envío. Microsoft retiró la regla de spam errónea. Qué midieron los operadores, cómo comprobar el propio dominio y qué muestra el índice de seguridad del correo de los municipios suizos."
date: "2026-11-10"
kategorie: "SMTP y flujo de correo"
timeToRead: "8 min de lectura"
themen:
  - smtp-mailflow
  - microsoft-365-exchange
hauptthema: "smtp-mailflow"
produkte:
  - "exchange-online"
protokolle:
  - "mail-auth"
  - "dns"
  - "smtp"
  - "troubleshooting"
related:
  - dns-records-e-mail-stolpersteine
  - microsoft-365-compauth-reason-codes
slug: "outlook-com-rechaza-correos-sin-registro-dmarc-error-as9031519"
translationId: "article-84656f0bf3da2006"
translationOf: outlook-com-dmarc-ablehnung-as9031519
translationSourceHash: 7eb25d0198524295a5139024e4b3a8f0c4d749e29bd94b14d1e8f03abb6ebf1e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:23:59.463Z
translationReview: automatic
aktualisiert: 2026-12-20
url: https://rafaelpfister.ch/es/blog/outlook-com-rechaza-correos-sin-registro-dmarc-error-as9031519
---

# Outlook.com rechazó correos sin registro DMARC: error AS9031519

Del 5 al 9 de noviembre de 2026, Outlook.com, Hotmail, Live y MSN rechazaron parte de los mensajes de dominios sin registro DMARC con el siguiente error:

```text
550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC Auth Records
(AS9031519)
```

Microsoft retiró el cambio en las reglas de spam y confirmó la restauración del flujo de correo.

## Lo que documenta Microsoft

Las directrices para postmasters de Outlook.com siguen incluyendo únicamente la regla del 5 de mayo de 2025: los dominios que envían más de 5000 mensajes al día a cuentas de Outlook.com deben superar SPF y DKIM y publicar un registro DMARC con al menos `p=none`, alineado mediante SPF o DKIM. Los mensajes que no cumplan estos requisitos llegan primero a la carpeta de correo no deseado y posteriormente pueden rechazarse con el siguiente error:

```text
550; 5.7.515 Access denied, sending domain [SendingDomain] does not meet
the required authentication level.
```

Para todos los demás remitentes, la misma página solo formula una recomendación. El añadido `AS9031519` y el texto de error `Message lacks SPF/DKIM/DMARC Auth Records` no aparecen ni en las directrices para postmasters ni en el artículo de soporte sobre 5.7.515.

En Microsoft Q&A, un moderador identificado como «Microsoft External Staff» confirmó tras finalizar la incidencia que un cambio en las reglas de spam había clasificado erróneamente mensajes legítimos como infracciones de SPF. Microsoft retiró el cambio; el estado fue «Service Restored». La directriz pública para postmasters sigue sin indicar una obligación general de DMARC para remitentes con poco volumen de envío.

## Lo que midieron los operadores

Los datos más sólidos proceden de proveedores de correo que evaluaron sus registros y los publicaron en la lista de correo mailop y en sus propias entradas de blog (MailRoute, Mythic Beasts, MXroute, Fastmail, one.com, EasyDMARC). Durante el periodo de la incidencia, las observaciones coinciden:

- **Desencadenante:** El dominio del remitente no tenía registro DMARC. En los casos documentados, SPF y DKIM eran válidos y estaban alineados. Aunque el texto de error menciona los tres procedimientos, los rechazos afectaron a dominios sin registro DMARC.
- **Volumen:** También se vieron afectados dominios con pocos mensajes por semana, muy por debajo del umbral de 5000 al día.
- **Destinatarios:** Solo se vieron afectados los buzones de consumidores (outlook.com, hotmail.com, live.com, msn.com y variantes nacionales como hotmail.de u outlook.be). Según los informes disponibles, los tenants de Exchange Online como destinatarios no rechazaron con este error.
- **Irregularidad:** Solo se rechazó una parte de los mensajes. Un nuevo envío del mismo mensaje podía pasar.
- **Solución:** En los casos documentados, bastaba un registro con `v=DMARC1; p=none`. Tras su publicación, Outlook.com volvía a aceptar los mensajes entre unos minutos y aproximadamente una hora y media después.

Dos análisis delimitan aún más el desencadenante: en one.com solo se rechazaron dominios cuya consulta de `_dmarc.<domain>` terminaba con `NXDOMAIN`. Los dominios en los que el nombre existía pero no había ningún registro TXT (`NOERROR` sin respuesta) no se vieron afectados allí. MXroute encontró en un registro 367 dominios remitentes rechazados, 286 de ellos con `NXDOMAIN` en `_dmarc`. Esta delimitación se basa en datos de operadores individuales y no está aclarada de forma definitiva.

Microsoft confirmó posteriormente que un cambio en las reglas de spam causó los rechazos, lo retiró y restauró el flujo de correo.

## Caso especial: Microsoft 365 como remitente

Los tenants de Microsoft 365 se vieron afectados de forma desproporcionada como remitentes. Para un dominio propio, Microsoft 365 no crea ningún registro DMARC y, mientras DKIM no esté activado para el dominio, Exchange Online firma con el dominio `onmicrosoft.com` del tenant. El informe de no entrega incluía además el rechazo en un segundo código de estado que hace referencia a SPF:

```text
550 5.7.23 The message was rejected because of Sender Policy Framework
violation -> 550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC
Auth Records (AS9031519)
```

En estos casos, el registro SPF por regla general era correcto. Lo determinante era el error interno tras la flecha.

## Comprobar el propio dominio

Se consulta el registro TXT en `_dmarc.<domain>`:

```bash
dig +short TXT _dmarc.example.com
```

```powershell
Resolve-DnsName -Type TXT -Name _dmarc.example.com
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `+short` | `dig` muestra únicamente el contenido del registro |
| `TXT` o `-Type TXT` | Tipo de registro de la consulta |
| `_dmarc.example.com` o `-Name` | Nombre consultado: la etiqueta `_dmarc` antes del dominio remitente |

</details>

Una salida vacía con `dig +short` o el error `DNS name does not exist` con `Resolve-DnsName` significa que no existe ningún registro DMARC. Para los subdominios se aplica lo siguiente: si envía `news.example.com` y no tiene su propio registro, según RFC 7489 cuenta el registro del dominio organizativo `example.com`.

El [Mail-DNS-Check](https://rafaelpfister.ch/tools/mail-check) de esta página comprueba DMARC junto con SPF, DKIM y la alineación en una sola pasada.

## Medida inmediata y el camino posterior

Durante la incidencia, esta entrada restableció en los casos documentados la entrega a Outlook.com:

```text
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`p=none` no modifica el tratamiento de sus correos por parte de otros destinatarios y, por tanto, puede publicarse sin preparativos previos. La etiqueta `rua` no era necesaria para la aceptación en Outlook.com durante la incidencia. Sin `rua`, sin embargo, no se solicitan informes agregados, y sin estos informes falta la base para cualquier paso posterior. La dirección debe llegar a un buzón o servicio de análisis que procese los informes XML.

`p=none` no protege el dominio contra el uso indebido. Durante la incidencia, el registro solo cumplía la condición de aceptación aplicada erróneamente. Para una protección eficaz, siga estos pasos:

1. Registrar todos los sistemas que envían con el dominio (servidor de correo, servicio de newsletter, ERP, tienda web, escáner).
2. Mantener SPF completo y válido para estos sistemas, con un máximo de diez búsquedas DNS.
3. Activar DKIM con el dominio propio, en Microsoft 365 para cada dominio en el portal de Defender.
4. Evaluar los informes agregados durante algunas semanas y corregir las fuentes no alineadas.
5. Elevar la política a `p=quarantine` y después a `p=reject`.

La [guía para administradores DNS](https://rafaelpfister.ch/blog/dns-records-e-mail-stolpersteine) describe los errores habituales al publicar estos registros (registros SPF duplicados, claves DKIM demasiado largas, nombre de zona añadido automáticamente).

## El impacto en Suiza: 152 municipios en cinco días

El [índice de seguridad del correo de Suiza](https://dns-drift.com/) comprueba cada noche los registros DNS de 3364 organizaciones suizas, entre ellas 2078 municipios. El [registro de cambios](https://dns-drift.com/aenderungen) muestra desde el 6 de noviembre una oleada de registros DMARC recién publicados. La fecha corresponde en cada caso a la comprobación nocturna.

| Comprobación | Organizaciones nuevas con registro DMARC | De ellas, municipios |
|---|---|---|
| 19 de octubre al 5 de noviembre | como máximo 5 al día | como máximo 4 al día |
| 6 de noviembre | 4 | 4 |
| 7 de noviembre | 22 | 21 |
| 8 de noviembre | 1 | 1 |
| 9 de noviembre | 2 | 2 |
| 10 de noviembre | 140 | 124 |

En cinco días, 169 organizaciones publicaron por primera vez un registro DMARC, 152 de ellas municipios. El número de organizaciones sin DMARC en el índice descendió de 817 a 650. El momento coincide con los rechazos de Outlook.com. No pregunté a los propios municipios por los motivos.

Los registros presentan las siguientes características:

- **Política:** 139 de los 152 municipios establecieron `p=none`, cinco `p=quarantine`, tres `p=reject`. En cinco casos, el registro consta únicamente de `v=DMARC1` sin etiqueta `p=`, por lo que no es válido.
- **Informes:** 114 registros contienen exclusivamente `v=DMARC1; p=none`. En total, 124 de los 152 municipios no han indicado una dirección `rua` y, por tanto, no reciben informes.
- **Cambios centralizados:** Los cambios se producen agrupados. El 10 de noviembre se añadieron 32 municipios de Ginebra, cuyos servidores de correo funcionan todos bajo `acg-geneve.ch`, además de 26 municipios de Zúrich y 19 de Friburgo. El 7 de noviembre fueron ocho municipios de Nidwalden y siete del Tesino. La agrupación por servidor de correo y cantón sugiere que proveedores de servicios informáticos establecieron los registros para todos los municipios gestionados en una sola operación.

Durante la incidencia, estos registros bastaron en los casos documentados para la entrega a Outlook.com. Aún no protegen los dominios municipales frente a remitentes falsificados: sin `rua` no se solicitan informes agregados que preparen una posterior elevación de la política. En ese momento, 537 de los 2078 municipios del índice seguían sin registro DMARC.

## Contexto

Microsoft retiró la regla de spam errónea. Los requisitos publicados para remitentes de gran volumen no se ven afectados: desde mayo de 2025, Microsoft exige SPF, DKIM y DMARC a los dominios con más de 5000 mensajes diarios dirigidos a Outlook.com, y recomienda estos procedimientos a todos los remitentes. El incidente muestra que un registro DMARC con `p=none` y `rua` también es una base sensata para remitentes más pequeños. Permite analizar las fuentes de envío antes de elevar la política a `quarantine` o `reject`.

## Historial de cambios

- **20 de diciembre de 2026:** Corregido: AS9031519 no era una nueva obligación general de DMARC para remitentes pequeños. Microsoft retiró la regla de spam errónea y confirmó la restauración del flujo de correo.

## Fuentes

1.  [Outlook.com Postmaster: Policies, Practices, and Guidelines](https://substrate.office.com/ip-domain-management-snds/postmaster/Policies): Requisitos oficiales para remitentes; menciona el umbral de 5000 mensajes al día, el error 5.7.515 y la recomendación para todos los remitentes.

2.  [Microsoft Support: Fix NDR error 550 5.7.515 in Outlook.com](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com): Artículo de soporte sobre el error documentado para remitentes de gran volumen.

3.  [Microsoft Q&A: SPF Validation Error](https://learn.microsoft.com/en-us/answers/questions/6063210/spf-validation-error): Hilo de foro con respuestas de moderadores sobre la incidencia y la regla de spam retirada; remite al aviso de estado del servicio EX1545193.

4.  [MailRoute: Outlook.com Rejected Mail From Domains Without DMARC](https://mailroute.net/blog/outlook-rejecting-email-without-dmarc): Análisis de los registros salientes de un proveedor de correo sobre el incidente del 5 al 9 de noviembre de 2026 y la retirada de la regla de spam.

5.  [Mythic Beasts: Microsoft are rejecting your mail](https://www.mythic-beasts.com/blog/2026/11/09/microsoft-are-rejecting-your-mail/): Informe de un proveedor de hosting con más de 500 rechazos el primer día y la solución mediante `p=none`.

6.  [mailop: Microsoft requiring DMARC now or just us?](https://www.mail-archive.com/mailop@mailop.org/msg27569.html): Hilo de la lista de correo de operadores con las mediciones de MXroute, Fastmail y one.com, incluida la delimitación a `NXDOMAIN`.

7.  [EasyDMARC: Microsoft Briefly Rejected Mail From Domains Without DMARC](https://easydmarc.com/blog/microsoft-rejecting-emails-without-dmarc/): Prueba reproducida con SPF y DKIM válidos y alineados, sin registro DMARC, así como información sobre la retirada de la regla de spam.

8.  [heise online: Outlook.com: Die Mail ist echt und sie kommt trotzdem nicht an](https://www.heise.de/news/Outlook-com-Die-Mail-ist-echt-und-sie-kommt-trotzdem-nicht-an-11517776.html): Resumen en alemán de los informes del 9 de noviembre de 2026.

9.  [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://datatracker.ietf.org/doc/html/rfc7489): Especificación, entre otras cosas sobre la determinación del registro mediante el dominio organizativo.

10.  [Índice de seguridad del correo de Suiza: registro de cambios](https://dns-drift.com/aenderungen): Cambios diarios de los registros DNS de 3364 organizaciones suizas; base de las cifras sobre los municipios.
