---
title: "RustDesk 1.5.4: Unix-IPC med peer-kontroll, Telegram-2FA utan TLS-reservväg och installationsprogram utan brandväggsregler"
navTitle: "RustDesk 1.5.4"
description: "RustDesk 1.5.4 kontrollerar avsändarna av IPC-meddelanden under Linux och macOS, håller Telegram-bottoken borta från loggar och anslutningar utan giltigt certifikat samt kräver tangentbordsbehörighet under Android. Nytt är bland annat en installationsparameter för att undvika brandväggsregler och DRM-inspelning i alla Linux-paket. En uppdatering av alla klienter rekommenderas."
date: "2026-12-07"
kategorie: "Fjärrsupport och support"
timeToRead: "6 min lästid"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-4-unix-ipc-med-peer-kontroll-telegram-2fa-utan-tls-reservvag-och"
translationId: article-7749e048aece8765
translationOf: rustdesk-1-5-4
url: https://rafaelpfister.ch/sv/blog/rustdesk-1-5-4-unix-ipc-med-peer-kontroll-telegram-2fa-utan-tls-reservvag-och
translationSourceHash: 7cdeb674e741531d9d4a541605cf6c2aeb9e07e7c34e567a0d9ea63012af02ca
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T04:25:12.961Z
translationReview: automatic
---

# RustDesk 1.5.4: Unix-IPC med peer-kontroll, Telegram-2FA utan TLS-reservväg och installationsprogram utan brandväggsregler

RustDesk publicerade version 1.5.4 av klienten den 5 december 2026, knappt fyra veckor efter 1.5.3. Utgåvan innehåller tio nya funktioner, två ändringar och 54 felrättningar. Säkerhetsrelevanta är kontrollen av peer-autentiseringsuppgifter för Unix-IPC under Linux och macOS, hanteringen av Telegram-bottoken vid tvåfaktorsinloggning, den genomdrivna tangentbordsbehörigheten under Android och att det förinställda adressbokslösenordet utelämnas vid Sysinfo-uppladdning. Tillverkaren nämner ingen CVE eller Security Advisory för detta (status 7 december 2026). För administratörer är dessutom den nya installationsparametern `FIREWALLRULES` under Windows, DRM-inspelning i alla Linux-paket och det konfigurerbara heartbeat-intervallet till API-servern relevanta. Föregående version beskrivs i artikeln [RustDesk 1.5.3: Anslutning med godkännande, kontrollerade relay-mål och härdad Windows-IPC](/blog/rustdesk-1-5-3).

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 1.5.4 | 05.12.2026 | Klientutgåva | Unix-IPC-autentisering, Telegram-token utan logg och TLS-reservväg, Android-tangentbordsbehörighet, inget adressbokslösenord i Sysinfo-uppladdning, `FIREWALLRULES` för Windows-installationsprogrammet, DRM-inspelning i alla Linux-paket, heartbeat-intervall, rustls 0.23.46, 54 felrättningar |

Mellan 1.5.3 och 1.5.4 anges endast nightly-builden på releasesidan. Open-source-servern (`rustdesk-server`) har inte fått någon ny utgåva, den senaste versionen är fortfarande 1.1.16 från den 20 juli 2026.

## Säkerhetsrelevanta korrigeringar

### Unix-IPC med kontroll av peer-autentiseringsuppgifter (PR #17235)

Under Linux och macOS kontrollerar huvudlyssnaren kärnans peer-autentiseringsuppgifter innan den bearbetar IPC-meddelanden. Enligt PR:en gäller detta bland annat konfigurationssynkronisering samt lösenords- och autentiseringsuppgiftsändringar, som tidigare inte kontrollerades mot avsändarens identitet. Lyssnaren accepterar nu endast root eller den egna UID:n, och för installerade versioner dessutom endast den förväntade körbara filen. Root-administrationskommandon kontrollerar serverns UID och körbara fil innan de skickar konfiguration eller autentiseringsuppgifter, och tjänstsynkroniseringsmeddelanden från icke-root-klienter måste matcha UID och PID för processen som håller användarens socket. PR:en mergades den 30 november 2026.

