---
title: "RustDesk 1.5.5: IPC-skydd för portabla Windows-tjänster och uinput vid sessionsbyten"
navTitle: "RustDesk 1.5.5"
description: "RustDesk 1.5.5 autentiserar IPC-tjänsten i den portabla Windows-varianten och återkallar uinput-anslutningar vid logind-sessionsbyten under Linux. Versionen lägger till alternativ för anpassade klienter och åtgärdar problem med urklipp, anslutningsavslag och tangentbordsanvändning. Uppdatera klienterna till 1.5.5 och beakta de kända begränsningarna."
date: "2026-12-09"
kategorie: "Fjärrsupport och support"
timeToRead: "6 min läsning"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-5-ipc-skydd-for-portabla-windows-tjanster-och-uinput-vid-sessionsbyten"
translationId: article-ba8e0c85975108cf
translationOf: rustdesk-1-5-5
url: https://rafaelpfister.ch/sv/blog/rustdesk-1-5-5-ipc-skydd-for-portabla-windows-tjanster-och-uinput-vid-sessionsbyten
translationSourceHash: 7c2c8f91d6db3efa1f65730015b8f97fe0616972d5f2c092a2bca9c2bac4bb73
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:24:17.709Z
translationReview: automatic
---

# RustDesk 1.5.5: IPC-skydd för portabla Windows-tjänster och uinput vid sessionsbyten

RustDesk släppte version 1.5.5 den 8 december 2026. Klienten autentiserar IPC-tjänsten i den portabla Windows-varianten före tokenöverföringen och kopplar från uinput-anslutningar vid byte av aktiv logind-session under Linux. Dessutom tillkommer kontrollalternativ för anpassade klienter samt korrigeringar för urklipp, avvisade anslutningar och tangentbordsanvändning. Versionen riktar sig till administratörer av hanterade RustDesk-klienter och användare av den portabla Windows-varianten. Föregående version beskrivs i artikeln [RustDesk 1.5.4: Unix-IPC med peer-kontroll, Telegram-2FA utan TLS-reservlösning och installationsprogram utan brandväggsregler](/blog/rustdesk-1-5-4).

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 1.5.5 | 08.12.2026 | Klientversion | Autentisering av IPC-tjänsten i den portabla Windows-varianten, återkallande av uinput vid logind-sessionsbyten, alternativ för anpassade klienter samt korrigeringar för urklipp och anslutningar |

Open-source-servern `rustdesk-server` har inte fått någon ny version i samband med denna klientversion. Dess versionslista anger fortfarande 1.1.16 från den 20 juli 2026 som aktuell version.

## Portabel Windows-variant kontrollerar IPC före tokenöverföring

I den portabla Windows-varianten äger RustDesks huvudprocess IPC-lyssnaren, medan en LocalSystem-hjälpprocess återansluter. Enligt PR #17455 kunde huvudprocessen starta hjälpprocessen efter att skapandet av lyssnaren hade misslyckats. Hjälpprocessen överförde då sin engångstoken innan den hade kontrollerat ägaren till den anslutna pipen.

Version 1.5.5 väntar på att lyssnaren skapas före båda elevation-sökvägarna. Hjälpprocessen kontrollerar den startade processen utifrån skapandetid och den körbara filens inbyggda sökväg. Därefter kontrollerar den pipe-serverns PID och session samt utför token-handshake på samma anslutning. Skärm- och markörarbetare får delat minne först efter en lyckad handshake. RustDesk avvisar anslutningar från en oväntad startare eller en oväntad körbar fil.

För administratörer av portabla klienter är sökvägskontrollen relevant: PR:n beskriver en sökvägsidentitet, men ingen separat attestering av de byte som mappas in i processer. För inloggning måste kontot ha behörigheten `WRITE_DAC` för den körbara filens katalog, annars startar inte hjälpprocessen. I den paketerade Sciter-utgåvan finns denna katalog under `%LOCALAPPDATA%` för den användare som startar programmet.

## Linux: återkalla uinput vid byte av aktiv session

