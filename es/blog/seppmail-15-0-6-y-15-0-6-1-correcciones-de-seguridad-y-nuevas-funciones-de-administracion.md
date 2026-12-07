---
title: "SEPPmail 15.0.6 y 15.0.6.1: correcciones de seguridad y nuevas funciones de administración"
navTitle: "SEPPmail 15.0.6"
description: "SEPPmail publicó en julio de 2026 la versión de parche 15.0.6 y el hotfix 15.0.6.1. Además de vulnerabilidades corregidas en la generación de PDF y el procesamiento de PGP, las versiones incorporan un campo MFA independiente, autenticación LDAP para la GUI de administración y correcciones en RuleEngine, Webmail y la API REST."
date: "2026-07-29"
kategorie: "SEPPmail"
timeToRead: "5 min de lectura"
themen:
  - seppmail
slug: "seppmail-15-0-6-y-15-0-6-1-correcciones-de-seguridad-y-nuevas-funciones-de-administracion"
translationId: "article-3046fc35b259929b"
draft: false
translationOf: seppmail-releases-15-0-6-und-15-0-6-1
translationSourceHash: 2fa5491ad2cf0aa6549374d851702c9e389ced43aaf48c389d08d86586723596
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:27:08.718Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/seppmail-15-0-6-y-15-0-6-1-correcciones-de-seguridad-y-nuevas-funciones-de-administracion
---

# SEPPmail 15.0.6 y 15.0.6.1: correcciones de seguridad y nuevas funciones de administración

SEPPmail publicó el 21 de julio de 2026 la versión de parche 15.0.6 y, un día después, el hotfix 15.0.6.1. La versión de parche corrige varias vulnerabilidades, actualiza OpenSSH y OpenSSL e incorpora mejoras apreciables para la administración. El hotfix corrige dos errores en RuleEngine que se introdujeron o se hicieron visibles con la versión 15.0.6. Los cambios también afectan a los appliances que funcionan como HIN Mailgateway, ya que se basan en el mismo firmware de SEPPmail.

## Hotfix 15.0.6.1 del 22 de julio de 2026

El hotfix corrige dos aspectos de RuleEngine. En primer lugar, un valor no definido en el objeto Message impedía que las entradas se escribieran en el registro de correo. De este modo, los mensajes afectados atravesaban el sistema sin quedar registrados. En segundo lugar, RuleEngine reconoce ahora la dirección de los correos electrónicos archivados para que su entrega se trate correctamente.

Quien ya haya instalado la versión 15.0.6 o tenga previsto actualizar debería pasar directamente a la 15.0.6.1.

Al parecer, los appliances HIN también han recibido el hotfix: un HIN Mailgateway con la versión instalada 15.0.6-RC-42-g278c81f84 indica ahora 15.0.6-RC-88-g916e513cc como próxima versión en la rama 15.0. Las denominaciones RC del firmware HIN no se pueden asignar directamente a una versión de SEPPmail, pero el momento en que se ofrece apunta al hotfix.

## Correcciones de seguridad en 15.0.6

La parte más importante de la versión de parche son tres correcciones en la arquitectura de seguridad:

- Se ha cerrado una posible vulnerabilidad de path traversal en la generación de PDF. Fue descubierta por InfoGuard.
- Todo el contenido descifrado mediante PGP se codifica ahora en Base64 para impedir la inyección de estructuras MIME.
- La función hashencrypt se ha migrado a AES-256-CBC con PBKDF2.

Además, se han actualizado las bibliotecas: OpenSSH 10.4 y OpenSSL 3.0.21 corrigen conjuntamente más de veinte CVE. Solo por estos puntos, la actualización es recomendable para sistemas productivos.

## Nuevas funciones para la administración

Tres cambios en la GUI de administración destacan en el uso diario:

- **Campo de entrada MFA independiente:** Ya no es necesario añadir el segundo factor a la contraseña, sino que dispone de su propio campo. Esto elimina una fuente de errores de larga data durante el inicio de sesión.
- **Autenticación LDAP para la GUI de administración:** Los administradores ya pueden autenticarse frente a un servidor LDAP externo en lugar de mantener cuentas locales en el appliance. La configuración se describe en el artículo sobre la [conexión de la GUI de administración a Active Directory](/blog/seppmail-admin-gui-ldap-authentifizierung). Aún estoy probando si HIN Mailgateway también ha recibido esta función y añadiré el resultado al artículo después; dado que HIN utiliza la misma base de firmware, parto de que sí.
- **Botón AutoRenew para MPKI:** En la configuración del conector MPKI, la renovación automática de certificados puede iniciarse manualmente mediante «Trigger AutoRenew...» .

