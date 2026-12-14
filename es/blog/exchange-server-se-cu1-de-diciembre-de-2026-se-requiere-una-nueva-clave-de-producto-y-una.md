---
title: "Exchange Server SE CU1 de diciembre de 2026: se requiere una nueva clave de producto y actualización de seguridad"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 y la actualización de seguridad KB5133456 se publicaron el 10 de diciembre de 2026. CU1 introduce, entre otras cosas, una nueva clave de producto; posteriormente debe instalarse la SU, que corrige 13 vulnerabilidades indicadas en la Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "10 min de lectura"
themen:
  - exchange-updates
  - exchange-onprem-hybrid
  - sicherheitsluecken
produkte:
  - "exchange-updates"
protokolle:
  - "releases"
  - "powershell"
  - "haertung"
slug: "exchange-server-se-cu1-de-diciembre-de-2026-se-requiere-una-nueva-clave-de-producto-y-una"
translationId: article-08b353519fc8cb25
translationOf: exchange-se-cu1-dezember-2026
translationSourceHash: 13ff91998db8479dea6ee8f2a8b7e384149e1ca23198861147e0418850c63b7e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T10:54:44.946Z
translationReview: automatic
aktualisiert: 2026-12-11
url: https://rafaelpfister.ch/es/blog/exchange-server-se-cu1-de-diciembre-de-2026-se-requiere-una-nueva-clave-de-producto-y-una
---

# Exchange Server SE CU1 de diciembre de 2026: se requiere una nueva clave de producto y actualización de seguridad

Microsoft publicó el 10 de diciembre de 2026 la actualización acumulativa 1 (CU1) para Exchange Server SE, así como la actualización de seguridad KB5133456. La Security Update Guide indica 13 vulnerabilidades corregidas en esta versión; ninguna de ellas era conocida públicamente de antemano ni está siendo explotada activamente. La particularidad de esta fecha: CU1 por sí sola no protege frente a estas vulnerabilidades; tras actualizar a CU1 también es necesaria la actualización de seguridad.

## Para qué versiones de Exchange está disponible la actualización

El 10 de diciembre de 2026 están disponibles las siguientes compilaciones para Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, compilación 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, compilación 15.02.2956.4 (15.02.2956.004).

Puede comparar su versión con la lista de [números de compilación de Exchange](/tools/exchange-builds).

Exchange Server 2016 y Exchange Server 2019 ya no reciben actualizaciones; el programa ESU de período 2 ha finalizado. Microsoft considera que ambas versiones son permanentemente vulnerables y recomienda Exchange Server SE para instalaciones locales.

## Resumen de las vulnerabilidades

| CVE | Tipo | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Elevation of Privilege | 8.8 |
| CVE-2026-118158 | Remote Code Execution | 9.8 |
| CVE-2026-132569 | Remote Code Execution | 8.1 |
| CVE-2026-132570 | Elevation of Privilege | 6.5 |
| CVE-2026-132571 | Information Disclosure | 5.9 |
| CVE-2026-132572 | Remote Code Execution | 8.1 |
| CVE-2026-132573 | Spoofing | 9.3 |
| CVE-2026-132575 | Remote Code Execution | 9.8 |
| CVE-2026-132576 | Elevation of Privilege | 6.5 |
| CVE-2026-132577 | Denial of Service | 7.5 |
| CVE-2026-132578 | Spoofing | 7.4 |
| CVE-2026-139917 | Elevation of Privilege | 7.4 |
| CVE-2026-139921 | Elevation of Privilege | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) y [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) son vulnerabilidades críticas de ejecución remota de código con CVSS 9.8. Microsoft indica para ambas un error use-after-free (CWE-416), mediante el cual un atacante no autenticado puede ejecutar código a través de la red.

En [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569), Microsoft considera más probable la explotación en la versión actual del software. La vulnerabilidad tiene CVSS 8.1 y se basa en un desbordamiento de búfer basado en heap (CWE-122). Según las preguntas frecuentes, un atacante no autenticado puede enviar un archivo adjunto de correo electrónico manipulado a un servidor afectado y ejecutar código en él sin interacción del usuario.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) es una vulnerabilidad de elevación de privilegios con CVSS 8.8. Microsoft describe una autorización incorrecta (CWE-863), mediante la cual un atacante autenticado puede elevar sus privilegios a través de la red. Para los 13 CVE, Microsoft no informa ni de divulgación pública ni de explotación activa.

## Instalar CU1 y la actualización de seguridad en el orden correcto

CU1 incorpora correcciones para problemas no relacionados con la seguridad y nuevas funciones. Microsoft menciona, entre otras, correcciones para resultados de búsqueda de eDiscovery incorrectos, el descifrado de mensajes IRM tras activar UseMSIPC, la configuración de certificados de POP e IMAP después de una actualización y un fallo de replicación de Active Directory en Exchange SE PrepareSchema en un maestro de esquema de Windows Server 2025.

