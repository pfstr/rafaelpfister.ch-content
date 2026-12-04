---
title: "KB5131085 sur Windows Server 2019 : Send-MailMessage échoue après la signature NTLM"
navTitle: "Envoi de courriels KB5131085"
description: "Après la mise à jour de novembre KB5131085, l’envoi de courriels via Send-MailMessage vers des serveurs Postfix échoue sous Windows Server 2019. La nouvelle signature NTLM introduite par KB5135557 est considérée comme la cause. Cet article explique pourquoi un client SMTP utilise NTLM, comment vérifier le cas et quels contournements sont possibles : forcer AUTH LOGIN, désactiver NTLM sur le serveur de messagerie ou le reporter temporairement via le Registre."
date: "2026-11-17"
kategorie: "Windows et SMTP"
timeToRead: "7 min de lecture"
themen:
  - windows-client
  - smtp-mailflow
produkte:
  - "windows-client"
protokolle:
  - "smtp"
  - "powershell"
  - "troubleshooting"
  - "releases"
slug: "kb5131085-sur-windows-server-2019-send-mailmessage-echoue-apres-la-signature-ntlm"
translationId: "article-ca3e77cefa049fca"
translationOf: kb5131085-send-mailmessage-ntlm
translationSourceHash: e226fa97aac4cc2374afb83a9c931cb3acfee60bfbe4786f70504be84b9821b4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:23:48.003Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/kb5131085-sur-windows-server-2019-send-mailmessage-echoue-apres-la-signature-ntlm
---

# KB5131085 sur Windows Server 2019 : Send-MailMessage échoue après la signature NTLM

Depuis le Patch Tuesday du 10 novembre 2026, des administrateurs signalent que les scripts exécutés sur Windows Server 2019 ne peuvent plus envoyer de courriels. Sont concernés les rapports de sauvegarde, les alertes de supervision et des tâches similaires qui envoient depuis des années des messages à un serveur Postfix avec la cmdlet PowerShell `Send-MailMessage`. Après la désinstallation de la mise à jour cumulative KB5131085 (build du système d’exploitation 17763.9487), l’envoi fonctionne à nouveau. Günter Born a décrit le cas le 17 novembre 2026 sur Borns IT- und Windows-Blog, à la suite du signalement d’un lecteur.

Microsoft ne répertorie pas encore ce problème comme problème connu. La seule entrée de problème connu relative à KB5131085 concerne des commandes d’activation avec l’erreur `0x80041008`. La cause n’est donc pas officiellement confirmée, mais elle peut être déduite des modifications de la mise à jour et du comportement de la classe .NET `SmtpClient`.

## Ce que KB5131085 modifie dans NTLM

La mise à jour contient des mesures de protection contre les attaques par relais NTLM, que Microsoft décrit dans KB5135557 (« NTLM signing security improvements in Windows »). Elles s’appliquent à Windows 11, Windows 10 Enterprise LTSC 2021 et Windows Server 2016 à 2025. Le journal des modifications de KB5131085 indique que les clients proposent désormais par défaut la signature des messages NTLM pour toutes les connexions non anonymes.

Techniquement, cela signifie qu’un client Windows définit maintenant dans la négociation NTLM l’indicateur `NTLMSSP_NEGOTIATE_SIGN` (`0x00000010`) ainsi que l’indicateur `NTLMSSP_NEGOTIATE_KEY_EXCH` (`0x40000000`) requis à cet effet, même si l’application n’a pas demandé d’intégrité. Jusqu’à présent, ces applications ne recevaient que `NTLMSSP_NEGOTIATE_ALWAYS_SIGN`, un espace réservé sans protection cryptographique. Microsoft déploie ce changement en deux phases :

| Phase | Date | Comportement |
|---|---|---|
| 1 | 10 novembre 2026 | Les clients proposent la signature sur toutes les connexions. Les serveurs acceptent les clients signés et non signés et journalisent les connexions non signées. |
| 2 | Mai 2027 | Les serveurs Windows exigent la signature par défaut et refusent les clients sans signature avec `SEC_E_UNSUPPORTED_FUNCTION` (`0x80090302`). |

