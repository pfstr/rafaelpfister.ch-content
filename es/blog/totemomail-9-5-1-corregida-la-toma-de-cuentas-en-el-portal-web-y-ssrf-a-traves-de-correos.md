---
title: "totemomail 9.5.1: Cerradas la toma de cuentas en el Web Portal y SSRF a través de correos entrantes"
navTitle: "totemomail 9.5.1"
description: "totemomail 9.5.1 corrige ocho vulnerabilidades de seguridad y sitúa totemomail al nivel al que se refieren los avisos de Kiteworks sobre Email Protection Gateway publicados a finales de septiembre. Dos vulnerabilidades pueden explotarse sin autenticación: un fallo en el restablecimiento de contraseña del Web Portal que permite tomar cuentas de administrador y solicitudes del lado del servidor a URL desde mensajes entrantes. También incluye correcciones de path traversal en la Admin API y la Mail API, así como bibliotecas Tomcat y Batik actualizadas."
date: "2026-10-31"
kategorie: "Totemomail"
timeToRead: "5 min de lectura"
themen:
  - totemomail
  - sicherheitsluecken
produkte:
  - "totemomail"
  - "sicherheitsluecken"
protokolle:
  - "releases"
  - "haertung"
slug: "totemomail-9-5-1-corregida-la-toma-de-cuentas-en-el-portal-web-y-ssrf-a-traves-de-correos"
translationId: "article-2bd15f63632ab728"
draft: false
translationOf: totemomail-9-5-1-sicherheitsupdate
translationSourceHash: f7c2b4531254f593f30960f9b13b990fe0b505b9aa0cd41fbea2cccd677ddc04
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:29:02.553Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/totemomail-9-5-1-corregida-la-toma-de-cuentas-en-el-portal-web-y-ssrf-a-traves-de-correos
---

# totemomail 9.5.1: Cerradas la toma de cuentas en el Web Portal y SSRF a través de correos entrantes

totemo ha publicado totemomail 9.5.1 (Build 101). El parche incluye ocho correcciones de seguridad, una mejora y tres correcciones de errores. Dos de las vulnerabilidades pueden explotarse sin autenticación: un fallo en el restablecimiento de contraseña del Web Portal, que también permite tomar cuentas de administrador, y solicitudes del lado del servidor a URL incluidas en mensajes entrantes. Ambas afectan a componentes accesibles desde Internet en la mayoría de las instalaciones. Por tanto, planifique la actualización cuanto antes.

## De 9.2.1 directamente a 9.5.1

Las notas de la versión enumeran 9.5.1 inmediatamente después de 9.2.1; las versiones 9.3 y 9.4 no aparecen en el historial de totemomail. Sin embargo, una entrada de 9.5.1 hace referencia a un «security hardening introduced in 9.3.1». Las versiones intermedias proceden de Kiteworks Email Protection Gateway (EPG), que se basa en la misma base de código: los avisos de seguridad de Kiteworks indican como versiones corregidas EPG 9.3.1, 9.4.0, 9.4.1, 9.5.0 y 9.5.1. Para las instalaciones de totemomail con 9.2.1, 9.5.1 es la siguiente actualización; las notas de la versión no incluyen ningún otro parche intermedio.

## Vulnerabilidades sin autenticación

**Server-Side Request Forgery a través del contenido del mensaje.** totemomail recuperaba del lado del servidor URL de mensajes procesados sin restringir suficientemente el destino. Un remitente sin autenticación podía crear un mensaje de modo que el gateway enviara solicitudes a servicios internos o a puntos finales de metadatos de instancias Cloud y devolviera las respuestas. Basta con un correo que procese el gateway; en un gateway situado en el flujo de correo entrante, cualquier remitente externo puede hacerlo. Esto es especialmente delicado en instalaciones de Azure, AWS u otras nubes, donde el punto final de metadatos `169.254.169.254` proporciona datos de configuración y, según la plataforma, tokens de acceso de la instancia. Las notas de la versión no indican ningún número CVE para esta vulnerabilidad. Kiteworks enumera para EPG cinco avisos sobre el acceso a recursos de red internos (CVE-2026-102095, CVE-2026-102102 a CVE-2026-102105, todos con CVSS 9.1, corregidos en EPG 9.5.0); los breves textos de los avisos no permiten determinar cuál de ellos corresponde a la entrada de totemomail.