PR:en nämner följande begränsningar:

- Om en fortfarande körande lyssnare efter en paketuppgradering inte kan lösa sin egen sökväg till den körbara filen, avvisar den övertagandet. Åtgärd enligt PR:en: starta om processen som håller socketen.
- Om den installerade och den portabla kopian delar UID och socket beror resultatet på vilken kopia som håller socketen. Hantera en installerad lyssnare med GUI:t från samma installation.
- Under Nix avvisar lyssnaren peers vars körbara fil pekar på en annan `/nix/store`-sökväg. En uppgradering med blandade generationer är enligt författaren inte testad.

### Telegram-bottoken vid tvåfaktorsinloggning (PR #17375)

Telegram Bot API förväntar sig token i URL-sökvägen. Enligt PR:en skrev RustDesk tidigare token i loggfilen vid varje 2FA-inloggning om `api.telegram.org` inte var nåbart. Vid ett TLS-fel upprepade klienten dessutom begäran med accepterade ogiltiga certifikat, så att en part i nätverkssökvägen kunde få token och 2FA-kod. RustDesk skickar nu Telegram-förfrågningar en gång via rustls med certifikatkontroll (på skrivbordet mot operativsystemets rotcertifikat), utan reservväg och utan URL i felmeddelanden. Debug-utdata maskerar tokenfälten.

Nätverk med TLS-interception vars CA operativsystemet inte litar på når därmed inte längre Telegram; författaren beskriver detta som avsiktligt. Om du använder Telegram för 2FA bakom en sådan proxy måste interceptions-CA:n finnas i systemets certifikatlagring eller Telegram undantas från interceptionen. PR:en nämner inga åtgärder för loggfiler från äldre versioner.

### Ytterligare korrigeringar

