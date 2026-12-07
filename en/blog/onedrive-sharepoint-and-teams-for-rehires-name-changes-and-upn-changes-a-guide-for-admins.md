---
title: "OneDrive, SharePoint, and Teams for Rehires, Name Changes, and UPN Changes: A Guide for Admins"
navTitle: "Rehires and Name Changes"
description: "Why OneDrive, SharePoint, and Teams show access errors, duplicates, and invalid links after a rehire or name change, how to fix these cases, and what offboarding looks like to prevent these issues."
date: "2026-12-04"
kategorie: "OneDrive"
timeToRead: "12 min read"
themen:
  - onedrive
  - microsoft-entra
  - microsoft-teams
produkte:
  - "onedrive"
protokolle:
  - "troubleshooting"
  - "powershell"
hauptthema: "onedrive"
startseiteAb: "2026-12-25"
slug: "onedrive-sharepoint-and-teams-for-rehires-name-changes-and-upn-changes-a-guide-for-admins"
translationId: "article-66982eba9dc63ce2"
translationOf: onedrive-wiedereintritt-namenswechsel
url: https://rafaelpfister.ch/en/blog/onedrive-sharepoint-and-teams-for-rehires-name-changes-and-upn-changes-a-guide-for-admins
translationSourceHash: fa8142060489982b100b00830c82d51dd04b94c2bc9b647873a13b7a8071f8bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T09:49:54.290Z
translationReview: required
---

# OneDrive, SharePoint, and Teams for Rehires, Name Changes, and UPN Changes: A Guide for Admins

In short: OneDrive and SharePoint internally use an account's ID, not its name. If an account is deleted and recreated with the same username, Microsoft 365 sees a new person. If the username changes, the OneDrive URL changes. Both cases lead to access errors, duplicates, and invalid links. The most effective approach is offboarding that blocks accounts rather than deleting them, and changing the UPN only where necessary.

These questions come up regularly in practice: An employee returns after a year and can no longer access any Teams files. After getting married, the OneDrive app in the left rail of Teams still opens OneDrive under the old name, while OneDrive in the browser and File Explorer already uses the new address. This guide describes the causes, fixes, and prevention measures for the most common cases.

## Which identifiers an account has

| Identifier | Where it is stored | Changes when |
|---|---|---|
| Object ID | Microsoft Entra | The account is recreated |
| PUID (NameId) | UserInfo list of every SharePoint and OneDrive site | The account is recreated |
| `userPrincipalName` (UPN) | Entra, sign-in name | Name change, domain change |
| OneDrive URL | Derived from the UPN, e.g. `/personal/anna_meier_example_com` | Any UPN change |
| `ImmutableId` / `sourceAnchor` | Entra, derived from `mS-DS-ConsistencyGuid` or `objectGUID` in AD | The AD account is recreated (hybrid) |

This results in two classes of errors. When an account is recreated, the name remains the same but the IDs change. SharePoint still has the old PUID in its UserInfo lists and denies access to the new one. When a UPN changes, the IDs remain the same, but the OneDrive URL changes. Permissions remain in place, but saved links and shortcuts do not.

## Scenario 1: Departure and rehire

Typical sequence: The account is deleted when the employee leaves. Months later, the person returns and receives a new account with the same UPN.

Symptoms:

- “Access denied” on SharePoint sites and in Teams channels, even though the person is in the correct group.
- A new OneDrive with a suffix in the URL, e.g. `/personal/anna_meier_example_com1`, while the old OneDrive is still retained.
- A second, old account with the same email address appears on sites.
- Sharing permissions granted to the person before they left apply to the old object.

Microsoft refers to this state as a **Site User ID Mismatch**: The site's UserInfo list contains the old ID, while the new account has a different one.

### Prevention

Do not delete accounts immediately when employees leave. Block sign-in, revoke sessions, and remove the license. If the person returns, reactivate and license the same account. The Object ID, PUID, OneDrive, and permissions then remain unchanged.

The rules for unlicensed OneDrives must be observed: After 60 days without a license, Microsoft sets OneDrive to read-only; after 93 days, it is archived. With billing enabled, it remains in the archive at a cost; without billing, deletion begins. For foreseeable returnees (maternity leave, sabbaticals, seasonal positions), it is still worth keeping the account. For everyone else, transferring the data to the manager before deletion is the cleaner approach.

### Restore a deleted account instead of recreating it

