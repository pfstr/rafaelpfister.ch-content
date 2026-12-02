---
title: "Zimbra Collaboration 10.1.22 : correctifs pour cinq vulnérabilités NGINX dans le proxy"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22 du 2 décembre 2026 corrige cinq vulnérabilités dans le composant NGINX fourni avec le proxy Zimbra, dont trois avec un score CVSS 4.0 de 9.2. Seul le paquet proxy est mis à jour ; les opérateurs utilisant le rôle proxy devraient l’installer rapidement."
date: "2026-12-02"
kategorie: "Zimbra"
timeToRead: "5 min de lecture"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "tls"
slug: "zimbra-collaboration-10-1-22-correctifs-pour-cinq-vulnerabilites-nginx-dans-le-proxy"
translationId: article-482f34aa133a431f
translationOf: zimbra-releases-10-1-22
url: https://rafaelpfister.ch/fr/blog/zimbra-collaboration-10-1-22-correctifs-pour-cinq-vulnerabilites-nginx-dans-le-proxy
translationSourceHash: 0d9025142eadd568636c8807d78b1ba5d5df9b948d30e5fe1a1e165cd91a01c2
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T09:26:23.442Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.22 : correctifs pour cinq vulnérabilités NGINX dans le proxy

Le 2 décembre 2026, Zimbra a publié la version corrective 10.1.22 de Zimbra Collaboration (Daffodil). Il s’agit d’une version exclusivement axée sur la sécurité : Zimbra a rétroporté dans le composant NGINX fourni avec le proxy Zimbra les correctifs upstream applicables à cinq vulnérabilités NGINX, que l’éditeur regroupe sous l’appellation « NGINX2Root vulnerabilities ». F5, en tant que CNA, attribue un CVSS 4.0 de 9.2 à trois de ces failles, de 8.7 à une autre et de 8.3 à la dernière. Les notes de version ne mentionnent ni nouvelles fonctionnalités, ni autres corrections de bugs, ni problèmes connus. Cette version s’adresse à tous les opérateurs de Zimbra 10.1 dont les serveurs disposent du rôle proxy. Zimbra a récemment fait parler de lui à ce sujet avec la faille SNMP exploitée ; voir [CVE-2026-73570 : Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Aperçu des versions

| Version | Date | Type | Points clés |
|---|---|---|---|
| 10.1.22 | 02.12.2026 | Version corrective | Correctifs NGINX dans le proxy : CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Correctifs de sécurité dans la version 10.1.22

Les notes de version répertorient les cinq identifiants CVE, mais la colonne de la valeur CVSS reste vide. Les informations suivantes proviennent des entrées CVE publiées par F5 en tant que CNA pour NGINX. Les versions affectées qui y sont indiquées concernent NGINX Open Source et NGINX Plus, et non Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1) :** Integer Underflow et écriture hors limites (CWE-191, CWE-787) dans le module `ngx_http_v2_module`. Dans les configurations avec HTTP/2, la fenêtre de contrôle de flux peut dépasser la valeur autorisée. Il en résulte un Heap Buffer Overflow, généralement avec le plantage du processus worker ; l’exécution de code est possible si ASLR est désactivé ou contourné. Publiée le 18 novembre 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1) :** Use-after-free (CWE-416) dans le module `ngx_http_v2_module`. Sont concernées les configurations qui utilisent HTTP/2 côté clients et transmettent les requêtes à un backend. Une requête spécialement conçue peut déclencher l’erreur dans un worker à court de `worker_connections`. Les conséquences sont un déni de service et, si ASLR est désactivé ou contourné, une éventuelle exécution de code. Publiée le 18 novembre 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1) :** Use-after-free (CWE-416) dans le module `ngx_mail_proxy_module`. Un attaquant distant non authentifié peut faire planter un worker ou corrompre sa mémoire ; l’exécution de code est possible si ASLR est désactivé ou contourné. L’entrée CVE indique comme solution de contournement de limiter les écouteurs aux réseaux de confiance. Publiée le 18 novembre 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5) :** Boucle infinie (CWE-835) dans le module `ngx_http_core_module`. Si le paramètre `ssl` est défini sur une directive `listen` dans le bloc `http` et que TLSv1.3 est activé, une connexion TLS spécialement conçue peut déclencher une boucle infinie dans le worker lors de la lecture du corps de la requête. Le worker n’accepte alors plus de connexions. Il s’agit d’un déni de service sans authentification. Publiée le 18 novembre 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5) :** Utilisation d’une ressource non initialisée (CWE-908) dans le module `ngx_http_ssl_module`. Si `ssl_session_cache shared:name:size` est utilisé sans fichier `ssl_session_ticket_key` dédié, un attaquant non authentifié peut falsifier des sessions SSL client et ainsi, dans certaines circonstances, contourner la vérification des certificats client. Selon l’entrée CVE, les systèmes utilisant `ssl_session_tickets off` ne sont pas concernés. Publiée le 14 octobre 2026.

