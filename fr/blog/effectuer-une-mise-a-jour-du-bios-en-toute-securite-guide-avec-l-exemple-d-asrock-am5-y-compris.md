---
title: "Effectuer une mise à jour du BIOS en toute sécurité : guide basé sur l’exemple d’une carte ASRock AM5, avec préparation de BitLocker"
navTitle: "Mise à jour du BIOS"
description: "Le processus complet de mise à jour du BIOS à partir de l’exemple d’une carte ASRock AM5 : déterminer la version, vérifier le téléchargement à l’aide d’un hash, suspendre correctement BitLocker, démarrer dans l’UEFI (même si F2 ne répond pas), mettre à jour avec Instant Flash et configurer judicieusement les paramètres après la mise à jour."
date: "2026-08-26"
kategorie: "PC et matériel"
timeToRead: "8 min de lecture"
themen:
  - pc-hardware
produkte:
  - "windows-client"
protokolle:
  - "troubleshooting"
  - "releases"
slug: "effectuer-une-mise-a-jour-du-bios-en-toute-securite-guide-avec-l-exemple-d-asrock-am5-y-compris"
translationId: "article-82840b2d159b9367"
translationOf: bios-update-asrock-am5-sicher-durchfuehren
translationSourceHash: 693d7d55af58fea2ae7ba9895836705e3410320ba2712113d29ab25ae6c1a213
translationModel: gpt-5.6-terra
translatedAt: 2026-12-05T03:39:08.475Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/effectuer-une-mise-a-jour-du-bios-en-toute-securite-guide-avec-l-exemple-d-asrock-am5-y-compris
---

Une mise à jour du BIOS fait partie des opérations de maintenance rarement nécessaires et qui soulèvent donc les mêmes questions à chaque fois : quelle version choisir, comment la transférer en toute sécurité sur la carte mère, et que faut-il prévoir avant et après ? Ce guide documente l’ensemble du processus à partir de l’exemple d’une ASRock A620I Lightning WiFi (socket AM5), avec la méthode Instant Flash du fabricant. Les étapes s’appliquent à toute carte mère moderne ; les points critiques (BitLocker, Fast Boot, réinitialisation des paramètres) sont indépendants du fabricant.

## Quand une mise à jour du BIOS est indiquée

Trois raisons justifient cette intervention. Premièrement, les correctifs de sécurité : les vulnérabilités du firmware ne peuvent être corrigées que par une mise à jour du BIOS, et les journaux des modifications des fabricants ne les mentionnent généralement que brièvement. Deuxièmement, la compatibilité : la prise en charge de nouvelles générations de processeurs et une meilleure compatibilité mémoire ne sont disponibles que via de nouvelles versions de firmware ; sur AM5, cela passe par le firmware de référence AGESA d’AMD, que les fabricants de cartes intègrent à leurs versions de BIOS. Troisièmement, la stabilité : si un système redémarre spontanément et que le journal des événements ne consigne que Kernel-Power 41 avec `BugcheckCode=0`, le plantage s’est produit au niveau matériel ou firmware, sans intervention de Windows ; les causes typiques sont des tensions instables et l’entraînement de la mémoire, précisément la couche maintenue par les versions d’AGESA. Des entrées telles que « Improve memory compatibility and system stability » ou une gestion EXPO révisée dans les journaux des modifications indiquent qu’une mise à jour traite ce type de problème. À l’inverse, si un système est stable et non concerné par les vulnérabilités corrigées, attendre est légitime ; une mise à jour du BIOS sans raison est un risque sans contrepartie.

## Étape 1 : déterminer l’état actuel

Avant de télécharger quoi que ce soit, vous avez besoin de deux informations : le modèle exact de la carte mère et la version de BIOS installée. PowerShell fournit les deux sans redémarrage :

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model
Get-CimInstance Win32_BIOS | Select-Object SMBIOSBIOSVersion, ReleaseDate
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `Win32_ComputerSystem` | Argument positionnel ClassName : classe CIM contenant le fabricant et le modèle du système |
| `Win32_BIOS` | Classe CIM contenant les informations de firmware, notamment la version et la date |
| `Select-Object <eigenschaften>` | limite la sortie aux propriétés indiquées |

</details>

Notez la version. Vous en aurez besoin plus tard pour vérifier le succès de l’opération et, lors de la lecture des journaux des modifications, pour savoir quelles versions vous sautez.

## Étape 2 : télécharger le BIOS et vérifier la somme de contrôle