Deleted users remain in a soft-deleted state for 30 days and can be restored with all their properties. After that, permanent deletion begins; no one can restore a permanently deleted account, not even Microsoft Support. If the departure was less than 30 days ago, restore the account instead of creating a new one:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Get-MgDirectoryDeletedItemAsUser -All |
    Where-Object UserPrincipalName -like "*anna.meier*" |
    Select-Object Id, DisplayName, UserPrincipalName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId "<Id>"
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `-Scopes "User.ReadWrite.All"` | Permission to read and restore deleted users |
| `-All` | Reads all deleted users, not just the first page |
| `Where-Object UserPrincipalName -like` | Filters for the affected account; deleted UPNs often have the Object ID as a prefix |
| `-DirectoryObjectId` | Object ID of the deleted account from the preceding query |

</details>

Restoration also restores the licenses assigned at the time of deletion, even if no licenses are available. Check the license count afterward. If a new account with the same UPN has already been created, delete it first; otherwise, restoration fails because of the duplicate UPN.

### Recover the old OneDrive

If a new account has already been created, the old OneDrive is retained for deleted users, by default for 30 days. You can find and restore it with the SharePoint Online Management Shell:

```powershell
Get-SPODeletedSite -IncludeOnlyPersonalSite |
    Where-Object Url -like "*anna_meier*"
$alt = "https://example-my.sharepoint.com/personal/anna_meier_example_com"
Restore-SPODeletedSite -Identity $alt
Set-SPOUser -Site $alt -LoginName "admin@example.com" -IsSiteCollectionAdmin $true
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `-IncludeOnlyPersonalSite` | Lists only deleted OneDrives, not team sites |
| `Restore-SPODeletedSite -Identity` | Restores the site under its original URL |
| `Set-SPOUser -Site` | Site on which the permission is set |
| `-LoginName` | Account that receives access, here an admin account |
| `-IsSiteCollectionAdmin $true` | Makes the account a site collection administrator |

</details>

Then copy the required data to the new OneDrive, for example with the SharePoint Migration Tool or Migration Manager. Microsoft explicitly prohibits admins from assigning a OneDrive previously owned by another account to a new account. Therefore, copying the data is the only option.

### Fix a Site User ID Mismatch

Microsoft provides the **Site User Mismatch** diagnostic in the Microsoft 365 Admin Center for this purpose. Start it using “Run Tests” with a SharePoint admin account; it requires the account's UPN and the URL of the affected site. If it finds a mismatched ID in the UserInfo list, it offers to remove the old entry. Then assign permissions to the new account again. The change can take up to 24 hours. According to Microsoft, the diagnostic is the only recommended method for OneDrive sites; manually changing owners or profile properties does not help.

For individual SharePoint sites, you can also remove the old entry using PowerShell:

```powershell
$site = "https://example.sharepoint.com/sites/Projekte"
Remove-SPOUser -Site $site -LoginName "anna.meier@example.com"
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `-Site` | URL of the site whose UserInfo list is cleaned up |
| `-LoginName` | Account UPN; removes the entry with the old ID |

</details>

On the next access, SharePoint creates the entry with the new ID. In Teams, this affects the SharePoint site behind every team of which the person was a member. For many sites, running the diagnostic per site is faster than searching for all entries.

## Scenario 2: Name change (UPN change)

If a last name changes, the UPN is often adjusted as well, for example from `anna.meier@` to `anna.keller@`. The Object ID and PUID remain the same, so permissions do too. However, the OneDrive URL changes. According to Microsoft, the change takes several hours to propagate everywhere.

Consequences of the new OneDrive URL:

| Area | Effect | Action |
|---|---|---|
| Shared OneDrive files | Links to the old URL are invalid | Share files again |
| OneDrive app in Teams (left rail) | Continues to point to the old OneDrive URL and displays “404 Files not found” or OneDrive under the old name | Workaround below |
| Sync client | Automatically switches to the new URL; temporary “You don't have permission to sync this library” error | Restart the sync app |
| OneNote | Notebooks in OneDrive are unavailable | Close and reopen notebooks |
| Favorites, shortcuts, and “Recently used” in Office | Point to the old URL | Open files again through OneDrive |
| Office Backstage | Still shows the old UPN | Sign out of and back into Office |
| Power Automate, Power Apps, workflows | References to the OneDrive URL are invalid | Update the URL |
| Search, Delve | Continue using the old URL for some time | Wait |

Microsoft describes links to the old URL as invalid and expects the person to share the affected files again. There is no way to rewrite links in old chat messages in bulk.

