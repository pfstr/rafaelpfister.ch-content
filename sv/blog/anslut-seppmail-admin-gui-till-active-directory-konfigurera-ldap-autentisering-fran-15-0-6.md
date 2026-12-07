---
title: "Anslut SEPPmail Admin GUI till Active Directory: konfigurera LDAP-autentisering från 15.0.6"
navTitle: "LDAP-inloggning för admin"
description: "Sedan firmware 15.0.6 kan administratörer av SEPPmail-appliance autentiseras mot en extern LDAP-server som Active Directory, inklusive gruppmappning till den lokala gruppen admin. Konfiguration under User > Advanced Settings, steg för steg."
date: "2026-07-29"
kategorie: "SEPPmail"
timeToRead: "7 min läsning"
themen:
  - seppmail
slug: "anslut-seppmail-admin-gui-till-active-directory-konfigurera-ldap-autentisering-fran-15-0-6"
translationId: "article-21092a3dad6b84cb"
draft: false
translationOf: seppmail-admin-gui-ldap-authentifizierung
translationSourceHash: 0f5a9a8d3839f66037e2d86b84866d34f2ba21592ab0f247de7bbc435be3b7bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:25:59.394Z
translationReview: automatic
aktualisiert: 2026-10-25
url: https://rafaelpfister.ch/sv/blog/anslut-seppmail-admin-gui-till-active-directory-konfigurera-ldap-autentisering-fran-15-0-6
---

# Anslut SEPPmail Admin GUI till Active Directory: konfigurera LDAP-autentisering från 15.0.6

Fram till firmware 15.0.5 kände administrationsgränssnittet för SEPPmail Secure E-Mail Gateway bara till lokala konton. Den som ville arbeta korrekt skapade en egen lokal användare för varje administratör och lade till den i gruppen admin. Det fungerar, men har de vanliga nackdelarna med lokala konton: egna lösenord för varje appliance, ingen central offboarding och ingen tillämpning av lösenordspolicyer från katalogtjänsten. Med patchversion 15.0.6 ändras detta. Admin GUI autentiserar vid behov administratörer mot en extern LDAP-server som Active Directory och mappar AD-grupper till lokala grupper på appliance-enheten.

De övriga ändringarna i versionen sammanfattas i artikeln om [SEPPmail 15.0.6 och 15.0.6.1](/blog/seppmail-releases-15-0-6-und-15-0-6-1). Här handlar det endast om den nya externa autentiseringen.

## Vad funktionen gör

Enligt Extended Release Notes lägger 15.0.6 till ett nytt avsnitt, **External Authentication**, under **User > Advanced Settings**. Därmed autentiserar Admin GUI mot en extern LDAP-server, och externa grupper (till exempel AD-säkerhetsgrupper) mappas till lokala grupper på appliance-enheten.

Externt autentiserade användare visas lokalt på appliance-enheten och fungerar som lokala användare, med en skillnad: Deras lösenord kan inte ändras på appliance-enheten eftersom det finns på den externa LDAP-servern. Lösenordshanteringen flyttas alltså helt till katalogen.

Viktigt för avgränsningen: Appliance-enheten hade redan tidigare extern autentisering, men endast för GINA-webbgränssnittet, konfigurerad per Managed Domain (avsnittet External authentication i domänkonfigurationen). Nytt i 15.0.6 är att även åtkomsten till själva administrationsgränssnittet går via LDAP.

Jag testar fortfarande om HIN Mailgateway också har fått LDAP-inloggning och kompletterar artikeln därefter. Eftersom HIN-appliance-enheterna bygger på samma SEPPmail-firmware utgår jag från det.

## Förutsättningar

Tre saker bör vara på plats före konfigurationen:

- **Firmware 15.0.7 eller senare:** Funktionen kommer med 15.0.6. Sedan den 2 september 2026 finns patchversion 15.0.7, som bland annat åtgärdar ett kringgående av MFA-kravet (SEC-100) och en Command Injection i konfigurationshanteringen (CVE-2026-84830). Appliance-enheten bör minst ha denna version; funktionsgrenen 15.1 (för närvarande hotfix 15.1.0.1 från den 29 september 2026) innehåller också funktionen.
- **En LDAP-kompatibel katalog:** Ett Active Directory, OpenLDAP eller motsvarande. Om användarna endast finns i Entra ID, som själv inte talar LDAP, utgör [Microsoft Entra Domain Services](/blog/microsoft-entra-domain-services-ldap-kerberos) länken.
- **Ett bind-konto i katalogen:** Ett dedikerat, oprivilegierat tjänstkonto med läsbehörighet, som appliance-enheten använder för LDAP-sökningen. Ingen domänadministratör.
- **En AD-grupp för gateway-administratörer:** Till exempel en säkerhetsgrupp SEPPmail-Admins, som senare mappas till den lokala gruppen admin. Medlemskap i denna grupp avgör då administrativ full åtkomst.

TLS är som standard aktiverat i anslutningsinställningarna och bör förbli det; administratörernas inloggningsuppgifter ska inte skickas okrypterat över nätverket. Appliance-enheten måste kunna nå LDAP-servern på den konfigurerade porten (vanligtvis 636 för LDAPS).

## Konfiguration under User > Advanced Settings

Konfigurationen finns i Admin GUI under **User > Advanced Settings**, i avsnittet **External Authentication**, och består av fyra block.

**1. Connection Settings:** Kryssrutan *Authenticate users to external LDAP server (e.g. Active Directory)* aktiverar funktionen. Därefter följer serveradress, port, alternativet *TLS required* samt tjänstkontots Bind DN och Bind Password.

**2. User Attributes:** Här definieras hur appliance-enheten hittar användarobjekt: LDAP Object Class (i Active Directory vanligtvis person), Search Base (den OU eller behållare där administratörskontona finns) och e-postattributet (standard: mail).

**3. Group Attributes:** På motsvarande sätt anges gruppobjekten så att appliance-enheten kan lösa upp gruppmedlemskapen.

**4. Mapping Settings:** Den avgörande delen. Under *Remote Group* väljs gruppen från LDAP-servern och under *Local Group* en eller flera lokala grupper som den mappas till. För administrativ full åtkomst är det gruppen admin; dess medlemmar är likställda med standardanvändaren admin. Den som vill differentiera mappar i stället till begränsade grupper som readonly admin eller till funktionsrelaterade grupper på appliance-enheten.

Före sparandet är det värt att använda det inbyggda **Login Test**: Med användarnamn och lösenord för ett testkonto går det att kontrollera om anslutning, sökning och autentisering fungerar innan konfigurationen aktiveras.

## Exempelkonfigurationer

Följande värden ska anpassas till den egna miljön (exempeldomän example.com). Fältnamnen motsvarar avsnittet External Authentication på appliance-enheten.

### Active Directory

| Fält | Värde |
|---|---|
| Server | dc01.example.com |
| Port | 636 |
| TLS required | aktiverat |
| Bind DN | CN=svc-seppmail,OU=ServiceAccounts,DC=example,DC=com |
| Bind Password | Tjänstkontots lösenord |
| User: LDAP Object Class | person |
| User: Search Base | OU=IT,DC=example,DC=com |
| User: E-Mail Attribute | mail |
| Group: LDAP Object Class | group |
| Group: Search Base | OU=Groups,DC=example,DC=com |
| Mapping: Remote Group | SEPPmail-Admins |
| Mapping: Local Group | admin |

Anmärkningar om Active Directory: Alla åtkomliga domänkontrollanter lämpar sig som server; i miljöer med flera platser rekommenderas en DC på samma plats eller ett alias som pekar på flera DC:er. Port 636 är LDAPS; för detta måste appliance-enheten kunna validera DC:ns certifikat. Search Base bör begränsas så att den innehåller administratörskontona, men inte hela katalogen. Attributet mail måste vara ifyllt på AD-kontona.

### OpenLDAP

| Fält | Värde |
|---|---|
| Server | ldap01.example.com |
| Port | 636 |
| TLS required | aktiverat |
| Bind DN | cn=seppmail,ou=services,dc=example,dc=com |
| Bind Password | Tjänstkontots lösenord |
| User: LDAP Object Class | inetOrgPerson |
| User: Search Base | ou=people,dc=example,dc=com |
| User: E-Mail Attribute | mail |
| Group: LDAP Object Class | groupOfNames |
| Group: Search Base | ou=groups,dc=example,dc=com |
| Mapping: Remote Group | seppmail-admins |
| Mapping: Local Group | admin |