Téléchargez le BIOS exclusivement depuis la page produit du fabricant, jamais depuis des portails tiers. ASRock publie la somme de contrôle SHA256 pour chaque version ; après le téléchargement, comparez-la avant même que le fichier n’approche une clé USB :

```powershell
Get-FileHash .\A620I_Lightning_WiFi_4.43.zip -Algorithm SHA256
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `.\A620I_…_4.43.zip` | Argument positionnel Path : fichier à vérifier |
| `-Algorithm SHA256` | Méthode de hachage ; elle doit correspondre au type de somme de contrôle publié par le fabricant |

</details>

Si la valeur ne correspond pas à celle fournie par le fabricant, le téléchargement est corrompu ou a été manipulé : ne flashez pas. Après décompression, il reste un unique fichier ROM, dans l’exemple `A62IRW_4.43.ROM` de 32 Mo.

## Étape 3 : préparer la clé USB

Le mécanisme de flash de l’UEFI (chez ASRock, « Instant Flash » ; chez d’autres fabricants, Q-Flash, EZ Flash ou M-Flash) lit directement la clé depuis le firmware. Cela signifie que seul FAT32 est reconnu de manière fiable, pas NTFS ni exFAT. Presque toutes les clés achetées prêtes à l’emploi sont déjà en FAT32 ; vous pouvez le vérifier ainsi :

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=2" |
  Select-Object DeviceID, FileSystem, VolumeName
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `Win32_LogicalDisk` | Classe CIM des lecteurs logiques |
| `-Filter "DriveType=2"` | Filtre WQL sur les supports amovibles ; masque les disques durs et lecteurs CD |
| `Select-Object DeviceID, FileSystem, VolumeName` | affiche la lettre du lecteur, le système de fichiers et le nom du volume |

</details>

Copiez le fichier ROM à la racine de la clé. Un reformatage n’est nécessaire que si le système de fichiers ne convient pas. La capacité de la clé n’a pas d’importance, le fichier est plus petit que toute capacité courante.

Une remarque sur le choix de la méthode : de nombreuses cartes proposent aussi un bouton BIOS Flashback, qui permet de flasher sans processeur ni système fonctionnel. C’est la solution de secours pour une carte qui ne démarre plus. Pour un système fonctionnel, Instant Flash dans l’UEFI est la voie correcte et la plus simple. Les outils de flash sous Windows ne sont ni nécessaires ni recommandés sur les plateformes actuelles.

## Étape 4 : suspendre BitLocker, sinon une demande de clé vous attend

C’est le point absent de nombreux guides. Si le disque système est chiffré avec BitLocker (souvent activé automatiquement sous Windows 11 avec un compte Microsoft), BitLocker lie la clé aux mesures du TPM. Une mise à jour du BIOS modifie ces mesures et, au prochain démarrage, Windows demande la clé de récupération à 48 chiffres. Sans elle à portée de main, le système devient inaccessible.

BitLocker inclut son propre mécanisme pour ce scénario. Dans une PowerShell avec des droits d’administrateur :

```powershell
Suspend-BitLocker -MountPoint C: -RebootCount 2
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `-MountPoint C:` | volume concerné, ici le disque système |
| `-RebootCount 2` | nombre de redémarrages pendant lesquels la protection reste suspendue (0 à 15 ; 0 = jusqu’à la réactivation manuelle) |

</details>

La valeur 2 couvre les deux redémarrages à venir (un vers l’UEFI, un après le flash) ; la protection se réactive ensuite d’elle-même et scelle la clé avec les nouvelles mesures. Vérifiez néanmoins au préalable que la clé de récupération est accessible, par exemple dans le compte Microsoft à l’adresse aka.ms/myrecoverykey ou via `manage-bde -protectors -get C:`.

## Étape 5 : accéder à l’UEFI, même si F2 ne réagit pas

La méthode classique consistant à appuyer sur F2 ou Suppr au démarrage échoue souvent sur les systèmes modernes : lorsque Fast Boot est activé, le firmware n’initialise le clavier USB qu’après le POST, et la touche pressée n’est pas prise en compte. Vous n’êtes toutefois pas dépendant de cette touche : Windows peut diriger le prochain redémarrage directement vers la configuration UEFI. Dans une PowerShell avec des droits d’administrateur :

