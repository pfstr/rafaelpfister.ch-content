---
title: "Buzón de voz de Teams por correo electrónico: nuevo remitente y nuevo asunto a partir de marzo de 2027 (MC1511072)"
navTitle: "Remitente del buzón de voz"
description: "Microsoft cambia la entrega de mensajes de buzón de voz de Teams por correo electrónico: en el futuro, el remitente será «Microsoft Teams» desde el propio dominio del tenant, y los datos de la persona que llama pasarán al asunto. El artículo muestra a quién afecta, cómo revisar reglas de transporte, listas de permitidos y automatizaciones, y qué debe adaptarse antes de marzo de 2027."
date: "2026-11-02"
kategorie: "Microsoft Teams"
timeToRead: "4 min de lectura"
themen:
  - microsoft-teams
  - microsoft-365-exchange
produkte:
  - "teams"
  - "exchange-online"
protokolle:
  - "smtp"
  - "mail-auth"
  - "powershell"
hauptthema: "microsoft-teams"
slug: "buzon-de-voz-de-teams-por-correo-electronico-nuevo-remitente-y-nuevo-asunto-a-partir-de-marzo"
translationId: "article-b75c975f086dd0d5"
translationOf: teams-voicemail-mail-absender
translationSourceHash: ddbc06c9b49d9b2e00de62634a00742ce270f37f680a7519d25e575abbb6f8e4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:22:56.670Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/es/blog/buzon-de-voz-de-teams-por-correo-electronico-nuevo-remitente-y-nuevo-asunto-a-partir-de-marzo
---

Con el anuncio del Centro de mensajes MC1511072 del 16 de octubre de 2026, Microsoft anuncia una nueva forma de entrega de los correos electrónicos de buzón de voz de Teams. Según el plan actual, la implementación comenzará a principios de marzo de 2027 y debería completarse a finales de junio de 2027; Microsoft se reserva el derecho de aplazarla y pretende comunicar las fechas vinculantes y las posibles acciones de los clientes en otro anuncio. El objetivo es admitir dominios de remitente propios (Bring Your Own Domain), de modo que los correos de buzón de voz se envíen conforme a las directivas SPF, DKIM y DMARC de la organización.

## Qué cambia

El campo «De» ya no contendrá el nombre, el número de teléfono ni la dirección de correo electrónico de la persona que llama. Estos datos aparecerán ahora en el asunto y seguirán figurando en el cuerpo del mensaje. La visualización en Teams no cambia.

| Característica | Actualmente | Tras la implementación |
|---|---|---|
| Remitente (buzón de voz personal) | Nombre o número de la persona que llama | `"Microsoft Teams" no-reply@<Standard-Tenant-Domain>` o dominio propio, si está configurado |
| Dominio del remitente | `skype.voicemail.microsoft.com` en llamadas PSTN, dominio del tenant en llamadas de Teams a Teams | Dominio predeterminado del tenant o dominio propio |
| Asunto (buzón de voz personal) | `Voice mail (22 seconds)` | `Identified: John Smith (+19371817273) - Voicemail (00:22)` o `Unidentified: +19371817273 - Voicemail (00:22)` |
| Cola de llamadas (buzón de voz compartido) | `Shared Voicemail (<CQ-Name>)` | Teams a Teams: `John Smith - Shared voicemail in <CQ-Name> (00:05)`; PSTN: con contacto de Entra `John Smith (+37251223123) - Shared voicemail in <CQ-Name> (00:05)`, sin contacto `+37251223123 - Shared voicemail in <CQ-Name> (00:05)` |
| Operadora automática (buzón de voz compartido) | `Shared Voicemail (<AA-Name>)` | Teams a Teams: `John Smith - Shared voicemail in <AA-Name> (00:11)`; PSTN: con contacto de Entra `John Smith (+3725122312) - Shared voicemail in <AA-Name> (00:11)`, sin contacto `+3725122312 - Shared voicemail in <AA-Name> (00:11)` |

Para los usuarios, esto tiene dos consecuencias visibles: en la bandeja de entrada, todos los mensajes de buzón de voz aparecerán con el mismo remitente, «Microsoft Teams», y, dado que la dirección es de no respuesta, la función «Responder» ya no permitirá contactar con la persona que llamó.

## A quién afecta

Afecta a todas las organizaciones que utilizan Teams Calling con buzón de voz; es decir, Teams Phone con Calling Plan, Operator Connect o Direct Routing, así como colas de llamadas y operadoras automáticas con buzón de voz compartido. El anuncio no menciona restricciones de licencia ni de nube; la implementación se ha anunciado a escala mundial.

Es necesario actuar allí donde algo dependa del remitente o asunto actual:

- Reglas de transporte de Exchange que comprueban `skype.voicemail.microsoft.com`, a la persona que llama como remitente o los asuntos `Voice mail` o `Shared Voicemail`
- Entradas en listas de permitidos: Tenant Allow/Block List, permisos de suplantación, `AllowedSenderDomains` en directivas antispam
- Reglas de bandeja de entrada de usuarios y buzones compartidos de las colas de llamadas que clasifican o reenvían mensajes de buzón de voz según el remitente o el asunto
- Flujos de Power Automate, sistemas de tickets e integraciones de CRM que leen el número de teléfono de la persona que llama a partir del remitente
- Puertas de enlace anteriores o posteriores (por ejemplo, con flujo de correo centralizado en un entorno híbrido) que contienen reglas o excepciones para el dominio del buzón de voz

