---
title: "OneDrive, SharePoint y Teams tras una reincorporación, cambio de nombre y cambio de UPN: guía para administradores"
navTitle: "Reincorporación y cambio de nombre"
description: "Por qué OneDrive, SharePoint y Teams muestran errores de acceso, duplicados y enlaces no válidos tras una reincorporación o un cambio de nombre, cómo resolver estos casos y cómo realizar una desvinculación que evite estos problemas."
date: "2026-12-04"
kategorie: "OneDrive"
timeToRead: "12 min de lectura"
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
slug: "onedrive-sharepoint-y-teams-tras-una-reincorporacion-cambio-de-nombre-y-cambio-de-upn-guia-para"
translationId: "article-66982eba9dc63ce2"
translationOf: onedrive-wiedereintritt-namenswechsel
url: https://rafaelpfister.ch/es/blog/onedrive-sharepoint-y-teams-tras-una-reincorporacion-cambio-de-nombre-y-cambio-de-upn-guia-para
translationSourceHash: fa8142060489982b100b00830c82d51dd04b94c2bc9b647873a13b7a8071f8bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T09:52:14.636Z
translationReview: automatic
---

# OneDrive, SharePoint y Teams tras una reincorporación, cambio de nombre y cambio de UPN: guía para administradores

Conclusión breve: OneDrive y SharePoint trabajan internamente con el ID de una cuenta, no con su nombre. Si se elimina una cuenta y se vuelve a crear con el mismo nombre de usuario, Microsoft 365 la considera una persona nueva. Si cambia el nombre de usuario, cambia la URL de OneDrive. Ambos casos provocan errores de acceso, duplicados y enlaces no válidos. Lo más eficaz es un proceso de baja que bloquee las cuentas en lugar de eliminarlas y cambiar el UPN solo cuando sea necesario.

Estas preguntas surgen regularmente en la práctica: una empleada regresa después de un año y ya no tiene acceso a ningún archivo de Teams. Tras casarse, la aplicación OneDrive de la barra lateral de Teams sigue abriendo el OneDrive con el nombre anterior, mientras que OneDrive en el navegador y en el Explorador ya utiliza la nueva dirección. Esta guía describe las causas, la solución y la prevención de los casos más frecuentes.

## Qué identificadores tiene una cuenta

| Identificador | Dónde se encuentra | Cambia al |
|---|---|---|
| Object ID | Microsoft Entra | crear una cuenta nueva |
| PUID (NameId) | Lista UserInfo de cada sitio de SharePoint y OneDrive | crear una cuenta nueva |
| `userPrincipalName` (UPN) | Entra, nombre de inicio de sesión | cambio de nombre, cambio de dominio |
| URL de OneDrive | se deriva del UPN, p. ej., `/personal/anna_meier_example_com` | cualquier cambio de UPN |
| `ImmutableId` / `sourceAnchor` | Entra, a partir de `mS-DS-ConsistencyGuid` o `objectGUID` en AD | crear una cuenta de AD nueva (híbrido) |

De ello resultan dos clases de errores. Al crear una cuenta nueva, el nombre permanece igual, pero los ID cambian. SharePoint sigue conociendo el PUID antiguo en sus listas UserInfo y deniega el acceso al nuevo. Al cambiar el UPN, los ID permanecen iguales, pero cambia la URL de OneDrive. Los permisos se conservan, los enlaces guardados y accesos directos no.

## Escenario 1: Baja y reincorporación

Proceso típico: al producirse la baja, se elimina la cuenta. Meses después, la persona regresa y recibe una cuenta nueva con el mismo UPN.

Síntomas:

- «Acceso denegado» en sitios de SharePoint y canales de Teams, aunque la persona pertenezca al grupo correcto.
- Un OneDrive nuevo con un sufijo en la URL, p. ej., `/personal/anna_meier_example_com1`, mientras el OneDrive antiguo siga en retención.
- En los sitios aparece una segunda cuenta antigua con la misma dirección de correo electrónico.
- Los recursos compartidos concedidos a la persona antes de su salida se aplican al objeto antiguo.

Microsoft denomina este estado **Site User ID Mismatch**: la lista UserInfo del sitio contiene el ID antiguo y la cuenta nueva tiene otro.

### Prevención

No elimine las cuentas inmediatamente al producirse la baja. Bloquee el inicio de sesión, revoque las sesiones y retire la licencia. Si la persona regresa, vuelva a activar y licenciar la misma cuenta. Así, Object ID, PUID, OneDrive y permisos permanecen sin cambios.

