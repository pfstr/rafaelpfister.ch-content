---
title: "Restauración de EDB de Exchange con Ontrack PowerControls"
navTitle: "Restauración de EDB con PowerControls"
description: "Restaure correos individuales, carpetas o buzones completos desde una EDB de Exchange sin montar la base de datos: proporcione los archivos, abra la EDB, conecte el destino (Exchange, Exchange Online, PST), restaure y exporte."
date: "2026-11-27"
kategorie: "Exchange On-Premises / Híbrido"
timeToRead: "12 min de lectura"
themen:
  - exchange-onprem-hybrid
  - microsoft-365-exchange
hauptthema: "exchange-onprem-hybrid"
produkte:
  - "exchange-on-premises"
  - "exchange-online"
protokolle:
  - "backup-dr"
  - "powershell"
slug: "restauracion-de-edb-de-exchange-con-ontrack-powercontrols"
translationId: "article-ed21bfa955fa52d2"
draft: false
translationOf: ontrack-powercontrols-exchange-edb-restore
url: https://rafaelpfister.ch/es/blog/restauracion-de-edb-de-exchange-con-ontrack-powercontrols
translationSourceHash: 6ba235adbad255372d3dcc4f02c8e1fbee0ae03f6cd2ce4bb749cec5fa35261e
translationModel: gpt-5.6-terra
translatedAt: 2026-11-27T15:00:45.717Z
translationReview: automatic
---

Resumen: Ontrack PowerControls abre una base de datos de Exchange (`.edb`) directamente como archivo, sin servidor Exchange y sin montaje. Los buzones, las carpetas y los elementos individuales se pueden buscar y volver a escribir mediante copiar y pegar en un buzón de Exchange, un buzón de Exchange Online o un archivo PST. La guía se refiere a PowerControls 9.6.4 (octubre de 2025), la primera versión compatible con Exchange Server SE, Outlook 2024 y Windows Server 2025.

## Cuándo usar PowerControls en lugar de Recovery Database

Exchange incluye su propio método con Recovery Database (RDB): restaurar la base de datos desde la copia de seguridad, montarla como RDB y copiarla a un buzón de producción con `New-MailboxRestoreRequest`. Esto requiere un servidor Exchange con la versión adecuada, suficiente espacio de almacenamiento en el servidor de buzones y una base de datos coherente.

PowerControls es la mejor opción en estos casos:

- **Ya no hay un Exchange adecuado disponible:** La base de datos procede de una versión retirada, por ejemplo de una copia de seguridad de archivo de Exchange 2010, y el entorno ahora funciona con Exchange Server SE o Exchange Online.
- **Búsqueda granular:** Se busca un correo específico en varios buzones o en varios estados de copia de seguridad, con filtro por asunto, contenido, adjunto y fecha.
- **Exportación en lugar de restauración:** Los resultados deben entregarse como PST o MSG a abogados, auditoría o al usuario, no volver al buzón.
- **Restauración en Exchange Online:** La EDB solo existe desde el periodo On-Premises y el buzón ya se ha migrado.

PowerControls no modifica la `.edb` ni sus archivos de registro asociados. Al abrirla por primera vez, solo crea archivos de índice (`.idx`, `.dat`) en la ruta temporal.

## Requisitos

| Punto | Requisito |
|---|---|
| Versión | PowerControls 9.6.4 para Exchange Server SE como origen o destino |
| Equipo de restauración | Cliente Windows o Windows Server con Outlook (Outlook 2016 y posteriores solo se conectan mediante Autodiscover) |
| Licencia | La versión de prueba dura 30 días. Abre orígenes y destinos, busca, comprueba y crea informes, pero no copia ni exporta |
| Permisos de Exchange On-Premises | Full Access en cada buzón de destino en el que se restaure |
| Permisos para crear buzones | Permisos de AD para crear buzones y las Exchange Management Tools en la misma versión y CU que el servidor de destino |
| Permisos de Exchange Online | Registro de aplicación en Entra ID con `full_access_as_app` (EWS); consulte la sección Exchange Online |
| Espacio de almacenamiento | Espacio para la copia de la EDB más archivos de índice temporales del orden de magnitud de los archivos de registro |

