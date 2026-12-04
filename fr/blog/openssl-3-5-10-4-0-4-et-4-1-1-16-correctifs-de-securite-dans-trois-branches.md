---
title: "OpenSSL 3.5.10, 4.0.4 et 4.1.1 : 16 correctifs de sécurité dans trois branches"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 et la version LTS 3.5.10 sont parues le 1er décembre 2026 et corrigent jusqu’à 16 CVE, principalement dans QUIC, ECH, AES-GCM-SIV et la vérification des certificats. Les exploitants et responsables de paquets devraient mettre à jour vers la nouvelle version de leur branche ; 3.6 ne figure plus parmi les versions prises en charge."
date: "2026-12-01"
kategorie: "sécurité"
timeToRead: "6 min de lecture"
themen:
  - e-mail-verschluesselung
produkte:
  - "openssl"
protokolle:
  - "releases"
  - "tls"
slug: "openssl-3-5-10-4-0-4-et-4-1-1-16-correctifs-de-securite-dans-trois-branches"
translationId: article-4025ee079d05a9ce
translationOf: openssl-4-1-1
translationSourceHash: 9e8845a9e3a363827f8994c29681976ec7c38f819af69edb1ef1242bbba478aa
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:21:41.169Z
translationReview: required
url: https://rafaelpfister.ch/fr/blog/openssl-3-5-10-4-0-4-et-4-1-1-16-correctifs-de-securite-dans-trois-branches
---

# OpenSSL 3.5.10, 4.0.4 et 4.1.1 : 16 correctifs de sécurité dans trois branches

Le projet OpenSSL a publié les versions 4.1.1, 4.0.4 et 3.5.10 le 1er décembre 2026. Il s’agit exclusivement de versions correctives : 4.1.1 et 4.0.4 corrigent chacune 16 CVE, tandis que 3.5.10 en corrige 13. Trois vulnérabilités dans 4.1.1 et 4.0.4 concernent Encrypted Client Hello (ECH) et l’encodage ASN.1, les autres concernent QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS et la vérification des CRL. Le projet classe la vulnérabilité corrigée la plus grave comme « Moderate » dans 4.1.1 et 4.0.4, et comme « Low » dans 3.5.10. 4.1.1 corrige en outre deux problèmes DTLS 1.3 connus de 4.1.0. Ces versions s’adressent à tous ceux qui compilent eux-mêmes OpenSSL ou le fournissent avec des applications, ainsi qu’aux exploitants de systèmes et d’appliances dont les fabricants intègrent OpenSSL ; pour les passerelles de messagerie telles que SEPPmail, les nouvelles versions n’apparaissent qu’avec une mise à jour du firmware du fabricant (voir par exemple [SEPPmail 15.0.7, 15.1.0 et 15.1.0.1](/blog/seppmail-releases-15-1-0-1), où OpenSSL 3.5.8 a été introduit).

## Les versions en bref

| Version | Date | Type | Points clés |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Version corrective (LTS) | 13 CVE, gravité maximale « Low », prise en charge jusqu’au 08.04.2030 |
| 4.0.4 | 01.12.2026 | Version corrective | 16 CVE, dont ECH et ASN.1, gravité maximale « Moderate », prise en charge jusqu’au 14.05.2027 |
| 4.1.1 | 01.12.2026 | Version corrective | comme 4.0.4, avec en plus deux correctifs DTLS 1.3 (problèmes connus de 4.1.0), prise en charge jusqu’au 23.11.2027 |

## Correctifs de sécurité annoncés à l’avance

OpenSSL avait déjà publié douze vulnérabilités avant la version finale dans trois avis (les 10, 17 et 24 novembre 2026) et annoncé que les versions contenant les correctifs suivraient le 1er décembre 2026. Jusque-là, les correctifs n’étaient disponibles que dans le dépôt Git. Les douze sont classées « Low » et concernent à chaque fois les branches 4.1, 4.0 et 3.5. Selon les avis, le code concerné se situe dans tous les cas en dehors de la limite du module FIPS ; les modules FIPS ne sont pas affectés.

**QUIC :**

