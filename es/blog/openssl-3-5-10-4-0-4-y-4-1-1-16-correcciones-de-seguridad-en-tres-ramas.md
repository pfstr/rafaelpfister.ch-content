---
title: "OpenSSL 3.5.10, 4.0.4 y 4.1.1: 16 correcciones de seguridad en tres ramas"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 y la versión LTS 3.5.10 se publicaron el 1 de diciembre de 2026 y corrigen hasta 16 CVE, principalmente en QUIC, ECH, AES-GCM-SIV y la validación de certificados. Los operadores y responsables de paquetes deberían actualizar a la nueva versión de su rama; la 3.6 ya no figura entre las versiones compatibles."
date: "2026-12-01"
kategorie: "seguridad"
timeToRead: "6 min de lectura"
themen:
  - e-mail-verschluesselung
produkte:
  - "openssl"
protokolle:
  - "releases"
  - "tls"
slug: "openssl-3-5-10-4-0-4-y-4-1-1-16-correcciones-de-seguridad-en-tres-ramas"
translationId: article-4025ee079d05a9ce
translationOf: openssl-4-1-1
translationSourceHash: f1e788275eb23a043eb0458a5ea74bbcaae9c29f855a934dc586248fd826bdc8
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T16:15:15.070Z
translationReview: required
url: https://rafaelpfister.ch/es/blog/openssl-3-5-10-4-0-4-y-4-1-1-16-correcciones-de-seguridad-en-tres-ramas
---

# OpenSSL 3.5.10, 4.0.4 y 4.1.1: 16 correcciones de seguridad en tres ramas

El proyecto OpenSSL publicó las versiones 4.1.1, 4.0.4 y 3.5.10 el 1 de diciembre de 2026. Son versiones exclusivamente de parches: 4.1.1 y 4.0.4 corrigen 16 CVE cada una, mientras que 3.5.10 corrige 13. Tres vulnerabilidades de 4.1.1 y 4.0.4 afectan a Encrypted Client Hello (ECH) y a la codificación ASN.1; las demás afectan a QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS y la validación de CRL. El proyecto clasifica la vulnerabilidad corregida más grave como «Moderate» en 4.1.1 y 4.0.4, y como «Low» en 3.5.10. Además, 4.1.1 corrige dos problemas conocidos de DTLS 1.3 de 4.1.0. Las versiones se dirigen a quienes compilan OpenSSL por sí mismos o lo distribuyen con aplicaciones, así como a operadores de sistemas y appliances cuyos fabricantes integran OpenSSL; en pasarelas de correo como SEPPmail, las nuevas versiones solo llegan con una actualización de firmware del fabricante (véase, por ejemplo, [SEPPmail 15.0.7, 15.1.0 y 15.1.0.1](/blog/seppmail-releases-15-1-0-1), donde se introdujo OpenSSL 3.5.8).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos principales |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Versión de parche (LTS) | 13 CVE, clasificación máxima «Low», soporte hasta el 08.04.2030 |
| 4.0.4 | 01.12.2026 | Versión de parche | 16 CVE, incluidos ECH y ASN.1, clasificación máxima «Moderate», soporte hasta el 14.05.2027 |
| 4.1.1 | 01.12.2026 | Versión de parche | como 4.0.4, además de dos correcciones de DTLS 1.3 (Known Issues de 4.1.0), soporte hasta el 23.11.2027 |

## Correcciones de seguridad anunciadas previamente

OpenSSL ya había publicado doce de las vulnerabilidades antes de la versión, en tres avisos (10, 17 y 24 de noviembre de 2026), y anunció que las versiones con las correcciones seguirían el 1 de diciembre de 2026. Hasta entonces, las correcciones solo estaban disponibles en el repositorio Git. Las doce se clasifican como «Low» y afectan respectivamente a las ramas 4.1, 4.0 y 3.5. Según los avisos, en todos los casos el código afectado queda fuera del límite del módulo FIPS; los módulos FIPS no se ven afectados.

**QUIC:**