La lista completa de sistemas operativos, versiones de Outlook y versiones de Exchange compatibles figura en el archivo Readme del paquete de instalación.

### Comprobar la versión antes de abrir

Compruebe en **Help > About** qué versión de PowerControls está instalada y compárela con la compilación de los servidores Exchange de los que procede la base de datos:

```powershell
Get-ExchangeServer | Format-Table Name, AdminDisplayVersion -AutoSize
```

| Compilación | Versión | PowerControls |
|---|---|---|
| `15.2.1544` e inferiores | Exchange 2019 CU14 y anteriores | desde 9.2 |
| `15.2.1748` | Exchange 2019 CU15 (febrero de 2025) | posterior a 9.6.2 |
| `15.2.2562` y superiores | Exchange Server SE | 9.6.4 |

Si PowerControls muestra la estructura de carpetas después de abrirla, pero no hay elementos en ninguna carpeta, una versión demasiado antigua de PowerControls es la primera causa que debe descartar.

### Instalar una actualización

PowerControls no tiene una función de actualización integrada. La nueva versión se instala sobre la existente:

1. Solicite el paquete de instalación al soporte de Ontrack con el número de licencia de **Help > About > License Info**. Alternativamente, se recibe por correo electrónico a través del formulario de prueba del sitio web de Ontrack. La versión de prueba y la completa son el mismo paquete; la diferencia la determina el archivo de licencia.
2. Cierre los orígenes y destinos abiertos con **Close Store** y salga de PowerControls. Guarde una copia del archivo de licencia.
3. Ejecute el instalador como administrador.
4. Compruebe la versión y la licencia en **Help > About**. Si PowerControls se ejecuta después como Free Trial, vuelva a importar el archivo de licencia.
5. Elimine los archivos `.idx` y `.dat` antiguos de la ruta temporal para que la nueva versión reconstruya el índice.

Si utiliza Ontrack Administrative Server (OAS) para la gestión de permisos o auditoría, antes de actualizar a 9.6.4 debe actualizar primero OAS a 9.6.3.

## Proporcionar los archivos de la base de datos

Primero, los archivos de la base de datos deben estar disponibles como archivos. En una copia de seguridad de imagen o VSS (Veeam, Rubrik, Windows Server Backup, Datto), restaure los archivos mediante una restauración a nivel de archivo en un directorio de trabajo o monte la instantánea como volumen en el equipo de restauración. Una instantánea montada suele ser de solo lectura. Esto es suficiente porque PowerControls no modifica la EDB ni los registros; la ruta temporal debe entonces estar en una unidad con permisos de escritura. En las copias de seguridad clásicas de cinta y de agente (Backup Exec, NetBackup, Commvault, Data Protector, NetWorker, IBM TSM, Arcserve), Ontrack ExtractWizard, con licencia independiente, extrae la EDB directamente del conjunto de copia de seguridad.

Coloque los archivos de este modo:

```text
D:\Restore\DB01\DB01.edb
D:\Restore\DB01\Logs\E00.chk
D:\Restore\DB01\Logs\E00*.log
D:\Restore\Temp\
```

- `.edb` en un directorio, `.log` y `.chk` en un segundo directorio. Ambos directorios pueden ser distintos.
- Los archivos de registro no son imprescindibles, pero sin ellos faltan transacciones que todavía no se habían escrito en la EDB en el momento de la copia de seguridad. Según el estado de la base de datos, PowerControls indicará entonces errores de corrupción.
- Configure la ruta temporal en un volumen con suficiente espacio libre, no en la unidad del sistema. Desde Exchange 2007, cada archivo de registro tiene un tamaño de 1 MB; 3000 registros requieren, por tanto, unos 3 GB en la ruta temporal.

Si la base de datos procede de una DAG, el directorio de registros contiene otros subdirectorios además de los registros actuales. Para PowerControls solo cuenta el directorio principal con `E00.chk` y los archivos `E00*.log`:

| Contenido | Significado | Para PowerControls |
|---|---|---|
| `E00.chk`, `E00*.log` en el directorio principal | Archivos de punto de control y de registro actuales | Seleccione este directorio |
| `*.jrs` en el directorio principal | Registros de reserva del motor de base de datos | No son necesarios, pero no interfieren |
| `IgnoredLogs` | Registros de una copia pasiva descartados por el servicio de replicación | No seleccionar |
| `<Zeitstempel>E00OutOfDate` | Registros antiguos tras un reseed o un flujo de registros divergente | No seleccionar |
| `incseedInspect` | Directorio de trabajo del reseed incremental | No seleccionar |

Un recuento por extensión de archivo muestra si el directorio principal contiene los archivos esperados:

```powershell
Get-ChildItem "D:\Restore\DB01\Logs" -File |
  Group-Object Extension | Select-Object Name, Count
```

Puede comprobar previamente el estado de la base de datos con `eseutil`. `eseutil.exe` se encuentra en el directorio `Bin` de cada instalación de Exchange:

```powershell
eseutil /mh "D:\Restore\DB01\DB01.edb"
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `/m` | Modo de volcado de archivo: lee metadatos del archivo sin modificarlo |
| `h` | Muestra la cabecera de la base de datos, incluidos `State` y `Log Required` |
| `"D:\…\DB01.edb"` | Ruta al archivo de base de datos |

</details>

`State: Clean Shutdown` significa que la base de datos es coherente sin archivos de registro. En `Dirty Shutdown`, `Log Required` indica el rango de archivos de registro que todavía deben reproducirse. Esos registros deben colocarse en el directorio de registros. PowerControls los reproduce por sí mismo al abrir la base de datos. No es necesario ejecutar `eseutil /r` ni `eseutil /p` en la base de datos. No ejecute nunca `eseutil /p` en la única copia: la reparación completa elimina definitivamente las páginas dañadas.

## Abrir la EDB como origen

Al iniciarse, PowerControls abre Data Wizard. Alternativamente, inícielo mediante **File > Use Wizard** o abra el origen directamente mediante **File > Open Source**.

1. En la página **Source Selection**, en **Select Source**, seleccione **EDB File (\*.edb)**.
2. En **EDB Path (\*.edb)**, seleccione el archivo de base de datos.
3. En **Log File Path (\*.log, \*.pat, \*.chk)**, indique el directorio de registros. PowerControls configura automáticamente este campo con el directorio de la EDB después de seleccionar la EDB, incluso si los registros están en otro lugar. Por ello, rellene el campo después de seleccionar la EDB y compruébelo antes de pulsar **Next**. El cuadro de diálogo **Browse For Folder** solo muestra directorios, no archivos `.chk` ni `.log`; seleccione el directorio en el que se encuentran. También puede pegar la ruta directamente en el campo.
4. En **Temporary File Path (\*.idx, \*.dat, \*.lkp)**, indique el directorio temporal preparado.
5. Opcionalmente, limite la visualización en **Mailbox Criteria** a determinados buzones. En bases de datos con muchos buzones, esto acelera el trabajo posterior.
6. Seleccione **Next**.

En la página **Now Processing Data File**, PowerControls procesa la base de datos en tres pasos:

1. Preescaneo de los archivos de registro (comprobación de integridad)
2. Reproducción de los archivos de registro
3. Hashing de la EDB (creación de la jerarquía de carpetas)

Si aparece el mensaje **No log files found**, el campo **Log File Path** normalmente todavía contiene el directorio de la EDB. En ese caso, cancele con **Cancel** y corrija la ruta. Con **OK**, PowerControls abre la base de datos sin registros; en una base de datos con estado `Dirty Shutdown` faltarán entonces las últimas transacciones anteriores a la copia de seguridad. Con `Clean Shutdown`, puede pulsar **OK** sin riesgo.

Si los archivos de registro están dañados o faltan, PowerControls también ofrece continuar sin ellos. Esto sirve para una primera revisión. Para una restauración completa, es mejor obtener los registros que faltan de la copia de seguridad. La próxima vez que abra la misma EDB, PowerControls utilizará los archivos de índice ya creados, por lo que el proceso será considerablemente más rápido.

## Conectar el destino

Después del origen, el asistente pregunta por el destino en la página **Target Selection**. Posteriormente, puede añadir destinos mediante **File > Open\Create Target**. Las áreas de origen y destino pueden contener varias bases de datos, archivos PST y buzones al mismo tiempo.

| Destino | Uso |
|---|---|
| **Outlook Data File (\*.pst)** | Exportación para el usuario, auditoría o importación en Exchange Online |
| **Single Mailbox (on-premise)** | Restauración en un único buzón de Exchange On-Premises |
| **All Mailboxes (on-premise)** | Restauración de varios o todos los buzones de una organización, opcionalmente con creación de buzones |
| **Specified Mailboxes (on-premise)** | Como el anterior, filtrado por Hosted Organization o Address Book Policy |
| **Single Mailbox (Office 365)** | Restauración en un buzón de Exchange Online mediante EWS con autenticación moderna |

### Exchange On-Premises

Para **Single Mailbox (on-premise)**, introduzca la dirección de correo electrónico completa del buzón de destino y mantenga activada **Connect using Autodiscover**. Desde Exchange 2013, ya no es posible el acceso RPC directo: PowerControls se conecta mediante Outlook Anywhere o MAPI over HTTP con la configuración de Autodiscover. Si el equipo de restauración no es miembro del dominio, PowerControls solicitará el nombre de usuario, la contraseña y el dominio de una cuenta con acceso completo al buzón de destino.

Para **All Mailboxes (on-premise)**, indique un controlador de dominio y cualquier servidor Exchange a partir de la versión 2013, o deje vacío el nombre del servidor. PowerControls abre todos los buzones que figuran en AD del DC indicado y a los que puede acceder la cuenta autenticada.

La cuenta de restauración necesita Full Access en cada buzón de destino. Para una restauración temporal, puede asignar el permiso de forma específica y eliminarlo después:

```powershell
$recht = @{
  Identity     = "anna.muster@example.com"
  User         = "EXAMPLE\svc-restore"
  AccessRights = "FullAccess"
  AutoMapping  = $false
}
Add-MailboxPermission @recht
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-Identity` | Buzón de destino en el que se restaura |
| `-User` | Cuenta con la que se ejecuta PowerControls |
| `-AccessRights FullAccess` | Acceso completo al buzón, requerido por PowerControls para las operaciones de copia |
| `-AutoMapping $false` | Evita que Outlook agregue automáticamente el buzón a la cuenta de restauración |

</details>

Después de la restauración, elimine el permiso con `Remove-MailboxPermission` y los mismos valores para `Identity`, `User` y `AccessRights`.

### Exchange Online

Para **Single Mailbox (Office 365)**, PowerControls se conecta a través de Exchange Web Services (EWS) con OAuth. Para ello se requiere un registro de aplicación en Entra ID:

1. En el Entra Admin Center, cree un nuevo registro en **App registrations**, por ejemplo `PowerControls-Restore`.
2. En **Authentication**, añada la plataforma **Mobile and desktop applications** con la URI de redirección `https://login.microsoftonline.com/common/oauth2/nativeclient`.
3. En **API permissions**, añada el permiso de aplicación **Office 365 Exchange Online > full_access_as_app** y conceda el consentimiento de administrador.
4. En **Certificates & secrets**, cree un secreto de cliente con una vigencia corta.
5. Introduzca el valor de **Application (client) ID**, **Directory (tenant) ID** y el secreto en PowerControls, en **Client ID**, **Tenant ID** y **Client Secret**.