Deben tenerse en cuenta las reglas para OneDrives sin licencia: tras 60 días sin licencia, Microsoft establece el OneDrive como de solo lectura; tras 93 días se archiva. Con la facturación activada, permanece archivado con coste; sin facturación, comienza la eliminación. Para personas que previsiblemente regresarán (maternidad, año sabático, empleos estacionales), aun así merece la pena conservar la cuenta. Para todas las demás, transferir los datos a su superior antes de eliminarla es la opción más limpia.

### Restaurar una cuenta eliminada en lugar de crear una nueva

Los usuarios eliminados permanecen 30 días en estado «soft-deleted» y pueden restaurarse con todas sus propiedades. Después comienza la eliminación definitiva; nadie puede restaurar una cuenta eliminada definitivamente, ni siquiera el soporte de Microsoft. Si la baja se produjo hace menos de 30 días, restaure la cuenta en lugar de crear una nueva:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Get-MgDirectoryDeletedItemAsUser -All |
    Where-Object UserPrincipalName -like "*anna.meier*" |
    Select-Object Id, DisplayName, UserPrincipalName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId "<Id>"
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-Scopes "User.ReadWrite.All"` | Permiso para leer y restaurar usuarios eliminados |
| `-All` | lee todos los usuarios eliminados, no solo la primera página |
| `Where-Object UserPrincipalName -like` | filtra la cuenta afectada; los UPN eliminados suelen llevar Object ID como prefijo |
| `-DirectoryObjectId` | Object ID de la cuenta eliminada de la consulta anterior |

</details>

La restauración también recupera las licencias asignadas en el momento de la eliminación, aunque no haya licencias libres. Compruebe después el recuento de licencias. Si ya se ha creado una cuenta nueva con el mismo UPN, elimínela primero; de lo contrario, la restauración fallará debido al UPN duplicado.

### Recuperar el OneDrive antiguo

Si ya se ha creado una cuenta nueva, el OneDrive antiguo se encuentra en retención para usuarios eliminados, de forma predeterminada durante 30 días. Puede localizarse y restaurarse con SharePoint Online Management Shell:

```powershell
Get-SPODeletedSite -IncludeOnlyPersonalSite |
    Where-Object Url -like "*anna_meier*"