## Cómo comprobar si le afecta

Las siguientes consultas se ejecutan en una sesión de PowerShell de Exchange Online (`Connect-ExchangeOnline`).

### Buscar reglas de transporte

```powershell
$muster = 'skype\.voicemail|voice ?mail|shared voicemail'
Get-TransportRule |
  Where-Object { ($_ | Format-List * | Out-String) -match $muster } |
  Select-Object Name, State, Priority
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `$muster` | Expresión regular para el dominio de remitente actual y los textos de asunto actuales |
| `Format-List *` | Devuelve todas las propiedades de la regla para buscar también en condiciones y excepciones |
| `Out-String` | Convierte la salida en texto al que se aplica `-match` |
| `Select-Object Name, State, Priority` | Muestra solo el nombre, el estado y el orden de las reglas encontradas |

</details>

Revise cada regla encontrada en busca de condiciones como `FromAddressContainsWords`, `SenderDomainIs` o `SubjectContainsWords`.

### Listas de permitidos y directivas antispam

```powershell
Get-TenantAllowBlockListItems -ListType Sender |
  Where-Object Value -match 'voicemail'
Get-TenantAllowBlockListSpoofItems |
  Where-Object SpoofedUser -match 'voicemail'
Get-HostedContentFilterPolicy |
  Select-Object Name, AllowedSenderDomains, AllowedSenders
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-ListType Sender` | Lee las entradas de remitentes de Tenant Allow/Block List |
| `Where-Object Value -match 'voicemail'` | Filtra las entradas cuyo valor contiene el dominio del buzón de voz |
| `Get-TenantAllowBlockListSpoofItems` | Enumera los permisos y bloqueos de suplantación |
| `AllowedSenderDomains, AllowedSenders` | Permisos directamente en las directivas antispam |

</details>

### Determinar el volumen real de correo

El seguimiento de mensajes muestra si actualmente se entregan mensajes de buzón de voz y a dónde:

```powershell
Get-MessageTraceV2 -StartDate (Get-Date).AddDays(-10) -EndDate (Get-Date) -ResultSize 5000 |
  Where-Object { $_.SenderAddress -like '*@skype.voicemail.microsoft.com' -or $_.Subject -match 'voice ?mail' } |
  Group-Object RecipientAddress | Sort-Object Count -Descending |
  Select-Object Count, Name
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-StartDate` / `-EndDate` | Periodo de búsqueda; Exchange Online devuelve como máximo los últimos 90 días y un máximo de 10 días por consulta |
| `-ResultSize 5000` | Número máximo de resultados por consulta |
| `Where-Object …` | Conserva los correos del dominio de buzón de voz PSTN o con asunto de buzón de voz |
| `Group-Object RecipientAddress` | Cuenta los mensajes de buzón de voz por destinatario |

</details>

La lista de destinatarios muestra qué buzones y buzones compartidos reciben mensajes de buzón de voz. Conviene revisar allí las reglas de bandeja de entrada (`Get-InboxRule -Mailbox <Adresse>`) y los flujos conectados.

## Qué hacer

1.  Cambie las reglas para que se basen en el asunto en lugar del remitente: oriente las nuevas condiciones a los futuros patrones de asunto `- Voicemail (` y `- Shared voicemail in `. Hasta que la implementación llegue a su propio tenant, mantenga en paralelo las condiciones antiguas y las nuevas.

2.  Elimine los permisos para `skype.voicemail.microsoft.com` después de la implementación. Los correos procedentes del dominio propio del tenant no necesitan excepción; permitir el dominio propio supondría un riesgo de seguridad porque facilitaría la suplantación.

3.  Adapte las automatizaciones que leen el número de la persona que llama a partir del remitente. En el futuro, el número figurará entre paréntesis en el asunto o, para personas que llaman desconocidas, directamente después de `Unidentified:`.

4.  Prepare un dominio de remitente propio: Microsoft anunciará en el comunicado posterior la guía de configuración para el envío desde un dominio propio. Si DMARC para ese dominio está establecido en `p=reject`, SPF y DKIM deben cubrir el envío desde Exchange Online; de lo contrario, los mensajes de buzón de voz acabarán en cuarentena.

5.  Informe a los usuarios y al servicio de asistencia: remitente «Microsoft Teams», datos de la persona que llama en el asunto y ya no es posible responder a quien llamó por correo electrónico.

## Historial de cambios

- **13 de diciembre de 2026:** Corregido: los nuevos patrones de asunto para el buzón de voz compartido difieren según se trate de una llamada de Teams a Teams o PSTN, y según se encuentre o no un contacto de Entra.

## Fuentes

1.  [MC1511072: Microsoft Teams: Upcoming change to voicemail message delivery by email](https://mc.merill.net/message/MC1511072): texto archivado del anuncio del Centro de mensajes con el calendario y una comparación entre el remitente y el asunto actuales y futuros.

2.  [Microsoft Learn: Get-MessageTraceV2](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-messagetracev2): parámetros y límites del seguimiento de mensajes en Exchange Online.

3.  [Microsoft Learn: Get-TenantAllowBlockListItems](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-tenantallowblocklistitems): consulta de Tenant Allow/Block List.

4.  [Microsoft Learn: Set up voicemail for Teams](https://learn.microsoft.com/en-us/microsoftteams/set-up-phone-system-voicemail): fundamentos del buzón de voz de Teams y de su entrega por correo electrónico.