Con CU1 también cambian los requisitos y las licencias. CU1 requiere .NET Framework, Visual C++ 14 Redistributable e IIS URL Rewrite; UCMA y los redistribuibles de Visual C++ 2012 y 2013 ya no son necesarios. Según el anuncio del equipo de Exchange, puede eliminar los redistribuibles antiguos después de la actualización, siempre que ningún otro software del servidor los utilice.

### Nueva clave de producto

Exchange SE RTM todavía aceptaba la clave de Exchange 2019. A partir de CU1 se requiere una clave de producto propia de Exchange SE, tanto para cada actualización in situ desde Exchange Server 2019 o Exchange SE RTM con clave Standard o Enterprise como para cada instalación nueva de CU1. Sin una nueva clave, el servidor se ejecuta en modo de evaluación con funcionalidad limitada. Según Microsoft, encontrará la clave de licencia por volumen en el centro de administración de Microsoft 365, en **Billing > Your products > View downloads and keys** (interfaz en alemán: Abrechnung > Ihre Produkte).

Setup solicita la clave tras comprobar correctamente los requisitos previos. En una actualización desatendida, pásela como parámetro:

```powershell
.\Setup.exe /m:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /ProductKey:"<Produktkey>"
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `.\Setup.exe` | Inicia Setup desde el directorio actual. Microsoft exige la ruta completa o el prefijo `.\`; consulte [Instalación y tareas posteriores](#installation-und-nachbereitung). |
| `/m:Upgrade` | Actualiza la instalación existente de Exchange a CU1. |
| `/IAcceptExchangeServerLicenseTerms_DiagnosticDataON` | Acepta los términos de licencia y activa el envío de datos de diagnóstico; con `_DiagnosticDataOFF` permanece desactivado. El modificador antiguo sin complemento ya no funciona desde las CU de septiembre de 2021. |
| `/ProductKey:"<Produktkey>"` | Almacena la nueva clave de Exchange SE. Con `0000-0000-0000-0000-0000` el servidor sigue ejecutándose en modo de evaluación. |

</details>

Según Microsoft, el cambio es único: si un servidor está en CU1 o posterior, no tendrá que volver a introducir la clave en CU posteriores. Microsoft señala una excepción para los servidores utilizados únicamente para la administración híbrida: la actualización in situ no requiere una nueva clave y, en una instalación nueva, puede seleccionar durante Setup el modo de evaluación de 180 días y ejecutar después el Hybrid Configuration Wizard.

### Actualización de seguridad después de CU1

La Security Update Guide responde expresamente a la cuestión de la protección: CU1 sin la SU de diciembre no protege frente a las vulnerabilidades indicadas. Por tanto, instale KB5133456 después de KB5086984. La SU también corrige un problema con información de disponibilidad incorrecta de Microsoft Graph en un entorno híbrido de Exchange SE.

### TLS 1.3, certificados y ActiveSync

CU1 admite TLS 1.3 en Windows Server 2022 y 2025 para todos los protocolos, ahora también para SMTP; Windows Server 2019 no dispone de TLS 1.3. En una instalación nueva de CU1 en estos sistemas operativos, TLS 1.3 está activado de forma predeterminada. Según el equipo de Exchange, una actualización a CU1 no modifica la configuración de TLS existente. Para SMTP, solo TLS 1.3 entrante en el frontend del servidor de buzones se activa automáticamente. Para conexiones salientes, configure `FrontendProxyEnabled` en el conector de envío; para servidores de transporte perimetral se necesita un valor del Registro:

```powershell
# Servidor de buzones: SMTP saliente mediante TLS 1.3
Set-SendConnector "Name des Connectors" -FrontendProxyEnabled $true

# Servidor de transporte perimetral: SMTP mediante TLS 1.3
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ExchangeServer\v15\Diagnostics" -Name "Tls13AdditionalProcesses" -Value "EdgeTransport" -Type String
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `-FrontendProxyEnabled $true` | Dirige los correos salientes del conector mediante el servicio de transporte frontend, que admite TLS 1.3. Esto modifica el flujo de correo; compruebe posteriormente la entrega. |
| `Tls13AdditionalProcesses` = `EdgeTransport` | Activa adicionalmente TLS 1.3 para el proceso de transporte del servidor perimetral. |

</details>

Los certificados ECC están activados de forma predeterminada a partir de CU1; ya no necesita la clave del Registro que ECC requería anteriormente. Microsoft sigue indicando certificados RSA como requisito para Federation Trust, el certificado OAuth de Exchange y, si se configura autenticación basada en reclamaciones de AD FS.

El anuncio del equipo de Exchange también menciona dos novedades menores. Hasta ahora, la duración de los certificados autofirmados estaba fijada en cinco años; con CU1, `New-ExchangeCertificate` recibe los parámetros `-NotBefore` y `-NotAfter`, con los que puede definir usted mismo el inicio y el final de la validez. Además, ahora es posible bloquear clientes de Exchange ActiveSync muy antiguos o no compatibles mediante Setting Override según su versión de cliente. La documentación de ambas funciones aún no estaba disponible el 11 de diciembre de 2026: la referencia del cmdlet todavía no incluye los dos parámetros y la guía vinculada para el bloqueo de EAS aún no se puede consultar. Microsoft advierte en el propio anuncio que la documentación puede estar incompleta en el momento del lanzamiento.

