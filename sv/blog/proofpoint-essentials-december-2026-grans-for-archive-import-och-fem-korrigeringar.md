---
title: "Proofpoint Essentials december 2026: gräns för Archive Import och fem korrigeringar"
navTitle: "Proofpoint Essentials 14.12.2026"
description: "Versionen av Proofpoint Essentials från den 14 december 2026 begränsar enskilda EML-filer i Archive Import till 375 MB och åtgärdar fem fel, bland annat i Release & Approve och för utgångsdatumet för Azure Client Secret. Inga åtgärder krävs för själva versionen; Graph-behörigheten Mail-Advanced.ReadWrite.All från novemberversionen måste fortfarande läggas till före årsskiftet."
date: "2026-12-14"
kategorie: "Proofpoint"
timeToRead: "3 min läsning"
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
slug: "proofpoint-essentials-december-2026-grans-for-archive-import-och-fem-korrigeringar"
translationId: article-4ca94bfdde66871d
translationOf: proofpoint-essentials-dezember-2026
url: https://rafaelpfister.ch/sv/blog/proofpoint-essentials-december-2026-grans-for-archive-import-och-fem-korrigeringar
translationSourceHash: 131f5ca6acce0b589447f742fe8c1e59fe21038eb0f3a889142e8217b52af995
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T13:26:53.470Z
translationReview: automatic
---

# Proofpoint Essentials december 2026: gräns för Archive Import och fem korrigeringar

Proofpoint publicerade den 14 december 2026 versionsinformation för Proofpoint Essentials, molntjänsten för e-postsäkerhet i små och medelstora företag. Enligt Proofpoint blir versionen tillgänglig för alla kunder senast den 18 december 2026 och kräver ingen åtgärd. Den inför en storleksgräns på 375 MB per EML-fil i Archive Import och åtgärdar fem fel, däribland ett där massåtgärder med Release & Approve felaktigt kunde lägga till adresser från den egna domänen i Safe Senders List. Versionsinformationen nämner inga säkerhetskorrigeringar med CVE. Versionen riktar sig till administratörer och partner som ansvarar för Proofpoint Essentials; operatörer av Proofpoint Protection Server (PPS, lokalt installerad) berörs inte. Ändringen från versionen den 12 november 2026 kvarstår och beskrivs i artikeln om [Proofpoint Essentials november 2026](/blog/proofpoint-essentials-november-2026): One-Click Message Pull och Automatic Remediation kräver från och med den 1 januari 2027 Microsoft Graph-behörigheten `Mail-Advanced.ReadWrite.All`.

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| Version från 14 december 2026 | 14.12.2026 (distribution till 18.12.2026) | Förbättring och korrigeringar | EML-filer i Archive Import högst 375 MB, fem korrigeringar (Safe Senders List, CSV-import, loggdetaljer, felbanner, utgångsdatum för Azure Client Secret) |

## Archive Import: högst 375 MB per EML-fil

Enligt versionsinformationen gäller nu en gräns för enskilda EML-filer i Archive Import: varje fil får vara högst 375 MB stor. Hur Proofpoint Essentials hanterar större filer framgår inte av versionsinformationen (status 14 december 2026). Om du planerar att importera äldre data bör du i förväg kontrollera om enskilda EML-filer är större än 375 MB och hantera dem separat.

## Korrigeringar

Enligt Proofpoint åtgärdar versionen följande fel:

- **Release & Approve som massåtgärd:** Adresser från den egna domänen kunde felaktigt läggas till i Safe Senders List. Kontrollera efter att versionen har distribuerats om organisationens Safe Senders List innehåller poster med egna domänadresser som har skapats genom denna massåtgärd, och ta bort dem vid behov. Versionsinformationen anger inget separat steg för detta och nämner inte befintliga poster.
- **CSV-import:** En användares primära adress upprepades i aliaskolumnerna.
- **Loggdetaljer:** För meddelanden med bilaga stod det ”Attachment: none” i loggdetaljerna.
- **Integrationer:** Vid en lyckad integration visades en felbanner.
- **Azure Client Secret:** Utgångsdatumet för Azure Client Secret motsvarar nu både i kundtabellen och i Azure-inställningarna det Secret som Proofpoint Essentials faktiskt använder. Använd det visade utgångsdatumet efter distributionen för att planera förnyelsen av Secret i Entra-appen.

## Kända problem

Versionsinformationen från den 14 december 2026 nämner inga kända problem. En punkt från föregående artikel återstår:

- **Graph-behörigheten `Mail-Advanced.ReadWrite.All` (öppen):** Enligt versionen från den 12 november 2026 behöver One-Click Message Pull och Automatic Remediation denna Application Permission efter den 1 januari 2027. Enligt Microsoft 365 Developer Blog börjar Microsoft tillämpa begränsningen för att redigera känsliga egenskaper hos skickade eller mottagna meddelanden via Graph API från den 31 december 2026; sidan nämner ingen uppskjutning (status 14 december 2026). ডিসেম্বরerversionen ändrar inte detta. Stegen för Microsoft Integration App och för manuellt skapade Entra-program finns i artikeln om [Proofpoint Essentials november 2026](/blog/proofpoint-essentials-november-2026).

## Rekommenderat tillvägagångssätt

Ingen åtgärd krävs för versionen från den 14 december 2026; Proofpoint distribuerar den till alla kunder senast den 18 december 2026. Lägg till behörigheten `Mail-Advanced.ReadWrite.All` i Entra-appen för Proofpoint Essentials före den 31 december 2026, om det ännu inte har gjorts, och ge administratörsmedgivande. Kontrollera efter distributionen det nu korrekt visade utgångsdatumet för Azure Client Secret samt Safe Senders List för poster med egna domänadresser. Kontrollera före en Archive Import om enskilda EML-filer överskrider gränsen på 375 MB.

## Källor

1.  [Proofpoint Essentials: Versionsinformation](https://help.proofpoint.com/Essentials/Additional_Resources/Release_Notes): poster från den 14 december 2026 (distribution till 18 december 2026, gräns i Archive Import, fem korrigeringar) och den 12 november 2026 (behörigheten `Mail-Advanced.ReadWrite.All` från 1 januari 2027).

2.  [Microsoft 365 Developer Blog: Graph API updates to sensitive email properties](https://devblogs.microsoft.com/microsoft365dev/graph-api-updates-to-sensitive-email-properties/): tillämpning från den 31 december 2026, Mail-Advanced-behörigheter med administratörsmedgivande, ingen uppskjutning noterad.
