---
title: "RustDesk 1.5.3: anslutning med godkännande, kontrollerade relay-mål och härdad Windows-IPC"
navTitle: "RustDesk 1.5.3"
description: "RustDesk 1.5.3 möjliggör lösenordsfria anslutningar med godkännande från motparten, accepterar relay-förfrågningar endast för erbjudna adresser och autentiserar IPC-pipes i Windows. Serverstrategier får inte längre ändra känsliga inställningar. En uppdatering av alla klienter rekommenderas."
date: "2026-11-11"
kategorie: "Fjärrunderhåll och support"
timeToRead: "5 min läsning"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-3-anslutning-med-godkannande-verifierade-relay-mal-och-hardad-windows-ipc"
translationId: article-557eece28ec889f1
translationOf: rustdesk-1-5-3
translationSourceHash: 514f53bd3d54bedf2f91dd04006d448eed435ae9f456d14aab12ed2aa032295d
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:36:43.723Z
translationReview: automatic
url: https://rafaelpfister.ch/sv/blog/rustdesk-1-5-3-anslutning-med-godkannande-verifierade-relay-mal-och-hardad-windows-ipc
---

# RustDesk 1.5.3: anslutning med godkännande, kontrollerade relay-mål och härdad Windows-IPC

RustDesk släppte klientversion 1.5.3 den 9 november 2026, åtta dagar efter 1.5.1. Version 1.5.2 finns inte listad på releasesidan. Utgåvan innehåller en ny funktion (anslutningsupprättande med godkännande från motparten), en ändring av relay-logiken och 22 felrättningar. Flera av dem rör säkerhetsrelevanta processer: kontroll av relay-adresser och relay-UUID:er, autentisering av Named Pipes i Windows, låsta konfigurationsnycklar i serverstrategier samt återigen installerarens överlämning i Windows. Tillverkaren nämner ingen CVE eller Security Advisory för detta (status 11 november 2026). Utgåvan riktar sig till alla som driver RustDesk-klienter, särskilt under Windows och med egen server. Föregående status med signerade uppdateringar och Trusted Devices V2 beskrivs i artikeln [RustDesk 1.5.1: signerade uppdateringar, Trusted Devices V2 och härdning av filöverföring](/blog/rustdesk-1-5-1).

## Versionerna i korthet

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 1.5.3 | 09.11.2026 | Klientutgåva | Request approval, relay endast till erbjudna adresser, IPC-autentisering i Windows, låsta nycklar i strategier, installerarfixar (F-Secure, Junction), fixar för macOS, DRM, Wayland, Android och iOS |

Open-source-servern (`rustdesk-server`) har inte fått någon ny utgåva; den senaste versionen är fortfarande 1.1.16 från den 20 juli 2026.

## Ny funktion: Request approval

Med PR #16784 går det att upprätta en anslutning utan RustDesk-lösenord. Motparten måste godkänna den i en dialogruta. Enligt PR:en skickar klienten i detta läge inget lösenord från någon källa, inte heller från lokal lagring eller adressboken. Ett uttryckligen angivet lösenord ignoreras. Valet visas som undermenyn ”Request approval” i ID-rullgardinsmenyn och i peer-kortens menyer, i varje fall med de anslutningstyper som plattformen och motparten stöder (anslutning, filöverföring med mera).

För skript och genvägar anger PR:en kommandoradsparametern `--request-approval` och URI-parametern `request-approval=true`. Läget behålls vid återanslutning, när en session flyttas till ett annat fönster och vid ytterligare anslutningar från fjärrverktygsfältet. Normala anslutningar behåller sitt tidigare lösenordsbeteende.

Enligt PR:en gäller följande begränsningar:

- De tillgängliga autentiseringsmetoderna förhandlas inte med motparten. Om endast lösenordsinloggning är tillåten där eller om begränsningar gäller vid inloggningsskärmen, gäller dessa som tidigare.
- Om det redan finns ett fönster för samma peer och samma anslutningstyp aktiverar RustDesk det utan att ändra inloggningssätt. Stäng först den befintliga sessionen för en ny anslutning med godkännande.
- Vid tunnelmultiplexering kan en redan godkänd tunnel återanvändas utan ny förfrågan.

PR:en innehåller inga uppgifter om kompatibilitet med äldre versioner hos motparten.

## Relay endast till erbjudna adresser