## Problemas conocidos

Los artículos de KB sobre CU1 y la SU no contienen, a fecha de 10 de diciembre de 2026, una sección de problemas conocidos. El anuncio del equipo de Exchange del 8 de diciembre trata únicamente la SU para Exchange SE RTM; a esa fecha no se había documentado un anuncio primario independiente para CU1 y KB5133456.

La vulnerabilidad abierta de OWA CVE-2026-145693 no se ve afectada por la nueva SU. La corrección permanente está prevista para una futura actualización de Exchange SE. Por tanto, la mitigación M2.1.0 sigue siendo necesaria, como se describe en el [artículo sobre las actualizaciones de seguridad de diciembre](/blog/exchange-security-updates-dezember-2026). Los servidores con la mitigación para CVE-2026-42897 ya están mitigados para CVE-2026-145693. La protección no se aplica a accesos a OWA con Internet Explorer o Microsoft Edge en modo Internet Explorer. M2.1.0 debe aparecer en `MitigationsApplied` y no debe figurar en `MitigationsBlocked`.

## Instalación y tareas posteriores

Antes y después de la instalación, compruebe el estado de actualización y otros pasos necesarios con el [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker). Microsoft recomienda reiniciar el servidor antes de instalar una actualización para que las actualizaciones pendientes de Windows se completen por completo. Si es posible, pruebe primero CU1 en un entorno de laboratorio. Para una instalación desatendida, inicie Setup con la ruta completa a `Setup.exe` o, desde el directorio de la CU, con el prefijo `.\`. De lo contrario, según el equipo de Exchange, Setup puede indicar éxito aunque la instalación no se haya completado. Instale CU1 si el servidor aún no está en esta versión y, a continuación, KB5133456. Reinicie el servidor tras finalizar Setup y compruebe que todos los servicios de Exchange se hayan iniciado. Según Microsoft, los servicios desactivados indican una instalación interrumpida. En caso de errores durante o después de la instalación, Microsoft menciona el [script SetupAssist](https://aka.ms/ExSetupAssist).

Según Microsoft, Exchange Online ya está protegido contra las vulnerabilidades corregidas con la SU. No obstante, la SU debe instalarse en servidores Exchange, así como en servidores y estaciones de trabajo con Exchange Management Tools. Si cambia el certificado de autenticación después de instalar una SU, ejecute de nuevo el Hybrid Configuration Wizard. Las actualizaciones de seguridad son acumulativas; Microsoft desaconseja desinstalarlas.

## Procedimiento recomendado

Planifique la actualización a CU1 con la clave de producto requerida y los nuevos requisitos; en Windows Server 2022 y 2025, compruebe además si desea activar TLS 1.3 para SMTP saliente y en servidores perimetrales. A continuación, instale KB5133456 en todos los servidores Exchange SE y sistemas con Exchange Management Tools, compruebe la compilación 15.02.2956.6 y los servicios, y mantenga activa la mitigación M2.1.0. Para Exchange Server 2016 y 2019 es necesaria la migración a Exchange Server SE, ya que estas versiones ya no reciben actualizaciones de seguridad. Exchange SE RTM sigue siendo compatible conforme a la regla N-1 y, según el equipo de Exchange, recibe actualizaciones de seguridad hasta que aparezca la siguiente CU. En cambio, los entornos híbridos y los archivos en la nube para buzones locales requieren siempre la CU más reciente.

## Fuentes

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, problemas no relacionados con la seguridad corregidos y paquete de descarga.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): actualización de seguridad, lista de CVE, corrección híbrida y aviso sobre Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, tipos de vulnerabilidad, evaluaciones de explotación, CWE y preguntas frecuentes sobre los 13 CVE.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): compilaciones de CU1 y CU1 Dec26SU, así como estado de soporte de versiones anteriores.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): nuevos requisitos, licencias, TLS 1.3 y certificados ECC en CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): requisito de clave de producto y excepción para servidores de administración híbrida.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): indicaciones de instalación, Health Checker, Exchange Management Tools y corrección pendiente para CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): mitigación de OWA M2.1.0 que sigue vigente y limitación con clientes de Internet Explorer.

9.  [Released: Exchange Subscription Edition (SE) Cumulative Update 1 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076): anuncio del 10 de diciembre de 2026 con clave de producto, requisitos, TLS 1.3, duración de certificados, bloqueo de clientes EAS, indicaciones de instalación y reglas de soporte.

10. [Exchange Server TLS configuration best practices – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration): compatibilidad de TLS 1.3 por sistema operativo, así como comandos para SMTP saliente y Edge Transport.

11. [Upgrade Exchange to the latest Cumulative Update – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates): sintaxis para actualizaciones desatendidas y modificadores de licencia.
