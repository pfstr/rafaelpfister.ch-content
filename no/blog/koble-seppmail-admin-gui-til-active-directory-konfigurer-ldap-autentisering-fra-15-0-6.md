---
title: "Koble SEPPmail Admin-GUI til Active Directory: Konfigurer LDAP-autentisering fra 15.0.6"
navTitle: "Admin-LDAP-innlogging"
description: "Siden fastvare 15.0.6 kan administratorer av SEPPmail-apparatet autentiseres mot en ekstern LDAP-server som Active Directory, inkludert gruppetilordning til den lokale admin-gruppen. Konfigurasjon under User > Advanced Settings, trinn for trinn."
date: "2026-07-29"
kategorie: "SEPPmail"
timeToRead: "7 min. lesetid"
themen:
  - seppmail
slug: "koble-seppmail-admin-gui-til-active-directory-konfigurer-ldap-autentisering-fra-15-0-6"
translationId: "article-21092a3dad6b84cb"
draft: false
translationOf: seppmail-admin-gui-ldap-authentifizierung
translationSourceHash: 0f5a9a8d3839f66037e2d86b84866d34f2ba21592ab0f247de7bbc435be3b7bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:26:22.445Z
translationReview: automatic
aktualisiert: 2026-10-25
url: https://rafaelpfister.ch/no/blog/koble-seppmail-admin-gui-til-active-directory-konfigurer-ldap-autentisering-fra-15-0-6
---

# Koble SEPPmail Admin-GUI til Active Directory: Konfigurer LDAP-autentisering fra 15.0.6

Frem til fastvare 15.0.5 kjente administrasjonsgrensesnittet til SEPPmail Secure E-Mail Gateway bare lokale kontoer. De som ønsket en ryddig løsning, opprettet en egen lokal bruker for hver administrator og la vedkommende til i gruppen admin. Det fungerer, men har de vanlige ulempene med lokale kontoer: egne passord per apparat, ingen sentral offboarding og ingen håndheving av passordretningslinjene fra katalogtjenesten. Dette endres med patchutgivelsen 15.0.6. Admin-GUI-en kan ved behov autentisere administratorer mot en ekstern LDAP-server som Active Directory og tilordne AD-grupper til lokale grupper på apparatet.

De øvrige endringene i utgivelsen er oppsummert i artikkelen om [SEPPmail 15.0.6 og 15.0.6.1](/blog/seppmail-releases-15-0-6-und-15-0-6-1). Her handler det kun om den nye eksterne autentiseringen.

## Hva funksjonen gjør

Ifølge Extended Release Notes legger 15.0.6 til en ny seksjon, **External Authentication**, under **User > Advanced Settings**. Dermed autentiserer Admin-GUI-en seg mot en ekstern LDAP-server, og eksterne grupper (for eksempel AD-sikkerhetsgrupper) tilordnes lokale grupper på apparatet.

Eksternt autentiserte brukere vises lokalt på apparatet og oppfører seg som lokale brukere, med én forskjell: Passordet deres kan ikke endres på apparatet, siden det ligger på den eksterne LDAP-serveren. Passordansvaret flyttes dermed helt til katalogen.

Viktig avgrensning: Apparatet hadde allerede tidligere ekstern autentisering, men kun for GINA-nettgrensesnittet, konfigurert per Managed Domain (seksjonen External authentication i domeneoppsettet). Nytt i 15.0.6 er at også tilgangen til selve administrasjonsgrensesnittet går via LDAP.

Om HIN Mailgateway også har fått LDAP-innloggingen, tester jeg fortsatt og vil oppdatere artikkelen etterpå. Siden HIN-apparatene bygger på samme SEPPmail-fastvare, går jeg ut fra det.

## Forutsetninger

Før oppsettet bør tre ting være på plass:

