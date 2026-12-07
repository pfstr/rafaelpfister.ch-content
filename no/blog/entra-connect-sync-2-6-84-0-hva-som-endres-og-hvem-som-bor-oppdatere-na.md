---
slug: "entra-connect-sync-2-6-84-0-hva-som-endres-og-hvem-som-bor-oppdatere-na"
title: "Entra Connect Sync 2.6.84.0: Hva som endres, og hvem som bør oppdatere nå"
navTitle: "Entra Connect 2.6.84"
description: "Sikkerhetsutgivelsen gir Passkey-støtte og endringer i appautentisering, PowerShell og Password Hash Sync. Forgjengerversjonen ble trukket tilbake; derfor krever oppdateringen en gradert beslutning."
date: "2026-07-17"
kategorie: "Microsoft Entra"
timeToRead: "11 min lesetid"
themen:
  - microsoft-entra
  - active-directory-entra
draft: false
translationOf: "entra-connect-2-6-84-0"
translationId: article-85bd27acb917e406
translationReview: required
translationSourceHash: 4e86004e407daebf40b699b8d68db7ba6deace4a27e31e29e727635342d2dfd0
translatedAt: 2026-12-07T03:30:45.992Z
translationModel: gpt-5.6-terra
url: https://rafaelpfister.ch/no/blog/entra-connect-sync-2-6-84-0-hva-som-endres-og-hvem-som-bor-oppdatere-na
---

# Entra Connect Sync 2.6.84.0: Hva som endres, og hvem som bør oppdatere nå

Microsoft lanserte Entra Connect Sync 2.6.84.0 som en sikkerhetsutgivelse 7. juli 2026 og anbefaler en rask oppgradering. Samtidig ble den direkte forgjengeren 2.6.79.0 trukket tilbake på grunn av et installasjonsproblem som ble oppdaget i ettertid. Konsekvensen er verken «installer umiddelbart overalt» eller «vent og ignorer»: Berørte systemer og systemer som snart faller utenfor support, bør bytte raskt, mens alle andre først kan teste oppdateringen kontrollert.

## Hvorfor denne utgivelsen fortjener særlig forsiktighet

2.6-serien av Entra Connect Sync har hatt en humpete start. En kort gjennomgang, fordi den er relevant for oppdateringsbeslutningen:

- **2.6.1.0** (februar 2026) rettet blant annet en feil der redigering av Entra ID-tilkoblingskonfigurasjonen i Synchronization Service Manager slettet parameterne for Application-Based Authentication, slik at veiviseren og sertifikatrotasjonen mislyktes. For alle 2.5-versjoner gjaldt derfor den bemerkelsesverdige anbefalingen om rett og slett ikke å bruke produktets administrasjonsgrensesnitt.
- **2.6.3.0** (mars 2026) var en hurtigreparasjon for et problem der Auto-Upgrade kunne stoppe Entra Connect-serveren uventet. Nødløsningen den gang: Auto-Upgrade oppdager manuelt endrede konfigurasjonsfiler og hopper ganske enkelt over slike servere.
- **2.6.79.0** (juni 2026) ble trukket helt tilbake etter publisering. Installasjonsprogrammet er ikke lenger tilgjengelig; ifølge Microsoft skal de som har installert versjonen, avinstallere den og installere 2.6.84.0. Microsoft dokumenterer ikke hva problemet konkret var.

Per i dag er versjon 2.6.84.0 bare tilgjengelig for nedlasting via Microsoft Entra Admin Center («Released for download»). En Auto-Upgrade-utrulling er ennå ikke annonsert. Også dette er et signal: Microsoft distribuerer ennå ikke selv versjonen bredt til eksisterende installasjoner.

## Nye funksjoner

### Phishing-resistent pålogging i installasjonsveiviseren (forhåndsvisning)