- **CVE-2026-88822:** La detección automática de la dirección del par utiliza bytes de pila no inicializados. Como consecuencia, se produce una dirección no válida, conexiones interrumpidas y una posible divulgación de datos de pila a observadores de la red.
- **CVE-2026-95691:** Un servidor malicioso puede provocar una lectura use-after-free en el cliente QUIC mediante tramas `CRYPTO` reenviadas (denegación de servicio o filtración de unos pocos bytes de datos del heap).
- **CVE-2026-124709:** Un servidor QUIC que rechaza streams abiertos por el extremo opuesto conserva su estado hasta el final de la conexión si el par los restablece. Un cliente puede así hacer que la memoria del servidor crezca sin límites; la configuración predeterminada alcanza esta ruta. CISA evalúa la vulnerabilidad en la entrada CVE con CVSS 3.1 7.5, explotación «none».
- **CVE-2026-84785:** Muchos fragmentos de stream fuera de orden pueden agotar la memoria de un servidor. Solo se ven afectadas las aplicaciones que aceptan streams entrantes; la política predeterminada los rechaza. Evaluación de CISA en la entrada CVE: CVSS 3.1 6.5, explotación «none».
- **CVE-2026-107494:** Una cola ilimitada de tramas `RETIRE_CONNECTION_ID` permite a un par malicioso provocar una condición de falta de memoria.

**Criptografía y certificados:**

- **CVE-2026-88823:** AES-GCM-SIV trata una actualización de AAD de longitud cero como un restablecimiento de todos los Additional Authenticated Data suministrados hasta entonces. Estos datos dejan de estar protegidos y pueden falsificarse.
- **CVE-2026-95692:** AES-GCM-SIV lee fuera del búfer si el IV es demasiado corto y trunca un IV demasiado largo, en lugar de rechazarlo. Esto debilita la vinculación entre el IV y la etiqueta.
- **CVE-2026-107496:** `CMS_encrypt()` entra en un bucle infinito cuando un certificado EC manipulado especifica el orden de grupo 1. A partir de 4.0, solo se ven afectadas las compilaciones con `enable-ec_explicit_curves`. La vulnerabilidad también afecta a 3.0, 1.1.1 y 1.0.2; las correcciones para ellas (3.0.24, 1.1.1zk, 1.0.2zt) solo las reciben los clientes con Premium Support.
- **CVE-2026-121482:** Las aplicaciones que verifican CMS o PKCS#7 SignedData con la validación de CRL activada pueden verse sometidas a una alta carga de CPU con un mensaje preparado. Para las pasarelas que validan firmas S/MIME con validación de CRL, esta es la vulnerabilidad más relevante del paquete.
- **CVE-2026-107493:** Use-after-free en `PEM_X509_INFO_read_bio_ex()` cuando una aplicación proporciona una pila existente y sigue utilizándola después de una operación de lectura fallida. Los propios llamadores de OpenSSL no se ven afectados.

**TLS y DANE:**

- **CVE-2026-35190:** Los servidores que establecen `SSL_CTX_set_cert_flags()` con `SSL_CERT_FLAG_SUITEB_128_LOS` y mantienen TLS 1.3 activado leen más allá de un array estático durante el procesamiento de key shares. Los datos no se envían al cliente; en compilaciones reforzadas, el proceso puede bloquearse. Las configuraciones predeterminadas no alcanzan el código.
- **CVE-2026-84786:** Los clientes TLS que combinan DANE con PKI clásica pueden bloquearse debido a una desreferenciación NULL. Según el aviso, los clientes DANE para SMTP no se ven afectados.

## Vulnerabilidades publicadas junto con la versión

Las notas de la versión en GitHub mencionan cuatro CVE para los que, a fecha de 1 de diciembre de 2026, no existe una entrada en la página de avisos de OpenSSL ni una entrada CVE publicada. Por ello, todavía falta una clasificación por CVE; solo se conoce la clasificación más alta por versión.

- **CVE-2026-120665:** Omisión de la comprobación del nombre del servidor en ECH tras un `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Crecimiento ilimitado del búfer de transcripción ECH mediante mensajes `ClientHello` repetidos (4.1.1, 4.0.4).
- **CVE-2026-120667:** Desbordamiento de búfer del heap al volver a codificar elementos ASN.1 almacenados en caché por encima de `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignora Additional Authenticated Data que se proporciona después del texto sin cifrar (4.1.1, 4.0.4, 3.5.10).

