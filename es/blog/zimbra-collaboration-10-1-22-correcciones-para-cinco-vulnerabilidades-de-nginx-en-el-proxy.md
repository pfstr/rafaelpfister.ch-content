---
title: "Zimbra Collaboration 10.1.22: correcciones para cinco vulnerabilidades de NGINX en el proxy"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22, del 2 de diciembre de 2026, corrige cinco vulnerabilidades en el componente NGINX incluido en el proxy de Zimbra, tres de ellas con CVSS 4.0 9.2. Solo se actualiza el paquete del proxy; los operadores con la función de proxy deberían instalarlo pronto."
date: "2026-12-02"
kategorie: "Zimbra"
timeToRead: "5 min de lectura"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "tls"
slug: "zimbra-collaboration-10-1-22-correcciones-para-cinco-vulnerabilidades-de-nginx-en-el-proxy"
translationId: article-482f34aa133a431f
translationOf: zimbra-releases-10-1-22
translationSourceHash: 68d17e36320f2a658bcc34c4e7d4039b1b22bc84477c674fa5647c7db94c787b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T10:34:25.549Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/zimbra-collaboration-10-1-22-correcciones-para-cinco-vulnerabilidades-de-nginx-en-el-proxy
---

# Zimbra Collaboration 10.1.22: correcciones para cinco vulnerabilidades de NGINX en el proxy

Zimbra publicó el 2 de diciembre de 2026 la versión de parche 10.1.22 de Zimbra Collaboration (Daffodil). Se trata de una versión exclusivamente de seguridad: Zimbra ha retroportado al componente NGINX incluido en el proxy de Zimbra las correcciones upstream aplicables para cinco vulnerabilidades de NGINX, que el fabricante agrupa como «NGINX2Root vulnerabilities». F5, como CNA, califica tres de las vulnerabilidades con CVSS 4.0 9.2, una con 8.7 y otra con 8.3. Las notas de la versión no mencionan funciones nuevas, más correcciones de errores ni problemas conocidos. La versión está dirigida a todos los operadores de Zimbra 10.1 cuyos servidores tengan instalada la función de proxy. La última vez que Zimbra fue noticia en este ámbito fue por la vulnerabilidad SNMP explotada; véase [CVE-2026-73570: inyección de comandos de Zimbra mediante SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Versiones de un vistazo

| Versión | Fecha | Tipo | Puntos principales |
|---|---|---|---|
| 10.1.22 | 02.12.2026 | Versión de parche | Correcciones de NGINX en el proxy: CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Correcciones de seguridad en 10.1.22

Las notas de la versión enumeran los cinco identificadores CVE, pero dejan vacía la columna del valor CVSS. Los siguientes datos proceden de las entradas CVE publicadas por F5 como CNA para NGINX. Las versiones afectadas mencionadas allí se refieren a NGINX Open Source y NGINX Plus, no a Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Integer Underflow y escritura fuera de límites (CWE-191, CWE-787) en el módulo `ngx_http_v2_module`. En configuraciones con HTTP/2, la ventana de control de flujo puede superar el valor permitido. El resultado es un Heap Buffer Overflow, normalmente con caída del proceso worker; la ejecución de código es posible si ASLR está desactivado o se elude. Publicado el 18 de noviembre de 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) en el módulo `ngx_http_v2_module`. Se ven afectadas las configuraciones que utilizan HTTP/2 frente a los clientes y reenvían a un backend. Una solicitud preparada puede desencadenar el error en un worker que se queda sin `worker_connections`. Las consecuencias son denegación de servicio y, con ASLR desactivado o eludido, posiblemente ejecución de código. Publicado el 18 de noviembre de 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) en el módulo `ngx_mail_proxy_module`. Un atacante remoto sin autenticación puede hacer que un worker se bloquee o corromper su memoria; la ejecución de código es posible con ASLR desactivado o eludido. Como solución alternativa, la entrada CVE indica restringir los listeners a redes de confianza. Publicado el 18 de noviembre de 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5):** Bucle infinito (CWE-835) en el módulo `ngx_http_core_module`. Si el parámetro `ssl` está configurado en una directiva `listen` dentro del bloque `http` y TLSv1.3 está activado, una conexión TLS preparada puede provocar un bucle infinito en el worker al leer el cuerpo de la solicitud. Después, el worker deja de aceptar conexiones. Se trata de una denegación de servicio sin autenticación. Publicado el 18 de noviembre de 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5):** Uso de un recurso no inicializado (CWE-908) en el módulo `ngx_http_ssl_module`. Si se utiliza `ssl_session_cache shared:name:size` sin un archivo propio `ssl_session_ticket_key`, un atacante sin autenticación puede falsificar sesiones SSL de cliente y, en determinadas circunstancias, eludir la comprobación de certificados de cliente. Según la entrada CVE, no se ven afectados los sistemas con `ssl_session_tickets off`. Publicado el 14 de octubre de 2026.