- **CVE-2026-88822 :** La détection automatique de l’adresse du pair utilise des octets de pile non initialisés. Cela entraîne une adresse invalide, des connexions perturbées et une possible divulgation de données de pile à des observateurs sur le réseau.
- **CVE-2026-95691 :** Un serveur malveillant peut provoquer une lecture use-after-free dans le client QUIC via des trames `CRYPTO` renvoyées (déni de service ou fuite de quelques octets de données du tas).
- **CVE-2026-124709 :** Un serveur QUIC qui rejette des flux ouverts par le pair conserve leur état jusqu’à la fin de la connexion lorsque le pair les réinitialise. Un client peut ainsi faire croître sans limite la mémoire du serveur ; la configuration par défaut atteint ce chemin. CISA évalue la vulnérabilité dans l’entrée CVE à CVSS 3.1 7.5, exploitation « none ».
- **CVE-2026-84785 :** De nombreux fragments de flux reçus dans le désordre peuvent épuiser la mémoire d’un serveur. Seules les applications qui acceptent les flux entrants sont concernées ; la politique par défaut les rejette. Évaluation CISA dans l’entrée CVE : CVSS 3.1 6.5, exploitation « none ».
- **CVE-2026-107494 :** Une file d’attente illimitée de trames `RETIRE_CONNECTION_ID` permet à un pair malveillant de provoquer une condition de mémoire insuffisante.

**Cryptographie et certificats :**

- **CVE-2026-88823 :** AES-GCM-SIV traite une mise à jour AAD de longueur nulle comme une réinitialisation de toutes les Additional Authenticated Data fournies jusqu’alors. Ces données ne sont alors plus protégées et peuvent être falsifiées.
- **CVE-2026-95692 :** AES-GCM-SIV lit hors du tampon lorsqu’un IV est trop court et tronque un IV trop long au lieu de le rejeter. Cela affaiblit la liaison entre l’IV et le tag.
- **CVE-2026-107496 :** `CMS_encrypt()` entre dans une boucle infinie lorsqu’un certificat EC manipulé indique un ordre de groupe égal à 1. À partir de 4.0, seules les compilations avec `enable-ec_explicit_curves` sont concernées. La vulnérabilité affecte aussi 3.0, 1.1.1 et 1.0.2 ; les correctifs correspondants (3.0.24, 1.1.1zk, 1.0.2zt) ne sont fournis qu’aux clients disposant de Premium Support.
- **CVE-2026-121482 :** Les applications qui vérifient des CMS ou PKCS#7 SignedData avec le contrôle CRL activé peuvent être poussées à une forte charge CPU par un message préparé. Pour les passerelles qui valident des signatures S/MIME avec contrôle CRL, cette vulnérabilité est la plus pertinente du lot.
- **CVE-2026-107493 :** Use-after-free dans `PEM_X509_INFO_read_bio_ex()` lorsqu’une application fournit une pile existante et continue de l’utiliser après une opération de lecture échouée. Les propres appelants d’OpenSSL ne sont pas concernés.

**TLS et DANE :**

- **CVE-2026-35190 :** Les serveurs qui définissent `SSL_CTX_set_cert_flags()` avec `SSL_CERT_FLAG_SUITEB_128_LOS` et laissent TLS 1.3 activé lisent au-delà d’un tableau statique lors du traitement du partage de clé. Les données ne sont pas envoyées au client ; dans les compilations renforcées, le processus peut planter. Les configurations standard n’atteignent pas ce code.
- **CVE-2026-84786 :** Les clients TLS qui combinent DANE avec une PKI classique peuvent planter en raison d’un déréférencement NULL. Selon l’avis, les clients DANE pour SMTP ne sont pas concernés.

## Vulnérabilités publiées avec la version

Les notes de version sur GitHub mentionnent quatre CVE pour lesquelles, au 1er décembre 2026, il n’existe ni entrée sur la page des avis d’OpenSSL ni entrée CVE publiée. Une classification par CVE fait donc encore défaut ; seule la gravité maximale de chaque version est connue.

- **CVE-2026-120665 :** Contournement de la vérification du nom du serveur avec ECH après un `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780 :** Croissance illimitée du tampon de transcription ECH par des messages `ClientHello` répétés (4.1.1, 4.0.4).
- **CVE-2026-120667 :** Dépassement de tampon du tas lors du réencodage d’éléments ASN.1 mis en cache au-delà de `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666 :** AES-SIV ignore les Additional Authenticated Data fournies après le texte en clair (4.1.1, 4.0.4, 3.5.10).