Selon Microsoft, un client Windows revient sans erreur à l’ancien comportement lorsque le serveur ne confirme pas la signature. Tous les serveurs Windows le font. Les homologues disposant de leur propre implémentation NTLM, comme un serveur de messagerie Linux, ne sont pas pris en compte dans cette affirmation.

## Pourquoi un client SMTP utilise NTLM

`Send-MailMessage` dans Windows PowerShell 5.1 utilise en interne la classe .NET `System.Net.Mail.SmtpClient`. Celle-ci examine la ligne `AUTH` dans la réponse EHLO du serveur et essaie les mécanismes dans un ordre fixe : d’abord `GSSAPI` (Negotiate), puis `NTLM`, ensuite `WDigest`, enfin `LOGIN`. Si le serveur propose NTLM, `SmtpClient` utilise NTLM, même lorsque le nom d’utilisateur et le mot de passe sont transmis via `-Credential`.

Postfix n’implémente pas lui-même l’authentification SMTP ; il la délègue à Cyrus SASL ou Dovecot. Les deux peuvent proposer NTLM : Cyrus SASL via un plugin dédié, Dovecot jusqu’à la version 2.3 via `ntlm` dans `auth_mechanisms` (Dovecot 2.4 ne propose plus NTLM). Si NTLM est actif, Postfix annonce par exemple `AUTH PLAIN LOGIN NTLM`, et chaque client Windows s’authentifie via NTLM sans que personne ne le remarque. Avec KB5131085, le client propose en outre la signature et l’échange de clés lors de cette négociation. Si l’implémentation NTLM du serveur de messagerie ne peut pas le gérer, l’authentification échoue et `Send-MailMessage` s’interrompt. Un commentateur de l’article de Born désigne la signature NTLM comme cause, et le constat y correspond : le contournement du lecteur fonctionne parce qu’il exclut NTLM.

## Vérifier le cas

Vérifiez d’abord si le serveur de messagerie propose NTLM. Depuis une machine Linux, la réponse EHLO après STARTTLS affiche les mécanismes proposés :

```bash
openssl s_client -starttls smtp -crlf -quiet \
  -connect mail.example.com:587
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-starttls smtp` | Établit la connexion en clair, puis passe à TLS via STARTTLS |
| `-crlf` | Envoie les fins de ligne au format CRLF, comme l’exige SMTP |
| `-quiet` | Supprime les détails de certificat et de session |
| `-connect mail.example.com:587` | Hôte cible et port de soumission |

</details>

Après l’établissement de la connexion, saisissez `EHLO test`. Si la ligne `250-AUTH` contient l’entrée `NTLM`, le serveur est concerné. Sur le serveur Postfix lui-même, deux commandes indiquent quel backend SASL est actif et quels mécanismes Dovecot propose :

```bash
postconf smtpd_sasl_type
doveconf auth_mechanisms
```

Sur le serveur Windows, le journal NTLM consigne les connexions avec les indicateurs négociés à partir de Windows Server 2019. L’événement 4022 est l’entrée client :

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-NTLM/Operational' -MaxEvents 50 |
  Where-Object { $_.Id -in 4022, 4023 } |
  Format-List TimeCreated, Id, Message
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-LogName 'Microsoft-Windows-NTLM/Operational'` | Lit le journal NTLM opérationnel |
| `-MaxEvents 50` | Limite la sortie aux 50 entrées les plus récentes |
| `Where-Object { $_.Id -in 4022, 4023 }` | Filtre les événements d’audit pour le client (4022) et le serveur (4023) |
| `Format-List TimeCreated, Id, Message` | Affiche l’heure, l’ID de l’événement et le texte avec les indicateurs négociés |

</details>

Une entrée au moment de la tentative d’envoi, avec le serveur de messagerie comme cible, confirme que `SmtpClient` a utilisé NTLM.

## Contournement 1 : forcer AUTH LOGIN dans le script

`Send-MailMessage` ne propose aucun paramètre pour définir le mécanisme d’authentification. La classe `SmtpClient` appelée directement le permet : un `CredentialCache` fournit les identifiants uniquement pour un mécanisme donné. Si seul `Login` est configuré, `SmtpClient` ignore NTLM et utilise `AUTH LOGIN`. Le script suivant se base sur l’exemple du lecteur dans l’article de Born :

```powershell
$server = 'mail.example.com'
$port   = 587
$cred   = Import-Clixml -Path 'C:\Skripte\smtp.cred'

