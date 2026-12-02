---
title: "Zimbra Collaboration 10.1.22 : correctifs pour cinq vulnérabilités NGINX dans le proxy"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22 du 2 décembre 2026 corrige cinq vulnérabilités dans le composant NGINX fourni avec le proxy Zimbra, dont trois avec un score CVSS 4.0 de 9.2. Seul le paquet proxy est mis à jour ; les exploitants utilisant le rôle proxy devraient l’installer rapidement."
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
translationSourceHash: 68d17e36320f2a658bcc34c4e7d4039b1b22bc84477c674fa5647c7db94c787b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T10:33:38.824Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/zimbra-collaboration-10-1-22-correctifs-pour-cinq-vulnerabilites-nginx-dans-le-proxy
---

# Zimbra Collaboration 10.1.22 : correctifs pour cinq vulnérabilités NGINX dans le proxy

Le 2 décembre 2026, Zimbra a publié la version corrective 10.1.22 de Zimbra Collaboration (Daffodil). Il s’agit d’une version exclusivement consacrée à la sécurité : Zimbra a rétroporté dans le composant NGINX fourni avec le proxy Zimbra les correctifs upstream applicables à cinq vulnérabilités NGINX, que l’éditeur regroupe sous l’appellation « NGINX2Root vulnerabilities ». F5, en tant que CNA, attribue à trois de ces failles un score CVSS 4.0 de 9.2, à une autre 8.7 et à la dernière 8.3. Les notes de version ne mentionnent ni nouvelles fonctionnalités, ni autres corrections, ni problèmes connus. Cette version s’adresse à tous les exploitants de Zimbra 10.1 dont les serveurs disposent du rôle proxy. Zimbra avait récemment fait parler de lui à ce sujet avec la faille SNMP exploitée ; voir [CVE-2026-73570 : injection de commandes Zimbra via SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Aperçu des versions

| Version | Date | Type | Points essentiels |
|---|---|---|---|
| 10.1.22 | 02.12.2026 | Version corrective | Correctifs NGINX dans le proxy : CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Correctifs de sécurité dans la version 10.1.22

Les notes de version répertorient les cinq identifiants CVE, mais la colonne de la valeur CVSS est vide. Les informations suivantes proviennent des entrées CVE publiées par F5 en tant que CNA pour NGINX. Les versions affectées qui y sont mentionnées concernent NGINX Open Source et NGINX Plus, et non Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1) :** Integer Underflow et écriture hors limites (CWE-191, CWE-787) dans le module `ngx_http_v2_module`. Dans les configurations utilisant HTTP/2, la fenêtre de contrôle de flux peut dépasser la valeur autorisée. Il en résulte un dépassement de tampon de tas, généralement accompagné du plantage du processus worker ; l’exécution de code est possible si l’ASLR est désactivé ou contourné. Publié le 18 novembre 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1) :** Use-after-free (CWE-416) dans le module `ngx_http_v2_module`. Sont concernées les configurations qui utilisent HTTP/2 côté clients et transmettent les requêtes à un backend. Une requête conçue à cet effet peut déclencher l’erreur dans un worker à court de `worker_connections`. Les conséquences sont un déni de service et, si l’ASLR est désactivé ou contourné, une possible exécution de code. Publié le 18 novembre 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1) :** Use-after-free (CWE-416) dans le module `ngx_mail_proxy_module`. Un attaquant distant non authentifié peut faire planter un worker ou corrompre sa mémoire ; l’exécution de code est possible si l’ASLR est désactivé ou contourné. Comme mesure de contournement, l’entrée CVE recommande de limiter les listeners aux réseaux de confiance. Publié le 18 novembre 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5) :** Boucle infinie (CWE-835) dans le module `ngx_http_core_module`. Si le paramètre `ssl` est défini dans une directive `listen` d’un bloc `http` et que TLSv1.3 est activé, une connexion TLS spécialement conçue peut provoquer une boucle infinie dans le worker lors de la lecture du corps de la requête. Le worker n’accepte alors plus de connexions. Il s’agit d’un déni de service sans authentification. Publié le 18 novembre 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5) :** Utilisation d’une ressource non initialisée (CWE-908) dans le module `ngx_http_ssl_module`. Si `ssl_session_cache shared:name:size` est utilisé sans fichier `ssl_session_ticket_key` dédié, un attaquant non authentifié peut falsifier des sessions SSL client et ainsi, dans certaines circonstances, contourner la vérification des certificats client. Selon l’entrée CVE, les systèmes dotés de `ssl_session_tickets off` ne sont pas affectés. Publié le 14 octobre 2026.

L’évaluation CISA-ADP des cinq entrées CVE indique « Exploitation: none » ; aucune des failles n’y est signalée comme figurant dans le catalogue CISA KEV (état au 2 décembre 2026). Les entrées CVE relatives à CVE-2026-123007 et CVE-2026-123633 renvoient toutefois à des travaux de recherche publiés sur l’exécution de code à distance, notamment par Wiz, Rapid7 et Xint.io. Les notes de version n’indiquent pas lesquelles des conditions de configuration citées (HTTP/2, proxy mail, TLSv1.3, cache de sessions) s’appliquent à un proxy Zimbra dans sa configuration par défaut.