`full_access_as_app` permite a la aplicación acceder a todos los buzones del tenant. Restrinja el acceso mediante una Application Access Policy a un grupo de seguridad habilitado para correo que solo contenga los buzones de destino:

```powershell
$policy = @{
  AppId              = "<Application-ID>"
  PolicyScopeGroupId = "restore-ziele@example.com"
  AccessRight        = "RestrictAccess"
  Description        = "PowerControls Restore"
}
New-ApplicationAccessPolicy @policy
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-AppId` | Application (client) ID del registro de aplicación |
| `-PolicyScopeGroupId` | Grupo de seguridad habilitado para correo con los buzones de destino permitidos |
| `-AccessRight RestrictAccess` | La aplicación solo puede acceder a los buzones de este grupo |
| `-Description` | Texto libre para documentación |

</details>

Con `Test-ApplicationAccessPolicy -AppId "<Application-ID>" -Identity "anna.muster@example.com"` compruebe si se aplica la directiva. Tras completar la restauración, elimine el secreto de cliente o todo el registro de aplicación.

#### Tener en cuenta la desactivación de EWS en Exchange Online

Microsoft está desactivando EWS en Exchange Online de forma gradual. Desde el 10 de octubre de 2026, en los tenants con `EWSEnabled = True` se aplica lo siguiente: solo las aplicaciones cuyo ID esté en `EwsAllowedAppIDs` pueden utilizar EWS. Si el ID de aplicación de PowerControls no figura en esta lista, fallará la conexión con el destino de Office 365. El cambio no surtirá efecto hasta transcurridas 24 horas.

