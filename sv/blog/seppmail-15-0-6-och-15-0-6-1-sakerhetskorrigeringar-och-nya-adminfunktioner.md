---
title: "SEPPmail 15.0.6 och 15.0.6.1: säkerhetsfixar och nya adminfunktioner"
navTitle: "SEPPmail 15.0.6"
description: "SEPPmail publicerade patchversionen 15.0.6 och snabbfixen 15.0.6.1 i juli 2026. Utöver åtgärdade sårbarheter i PDF-generering och PGP-bearbetning innehåller versionerna ett separat MFA-fält, LDAP-autentisering för admin-GUI:n samt fixar för RuleEngine, webbmail och REST-API:t."
date: "2026-07-29"
kategorie: "SEPPmail"
timeToRead: "5 min. lästid"
themen:
  - seppmail
slug: "seppmail-15-0-6-och-15-0-6-1-sakerhetskorrigeringar-och-nya-adminfunktioner"
translationId: "article-3046fc35b259929b"
draft: false
translationOf: seppmail-releases-15-0-6-und-15-0-6-1
translationSourceHash: 2fa5491ad2cf0aa6549374d851702c9e389ced43aaf48c389d08d86586723596
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:27:25.377Z
translationReview: automatic
url: https://rafaelpfister.ch/sv/blog/seppmail-15-0-6-och-15-0-6-1-sakerhetskorrigeringar-och-nya-adminfunktioner
---

# SEPPmail 15.0.6 och 15.0.6.1: säkerhetsfixar och nya adminfunktioner

SEPPmail publicerade patchversionen 15.0.6 den 21 juli 2026 och snabbfixen 15.0.6.1 en dag senare. Patchversionen åtgärdar flera sårbarheter, uppdaterar OpenSSH och OpenSSL samt ger märkbara förbättringar för administrationen. Snabbfixen korrigerar två fel i RuleEngine som introducerades eller blev synliga med 15.0.6. Ändringarna berör även apparater som körs som HIN Mailgateway, eftersom de bygger på samma SEPPmail-firmware.

## Snabbfix 15.0.6.1 från den 22 juli 2026

Snabbfixen åtgärdar två punkter i RuleEngine. För det första förhindrade ett odefinierat värde i Message-objektet att loggposter skrevs till e-postloggen. Berörda meddelanden passerade därmed systemet utan loggning. För det andra identifierar RuleEngine nu riktningen för arkiverade e-postmeddelanden, så att deras leverans hanteras korrekt.

Den som redan har installerat 15.0.6 eller planerar uppdateringen bör gå direkt till 15.0.6.1.

HIN-apparaterna verkar också ha fått snabbfixen: En HIN Mailgateway med installerad version 15.0.6-RC-42-g278c81f84 rapporterar numera 15.0.6-RC-88-g916e513cc som nästa version i 15.0-grenen. RC-beteckningarna för HIN-firmware kan inte direkt kopplas till en SEPPmail-version, men tidpunkten för erbjudandet talar för snabbfixen.

## Säkerhetsfixar i 15.0.6

Den viktigaste delen av patchversionen är tre fixar i säkerhetsarkitekturen:

- En möjlig path traversal-sårbarhet i PDF-genereringen har åtgärdats. Den upptäcktes av InfoGuard.
- Allt innehåll som dekrypteras med PGP Base64-kodas nu för att förhindra MIME structure injection.
- Funktionen hashencrypt har lagts om till AES-256-CBC med PBKDF2.

Därtill kommer uppdaterade bibliotek: OpenSSH 10.4 och OpenSSL 3.0.21 åtgärdar tillsammans över tjugo CVE:er. Bara av dessa skäl rekommenderas uppdateringen för produktionssystem.

## Nya funktioner för administrationen

Tre ändringar i admin-GUI:n märks i vardagen:

- **Separat MFA-inmatningsfält:** Den andra faktorn behöver inte längre läggas till lösenordet, utan har ett eget fält. Det eliminerar en långvarig felkälla vid inloggning.
- **LDAP-autentisering för admin-GUI:n:** Administratörer kan nu autentisera sig mot en extern LDAP-server i stället för att underhålla lokala konton på apparaten. Konfigurationen beskrivs i artikeln om [anslutning av admin-GUI:n till Active Directory](/blog/seppmail-admin-gui-ldap-authentifizierung). Om HIN Mailgateway också har fått denna funktion testar jag fortfarande och kompletterar sedan artikeln; eftersom HIN använder samma firmwarebas utgår jag från det.
- **AutoRenew-knapp för MPKI:** I inställningarna för MPKI-anslutningen kan den automatiska certifikatförnyelsen startas manuellt via «Trigger AutoRenew...» .