- **Fastvare 15.0.7 eller nyere:** Funksjonen kom med 15.0.6. Siden 2. september 2026 har patchutgivelsen 15.0.7 vært tilgjengelig. Den retter blant annet en omgåelse av MFA-kravet (SEC-100) og en Command Injection i konfigurasjonsbehandlingen (CVE-2026-84830). Apparatet bør minst ha denne versjonen; feature-grenen 15.1 (for tiden hotfix 15.1.0.1 fra 29. september 2026) inneholder også funksjonen.
- **En LDAP-kompatibel katalog:** Active Directory, OpenLDAP eller tilsvarende. Hvis brukerne kun ligger i Entra ID, som ikke selv snakker LDAP, fungerer [Microsoft Entra Domain Services](/blog/microsoft-entra-domain-services-ldap-kerberos) som bro.
- **En bind-konto i katalogen:** En dedikert, uprivilegert tjenestekonto med lesetilgang som apparatet bruker til LDAP-søk. Ikke en domeneadministrator.
- **En AD-gruppe for gateway-administratorene:** For eksempel sikkerhetsgruppen SEPPmail-Admins, som senere tilordnes den lokale gruppen admin. Medlemskap i denne gruppen avgjør da om man får fullt administrativt tilgang.

TLS er aktivert som standard i tilkoblingsinnstillingene og bør forbli det; administratorenes påloggingsopplysninger hører ikke hjemme ukryptert på nettverket. Apparatet må kunne nå LDAP-serveren på den konfigurerte porten (vanligvis 636 for LDAPS).

## Oppsett under User > Advanced Settings

Konfigurasjonen finnes i Admin-GUI-en under **User > Advanced Settings**, i seksjonen **External Authentication**, og består av fire blokker.

**1. Connection Settings:** Avkrysningsboksen *Authenticate users to external LDAP server (e.g. Active Directory)* aktiverer funksjonen. Deretter følger serveradresse, port, alternativet *TLS required* samt Bind DN og Bind Password for tjenestekontoen.

**2. User Attributes:** Her defineres hvordan apparatet finner brukerobjekter: LDAP Object Class (i Active Directory vanligvis person), Search Base (OU-en eller containeren der administratorkontoene ligger) og e-postattributtet (standard: mail).

**3. Group Attributes:** Tilsvarende opplysninger for gruppeobjekter, slik at apparatet kan løse opp gruppemedlemskap.

**4. Mapping Settings:** Den avgjørende delen. Under *Remote Group* velges gruppen fra LDAP-serveren, og under *Local Group* velges én eller flere lokale grupper som den tilordnes. For fullt administrativt tilgang er dette gruppen admin; medlemmene er likestilt med standardbrukeren admin. De som vil differensiere, tilordner i stedet begrensede grupper som readonly admin eller funksjonsrelaterte grupper på apparatet.

Før lagring er det verdt å bruke den innebygde **Login Test**: Med brukernavn og passord for en testkonto kan du kontrollere om tilkobling, søk og autentisering fungerer før konfigurasjonen blir aktiv.

## Eksempelkonfigurasjoner

Følgende verdier må tilpasses eget miljø (eksempeldomene example.com). Feltnavnene tilsvarer External Authentication-seksjonen på apparatet.

### Active Directory

| Felt | Verdi |
|---|---|
| Server | dc01.example.com |
| Port | 636 |
| TLS required | aktivert |
| Bind DN | CN=svc-seppmail,OU=ServiceAccounts,DC=example,DC=com |
| Bind Password | Passord for tjenestekontoen |
| User: LDAP Object Class | person |
| User: Search Base | OU=IT,DC=example,DC=com |
| User: E-Mail Attribute | mail |
| Group: LDAP Object Class | group |
| Group: Search Base | OU=Groups,DC=example,DC=com |
| Mapping: Remote Group | SEPPmail-Admins |
| Mapping: Local Group | admin |

Merknader om Active Directory: Enhver tilgjengelig Domain Controller kan brukes som server; i miljøer med flere lokasjoner anbefales en DC på samme lokasjon eller et alias som peker mot flere DC-er. Port 636 er LDAPS; sertifikatet til DC-en må derfor kunne valideres av apparatet. Search Base bør avgrenses så mye at den inkluderer administratorkontoene, men ikke hele katalogen. Attributtet mail må være fylt ut på AD-kontoene.

### OpenLDAP

| Felt | Verdi |
|---|---|
| Server | ldap01.example.com |
| Port | 636 |
| TLS required | aktivert |
| Bind DN | cn=seppmail,ou=services,dc=example,dc=com |
| Bind Password | Passord for tjenestekontoen |
| User: LDAP Object Class | inetOrgPerson |
| User: Search Base | ou=people,dc=example,dc=com |
| User: E-Mail Attribute | mail |
| Group: LDAP Object Class | groupOfNames |
| Group: Search Base | ou=groups,dc=example,dc=com |
| Mapping: Remote Group | seppmail-admins |
| Mapping: Local Group | admin |