Linux-tjänsten kan behålla en uinput-anslutning till en skrivbordssession efter att ha förlorat seatet. PR #17483 prenumererar därför på ändringar av den aktiva `seat0`-sessionen från logind och återkallar tangentbords-, mus- och styranslutningar så snart övervakningen rapporterar ett byte. Den hanterade Wayland-servern kan därefter starta om för den aktiva sessionen och öppna nya inmatningskanaler.

Denna omstart kopplar från aktiva visare och terminalsessioner. En omstart av logind eller System D-Bus inaktiverar uinput tills övervakningen är tillgänglig igen; därefter startar den hanterade Wayland-`--server` om en gång. För root-greeter-servrar utan DRM eller med `RUSTDESK_FORCED_DISPLAY_SERVER=x11` gäller fortfarande seat-kontrollen. Sker ett sessionsbyte mellan tjänsteuppdatering och start väntar starten till nästa tjänstetakt.

## Funktioner för anslutningsstyrning och anpassade klienter

Med det lokala alternativet `allow-close-other-connections-on-remote-desktop-window-close` och värdet `Y` kan RustDesk stänga ytterligare anslutningar till samma peer när den sista fjärrskrivbordsfliken eller -fönstret stängs. Detta gäller filöverföring, TCP-tunnlar, RDP, kamera och terminal. Alternativet är avstängt som standard. Flera skrivbordsvyer för samma peer finns kvar så länge minst en av dem fortfarande är öppen.

Tilldelningen sker inom en controller-process via peer-ID. Ett peer-ID och en IP-adress för samma maskin räknas som olika mål. En anslutning som håller på att upprättas kan missa stängningsbegäran om Rust-command-channel och Flutter-event-stream ännu inte har initierats.

Anpassade klienter får tre nya alternativ för utgående anslutningsåtgärder på den styrande enheten:

- `hide-view-camera-menu` döljer «View camera».
- `hide-terminal-menu` döljer «Terminal» och «Terminal (Run as administrator)».
- `hide-tcp-tunneling-menu` döljer «TCP tunneling and RDP».

Alternativen påverkar peer-kort, menyer för fjärr-ID, undermenyer för godkännande av begäran och sessionsverktygsfältet, i den mån respektive plattform erbjuder åtgärden. Ett saknat värde eller `N` behåller de vanliga menyerna. Start via kommandoraden, `rustdesk://`-länkar, sessionsskapande och behörigheter på den styrda enheten påverkas inte.

## Ytterligare korrigeringar

- **macOS-urklipp:** RustDesk återtar kontrollen av Date-URL-ägarskap från 1.5.4 efter att användare rapporterat krascher vid åtkomst till urklipp. Koden motsvarar därmed återigen version 1.5.3. En fil som kopierats från peer måste klistras in igen på Mac inom 30 sekunder.
- **Windows-urklipp:** I filendast-läge avvisar RustDesk förfrågningar om ogiltiga eller otillåtna format. Filöverföringar via urklipp kvarstår.
- **Avvisade anslutningar:** Efter ett manuellt avslag väntar värden upp till en sekund på att motparten ska stänga. Det ger motparten tid att ta emot stängningsorsaken. Vid ett blockerat relä garanteras därför inte leveransen.
- **Tangentbordsanvändning:** Med Tab-tangenten kan fokus i genvägsinspelaren åter flyttas till dialogknapparna. Modifierade Tab-kombinationer är fortsatt tillgängliga för inspelning.
- **Sessionsnamn:** Rullgardinslistan på CM-fliken visar sessionsnamn.

Versionsanteckningarna nämner inga CVE-nummer och inga CVSS-värden. Projektets sida för säkerhetsrådgivningar visar inga publicerade rådgivningar den 9 december 2026.

## Kända problem

