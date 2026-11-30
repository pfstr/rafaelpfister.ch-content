---
title: "NatJack: Angrep på NAT-tabeller forklart, hvem som rammes og hvilke tiltak som er nødvendige"
navTitle: "NatJack forklart"
description: "NatJack er en ny angrepsklasse mot NAT-enheter: En angriper bak samme ruter, brannmur eller Docker-bro kan overta andres TCP-forbindelser, fange opp DNS-svar eller lamme NAT-enheten. Slik fungerer angrepet, hvilke produkter som rammes, når tiltak er nødvendige og hvilke som virker."
date: "2026-10-28"
kategorie: "Sikkerhetshull"
timeToRead: "10 min lesetid"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "dns"
  - "container"
  - "haertung"
hauptthema: "sicherheitsluecken"
slug: "natjack-nat-tabellangrep-forklart-hvem-som-er-berort-og-hvilke-tiltak-som-er-nodvendige"
translationId: "article-223ba44d60e8cbc8"
translationOf: natjack-nat-tabellen-angriff
translationSourceHash: 442b087cb1a3d4a997d34be5509df356b0990b07821608a4440f4c5a532125a1
translationModel: gpt-5.6-terra
translatedAt: 2026-11-30T03:22:30.889Z
translationReview: automatic
aktualisiert: 2026-11-29
url: https://rafaelpfister.ch/no/blog/natjack-nat-tabellangrep-forklart-hvem-som-er-berort-og-hvilke-tiltak-som-er-nodvendige
---

# NatJack: Angrep på NAT-tabeller forklart, hvem som rammes og hvilke tiltak som er nødvendige