$alt = "https://example-my.sharepoint.com/personal/anna_meier_example_com"
Restore-SPODeletedSite -Identity $alt
Set-SPOUser -Site $alt -LoginName "admin@example.com" -IsSiteCollectionAdmin $true
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-IncludeOnlyPersonalSite` | enumera únicamente OneDrives eliminados, no sitios de equipo |
| `Restore-SPODeletedSite -Identity` | restaura el sitio con la URL original |
| `Set-SPOUser -Site` | sitio en el que se establece el permiso |
| `-LoginName` | cuenta que recibe acceso; aquí, una cuenta de administrador |
| `-IsSiteCollectionAdmin $true` | convierte la cuenta en administradora de la colección de sitios |

</details>

A continuación, copie los datos necesarios al nuevo OneDrive, por ejemplo, con SharePoint Migration Tool o Migration Manager. Microsoft prohíbe expresamente a los administradores asignar a una cuenta nueva un OneDrive que antes pertenecía a otra cuenta. Por tanto, solo queda copiar los datos.

### Resolver Site User ID Mismatch

Microsoft proporciona para ello el diagnóstico **Site User Mismatch** en el Centro de administración de Microsoft 365. Se inicia mediante «Run Tests» con una cuenta de administrador de SharePoint y requiere el UPN de la cuenta y la URL del sitio afectado. Si detecta un ID diferente en la lista UserInfo, ofrece eliminar la entrada antigua. Después, asigne de nuevo los permisos a la cuenta nueva. El cambio puede tardar hasta 24 horas. Para sitios de OneDrive, según Microsoft, el diagnóstico es la única vía recomendada; cambiar manualmente el propietario o las propiedades del perfil no ayuda.

En sitios individuales de SharePoint, la entrada antigua también puede eliminarse mediante PowerShell:

```powershell
$site = "https://example.sharepoint.com/sites/Projekte"
Remove-SPOUser -Site $site -LoginName "anna.meier@example.com"
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-Site` | URL del sitio cuya lista UserInfo se limpia |
| `-LoginName` | UPN de la cuenta; elimina la entrada con el ID antiguo |

</details>

En el siguiente acceso, SharePoint crea la entrada con el nuevo ID. En Teams, esto afecta al sitio de SharePoint detrás de cada equipo del que la persona era miembro. Cuando hay muchos sitios, ejecutar el diagnóstico por sitio es más rápido que buscar todas las entradas.

## Escenario 2: Cambio de nombre (cambio de UPN)

Si cambia el apellido, a menudo también se adapta el UPN, p. ej., de `anna.meier@` a `anna.keller@`. Object ID y PUID permanecen iguales, y por ello también los permisos. Sin embargo, cambia la URL de OneDrive. Según Microsoft, el cambio tarda varias horas en propagarse a todas partes.

Consecuencias de la nueva URL de OneDrive:

| Área | Efecto | Medida |
|---|---|---|
| Archivos compartidos de OneDrive | Los enlaces a la URL antigua no son válidos | Volver a compartir los archivos |
| Aplicación OneDrive en Teams (barra lateral) | sigue apuntando a la URL antigua de OneDrive y muestra «404 Files not found» o el OneDrive con el nombre anterior | Solución alternativa más abajo |
| Cliente de sincronización | cambia automáticamente a la nueva URL; error temporal «You don't have permission to sync this library» | Reiniciar la aplicación de sincronización |
| OneNote | Los blocs de notas de OneDrive no son accesibles | Cerrar y volver a abrir los blocs de notas |
| Favoritos, accesos directos y «Usados recientemente» en Office | apuntan a la URL antigua | Abrir de nuevo los archivos mediante OneDrive |
| Office Backstage | sigue mostrando el UPN antiguo | Cerrar sesión en Office y volver a iniciarla |
| Power Automate, Power Apps, flujos de trabajo | Las referencias a la URL de OneDrive no son válidas | Adaptar la URL |
| Búsqueda, Delve | usan la URL antigua durante algún tiempo | Esperar |

Microsoft describe los enlaces a la URL antigua como no válidos y prevé que la persona vuelva a compartir los archivos afectados. No existe ninguna opción para reescribir enlaces de mensajes de chat antiguos de forma masiva.

La aplicación OneDrive de la barra lateral de Teams (atajo Ctrl+8) suele ser el único lugar que continúa apuntando a la URL antigua después del cambio. Microsoft documenta la siguiente solución alternativa: la persona afectada abre un chat 1:1, adjunta un archivo mediante «Cargar desde este dispositivo», lo envía y después abre la aplicación OneDrive en Teams. De este modo, se vuelve a determinar la ubicación de almacenamiento de OneDrive. Si la aplicación sigue en la URL antigua, ayuda vaciar la caché de Teams. Cierre Teams por completo y elimine el contenido de esta carpeta:

```powershell
$cache = "$env:LOCALAPPDATA\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams"
Remove-Item -Path "$cache\*" -Recurse -Force
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-Path "$cache\*"` | elimina el contenido de la carpeta de caché del nuevo cliente de Teams, no la carpeta en sí |
| `-Recurse` | incluye subcarpetas |
| `-Force` | elimina también archivos ocultos y de solo lectura |

</details>

Microsoft desaconseja vaciar la caché ante problemas con chats o canales (mensajes ausentes, contadores incorrectos), ya que se perderían los registros de diagnóstico. Sin embargo, es adecuado en el caso de una URL de OneDrive obsoleta.

### Cambiar el UPN solo si es necesario

En caso de cambio de nombre, a menudo basta con cambiar el nombre para mostrar y la dirección SMTP principal. La dirección antigua se conserva como dirección proxy adicional y los correos enviados a ella continúan entregándose. El UPN y, por tanto, la URL de OneDrive permanecen sin cambios, y ningún enlace deja de ser válido. La desventaja es que la persona seguirá iniciando sesión con el nombre anterior. Lo mejor es aclarar previamente con la persona si esto es aceptable.

Si se cambia el UPN, informe previamente a la persona, programe el cambio para un viernes por la tarde u otro momento tranquilo y planifique volver a compartir los archivos más importantes. En entornos híbridos, cambie el UPN en AD, no en Entra; Entra Connect lo aplicará en la siguiente sincronización.

## Escenario 3: Cambio de dominio para muchas cuentas

Un nuevo nombre de empresa o una fusión cambia de una vez el sufijo del UPN de muchas cuentas, p. ej., de `@alt.example` a `@neu.example`. Técnicamente, es el mismo cambio de UPN que en el escenario 2, pero para todas las cuentas simultáneamente. Microsoft recomienda realizar los cambios en grupos e iniciarlos antes de un fin de semana o fuera del horario laboral.

Además de los puntos del escenario 2, se aplica lo siguiente:

- Registre previamente todos los flujos de Power Automate, Power Apps y scripts que contengan URL de OneDrive.
- Informe a los usuarios de que los favoritos y accesos directos a archivos de OneDrive dejarán de ser válidos.
- Mantenga el dominio antiguo como dominio aceptado y como dirección proxy para que se entreguen los correos enviados a direcciones antiguas.

## Escenario 4: Híbrido: cuenta creada de nuevo en AD o movida fuera del ámbito de sincronización

En entornos con Entra Connect, el problema del escenario 1 también surge sin eliminar nada en el Centro de administración:

- **Cuenta eliminada y creada de nuevo en AD:** La cuenta nueva de AD tiene un nuevo `objectGUID` y, por tanto, un nuevo `sourceAnchor`. Entra Connect crea un nuevo objeto de Entra y elimina el anterior.
- **Cuenta movida a una OU no sincronizada:** Entra Connect elimina el objeto de Entra. Si la cuenta se vuelve a mover dentro de 30 días, la sincronización restaura el objeto antiguo porque `sourceAnchor` sigue siendo igual. Después de 30 días se crea un objeto nuevo.

Por ello, desactive las cuentas en AD al producirse la baja, en lugar de eliminarlas o moverlas fuera del ámbito de sincronización.

Si ya se ha creado de nuevo una cuenta de AD y el objeto antiguo de Entra sigue en estado «soft-deleted», la cuenta nueva de AD puede vincularse al objeto antiguo mediante Hard Match. Para ello, establezca `mS-DS-ConsistencyGuid` de la nueva cuenta de AD con el valor de `ImmutableId` antiguo. Antes, restaure el objeto antiguo de Entra y elimine cualquier objeto nuevo de Entra que ya se haya sincronizado.

```powershell
$alt = Get-MgDirectoryDeletedItemAsUser -All -Property "Id,UserPrincipalName,OnPremisesImmutableId" |
    Where-Object UserPrincipalName -like "*anna.meier*"
