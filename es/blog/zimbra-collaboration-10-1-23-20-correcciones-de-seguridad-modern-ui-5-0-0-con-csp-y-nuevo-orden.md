---
title: "Zimbra Collaboration 10.1.23: 20 correcciones de seguridad, Modern UI 5.0.0 con CSP y nuevo orden de instalación"
navTitle: "Zimbra Collaboration 10.1.23"
description: "Zimbra Collaboration 10.1.23 del 17 de diciembre de 2026 corrige 20 problemas de seguridad, entre ellos dos vulnerabilidades RCE autenticadas, una inyección de comandos y Java4Shell en el OpenJDK incluido. Modern UI 5.0.0 se instala por separado; los Zimlets propios deben adaptarse previamente y CSP debe desactivarse durante la actualización."
date: "2026-12-17"
kategorie: "Zimbra"
timeToRead: "8 min de lectura"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "haertung"
slug: "zimbra-collaboration-10-1-23-20-correcciones-de-seguridad-modern-ui-5-0-0-con-csp-y-nuevo-orden"
translationId: article-c41cdb6af7612824
translationOf: zimbra-releases-10-1-23
url: https://rafaelpfister.ch/es/blog/zimbra-collaboration-10-1-23-20-correcciones-de-seguridad-modern-ui-5-0-0-con-csp-y-nuevo-orden
translationSourceHash: a467b12f46acfe961aa0cf13a5fbae555a4c895c2eb0f4a8303162c8616976d5
translationModel: gpt-5.6-terra
translatedAt: 2026-12-17T09:40:03.495Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.23: 20 correcciones de seguridad, Modern UI 5.0.0 con CSP y nuevo orden de instalación

Zimbra publicó el 17 de diciembre de 2026 la versión de parche 10.1.23 de Zimbra Collaboration. Las notas de la versión enumeran 20 correcciones de seguridad, entre ellas dos vulnerabilidades de ejecución remota de código autenticada, una inyección de comandos, una escalada de privilegios mediante `sudo`, una omisión de autorización en la delegación de buzones y numerosas vulnerabilidades XSS en el Classic Web Client. El OpenJDK incluido se actualiza a 17.0.21.1 y corrige así Java4Shell (CVE-2026-114938). También se incorporan Modern UI 5.0.0 con Content Security Policy (CSP), MFA para Exchange ActiveSync y unas 20 correcciones de errores. La versión cambia la instalación: los paquetes de Modern UI se instalan por separado de `zimbra-patch`, y los Zimlets modernos propios deben adaptarse previamente. Está dirigida a todos los operadores de Zimbra 10.1. El estado anterior con las correcciones de NGINX en el proxy se describe en el artículo sobre [Zimbra Collaboration 10.1.22](/blog/zimbra-releases-10-1-22).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| 10.1.23 | 17.12.2026 | Versión de parche | 20 correcciones de seguridad (incluidas RCE, inyección de comandos, XSS, OpenJDK 17.0.21.1 contra CVE-2026-114938), Modern UI 5.0.0 con CSP, MFA para ActiveSync, instalación separada de los paquetes de Modern UI |

## Correcciones de seguridad en 10.1.23

La tabla de correcciones de seguridad de las notas de la versión contiene solo una descripción por entrada, sin identificador CVE, puntuación CVSS ni clasificación; las excepciones son las dos entradas de OpenJDK. La página Zimbra Security Advisories aún no contenía entradas sobre 10.1.23 el 17 de diciembre de 2026. Ninguna de las correcciones figura como explotada en las notas de la versión.

Correcciones en el servidor:

- **Ejecución remota de código autenticada (dos vulnerabilidades):** En la API SOAP de administración, el atributo `zimbraMtaMyNetworks` ahora se valida estrictamente; al generar la configuración, el atributo `zimbraSpamSubjectTag` se escapa correctamente. Ambas vulnerabilidades requieren inicio de sesión.
- **Inyección de comandos en `zmauditswatch`:** La vulnerabilidad permitía ejecutar comandos del sistema no autorizados cuando `zimbra_additional_logging` está activado.
- **Escalada local de privilegios:** Los permisos `sudo` de la herramienta `zmunbound` se han restringido.
- **Omisión de autorización en la delegación de buzones:** Zimbra ha eliminado los antiguos controladores SOAP `GrantPermissionRequest` y `RevokePermissionRequest`. Compruebe si los scripts o integraciones propios siguen utilizando estas solicitudes.
- **Envío mediante cuentas virtuales externas:** Las cuentas virtuales externas podían enviar mensajes mediante solicitudes SOAP manipuladas y almacenarlos en la carpeta «Enviados» de usuarios internos. El servidor ahora comprueba si la cuenta corresponde al usuario que ha iniciado sesión y si la cuenta externa puede enviar mensajes (ZBUG-5175).

Correcciones en el cliente web:

- **XSS reflejado en la página de inicio de sesión** mediante el parámetro GET `zrememberme`.
- **XSS almacenado mediante correos electrónicos HTML preparados** en el Classic Web App, que ejecutaban código de script al visualizarse; las notas de la versión califican esta vulnerabilidad como crítica.
- **Otras vulnerabilidades XSS en el Classic Web Client:** direcciones de organizador preparadas en el calendario (al proponer una nueva hora de reunión), direcciones de participantes de recursos de calendario, nombres para mostrar de remitentes, el selector de correo de adjuntos, la vista de impresión HTML de conversaciones (asunto) y carpetas compartidas (metadatos), vistas previas de documentos (metadatos del creador de archivos importados), imágenes de contactos en libretas de direcciones compartidas y adjuntos XML.

Correcciones en componentes incluidos:

- **zimbra-php** se ha actualizado a 8.3.37; las notas de la versión mencionan «multiple security vulnerabilities», pero no identificadores CVE.
- **OpenJDK 17.0.21.1** corrige CVE-2026-114938 (Java4Shell). Oracle evalúa la vulnerabilidad como CNA con CVSS 3.1 8.1 (desbordamiento de búfer basado en heap, CWE-122, alta complejidad de ataque, sin autenticación a través de la red). La evaluación CISA-ADP en la entrada CVE indica «Exploitation: none». El artículo [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938) describe los antecedentes y las condiciones.
- **Truststore de OpenJDK:** Zimbra ha eliminado certificados de CA afectados del truststore para corregir CVE-2026-91403. Oracle evalúa esta vulnerabilidad en el componente JSSE con CVSS 3.1 9.1 (sin autenticación a través de la red, impacto en confidencialidad e integridad); CISA-ADP la asigna a CWE-327 y señala «Exploitation: none». Las notas de la versión no indican qué certificados de CA se eliminaron.

Ninguna de las dos entradas CVE indica una entrada en el catálogo CISA KEV (a 17 de diciembre de 2026).

## Modern UI 5.0.0 y Content Security Policy

El Modern Web App pasa de 4.x a Modern UI 5.0.0, que se basa en Node.js 24 LTS y npm 11 y admite CSP de forma nativa. La política se gestiona mediante el atributo `zimbraReverseProxyModernCSPPolicy`, y el modo mediante `zimbraReverseProxyModernCSP`. Al utilizar los Zimlets de CloudSuite (Google Drive, Dropbox, Slack), sus orígenes deben incluirse en la política.

Los Zimlets modernos propios creados para 10.1.22 o anteriores deben recompilarse con Node.js 24, npm 11 y `@zimbra/zimlet-cli` 20.0.0, y adaptarse a la CSP más estricta antes de instalar los paquetes de Modern UI. Según la guía de instalación, los Zimlets para el Classic Web App no se ven afectados.

Según la guía de instalación, CSP está activo de forma predeterminada en entornos multiserver. Antes de la actualización, establezca CSP en el primer servidor LDAP en `off`, compruebe el valor y reinicie el proxy en cada servidor proxy (como usuario `zimbra`):

