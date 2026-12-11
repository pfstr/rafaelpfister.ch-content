---
title: "Exchange Server SE CU1 de diciembre de 2026: se requiere una nueva clave de producto y una actualización de seguridad"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 y la actualización de seguridad KB5133456 se publicaron el 10 de diciembre de 2026. CU1 introduce, entre otras cosas, una nueva clave de producto; posteriormente debe instalarse la SU, que corrige 13 vulnerabilidades indicadas en la Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "8 min de lectura"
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
url: https://rafaelpfister.ch/es/blog/exchange-server-se-cu1-de-diciembre-de-2026-se-requiere-una-nueva-clave-de-producto-y-una
translationSourceHash: 2849aa1bae1a84493018d14e2b46df96b8195ac5bcb90fedee01e7b2101c9d5b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T03:20:47.102Z
translationReview: automatic
---

# Exchange Server SE CU1 de diciembre de 2026: se requiere una nueva clave de producto y una actualización de seguridad

Microsoft publicó el 10 de diciembre de 2026 la actualización acumulativa 1 (CU1) para Exchange Server SE, así como la actualización de seguridad KB5133456. La Security Update Guide indica 13 vulnerabilidades corregidas para esta versión; ninguna de ellas se conocía públicamente de antemano ni está siendo explotada activamente. Particularidad de esta fecha: CU1 por sí sola no protege frente a estas vulnerabilidades; tras la actualización a CU1, también es necesaria la actualización de seguridad.

## Para qué versiones de Exchange está disponible la actualización

El 10 de diciembre de 2026 están disponibles las siguientes compilaciones para Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, compilación 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, compilación 15.02.2956.4 (15.02.2956.004).

Puede comparar su versión actual con el resumen de [números de compilación de Exchange](/tools/exchange-builds).

Exchange Server 2016 y Exchange Server 2019 ya no reciben actualizaciones; el programa ESU del período 2 ha finalizado. Microsoft considera que ambas versiones son permanentemente vulnerables y recomienda Exchange Server SE para instalaciones locales.

## Resumen de las vulnerabilidades

| CVE | Tipo | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Elevación de privilegios | 8.8 |
| CVE-2026-118158 | Ejecución remota de código | 9.8 |
| CVE-2026-132569 | Ejecución remota de código | 8.1 |
| CVE-2026-132570 | Elevación de privilegios | 6.5 |
| CVE-2026-132571 | Divulgación de información | 5.9 |
| CVE-2026-132572 | Ejecución remota de código | 8.1 |
| CVE-2026-132573 | Suplantación de identidad | 9.3 |
| CVE-2026-132575 | Ejecución remota de código | 9.8 |
| CVE-2026-132576 | Elevación de privilegios | 6.5 |
| CVE-2026-132577 | Denegación de servicio | 7.5 |
| CVE-2026-132578 | Suplantación de identidad | 7.4 |
| CVE-2026-139917 | Elevación de privilegios | 7.4 |
| CVE-2026-139921 | Elevación de privilegios | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) y [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) son vulnerabilidades críticas de ejecución remota de código con CVSS 9.8. Microsoft indica para ambas un error de use-after-free (CWE-416), mediante el cual un atacante no autenticado puede ejecutar código a través de la red.

En [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569), Microsoft considera más probable la explotación en la versión actual del software. La vulnerabilidad tiene un CVSS de 8.1 y se basa en un desbordamiento de búfer basado en heap (CWE-122). Según las preguntas frecuentes, un atacante no autenticado puede enviar un adjunto de correo electrónico manipulado a un servidor afectado y ejecutar código en el servidor sin interacción del usuario.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) es una vulnerabilidad de elevación de privilegios con CVSS 8.8. Microsoft describe una autorización incorrecta (CWE-863), mediante la cual un atacante autenticado puede elevar sus privilegios a través de la red. Para los 13 CVE, Microsoft no informa ni de divulgación pública ni de explotación activa.

## Instalar CU1 y la actualización de seguridad en el orden correcto

CU1 incluye correcciones para problemas no relacionados con la seguridad y nuevas funciones. Microsoft menciona, entre otras, correcciones para resultados de búsqueda de eDiscovery incorrectos, el descifrado de mensajes IRM tras activar UseMSIPC, la configuración de certificados de POP e IMAP tras una actualización, así como un problema de replicación de Active Directory con Exchange SE PrepareSchema en un maestro de esquema de Windows Server 2025.