Dado que 3.5.10 también contiene CVE-2026-120666 y allí se alcanza como máximo «Low», la clasificación «Moderate» de 4.1.1 y 4.0.4 procede de una de las tres vulnerabilidades que solo afectan a las ramas 4.x. Las fuentes aún no revelan cuál es (a fecha de 1 de diciembre de 2026).

## Correcciones de DTLS en 4.1.1

4.1.1 corrige dos errores de DTLS 1.3 que figuraban como Known Issues para 4.1.0: el tratamiento de mensajes `KeyUpdate` entrantes mientras aún están pendientes mensajes propios como `KeyUpdate`, `NewSessionTicket` o `CertificateRequest` (issue #32878), y el caso en que un `ACK` llega al primer flight enviado antes del primer flight del extremo opuesto (issue #33242). 4.0.4 y 3.5.10 no incluyen estos cambios.

## Estado de soporte de las ramas

Según la Release Strategy de OpenSSL (a fecha de 1 de diciembre de 2026), se admiten tres ramas: 3.5 como LTS hasta el 8 de abril de 2030, 4.0 hasta el 14 de mayo de 2027 y 4.1 hasta el 23 de noviembre de 2027. 3.0, 1.1.1 y 1.0.2 solo reciben correcciones de seguridad mediante Extended Support de pago. La 3.6 no figura como versión compatible ni en la página Release Strategy ni en la tabla de descargas, y los avisos de noviembre de 2026 indican que 3.6 no se analizó. La última versión de esta rama fue 3.6.5, del 29 de septiembre de 2026. Las fuentes consultadas no indican una fecha explícita de fin de vida para 3.6.

## Problemas conocidos

Los dos Known Issues de 4.1.0 relativos a DTLS 1.3 (#32878 y #33242) se corrigen con 4.1.1. Las notas de las tres versiones no mencionan Known Issues abiertos (a fecha de 1 de diciembre de 2026).

## Procedimiento recomendado

Actualice dentro de su rama: de 3.5.x a 3.5.10, de 4.0.x a 4.0.4 y de 4.1.0 a 4.1.1. Para sistemas operados a largo plazo, 3.5 es la opción más lógica al ser la única rama LTS. Debería migrar los sistemas con OpenSSL 3.6 a una rama compatible, ya que 3.6 no recibe ninguna de estas correcciones. Priorice los servicios que ofrecen QUIC como servidor, utilizan ECH o verifican firmas CMS y S/MIME con validación de CRL. En appliances y paquetes de distribución, la corrección llega a través de la actualización del fabricante o de la distribución correspondiente; compruebe qué versión de OpenSSL contiene el próximo firmware o paquete.

## Fuentes

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): notas de la versión con 16 CVE, clasificación máxima «Moderate» y correcciones de DTLS 1.3.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): notas de la versión y fecha de 4.0.4 y 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): avisos del 10, 17 y 24 de noviembre de 2026 con impacto, versiones afectadas y estado FIPS.

4.  [OpenSSL Security Advisory del 10 de noviembre de 2026](https://openssl-library.org/news/secadv/20261110.txt): cinco vulnerabilidades, anuncio de las versiones para el 1 de diciembre de 2026 y ramas no analizadas.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): crecimiento de memoria QUIC con streams rechazados, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): reensamblaje de fragmentos QUIC, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): plazos de soporte para 3.5 (LTS), 4.0 y 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): ramas compatibles e indicación de que las versiones no listadas ya no reciben soporte.

9.  [SEPPmail 15.0.7, 15.1.0 y 15.1.0.1](/blog/seppmail-releases-15-1-0-1): ejemplo de un appliance que distribuye OpenSSL 3.5 con la actualización de firmware.

10.  [Probar SMTP en Linux](/blog/smtp-verbindung-testen-linux): pruebas TLS contra servidores de correo con herramientas de OpenSSL.
