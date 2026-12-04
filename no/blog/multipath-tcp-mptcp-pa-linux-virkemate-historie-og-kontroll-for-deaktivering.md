---
title: "Multipath TCP (MPTCP) på Linux: Funksjon, historie og kontroll før deaktivering"
navTitle: "MPTCP på Linux"
description: "Multipath TCP fordeler en TCP-forbindelse over flere nettverksveier. Siden Go 1.24 lytter mange Go-tjenester på Linux via MPTCP, uten at noen har konfigurert det. Med CVE-2026-98432 har dette blitt relevant. Artikkelen forklarer protokollen, historien og hvordan du kontrollerer om du kan deaktivere MPTCP."
date: "2026-11-02"
kategorie: "Linux-kjernen"
timeToRead: "10 min. lesetid"
themen:
  - linux-kernel
  - sicherheitsluecken
produkte:
  - "linux-kernel"
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "haertung"
hauptthema: "linux-kernel"
slug: "multipath-tcp-mptcp-pa-linux-virkemate-historie-og-kontroll-for-deaktivering"
translationId: "article-1caab37cb0d7fce7"
translationOf: multipath-tcp-mptcp-erklaert
translationSourceHash: 5a2b73ecf7f3fb3fbb763f3da90549c12e66276076ba6d07605d6e5f0ddff03c
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:26:02.690Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/multipath-tcp-mptcp-pa-linux-virkemate-historie-og-kontroll-for-deaktivering
---

Da jeg kontrollerte hjemmeserveren min for CVE-2026-98432, oppdaget jeg at flere tjenester lyttet via Multipath TCP, blant annet Prometheus-node-exporter, Pi-hole-Exporter og `tailscaled`, alle skrevet i Go. Jeg hadde aldri konfigurert dette. Den hittil offentlig beskrevne root-utnyttelsen for denne sårbarheten forutsetter nettopp en slik MPTCP-lytter.

Kort oppsummert: MPTCP har vært i den offisielle Linux-kjernen siden kjerne 5.6 og er tillatt som standard. Siden Go 1.24 åpner Go-programmer automatisk lytterne sine som MPTCP-sokler. Om du kan deaktivere MPTCP, kan avgjøres med to kommandoer og noen tellere i kjernen. På de fleste servere bruker ingen klient protokollen, og Go faller automatisk tilbake til vanlig TCP etter deaktivering.

## Hva Multipath TCP er

En vanlig TCP-forbindelse er knyttet til nøyaktig ett adressepar: kilde-IP og port, mål-IP og port. Når en smarttelefon bytter fra WLAN til mobilnett, endres kilde-IP-en, og forbindelsen brytes. Multipath TCP utvider TCP slik at én forbindelse kan bruke flere veier samtidig eller etter hverandre, for eksempel WLAN og mobilnett.

Teknisk består en MPTCP-forbindelse av flere `Subflows`. Hver subflow er for nettverket en vanlig TCP-forbindelse over én vei. Programmet merker ingenting til dette: Det arbeider med én enkelt sokkel, og kjernen fordeler dataene over subflowene. For at dataene skal komme frem i riktig rekkefølge, bruker MPTCP i tillegg til sekvensnumrene til de enkelte subflowene et eget 64-bits sekvensnummer på forbindelsesnivå (Data Sequence Number).

MPTCP forhandles i den vanlige TCP-handshaken. SYN, SYN/ACK og den første ACK-en inneholder TCP-opsjonen `MP_CAPABLE` (Option Kind 30), der begge sider erklærer at de snakker MPTCP og utveksler nøkler. Flere subflows slutter seg senere til forbindelsen med opsjonen `MP_JOIN`. Hvis `MP_CAPABLE` mangler i svaret, fordi motparten ikke kjenner MPTCP eller en middlebox fjerner opsjonen, fortsetter forbindelsen som vanlig TCP. Denne fallbacken er en del av standarden og grunnen til at MPTCP-kompatible servere fungerer med alle TCP-klienter.

