---
title: "Tailscale 1.104.4 till 1.106.3: SSH- och Serve-fixar, postkvant-handshake"
navTitle: "Tailscale 1.106.3"
description: "Tailscale 1.104.4 till 1.104.7 täpper till fyra sårbarheter i Tailscale SSH och Serve, en behörighetseskalering i Windows-installationsprogrammet och en sårbarhet i Kubernetes Operators API-serverproxy. 1.106.3 skyddar WireGuard-handshakes med ML-KEM-768 och introducerar Windowed UI som beta i Windows. Uppdatera klienterna till 1.106.3."
date: "2026-12-03"
kategorie: "Nätverk och VPN"
timeToRead: "6 min läsning"
themen:
  - tailscale
  - vpn-fernzugriff
produkte:
  - "tailscale"
protokolle:
  - "releases"
  - "ssh"
  - "verschluesselung"
slug: "tailscale-1-104-4-till-1-106-3-ssh-och-serve-fixar-postkvant-handshake"
translationId: article-bf403f0f4a474256
translationOf: tailscale-1-106-3
url: https://rafaelpfister.ch/sv/blog/tailscale-1-104-4-till-1-106-3-ssh-och-serve-fixar-postkvant-handshake
translationSourceHash: 3c34d8848adfc79004104863ec1a15a507d10fc94f208b909c215973bf0fb515
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T00:34:34.864Z
translationReview: automatic
---

# Tailscale 1.104.4 till 1.106.3: SSH- och Serve-fixar, postkvant-handshake

Tailscale har mellan den 28 oktober och den 2 december 2026 släppt klientversionerna 1.104.4, 1.104.5, 1.104.6, 1.104.7 och 1.106.3. De fyra patchversionerna i 1.104-grenen åtgärdar säkerhetsbulletinerna TS-2026-014 till TS-2026-017 i Tailscale SSH och Tailscale Serve, en behörighetseskalering i Windows-installationsprogrammet, flera anslutningsproblem samt, med Kubernetes Operator 1.104.7, bulletin TS-2026-018. 1.106.3 är den nya stabila versionen: WireGuard-handshakes mellan stödda peers använder ML-KEM-768, Windows får Windowed UI som beta och nya policies, och dessutom finns fixar för alla plattformar. Versionerna riktar sig till alla operatörer av Tailscale-klienter, särskilt administratörer som använder Tailscale SSH, Tailscale Serve eller Kubernetes Operator. Grunderna i Tailscale beskrivs i artikeln [Vad är egentligen Tailscale och vilka fördelar erbjuder det jämfört med traditionella VPN-anslutningar?](/blog/tailscale-vorteile-vpn).

## Versionerna i korthet

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 1.104.4 | 28.10.2026 | Säkerhetsversion | TS-2026-014 till TS-2026-017 (Tailscale SSH och Serve) |
| 1.104.5 | 02.11.2026 | Patchversion | Behörighetseskalering i Windows .exe-installationsprogram åtgärdad, SSH- och Serve-fixar |
| 1.104.6 | 10.11.2026 | Patchversion | Anslutningsproblem vid vilande anslutningar, efter Modern Standby (Windows) och med DNS (macOS) |
| 1.104.7 | 12.11.2026 | Patchversion | Go 1.27.4 (TLS-ClientHello-problem med middleboxes), Kubernetes Operator med fix för TS-2026-018 |
| 1.106.3 | 02.12.2026 | Stabil version | ML-KEM-768 i WireGuard-handshake, Windowed UI (beta) i Windows, nya policies, fixar för alla plattformar |

Enligt ändringsloggen släpptes 1.104.3 endast internt; 1.106.0, 1.106.1 och 1.106.2 var release candidates enbart för testning.

## Säkerhetsfixar i 1.104.4

Alla fyra bulletiner är daterade den 26 oktober 2026 och åtgärdade i 1.104.4. Tailscale anger varken CVE-nummer, CVSS-värden eller severity på bulletinsidan (per den 3 december 2026).

- **TS-2026-014, Unix-socket-vidarebefordran i Tailscale SSH:** Sökvägskontrollen utfördes endast lexikaliskt och operationerna kördes som root. Via `ssh -L` var privilegierade anslutningar möjliga, via `ssh -R` kunde sockets ersättas, och en race condition kring sökvägsallowlisten kunde kringgås. Därmed kunde root-only-sockets som Docker-socketen eller den lokala API-socketen för `tailscaled` nås. Tailscale SSH påverkas när åtkomstpolicyn tillåter lokal eller fjärrvidarebefordran. Sedan 1.104.4 körs vidarebefordran i den autentiserade användarens namn. Som workaround anger bulletinen miljövariabeln `TS_SSH_DISABLE_FORWARDING=1` för tjänsten `tailscaled` med efterföljande omstart; Tailscale SSH förblir då aktivt.
- **TS-2026-015, överbelastningsattack i Tailscale SSH:** Upprepade Window-Change-meddelanden och bifogade miljövariabler kunde få minnesförbrukningen för `tailscaled` att växa obegränsat, även efter att anslutningen avslutats. Följden är en OOM-kill av `tailscaled`, som avbryter nodens alla anslutningar. Förutsättningen är en autentiserad SSH-session som tillåts av policyn.
- **TS-2026-016, Tailscale Serve med Unix-backends:** TCP-vidarebefordringar till Unix-sockets kördes som root och symlink-skyddet gällde endast när konfigurationen lästes in. Via den lokala API-socketen var enligt bulletinen ett fullständigt övertagande av noden möjligt. Berörda är noder där en lokal operatör kan skriva Serve-konfigurationer eller där lokala användare har skrivåtkomst till konfigurerade backend-sökvägar. 1.104.4 kontrollerar backend-sökvägarna på nytt vid varje anslutning.
- **TS-2026-017, capabilities i Tailscale Serve:** Genom en race condition vid parallella HTTP/2-strömmar kunde `Tailscale-App-Capabilities` från en mount hamna i förfrågningar till en annan mount. Berört är Serve med TLS och minst två mounts med olika capability-krav på samma nod.

