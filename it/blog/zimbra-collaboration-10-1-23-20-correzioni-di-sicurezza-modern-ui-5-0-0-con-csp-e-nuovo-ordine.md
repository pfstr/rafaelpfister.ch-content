---
title: "Zimbra Collaboration 10.1.23: 20 correzioni di sicurezza, Modern UI 5.0.0 con CSP e nuovo ordine di installazione"
navTitle: "Zimbra Collaboration 10.1.23"
description: "Zimbra Collaboration 10.1.23 del 17 dicembre 2026 risolve 20 problemi di sicurezza, tra cui due vulnerabilità RCE autenticate, una Command Injection e Java4Shell nell'OpenJDK incluso. Modern UI 5.0.0 viene installata separatamente; gli Zimlet personalizzati devono essere adattati prima e CSP deve essere disattivata durante l'aggiornamento."
date: "2026-12-17"
kategorie: "Zimbra"
timeToRead: "8 min di lettura"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "haertung"
slug: "zimbra-collaboration-10-1-23-20-correzioni-di-sicurezza-modern-ui-5-0-0-con-csp-e-nuovo-ordine"
translationId: article-c41cdb6af7612824
translationOf: zimbra-releases-10-1-23
url: https://rafaelpfister.ch/it/blog/zimbra-collaboration-10-1-23-20-correzioni-di-sicurezza-modern-ui-5-0-0-con-csp-e-nuovo-ordine
translationSourceHash: a467b12f46acfe961aa0cf13a5fbae555a4c895c2eb0f4a8303162c8616976d5
translationModel: gpt-5.6-terra
translatedAt: 2026-12-17T09:39:14.954Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.23: 20 correzioni di sicurezza, Modern UI 5.0.0 con CSP e nuovo ordine di installazione

Il 17 dicembre 2026 Zimbra ha pubblicato la patch release 10.1.23 di Zimbra Collaboration. Le note di rilascio elencano 20 correzioni di sicurezza, tra cui due vulnerabilità di esecuzione di codice remoto autenticata, una Command Injection, un'escalation dei privilegi tramite `sudo`, un aggiramento dell'autorizzazione nella delega delle caselle di posta e numerose vulnerabilità XSS nel Classic Web Client. L'OpenJDK incluso viene aggiornato alla versione 17.0.21.1, risolvendo così Java4Shell (CVE-2026-114938). Si aggiungono Modern UI 5.0.0 con Content Security Policy (CSP), MFA per Exchange ActiveSync e circa 20 correzioni di bug. Il rilascio modifica l'installazione: i pacchetti Modern UI vengono installati separatamente da `zimbra-patch`, mentre gli Zimlet Modern personalizzati devono essere adattati prima. È destinato a tutti gli operatori di Zimbra 10.1. Lo stato precedente, con le correzioni NGINX nel proxy, è descritto nell'articolo su [Zimbra Collaboration 10.1.22](/blog/zimbra-releases-10-1-22).

## Le versioni in sintesi

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 10.1.23 | 17.12.2026 | Patch release | 20 correzioni di sicurezza (tra cui RCE, Command Injection, XSS, OpenJDK 17.0.21.1 contro CVE-2026-114938), Modern UI 5.0.0 con CSP, MFA per ActiveSync, installazione separata dei pacchetti Modern UI |

## Correzioni di sicurezza in 10.1.23

La tabella delle correzioni di sicurezza nelle note di rilascio contiene solo una descrizione per voce, senza identificativo CVE, punteggio CVSS o classificazione; fanno eccezione le due voci OpenJDK. Al 17 dicembre 2026, la pagina Zimbra Security Advisories non conteneva ancora voci relative alla 10.1.23. Nessuna delle correzioni è indicata nelle note di rilascio come sfruttata attivamente.

Correzioni sul server:

- **Esecuzione di codice remoto autenticata (due vulnerabilità):** nell'API Admin SOAP, l'attributo `zimbraMtaMyNetworks` viene ora validato rigorosamente; durante la generazione della configurazione, l'attributo `zimbraSpamSubjectTag` viene sottoposto correttamente a escaping. Entrambe le vulnerabilità richiedono l'autenticazione.
- **Command Injection in `zmauditswatch`:** la vulnerabilità consentiva l'esecuzione di comandi di sistema non autorizzati quando `zimbra_additional_logging` è attivato.
- **Escalation locale dei privilegi:** i permessi `sudo` per lo strumento `zmunbound` sono stati limitati.
- **Aggiramento dell'autorizzazione nella delega delle caselle di posta:** Zimbra ha rimosso i vecchi handler SOAP `GrantPermissionRequest` e `RevokePermissionRequest`. Verificate se script o integrazioni personalizzati utilizzano ancora queste richieste.
- **Invio tramite account virtuali esterni:** gli account virtuali esterni potevano inviare messaggi tramite richieste SOAP modificate e salvarli nella cartella «Inviati» di utenti interni. Il server verifica ora se l'account corrisponde all'utente autenticato e se l'account esterno è autorizzato a inviare (ZBUG-5175).

Correzioni nel Web Client:

- **XSS riflesso nella pagina di accesso** tramite il parametro GET `zrememberme`.
- **XSS persistente tramite e-mail HTML predisposte** nella Classic Web App, che eseguivano codice script quando visualizzate; le note di rilascio classificano questa vulnerabilità come critica.
- **Ulteriori vulnerabilità XSS nel Classic Web Client:** indirizzi dell'organizzatore predisposti nel calendario (durante la proposta di un nuovo orario di riunione), indirizzi dei partecipanti delle risorse di calendario, nomi visualizzati dei mittenti, il selettore Attach Mail, la vista di stampa HTML delle conversazioni (oggetto) e delle cartelle condivise (metadati), anteprime dei documenti (metadati del creatore da archivi importati), immagini dei contatti nelle rubriche condivise e allegati XML.

Correzioni nei componenti inclusi:

- **zimbra-php** è aggiornato alla versione 8.3.37; le note di rilascio menzionano «multiple security vulnerabilities», ma non indicano identificativi CVE.
- **OpenJDK 17.0.21.1** risolve CVE-2026-114938 (Java4Shell). Oracle valuta la vulnerabilità come CNA con CVSS 3.1 8.1 (Heap-based Buffer Overflow, CWE-122, elevata complessità di attacco, senza autenticazione via rete). La valutazione CISA-ADP nella voce CVE riporta «Exploitation: none». L'articolo [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938) descrive il contesto e le condizioni.
- **Truststore OpenJDK:** Zimbra ha rimosso i certificati CA interessati dal truststore per risolvere CVE-2026-91403. Oracle valuta questa vulnerabilità nel componente JSSE con CVSS 3.1 9.1 (senza autenticazione via rete, impatto su riservatezza e integrità); CISA-ADP la associa a CWE-327 e riporta «Exploitation: none». Le note di rilascio non indicano quali certificati CA siano stati rimossi.

Nessuna delle due voci CVE risulta presente nel catalogo CISA KEV (stato al 17 dicembre 2026).

## Modern UI 5.0.0 e Content Security Policy

La Modern Web App passa dalla versione 4.x a Modern UI 5.0.0, basata su Node.js 24 LTS e npm 11 e con supporto CSP nativo. La policy viene gestita tramite l'attributo `zimbraReverseProxyModernCSPPolicy`, la modalità tramite `zimbraReverseProxyModernCSP`. Quando si utilizzano gli Zimlet CloudSuite (Google Drive, Dropbox, Slack), le rispettive origini devono essere incluse nella policy.

Gli Zimlet Modern personalizzati creati per la 10.1.22 o versioni precedenti devono essere ricompilati con Node.js 24, npm 11 e `@zimbra/zimlet-cli` 20.0.0 prima dell'installazione dei pacchetti Modern UI e adattati alla CSP più restrittiva. Secondo la guida di installazione, gli Zimlet per la Classic Web App non sono interessati.

Secondo la guida di installazione, CSP è attiva per impostazione predefinita negli ambienti multi-server. Prima dell'aggiornamento, impostate CSP sul primo server LDAP su `off`, verificate il valore e riavviate il proxy su ogni server proxy (come utente `zimbra`):

