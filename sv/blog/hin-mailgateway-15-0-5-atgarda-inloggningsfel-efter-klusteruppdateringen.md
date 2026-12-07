---
slug: "hin-mailgateway-15-0-5-atgarda-inloggningsfel-efter-klusteruppdateringen"
title: "HIN Mailgateway 15.0.5: Åtgärda inloggningsfel efter klusteruppdateringen"
navTitle: "Inloggningsfel 15.0.5"
description: "Efter uppdatering av ett HIN Mailgateway-kluster till version 15.0.5 slutar inloggningen att fungera på båda noderna efter några minuter. Denna metod återställer appliances kontrollerat."
date: "2026-06-19"
kategorie: "HIN-Gateway"
timeToRead: "3 min lästid"
themen:
  - hin-gateway
draft: false
translationOf: "hin-update-issue-version-15.0.5"
translationId: article-bd1908eec39f9c26
translationReview: automatic
translationSourceHash: 1ee38bdd10e03db6620fec1632b3064c1d6adbaeccb20b65e5dcf44e56127712
translatedAt: 2026-12-07T03:31:14.005Z
translationModel: gpt-5.6-terra
aktualisiert: 2026-10-25
url: https://rafaelpfister.ch/sv/blog/hin-mailgateway-15-0-5-atgarda-inloggningsfel-efter-klusteruppdateringen
---

# HIN Mailgateway 15.0.5: Åtgärda inloggningsfel efter klusteruppdateringen

Vid uppdatering av en HIN Mailgateway från 14.1.4.2 till 15.0.5 kan ett fel i klusterreplikeringen göra att inloggningen slutar fungera på båda appliances. Enskilda system påverkas inte. Tillverkaren känner till problemet och planerar en korrigering i en kommande version.

**Uppdatering den 29 juli 2026:** Den aviserade korrigeringen är här. Patchversionen 15.0.6 undertrycker lösenordsrehashning när klustermedlemmar kör olika firmwareversioner. Det är exakt den konstellation som utlöste felet som beskrivs här. Kontexten finns i artikeln om [SEPPmail 15.0.6 och 15.0.6.1](/blog/seppmail-releases-15-0-6-und-15-0-6-1); följande återställningsprocedur är fortfarande relevant för kluster som ännu uppdaterar till 15.0.5.

## Felbild

Omedelbart efter uppdateringen går det fortfarande att öppna webbgränssnittet. Efter cirka tio minuter misslyckas inloggningen på båda klusternoderna. Att felet uppstår med fördröjning och på båda systemen tyder på att den replikerade klusterkonfigurationen är orsaken.

## Återställning

Följande steg ändrar klusterkonfigurationen. Aktuella säkerhetskopior och klusteridentifieraren måste finnas tillgängliga i förväg.

1. Återställ de samtidigt skapade ögonblicksbilderna av båda klusternoderna.
2. Låt en nod vara avstängd efter återställningen.
3. På den aktiva noden ska du först ladda ner klusteridentifieraren och därefter upplösa klustret.
4. Observera: Efter upplösningen startar appliance omedelbart om utan ytterligare bekräftelse.

![](../images/hin-update-issue-version-15.0.5/YSaXyzS9jLOD9utH0H2AEDOdnjI.png)

5. Uppdatera den första noden till version 15.0.5 och stäng sedan av den.
6. Starta den andra noden och upprepa samma steg där.
7. Bygg inte upp klustret igen enligt tillverkarens dokumentation förrän båda systemen fungerar var för sig och har samma versionsnivå.

Detta förfarande förhindrar att en felaktig konfiguration replikeras mellan noderna igen under uppdateringen.

## Ändringshistorik

- **25 oktober 2026:** Korrigerat: Uppdateringsordningen i klustret är enligt SEPPmail-dokumentationen backend före frontend, inte tvärtom.

## Källor

1. [SEPPmail-dokumentation – «Kluster / hög tillgänglighet»](https://docs.seppmail.com/ch/04_com_09_cl_01_general.html): Klustertyper och replikering av konfigurationen över alla noder.
2. [SEPPmail-dokumentation – «Administration»](https://docs.seppmail.com/de/07_mi_11_adm__administration.html): Uppdateringsordning i klustret (backend före frontend) och kravet på identiska versionsnivåer.
3. [HIN Mailgateway: Backup & Disaster Recovery i klustret](/blog/hin-mailgateway-backup-disaster-recovery): Fördjupad genomgång av klusterreplikering, säkerhetskopiering och återställning.