Installasjonsveiviseren støtter nå pålogging med passkeys og FIDO2-sikkerhetsnøkler via Windows Web Account Manager (WAM). Bakgrunnen er at Microsoft siden 2024/2025 gradvis har håndhevet MFA for pålogginger til Azure- og Entra-administrasjonsgrensesnitt, og mange organisasjoner har begrenset administratorkontoene sine til phishing-resistente metoder (FIDO2, passkeys, sertifikatbasert autentisering) med Conditional Access. Nettopp disse godt sikrede kontoene kunne hittil ikke logge på i Entra Connect-veiviseren, fordi den innebygde påloggingsdialogen ikke støttet metodene. I praksis førte dette til uheldige omveier: for eksempel egne «oppsettskontoer» med svakere autentiseringskrav, bare for å få veiviseren gjennomført. Dette gapet lukkes nå, om enn foreløpig som forhåndsvisning.

### Støtte for den franske Sovereign Cloud

2.6.84.0 gir støtte for det franske Sovereign Cloud-miljøet, inkludert pass-through authentication, Seamless Single Sign-On, Password Writeback og Health Agent-overvåking. Samtidig ble det rettet en feil der Application Proxy-skynavnet i France Cloud ikke ble løst opp korrekt, og PTA-registreringen mislyktes med «EnvironmentName attribute is invalid».

## Atferdsendringer i detalj

Den mest interessante delen av utgivelsen er ikke de nye funksjonene, men den endrede atferden. Flere av dem korrigerer designbeslutninger som har ført til overraskelser i praksis.

### Auto-Upgrade ødelegger ikke lenger tilpassede konfigurasjonsfiler

Dette er endringen med lengst forhistorie. Tidligere overskrev Auto-Upgrade filen `miiserver.exe.config` fullstendig ved oppdatering. Manuelle tilpasninger gikk tapt. Det høres ut som et spesialtilfelle, men var det ikke: Microsoft selv hadde instruert administratorer i FIPS-miljøer om å redigere nettopp denne filen for at Password Hash Synchronization skulle fungere med aktivert FIPS-modus. De som fulgte den offisielle veiledningen, hadde altså en «modifisert» konfigurasjonsfil.

Konsekvensene viste seg ved oppgradering til 2.5.190.0 og 2.6.1.0 som et kjent problem: Hvis installasjonsprogrammet oppdager en endret `miiserver.exe.config`, lar det filen være urørt; da mangler imidlertid den nye assembly-bindingen, og synkroniseringstjenesten mislykkes etter oppgraderingen med `System.IO.FileLoadException: Could not load file or assembly 'System.Diagnostics.DiagnosticSource, Version=6.0.0.1'`. Den dokumenterte løsningen: legg manuelt til en bindingRedirect i `assemblyBinding`-seksjonen i `miiserver.exe.config` (under `%programfiles%\Microsoft Azure AD Sync\Bin`):

```xml
<dependentAssembly>
  <assemblyIdentity name="System.Diagnostics.DiagnosticSource" publicKeyToken="cc7b13ffcd2ddd51" culture="neutral" />
  <bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
</dependentAssembly>
```

Start deretter ADSync-tjenesten på nytt. Hurtigreparasjonen 2.6.3.0 dempet problemet bare for Auto-Upgrade: berørte servere ble ganske enkelt hoppet over og forble på gammel versjon. Med 2.6.84.0 kommer den egentlige løsningen: Oppgraderingsprosessen slår sammen kundetilpasninger med den nye konfigurasjonen og validerer resultatet før det tas i bruk. De som oppgraderer manuelt fra en berørt versjon, bør likevel kontrollere tilstanden til `miiserver.exe.config` på forhånd og sikkerhetskopiere filen: Slå sammen-mekanismen er ny og dermed ennå ikke utprøvd i praksis.

### Application-Based Authentication: Slutt på stille fallback og stille omstilling

Som en påminnelse: Siden 2.5.76.0 er Application-Based Authentication (ABA) generelt tilgjengelig og standard. I stedet for den gamle Directory Synchronization Account (en skykonto med lagret passord) autentiserer synkroniseringsserveren seg som en Entra ID-applikasjon med et sertifikat, ideelt sett TPM-beskyttet. Dette er en betydelig mer robust arkitektur: Ingen passord som kan lekke, og en legitimasjon som er bundet til maskinen.

2.6.84.0 rydder opp i to atferdsmønstre som har undergravd denne sikkerhetsgevinsten:

**Ingen stille fallback lenger.** Hvis ABA-oppsettet i veiviseren mislyktes, falt oppsettet hittil uten kommentar tilbake til den gamle kontoen. Resultatet: Administratoren trodde at de hadde sertifikatbasert pålogging, men serveren kjørte i realiteten med den gamle passordkontoen. Et klassisk fail-open-mønster. Nå avbryter veiviseren med en tydelig feilmelding («Microsoft Entra Connect could not configure application-based authentication for this server. Setup cannot continue.»), slik at den faktiske årsaken blir rettet i stedet for skjult.

**Ingen automatisk omstilling i bakgrunnen lenger.** Tidligere byttet Entra Connect eksisterende servere fra den gamle kontoen til ABA på egen hånd mens synkroniseringen var i drift. Godt ment fra et sikkerhetsperspektiv, men en betydelig risiko driftsmessig: En autentiseringsmetode endres uoppfordret, uten endringsvindu og uten at noen vet om det. Og hvis noe går galt (TPM-problemer, Conditional Access-konflikter, brannmur), stopper synkroniseringen. Nå gjelder: Bare nye installasjoner konfigurerer ABA automatisk; eksisterende servere bytter først når en administrator starter veiviseren og eksplisitt velger **Configure application-based authentication to Microsoft Entra ID**. Byttet hører dermed igjen hjemme der det hører hjemme: i en planlagt endring.

I tillegg er TPM-håndteringen forbedret: Oppsettet tester nå sertifikatets evne til å signere på forhånd og håndterer TPM-signaturkontrollen korrekt. På servere med feilaktig TPM-fastvare som ikke kan produsere en gyldig signatur, faller oppsettet kontrollert tilbake til et programvarebasert sertifikat. Også dette har en forhistorie: TPM-relaterte ABA-feil gikk igjen i flere tidligere utgivelser (2.5.79.0, 2.5.190.0), blant annet på grunn av inkompatibiliteter mellom TPM-implementeringer og standard signeringsmetode i MSAL-biblioteket.

### PowerShell-cmdleter krever nå eksplisitt administratorpålogging

En endring som skriptoperatører må kjenne til: Cmdletene `Set-ADSyncAADCompanyFeature` og `Set-ADSyncAADPasswordSyncState`, som endrer skykonfigurasjonen, krever nå parameteren `-AADUsername` for interaktiv administratorautentisering. Også veiviseren selv skriver ikke lenger skyendringer med lagrede tjenestelegitimasjoner, men via en interaktiv MSAL-pålogging. Avinstallasjonsveiviseren ber dessuten om administratorlegitimasjon for opprydding av skykonfigurasjonen; hvis dette hoppes over, ryddes det bare lokalt.

Bakgrunnen er den samme røde tråden som for ABA: Handlinger mot tenant-en skal knyttes til en reell, sporbar administratoridentitet i stedet for en anonym tjenestekonto. Dette passer med en feilretting i samme utgivelse: Tidligere logget administratorrevisjonsloggingen ved endringer i synkroniseringsregler identiteten til tjenestekontoen i stedet for administratoren som faktisk handlet: et revisjonsspor som ikke oppfyller sin hensikt. Først sammen gir begge deler brukbar revisjon. Den praktiske konsekvensen: De som hittil har kalt disse cmdletene uten tilsyn i skript, må bygge om disse prosessene: interaktiv autentisering og automatisering passer ikke sammen.

### PHS-selvreparasjon fjernet

Den minst iøynefallende, men konseptuelt mest interessante endringen: Password Hash Synchronization reaktiverer ikke lenger skyfunksjonsflagget sitt av seg selv i bakgrunnen. Hvis flagget er deaktivert, må en administrator aktivere det eksplisitt igjen.

Tidligere gjaldt: Hvis PHS ble deaktivert på tenant-nivå (bevisst eller ved et uhell), «helbredet» funksjonen seg selv og slo seg på igjen. For miljøer som bevisst hadde deaktivert PHS (for eksempel av compliance-hensyn, fordi passordhasher ikke skal flyte til skyen, eller under en migreringsfase), var dette en funksjon som overstyrte en dokumentert administratorbeslutning. At nettopp en mekanisme som synkroniserer passordhasher, reaktiverte seg selv på eget initiativ, var vanskelig å forsvare.