```bash
zmprov -l mcf zimbraReverseProxyModernCSP off
zmprov -l gcf zimbraReverseProxyModernCSP
zmproxyctl restart
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `-l` | `zmprov` scrive o legge direttamente in LDAP anziché tramite SOAP |
| `mcf` | modifyConfig: imposta un attributo di configurazione globale |
| `gcf` | getConfig: mostra il valore corrente di un attributo globale |
| `off`, `report-only`, `enforce` | CSP disattivata, solo di segnalazione o applicata |

</details>

Solo dopo aver aggiornato tutti i server e migrato tutti gli Zimlet, impostate il valore su `report-only` e controllate la console del browser per eventuali violazioni CSP; se non vi sono violazioni, procedete con `enforce`. Dopo ogni modifica è necessario `zmproxyctl restart` su ogni server proxy. Le impostazioni CSP a livello di dominio possono sovrascrivere l'impostazione globale.

## Ulteriori novità

- **Autenticazione:** MFA per Exchange ActiveSync nei domini con accesso Okta (password più TOTP), MFA per EAS basata su IdP (`custom:idp-ropc`), un interruttore per Trusted Devices nella Admin Console e OAuth2 nativo per l'app Zimbra Native. Per EAS-MFA è inoltre necessario il pacchetto `zimbra-extension-thirdparty-mfa` su tutti i server Mailbox. L'installazione non attiva la funzione. Un dominio può essere impostato su `custom:idp-ropc` solo quando tutti i server Mailbox sono alla versione 10.1.23 e l'estensione è installata. Le note di rilascio avvertono che una deviazione dall'ordine indicato nell'Admin Guide può causare ripetuti errori di accesso, blocchi da parte della Rejection Cache o account Okta bloccati.
- **Modern Web App:** 27 ulteriori lingue africane, un'impostazione per la scala del calendario, icone Lucide, ricerca per mittente e oggetto, nuove scorciatoie da tastiera, completamento automatico tramite lo Zimlet `zimbra-zimlet-autocomplete` e controllo ortografico basato su dizionario, che può essere imposto prima dell'invio tramite `zimbraPrefSpellCheckBeforeSend`.

## Correzioni di bug

Tra gli errori risolti, questi sono particolarmente rilevanti per l'esercizio:

- ZBUG-5493: NullPointerException durante il parsing MIME, che causava errori nella consegna LMTP.
- ZBUG-5676: `zmrabbitmqctl` poteva impedire i riavvii.
- ZBUG-5664: le password lunghe con `]]` venivano rifiutate erroneamente.
- ZBUG-5079: OutOfMemoryError durante l'esportazione REST; ZBUG-4969: le importazioni non riuscivano in modalità manutenzione.
- ZBUG-5723 e ZBUG-5655: «Send as Attachment» in ZCO 1952 e formattazione della firma danneggiata in Outlook (ZCO, nuova build 1953).
- ZBUG-5267, ZBUG-4722, ZBUG-2512: errori EWS con caselle di posta altrui nel campo mittente, durante la sincronizzazione con Apple Mail e con più account EWS.
- ZBUG-5440: gli allegati in Boxer tramite ActiveSync non venivano caricati completamente.
- ZBUG-5487: la ricerca nella Modern Web App era limitata a 100 risultati.

## Installazione della patch

La guida di installazione per la 10.1.23 indica, per gli ambienti multi-server, l'ordine LDAP, LDS, MTA, Proxy e infine Mailbox. Le patch sono cumulative, non esiste un rollback automatico e dopo l'aggiornamento non è possibile tornare alla release precedente. Create prima un backup completo e salvate le configurazioni di terze parti, come SAML, poiché la patch le sovrascrive.

Sui server Mailbox, la guida distingue due casi. Senza Zimlet Modern personalizzati è possibile un aggiornamento di sistema (`yum update` o `apt upgrade`), che aggiorna anche i pacchetti Modern UI. Con Zimlet Modern personalizzati, i pacchetti vengono installati singolarmente e quelli Modern UI solo dopo l'adattamento degli Zimlet; sotto RHEL, secondo la guida, i passaggi sono i seguenti (come `root`, riavvio come `zimbra`):

```bash
yum clean metadata
yum check-update
yum install zimbra-patch
yum install zimbra-modern-ui zimbra-modern-zimlets zimbra-zimlet-document-editor
su - zimbra
zmmailboxdctl restart
```

Su Ubuntu, `apt-get update` sostituisce i due comandi `yum` per l'aggiornamento dei metadati; i pacchetti vengono installati con `apt-get install`. Per gli altri ruoli, la guida indica i pacchetti `zimbra-ldap-patch`, `zimbra-lds-patch`, `zimbra-mta-patch` e `zimbra-proxy-patch`, con i rispettivi riavvii. A partire dalla patch 10.1.24, prevista secondo le note di rilascio per febbraio 2027, `zimbra-patch` installerà nuovamente anche i pacchetti Modern UI.

## Problemi noti

- **Chiave GPG scaduta su Ubuntu (aperto):** la guida di installazione della 10.1.23 continua a segnalare che la chiave GPG dei pacchetti Zimbra per Ubuntu è scaduta e che prima dell'aggiornamento deve essere ottenuta una nuova chiave; la guida contiene il relativo comando.
- **Versione NGINX negli scanner di vulnerabilità (invariato):** il pacchetto `zimbra-nginx` nella 10.1.23 è alla build 1.24.0-1zimbra8.8b10, mentre la versione NGINX nel nome del pacchetto resta 1.24.0. Gli scanner che valutano solo il numero di versione possono quindi continuare a segnalare le vulnerabilità NGINX risolte nella 10.1.22. Le note di rilascio non indicano cosa sia cambiato rispetto alla build 8.8b9.
- Le note di rilascio della 10.1.23 non elencano problemi noti specifici.

## Stato del supporto degli altri branch

Nella pagina Zimbra Releases, per la 10.0 è indicata la fine del General Support il 30 giugno 2025 e per la 9.0 la fine della Technical Guidance il 30 giugno 2025. La pagina non indica una data di fine per il branch 10.1 (stato al 17 dicembre 2026).

## Procedura consigliata

Aggiornate tutti i server Zimbra 10.1 alla 10.1.23. Verificate prima se sono in uso Zimlet Modern personalizzati e, se necessario, ricompilateli con Node.js 24, npm 11 e `@zimbra/zimlet-cli` 20.0.0. Create un backup completo, salvate le configurazioni SAML e altre configurazioni esterne, impostate CSP su `off` e applicate la patch nell'ordine LDAP, LDS, MTA, Proxy, Mailbox. Installate i pacchetti Modern UI solo dopo aver adattato gli Zimlet e attivate successivamente CSP tramite `report-only` e `enforce`. Attivate EAS-MFA solo dopo che tutti i server Mailbox sono stati aggiornati e l'estensione è installata. Per la 10.0 e la 9.0, la pagina Releases non elenca alcuna patch con queste correzioni; entrambi i branch hanno raggiunto la fine del supporto.

## Fonti

1.  [Zimbra Wiki: Zimbra Releases/10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23): note di rilascio con data, novità, correzioni di sicurezza, correzioni di bug e elenco dei pacchetti.

2.  [Zimbra Wiki: Patch Installation 10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation): passaggi di installazione, ordine, comandi CSP, pacchetti Modern UI, chiave GPG ed estensione EAS-MFA.

3.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): panoramica delle versioni con stato delle patch attuali e fine del supporto per 10.0 e 9.0.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): panoramica delle correzioni di sicurezza; al 17 dicembre 2026 mancavano ancora voci per la 10.1.23.

5.  [CVE.org: CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938): Java4Shell, Heap-based Buffer Overflow in OpenJDK, CVSS 3.1 8.1 (Oracle).

6.  [CVE.org: CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403): vulnerabilità nel componente JSSE di Java SE, CVSS 3.1 9.1 (Oracle).

7.  [Zimbra Collaboration 10.1.22: correzioni per cinque vulnerabilità NGINX nel proxy](/blog/zimbra-releases-10-1-22): articolo sulla release precedente con le correzioni NGINX e i punti aperti.

8.  [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938): contesto della vulnerabilità OpenJDK, configurazioni interessate e workaround.