Merknader om OpenLDAP: I typiske oppsett ligger brukere som inetOrgPerson under ou=people. For grupper er groupOfNames det pålitelige valget, siden medlemskapet der er angitt via member-attributtet med full DN. posixGroup-grupper oppgir derimot bare medlemmene som memberUid (brukernavn i stedet for DN); om apparatet kan løse dette opp, er ikke dokumentert og bør testes med Login Test før omleggingen. Hvis serveren bare kjører med STARTTLS på port 389, skal den aktuelle porten angis i serverfeltet; tilkoblingen skal uansett aldri være ukryptert.

## Driftsmerknader

Tre punkter fortjener oppmerksomhet før LDAP-innlogging blir den eneste veien inn på apparatet:

- **Behold lokal nødtilgang.** Passordene til eksterne brukere ligger på LDAP-serveren. Hvis katalogen ikke er tilgjengelig (nettverksproblem, AD-vedlikehold eller gatewayen nettopp skal løse et problem med dette nettverket), er det fortsatt nødvendig med en lokal administratorkonto med sikkert lagret passord. Standardbrukeren admin bør derfor ikke avskaffes, men vedlikeholdes som dokumentert nødtilgang.
- **MFA er fortsatt relevant.** 15.0.6 har også endret MFA-innloggingen: Den andre faktoren legges ikke lenger til passordet, men etterspørres i et eget felt. Ekstern autentisering erstatter ikke den andre faktoren. En sårbarhet som under bestemte forhold kunne gi tilgang før alle MFA-trinn var fullført, ble først rettet i 15.0.7.
- **Offboarding via katalogen.** Den egentlige gevinsten ved integrasjonen: Når en administrator slutter i virksomheten, er det nok å deaktivere AD-kontoen eller fjerne personen fra den tilordnede gruppen. Det tidligere nødvendige vedlikeholdet av lokale kontoer på hvert apparat faller bort. De lokalt synlige, eksternt autentiserte brukerobjektene bør likevel sammenlignes med katalogen med jevne mellomrom.

## Konklusjon

LDAP-autentisering for Admin-GUI-en lukker et hull som lenge har eksistert på apparatet: Administratoradganger kan nå styres sentralt i katalogen i stedet for per enhet. Sammen med det separate MFA-feltet forbedrer 15.0.6 dermed innloggingen til administrasjonsgrensesnittet betydelig i én enkelt utgivelse. De som innfører funksjonen, bør holde gruppetilordningen bevisst restriktiv og beholde den lokale nødtilgangen.

## Endringslogg

- **25. oktober 2026:** Anbefalt minimumsversjon hevet fra 15.0.6.1 til 15.0.7, som retter en omgåelse av MFA-kravet (SEC-100) og CVE-2026-84830. Lagt til: Feature-grenen 15.1 (for tiden 15.1.0.1) inneholder også funksjonen.

## Kilder

1.  [SEPPmail Extended Release Notes 15.0](https://downloads.seppmail.com/extrelnotes/150/ERN15.0.html): Oppføring om Admin-GUI-autentisering med funksjonsbeskrivelse, konfigurasjonssted og oppførselen til eksternt autentiserte brukere; sikkerhetsfikser i 15.0.7 (SEC-100, CVE-2026-84830).

2.  [SEPPmail-dokumentasjon – «User > Advanced Settings»](https://docs.seppmail.com/ch/07_mi_15_usr_04_advanced-settings.html): Referanse for feltene i External Authentication-seksjonen (Connection, User Attributes, Group Attributes, Mapping, Login Test).

3.  [SEPPmail-dokumentasjon – «Groups»](https://docs.seppmail.com/ch/07_mi_16_groups.html): Forhåndsdefinerte grupper på apparatet; medlemmer av gruppen admin har ubegrenset administrativ tilgang.

4.  [SEPPmail-dokumentasjon – «Revision History»](https://docs.seppmail.com/ch/20_revision-history.html): Offisielle release notes for 15.0.6 med oppføringen om Admin-GUI-autentisering mot eksterne LDAP-servere samt for de påfølgende utgivelsene 15.0.7, 15.1.0 og 15.1.0.1.

5.  [SEPPmail 15.0.6 og 15.0.6.1: Sikkerhetsfikser og nye admin-funksjoner](/blog/seppmail-releases-15-0-6-und-15-0-6-1): Oversikt over alle endringene i de to utgivelsene.