Men baksiden må ikke utelates: Selvreparasjonen har også reddet miljøer der flagget ble deaktivert av en feil eller et mislykket skript uten at noen la merke til det. Denne sikringen faller nå bort. De som bruker PHS i produksjon (selv om det bare er som fallback for nødinnlogging), bør fremover overvåke PHS-status aktivt, for eksempel via Entra Connect Health eller ved å se på heartbeat-verdiene for synkroniseringen.

### Oppdaterte komponenter: SQL LocalDB 2022, MSAL, VC++-runtime

Mindre spektakulær, men på overtid, er moderniseringen av de medfølgende komponentene:

- **SQL Server LocalDB 2019 → 2022.** Den interne databasen i Entra Connect var hittil basert på SQL Server 2019 Express LocalDB (en versjon med Mainstream Support som utløp i februar 2025). Med SQL Server 2022 er installasjonen igjen på en versjon med løpende support.
- **MSAL 4.64.1 → 4.83.3.** Microsoft Authentication Library er den sentrale komponenten for all tokeninnhenting (ABA, veiviserpålogging, PowerShell). Hoppet på rundt tjue minor-versjoner tar med seg oppsamlede rettinger og forbedringer i biblioteket.
- **Visual C++ Redistributable 2013 → 2015–2022 (14.42).** Det bemerkelsesverdige her er mindre oppdateringen enn gammel arv: Fram til denne utgivelsen krevde Entra Connect et kjøretidsmiljø med support som utløp i april 2024. VC++ 2013-avhengigheten er nå helt fjernet.

Dette passer med den generelle merknaden i versjonsnotatene om at «multiple security vulnerabilities in bundled third-party dependencies» er rettet. Det er trolig hovedgrunnen til klassifiseringen som sikkerhetsutgivelse: Utdaterte medfølgende komponenter er ikke et kosmetisk problem i et produkt som kjører med rettigheter nær Domain Admin i sentrum av identitetsinfrastrukturen.

## De øvrige feilrettingene

For fullstendighetens skyld, de resterende rettingene:

- **Metaverse-søk i Synchronization Service Manager** er reparert. Etter advarselen om ikke å bruke grensesnittet i eldre versjoner i det hele tatt, blir det nå tilsynelatende vedlikeholdt igjen.
- **PowerShell-diagnoserapport (HTML)** gjengis igjen korrekt; relevant for alle som bruker `Invoke-ADSyncDiagnostics` i supportsaker.
- **Generic SQL Connector:** Profilopprettelse mislyktes fordi obligatoriske parametere ikke ble fylt ut under konfigurasjonen. Dette gjelder miljøer som kobler til ytterligere kataloger via GSQL Connector.
- **China Cloud:** Instansnavnet ble ikke løst opp korrekt av Discovery Endpoint API, noe som kunne føre til at gjenkjenning av skyinstansen mislyktes.
- **Administratorrevisjonslogging** logger nå den faktiske administratoren i stedet for tjenestekontoen ved endringer i synkroniseringsregler (se ovenfor).

## Supportfrister: Hvem må likevel handle nå

Siden mars 2023 har Entra Connect Sync 2.x hatt en streng avviklingspolicy: Hver versjon faller utenfor support tolv måneder etter at etterfølgerversjonen ble lansert. Gjeldende frister:

| Versjon | Slutt på support |
| --- | --- |
| 2.5.3.0 | **31. juli 2026** |
| 2.5.76.0 | 1. september 2026 |
| 2.5.79.0 | 23. oktober 2026 |
| 2.5.190.0 | 2. februar 2027 |
| 2.6.1.0 | 10. mars 2027 |
| 2.6.3.0 | 7. juli 2027 |

De som fortsatt kjører 2.5.3.0, har altså bare to uker igjen av supportperioden. Her er spørsmålet ikke om, men bare til hvilken versjon det skal oppdateres. Microsoft understreker dessuten at versjoner som er utenfor support, kan slutte å fungere «unexpectedly»; for de avviklede 1.x-versjonene er synkroniseringen nå faktisk slått av på serversiden. Minimumskravene er fortsatt .NET Framework 4.7.2 og TLS 1.2; installasjonsprogrammet finnes kun i Entra Admin Center (Entra ID → Entra Connect → Get started), ikke lenger i Download Center.