Dessutom använder apparaten nu konsekvent giltiga tidszoner (standard: Europe/Zurich), och System Object ID under System >> Advanced View valideras som en giltig OID.

## E-postbearbetning och webbmail

Fyra punkter har korrigerats i RuleEngine. Hanteringen av ämnesrader fungerar nu även vid okänd kodning. Meddelanden studsar om en signatur uttryckligen begärs men inte kan skapas; tidigare kunde sådana meddelanden fortsätta osignerade. Arkivkopior passerar nu leveransfunktionen och får därmed ARC-rubriker. Och för PGP-meddelanden utan MDC-data ignoreras MDC-fel i stället för att störa bearbetningen.

I webbmailen (GINA) har fyra fel åtgärdats: Den automatiska raderingen av oregistrerade konton efter att respitperioden löpt ut fungerar igen, funktionen hashdecrypt gav i vissa fall ett falskt positivt dekrypteringsresultat, tillägg av en bilaga tömde fälten Till och CC, och tidsvisningen i SMS-loggarna var felaktig.

## REST-API, kluster och säkerhetskopiering

REST-API:t får fixar i flera ändpunkter: /system/ifaliasconfig (hantering av null-värden), /system/applySysconfig (åtkomstkonfiguration), /crypto/domain/{domainName} (uppladdning av domäncertifikat) samt GET och POST /ssl/csr. Tidsgränsen för REST-anrop har höjts från 300 till 900 sekunder, vilket gör långvariga förfrågningar, såsom större konfigurationsändringar, mer tillförlitliga.

I klusterdrift blockerade tidigare en befintlig CARP-IP IP-inställningarna för en ny medlem; detta har åtgärdats. Före den dagliga skapandet av ögonblicksbilder kontrollerar säkerhetskopieringen nu dessutom om databasen är skadad innan ögonblicksbilden skrivs.

## Koppling till inloggningsavbrottet under 15.0.5

Vid uppdatering av ett kluster till 15.0.5 kunde inloggningen sluta fungera på båda noderna. Felbilden och återställningen beskrivs i artikeln om [inloggningsavbrottet efter uppdateringen till 15.0.5](/blog/hin-update-issue-version-15.0.5). Tillverkaren kände redan då till problemet och utlovade en fix i en kommande version.

I release notes för 15.0.6 finns nu exakt en post som passar denna felbild: «prevent password rehashing when cluster members use different firmware versions». Under en klusteruppdatering kör noderna ofrånkomligen tillfälligt med olika firmwareversioner. Om en nod under denna fas beräknar lösenordshashar på nytt och replikerar dem till klustret, passar hasharna inte längre i den andra versionen, och inloggningen misslyckas på båda noderna, precis som vid det då observerade avbrottet. Release notes nämner inte uttryckligen inloggningsavbrottet, men posten täcker exakt den konstellation som hade utlöst det. Orsaken är därmed hanterad i 15.0.6; nödproceduren med upplösning av klustret som krävdes i 15.0.5 bör inte längre behövas vid framtida uppdateringar.

## Mindre fixar

I e-postloggen har datumssorteringen korrigerats, som tidigare sorterade alfabetiskt i stället för kronologiskt, och den visade storleken för LFT-meddelanden stämmer åter. Åtkomst till obefintliga X-rubriker loggas inte längre. CertCentral-anslutningen för MPKI hanterar inmatnings- och REST-fel på ett mer robust sätt.

## Bedömning

De två RuleEngine-felen i snabbfixen talar för att hoppa över 15.0.6 och använda 15.0.6.1 direkt. Skapa ögonblicksbilder av båda noderna före uppdateringen för kluster och följ uppdateringsordningen i tillverkarens dokumentation. Inloggningsavbrottet under 15.0.5 har visat varför denna förberedelse inte bara är en formalitet.

## Källor

1.  [SEPPmail-dokumentation – «Revision History»](https://docs.seppmail.com/ch/20_revision-history.html): Officiella release notes för 15.0.6 och 15.0.6.1 med alla enskilda punkter.

2.  [HIN Mailgateway 15.0.5: Åtgärda inloggningsavbrott efter klusteruppdateringen](/blog/hin-update-issue-version-15.0.5): Varför ögonblicksbilder och rätt uppdateringsordning i klustret är avgörande.