$cache = New-Object System.Net.CredentialCache
$cache.Add($server, $port, 'Login', $cred.GetNetworkCredential())

$smtp = New-Object System.Net.Mail.SmtpClient($server, $port)
$smtp.EnableSsl   = $true
$smtp.Credentials = $cache

$msg = New-Object System.Net.Mail.MailMessage
$msg.From = 'backup@example.com'
$msg.To.Add('admin@example.com')
$msg.Subject      = 'Backup-Report'
$msg.Body         = 'Sicherung abgeschlossen.'
$msg.BodyEncoding = [System.Text.Encoding]::UTF8

try {
    $smtp.Send($msg)
}
finally {
    $msg.Dispose()
    $smtp.Dispose()
}
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `Import-Clixml -Path …` | Charge un PSCredential précédemment enregistré avec `Get-Credential \| Export-Clixml`; lié à l’utilisateur et à la machine via DPAPI |
| `$cache.Add($server, $port, 'Login', …)` | Enregistre les identifiants uniquement pour l’hôte, le port et le mécanisme `Login` |
| `SmtpClient($server, $port)` | Crée le client SMTP pour le serveur et le port de soumission |
| `EnableSsl = $true` | Passe à TLS via STARTTLS avant de transmettre les identifiants |
| `Credentials = $cache` | Transmet le CredentialCache au lieu d’un simple NetworkCredential |
| `BodyEncoding = [System.Text.Encoding]::UTF8` | Encode le texte en UTF-8 afin que les caractères accentués soient reçus correctement |

</details>

`EnableSsl` est impératif ici : `AUTH LOGIN` transmet le nom d’utilisateur et le mot de passe uniquement encodés en Base64, donc en clair sans TLS. Le contournement intervient par script, mais ne modifie pas la configuration système et préserve la protection NTLM de la mise à jour.

## Contournement 2 : désactiver NTLM sur le serveur de messagerie

Si vous exploitez vous-même le serveur Postfix, vous pouvez résoudre le problème de manière centralisée : supprimez `ntlm` de `auth_mechanisms` dans la configuration Dovecot (généralement `/etc/dovecot/conf.d/10-auth.conf`) afin qu’il ne reste que `plain login`, puis rechargez Dovecot :

```bash
sudo systemctl reload dovecot
```

Avec Cyrus SASL, `mech_list: plain login` dans le fichier `smtpd.conf` du répertoire de configuration SASL limite les mécanismes en conséquence. Postfix n’annonce alors plus NTLM et `Send-MailMessage` revient à `LOGIN` sans modification du script. Vérifiez auparavant si d’autres clients dépendent de NTLM, par exemple d’anciens profils Outlook avec l’option « Authentification par mot de passe sécurisé (SPA) ». Pour la soumission via TLS, NTLM n’apporte aucun gain de sécurité par rapport à `PLAIN` et `LOGIN`.

## Contournement 3 : Registre, uniquement temporairement

KB5135557 documente une valeur de Registre empêchant le client de proposer la signature :