Comme 3.5.10 contient également CVE-2026-120666 et que sa gravité maximale est « Low », la classification « Moderate » de 4.1.1 et 4.0.4 provient de l’une des trois vulnérabilités qui ne concernent que les branches 4.x. Les sources ne permettent pas encore de déterminer laquelle (état au 1er décembre 2026).

## Correctifs DTLS dans 4.1.1

4.1.1 corrige deux erreurs dans DTLS 1.3 qui étaient répertoriées comme problèmes connus pour 4.1.0 : le traitement des messages `KeyUpdate` entrants tant que des messages propres tels que `KeyUpdate`, `NewSessionTicket` ou `CertificateRequest` sont encore en attente (issue #32878), ainsi que le cas où un `ACK` arrive pour le premier flight envoyé avant le premier flight du pair (issue #33242). 4.0.4 et 3.5.10 ne contiennent pas ces modifications.

## Statut de prise en charge des branches

Selon la stratégie de publication d’OpenSSL (état au 1er décembre 2026), trois branches sont prises en charge : 3.5 comme LTS jusqu’au 8 avril 2030, 4.0 jusqu’au 14 mai 2027 et 4.1 jusqu’au 23 novembre 2027. 3.0, 1.1.1 et 1.0.2 ne reçoivent plus de correctifs de sécurité que via l’Extended Support payant. La version 3.6 ne figure ni sur la page de stratégie de publication ni dans le tableau des téléchargements parmi les versions prises en charge, et les avis de novembre 2026 indiquent que 3.6 n’a pas été analysée. La dernière version de cette branche était 3.6.5, publiée le 29 septembre 2026. Les sources consultées ne mentionnent pas de date explicite de fin de vie pour 3.6.

## Problèmes connus

Les deux problèmes connus de 4.1.0 concernant DTLS 1.3 (#32878 et #33242) sont corrigés avec 4.1.1. Les notes de version des trois versions ne mentionnent aucun problème connu ouvert (état au 1er décembre 2026).

## Procédure recommandée

Mettez à jour au sein de votre branche : 3.5.x vers 3.5.10, 4.0.x vers 4.0.4 et 4.1.0 vers 4.1.1. Pour les systèmes exploités à long terme, 3.5 est le choix évident en tant que seule branche LTS. Les systèmes utilisant OpenSSL 3.6 doivent être migrés vers une branche prise en charge, car 3.6 ne reçoit aucun de ces correctifs. Donnez la priorité aux services qui proposent QUIC en tant que serveur, utilisent ECH ou vérifient des signatures CMS et S/MIME avec contrôle CRL. Pour les appliances et les paquets de distribution, le correctif arrive via la mise à jour du fabricant ou de la distribution concernée ; vérifiez quelle version d’OpenSSL contient le prochain firmware ou paquet.

## Sources

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): notes de version avec 16 CVE, une gravité maximale « Moderate » et les correctifs DTLS 1.3.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): notes de version et date pour 4.0.4 et 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): avis des 10, 17 et 24 novembre 2026 avec impact, versions concernées et statut FIPS.

4.  [OpenSSL Security Advisory du 10 novembre 2026](https://openssl-library.org/news/secadv/20261110.txt): cinq vulnérabilités, annonce des versions pour le 1er décembre 2026, branches non analysées.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): croissance de mémoire QUIC pour les flux rejetés, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): réassemblage de fragments QUIC, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): délais de prise en charge pour 3.5 (LTS), 4.0 et 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): branches prises en charge et indication que les versions non répertoriées ne bénéficient plus d’aucune prise en charge.

9.  [SEPPmail 15.0.7, 15.1.0 et 15.1.0.1](/blog/seppmail-releases-15-1-0-1): exemple d’une appliance qui fournit OpenSSL 3.5 avec la mise à jour du firmware.

10.  [Tester SMTP sous Linux](/blog/smtp-verbindung-testen-linux): tests TLS vers des serveurs de messagerie avec les outils OpenSSL.