L’évaluation CISA-ADP dans les cinq entrées CVE indique « Exploitation: none » ; aucune de ces failles n’est signalée comme figurant dans le catalogue CISA KEV (état au 2 décembre 2026). Les entrées CVE relatives à CVE-2026-123007 et CVE-2026-123633 renvoient toutefois à des travaux de recherche publiés sur l’exécution de code à distance, notamment par Wiz, Rapid7 et Xint.io. Les notes de version n’indiquent pas lesquelles des conditions de configuration mentionnées (HTTP/2, proxy de messagerie, TLSv1.3, cache de session) s’appliquent à un proxy Zimbra dans sa configuration standard.

## Paquets modifiés

Selon les notes de version, la version 10.1.22 contient exclusivement des paquets pour le proxy :

| Paquet | Version |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

La version NGINX dans le nom du paquet reste 1.24.0 ; les correctifs ont été rétroportés et la modification n’apparaît que dans l’identifiant de build. Les scanners de vulnérabilités qui évaluent uniquement le numéro de version NGINX peuvent donc continuer à signaler les failles même après la mise à jour. Dans ce cas, vérifiez la version du paquet `zimbra-nginx` installé.

## Installation du correctif

Les notes de version renvoient au guide d’installation des correctifs pour 10.1. Pour les systèmes comptant plusieurs serveurs, il indique l’ordre LDAP, LDS, MTA, proxy, puis mailbox en dernier. Les correctifs sont cumulatifs, il n’existe pas de retour arrière automatique et il n’est pas possible de revenir à la version précédente après la mise à jour. L’éditeur recommande donc, avant chaque correctif, une sauvegarde complète ainsi qu’une sauvegarde des configurations tierces telles que SAML, car le correctif les écrase.

Sur le serveur proxy sous RHEL, les étapes indiquées dans le guide sont les suivantes (en tant que `root`) :

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

Sous Ubuntu, `apt-get update` remplace les deux commandes `yum` de mise à jour des métadonnées, et le paquet est installé avec `apt-get install zimbra-proxy-patch` ; les redémarrages du proxy et de Memcached sont identiques. Si SNMP est installé sur le serveur proxy, le guide mentionne également le paquet `zimbra-snmp-components`. Pour Ubuntu, le guide précise que la clé GPG des paquets Zimbra a expiré et qu’une nouvelle clé doit être obtenue avant la mise à jour ; il contient la commande correspondante.

## État du support des autres branches

La page Zimbra Releases indique pour la version 10.0 la fin du General Support au 30 juin 2025 (dernier correctif : 10.0.18) et pour la version 9.0 la fin de la Technical Guidance au 30 juin 2025 (dernier correctif : 46). La page ne donne pas de date de fin pour la branche 10.1 (état au 2 décembre 2026). Aucun correctif incluant les corrections NGINX n’est répertorié sur cette page pour les branches plus anciennes.

## Procédure recommandée

La version cible est 10.1.22. Comme cette version ne modifie que les paquets proxy, la mise à jour concerne les serveurs ayant le rôle proxy ; pour les installations qui ne sont pas encore en 10.1.21, le correctif cumulatif comprend également les corrections des versions intermédiaires, lesquelles doivent alors être installées sur tous les rôles dans l’ordre indiqué. Créez auparavant une sauvegarde complète, sauvegardez les configurations SAML et autres configurations tierces, puis redémarrez le proxy et Memcached après l’installation. Jusqu’à l’installation de la mise à jour, les entrées CVE indiquent comme solutions de contournement de limiter les écouteurs du proxy de messagerie aux réseaux de confiance (CVE-2026-113425) et, pour CVE-2026-97629, soit de définir `ssl_session_tickets off`, soit de charger les clés de ticket depuis un fichier au moyen de `ssl_session_ticket_key`. Les sources ne décrivent pas si, ni comment, ces paramètres peuvent être définis durablement dans la configuration du proxy générée par Zimbra. Aucun correctif incluant ces corrections n’est répertorié pour 10.0 et 9.0 ; selon la page Releases, ces deux branches ont atteint leur fin de support.

## Sources

1.  [Zimbra Wiki : Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22) : notes de version avec la date, les cinq identifiants CVE et la liste des paquets.

2.  [Zimbra Wiki : Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases) : aperçu des versions avec l’état actuel des correctifs et la fin de support de 10.0 et 9.0.

3.  [Zimbra Wiki : Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation) : étapes d’installation, ordre dans les environnements multi-serveurs, informations sur la sauvegarde et la clé GPG.

4.  [Zimbra Wiki : Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories) : aperçu des correctifs de sécurité ; les entrées relatives à 10.1.22 étaient encore absentes le 2 décembre 2026.

5.  [CVE.org : CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) : Integer Underflow dans ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org : CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633) : Use-after-free dans ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org : CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425) : Use-after-free dans ngx_mail_proxy_module, CVSS 4.0 9.2, solution de contournement via des réseaux de confiance.

8.  [CVE.org : CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899) : boucle infinie avec TLSv1.3 dans ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org : CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629) : sessions SSL falsifiées dans ngx_http_ssl_module, CVSS 4.0 8.3, avec solutions de contournement.

10.  [CVE-2026-73570 : Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570) : précédent article sur Zimbra concernant la faille SNMP exploitée, corrigée dans la version 10.1.20.