På Linux er MPTCP opt-in per sokkel: Et program må uttrykkelig opprette sokkelen med protokollen `IPPROTO_MPTCP` (verdi 262). Et program som ikke gjør dette, bruker fortsatt vanlig TCP, selv om MPTCP er aktiv i kjernen.

## Historien

MPTCP oppstod ved universiteter og ble tatt i bruk i stor skala gjennom Apple. Linux-implementasjonen lå utenfor den offisielle kjernen i over et tiår før den ble tatt inn i ny form.

| Tidspunkt | Hendelse |
|---|---|
| fra omtrent 2009 | Forskere ved Université catholique de Louvain (UCLouvain) utvikler den første Linux-implementasjonen som en egen kjernegren (multipath-tcp.org). |
| mars 2011 | RFC 6182 beskriver arkitekturen for Multipath TCP (Informational). |
| januar 2013 | RFC 6824 spesifiserer MPTCP versjon 0 som en eksperimentell protokoll. |
| september 2013 | iOS 7 lanseres med MPTCP, den første kommersielle bruken i stort omfang. Apple bruker blant annet MPTCP for Siri. |
| juni 2015 | KT (Korea Telecom) starter en kommersiell tjeneste som kombinerer WLAN og LTE via MPTCP og muliggjør opptil 1 Gbit/s på smarttelefoner; presentert på IETF 93. |
| 2017 | iOS 11 åpner MPTCP for apputviklere via `URLSession` (`multipathServiceType`). |
| mars 2020 | RFC 8684 definerer MPTCP versjon 1 som Proposed Standard og erstatter RFC 6824. |
| 29. mars 2020 | Linux 5.6 lanseres med første MPTCP-støtte i den offisielle kjernen, skrevet på nytt og kun for versjon 1. Flere subflows kom i de følgende versjonene. |
| 2020 | 3GPP spesifiserer ATSSS (Access Traffic Steering, Switching, Splitting) for 5G i Release 16; MPTCP fordeler der trafikk over mobilnett og WLAN. |
| august 2023 | Go 1.21 innfører `SetMultipathTCP` for dialere og lyttere, deaktivert som standard. |
| februar 2025 | Go 1.24 aktiverer MPTCP for lyttere som standard (`ListenConfig`), mens dialere forblir på TCP. |
| oktober 2026 | CVE-2026-98432: Use-after-free i IPv4-TCP-koden; den viste root-utnyttelsen krever en MPTCP-lytter. |

UCLouvains out-of-tree-gren støttet versjon 0 og 1. Den offisielle kjernen kjenner bare versjon 1; prosjektet anbefaler i dag utelukkende denne implementasjonen.

## Hvorfor MPTCP er aktiv på mange servere

To standardinnstillinger sammenfaller. Kjernen tillater MPTCP-sokler som standard: Sysctl-innstillingen `net.mptcp.enabled` er satt til `1`. Og Go-programmer fra versjon 1.24 oppretter hver lytter som en MPTCP-sokkel, så lenge kjernen tillater det. Go-tjenester som Prometheus-eksportører eller Tailscale lytter derfor via MPTCP så snart de er bygget med Go 1.24 eller nyere.

For vanlige klienter endrer dette ingenting: De sender ikke `MP_CAPABLE`, og forbindelsen fortsetter som TCP. Den ekstra angrepsflaten oppstår imidlertid på serversiden, fordi enhver klient som sender med `MP_CAPABLE`, når MPTCP-koden i kjernen.

## CVE-2026-98432

CVE-2026-98432 er en use-after-free ved opprettelse av IPv4-TCP-forbindelser med IP-opsjoner (CVSS 3.1: 9.8). Ifølge CVE-oppføringen er Linux fra versjon 4.4 berørt. Selve feilen berører alle TCP-lyttere, ikke bare MPTCP. For utnyttelse til root-rettigheter er det imidlertid hittil bare vist en kjede via en MPTCP-lytter; ifølge lilting.ch demonstrerte Anthropic den 27. oktober 2026 i et laboratoriemiljø. Om root-rettigheter også kan oppnås uten MPTCP, er uavklart.