PR #16858 stänger en lucka i relay-förhandlingen. Tidigare tog den kontrollerade sidan okontrollerat över relay-adressen och UUID:n från ett vidarebefordrat `RequestRelay`-meddelande och anslöt till den angivna adressen. Nu sparar den kontrollerade sidan de relay-adresser som erbjudits den, samt det relay som den själv skulle välja (högst 32 poster, giltiga i tio minuter från senaste meddelandet). Den förkastar förfrågningar med ett annat relay före namnupplösningen. Båda sidor avvisar dessutom UUID:er som är tomma eller längre än 128 byte, eller som innehåller andra tecken än ASCII-bokstäver, siffror, `-` och `_`. Enligt PR:en motsvarar detta kontrollen som hbbs redan utför.

En avvisad förfrågan får inget svar, och controllerns relay-försök löper därför ut i en timeout i stället för att ge ett felmeddelande. Ett relay som du tar bort från konfigurationen accepteras senast tio minuter efter sitt senaste meddelande.

För operatörer av en egen server är en begränsning relevant: Körs hbbs med det som föråldrat markerade alternativet `--mask`, avvisas återgången till ett relay efter ett misslyckat WebRTC-försök om hbbs har skrivit om relay-adressen för LAN. Denna punkt var fortfarande öppen vid sammanslagningen. Kontrollera om din hbbs-instans använder `--mask` och testa relay-anslutningar efter uppdateringen.

## Ytterligare säkerhetsrelevanta fixar