The OneDrive app in the left rail of Teams (keyboard shortcut Ctrl+8) is often the only location that still points to the old URL after the change. Microsoft documents the following workaround: The affected person opens a one-to-one chat, attaches a file using “Upload from this device,” sends it, and then opens the OneDrive app in Teams. This causes the OneDrive location to be detected again. If the app remains on the old URL, clearing the Teams cache helps. Quit Teams completely and delete the contents of this folder:

```powershell
$cache = "$env:LOCALAPPDATA\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams"
Remove-Item -Path "$cache\*" -Recurse -Force
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `-Path "$cache\*"` | Deletes the contents of the new Teams client cache folder, not the folder itself |
| `-Recurse` | Includes subfolders |
| `-Force` | Also deletes hidden and read-only files |

</details>

Microsoft advises against clearing the cache for chat or channel issues (missing messages, incorrect counters) because diagnostic logs are lost. However, it is suitable for an outdated OneDrive URL.

### Change the UPN only when necessary

For a name change, it is often sufficient to change the display name and primary SMTP address. The old address remains as an additional proxy address, and mail sent to it continues to be delivered. The UPN, and therefore the OneDrive URL, remains unchanged, and no links become invalid. The drawback is that the person continues to sign in using the old name. It is best to clarify whether that is acceptable with the person in advance.

If the UPN is changed, inform the person beforehand, schedule the change for a Friday evening or another quiet time, and plan to reshare the most important files. In hybrid environments, change the UPN in AD, not in Entra; Entra Connect picks it up during the next sync.

## Scenario 3: Domain change for many accounts

A new company name or merger changes the UPN suffix of many accounts at once, for example from `@alt.example` to `@neu.example`. Technically, this is the same UPN change as in Scenario 2, just for all accounts at the same time. Microsoft recommends making the changes in groups and starting before a weekend or outside business hours.

In addition to the points from Scenario 2, the following applies:

- Identify all Power Automate flows, Power Apps, and scripts that contain OneDrive URLs in advance.
- Inform users that favorites and shortcuts to OneDrive files will become invalid.
- Keep the old domain as an accepted domain and proxy address so that mail sent to old addresses continues to be delivered.

## Scenario 4: Hybrid: Account recreated in AD or moved out of the sync scope

In environments with Entra Connect, the issue from Scenario 1 also occurs without deletion in the Admin Center:

- **Account deleted and recreated in AD:** The new AD account has a new `objectGUID` and therefore a new `sourceAnchor`. Entra Connect creates a new Entra object and deletes the old one.
- **Account moved to an unsynchronized OU:** Entra Connect deletes the Entra object. If the account is moved back within 30 days, sync restores the old object because the `sourceAnchor` remains the same. After 30 days, a new object is created.

Therefore, disable accounts in AD when employees leave instead of deleting them or moving them out of the sync scope.

If an AD account has already been recreated and the old Entra object is still soft-deleted, you can connect the new AD account to the old object through a hard match. To do so, set the new AD account's `mS-DS-ConsistencyGuid` to the value of the old `ImmutableId`. First restore the old Entra object and remove any newly synchronized Entra object.

```powershell
$alt = Get-MgDirectoryDeletedItemAsUser -All -Property "Id,UserPrincipalName,OnPremisesImmutableId" |
    Where-Object UserPrincipalName -like "*anna.meier*"
$guid = [Convert]::FromBase64String($alt.OnPremisesImmutableId)
Set-ADUser -Identity "anna.meier" -Replace @{ "mS-DS-ConsistencyGuid" = $guid }
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `-Property "…OnPremisesImmutableId"` | Also reads the ImmutableId of the deleted object; otherwise, it is not returned |
| `[Convert]::FromBase64String()` | The ImmutableId is Base64; the AD attribute expects bytes |
| `Set-ADUser -Identity` | `sAMAccountName` of the new AD account |
| `-Replace @{ … }` | Overwrites `mS-DS-ConsistencyGuid` with the old value |

</details>

During the next sync, Entra Connect finds the matching `ImmutableId` and adopts the old object. Values from AD overwrite the cloud values. This approach requires Entra Connect to use `mS-DS-ConsistencyGuid` as `sourceAnchor`, which has been the default for years. Since July 2026, Entra blocks a hard match in certain cases, including accounts with an assigned or eligible privileged role and accounts where `onPremisesObjectIdentifier` is already set. If sync subsequently reports an error, check these conditions in the Microsoft documentation for Entra Connect.

## Scenario 5: Assigning a former employee's UPN to another person

