---
title: "Ignite 2026: Microsoft planea actualizaciones de seguridad automáticas para Exchange, SharePoint y Skype for Business locales"
navTitle: "Ignite: proteger entornos locales"
description: "En la sesión BRK215 de Ignite, Microsoft anuncia actualizaciones de seguridad automáticas para los servidores locales a partir de diciembre de 2026, un modo de configuración estándar y Emergency Mitigation Service 2.0 para el primer trimestre de 2027. El artículo resume la sesión y muestra qué pueden comprobar hoy los administradores de Exchange."
date: "2026-12-01"
kategorie: "Exchange local / híbrido"
timeToRead: "7 min de lectura"
themen:
  - exchange-onprem-hybrid
produkte:
  - "exchange-on-premises"
protokolle:
  - "haertung"
  - "migration"
slug: "ignite-2026-microsoft-planea-actualizaciones-de-seguridad-automaticas-para-exchange-sharepoint"
translationId: article-d5b203708c04632f
translationOf: ignite-2026-on-prem-absichern
url: https://rafaelpfister.ch/es/blog/ignite-2026-microsoft-planea-actualizaciones-de-seguridad-automaticas-para-exchange-sharepoint
translationSourceHash: 8d6c752efe035133b4717f52ba06a4766d4f10fa1baaa8f5e9654134f859ade9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T13:23:51.276Z
translationReview: automatic
---

# Ignite 2026: Microsoft planea actualizaciones de seguridad automáticas para Exchange, SharePoint y Skype for Business locales

En Microsoft Ignite 2026, Microsoft explicó en la sesión BRK215 «Your On-prem estate: Act now. Reduce risk.» cómo pretende proteger los servidores locales de Exchange, SharePoint y Skype for Business frente a ataques. La sesión tuvo lugar el 19 de noviembre de 2026 y está disponible como grabación con diapositivas. Intervinieron Matt Swann (VP y Distinguished Engineer, responsable de Application Security, Intrusion Detection e Incident Response en OneDrive y SharePoint) y John Bergin (Director, responsable de Exchange Server y Skype for Business Server). Para los administradores son relevantes tres novedades previstas: actualizaciones de seguridad automáticas a partir de diciembre de 2026, un modo de configuración estándar y Emergency Mitigation Service 2.0, ambos anunciados para el primer trimestre de 2027.

## Situación inicial: ataques a servidores accesibles y sin parches

Microsoft identifica tres grupos patrocinados por Estados que atacan infraestructura local:

| Grupo | Procedimiento según Microsoft |
|---|---|
| Linen Typhoon | Aprovecha vulnerabilidades en servidores SharePoint accesibles desde Internet y establece acceso persistente. |
| Violet Typhoon | Escanea infraestructura web expuesta e instala web shells tras una explotación satisfactoria. |
| Volt Typhoon | Ataca dispositivos perimetrales accesibles públicamente, utiliza herramientas del sistema disponibles (Living off the Land) y prepara accesos posteriores. |

Según la diapositiva, el objetivo común es infraestructura privilegiada accesible desde Internet que recibe actualizaciones de seguridad con retraso. Linen Typhoon y Violet Typhoon son los grupos que Microsoft observó en julio de 2025 explotando las vulnerabilidades de SharePoint (ToolShell).

Como segundo factor, Microsoft menciona el uso de IA por parte de los atacantes. Las diapositivas remiten al informe de Anthropic sobre la operación GTG-1002, en la que un grupo respaldado por un Estado utilizó IA para reconocimiento, búsqueda de vulnerabilidades, explotación y actividades posteriores a la intrusión, así como a las observaciones de Google sobre el uso de IA a lo largo de toda la cadena de ataque. En la sesión, los ponentes también informan de que Microsoft recibe muchas más notificaciones duplicadas en el programa de recompensas por errores. Microsoft lo interpreta como un indicio de que muchos investigadores independientes encuentran las mismas vulnerabilidades con apoyo de IA.

Microsoft califica la combinación de accesibilidad desde Internet, vulnerabilidades conocidas y aplicación tardía de parches como el riesgo central. Según la diapositiva, las vulnerabilidades se explotan cada vez más a menudo pocas horas después de publicarse el parche, porque los atacantes analizan las actualizaciones y reconstruyen el error corregido.

## La brecha de parcheado y el reparto de responsabilidades

Microsoft divide el ciclo de vida de una vulnerabilidad en cuatro fases: descubrimiento, creación del parche, publicación e instalación. Hasta la publicación, el principal riesgo es que los atacantes descubran la vulnerabilidad por sí mismos. A partir de la publicación, el riesgo de explotación aumenta hasta que el parche está instalado en todos los servidores.