La lista no se puede ampliar de forma incremental. `Set-OrganizationConfig` sobrescribe todo el valor. Por ello, primero lea la lista existente y vuelva a escribirla con el valor añadido:

```powershell
$aktuell = Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy |
  Select-Object -ExpandProperty EwsAllowedAppIDs
$neu = "<Application-ID>"
$liste = @($aktuell, $neu) | Where-Object { $_ }
Set-OrganizationConfig -EwsAllowedAppIDs ($liste -join ",")
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-RetrieveEwsOperationAccessPolicy` | Lee también la configuración de acceso EWS, incluido `EwsAllowedAppIDs` |
| `-ExpandProperty EwsAllowedAppIDs` | Devuelve la lista existente como valor en lugar de como objeto |
| `Where-Object { $_ }` | Elimina una entrada vacía si aún no existe una lista |
| `-EwsAllowedAppIDs` | Establece la lista completa de ID de aplicaciones permitidos, separada por comas |

</details>

Según Message Center MC1485116, la desactivación debe completarse a principios de julio de 2027. Después, la restauración directa en Exchange Online mediante EWS ya no será posible, salvo que Ontrack proporcione para entonces una conexión basada en Graph. La alternativa seguirá siendo la vía PST: exportar a un PST en PowerControls e importar el PST al buzón mediante Purview Import o Outlook.

## Buscar elementos

Para correos individuales, la búsqueda es más rápida que explorar las carpetas. Seleccione la base de datos, un buzón o una carpeta en el área de origen y abra la búsqueda mediante **Search** en la barra de herramientas. La ventana **Find in Source** ofrece:

- **Search for words** y **Exclude words** para términos de búsqueda y exclusiones
- **Search In** con **Message Subject**, **Message Body**, **Attachment File Name(s)** y **Attachment Text**
- Filtro de fecha por **Received**, **Sent** o **Due**, con **After** y **Before**

Copie los elementos encontrados directamente desde la lista de resultados. En **Edit > Preferences > General**, **Check for duplicate messages during search** suprime los resultados duplicados de varios orígenes. La opción ralentiza la búsqueda.

## Restaurar

La restauración propiamente dicha consiste en copiar y pegar del área de origen al área de destino. La elección entre **Paste** y **Paste Special** es decisiva:

| Se copia | Pegar con | Resultado |
|---|---|---|
| Correos individuales | **Paste** (`Ctrl+V`) | Los correos se pegan sin subcarpetas en la carpeta de destino seleccionada |
| Correos individuales | **Paste Special** (`Ctrl+Y`) | La estructura de carpetas original se reproduce en el destino |
| Carpeta, buzón o EDB completa | **Paste** o arrastrar y soltar | La estructura de carpetas siempre se conserva |

Para los resultados de **Find in Source**, utilice siempre **Paste Special**: los resultados suelen proceder de distintas carpetas y, sin Paste Special, se pierde la asignación.

Escenarios habituales:

