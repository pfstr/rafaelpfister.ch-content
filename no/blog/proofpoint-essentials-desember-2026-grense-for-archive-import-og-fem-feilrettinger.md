---
title: "Proofpoint Essentials desember 2026: Grense for Archive Import og fem feilrettinger"
navTitle: "Proofpoint Essentials 14.12.2026"
description: "Utgivelsen av Proofpoint Essentials 14. desember 2026 begrenser enkeltvise EML-filer i Archive Import til 375 MB og retter fem feil, blant annet i Release & Approve og for utløpsdatoen til Azure Client Secret. Det kreves ingen tiltak for selve utgivelsen; Graph-tillatelsen Mail-Advanced.ReadWrite.All fra novemberutgivelsen må fortsatt legges til før årsskiftet."
date: "2026-12-14"
kategorie: "Proofpoint"
timeToRead: "3 min lesetid"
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
slug: "proofpoint-essentials-desember-2026-grense-for-archive-import-og-fem-feilrettinger"
translationId: article-4ca94bfdde66871d
translationOf: proofpoint-essentials-dezember-2026
url: https://rafaelpfister.ch/no/blog/proofpoint-essentials-desember-2026-grense-for-archive-import-og-fem-feilrettinger
translationSourceHash: 131f5ca6acce0b589447f742fe8c1e59fe21038eb0f3a889142e8217b52af995
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T13:27:08.397Z
translationReview: automatic
---

# Proofpoint Essentials desember 2026: Grense for Archive Import og fem feilrettinger

Proofpoint publiserte 14. desember 2026 Release Notes for Proofpoint Essentials, skytjenesten for e-postsikkerhet i små og mellomstore virksomheter. Ifølge Proofpoint blir utgivelsen tilgjengelig for alle kunder innen 18. desember 2026 og krever ingen tiltak. Den innfører en størrelsesgrense på 375 MB per EML-fil i Archive Import og retter fem feil, blant annet én der massehandlinger med Release & Approve feilaktig kunne legge til adresser fra eget domene i Safe Senders List. Release Notes nevner ingen sikkerhetsrettinger med CVE. Utgivelsen er rettet mot administratorer og partnere som drifter Proofpoint Essentials; den berører ikke operatører av Proofpoint Protection Server (PPS, on-premises). Endringen fra utgivelsen 12. november 2026 gjenstår: One-Click Message Pull og Automatic Remediation krever fra 1. januar 2027 Microsoft Graph-tillatelsen `Mail-Advanced.ReadWrite.All`, som beskrevet i artikkelen om [Proofpoint Essentials november 2026](/blog/proofpoint-essentials-november-2026).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| Utgivelse fra 14. desember 2026 | 14.12.2026 (utrulling innen 18.12.2026) | Forbedring og feilrettinger | EML-filer i Archive Import maksimalt 375 MB, fem feilrettinger (Safe Senders List, CSV-import, loggdetaljer, feilbanner, utløpsdato for Azure Client Secret) |

## Archive Import: maksimalt 375 MB per EML-fil

Ifølge Release Notes gjelder det nå en grense for enkeltvise EML-filer i Archive Import: Hver fil kan være maksimalt 375 MB stor. Release Notes opplyser ikke om hvordan Proofpoint Essentials håndterer større filer (per 14. desember 2026). Hvis du planlegger import av eldre data, bør du på forhånd kontrollere om enkeltvise EML-filer er over 375 MB, og håndtere disse separat.

## Feilrettinger

Ifølge Proofpoint retter utgivelsen disse feilene:

- **Release & Approve som massehandling:** Adresser fra eget domene kunne feilaktig legges til i Safe Senders List. Etter at utgivelsen er rullet ut, bør du kontrollere om organisasjonens Safe Senders List inneholder oppføringer med egne domeneadresser som har oppstått via denne massehandlingen, og fjerne dem ved behov. Release Notes angir ikke et eget trinn for dette; eksisterende oppføringer nevnes ikke.
- **CSV-import:** En brukers primæradresse ble gjentatt i aliaskolonnene.
- **Loggdetaljer:** For meldinger med vedlegg stod det «Attachment: none» i loggdetaljene.
- **Integrasjoner:** Ved en vellykket integrasjon ble det vist et feilbanner.
- **Azure Client Secret:** Utløpsdatoen for Azure Client Secret i kundetabellen og i Azure-innstillingene samsvarer nå med hemmeligheten som Proofpoint Essentials faktisk bruker. Bruk den viste utløpsdatoen etter utrullingen til å planlegge fornyelsen av hemmeligheten i Entra-appen.

## Kjente problemer

Release Notes fra 14. desember 2026 nevner ingen kjente problemer. Ett punkt fra den forrige artikkelen gjenstår:

- **Graph-tillatelsen `Mail-Advanced.ReadWrite.All` (åpen):** Ifølge utgivelsen fra 12. november 2026 trenger One-Click Message Pull og Automatic Remediation denne Application Permission etter 1. januar 2027. Ifølge Microsoft 365 Developer Blog håndhever Microsoft begrensningen for redigering av sensitive egenskaper i sendte eller mottatte meldinger via Graph API fra 31. desember 2026; siden nevner ingen utsettelse (per 14. desember 2026). Desemberutgivelsen endrer ikke dette. Trinnene for Microsoft Integration App og manuelt opprettede Entra-applikasjoner finnes i artikkelen om [Proofpoint Essentials november 2026](/blog/proofpoint-essentials-november-2026).

## Anbefalt fremgangsmåte

Det kreves ingen tiltak for utgivelsen 14. desember 2026; Proofpoint ruller den ut til alle kunder innen 18. desember 2026. Hvis det ikke allerede er gjort, må du legge til tillatelsen `Mail-Advanced.ReadWrite.All` i Entra-appen for Proofpoint Essentials før 31. desember 2026 og sørge for at administratorgodkjenning gis. Etter utrullingen bør du kontrollere den nå korrekt viste utløpsdatoen for Azure Client Secret og Safe Senders List for oppføringer med egne domeneadresser. Før en Archive Import bør du kontrollere om enkeltvise EML-filer overskrider grensen på 375 MB.

## Kilder

1.  [Proofpoint Essentials: Release Notes](https://help.proofpoint.com/Essentials/Additional_Resources/Release_Notes): oppføringer fra 14. desember 2026 (utrulling innen 18. desember 2026, grense i Archive Import, fem feilrettinger) og fra 12. november 2026 (tillatelsen `Mail-Advanced.ReadWrite.All` fra 1. januar 2027).

2.  [Microsoft 365 Developer Blog: Graph API updates to sensitive email properties](https://devblogs.microsoft.com/microsoft365dev/graph-api-updates-to-sensitive-email-properties/): håndheving fra 31. desember 2026, Mail-Advanced-tillatelser med administratorgodkjenning, ingen utsettelse angitt.