| Responsabilidad | Tarea |
|---|---|
| Microsoft | Analizar la vulnerabilidad, desarrollar la corrección, probarla y publicarla; en caso de alto riesgo, más rápidamente que en el ciclo regular |
| Cliente | Instalar la corrección en todos sus servidores; hasta entonces, aplicar las mitigaciones disponibles |

En la sesión, los ponentes mencionan tres carencias que observan con mayor frecuencia en entornos de clientes:

1.  **Versiones sin soporte**: El soporte estándar y las actualizaciones de seguridad han finalizado. Según los ponentes, Microsoft todavía encuentra en ocasiones Exchange 2007 en producción en entornos de clientes. Desde la SU de noviembre, Exchange 2016 y 2019 tampoco reciben actualizaciones (véase [Actualizaciones de seguridad de Exchange de noviembre de 2026](/blog/exchange-security-updates-november-2026)).
2.  **Actualizaciones ausentes**: Las vulnerabilidades conocidas permanecen abiertas porque las actualizaciones no se instalan o se instalan tarde.
3.  **Accesibilidad directa desde Internet y configuraciones débiles**: Servidores sin un proxy inverso previo con preautenticación y con funciones de protección desactivadas. Los servidores internos también deben protegerse frente al movimiento lateral.

## Lo que Microsoft planea: Configure, Protect, Patch

Bajo el nombre «On-Premises Baseline Security Mode», Microsoft agrupa tres áreas de trabajo. Se aplican a las versiones compatibles de SharePoint Server, Exchange Server y Skype for Business Server.

| Área | Disponible hoy | Previsto |
|---|---|---|
| Configure | Evaluación de la configuración | Modo de configuración estándar con la configuración de seguridad recomendada por Microsoft y detección de desviaciones a lo largo del tiempo (Configuration Drift) |
| Protect | Mitigaciones provisionales; en Exchange, mediante Emergency Mitigation Service (EM-Service) | Emergency Mitigation Service 2.0, activado de forma predeterminada y con opciones de control ampliadas |
| Patch | Lanzamientos de seguridad más rápidos en caso de alto riesgo, si es necesario fuera del ciclo regular (Out of Band) | Instalación automática de actualizaciones de seguridad cuando se retrasa la instalación |

Las diapositivas indican las siguientes fechas:

| Fecha | Novedad | Productos |
|---|---|---|
| Diciembre de 2026 | Actualizaciones de seguridad automáticas | Instalaciones conectadas («connected») de SharePoint Server, Exchange Server y Skype for Business Server |
| T1 de 2027 | Modo de configuración estándar | Cargas de trabajo locales compatibles |
| T1 de 2027 | Emergency Mitigation Service 2.0 | Exchange Server y Skype for Business Server; SharePoint Server a partir de enero de 2027 |

Microsoft indica en la propia diapositiva que la disponibilidad y el alcance seguirán la información de los equipos de producto. Se trata de funciones previstas. Microsoft no explicó en detalle durante la sesión qué requisitos técnicos implica «connected» ni cómo pueden conciliarse las actualizaciones automáticas con las ventanas de mantenimiento y los procesos de cambio. Para los entornos con ventanas de mantenimiento fijas, esta es la principal cuestión pendiente. El artículo se ampliará en cuanto Microsoft publique la documentación al respecto.

Los ponentes subrayan que Microsoft sigue invirtiendo en los productos locales. Al mismo tiempo, recomiendan migrar las cargas de trabajo a Microsoft 365 cuando sea posible. Como justificación, indican que Microsoft puede distribuir mitigaciones más rápidamente en la nube y que allí dispone de telemetría centralizada.

## Qué puede comprobar hoy

Microsoft recomienda un orden de cuatro pasos: crear un inventario, migrar lo que se pueda migrar, actualizar los servidores restantes a versiones compatibles y activar actualizaciones y funciones de protección.

### Mantener un inventario

Para cada servidor, Microsoft recomienda registrar la siguiente información: producto y compilación, nivel de actualización instalado, fin del soporte, derecho a actualizaciones de seguridad, accesibilidad desde Internet y persona responsable, siguiente medida con fecha. Los servidores accesibles desde Internet o cuyo soporte ha finalizado tienen prioridad.

Para Exchange, Exchange Health Checker proporciona la mayoría de estos datos, incluidos la compilación, las actualizaciones ausentes, Extended Protection, AMSI y la configuración TLS:

```powershell
.\HealthChecker.ps1 -Server EX01
.\HealthChecker.ps1 -BuildHtmlServersReport
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `-Server EX01` | Comprueba el servidor Exchange indicado. Sin especificarlo, el script comprueba el servidor local. |
| `-BuildHtmlServersReport` | Crea un informe HTML de todos los servidores comprobados a partir de los resultados XML de ejecuciones anteriores. |

</details>

Para SharePoint, Microsoft remite a SharePoint Health Analyzer.

### Comprobar Emergency Mitigation Service

El EM-Service de Exchange descarga mitigaciones para vulnerabilidades conocidas de Microsoft y las aplica hasta que se instala la actualización de seguridad. Estos comandos de Exchange Management Shell muestran si está activo y qué mitigaciones se han aplicado:

```powershell
Get-OrganizationConfig | Format-List MitigationsEnabled
Get-ExchangeServer |
    Format-Table Name, MitigationsEnabled, MitigationsApplied, MitigationsBlocked
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `MitigationsEnabled` (organización) | Muestra si el EM-Service está activado para toda la organización. |
| `MitigationsEnabled` (servidor) | Muestra si el EM-Service está activado en el servidor individual. |
| `MitigationsApplied` | Enumera las mitigaciones aplicadas en el servidor. |
| `MitigationsBlocked` | Enumera las mitigaciones bloqueadas para el servidor. |

</details>

El EM-Service requiere una conexión saliente al Office Config Service (OCS). Si el servidor funciona sin acceso a Internet, no puede recuperar mitigaciones.

### Reducir la accesibilidad desde Internet

Microsoft recomienda no hacer que OWA y SharePoint sean accesibles directamente desde Internet, sino publicarlos mediante un proxy inverso compatible con preautenticación. Para cada producto, las diapositivas mencionan las siguientes medidas de refuerzo:

| Producto | Medidas |
|---|---|
| Exchange | Extended Protection, Download Domains, configuración TLS |
| SharePoint | Administración con privilegios mínimos, integración de AMSI, TLS y mantenimiento de certificados |
| Skype for Business | Acceso basado en roles, TLS y Mutual TLS, mantenimiento de certificados |

### AMSI y Defender Antivirus

Exchange y SharePoint entregan solicitudes HTTP mediante AMSI (Antimalware Scan Interface) a la solución antivirus instalada. Microsoft recomienda verificar la inspección AMSI del cuerpo de las solicitudes en ambos productos y mantener actualizados el motor y las firmas de Defender Antivirus. Según Microsoft, las mitigaciones y AMSI dan tiempo; no sustituyen la instalación de las actualizaciones de seguridad.

### Planificar la migración

Para las cargas de trabajo que pueden migrarse, Microsoft menciona Mail Migration Advisor para Exchange y un análisis para SharePoint como primer paso. Los clientes elegibles reciben asistencia de FastTrack para la planificación y ejecución. Tras la migración, los servidores antiguos deben retirarse del servicio y eliminarse los accesos asociados.

## Contexto

La principal novedad son las actualizaciones de seguridad automáticas. Hasta ahora, la instalación recaía por completo en el operador. Si Microsoft instala actualizaciones automáticamente en el futuro cuando un operador espera demasiado, el control sobre el momento se desplaza. Esto es relevante para entornos con dependencias de productos de terceros (pasarelas de cifrado, soluciones de archivado, agentes de transporte), ya que las actualizaciones han tenido repetidamente efectos secundarios en el pasado. Por ello, en cuanto esté disponible la documentación, aclare cómo se puede controlar o retrasar la instalación automática y qué califica una instalación como «connected».

Con independencia de ello, siguen siendo válidas las recomendaciones de la sesión que no requieren ninguna función nueva: utilizar solo versiones compatibles, instalar las actualizaciones de seguridad en cuestión de días y no hacer que los servidores sean accesibles directamente desde Internet.

## Fuentes

1.  [Microsoft Ignite 2026, sesión BRK215: Your On-prem estate: Act now. Reduce risk.](https://ignite.microsoft.com/en-US/sessions/1787856605632001EFai-1791588269349001CPgM): Página de la sesión con grabación, diapositivas y transcripción; base de las fechas y recomendaciones de este artículo.

2.  [Microsoft Learn: Exchange Emergency Mitigation Service](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service): Funcionamiento, requisitos y configuración del EM-Service actual.

3.  [Microsoft Learn: Configure Windows Extended Protection in Exchange Server](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection): Requisitos y configuración de Extended Protection.

4.  [CSS-Exchange: Exchange Health Checker](https://microsoft.github.io/CSS-Exchange/Diagnostics/HealthChecker/): Documentación y descarga del script, incluidos todos los parámetros.

5.  [Microsoft Security Blog: Disrupting active exploitation of on-premises SharePoint vulnerabilities](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/): Análisis de julio de 2025 sobre Linen Typhoon y Violet Typhoon.

6.  [Anthropic: Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage): Informe sobre la operación GTG-1002 al que remiten las diapositivas.