- **Android-tangentbordsbehörighet (PR #17061):** Enligt PR:en vidarebefordrades mus-, touch- och tangentbordsinmatningar från motparten även när tangentbordsbehörigheten var inaktiverad. Nu kontrollerar alla tre hanterare behörigheten först. Som beteendeförändring väcker ett klick från motparten inte längre skärmen när inmatning inte är tillåten; vid sessioner med enbart visning måste användaren vid enheten slå på skärmen.
- **Sysinfo-uppladdning (PR #17130):** Det förinställda adressbokslösenordet skickas inte längre med systeminformationen till API-servern. Övrig systeminformation överförs fortfarande.
- **Privacy Mode (PR #17090, #17333):** Korrigeringar vid initiering och återställning efter en skärmkrasch.
- **Root-terminaler under Linux (PR #17395):** begränsade till det aktiva root-skrivbordet.
- **Urklipp (PR #17065, #17113):** Urklippstjänster startar först efter auktorisering, och under Windows har en läcka i urklippssvar åtgärdats.
- **rustls (PR #17371):** uppdaterat till 0.23.46.

## Nya funktioner för drift och distribution

### Windows-installationsprogram utan brandväggsregler (PR #17107)

Installationsprogrammet har parametern `FIREWALLRULES`. PR:en anger följande anrop:

```powershell
msiexec /i RustDesk.msi /qn FIREWALLRULES=N
RustDesk.exe --silent-install FIREWALLRULES=N
```

<details class="options-details">
<summary>Förklaringar av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `/i RustDesk.msi` | installerar MSI-paketet |
| `/qn` | installation utan användargränssnitt |
| `--silent-install` | tyst installation med EXE-installationsprogrammet |
| `FIREWALLRULES=N` | skapar inga brandväggsregler; `Y`, `y` eller `1` skapar dem, `N`, `n` eller `0` utelämnar dem |

</details>

Utan parameter använder installationsprogrammet det sparade valet, annars skapar det reglerna. Båda installationsprogrammen sparar valet i registret, så att MSI-uppgraderingar och EXE-nyinstallationer tar över det. En avinstallation tar alltid bort brandväggsreglerna och raderar även det sparade valet; efter en fullständig avinstallation kräver en nyinstallation parametern igen. Alternativet finns endast på kommandoraden. Enligt PR:en kan uppgraderingsavinstallationen av ett äldre paket tillfälligt skapa reglerna igen innan det nya paketet tar bort dem.

### DRM-inspelning i alla Linux-paket (PR #17089)

DRM/KMS-inspelning finns inte längre i det separata paketet `rustdesk-unattended-wayland`, utan ingår i alla Linux-paket (deb, rpm, SUSE-rpm, Arch). Deb-paketet ersätter `rustdesk-unattended-wayland`. Funktionen är avstängd som standard och aktiveras med alternativet `allow-drm-capture`: i GUI:t (kryssrutan ”Use DRM screen capture” i Wayland-avsnittet i de allmänna inställningarna), via `sudo rustdesk --option allow-drm-capture Y` eller genom en policy respektive en Custom Client.

Enligt PR:en gäller följande:

- Den som byter från `rustdesk-unattended-wayland` hittar DRM-inspelning avstängd och måste aktivera den.
- En ändring av alternativet startar om alla `--server`-processer, kopplar från pågående sessioner och avslutar öppna terminalsessioner.
- Alla lokala användare som kan öppna GUI:t kan aktivera alternativet för hela systemet. Om detta inte ska vara möjligt, ange värdet via en policy eller en Custom Client.
- Om libdrmtap inte kan läsas in (exempelvis vid gammal glibc) döljs alternativet och meddelandet, och inspelningen fortsätter via PipeWire.

### Ytterligare nyheter

- **Heartbeat-intervall (PR #17256):** Alternativet `api-idle-heartbeat-interval-seconds` fastställer hur ofta en inaktiv enhet skickar ett heartbeat till API-servern. Standard är 15 sekunder och tillåtna värden är 15 till 300 sekunder. Enligt PR:en är detta avsett för enheter med volymbaserad anslutning. Vid byte av API-server skickas omedelbart ett heartbeat.
- **Custom Clients (PR #16968, #17092, #17318):** egen text för Quit-knappen för Incoming-only-klienter, döljande av inloggning med användarnamn och lösenord, döljande av åtgärder och menyer i sessionsverktygsfältet.
- **macOS (PR #17135):** visning av en fjärrkamera.
- **Övrigt:** tangentbordsläge i visningsinställningarna (PR #17236), Linux-build för riscv64 i CI (PR #16374), storleksändringsbara sidofält för adressbok och nåbara enheter (PR #17153). Det föråldrade SELinux-informationskortet har tagits bort (PR #17197).

## Felrättningar efter plattform

- **macOS:** Panic vid start, avbruten ljudinspelning vid avbrott i ScreenCaptureKit-strömmen, utmatning av DMG vid uppdatering, fil-URL:er i urklipp.
- **Windows:** enhetsvisning vid sortering, filstorlekar i fillistor, Unicode vid Auto-Type, navigeringsknappar med Extended-flagga, kontroll av uppdateringar i registret, meddelande vid saknad tjänst, 32-bitars terminalhjälpare (ConPTY), ikonstorlekar.
- **Linux:** fönsterlayout efter minimering, horisontell rullning via uinput, relativ musrörelse, tomma X11-markörer, transparent bakgrund från Flutter 3.27, ingen start av `--server` i viloläge, AppImage på aarch64.
- **Wayland:** icke-tilldelade strömmar, portaler endast med DMA-BUF (t.ex. niri), inget urvalsmeddelande vid befintlig restore-token, diskreta rullningssteg.
- **Android:** loggväxel, synkronisering av Input Service, orientering för den virtuella musen, filhanterare ovanför navigeringsfältet.
- **Övrigt:** språkval för norska, ordning för libsodium-initiering, felvidarebefordran vid TCP och WebSocket, leverans av avslutsorsaken vid nedstängning, filjämförelse med ändringstid i hela sekunder.

## Kända problem

- **Rollback-skydd vid signerade uppdateringar (från 1.5.1):** öppet. Release Notes för 1.5.4 nämner ingen ändring.
- **Portabel variant under Windows (från 1.5.1):** Release Notes för 1.5.4 nämner ingen ändring.
- **Trusted Devices V2 (från 1.5.1):** De kända begränsningarna (asynkront återkallande, utgång enligt värdens systemklocka) behandlas inte i Release Notes för 1.5.4.
- **Relay-reservväg med `--mask` (från 1.5.3):** Release Notes för 1.5.4 nämner ingen ändring.
- **Pipe-namn upptaget i förväg (från 1.5.3):** Release Notes för 1.5.4 nämner ingen ändring.
- **Policysvar (från 1.5.3):** fortfarande inte autentiserade. Release Notes för 1.5.4 nämner ingen ändring.
- **Övertagande av Unix-IPC-lyssnaren (nytt):** Efter en paketuppgradering kan övertagandet misslyckas om den gamla lyssnaren inte kan lösa sin sökväg till den körbara filen (PR #17235). Under macOS loggar den gamla lyssnaren enligt reviewen ett avslag trots att övertagandet lyckas.
- **Android-gester (nytt):** Om behörigheten dras in under en svep- eller dragrörelse kan Input Service enligt PR #17061 förbli mitt i gesten.
- **DRM-inspelning (nytt):** Enligt PR #17089 var aarch64- och Arch-paket, GDM-greeter och SELinux under Fedora/RHEL inte verifierade vid mergningen.

## Rekommenderat tillvägagångssätt

Uppdatera alla klienter till 1.5.4. Under Linux och macOS ska du efter paketuppgraderingen utgå från att den körande RustDesk-processen måste startas om om GUI:t inte ansluter till lyssnaren (PR #17235). Kontrollera före utrullningen om du använder Telegram-2FA bakom en TLS-interception-proxy, om brandväggsregler under Windows ska undertryckas med `FIREWALLRULES=N` och om Linux-enheter hittills använder `rustdesk-unattended-wayland`; där måste DRM-inspelning aktiveras efter uppdateringen. Open-source-servern behöver inte uppdateras för denna utgåva. Release Notes innehåller inga uppgifter om supportperioder (status 7 december 2026).

## Källor

1.  [GitHub: RustDesk Release 1.5.4](https://github.com/rustdesk/rustdesk/releases/tag/1.5.4): Release Notes med datum, nya funktioner, ändringar och felrättningar.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): Versionslista, endast nightly-build mellan 1.5.3 och 1.5.4.

3.  [GitHub: PR #17235, Unix IPC auth](https://github.com/rustdesk/rustdesk/pull/17235): Kontroll av peer-autentiseringsuppgifter, kompatibilitet och begränsningar.

4.  [GitHub: PR #17375, Telegram-bottoken](https://github.com/rustdesk/rustdesk/pull/17375): Token i loggar, TLS-reservväg och beteende bakom TLS-interception.

5.  [GitHub: PR #17061, Android-tangentbordsbehörighet](https://github.com/rustdesk/rustdesk/pull/17061): Genomdrivande av behörigheten och beteendeförändring.

6.  [GitHub: PR #17130, Sysinfo utan adressbokslösenord](https://github.com/rustdesk/rustdesk/pull/17130): Borttagning av lösenordet från uppladdningen.

7.  [GitHub: PR #17107, installationsprogram utan brandväggsregler](https://github.com/rustdesk/rustdesk/pull/17107): Parameter `FIREWALLRULES`, anrop och beteende vid uppgradering och avinstallation.

8.  [GitHub: PR #17089, DRM-inspelning i alla Linux-paket](https://github.com/rustdesk/rustdesk/pull/17089): Alternativ `allow-drm-capture`, paketbyte och öppna kontroller.

9.  [GitHub: PR #17256, heartbeat-intervall](https://github.com/rustdesk/rustdesk/pull/17256): Alternativ `api-idle-heartbeat-interval-seconds`, standard och intervall.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): inga publicerade advisories (status 7 december 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): senaste serverversion 1.1.16 från den 20 juli 2026.

12.  [RustDesk 1.5.3: Anslutning med godkännande, kontrollerade relay-mål och härdad Windows-IPC](/blog/rustdesk-1-5-3): föregående release-status.