Además, el appliance utiliza ahora de forma sistemática zonas horarias válidas (predeterminada: Europe/Zurich), y el System Object ID en System >> Advanced View se valida como OID válido.

## Procesamiento de correo y Webmail

Se han corregido cuatro aspectos en RuleEngine. El tratamiento del asunto funciona ahora también con codificaciones desconocidas. Los mensajes se rechazan si se solicita explícitamente una firma, pero no se puede crear; hasta ahora, dichos mensajes podían continuar sin firmar. Las copias archivadas pasan ahora por la función de entrega y, con ello, reciben cabeceras ARC. Y en los mensajes PGP sin datos MDC, los errores MDC se ignoran en lugar de interferir con el procesamiento.

En Webmail (GINA) se corrigieron cuatro errores: vuelve a funcionar la eliminación automática de cuentas no registradas tras expirar el período de gracia; la función hashdecrypt devolvía en determinados casos un resultado de descifrado falso positivo; al añadir un adjunto se vaciaban los campos Para y CC; y la salida de hora en los registros SMS era errónea.

## API REST, clúster y copia de seguridad

La API REST recibe correcciones en varios endpoints: /system/ifaliasconfig (gestión de valores null), /system/applySysconfig (configuración de acceso), /crypto/domain/{domainName} (carga de certificados de dominio), así como GET y POST /ssl/csr. El tiempo de espera para llamadas REST se ha aumentado de 300 a 900 segundos, lo que hace más fiables las solicitudes de larga duración, como cambios de configuración de mayor tamaño.

En el funcionamiento en clúster, una IP CARP existente bloqueaba hasta ahora la configuración IP de un miembro recién incorporado; esto se ha corregido. Antes de crear el snapshot diario, la copia de seguridad comprueba ahora adicionalmente si existe una base de datos dañada antes de escribir el snapshot.

## Relación con el fallo de inicio de sesión en 15.0.5

Al actualizar un clúster a la versión 15.0.5, el inicio de sesión podía fallar en ambos nodos. El patrón de error y la recuperación se describen en el artículo sobre el [fallo de inicio de sesión tras la actualización 15.0.5](/blog/hin-update-issue-version-15.0.5). El fabricante ya conocía entonces el problema y anunció una corrección para una versión posterior.

En las notas de la versión 15.0.6 aparece ahora exactamente una entrada que encaja con este patrón de error: «prevent password rehashing when cluster members use different firmware versions». Durante una actualización de clúster, los nodos funcionan inevitablemente de forma temporal con distintas versiones de firmware. Si un nodo vuelve a calcular hashes de contraseñas en esta fase y los replica en el clúster, los hashes ya no coinciden con la otra versión y el inicio de sesión falla en ambos nodos, exactamente como en el fallo observado entonces. Las notas de la versión no mencionan expresamente el fallo de inicio de sesión, pero la entrada cubre exactamente la configuración que lo había desencadenado. Por tanto, la causa queda abordada en la versión 15.0.6; el procedimiento de emergencia necesario en la 15.0.5, con la disolución del clúster, debería dejar de ser necesario en futuras actualizaciones.

## Correcciones menores

En el registro de correo se corrigió la ordenación por fecha, que hasta ahora ordenaba alfabéticamente en lugar de cronológicamente, y el tamaño mostrado de los mensajes LFT vuelve a ser correcto. Los accesos a cabeceras X inexistentes ya no se registran. El conector CertCentral de MPKI gestiona de forma más robusta los errores de entrada y REST.

## Valoración

Los dos errores de RuleEngine corregidos por el hotfix aconsejan omitir la versión 15.0.6 e instalar directamente la 15.0.6.1. En clústeres, cree snapshots de ambos nodos antes de actualizar y respete el orden de actualización indicado en la documentación del fabricante. El fallo de inicio de sesión en la versión 15.0.5 demostró por qué esta preparación no es un mero formalismo.

## Fuentes

1.  [Documentación de SEPPmail – «Revision History»](https://docs.seppmail.com/ch/20_revision-history.html): notas oficiales de la versión 15.0.6 y 15.0.6.1 con todos los detalles.

2.  [HIN Mailgateway 15.0.5: solucionar el fallo de inicio de sesión tras la actualización del clúster](/blog/hin-update-issue-version-15.0.5): por qué los snapshots y el orden correcto de actualización son decisivos en el clúster.