La valoración CISA-ADP en las cinco entradas CVE es «Exploitation: none»; ninguna de las vulnerabilidades figura como incluida en el catálogo CISA KEV (a 2 de diciembre de 2026). Sin embargo, las entradas CVE de CVE-2026-123007 y CVE-2026-123633 remiten a investigaciones publicadas sobre ejecución remota de código, entre otras de Wiz, Rapid7 y Xint.io. Las notas de la versión no indican cuáles de las condiciones de configuración mencionadas (HTTP/2, proxy de correo, TLSv1.3, caché de sesiones) se aplican a un proxy de Zimbra con su configuración predeterminada.

## Paquetes modificados

Según las notas de la versión, 10.1.22 contiene exclusivamente paquetes para el proxy:

| Paquete | Versión |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

La versión de NGINX en el nombre del paquete sigue siendo 1.24.0; las correcciones se han retroportado y el cambio solo se refleja en el identificador de compilación. Por ello, los escáneres de vulnerabilidades que evalúan únicamente el número de versión de NGINX pueden seguir notificando las vulnerabilidades incluso después de la actualización. En ese caso, compruebe la versión instalada del paquete `zimbra-nginx`.

## Instalación del parche

Las notas de la versión remiten a la guía de instalación de parches para 10.1. Para sistemas con varios servidores, esta indica el orden LDAP, LDS, MTA, proxy y, por último, mailbox. Los parches son acumulativos, no hay reversión automática y, después de la actualización, no es posible volver a la versión anterior. Por ello, el fabricante recomienda realizar una copia de seguridad completa antes de cada parche, así como una copia de las configuraciones de terceros, como SAML, ya que el parche las sobrescribe.

En el servidor proxy con RHEL, los pasos según la guía son los siguientes (como `root`):

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

En Ubuntu, `apt-get update` sustituye los dos comandos `yum` para actualizar los metadatos, y el paquete se instala con `apt-get install zimbra-proxy-patch`; los reinicios del proxy y de Memcached son idénticos. Si SNMP está instalado en el servidor proxy, la guía menciona además el paquete `zimbra-snmp-components`. Para Ubuntu, la guía advierte que la clave GPG de los paquetes de Zimbra ha caducado y que debe obtenerse una clave nueva antes de la actualización; la guía incluye el comando correspondiente.

## Estado de soporte de otras ramas

En la página Zimbra Releases se indica para 10.0 el final del soporte general el 30 de junio de 2025 (último parche 10.0.18) y para 9.0 el final de la orientación técnica el 30 de junio de 2025 (último parche 46). La página no menciona una fecha de finalización para la rama 10.1 (a 2 de diciembre de 2026). Para las ramas más antiguas, la página no enumera ningún parche con las correcciones de NGINX.

## Procedimiento recomendado

La versión objetivo es 10.1.22. Dado que la versión solo modifica los paquetes del proxy, la actualización afecta a los servidores con función de proxy; en instalaciones que todavía no estén en 10.1.21, el parche acumulativo también contiene las correcciones de las versiones intermedias, que deben instalarse en todas las funciones en el orden indicado. Antes, cree una copia de seguridad completa, guarde las configuraciones SAML y de otros terceros, y reinicie el proxy y Memcached tras la instalación. Hasta que se instale la actualización, las entradas CVE recomiendan como soluciones alternativas restringir los listeners del proxy de correo a redes de confianza (CVE-2026-113425) y, para CVE-2026-97629, establecer `ssl_session_tickets off` o cargar claves de ticket desde un archivo mediante `ssl_session_ticket_key`; las fuentes no describen si estas opciones pueden configurarse de forma permanente en la configuración de proxy generada por Zimbra ni cómo hacerlo. Para 10.0 y 9.0 no se enumera ningún parche con estas correcciones; según la página de versiones, ambas ramas han llegado al final de soporte.

## Fuentes

1.  [Zimbra Wiki: Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22): notas de la versión con la fecha, los cinco identificadores CVE y la lista de paquetes.

2.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): resumen de versiones con el estado actual de parches y el final de soporte de 10.0 y 9.0.

3.  [Zimbra Wiki: Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation): pasos de instalación, orden en entornos con varios servidores e indicaciones sobre copias de seguridad y clave GPG.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): resumen de las correcciones de seguridad; las entradas para 10.1.22 aún faltaban el 2 de diciembre de 2026.

5.  [CVE.org: CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007): Integer Underflow en ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org: CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633): Use-after-free en ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org: CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425): Use-after-free en ngx_mail_proxy_module, CVSS 4.0 9.2, solución alternativa mediante redes de confianza.

8.  [CVE.org: CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899): bucle infinito con TLSv1.3 en ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org: CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629): sesiones SSL falsificadas en ngx_http_ssl_module, CVSS 4.0 8.3, con soluciones alternativas.

10.  [CVE-2026-73570: inyección de comandos de Zimbra mediante SNMP](/blog/zimbra-snmp-cve-2026-73570): artículo anterior sobre Zimbra acerca de la vulnerabilidad SNMP explotada, corregida en 10.1.20.