NatJack er en angrepsklasse mot enheter som utfører Network Address Translation (NAT): rutere, brannmurer, hypervisor-nettverk, containerbroer og NAT-gatewayer i skyen. En angriper som befinner seg bak samme NAT-enhet som offeret, manipulerer NAT-tabellen slik at svar fra internett ikke lenger kommer til offeret, men til angriperen. Slik kan eksisterende TCP-forbindelser overtas, DNS-svar fanges opp og forfalskes, eller NAT-enheten blokkeres for alle andre brukere. Forskningen ble publisert av Malcolm Stagg (SODIUM-24, LLC) 6. august 2026 på Black Hat USA, koordinert via CERT/CC (VU#268870) med 13 produsenter. I 23 testede produkter ble det rapportert 95 enkeltfunn; ifølge whitepaperet var hver testet enhet med NAT sårbar for minst en del av angrepene.

Kort konklusjon: For et hjemmenettverk med egne enheter er det ikke nødvendig å gjøre noe. Tiltak er nødvendige der fremmede eller ikke-tiltrodd brukere og arbeidslaster bruker samme NAT-enhet som de produktive systemene: gjeste-Wi-Fi på bedriftsbrannmuren, Docker- og Kubernetes-verter med fremmede images, test-VM-er i NAT-nettet til en Hyper-V-vert, hosting- og co-working-miljøer. Det mest effektive tiltaket er kryptering (TLS også internt, sikret DNS), det nest mest effektive er å dele tillitssonene på egne NAT-enheter.

<div class="notfall-hinweis">
<p class="notfall-hinweis__titel">Hjelp med vurderingen</p>
<p>Hvis du vil undersøke om brannmur-, container- eller hypervisor-miljøet ditt er berørt, kan du bruke <a href="https://adeptio.ch/en">kontaktskjemaet på adeptio.ch</a>.</p>
</div>

## Hva en NAT-tabell gjør

Bak en NAT-enhet har enhetene private adresser fra RFC 1918, for eksempel `10.0.10.21`. Når en enhet oppretter en forbindelse utad, erstatter NAT-enheten avsenderadressen og porten med sin eksterne adresse og en ekstern port, og lagrer tilordningen i NAT-tabellen. Når serverens svar kommer tilbake, slår enheten opp i tabellen hvilket internt system svaret tilhører. Under Linux håndterer Netfilter dette med sin forbindelsessporing `conntrack`; de fleste kommersielle rutere, OpenWRT, Docker og Kubernetes bruker denne koden.

Opprinnelig var NAT en overgangsløsning for mangelen på IPv4-adresser, ikke en sikkerhetsgrense. I praksis har det likevel blitt en: På lag 2 skiller VLAN-er, portisolasjon, Dynamic ARP Inspection og vSwitch-isolasjon enhetene tydelig fra hverandre, og ARP-spoofing er knapt mulig i godt vedlikeholdte nettverk. På lag 3/4 samles de adskilte nettverkene imidlertid ofte igjen i samme NAT-enhet. Det er nettopp her NatJack angriper.

![Delt NAT-enhet med to adskilte VLAN-er: Offerets NAT-oppføring erstattes av en oppføring fra angriperen, og svar fra målserveren går deretter til angriperen](../images/natjack-nat-tabellen-angriff/geteiltes-nat.svg)

## Slik fungerer angrepet

Alle NatJack-varianter følger samme mønster: Angriperen får NAT-enheten til å fjerne offerets tabelloppføring og oppretter umiddelbart en egen oppføring med de samme eksterne parameterne. NAT-enheten videresender deretter serverens neste svar til angriperen. Verken serveren eller offeret får en feilmelding.

Dette er mulig på grunn av virkemåter som er utformet for et samarbeidende nettverk og som er fornuftige der:

- **Loose Mode:** Som standard tar Netfilter også TCP-forbindelser inn i tabellen der den ikke har sett håndtrykket. Dette skal bevare forbindelser etter omstart av ruteren eller endret rute, men tillater også opprettelse av oppføringer uten gyldig forbindelsesopprettelse.
- **Romslig kontroll av reset-pakker:** NAT-enheten kontrollerer sekvensnumre mindre strengt enn endepunktene selv, slik at den ikke forkaster gyldige pakker. Pakker som et endepunkt ville ignorert, kan NAT-enheten fortsatt vurdere som slutten på forbindelsen.
- **Port Preservation og Endpoint-Independent Mapping:** Netfilter overtar om mulig den interne porten som ekstern port og bruker en allerede tildelt tilordning videre for alle mål. Atferden ved portkonflikter gjør det mulig å utlede hvilke porter andre enheter bruker akkurat nå.
- **Begrenset tabell:** Når tabellen er full, forkaster Netfilter tilfeldig oppføringer som ennå ikke er bekreftet, for eksempel åpne DNS-forespørsler. Bekreftede forbindelser blir stående i opptil fem dager.

For de fleste variantene må angriperen kunne sende pakker med forfalsket avsenderadresse. Dersom angriper og offer befinner seg i samme subnett, holder det at angriperen har en enhet eller container med råsocket-rettigheter (`NET_RAW`). Upstream-varianten fungerer også på tvers av subnett- og VLAN-grenser; da trenger angriperen i tillegg en egen server på internett som kan sende pakker med forfalsket avsenderadresse. Whitepaperet beskriver pakkesekvensene og proof-of-concept-koden; den annonserte Technical Report med testframework er ennå ikke publisert.

## Oversikt over de fem sårbarhetene

Whitepaperet beskriver fem sårbarheter. Vurderingene er typiske verdier; de varierer etter produkt.

| Sårbarhet | Konsekvens | CVSS 3.1 (typisk) |
|---|---|---|
| Denial of Service | Angriperen fyller NAT-tabellen med bekreftede oppføringer. Ingen annen enhet kan opprette nye forbindelser, med Netfilter i opptil fem dager eller til omstart. | 7.4 (High) |
| Avdekking av port og IP | Angriperen oppdager at en annen enhet er koblet til en bestemt server, og finner dens port og interne adresse. Dette fungerer først og fremst som et forstadium til de øvrige angrepene. | 4.7 (Medium) |
| DNS-hijacking over UDP | Angriperen fanger med en viss sannsynlighet opp DNS-svaret for en annen enhet og sender et forfalsket svar, for eksempel med adressen til en egen server. | 10.0 (Critical) |
| TCP-hijacking (downstream) | Angriperen overtar en eksisterende TCP-forbindelse fra en enhet i samme subnett, leser serverens svar og sender på vegne av offeret. | 9.6 (Critical) |
| TCP-hijacking (upstream) | Som over, men på tvers av subnett- og VLAN-grenser ved hjelp av angriperens eksterne server. | 10.0 (Critical) |

Alle protokoller uten sterk kryptering er berørt: HTTP, DNS over UDP, Telnet-baserte administrasjonsprotokoller samt e-postprotokoller som SMTP og IMAP når de kjøres uten TLS. Ved en TLS-forbindelse kan angriperen riktignok avbryte forbindelsen, men får ingen lesbare data og kan ikke injisere noe. Whitepaperet påpeker dessuten at angrepspakker kan sendes med redusert TTL slik at de når NAT-enheten, men ikke kommer videre inn i nettverket. Dette vanskeliggjør deteksjon.

Sammenlignet med ARP-spoofing har NatJack en lignende effekt, men omgår de etablerte beskyttelsesmekanismene på lag 2. Tidligere arbeid av Yang et al. (CVE-2023-30305 til CVE-2023-30314) viste TCP-hijacking via NAT-tabeller i Wi-Fi-rutere med usikre ikke-standardvalg; NatJack fungerer i standardkonfigurasjonen.

## Hvem er berørt

Ifølge whitepaperet er praktisk talt alle Linux-baserte rutere sårbare, samt systemer med en helt annen kodebase. Følgende oversikt oppsummerer statusen i patch-matrisen på natjack.io (sist oppdatert 19. august 2026).

| Område | Produkter | Status |
|---|---|---|
| Linux / Netfilter | Linux-kjerne, OpenWRT, DD-WRT, nesten alle Linux-baserte rutere | Delfiks med CVE-2026-63913 fra Linux 7.1 og i Stable-versjonen 6.6.142.1; øker innsatsen, men gir ikke full beskyttelse. OpenWRT og DD-WRT trenger Netfilter-endringene. |
| BSD | FreeBSD pf, OpenBSD pf | FreeBSD fra 15.0.0 kraftig svekket gjennom en endring fra OpenBSD, eldre versjoner er berørt. OpenBSD har vært betydelig bedre beskyttet siden 2016. |
| Windows | Windows NAT (Hyper-V vSwitch med NAT) | CVE-2026-56181 (juli 2026) og CVE-2026-56179 (august 2026), begge vurdert som moderate. Mitigeringen for CVE-2026-56179 er deaktivert som standard og aktiveres via Registry. Windows Internet Connection Sharing er under vurdering. |
| Nettverksenheter | Cisco Firepower og Meraki, NETGEAR Nighthawk, Google Nest WiFi Pro, SpaceX Starlink, Amazon eero | Avhengig av produsent: delvis beskyttelse, konfigurasjonsanbefalinger eller ingen oppdatering. eeroOS 7.16.1 tvinger frem strengere kontroll av forbindelsestilstanden; tilfeldig tildeling av NAT-porter kan i tillegg slås på og står som standard på «Direct». |
| Hotspots | iOS Personlig hotspot, macOS Internett-deling, Android-hotspot | berørt |
| Virtualisering og containere | Hyper-V, KVM/QEMU, Apple Virtualization Framework, Docker (Bridge), FreeBSD Jails, GKE, MicroK8s med Calico eller Flannel, Azure AKS | berørt; beskyttelse først og fremst gjennom konfigurasjon (se nedenfor) |
| Sky | AWS NAT Gateway og NLB, Google Cloud NAT, Cloud Run, Azure Firewall, Azure NAT Gateway, Azure Functions | AWS har hardenet på serversiden, kundene trenger ikke gjøre noe. AWS Lambda er beskyttet fordi `NET_RAW` mangler. For de øvrige tjenestene må statusen på natjack.io kontrolleres. |

## Er tiltak nødvendige?

Det avgjørende er hvem som befinner seg bak samme NAT-enhet; om ruter-modellen din står på listen, er av underordnet betydning. Hver variant forutsetter at angriperen allerede kontrollerer en enhet, VM eller container bak NAT-enheten. Der dette bare er egne, betrodde enheter, ville en angriper med denne tilgangen uansett ha enklere veier. Whitepaperet slår derfor fast at de fleste hjemmebrukere ikke er alvorlig berørt, mens konsekvensene veier betydelig tyngre for bedrifter og tjenesteleverandører.

![Tre nivåer: ingen umiddelbar handling ved kun egne enheter, vurder og harden ved adskilte gjestenett på samme brannmur, tiltak nødvendige ved fremmede brukere eller arbeidslaster på samme NAT](../images/natjack-nat-tabellen-angriff/massnahmen-noetig.svg)

I sveitsiske SMB-er er det midterste nivået det vanligste tilfellet: Gjeste-Wi-Fi-et er separert med VLAN, men går via samme brannmur til internett som bedriftsnettet. VLAN-separasjonen forhindrer ARP-spoofing og direkte tilgang, men begge nettverkene deler fortsatt NAT-tabellen. For downstream-varianten måtte angriperen være i samme subnett som offeret; upstream-varianten fungerer på tvers av VLAN-grensen, men er mer krevende og trenger en ekstern server. Tiltak er klart nødvendige der fremmede befinner seg i samme subnett (Wi-Fi på hotell, legekontor eller skole uten klientisolasjon) og på container- og Kubernetes-verter der arbeidslaster med ulike tillitsnivåer kjører. En kompromittert npm- eller PyPI-pakke i en container er tilstrekkelig som utgangspunkt der.

For e-posttjenester er det verdt å se spesielt på interne forbindelser uten TLS: skannere, fagsystemer og overvåkingssystemer som leverer ukryptert til et internt relé via port 25, samt IMAP uten TLS. Artikkelen [E-postsending via et relé: kontroller TLS og autentisering](/blog/mail-relay-tls-authentisierung-pruefen) beskriver hvordan du kontrollerer TLS og autentisering på reléet.

## Tiltak

Anbefalingene i whitepaperet kan organiseres i fem lag. De skiller seg etter hvilke sårbarheter de hjelper mot.

![Fem beskyttelseslag: kryptering, separasjon av tillitssoner, anti-spoofing, NAT-herding og overvåking, med hver sin effekt på hijacking, portavdekking og Denial of Service](../images/natjack-nat-tabellen-angriff/schutzschichten.svg)

### Kryptering

TLS på alle forbindelser, også mellom interne systemer, gjør overtagne TCP-forbindelser verdiløse: Angriperen kan avbryte dem, men verken lese med eller injisere data. For DNS anbefaler whitepaperet DNSSEC mot forfalskede svar samt DNS over HTTPS eller DNS over TLS mot oppfanging. Kryptering hjelper ikke mot portavdekking og Denial of Service.

### Separasjon av tillitssoner

Drift ikke-tiltrodd utstyr og arbeidslaster i egne subnett og VLAN-er, med L3/L4-ACL-er som hindrer all tilgang til betrodde verter. Mer effektivt er en egen NAT-enhet eller en egen ekstern adresse per tillitssone, for uten en felles NAT-tabell mangler grunnlaget for alle variantene. I skyen betyr dette: Ikke kjør betrodde og fremmede arbeidslaster bak samme NAT Gateway, og bruk dedikerte i stedet for delte IP-adresser for serverless-tjenester. I Kubernetes kjører ikke-tiltrodd pods på egne noder.

### Anti-spoofing

Aktiver IP Source Guard eller en sammenlignbar funksjon på switchen eller tilgangspunktet og uRPF (Reverse Path Filtering) på ruteren, slik at klienter bare kan sende med sin egen adresse. I containere hindrer fjerning av capability-en `NET_RAW` at en kompromittert prosess kan generere forfalskede pakker. Docker tildeler denne capability-en som standard.

```bash
docker run --cap-drop=NET_RAW --user 1000:1000 example/app:1.4
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Effekt |
|---|---|
| `run` | Starter en ny container fra et image |
| `--cap-drop=NET_RAW` | Fjerner containerens rett til råsockets; forfalskede IP-pakker kan dermed ikke lenger opprettes |
| `--user 1000:1000` | Kjører prosessen med bruker- og gruppe-ID 1000 i stedet for som root |
| `example/app:1.4` | Containerens image og tagg (eksempel) |

</details>

`ping` trenger i noen images `NET_RAW`; på nyere kjerner fungerer det vanligvis også uten, via upriviligerte ICMP-sockets. I Kubernetes håndteres dette av containerens `securityContext`:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - NET_RAW
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Effekt |
|---|---|
| `runAsNonRoot: true` | Kubernetes starter ikke containeren dersom den ville kjørt som root |
| `allowPrivilegeEscalation: false` | Hindrer at prosessen får ytterligere rettigheter, for eksempel via setuid-programmer |
| `capabilities.drop: [NET_RAW]` | Fjerner råsocket-capability-en, som `--cap-drop=NET_RAW` i Docker |

</details>

Pod Security Standard `restricted` krever at containere gir fra seg alle capabilities (`drop: [ALL]`), og dekker dermed `NET_RAW`.

### NAT-herding

Installer tilgjengelige oppdateringer: kjerne eller firmware med Netfilter-fiksen, Windows-oppdateringene fra juli og august 2026 på Hyper-V-verter med NAT-nettverk, og FreeBSD fra 15.0.0. Om kjernen i distribusjonen din inneholder fiksen for CVE-2026-63913, fremgår av endringsloggen til kjernepakken.

På Linux-rutere og container-verter kan Loose Mode i tillegg slås av. Deretter tar Netfilter bare TCP-forbindelser med fullstendig handshake inn i tabellen.

```bash
sysctl net.netfilter.nf_conntrack_tcp_loose
sudo sysctl -w net.netfilter.nf_conntrack_tcp_loose=0
echo "net.netfilter.nf_conntrack_tcp_loose = 0" | sudo tee /etc/sysctl.d/90-natjack.conf
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Effekt |
|---|---|
| `sysctl <schlüssel>` | Viser gjeldende verdi; `1` betyr at Loose Mode er aktiv (standard) |
| `-w` | Skriver verdien umiddelbart til den kjørende kjernen, uten omstart |
| `nf_conntrack_tcp_loose=0` | Slår av overtakelse av forbindelser uten observert handshake |
| `tee /etc/sysctl.d/90-natjack.conf` | Lagrer innstillingen permanent, slik at den overlever en omstart |

</details>

Loose Mode finnes av en grunn: Etter omstart av ruteren eller failover i en klynge med `conntrackd` avbrytes eksisterende forbindelser uten den. Kontroller dette før omleggingen, særlig på høytilgjengelige brannmurer. Whitepaperet påpeker uttrykkelig at flere tiltak må avveie mellom sikkerhet, tilgjengelighet og protokollkompatibilitet.

Flere innstillinger, så langt produktet ditt tilbyr dem:

- **Forbindelsesgrense per klient:** Whitepaperet anbefaler en øvre grense på omtrent 10 000 samtidige forbindelser per klient. I pf-baserte brannmurer som OPNsense og pfSense finner du innstillingen i de avanserte alternativene for brannmurregelen (pf: `max-src-states`).
- **Slå av Port Preservation og Endpoint-Independent Mapping:** Gjør det vanskeligere å fastslå porter. I pf erstatter en NAT-regel uten `static-port` kildeporten tilfeldig. Vær oppmerksom på at enkelte VoIP- og peer-to-peer-applikasjoner bygger på faste tilordninger.
- **ISN-randomisering:** I pf via `modulate state` i stedet for `keep state`. Du bør unngå regler med `flags any`, fordi de tillater forbindelser uten gyldig handshake.

### Overvåking

Whitepaperet nevner flere tegn på angrepsforsøk: en full eller nesten full NAT-tabell, pakkeflommer fra én klient over et stort område av kildeporter, samme IP-adresse på to MAC-adresser eller én MAC-adresse med flere IP-adresser, flommer av RST-pakker med varierende sekvensnumre, sekvensnumre langt utenfor TCP-vinduet og pakker med påfallende lav TTL. Under Linux viser en sammenligning av to verdier hvor full tabellen er:

```bash
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Effekt |
|---|---|
| `nf_conntrack_count` | Antall oppføringer som for tiden er i bruk i tabellen |
| `nf_conntrack_max` | Maksimal størrelse på tabellen; avhengig av arbeidsminnet (med 4 GB eller mer: 262 144 oppføringer) |

</details>

Dersom den første verdien varig ligger nær den andre, er det grunn til å undersøke, uavhengig av NatJack. Mange brannmurer viser samme nøkkeltall som «State Table» eller «Sessions» i dashbordet og kan varsle ved en terskelverdi.

## Vurdering

NatJack utnytter antakelser som har vært innebygd i NAT-implementeringer i flere tiår, og ikke én enkelt programmeringsfeil. Derfor finnes det heller ingen patch som fullstendig eliminerer angrepsklassen: Linux og Windows har økt innsatsen som kreves, AWS har forbedret løsningen på serversiden, og mange enheter forblir uten oppdatering. De varige tiltakene ligger i egen arkitektur: krypterte protokoller også i det interne nettverket og ingen felles NAT-enhet for systemer du har ulik tillit til. Den som har gjennomført begge deler, kan håndtere NatJack med normal patch-rytme.

## Endringslogg

- **29. november 2026:** Lagt til: CVE-2026-63913 er inkludert både i Linux 7.1 og i Stable-versjonen 6.6.142.1. Presisert: eeroOS 7.16.1 tvinger frem strengere kontroll av forbindelsestilstanden; tilfeldig NAT-porttildeling er valgfritt.

## Kilder

1.  [NatJack (natjack.io)](https://natjack.io/): Forskerens prosjektside med patch-matrise per produkt, CVE-liste og anbefalinger; status for matrisen 19. august 2026.

2.  [NatJack White Paper 1.0 (PDF)](https://natjack.io/natjack_white_paper_1.0.pdf): Malcolm Stagg, SODIUM-24, LLC, august 2026; teknisk beskrivelse av de fem sårbarhetene, CVSS-vurderinger, mitigeringer og indikatorer.

3.  [Black Hat USA 2026: Breaking Trust Boundaries](https://blackhat.com/us-26/briefings/schedule/#breaking-trust-boundaries-exploiting-design-assumptions-in-network-infrastructure-53311): Foredrag fra 6. august 2026, der angrepsklassen ble offentlig kjent.

4.  [Microsoft: CVE-2026-56181](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-56181): Windows NAT, downstream-variant ved Hyper-V; oppdatering juli 2026.

5.  [Microsoft: CVE-2026-56179](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-56179): Windows NAT, upstream-variant ved Hyper-V; oppdatering august 2026, mitigering må aktiveres via Registry.

6.  [Linux-kjerne: Netfilter-commit for CVE-2026-63913](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/net/netfilter/nf_conntrack_proto_tcp.c?id=2bb6d82b586ea5a4cb73bbdd6b7432e96096bc77): Delvis mitigering i TCP-sporingen til Netfilter.

7.  [FreeBSD: pf-commit](https://github.com/freebsd/freebsd-src/commit/9485d22286603ef2ac2e2009dd7dfcc6a59e2283): Endring overtatt fra OpenBSD, som i FreeBSD 15.0.0 gjør de fleste variantene betydelig vanskeligere.

8.  [eero: Protecting eero customers from NatJack](https://eero.com/blog/articles/protecting-eero-customers-from-natjack): eeroOS 7.16.1 tvinger frem strengere kontroll av forbindelsestilstanden og leveres automatisk.

9.  [eero: NAT port mode](https://eero.com/support/articles/what-is-nat-port-mode): «Randomized» bruker tilfeldige eksterne porter; «Direct» er standardinnstillingen.

10.  [AWS: Troubleshoot NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html): Informasjon om portutnyttelse etter herdingen på serversiden, som AWS viser til i sin uttalelse.

11.  [Linux-kjernedokumentasjon: Netfilter Conntrack Sysctl](https://docs.kernel.org/networking/nf_conntrack-sysctl.html): Beskrivelse av `nf_conntrack_tcp_loose`, `nf_conntrack_max` og de øvrige Conntrack-parametrene.