**Restablecimiento de contraseña en el Web Portal (CVE-2026-85066).** Un fallo en el proceso de restablecimiento de contraseña permitía omitir los pasos de comprobación y establecer una nueva contraseña para una cuenta existente. Las notas de la versión incluyen expresamente las cuentas de administrador. Kiteworks califica la vulnerabilidad en el aviso correspondiente GHSA-rwpq-5xfv-54pv con CVSS 9.8 (crítica) e indica EPG 9.5.0 como versión corregida. El Web Portal está destinado a destinatarios externos de mensajes cifrados y, por ello, suele ser accesible públicamente.

## Vulnerabilidades con privilegios de administrador

Otras tres correcciones requieren autenticación con privilegios de administrador. Sin embargo, en combinación con la toma de cuentas en el Web Portal, estos requisitos pierden importancia.

- **Admin API, gestión de colas (CVE-2026-34843):** Mediante cargas de archivos insuficientemente protegidas, era posible escribir archivos en ubicaciones arbitrarias del sistema de archivos. Según las notas de la versión, esto permitía Remote Code Execution. El aviso GHSA-mhc9-4pph-2r9x califica la vulnerabilidad con CVSS 7.2; en EPG está corregida desde la versión 9.4.0.
- **Rule Designer:** Al importar una configuración de reglas, la canalización de procesamiento podía cargar y ejecutar código fuera de los componentes autorizados de procesamiento de correo. Se requieren permisos para configurar reglas de correo.
- **Mail API:** Al descomprimir archivos ZIP cargados, existía una vulnerabilidad de path traversal. Ahora los archivos solo se descomprimen en el directorio temporal.

La cuarta corrección afecta a la propiedad `security.login.requestingKeysAvailable`. Hasta ahora, en el Web Portal solo ocultaba el enlace para solicitar claves públicas; la función seguía estando disponible mediante una solicitud directa. A partir de la versión 9.5.1, la propiedad desactiva la función. Si ha configurado la propiedad para impedir solicitudes de claves, solo con esta actualización funcionará como se espera.

## Lo que también enumera el registro de Kiteworks

El 30 de septiembre de 2026, Kiteworks publicó de forma conjunta 125 avisos de seguridad en su registro de avisos en GitHub, 28 de ellos sobre Email Protection Gateway. Las notas de la versión de totemomail 9.5.1 mencionan muchos menos puntos. El registro no distingue entre EPG y totemomail; no permite saber si cada vulnerabilidad de EPG afecta también a totemomail. Las entradas críticas de EPG son:

| CVE | CVSS | Impacto según el aviso | Corregido a partir de EPG |
|---|---|---|---|
| CVE-2026-54154 | 10.0 | Ejecución de código con privilegios de root sin autenticación | 9.4.1 |
| CVE-2026-85066 | 9.8 | Toma de cuentas de usuario (restablecimiento de contraseña) | 9.5.0 |
| CVE-2026-85065 | 9.8 | Toma de cuentas de usuario | 9.5.0 |
| CVE-2026-102149 | 9.4 | Toma de cuentas de usuario | 9.5.1 |
| CVE-2026-102106 | 9.1 | Modificación de la configuración de administración | 9.5.0 |
| CVE-2026-102095, CVE-2026-102102 a 102105 | 9.1 | Acceso a recursos de red internos | 9.5.0 |

Además, hay 13 entradas clasificadas como altas, la mayoría de ellas relativas a ejecución de código con privilegios de administrador (CVSS 7.2). La versión corregida más alta indicada es 9.5.1; Kiteworks describió 9.5.1 a finales de septiembre como la versión actual en la que se han tenido en cuenta todas las vulnerabilidades conocidas. Quien actualice totemomail a 9.5.1 tendrá así el nivel al que se refieren todos los avisos de EPG del registro.

## Bibliotecas actualizadas