```powershell
reg add 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' /v ClientAllowUnsignedNtlm /t REG_DWORD /d 1 /f
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `HKLM\…\Lsa\MSV1_0` | Clé du package d’authentification NTLM |
| `/v ClientAllowUnsignedNtlm` | Nom de la valeur ; `0` (par défaut) propose la signature, `1` restaure l’ancien comportement |
| `/t REG_DWORD` | Type de données de la valeur |
| `/d 1` | Définit la valeur sur 1 |
| `/f` | Écrase sans demander de confirmation |

</details>

Selon Microsoft, aucun redémarrage n’est nécessaire. Toutefois, cette valeur s’applique à toutes les connexions NTLM du serveur, et pas uniquement à l’envoi de courriels ; elle désactive donc la protection contre les relais introduite par la mise à jour pour l’ensemble du système. Microsoft la décrit comme une simple mesure de compatibilité et se réserve le droit de supprimer ultérieurement les valeurs de Registre. Elle ne fait au mieux que combler l’intervalle jusqu’à la mise en œuvre du contournement 1 ou 2. Désinstaller KB5131085 n’est pas une alternative, car tous les correctifs de sécurité du Patch Tuesday de novembre seraient alors absents.

## À moyen terme : remplacer Send-MailMessage

Microsoft considère `Send-MailMessage` comme obsolète depuis des années et déconseille son utilisation, car la cmdlet ne garantit pas les connexions sécurisées. Pour `SmtpClient` également, la documentation .NET recommande d’autres bibliothèques, telles que MailKit, pour les nouveaux développements. Pour les scripts qui envoient des courriels via Exchange Online, l’API Microsoft Graph avec `Send-MgUserMail` et l’inscription d’application constitue la voie prise en charge ; la configuration est décrite dans l’article [Accéder à Exchange Online avec PowerShell : remplacer EWS par Microsoft Graph](/blog/microsoft-graph-powershell-postfach-anbindung). Au plus tard avec la phase 2 en mai 2027, il vaut la peine de recenser les scripts et services qui utilisent encore NTLM : les événements d’audit 4022 et 4023 fournissent la liste nécessaire.

## Sources

1.  [Windows Server 2019 : KB5131085 perturbe l’envoi de courriels via PowerShell (Borns IT- und Windows-Blog)](https://borncity.com/blog/2026/11/17/windows-server-2019-kb5131085-stoert-mail-versand-per-powershell/): témoignage d’un lecteur du 17 novembre 2026 avec le symptôme, le test de désinstallation, le script CredentialCache et l’indication sur la signature NTLM dans les commentaires.

2.  [KB5131085 (build du système d’exploitation 17763.9487)](https://support.microsoft.com/help/5131085): journal des modifications de la mise à jour de novembre pour Windows Server 2019 et Windows 10 Enterprise LTSC 2019, avec l’entrée NTLM et le problème connu relatif à l’erreur 0x80041008.

3.  [KB5135557 : NTLM signing security improvements in Windows](https://support.microsoft.com/en-us/help/5135557): indicateurs, calendrier des deux phases, événements d’audit 4022/4023 et valeurs de Registre ClientAllowUnsignedNtlm et ServerRequireNtlmSign.

4.  [SmtpAuthenticationManager.cs (.NET Framework Reference Source)](https://github.com/microsoft/referencesource/blob/master/System/net/System/Net/mail/SmtpAuthenticationManager.cs): ordre d’enregistrement des modules d’authentification SMTP Negotiate, NTLM, Digest et Login dans SmtpClient.

5.  [Send-MailMessage (Microsoft Learn)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/send-mailmessage): indication que la cmdlet est obsolète et ne garantit pas les connexions sécurisées.

6.  [SmtpClient Class (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/api/system.net.mail.smtpclient): recommandation d’utiliser MailKit ou d’autres bibliothèques pour les nouveaux développements.

7.  [Postfix SASL Howto](https://www.postfix.org/SASL_README.html): authentification SMTP dans Postfix via Cyrus SASL ou Dovecot, y compris la limitation des mécanismes proposés.

8.  [Dovecot : Authentication Mechanisms Overview](https://doc.dovecot.org/main/core/config/auth/mechanisms/overview.html): liste actuelle des mécanismes SASL dans Dovecot, qui ne contient plus NTLM.