```powershell
shutdown /r /fw /t 5
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `/r` | redémarrage au lieu de l’arrêt |
| `/fw` | définit la variable de firmware qui dirige le prochain démarrage directement vers la configuration UEFI ; utilisable uniquement avec une option d’arrêt telle que `/r`, nécessite des droits d’administrateur |
| `/t 5` | délai en secondes avant l’exécution |

</details>

Si la commande renvoie l’erreur 203 (« The system could not find the environment option that was entered »), les droits d’administrateur manquent presque toujours : sans élévation, le processus ne peut pas définir la variable de firmware nécessaire, et le message d’erreur n’indique pas cette cause. Une autre méthode, sans variable de firmware, passe par l’environnement de récupération : `shutdown /r /o`, puis Dépannage, Options avancées, Paramètres du microprogramme UEFI.

## Étape 6 : flasher avec Instant Flash

Dans l’UEFI, vous trouverez Instant Flash dans le menu Tool. L’outil répertorie tous les fichiers ROM présents sur la clé ; après sélection, il vérifie le fichier, le flashe et redémarre automatiquement. Pendant ces quelques minutes, une seule règle stricte s’applique à toute la procédure : ne coupez pas l’alimentation et n’éteignez pas l’ordinateur. Un flash interrompu est la seule étape de ce guide qui puisse réellement empêcher la carte de démarrer (et nécessiter alors la procédure de secours Flashback mentionnée plus haut).

## Étape 7 : effectuer les réglages ultérieurs, car la mise à jour réinitialise tout

Après le flash, tous les paramètres du BIOS reviennent aux valeurs d’usine. C’est prévu et cela offre une possibilité de diagnostic : la RAM fonctionne désormais sans profil EXPO, à la vitesse de base JEDEC. Si vous avez flashé en raison de problèmes de stabilité, laissez volontairement cette configuration pendant une à deux semaines. Si les plantages disparaissent, le profil mémoire était impliqué et vous pourrez tester à nouveau EXPO de manière ciblée avec le nouveau firmware. En dehors des benchmarks, la différence au quotidien entre 4800 et 6000 MT/s est à peine perceptible ; un ordinateur stable vaut chaque point de benchmark.

Deux réglages méritent de toute façon une visite dans l’UEFI : si vous avez eu des redémarrages au repos, vous pouvez régler l’option « Power Supply Idle Control » sur « Typical Current Idle » sous Advanced, AMD CBS ; cela atténue une incompatibilité connue entre certains blocs d’alimentation et les états de veille profonde des processeurs Ryzen. Et si vous souhaitez à l’avenir accéder de nouveau à la configuration avec F2, vous pouvez désactiver Fast Boot.

La vérification du succès de retour dans Windows :

```powershell
Get-CimInstance Win32_BIOS | Select-Object SMBIOSBIOSVersion
Get-CimInstance Win32_PhysicalMemory |
  Select-Object PartNumber, ConfiguredClockSpeed
manage-bde -status C:
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `Win32_BIOS` | Classe CIM contenant la version du firmware ; `SMBIOSBIOSVersion` doit désormais afficher la nouvelle version |
| `Win32_PhysicalMemory` | Classe CIM des modules de mémoire ; `ConfiguredClockSpeed` affiche la fréquence réellement appliquée en MT/s |
| `-status` | manage-bde : affiche l’état du chiffrement et de la protection du volume |
| `C:` | Argument positionnel : volume à vérifier |

</details>

La première ligne doit afficher la nouvelle version, la deuxième la fréquence mémoire attendue, et BitLocker doit à nouveau indiquer « Protection activée ». La mise à jour est alors terminée et documentée. Si le flash a été effectué pour résoudre des problèmes de stabilité, seule l’observation au cours des semaines suivantes montrera s’ils sont corrigés, le plus simplement en vérifiant les nouvelles entrées Kernel-Power 41 dans le journal des événements système.

## Sources

1.  [ASRock A620I Lightning WiFi, téléchargements BIOS](https://pg.asrock.com/mb/AMD/A620I%20Lightning%20WiFi/index.asp#BIOS): liste des versions avec journaux des modifications, sommes de contrôle SHA256 et méthodes de mise à jour prises en charge pour la carte de l’exemple.

2.  [Microsoft Learn: Suspend-BitLocker](https://learn.microsoft.com/en-us/powershell/module/bitlocker/suspend-bitlocker): référence concernant la suspension de la protection BitLocker, y compris le paramètre RebootCount.

3.  [Microsoft Learn: Advanced troubleshooting for Event ID 41](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/event-id-41-restart): explication de Kernel-Power 41 et de la signification de BugcheckCode 0.

4.  [Microsoft Learn: commande shutdown](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/shutdown): documentation des paramètres /fw et /o pour redémarrer respectivement dans l’UEFI ou l’environnement de récupération.