Anmärkningar om OpenLDAP: I typiska konfigurationer ligger användare som inetOrgPerson under ou=people. För grupper är groupOfNames det tillförlitliga valet, eftersom medlemskap där representeras via attributet member med fullständigt DN. posixGroup-grupper listar däremot bara sina medlemmar som memberUid (användarnamn i stället för DN); om appliance-enheten kan lösa detta är inte dokumenterat och bör kontrolleras med Login Test innan bytet. Om servern endast kör med STARTTLS på port 389 ska motsvarande port anges i serverfältet; anslutningen bör under inga omständigheter köras okrypterad.

## Driftanvisningar

Tre punkter förtjänar uppmärksamhet innan LDAP-inloggning blir den enda vägen in till appliance-enheten:

- **Behåll lokal nödåtkomst.** Externa användares lösenord finns på LDAP-servern. Om katalogen inte kan nås (nätverksproblem, AD-underhåll eller om gatewayen just ska lösa ett problem med just detta nätverk) behövs fortfarande ett lokalt administratörskonto med säkert lagrat lösenord. Standardanvändaren admin bör därför inte avskaffas utan underhållas som dokumenterad nödåtkomst.
- **MFA förblir relevant.** 15.0.6 har även omarbetat MFA-inloggningen: Den andra faktorn läggs inte längre till lösenordet utan efterfrågas i ett eget fält. Extern autentisering ersätter inte den andra faktorn. En sårbarhet genom vilken åtkomst under vissa villkor var möjlig innan alla MFA-steg hade slutförts åtgärdas först med 15.0.7.
- **Offboarding via katalogen.** Den egentliga vinsten med anslutningen: När en administratör lämnar företaget räcker det att inaktivera AD-kontot respektive ta bort personen från den mappade gruppen. Den tidigare nödvändiga uppdateringen av lokala konton på varje appliance-enhet faller bort. De lokalt synliga, externt autentiserade användarobjekten bör ändå regelbundet jämföras med katalogen.

## Slutsats

LDAP-autentisering för Admin GUI täpper till en lucka som länge funnits i appliance-enheten: Administratörsåtkomst kan nu styras centralt i katalogen i stället för per enhet. Tillsammans med det separata MFA-fältet förbättrar 15.0.6 därmed inloggningen till administrationsgränssnittet avsevärt i en och samma version. Den som inför funktionen bör hålla gruppmappningen medvetet restriktiv och behålla den lokala nödåtkomsten.

## Ändringshistorik

- **25 oktober 2026:** Rekommenderad miniminivå höjd från 15.0.6.1 till 15.0.7, som åtgärdar ett kringgående av MFA-kravet (SEC-100) och CVE-2026-84830. Tillägg: Funktionsgrenen 15.1 (för närvarande 15.1.0.1) innehåller också funktionen.

## Källor

1.  [SEPPmail Extended Release Notes 15.0](https://downloads.seppmail.com/extrelnotes/150/ERN15.0.html): post om Admin GUI-autentisering med funktionsbeskrivning, konfigurationsplats och beteendet för externt autentiserade användare; säkerhetsfixar i 15.0.7 (SEC-100, CVE-2026-84830).

2.  [SEPPmail-dokumentation – «User > Advanced Settings»](https://docs.seppmail.com/ch/07_mi_15_usr_04_advanced-settings.html): referens för fälten i avsnittet External Authentication (Connection, User Attributes, Group Attributes, Mapping, Login Test).

3.  [SEPPmail-dokumentation – «Groups»](https://docs.seppmail.com/ch/07_mi_16_groups.html): fördefinierade grupper på appliance-enheten; medlemmar i gruppen admin har obegränsad administrativ åtkomst.

4.  [SEPPmail-dokumentation – «Revision History»](https://docs.seppmail.com/ch/20_revision-history.html): officiella release notes för 15.0.6 med posten om Admin GUI-autentisering mot externa LDAP-servrar samt följande versioner 15.0.7, 15.1.0 och 15.1.0.1.

5.  [SEPPmail 15.0.6 och 15.0.6.1: säkerhetsfixar och nya adminfunktioner](/blog/seppmail-releases-15-0-6-und-15-0-6-1): översikt över alla ändringar i de båda versionerna.