$guid = [Convert]::FromBase64String($alt.OnPremisesImmutableId)
Set-ADUser -Identity "anna.meier" -Replace @{ "mS-DS-ConsistencyGuid" = $guid }
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-Property "…OnPremisesImmutableId"` | lee también la ImmutableId del objeto eliminado; de otro modo no se devuelve |
| `[Convert]::FromBase64String()` | la ImmutableId está en Base64; el atributo de AD espera los bytes |
| `Set-ADUser -Identity` | `sAMAccountName` de la nueva cuenta de AD |
| `-Replace @{ … }` | sobrescribe `mS-DS-ConsistencyGuid` con el valor antiguo |

</details>

En la siguiente sincronización, Entra Connect encuentra el `ImmutableId` correspondiente y adopta el objeto antiguo. Los valores de AD sobrescriben los valores de la nube. Este método presupone que Entra Connect utiliza `mS-DS-ConsistencyGuid` como `sourceAnchor`, lo que es el estándar desde hace años. Desde julio de 2026, Entra bloquea un Hard Match en determinados casos, entre otros, para cuentas con un rol privilegiado asignado o apto y para cuentas en las que `onPremisesObjectIdentifier` ya esté establecido. Si la sincronización informa de un error después, compruebe estas condiciones en la documentación de Microsoft sobre Entra Connect.

## Escenario 5: Asignar el UPN de una antigua empleada a otra persona

Si una nueva empleada con el mismo nombre recibe el UPN de una antigua empleada, se aplican los problemas del escenario 1, además de una cuestión de protección de datos: los recursos compartidos, pertenencias a grupos y referencias en sitios estaban destinados a otra persona.

- No asigne el UPN de una persona que ha dejado la empresa a otra mientras el OneDrive antiguo esté en retención o archivado.
- Si hay personas con el mismo nombre, utilice una distinción en el UPN, p. ej., `anna.meier2@` o un segundo nombre.
- Si el UPN ya se ha asignado, limpie las entradas antiguas con el diagnóstico Site User Mismatch en todos los sitios a los que tenía acceso la persona anterior.

## Limpiar el cliente de sincronización en el dispositivo

Después de crear una cuenta nueva, el cliente de OneDrive del dispositivo sigue vinculado a la cuenta antigua. Las consecuencias habituales son duplicados con el nombre del dispositivo como sufijo, errores de sincronización y una carpeta local que pertenece al OneDrive antiguo.

1. En OneDrive, en Configuración > Cuenta, seleccione «Desvincular este equipo».
2. Cambie el nombre de la carpeta local `OneDrive - <Firma>`, p. ej., a `OneDrive - <Firma>_alt`.
3. En el Administrador de credenciales de Windows, elimine las entradas `OneDrive Cached Credential`.
4. Inicie sesión con la cuenta nueva y espere a que termine la sincronización.
5. Copie de vuelta desde la carpeta `_alt` únicamente los archivos que falten en el nuevo OneDrive y elimine la carpeta después.

Si el cliente permanece en un estado incorrecto, este comando lo restablece sin eliminar archivos:

```powershell
& "$env:LOCALAPPDATA\Microsoft\OneDrive\OneDrive.exe" /reset
```

En caso de cambio de UPN, este paso no suele ser necesario; el cliente cambia por sí mismo a la nueva URL. Normalmente basta con reiniciar la aplicación de sincronización.

## Ampliar la retención de OneDrives eliminados

La retención predeterminada de 30 días suele ser demasiado corta para reincorporaciones. Puede ampliarse hasta 3650 días, en el Centro de administración de SharePoint, en Configuración > Retención de OneDrive, o mediante PowerShell:

```powershell
Set-SPOTenant -OrphanedPersonalSitesRetentionPeriod 365
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-OrphanedPersonalSitesRetentionPeriod` | días durante los que un OneDrive se conserva tras eliminar la cuenta; de 30 a 3650 |

</details>

La configuración también se aplica a cuentas que ya se hayan eliminado y sigan en retención. Las directivas de retención y las retenciones legales de Microsoft Purview tienen prioridad sobre esta configuración.

## Lista de comprobación para baja y reincorporación

| Paso | Baja | Reincorporación |
|---|---|---|
| Cuenta | Bloquear el inicio de sesión, revocar sesiones, no eliminar | Activar la misma cuenta |
| Híbrido | Desactivar la cuenta de AD, mantenerla en la OU sincronizada | Activar la cuenta de AD |
| Licencia | Retirarla o conservarla para un regreso previsible | Asignarla |
| OneDrive | Configurar acceso para la persona superior, transferir datos importantes | Comprobar si la URL es accesible sin sufijo |
| Buzón | Convertirlo en buzón compartido o reenviar | Volver a convertirlo |
| Cuenta eliminada | | Restaurarla en un plazo de 30 días, no crear una nueva |
| Cuenta nueva inevitable | | Restaurar y copiar el OneDrive antiguo, diagnóstico Site User Mismatch, limpiar el cliente de sincronización |
| Cambio de nombre | | Cambiar el nombre para mostrar y SMTP; UPN solo si es necesario y, en tal caso, volver a compartir enlaces |

## Fuentes

1.  [Microsoft Learn: How UPN changes affect the OneDrive URL and OneDrive features](https://learn.microsoft.com/en-us/sharepoint/upn-changes): Efectos de un cambio de UPN en la URL de OneDrive, el cliente de sincronización, OneNote, Teams y los recursos compartidos, con una solución alternativa para la aplicación OneDrive en Teams.

2.  [Microsoft Learn: Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/sharing-and-permissions/fix-site-user-id-mismatch): Causa y síntomas de la discrepancia de ID tras crear una cuenta nueva, ejecución del diagnóstico Site User Mismatch.

3.  [Microsoft Learn: Restore or remove a recently deleted user](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore): Período de eliminación temporal de 30 días y restauración de usuarios eliminados en Microsoft Entra.

4.  [Microsoft Learn: Restore a deleted OneDrive](https://learn.microsoft.com/en-us/sharepoint/restore-deleted-onedrive): Restauración de OneDrives eliminados con `Get-SPODeletedSite` y `Restore-SPODeletedSite`.

5.  [Microsoft Learn: Set the OneDrive retention for deleted users](https://learn.microsoft.com/en-us/sharepoint/set-retention): Retención de OneDrives eliminados, 30 días de forma predeterminada y configurable hasta 3650 días.

6.  [Microsoft Learn: Manage unlicensed OneDrive user accounts](https://learn.microsoft.com/en-us/sharepoint/unlicensed-onedrive-accounts): Solo lectura tras 60 días y archivado tras 93 días sin licencia, comportamiento con y sin facturación.

7.  [Microsoft Learn: Microsoft Entra Connect: When you have an existing tenant](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-existing-tenant): Soft Match y Hard Match mediante `sourceAnchor` y `mS-DS-ConsistencyGuid`, restricciones desde julio de 2026.

8.  [Microsoft Learn: Clear the Teams client cache](https://learn.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache): Ruta de caché del nuevo cliente de Teams e indicaciones sobre cuándo no conviene vaciarla.