Kontrollera i Tailnet Policy vilka noder som tillåter Tailscale SSH med vidarebefordran och på vilka noder Serve med Unix-socket-backends eller flera mounts är konfigurerat. Dessa noder bör uppdateras först.

## Windows-installationsprogram och anslutningsfixar i 1.104.5 och 1.104.6

Enligt ändringsloggen åtgärdar 1.104.5 ett problem i Windows .exe-installationsprogram som kunde leda till behörighetseskalering under installationen. Befintliga installationer behöver enligt tillverkaren inte installeras om. Tailscale anger inget bulletinnummer för detta. För alla plattformar åtgärdar 1.104.5 anslutningsstopp i Tailscale SSH, Serve och tsnet i nät med paketförlust. SSH-sessioner kopplas inte längre från när ett godkännande i check mode löper ut, och SSH-omstarter fastnar inte längre. I macOS, iOS och tvOS är anslutningar mer tillförlitliga när nätverket rapporterar ett mål som onåbart.

1.104.6 åtgärdar ett sällsynt anslutningsproblem vid vilande anslutningar. I Windows återupprättar enheter utan Always On eller Unattended-läge anslutningen korrekt efter uppvaknande från Modern Standby. I macOS har felhanteringen för flera Network Extensions förbättrats, en race condition i DNS-konfigurationen åtgärdats och MagicDNS väljer inte längre en suffixbunden resolver som global resolver vid nätverksbyten.

## Go 1.27.4 och Kubernetes Operator i 1.104.7

Klienten 1.104.7 är byggd med Go 1.27.4. Därmed är ett TLS-ClientHello-problem åtgärdat där vissa middleboxes störde anslutningar till Control Plane. Container-avbilden 1.104.7 innehåller inga ändringar utöver bibliotekuppdateringar.

Kubernetes Operator 1.104.7 åtgärdar TS-2026-018 från den 12 november 2026: API-serverproxyn identifierade alternativt anropare via headern `X-Forwarded-For`. En värd utan egen Tailscale-identitet som kunde nås via en subnet route kunde därmed utge sig för att vara valfri nod i tailnetet, även en nod med cluster-admin-rättigheter. Berörda är ProxyGroups med `spec.type: kube-apiserver` eller `k8s-proxy` i standalone-drift, när `acceptRoutes` är aktivt och en ACL-grant tillåter anslutningar från värdar i subnät. Operatörens in-process-proxy påverkas inte. Sedan 1.104.7 gäller endast anslutningens källadress. Om värdar från subnäten kunde nå proxyn rekommenderar bulletinen att kontrollera Kubernetes-auditloggarna för oväntade identiteter.

## Nyheter i 1.106.3 för alla plattformar

- **Postkvantskydd:** WireGuard-handshakes mellan stödda peers använder ML-KEM-768 (Noise IKhfs) som skydd mot attacker enligt mönstret ”store now, decrypt later”.
- **Workload Identity Federation:** Automatisk generering av ID-tokens stöds nu även för Microsoft Azure. Den nya flaggan `auth-exchange-attempts` för `tailscale up` anger hur ofta tokenutbytet för Workload Identity Federation eller OAuth-klienter försöks.
- **Fixar:** Klientloggar laddas upp igen efter ett nätverksavbrott utan att Tailscale behöver startas om, och `tailscale status` visar inte längre irrelevanta hälsovarningar vid start.

Ändringsloggen anger inte vilka peers som stöder ML-KEM-handshaken (per den 3 december 2026). Enligt uppgifterna gäller skyddet mellan peers som båda använder en stödd version; äldre klienter i tailnetet drar inte nytta av det.

## Plattformsspecifika ändringar i 1.106.3

### Windows

Windowed UI är tillgängligt som beta på 64-bitarsenheter med Windows 10 version 1903 eller senare, förutsatt att Side Loading är aktiverat, och installeras som standard på lämpliga enheter. Den kan blockeras med den nya policyn `HideWindowedUI`. Policyn `HiddenNetworkDevices` är också ny i Windows. Device Posture-varningar och -notiser visas i Windowed UI. Tray-menyn tillämpar ändringar av `AlwaysOn.Enabled` utan att klienten behöver startas om.