Con CU1 también cambian los requisitos y las licencias. CU1 requiere .NET Framework, Visual C++ 14 Redistributable e IIS URL Rewrite; UCMA y los redistribuibles de Visual C++ 2012 y 2013 ya no son necesarios. Al actualizar de Exchange Server 2019 o Exchange SE RTM a CU1, por regla general se requiere una nueva clave de producto de Exchange SE. Microsoft indica una excepción para servidores utilizados únicamente para la administración híbrida. En una instalación nueva para administración híbrida, durante la instalación se puede elegir el modo de evaluación de 180 días y ejecutar después el Hybrid Configuration Wizard.

La Security Update Guide responde expresamente a la cuestión de la protección: CU1 sin la SU de diciembre no protege frente a las vulnerabilidades mencionadas. Por ello, después de KB5086984 instale KB5133456. La SU también corrige un problema con información incorrecta de disponibilidad de Microsoft Graph en un entorno híbrido de Exchange SE.

CU1 admite TLS 1.3 para SMTP. SMTP entrante está activado de forma predeterminada; SMTP saliente y Edge Transport requieren configuración adicional. Los certificados ECC están activados de forma predeterminada desde CU1. Para Federation Trust, el certificado OAuth de Exchange y, si está configurada la autenticación basada en notificaciones de AD FS, Microsoft sigue indicando certificados RSA como requisito.

## Problemas conocidos

A fecha del 10 de diciembre de 2026, los artículos de KB sobre CU1 y la SU no contienen una sección sobre problemas conocidos. El anuncio del equipo de Exchange del 8 de diciembre trata únicamente la SU para Exchange SE RTM; a esa fecha no se había documentado un anuncio principal independiente para CU1 y KB5133456.

La vulnerabilidad abierta de OWA CVE-2026-145693 no se ve afectada por la nueva SU. Se prevé que la corrección permanente se publique en una futura actualización de Exchange SE. Por lo tanto, la mitigación M2.1.0 sigue siendo necesaria, tal como se describe en el [artículo sobre las actualizaciones de seguridad de diciembre](/blog/exchange-security-updates-dezember-2026). Los servidores con la mitigación para CVE-2026-42897 ya están mitigados para CVE-2026-145693. La protección no se aplica a los accesos a OWA con Internet Explorer o Microsoft Edge en modo Internet Explorer. M2.1.0 debe aparecer en `MitigationsApplied` y no debe figurar en `MitigationsBlocked`.

## Instalación y tareas posteriores

Antes y después de la instalación, compruebe el estado de actualización y otros pasos necesarios con [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker). Microsoft recomienda reiniciar el servidor antes de instalar una actualización. Instale CU1 si el servidor aún no está en esta versión y, a continuación, KB5133456. Reinicie el servidor tras finalizar la instalación y compruebe que se hayan iniciado todos los servicios de Exchange. Según Microsoft, los servicios desactivados indican una instalación interrumpida. En caso de errores durante o después de la instalación, Microsoft menciona el [script SetupAssist](https://aka.ms/ExSetupAssist).

Según Microsoft, Exchange Online ya está protegido frente a las vulnerabilidades corregidas con la SU. No obstante, la SU debe instalarse en los servidores Exchange, así como en los servidores y estaciones de trabajo con Exchange Management Tools. Tras instalar una SU, cambie el certificado de autenticación y ejecute de nuevo el Hybrid Configuration Wizard. Las actualizaciones de seguridad son acumulativas; Microsoft desaconseja desinstalarlas.

## Procedimiento recomendado

Planifique la actualización a CU1 con la clave de producto necesaria y los nuevos requisitos. A continuación, instale KB5133456 en todos los servidores Exchange SE y sistemas con Exchange Management Tools, compruebe la compilación 15.02.2956.6 y los servicios, y mantenga activa la mitigación M2.1.0. Para Exchange Server 2016 y 2019 es necesaria la migración a Exchange Server SE, ya que estas versiones ya no reciben actualizaciones de seguridad.

## Fuentes

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, problemas no relacionados con la seguridad corregidos y paquete de descarga.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): actualización de seguridad, lista de CVE, corrección híbrida e indicación sobre Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, tipos de vulnerabilidades, evaluaciones de explotación, CWE y preguntas frecuentes sobre los 13 CVE.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): compilaciones de CU1 y CU1 Dec26SU, así como estado de soporte de versiones anteriores.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): nuevos requisitos, licencias, TLS 1.3 y certificados ECC en CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): requisito de clave de producto y excepción para servidores de administración híbrida.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): indicaciones de instalación, Health Checker, Exchange Management Tools y corrección pendiente para CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): mitigación M2.1.0 de OWA aún vigente y limitación con clientes de Internet Explorer.