Upstream er feilen rettet i stable-kjernene 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56 og 7.2.10 samt i mainline 7.3 (commit «ipv4: free inet_opt and ireq_opt after an RCU grace period"). Ubuntu oppførte 30. oktober 2026 fortsatt LTS-versjonene 22.04, 24.04 og 26.04 som «Vulnerable, work in progress"; for 26.04 er rettelsen planlagt i `linux` 7.0.0-43.43. Distribusjoner tilbakeporterer rettelser; derfor er pakkeversjonen i distribusjonens advisory avgjørende, ikke hovedversjonen av kjernen.

Å deaktivere MPTCP fjerner forutsetningen for den viste utnyttelsen. Sårbarheten i IPv4-TCP-koden består til den oppdaterte kjernen er installert og startet.

## Kontroller om MPTCP er aktiv og brukes

### 1. Tillater kjernen MPTCP?

```bash
sysctl net.mptcp.enabled
```

`1` betyr at programmer kan opprette MPTCP-sokler. Hvis `sysctl` melder at nøkkelen er ukjent, er MPTCP ikke kompilert inn i kjernen og ikke tilgjengelig på denne verten.

### 2. Hvilke tjenester lytter via MPTCP?

```bash
sudo ss -Mlnp
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `-M` | vis bare MPTCP-sokler |
| `-l` | vis bare lyttende sokler (lyttere) |
| `-n` | adresser og porter numerisk, uten navneoppløsning |
| `-p` | vis prosessen til sokkelen; krever root-rettigheter for andre brukeres prosesser |

</details>

Hver linje er en MPTCP-lytter. Den samme porten vises i tillegg som TCP-lytter med `ss -tln`; dette er normalt, fordi kjernen internt fører en TCP-sokkel for hver MPTCP-lytter. Prosessnavnene viser hvilke programmer som er berørt. Vanligvis er det Go-programmer.

### 3. Har noen klient noen gang brukt MPTCP?

Kjernen teller MPTCP-handshaker siden forrige oppstart. De relevante tellerne:

```bash
nstat -asz |
  grep -E 'MPTcpExt(MPCapable|MPCurrEstab)'
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `-a` | absolutte verdier siden systemstart i stedet for differanse fra forrige kall |
| `-s` | ikke oppdater historikkfilen til `nstat` |
| `-z` | vis også tellere med verdien 0 |

</details>

| Teller | Betydning |
|---|---|
| `MPTcpExtMPCapableSYNRX` | innkommende SYN med `MP_CAPABLE` til en MPTCP-lytter |
| `MPTcpExtMPCapableACKRX` | innkommende MPTCP-forbindelser der handshaken ble fullført |
| `MPTcpExtMPCapableSYNTX` | utgående SYN med `MP_CAPABLE`, altså forbindelser denne verten ønsket å opprette via MPTCP |
| `MPTcpExtMPCapableSYNACKRX` | utgående forbindelser der motparten bekreftet MPTCP |
| `MPTcpExtMPCapableFallbackACK` | forbindelser som på serversiden falt tilbake til TCP under handshaken |
| `MPTcpExtMPCapableFallbackSYNACK` | forbindelser som på klientsiden falt tilbake |
| `MPTcpExtMPCurrEstab` | MPTCP-forbindelser som eksisterer nå |

Hvis `MPCapableSYNRX` og `MPCapableACKRX` står på 0 etter en representativ driftstid, har ingen klient brukt MPTCP. Hvis `MPCapableSYNTX` er større enn 0, oppretter et program på verten selv utgående MPTCP-forbindelser; du bør identifisere dette programmet før deaktivering. Eksisterende MPTCP-forbindelser vises av `ss -Mani` med detaljer om subflowene.

Tellerne gjelder siden siste omstart. En server som ble startet for bare en time siden, gir derfor ingen pålitelig uttalelse. Kjernen teller dessuten per nettverksnavnerom, mer om det i neste avsnitt.

### 4. Kontroller containere separat

`net.mptcp.enabled` gjelder per nettverksnavnerom. Hver container med eget nettverk (Docker-bro, Podman, Kubernetes-poder) har sin egen verdi, og et nytt navnerom starter med standardverdien `1`, uavhengig av innstillingen på verten. På hjemmeserveren min var alle brocontainere fortsatt satt til `1` etter deaktivering på verten; bare containerne med `network_mode: host` overtok `0`.

```bash
for c in $(docker ps -q); do
  pid=$(docker inspect -f '{{.State.Pid}}' "$c")
  name=$(docker inspect -f '{{.Name}}' "$c")
  echo "$name $(sudo nsenter -t "$pid" -n sysctl -n net.mptcp.enabled)"
done
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `docker ps -q` | ID-er for alle kjørende containere |
| `docker inspect -f '{{.State.Pid}}'` | PID-en til hovedprosessen i containeren, som `nsenter` bruker til å finne navnerommet |
| `nsenter -t <pid>` | gå inn i navnerommene til den angitte prosessen |
| `-n` | gå bare inn i nettverksnavnerommet; filsystem og verktøy forblir vertens |
| `sysctl -n` | vis bare verdien, uten nøkkelnavn |

</details>

`nsenter` har den fordelen at verken `sysctl` eller `cat` må finnes i containeren; mange image (distroless, scratch) inneholder ikke noe skall. På samme måte kan `ss -Mln` og tellerne til `nstat` spørres i en containers navnerom.

## Når du kan deaktivere MPTCP

Deaktivering er uproblematisk dersom tellerne fra trinn 3 på verten og i containerne ikke viser MPTCP-bruk. Lyttende Go-programmer mister ingenting: Go forsøker MPTCP-sokkelen, mottar en feil fra kjernen og oppretter lydløst en TCP-sokkel. Andre programmer som uttrykkelig ber om `IPPROTO_MPTCP`, får feilen `ENOPROTOOPT`. Om de så faller tilbake til TCP eller avslutter, avhenger av programvaren; test slike tjenester etter endringen.

Vær forsiktig i disse tilfellene:

- **Hybridtilgang og lenkebunting:** Rutere eller proxyer som kombinerer DSL, fiber og mobilnett via MPTCP (for eksempel OpenMPTCProuter eller Hybrid Access-gatewayer fra tilbydere), er avhengige av MPTCP.
- **Servere for mobilapper:** En egen iOS-app med `multipathServiceType` drar bare nytte av nettverksbytte dersom serveren snakker MPTCP. Tellerne `MPCapableACKRX` viser om slike klienter forekommer.
- **Utgående MPTCP:** Programmer som startes med `mptcpize` eller kjører i Go med `GODEBUG=multipathtcp=1` eller `3`, oppretter utgående MPTCP-forbindelser. Dette kjennetegnes av `MPCapableSYNTX` større enn 0.

## Deaktivere MPTCP

Det finnes tre muligheter, avhengig av ønsket omfang.

### For hele verten

```bash
echo "net.mptcp.enabled = 0" |
  sudo tee /etc/sysctl.d/99-no-mptcp.conf
sudo sysctl --system
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `/etc/sysctl.d/99-no-mptcp.conf` | konfigurasjonsfil som leses ved oppstart; innstillingen beholdes etter omstarter |
| `sysctl --system` | last inn alle filer under `/etc/sysctl.d/` og de øvrige standardbanene på nytt og bruk dem umiddelbart |

</details>

Innstillingen hindrer bare opprettelsen av nye MPTCP-sokler. Lyttere som allerede er åpne, forblir MPTCP-sokler til tjenesten startes på nytt. En omstart av verten er enklest; deretter må `ss -Mln` vise en tom liste.

### For containere

I containere med eget nettverk setter du verdien per container. Docker tillater sysctls fra området `net.*`, så lenge containeren ikke bruker vertsnettverket:

```yaml
services:
  app:
    sysctls:
      net.mptcp.enabled: 0
```

Ved direkte kall tilsvarer dette `docker run --sysctl net.mptcp.enabled=0 …`. Endringen trer i kraft neste gang containeren opprettes på nytt (`docker compose up -d`).

### Bare for enkelte Go-programmer

I stedet for å deaktivere MPTCP i kjernen kan Go-standardatferden tilbakestilles per tjeneste. Miljøvariabelen `GODEBUG=multipathtcp=0` deaktiverer MPTCP for lyttere og dialere. For en systemd-tjeneste gjøres dette via et drop-in:

```bash
sudo systemctl edit node_exporter
```

```ini
[Service]
Environment=GODEBUG=multipathtcp=0
```

Hvis tjenesten allerede setter en `GODEBUG`-variabel, kombineres oppføringene med komma i én variabel. Denne muligheten virker bare for Go-programmer og bare dersom koden ikke selv kaller `SetMultipathTCP`; et eksplisitt kall i programmet har forrang over `GODEBUG`. For egne Go-prosjekter er den samme innstillingen tilgjengelig som `godebug multipathtcp=0` i `go.mod` eller som `//go:debug multipathtcp=0` i hovedpakken.

## Kontroll etter endringen

```bash
sysctl net.mptcp.enabled
ss -Mln
```

Forventet er `0` og ingen linje under tabelloverskriften fra `ss`. Tjenestene lytter deretter fortsatt på de samme portene, synlig med `ss -tln`. Endringen kan reverseres ved å slette filen under `/etc/sysctl.d/` og starte verten på nytt.

## Kilder

1.  [RFC 8684: TCP Extensions for Multipath Operation with Multiple Addresses](https://datatracker.ietf.org/doc/html/rfc8684): Spesifikasjon av MPTCP versjon 1 (mars 2020) med subflows, `MP_CAPABLE`, Data Sequence Number og fallback.

2.  [RFC 6824](https://datatracker.ietf.org/doc/rfc6824/): MPTCP versjon 0, eksperimentell (januar 2013), erstattet av RFC 8684.

3.  [RFC 6182: Architectural Guidelines for Multipath TCP Development](https://datatracker.ietf.org/doc/rfc6182/): Arkitekturdokument fra mars 2011.

4.  [Linux Kernel Documentation: Multipath TCP](https://docs.kernel.org/networking/mptcp.html): Opt-in via `IPPROTO_MPTCP`, feilkoder ved opprettelse av sokler, Path Manager.

5.  [Linux Kernel Documentation: MPTCP Sysfs variables](https://docs.kernel.org/networking/mptcp-sysctl.html): Betydning og standardverdi for `net.mptcp.enabled` og de øvrige MPTCP-sysctl-ene.

6.  [mptcp.dev](https://www.mptcp.dev/): Nettstedet til upstream-prosjektet med FAQ, feilsøkingsveiledning (`ss -Mani`, `nstat`) og informasjon om macOS og iOS.

7.  [KernelNewbies: Linux 5.6](https://kernelnewbies.org/Linux_5.6): Utgivelsesoversikt med den første MPTCP-støtten i den offisielle kjernen.

8.  [Go 1.21 Release Notes](https://go.dev/doc/go1.21): Innføring av MPTCP-støtte i pakken `net`, deaktivert som standard, med lydløs fallback til TCP.

9.  [Go 1.24 Release Notes](https://go.dev/doc/go1.24): MPTCP som standard for `ListenConfig` på Linux.

10.  [Go: GODEBUG-innstillinger](https://go.dev/doc/godebug): Verdiene 0 til 3 for `multipathtcp` samt `godebug` i `go.mod` og `//go:debug`.

11.  [Wikipedia: Multipath TCP](https://en.wikipedia.org/wiki/Multipath_TCP): Oversikt over implementasjoner og brukstilfeller (UCLouvain, Apple, KT, 3GPP ATSSS).

12.  [Ubuntu Security: CVE-2026-98432](https://ubuntu.com/security/CVE-2026-98432): Status for Ubuntu-kjerner per utgivelse og planlagte rettelsesversjoner.

13.  [lilting.ch: CVE-2026-98432 Linux TCP Use-After-Free](https://lilting.ch/en/articles/linux-ipv4-tcp-options-uaf-mptcp-rce): Vurdering av utnyttbarheten, MPTCPs rolle og rettelsesversjoner for stable-kjernene.