Bland annat har följande åtgärdats: ett fel vid omstart av GUI under en uppgradering, som kunde rulla tillbaka hela uppgraderingen; en misslyckad DNS-konfiguration när en annan process som Windows DNS Client hade öppnat hosts-filen; systempolicys som ändrats direkt i registret och som `tailscale syspolicy reload` visserligen rapporterade men först tillämpade efter en tjänsteomstart; samt en klient som med aktiv policy `AlwaysOn.OverrideWithReason` felaktigt visades som frånkopplad efter start. Utgående anslutningar inklusive DNS-over-HTTPS startar snabbare på enheter med många rutter eller nätverksgränssnitt.

De som distribuerar Tailscale via policy och tills vidare inte vill införa Windowed UI kan ange `HideWindowedUI` före utrullningen av 1.106.3.

### macOS

Hanterade konfigurationer från MDM har nu företräde framför användarskrivbara lokala standardvärden; tidigare var det tvärtom. Kontrollera efter uppdateringen att era MDM-profiler innehåller de önskade värdena. Dessutom har ett startproblem orsakat av inställningen ”Launch Tailscale at login”, valet av en suffixspecifik lokal resolver som global resolver av MagicDNS, ett fel som gjorde att MagicSock inte tog emot paket samt en DNS-cache som inte tömdes vid peer-ändringar åtgärdats. Stora Taildrop-överföringar kräver mindre minne.

### Linux

Genomströmningen ökar när Tailscale kommunicerar med flera peers samtidigt. `tailscale status` meddelar åter när en nyare version är tillgänglig; samma fix finns även i Windows.

### iOS och tvOS

I iOS kan Tailscale användas för inloggning på en tvOS-enhet, och i tvOS är det standardmetoden; QR-kod och Auth Key är fortfarande tillgängliga via Play/Pause-knappen. Policyn `ExitNodesPicker=hide` döljer Exit Node-väljaren i iOS. tvOS visar snabbåtgärder på Top Shelf för anslutning, användning eller drift som Exit Node. På båda plattformarna har DNS-cachen vid peer-ändringar och ett buffertfel som kunde blockera anslutningar åtgärdats. Bakgrund om Exit Nodes finns i artikeln [Tailscale: Exit Node och subnet routes i jämförelse](/blog/tailscale-exit-node-subnet-routes).

### Android

Launcher-genvägar för att ansluta och koppla från finns via långt tryck på appikonen och kan användas av automatiseringsappar. DNS-upplösningen vid växling mellan Wi-Fi och mobilnät är mer tillförlitlig. Åtgärdat är en krasch i bakgrunden, saknade backend-uppdateringar i stora eller hårt använda tailnet och en enhetslista som efter utloggning eller kontobyte visade enheter från föregående tailnet.

## Kända problem

Ändringsloggen anger inga Known Issues för 1.104.4 till 1.106.3 (per den 3 december 2026). Fortsatt gäller från 1.104.1 att macOS 13 Ventura eller senare och iOS 16 eller senare krävs. Om 1.106.3 ändrar dessa krav framgår inte av ändringsloggen.

## Rekommenderat tillvägagångssätt

Uppdatera klienterna till 1.106.3. Minst 1.104.4 bör köras överallt eftersom TS-2026-014 till TS-2026-017 är åtgärdade där; noder med Tailscale SSH och vidarebefordran eller med Serve har prioritet. Fram till uppdateringen kan vidarebefordran i Tailscale SSH inaktiveras med `TS_SSH_DISABLE_FORWARDING=1` i miljön för `tailscaled`, enligt TS-2026-014. Uppdatera Kubernetes Operator till 1.104.7 eller senare om ProxyGroups av typen `kube-apiserver` eller `k8s-proxy` med `acceptRoutes` används, och kontrollera auditloggarna. I Windows bör ni före utrullningen av 1.106.3 besluta om Windowed UI ska blockeras med `HideWindowedUI`; i macOS bör ni efter uppdateringen kontrollera att MDM-värdena tillämpas som förväntat. Ändringslogg och bulletiner innehåller inga uppgifter om slutdatum för support av äldre klientversioner (per den 3 december 2026).

## Källor

1.  [Tailscale: Changelog](https://tailscale.com/changelog): poster om 1.104.4, 1.104.5, 1.104.6, 1.104.7 och 1.106.3 med datum och ändringar per plattform, information om 1.104.3 och release candidates 1.106.0 till 1.106.2.

2.  [Tailscale: Security Bulletins](https://tailscale.com/security-bulletins): TS-2026-014 till TS-2026-017 (åtgärdade i 1.104.4) och TS-2026-018 (åtgärdad i 1.104.7) med beskrivning, förutsättningar och åtgärder.

3.  [Vad är egentligen Tailscale och vilka fördelar erbjuder det jämfört med traditionella VPN-anslutningar?](/blog/tailscale-vorteile-vpn): Grunder om Tailscale.

4.  [Tailscale: Exit Node och subnet routes i jämförelse](/blog/tailscale-exit-node-subnet-routes): Bakgrund om Exit Nodes och subnet routes.