- **Recuperar una carpeta eliminada de un usuario:** Copie la carpeta en el área de origen y péguela en el área de destino en el buzón o en una subcarpeta como `Restore 2026-11-27`.
- **Restaurar un buzón completo:** Copie el buzón en el área de origen y péguelo en el buzón de destino. PowerControls crea una carpeta con el nombre del buzón si no existe.
- **Volver a escribir una base de datos completa:** Arrastre la EDB al nodo raíz de Exchange del destino. PowerControls asigna los buzones según sus nombres. Con **Allow mailbox creation during copy** en **Edit > Preferences > Target Options**, crea los buzones que faltan; sin esta opción, los omite.

Se recomienda una carpeta de restauración propia en el buzón de destino: el usuario ve claramente qué elementos proceden de la copia de seguridad y se evitan duplicados en la bandeja de entrada. Si se copia la carpeta `Recoverable Items`, PowerControls la renombra con la fecha, por ejemplo `Recoverable Items (27.11.2026)`.

Después de cada operación de copia, se abre la ventana **Copy Progress** con el número de elementos, errores y los buzones a los que la conexión fue posible o falló. En una restauración al nodo raíz del servidor, PowerControls procesa un buzón tras otro. Solo esta ventana muestra si se han transferido todos los buzones. Guarde el informe mediante **Save** para la documentación.

Con **Check for duplicate messages during copy and export** en la configuración general, PowerControls omite los correos que ya están presentes en la carpeta de destino. Esto es útil para restauraciones repetidas en la misma carpeta, pero ralentiza la operación de copia.

## Exportar a PST

Para entregas fuera de Exchange, la exportación es la función adecuada. Haga clic con el botón derecho en el buzón o la carpeta y seleccione **Export**. En la ventana **Export Mailbox** o **Export Folder**, seleccione PST, MSG o TXT en **Format** y, si es necesario, **Export Subfolders**.

- Active la opción **Create Unicode PSTs** en **Edit > Preferences > Target Options**. Los PST antiguos en formato ANSI están limitados a 2 GB.
- **Limit maximum PST file size** divide automáticamente las exportaciones grandes en varios archivos (`_001.pst`, `_002.pst` y así sucesivamente). Esto resulta útil para la posterior importación en Exchange Online.
- En los PST ANSI, PowerControls crea automáticamente carpetas sucesivas como `Inbox (1)` a partir de 16 383 elementos por carpeta.

Si Outlook informa «File access is denied» al abrir el PST exportado, Outlook no tiene acceso de escritura al archivo. Outlook también lo requiere solo para leer. Causas frecuentes:

- **El PST sigue abierto en PowerControls.** PowerControls mantiene abiertos los PST de destino mediante MAPI hasta que se cierran con **Close Store** o se sale del programa.
- **PowerControls se ejecutó con otra cuenta.** El archivo pertenece entonces a esa cuenta. Compruebe con `icacls` y conceda permisos de modificación al usuario de Outlook.
- **Atributo de solo lectura.** Elimínelo con `attrib -R <Datei>`.