## Anbefaling etter utgangsversjon

Microsoft anbefaler å oppdatere «så raskt som mulig». Denne anbefalingen sto imidlertid ordrett også over versjon 2.6.79.0, versjonen som senere ble trukket tilbake. Den nyere utgivelseshistorikken (tilbaketrukket installasjonsprogram, hurtigreparasjon på grunn av stoppede servere, UI-advarsler over flere versjoner) berettiger en nøktern vurdering fremfor en refleks.

Min vurdering for typiske miljøer:

**Det er forsvarlig å vente noen uker** hvis du kjører en versjon som fortsatt støttes (2.5.190.0 eller nyere), ingen av de rettede problemene rammer deg akutt og ingen av de nye funksjonene er nødvendige. Ifølge versjonsnotatene ligger de rettede sikkerhetssårbarhetene i medfølgende tredjepartskomponenter; en Entra Connect-server bør uansett være så isolert (ingen Internett-tilgang unntatt til Microsoft-endepunkter, ingen interaktive pålogginger, Tier 0-behandling) at tidsvinduet kan forsvares. Hvis versjonen forblir uten tilbakekalling i noen uker og Microsoft starter Auto-Upgrade-utrullingen, er det et klart bedre kvalitetssignal enn enhver kunngjøring.

**Du bør handle raskt** dersom ett av disse punktene gjelder:

- **Du har installert 2.6.79.0.** Da er instruksen entydig: Avinstaller og installer 2.6.84.0, ikke vent.
- **Du kjører 2.5.3.0** (slutt på support 31. juli 2026) eller en enda eldre versjon som allerede er utløpt.
- **Ett av de rettede problemene rammer deg konkret**, for eksempel ABA-oppsett på TPM-servere, GSQL Connector eller revisjonskravet om at regelendringer skal tilordnes riktig administrator.

For selve oppgraderingen gjelder den vanlige fremgangsmåten, som er særlig anbefalt med denne utgivelseshistorikken: Eksporter konfigurasjonen på forhånd (veiviseren tilbyr **View or export current configuration**), installer først oppdateringen på en server i Staging Mode og kontroller synkroniseringssykluser, veiviser og sertifikatrotasjon der, før den aktive serveren oppdateres. De som har en tilpasset `miiserver.exe.config`, sikkerhetskopierer den før oppdateringen og kontrollerer etterpå om den nye slå sammen-mekanismen har overtatt tilpasningene korrekt. Og de som kjører skript med `Set-ADSyncAADCompanyFeature` eller `Set-ADSyncAADPasswordSyncState`, tester disse før produksjonsutrullingen; ellers stopper de på den nye obligatoriske parameteren.

## Kilder

1. [Microsoft Entra Connect: Version release history – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history): Offisielle versjonsnotater for 2.6.84.0, inkludert merknad om tilbakekalling av 2.6.79.0, avviklingstabell og det kjente problemet med modifisert miiserver.exe.config.
1. [Microsoft Entra Connect: Upgrade from a previous version to the latest – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version): Oppgraderingsprosedyre inkludert swing-migrering via en server i Staging Mode.
1. [Authenticate to Microsoft Entra ID by using application identity – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/authenticate-application-id): Hvordan Application-Based Authentication fungerer og erstatter den gamle tjenestekontoen.
1. [Microsoft Entra Connect: Phishing-resistant authentication – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-passwordless-authentication): Den nye passkey-/FIDO2-påloggingen i installasjonsveiviseren via Windows Web Account Manager.
1. [Microsoft Entra Connect: Automatic upgrade – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-automatic-upgrade): Mekanismen og forutsetningene for Auto-Upgrade, der utrullingen for 2.6.84.0 fortsatt gjenstår.
1. [Auditing administrator events in Microsoft Entra Connect Sync – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/admin-audit-logging): Administratorrevisjonsloggingen, der identitetstilordningen for synkroniseringsregler ble korrigert i denne utgivelsen.
1. [SQL Server 2019 – Microsoft Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/sql-server-2019): Supportdatoer for den tidligere medfølgende LocalDB-basen, der Mainstream Support utløp i februar 2025.