```bash
zmprov -l mcf zimbraReverseProxyModernCSP off
zmprov -l gcf zimbraReverseProxyModernCSP
zmproxyctl restart
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `-l` | `zmprov` escribe o lee directamente en LDAP en lugar de mediante SOAP |
| `mcf` | modifyConfig: establece un atributo de configuración global |
| `gcf` | getConfig: muestra el valor actual de un atributo global |
| `off`, `report-only`, `enforce` | CSP desactivada, solo en modo de informe o aplicada |

</details>

Solo cuando todos los servidores estén actualizados y todos los Zimlets migrados, establezca el valor en `report-only` y compruebe la consola del navegador en busca de infracciones de CSP; si no hay infracciones, siga con `enforce`. Después de cada cambio, se requiere `zmproxyctl restart` en cada servidor proxy. La configuración de CSP a nivel de dominio puede anular la configuración global.

## Otras novedades

- **Autenticación:** MFA para Exchange ActiveSync en dominios con inicio de sesión de Okta (contraseña más TOTP), MFA para EAS basada en IdP (`custom:idp-ropc`), un interruptor para dispositivos de confianza en la Admin Console y OAuth2 nativo para la aplicación nativa de Zimbra. Para MFA de EAS también se requiere el paquete `zimbra-extension-thirdparty-mfa` en todos los servidores de buzones. La instalación no activa la función. Un dominio solo puede establecerse en `custom:idp-ropc` cuando todos los servidores de buzones estén en 10.1.23 y la extensión esté instalada. Las notas de la versión advierten de que una desviación del orden indicado en la guía de administración puede provocar errores de inicio de sesión repetidos, bloqueos por la caché de rechazos o cuentas de Okta bloqueadas.
- **Modern Web App:** 27 idiomas africanos adicionales, una configuración para escalar el calendario, iconos Lucide, búsqueda por remitente y asunto, nuevos atajos de teclado, autocompletado mediante el Zimlet `zimbra-zimlet-autocomplete`, así como revisión ortográfica basada en diccionario que puede forzarse antes del envío mediante `zimbraPrefSpellCheckBeforeSend`.

## Correcciones de errores

De los errores corregidos, estos son especialmente relevantes para la operación:

- ZBUG-5493: NullPointerException durante el análisis MIME, que provocaba errores en la entrega LMTP.
- ZBUG-5676: `zmrabbitmqctl` podía impedir reinicios.
- ZBUG-5664: Las contraseñas largas con `]]` se rechazaban incorrectamente.
- ZBUG-5079: OutOfMemoryError durante la exportación REST; ZBUG-4969: las importaciones fallaban en modo de mantenimiento.
- ZBUG-5723 y ZBUG-5655: «Send as Attachment» en ZCO 1952 y formato de firma dañado en Outlook (ZCO, nueva compilación 1953).
- ZBUG-5267, ZBUG-4722, ZBUG-2512: errores de EWS con buzones ajenos en el campo del remitente, durante la sincronización con Apple Mail y con varias cuentas EWS.
- ZBUG-5440: Los adjuntos en Boxer mediante ActiveSync no terminaban de cargarse.
- ZBUG-5487: La búsqueda en Modern Web App estaba limitada a 100 resultados.

## Instalación del parche

La guía de instalación de 10.1.23 indica para entornos multiserver el orden LDAP, LDS, MTA, proxy y, por último, buzón. Los parches son acumulativos, no hay reversión automática y, tras la actualización, no es posible volver a la versión anterior. Cree previamente una copia de seguridad completa y guarde configuraciones de terceros como SAML, ya que el parche las sobrescribe.

En los servidores de buzones, la guía distingue dos casos. Sin Zimlets modernos propios, es posible una actualización del sistema (`yum update` o `apt upgrade`), que también actualiza los paquetes de Modern UI. Con Zimlets modernos propios, los paquetes se instalan individualmente y los paquetes de Modern UI solo después de adaptar los Zimlets; en RHEL, los pasos según la guía son los siguientes (como `root`, reinicio como `zimbra`):

```bash
yum clean metadata
yum check-update
yum install zimbra-patch
yum install zimbra-modern-ui zimbra-modern-zimlets zimbra-zimlet-document-editor
su - zimbra
zmmailboxdctl restart
```

En Ubuntu, `apt-get update` sustituye los dos comandos `yum` para actualizar los metadatos, y los paquetes se instalan con `apt-get install`. Para las demás funciones, la guía indica los paquetes `zimbra-ldap-patch`, `zimbra-lds-patch`, `zimbra-mta-patch` y `zimbra-proxy-patch` con los reinicios correspondientes. A partir del parche 10.1.24, previsto según las notas de la versión para febrero de 2027, `zimbra-patch` volverá a instalar también los paquetes de Modern UI.

## Problemas conocidos

- **Clave GPG caducada en Ubuntu (abierto):** La guía de instalación de 10.1.23 sigue indicando que la clave GPG de los paquetes de Zimbra para Ubuntu ha caducado y que debe obtenerse una clave nueva antes de la actualización; la guía incluye el comando correspondiente.
- **Versión de NGINX en escáneres de vulnerabilidades (sin cambios):** El paquete `zimbra-nginx` está en 10.1.23 en la compilación 1.24.0-1zimbra8.8b10, y la versión de NGINX en el nombre del paquete sigue siendo 1.24.0. Por ello, los escáneres que solo evalúan el número de versión pueden seguir notificando las vulnerabilidades de NGINX corregidas en 10.1.22. Las notas de la versión no indican qué ha cambiado respecto a la compilación 8.8b9.
- Las notas de la versión de 10.1.23 no enumeran problemas conocidos propios.

## Estado de soporte de otras ramas

En la página Zimbra Releases se indica para 10.0 el fin del soporte general el 30 de junio de 2025, y para 9.0 el fin de la orientación técnica el 30 de junio de 2025. La página no indica una fecha de finalización para la rama 10.1 (a 17 de diciembre de 2026).

## Procedimiento recomendado

Actualice todos los servidores Zimbra 10.1 a 10.1.23. Compruebe previamente si se utilizan Zimlets modernos propios y, en caso necesario, recompílelos con Node.js 24, npm 11 y `@zimbra/zimlet-cli` 20.0.0. Cree una copia de seguridad completa, guarde las configuraciones SAML y otras configuraciones externas, establezca CSP en `off` y aplique el parche en el orden LDAP, LDS, MTA, proxy, buzón. Instale los paquetes de Modern UI solo después de adaptar los Zimlets y active CSP posteriormente mediante `report-only` y `enforce`. Active MFA de EAS solo cuando todos los servidores de buzones estén actualizados y la extensión esté instalada. Para 10.0 y 9.0, la página de versiones no muestra ningún parche con estas correcciones; ambas ramas han llegado al final de soporte.

## Fuentes

1.  [Zimbra Wiki: Zimbra Releases/10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23): Notas de la versión con fecha, novedades, correcciones de seguridad, correcciones de errores y lista de paquetes.

2.  [Zimbra Wiki: Patch Installation 10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation): Pasos de instalación, orden, comandos CSP, paquetes de Modern UI, clave GPG y extensión MFA de EAS.

3.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Resumen de versiones con el estado actual de parches y el fin de soporte de 10.0 y 9.0.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Resumen de las correcciones de seguridad; las entradas para 10.1.23 aún faltaban el 17 de diciembre de 2026.

5.  [CVE.org: CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938): Java4Shell, desbordamiento de búfer basado en heap en OpenJDK, CVSS 3.1 8.1 (Oracle).

6.  [CVE.org: CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403): Vulnerabilidad en el componente JSSE de Java SE, CVSS 3.1 9.1 (Oracle).

7.  [Zimbra Collaboration 10.1.22: Correcciones para cinco vulnerabilidades de NGINX en el proxy](/blog/zimbra-releases-10-1-22): Artículo de la versión anterior con las correcciones de NGINX y los puntos pendientes.

8.  [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938): Antecedentes sobre la vulnerabilidad de OpenJDK, configuraciones afectadas y solución alternativa.