- **Windows-IPC (PR #16755):** Enligt PR:en kunde andra användare tidigare skapa ytterligare serverinstanser av Named Pipes för huvud- och tjänste-IPC och därigenom fånga upp anslutningar till RustDesk, läsa IPC-data eller förfalska konfigurationssvar. Klienter öppnar nu pipes utan denna rättighet och autentiserar servern före datautbytet. Tjänste-pipes måste ägas av SYSTEM. Enligt PR:en är en denial of service fortfarande möjlig om en angripare först reserverar pipe-namnet, och äldre versioner med öppnare åtkomstregler kan inte ansluta förrän efter uppdateringen.
- **Strategier (PR #16696):** Strategier som servern distribuerar via heartbeat får inte längre ändra känsliga inställningar. Bland annat är `api-server`, `custom-rendezvous-server`, `relay-server`, `key`, `2fa`, `bot`, `enable-trusted-devices`, `trusted-device-expiration-days` och `websocket-port` låsta. Fortsatt möjliga att ange är exempelvis `approve-mode`, `verification-method`, `access-mode`, `whitelist`, `id-whitelist` och `allow-auto-update`. Avvisade nycklar loggas utan sina värden. Författaren beskriver uttryckligen ändringen som en begränsad härdning: strategisvar är fortfarande inte autentiserade.
- **Windows-installeraren (PR #16889, #16908, #16871):** Överlämningen via en Named Pipe, som infördes i 1.5.1, har åter tagits bort eftersom den enligt PR:en hindrade installation och ”Stop service” på system med F-Secure DeepGuard (fel `0x800700E8`). Skyddet av de förberedda filerna bygger nu på de restriktiva DACL:erna från 1.5.1 och på egna staging-kataloger, vars handles förblir öppna under överlämningen. Om `C:\Windows\Temp` omdirigeras via en Junction använder installeraren i stället systemets ProgramData-katalog, i stället för att avbryta med ett fel.
- **macOS (PR #16729, #16879):** Privacy Mode stängs av när sessionen avslutas före låsningen, och tjänstedaemonen startar direkt i stället för via `sh`.
- **IP-vitlista (PR #16692):** Blanksteg runt poster i IP-vitlistan ignoreras.

Om installationen i Windows avbryts med F-Secure bör du testa 1.5.3 på en berörd enhet före bred utrullning. Enligt PR #16889 inväntades fortfarande bekräftelse från rapportören av F-Secure-fixen vid sammanslagningen. Om du hittills distribuerar konfigurationsvärden som API-, ID- eller relay-servrar via strategier måste du framöver ange dem på annat sätt.

## Felrättningar per plattform

- **Windows:** Avinstallationen fortsätter efter fel vid konfigurationssynkronisering, tjänste-IPC försöks på nytt innan GUI:t avslutas och Clipboard-Owner-markören skrivs först.
- **Linux:** Inloggningsskärmen under greetd med Wayland tillhandahålls via DRM, oförändrat skärminnehåll kodas inte om under DRM och oassocierade Wayland-capture-fel visas med sitt faktiska meddelande i stället för ”x11 expected”.
- **Android:** inga fler krascher vid urklippsinnehåll över 1 MB, ramar kopieras före image-frisläppning och hebreiska och indonesiska mappas korrekt från gamla locale-koder.
- **iOS:** startskärmen följer systemets Dark Mode.
- **Övrigt:** Port forwarding håller KCP-handtaget öppet och skickar en stängningsorsak, sidofälten i godkännandefönstret stannar på den aktuella skärmen i Windows, ljudindataenheter söks endast under indataenheter och minsta storleken för Sciter-huvudfönstret skalas inte längre dubbelt.

## Kända problem

- **Rollback-skydd vid signerade uppdateringar (från 1.5.1):** öppet. Release Notes för 1.5.3 nämner ingen ändring av detta.
- **Portabel variant i Windows (från 1.5.1):** Enligt PR #15914 hade härdningen flyttats till en separat branch. Release Notes för 1.5.3 nämner ingen ändring av detta.
- **Trusted Devices V2 (från 1.5.1):** De kända begränsningarna (asynkron återkallelse, utgång enligt värdens systemklocka) behandlas inte i Release Notes för 1.5.3.
- **Relay-fallback med `--mask` (nytt):** öppet enligt PR #16858.
- **Pipe-namn redan reserverat (nytt):** Denial of service är fortfarande möjligt enligt PR #16755.
- **Avbruten UAC-förfrågan (nytt):** Enligt PR #16889 blir de förberedda filerna kvar i den skyddade katalogen och kan tas bort av en administratör.
- **Strategisvar (nytt):** fortfarande inte autentiserade. Vid driftsättningar med HTTP i stället för HTTPS kan de fortsatt tillåtna alternativen enligt PR #16696 manipuleras.

## Rekommenderat tillvägagångssätt

Målversionen för alla klienter är 1.5.3. Eftersom äldre versioner enligt PR #16755 inte kan ansluta till de härdade IPC-pipes förrän efter uppdateringen, bör du under Windows uppdatera alla RustDesk-komponenter på en enhet samtidigt. Kontrollera före utrullningen om du distribuerar serveradresser eller nycklar via strategier, om hbbs körs med `--mask` och om F-Secure används på målsystemen. API-servern bör vara tillgänglig via HTTPS, vilket redan rekommenderades för 1.5.1. Open-source-servern behöver inte uppdateras för denna utgåva. Release Notes innehåller inga uppgifter om supportperioder (status 11 november 2026).

## Källor

1.  [GitHub: RustDesk Release 1.5.3](https://github.com/rustdesk/rustdesk/releases/tag/1.5.3): Release Notes med datum, ny funktion, ändring och felrättningar.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): versionslista utan release 1.5.2.

3.  [GitHub: PR #16784, request approval](https://github.com/rustdesk/rustdesk/pull/16784): förlopp, parametrar och begränsningar för anslutning med godkännande.

4.  [GitHub: PR #16858, relay endast till erbjudna adresser](https://github.com/rustdesk/rustdesk/pull/16858): allowlist för relay-adresser, UUID-kontroll och begränsning med `--mask`.

5.  [GitHub: PR #16755, Windows IPC server auth](https://github.com/rustdesk/rustdesk/pull/16755): skydd av Named Pipes, kompatibilitet och kvarvarande risk.

6.  [GitHub: PR #16696, låsta nycklar i strategier](https://github.com/rustdesk/rustdesk/pull/16696): låsta och fortsatt tillåtna alternativ, avsaknad av autentisering av svaren.

7.  [GitHub: PR #16889, borttagning av pipe-överlämning i installeraren](https://github.com/rustdesk/rustdesk/pull/16889): koppling till F-Secure DeepGuard och beteende vid avbruten UAC-förfrågan.

8.  [GitHub: PR #16908, skydd av installerarens katalog](https://github.com/rustdesk/rustdesk/pull/16908): egna staging-kataloger med öppna handles.

9.  [GitHub: PR #16871, installerar-staging vid Junction](https://github.com/rustdesk/rustdesk/pull/16871): användning av ProgramData vid omdirigerad Windows Temp.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): inga publicerade Advisories (status 11 november 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): senaste serverversion 1.1.16 från den 20 juli 2026.

12.  [RustDesk 1.5.1: signerade uppdateringar, Trusted Devices V2 och härdning av filöverföring](/blog/rustdesk-1-5-1): föregående release-status.