- **Återställningsskydd vid signerade uppdateringar:** öppet. Källorna för 1.5.5 nämner ingen ändring.
- **Portabel Windows-variant:** En omstart kan misslyckas vid en blockerad hjälpprocess. Enligt PR #17455 återhämtar sig lyssnaren inom 15 sekunder. För inloggning krävs `WRITE_DAC` i den körbara filens katalog.
- **Trusted Devices V2:** De kända begränsningarna för asynkront återkallande och utgång baserad på värdens systemklocka behandlas inte i källorna för 1.5.5.
- **Reläreservlösning med `--mask`, i förväg upptaget pipe-namn och oautentiserade strategisvar:** Källorna för 1.5.5 nämner ingen ändring.
- **Övertagande av Unix-IPC-lyssnaren, Android-gester och DRM-capture:** Källorna för 1.5.5 nämner ingen ändring.
- **macOS-filurklipp:** Filer från peer måste klistras in inom 30 sekunder. Begränsningen gäller åter eftersom korrigeringen från 1.5.4 drogs tillbaka på grund av krascher.
- **Linux-uinput:** Vid omstart av logind eller System D-Bus inaktiverar RustDesk uinput tills övervakningen har återställts och startar om den hanterade Wayland-`--server`. Aktiva visare och öppna terminaler kopplas då från.
- **Stängning av ytterligare anslutningar:** En anslutning som håller på att upprättas kan missa stängningsbegäran om de kanaler som krävs för detta ännu inte har initierats.

## Rekommenderat tillvägagångssätt

Uppdatera klienterna till 1.5.5. Kontrollera behörigheten `WRITE_DAC` för den körbara filens katalog i portabla Windows-installationer om RustDesk används vid inloggning. Planera för sessionsavbrott på Linux-enheter med hanterad Wayland-server vid omstarter av logind eller System D-Bus. Aktivera det nya alternativet för att stänga ytterligare anslutningar först efter test om filöverföringar, terminal- eller tunnelsessioner också ska avslutas när det sista fjärrskrivbordsfönstret stängs. Versionsanteckningarna nämner inga uppdateringskommandon eller supportfrister (status 9 december 2026).

## Källor

1.  [GitHub: RustDesk Release 1.5.5](https://github.com/rustdesk/rustdesk/releases/tag/1.5.5): Versionsanteckningar med datum, funktioner och korrigeringar.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): Versionslista med 1.5.5 och 1.5.4.

3.  [GitHub: PR #17455, portabel tjänst-IPC](https://github.com/rustdesk/rustdesk/pull/17455): Autentisering av IPC-tjänsten, token-handshake och kända begränsningar.

4.  [GitHub: PR #17483, uinput vid logind-sessionsbyten](https://github.com/rustdesk/rustdesk/pull/17483): Återkallande av uinput-anslutningar, Wayland-omstart och begränsningar.

5.  [GitHub: PR #17447, stäng ytterligare anslutningar](https://github.com/rustdesk/rustdesk/pull/17447): Alternativ, beteende och känd tidsbegränsning.

6.  [GitHub: PR #17442, dölj menyer i anpassade klienter](https://github.com/rustdesk/rustdesk/pull/17442): Alternativ och tillämpningsområde för kamera, terminal och TCP-tunnling.

7.  [GitHub: PR #17476, macOS-filurklipp](https://github.com/rustdesk/rustdesk/pull/17476): Återtagande av ägarkontrollen, kraschrapporter och 30-sekundersbegränsning.

8.  [GitHub: PR #17463, filendast-läge i Windows](https://github.com/rustdesk/rustdesk/pull/17463): Avvisande av otillåtna urklippsformat.

9.  [GitHub: PR #17445, avvisade anslutningar](https://github.com/rustdesk/rustdesk/pull/17445): Väntetid för överföring av stängningsorsaken.

10.  [GitHub: PR #17421, Tab i genvägsinspelaren](https://github.com/rustdesk/rustdesk/pull/17421): Tangentbordsfokus och inspelning av genvägar.

11.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): inga publicerade rådgivningar den 9 december 2026.

12.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): fortfarande 1.1.16 från den 20 juli 2026.

13.  [RustDesk 1.5.4: Unix-IPC med peer-kontroll, Telegram-2FA utan TLS-reservlösning och installationsprogram utan brandväggsregler](/blog/rustdesk-1-5-4): föregående versionsstatus.