```powershell
icacls "D:\Restore\anna.pst"
icacls "D:\Restore" /grant "EXAMPLE\anna.muster:(OI)(CI)M" /T
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `icacls <Datei>` | Muestra los permisos del archivo |
| `/grant "<Konto>:…"` | Concede permisos adicionales a la cuenta |
| `(OI)(CI)` | Herencia en archivos (Object Inherit) y subcarpetas (Container Inherit) |
| `M` | Modificar (Modify): leer, escribir, eliminar |
| `/T` | Aplicar a todos los archivos y subcarpetas existentes |

</details>

Si el destino ya es un buzón, ahórrese el paso intermedio por el PST: copie las carpetas directamente desde el origen al buzón de destino, como se describe en la sección Restaurar.

## Línea de comandos

Las exportaciones recurrentes o de gran tamaño se pueden ejecutar mediante la línea de comandos. El siguiente ejemplo copia la bandeja de entrada de un buzón, incluidas las subcarpetas, a un PST y escribe un informe:

```powershell
$argumente = @(
  "-copy", "-r", "-o", "D:\Restore\report.txt"
  "D:\Restore\DB01\DB01.edb"
  "-l", "D:\Restore\DB01\Logs"
  "-t", "D:\Restore\Temp"
  "anna.muster\Inbox"
  "D:\Restore\anna.pst", '$ROOT'
)
powercontrols @argumente
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-copy` | Operación de copia (alternativas: `-export`, `-list`, `-integ`) |
| `-r` | Incluir subcarpetas |
| `-o D:\Restore\report.txt` | Archivo de informe; si existe, PowerControls añade el resultado |
| `D:\Restore\DB01\DB01.edb` | Base de datos de origen |
| `-l D:\Restore\DB01\Logs` | Directorio de archivos de registro |
| `-t D:\Restore\Temp` | Ruta temporal para archivos de índice |
| `"anna.muster\Inbox"` | Ruta de origen: buzón (nombre para mostrar o UPN) y carpeta |
| `D:\Restore\anna.pst` | Destino: archivo PST o `Server;Postfach` |
| `$ROOT` | Carpeta de destino: raíz del destino |

</details>

Con `-d:received -a:<mm/dd/yyyy> -b:<mm/dd/yyyy>` limite la operación a un periodo; con `-list` muestre previamente los buzones de la base de datos. La sintaxis completa se muestra con `powercontrols -h`.

## Después de la restauración

- Guarde el informe de **Copy Progress** o de la línea de comandos.
- Elimine los permisos Full Access y la Application Access Policy, y borre el secreto de cliente.
- Elimine los archivos de índice temporales y la copia de trabajo de la EDB. La copia contiene todos los correos de todos los buzones de la base de datos.
- En Exchange Online, vuelva a eliminar el ID de aplicación de `EwsAllowedAppIDs` si PowerControls no se utiliza regularmente.

## Fuentes

1.  [Ontrack PowerControls for Exchange User Guide (PDF)](https://download.ontrack.com/downloads/OPCEX_Manual.pdf): Manual con Data Wizard, tipos de destino, reglas de copiar y pegar, límites de PST, línea de comandos y configuración EWS para Office 365.

2.  [Ontrack: PowerControls Current Version](https://ontrack.com/en-us/powercontrols/versions): Versión actual con acceso al paquete de instalación mediante el formulario de prueba.

3.  [Ontrack ExtractWizard Readme (PDF)](https://download.ontrack.com/downloads/OPCEW_Readme.pdf): Formatos de copia de seguridad compatibles y orden de actualización con Ontrack Administrative Server.

4.  [Ontrack: PowerControls Version Documentation](https://www.ontrack.com/en-us/blog/powercontrols-version): Historial de versiones; 9.6.4 del 9 de octubre de 2025 con Exchange Server SE, Outlook 2024 y Windows Server 2025.

5.  [Ontrack: PowerControls for Exchange](https://www.ontrack.com/en-us/powercontrols/exchange): Página de producto con formatos de copia de seguridad compatibles para ExtractWizard y PowerPacks.

6.  [Microsoft Learn: Recovery databases in Exchange Server](https://learn.microsoft.com/en-us/exchange/high-availability/disaster-recovery/recovery-databases): El método de Microsoft con Recovery Database y `New-MailboxRestoreRequest`.

7.  [Microsoft Learn: Eseutil (Technical Reference)](https://learn.microsoft.com/en-us/previous-versions/tn-archive/bb123872(v=exchg.65)): Referencia archivada de `eseutil /mh`, `/r` y `/p`; los modificadores siguen siendo válidos sin cambios para las versiones actuales.

8.  [Microsoft Learn: Limiting application permissions to specific Exchange Online mailboxes](https://learn.microsoft.com/en-us/graph/auth-limit-mailbox-access): Application Access Policy para Graph y EWS.

9.  [Exchange Team Blog: Introducing EWSAllowedAppIDs](https://techcommunity.microsoft.com/blog/exchange/introducing-ewsallowedappids-preparing-final-phase-ews-retirement/4529471): Lista de permitidos para aplicaciones EWS y sintaxis para añadir entradas existentes.

10.  [MC1485116: EWS enforcement update for EWSAllowedAppIDs](https://mc.merill.net/message/MC1485116): Obligación de lista de permitidos desde el 10 de octubre de 2026 y calendario hasta julio de 2027.