## Paquets modifiés

Selon les notes de version, la version 10.1.22 contient exclusivement des paquets pour le proxy :

| Paquet | Version |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

La version NGINX dans le nom du paquet reste 1.24.0 ; les correctifs sont rétroportés et la modification n’apparaît que dans l’identifiant de build. Les scanners de vulnérabilités qui évaluent uniquement le numéro de version NGINX peuvent donc continuer à signaler les failles après la mise à jour. Dans ce cas, vérifiez la version installée du paquet `zimbra-nginx`.

## Installation du correctif

Les notes de version renvoient au guide d’installation des correctifs pour la version 10.1. Pour les systèmes à plusieurs serveurs, il indique l’ordre LDAP, LDS, MTA, proxy et enfin boîte aux lettres. Les correctifs sont cumulatifs, il n’existe pas de retour arrière automatique et il n’est pas possible de revenir à la version précédente après la mise à jour. Le fabricant recommande donc d’effectuer une sauvegarde complète avant chaque correctif, ainsi qu’une sauvegarde des configurations tierces telles que SAML, car le correctif les écrase.

Sur le serveur proxy sous RHEL, les étapes sont les suivantes selon le guide (en tant que `root`) :

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

Sous Ubuntu, `apt-get update` remplace les deux commandes `yum` servant à mettre à jour les métadonnées, et le paquet est installé avec `apt-get install zimbra-proxy-patch` ; les redémarrages du proxy et de Memcached sont identiques. Si SNMP est installé sur le serveur proxy, le guide mentionne en outre le paquet `zimbra-snmp-components`. Pour Ubuntu, le guide précise que la clé GPG des paquets Zimbra a expiré et qu’une nouvelle clé doit être obtenue avant la mise à jour ; il contient la commande correspondante.

## État du support des autres branches

Sur la page Zimbra Releases, la fin du General Support de la version 10.0 est indiquée au 30 juin 2025 (dernier correctif : 10.0.18), et la fin de la Technical Guidance de la version 9.0 au 30 juin 2025 (dernier correctif : 46). La page ne mentionne aucune date de fin pour la branche 10.1 (état au 2 décembre 2026). Pour les branches plus anciennes, aucun correctif intégrant les corrections NGINX n’est répertorié sur cette page.

## Procédure recommandée

La version cible est 10.1.22. Étant donné que cette version ne modifie que les paquets proxy, la mise à jour concerne les serveurs dotés du rôle proxy ; pour les installations qui ne sont pas encore en version 10.1.21, le correctif cumulatif contient également les corrections des versions intermédiaires, lesquelles doivent alors être installées sur tous les rôles dans l’ordre indiqué. Effectuez auparavant une sauvegarde complète, sauvegardez les configurations SAML et les autres configurations tierces, puis redémarrez le proxy et Memcached après l’installation. Jusqu’à l’installation de la mise à jour, les entrées CVE recommandent comme mesures de contournement de limiter les listeners de proxy mail aux réseaux de confiance (CVE-2026-113425) et, pour CVE-2026-97629, soit de définir `ssl_session_tickets off`, soit de charger les clés de ticket depuis un fichier via `ssl_session_ticket_key` ; les sources ne décrivent pas si ni comment ces paramètres peuvent être définis durablement dans la configuration proxy générée par Zimbra. Aucun correctif contenant ces corrections n’est répertorié pour les versions 10.0 et 9.0 ; selon la page des versions, les deux branches ont atteint leur fin de support.

## Sources

1.  [Wiki Zimbra : Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22) : notes de version avec la date, les cinq identifiants CVE et la liste des paquets.

2.  [Wiki Zimbra : Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases) : aperçu des versions avec l’état actuel des correctifs et la fin du support des versions 10.0 et 9.0.

3.  [Wiki Zimbra : Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation) : étapes d’installation, ordre en environnement multiserveur, indications sur la sauvegarde et la clé GPG.

4.  [Wiki Zimbra : Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories) : aperçu des correctifs de sécurité ; les entrées concernant la version 10.1.22 manquaient encore le 2 décembre 2026.

5.  [CVE.org : CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) : Integer Underflow dans ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org : CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633) : Use-after-free dans ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org : CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425) : Use-after-free dans ngx_mail_proxy_module, CVSS 4.0 9.2, mesure de contournement via des réseaux de confiance.

8.  [CVE.org : CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899) : boucle infinie avec TLSv1.3 dans ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org : CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629) : sessions SSL falsifiées dans ngx_http_ssl_module, CVSS 4.0 8.3, avec mesures de contournement.

10.  [CVE-2026-73570 : injection de commandes Zimbra via SNMP](/blog/zimbra-snmp-cve-2026-73570) : article Zimbra précédent sur la faille SNMP exploitée, corrigée dans la version 10.1.20.