Se han actualizado las bibliotecas incluidas de Apache Tomcat y Apache XML Graphics Batik. Las notas de la versión mencionan CVE-2026-50229, CVE-2026-53404, CVE-2026-53434, CVE-2026-55276, CVE-2026-55955, CVE-2026-55956 y CVE-2026-59083, sin asignarlas individualmente a una de las dos bibliotecas. Además, se actualizó woodstox-core-asl debido a una vulnerabilidad; no se indica ningún número CVE para ella.

## Mejora y correcciones de errores

- **Migración de EPG:** Durante la migración desde una base de datos Oracle, totemomail ahora admite Oracle Wallet. Si no se configura ninguna contraseña de base de datos, la migración se conecta mediante el wallet.
- **RMS:** Los mensajes podían quedarse bloqueados durante el procesamiento porque las acciones de RMS esperaban indefinidamente la autenticación. El tiempo de espera está ahora limitado a un minuto. Esto afecta a instalaciones con Microsoft Purview Information Protection (RMS).
- **TRE:** La función «Open Online» para Registered Envelopes vuelve a funcionar. Había dejado de funcionar desde el endurecimiento mencionado de la versión 9.3.1.
- **Informe de licencias:** En las licencias Cloud, el informe vuelve a contar correctamente a los usuarios internos con tipos de funciones predefinidos. El artículo sobre el [límite de licencia y la limpieza mediante LDAP](/blog/totemomail-licensed-user-limit-ldap-cleanup) describe cómo afectan las cuentas huérfanas al recuento de licencias.

## Instalación

El parche puede instalarse en sistemas con totemomail 7 b985 o posterior en Windows, Linux, Solaris y FreeBSD. Inicie sesión en la consola de administración, cargue el archivo TPF incluido en `[Instanzname]` > «Update» e inicie la actualización. En caso de varias instancias, es necesario hacerlo por separado para cada una. Posteriormente, totemomail se reinicia automáticamente siempre que sea posible; planifique una ventana de mantenimiento y cree antes una copia de seguridad o una instantánea.

Hasta que se instale la actualización, dos medidas reducen el riesgo: haga accesibles la consola de administración y la Admin API solo desde la red de administración, y limite las conexiones salientes del gateway a los destinos realmente necesarios. En instalaciones Cloud, el punto final de metadatos `169.254.169.254` figura entre los destinos a los que el gateway no necesita acceder. Ninguna de las dos medidas sustituye al parche; solo la actualización corrige la vulnerabilidad de restablecimiento de contraseña del Web Portal.

## Fuentes

1.  Notas de la versión de totemomail 9.5.1 (Build 101), totemo ag: guía de instalación y notas de la versión en PDF, disponibles para clientes a través del soporte del fabricante; base de toda la información de este artículo.

2.  [Kiteworks Security Advisories en GitHub](https://github.com/kiteworks/security-advisories/security/advisories): Registro oficial con valores CVSS y versiones corregidas para Email Protection Gateway, Core, MFT y Advanced Forms.

3.  [GHSA-rwpq-5xfv-54pv: Toma de cuentas (CVE-2026-85066)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-rwpq-5xfv-54pv): Aviso sobre el fallo de restablecimiento de contraseña, CVSS 9.8, corregido en EPG 9.5.0.

4.  [GHSA-5xhq-9wq3-rvj6: Ejecución arbitraria de código (CVE-2026-54154)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-5xhq-9wq3-rvj6): La vulnerabilidad de EPG más crítica, con CVSS 10.0, corregida en EPG 9.4.1.

5.  [P.K. Sharma: Kiteworks publicó 125 avisos](https://www.pk-sharma.com/briefing/kiteworks-125-advisories-which-is-the-shutdown-flaw): Análisis de la publicación del 30 de septiembre de 2026, con recuento por producto y gravedad, y las declaraciones de Kiteworks sobre 9.5.1.

6.  [Comprender el enrutamiento de correo entre totemomail y Exchange Online](/blog/totemomail-m365): Cómo procesa totemomail los mensajes entrantes; relevante para determinar qué correos pueden desencadenar la vulnerabilidad SSRF.

7.  [Límite de licencia de Totemomail alcanzado: limpiar usuarios huérfanos mediante LDAP](/blog/totemomail-licensed-user-limit-ldap-cleanup): Contexto sobre el recuento de licencias al que afecta la corrección del informe de licencias.