If a new employee with the same name receives the UPN of a former employee, the issues from Scenario 1 apply, along with a privacy concern: Shares, group memberships, and references in sites were intended for a different person.

- Do not assign a departed person's UPN to someone else while the old OneDrive is retained or archived.
- When names are identical, use a distinction in the UPN, such as `anna.meier2@` or a middle name.
- If the UPN has already been assigned, clean up the old entries using the Site User Mismatch diagnostic on all sites to which the former person had access.

## Clean up the sync client on the device

After an account is recreated, the OneDrive client on the device is still linked to the old account. Typical consequences include duplicates with the device name as a suffix, sync errors, and a local folder belonging to the old OneDrive.

1. In OneDrive, under Settings > Account, select “Unlink this PC.”
2. Rename the local folder `OneDrive - <Firma>`, for example to `OneDrive - <Firma>_alt`.
3. In Windows Credential Manager, delete the `OneDrive Cached Credential` entries.
4. Sign in with the new account and wait for synchronization.
5. Copy back only files missing from the new OneDrive from the `_alt` folder, then delete the folder.

If the client remains in an invalid state, this command resets it without deleting files:

```powershell
& "$env:LOCALAPPDATA\Microsoft\OneDrive\OneDrive.exe" /reset
```

For a UPN change, this step is generally not necessary; the client switches to the new URL itself. Restarting the sync app is usually sufficient.

## Extend retention for deleted OneDrives

The standard retention period of 30 days is usually too short for rehires. It can be extended to up to 3,650 days in the SharePoint Admin Center under Settings > OneDrive retention, or using PowerShell:

```powershell
Set-SPOTenant -OrphanedPersonalSitesRetentionPeriod 365
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `-OrphanedPersonalSitesRetentionPeriod` | Days that a OneDrive remains after account deletion; 30 to 3650 |

</details>

The setting also applies to accounts that have already been deleted and are still retained. Retention policies and legal holds from Microsoft Purview take precedence over this setting.

## Checklist for offboarding and rehires

| Step | Offboarding | Rehire |
|---|---|---|
| Account | Block sign-in, revoke sessions, do not delete | Activate the same account |
| Hybrid | Disable the AD account and leave it in the synchronized OU | Activate the AD account |
| License | Remove it or retain it for a foreseeable return | Assign it |
| OneDrive | Set up access for the manager, transfer important data | Check whether the URL is accessible without a suffix |
| Mailbox | Convert to a shared mailbox or forward it | Convert it back |
| Deleted account | | Restore within 30 days; do not recreate |
| New account unavoidable | | Restore and copy the old OneDrive, run the Site User Mismatch diagnostic, clean up the sync client |
| Name change | | Change display name and SMTP; change the UPN only if necessary, then reshare links |

## Sources

1.  [Microsoft Learn: How UPN changes affect the OneDrive URL and OneDrive features](https://learn.microsoft.com/en-us/sharepoint/upn-changes): Effects of a UPN change on the OneDrive URL, sync client, OneNote, Teams, and sharing, including a workaround for the OneDrive app in Teams.

2.  [Microsoft Learn: Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/sharing-and-permissions/fix-site-user-id-mismatch): Cause and symptoms of an ID mismatch after an account is recreated, and how to run the Site User Mismatch diagnostic.

3.  [Microsoft Learn: Restore or remove a recently deleted user](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore): 30-day soft-delete period and restoration of deleted users in Microsoft Entra.

4.  [Microsoft Learn: Restore a deleted OneDrive](https://learn.microsoft.com/en-us/sharepoint/restore-deleted-onedrive): Restoring deleted OneDrives with `Get-SPODeletedSite` and `Restore-SPODeletedSite`.

5.  [Microsoft Learn: Set the OneDrive retention for deleted users](https://learn.microsoft.com/en-us/sharepoint/set-retention): Retention of deleted OneDrives, 30 days by default and configurable up to 3650 days.

6.  [Microsoft Learn: Manage unlicensed OneDrive user accounts](https://learn.microsoft.com/en-us/sharepoint/unlicensed-onedrive-accounts): Read-only status after 60 days and archiving after 93 days without a license, including behavior with and without billing.

7.  [Microsoft Learn: Microsoft Entra Connect: When you have an existing tenant](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-existing-tenant): Soft match and hard match through `sourceAnchor` and `mS-DS-ConsistencyGuid`, including restrictions since July 2026.

8.  [Microsoft Learn: Clear the Teams client cache](https://learn.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache): Cache path for the new Teams client and guidance on when clearing it is not appropriate.
