---
title: "Rclone 1.76.0: numerosas correcciones de seguridad, de VFS y nuevos backends"
navTitle: "Rclone 1.76.0"
description: "Rclone 1.76.0, del 6 de noviembre de 2026, cierra vulnerabilidades de seguridad en serve, rc y varios backends, incluida una vulnerabilidad de proxy de autenticación en serve sftp con CVSS 8.1, corrige cinco errores en la capa VFS y bloquea por defecto las redirecciones de HTTPS a HTTP. Los operadores de montajes, servicios serve y rc deberían actualizar y revisar los cambios predeterminados."
date: "2026-11-11"
kategorie: "Rclone"
timeToRead: "7 min de lectura"
themen:
  - rclone
produkte:
  - "rclone"
protokolle:
  - "releases"
  - "storage"
slug: "rclone-1-76-0-numerosas-correcciones-de-seguridad-arreglos-de-vfs-y-nuevos-backends"
translationId: article-aa7be1fdff77b8cc
translationOf: rclone-1-76-0
translationSourceHash: 656ec69634638a0e21e69f2fbabe362ea68c2f0c24f793223bf6218d16ad132a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:33:33.305Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/rclone-1-76-0-numerosas-correcciones-de-seguridad-arreglos-de-vfs-y-nuevos-backends
---

# Rclone 1.76.0: numerosas correcciones de seguridad, de VFS y nuevos backends

Rclone 1.76.0 se publicó el 6 de noviembre de 2026, unas cuatro semanas después de la 1.75.2 (9 de octubre de 2026). El registro de cambios incluye veinte entradas en la sección Security, entre ellas una vulnerabilidad en el proxy de autenticación de `rclone serve sftp` con CVSS 8.1, filtraciones de credenciales durante redirecciones en los backends Swift, NetStorage, Seafile y Ulozto, así como varias salidas mediante enlaces simbólicos en el backend `local`. También hay cinco correcciones en la capa VFS, que utilizan `rclone mount` y los comandos serve, ampliaciones del backend S3, dos nuevos backends (Dosya e Infomaniak kDrive) y el nuevo comando `index`. Cambian algunos valores predeterminados: se rechazan las redirecciones de HTTPS a HTTP, los listeners TCP multipath están desactivados y los patrones glob en filtros se evalúan de forma más estricta. La versión está dirigida a quienes operan Rclone para montajes, sincronización, copias de seguridad o como servidor con `rclone serve` y `rclone rcd`. Encontrará información sobre montajes en contenedores en el artículo [Operar de forma fiable montajes de Rclone en Docker](/blog/rclone-mount-in-docker-container).

## Versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| 1.76.0 | 06.11.2026 | Versión de funcionalidades | Correcciones de seguridad en serve sftp (CVSS 8.1), rc, lib/http, local y cuatro backends; Go 1.27.3; cinco correcciones de VFS; protección contra redirecciones `--allow-https-downgrade`; nuevos backends Dosya e Infomaniak kDrive; comando `index` |

La versión más alta anterior era la 1.75.2. Hasta el 11 de noviembre de 2026 no hubo una versión de parche 1.76.x.

## Correcciones de seguridad con advisory

El proyecto Rclone publicó las siguientes vulnerabilidades como GitHub Security Advisory el 6 de noviembre de 2026. Todas indican la 1.76.0 como versión corregida y ninguna tiene asignado un ID de CVE (a 11 de noviembre de 2026, marcado como «CVE-PENDING» en el registro de cambios).

- **GHSA-66qv-66mg-9h74, CVSS 8.1 (High):** En `rclone serve sftp` con `--auth-proxy`, la clave de caché del proxy de autenticación no incluía el tipo de autenticación. Por ello, una clave pública conocida podía reutilizarse como contraseña si el proxy de autenticación trata de forma distinta la autenticación por clave y por contraseña, atacante y víctima usan el mismo nombre de usuario y la misma IP de cliente, y la entrada de caché sigue siendo válida (valor predeterminado: 300 segundos de inactividad). Las mismas IP de cliente pueden darse, por ejemplo, detrás de NAT, un host bastión o un balanceador de carga. Según el advisory, otros protocolos serve no están afectados. El campo de versiones afectadas indica «>= 1.51.0, <= 1.76.0», mientras que el de versión corregida indica 1.76.0; prevalece la entrada de corrección en el registro de cambios de 1.76.0.
- **GHSA-vmgx-g9c5-669p, CVSS 4.2:** En `serve sftp`, `serve ftp`, `serve http` y `serve webdav` con `--auth-proxy`, una revocación en el proxy de autenticación no surtía efecto mientras existiera una respuesta en caché. A partir de la 1.76.0, una revocación se aplica en un plazo de cinco minutos. `serve s3` no está afectado.
- **GHSA-hwj7-wp9g-wrv9, CVSS 5.3:** Mediante el tiempo de respuesta de la comprobación bcrypt se podía distinguir entre nombres de usuario válidos e inválidos con `--htpasswd` y `--user`. Entre los afectados están `serve http`, `serve webdav`, `serve restic`, `serve s3`, `rcd` con `--rc-htpasswd` y el endpoint de métricas con `--metrics-htpasswd`, en las versiones 1.56.0 a 1.75.2. Las contraseñas no se revelan.
- **GHSA-f8p4-8g4j-q3m2, CVSS 5.5:** Si el servidor rc se ejecuta sin autenticación HTTP, un cliente con acceso al puerto podía agotar la memoria del proceso enviando una gran solicitud JSON a un método no autorizado (denegación de servicio, versiones 1.46.0 a 1.75.2). La 1.76.0 limita el tamaño de la solicitud y rechaza llamadas no autorizadas antes de leer el cuerpo. Como solución alternativa, el advisory recomienda autenticación HTTP para rc y un límite de cuerpo en el proxy inverso; según el advisory, vincularlo a localhost no separa entre sí las cuentas de usuario locales.
- **GHSA-m97j-7x65-wh93, CVSS 4.8:** Los backends Swift, NetStorage y Seafile transmitían credenciales durante redirecciones a otro host o de HTTPS a HTTP. Esto solo puede explotarse si el endpoint configurado redirige por sí mismo, por ejemplo mediante un proxy. Como solución alternativa, el advisory recomienda exclusivamente endpoints `https://` y ningún proxy que degrade a HTTP.
- **GHSA-3xpx-hjg2-vrjh, CVSS 4.8:** El backend Ulozto enviaba los encabezados `X-Auth-Token` y `X-User-Token` durante las redirecciones de enlaces de descarga. Para ello, un atacante necesita una posición en la red desde la que pueda redirigir el tráfico del CDN.
- **GHSA-r5wv-vqqh-2r9c, CVSS 4.0:** Con `--links` y `--metadata`, el backend `local` podía escribir atributos `user.*` fuera del directorio de destino a través de un enlace simbólico inyectado. Hasta la actualización, el advisory recomienda no utilizar ambas opciones conjuntamente si terceros pueden influir en el destino.

Además, la 1.76.0 corrige en el backend `local` otros casos sin advisory propio en los que `MkdirMetadata`, `Remove`, `Rmdir` y `DirMove` podían actuar fuera del directorio raíz mediante enlaces simbólicos.

## Dependencias y cambios predeterminados

Rclone 1.76.0 se ha compilado con Go 1.27.3. El registro de cambios menciona CVE-2026-111943: Go añade en `crypto/x509` una lista de bloqueo para certificados intermedios comprometidos (CVSS 6.8 según la evaluación CISA-ADP; afectadas las versiones de Go anteriores a 1.26.10 y desde 1.27.0 hasta antes de 1.27.3). Además, se actualizaron `golang.org/x/net` a v0.62.0 y `github.com/andybalholm/brotli` a v1.2.7, este último por CVE-2026-111497; encontrará información sobre esta vulnerabilidad en el artículo sobre [CVE-2026-111497 en el decodificador Brotli](/blog/brotli-cve-2026-111497).

Los listeners TCP multipath están desactivados por defecto desde la 1.76.0. El registro de cambios lo justifica con CVE-2026-98432; la entrada de CVE describe un use-after-free en la pila TCP del kernel Linux (CVSS 9.8, corregido, entre otras versiones, en 6.1.190, 6.6.159, 6.12.113 y 6.18.56). Las actualizaciones del kernel de la distribución proporcionan la corrección propiamente dicha; Rclone solo reduce su propia superficie de ataque. El registro de cambios no menciona ninguna opción para volver a activarlos.

Resumen de los cambios de comportamiento predeterminado:

- **Redirecciones:** Rclone rechaza las redirecciones de HTTPS a HTTP. La nueva opción `--allow-https-downgrade` permite volver a aceptarlas.
- **Filtros:** `[!...]` en patrones glob es ahora una clase de caracteres negada; `[^...]` excluye `/`. Revise los archivos de filtros y las reglas `--include`/`--exclude` que usan tales clases antes de utilizarlos en producción con `--dry-run`.
- **local:** `--copy-links` ya no sigue bucles de enlaces simbólicos. Sin privilegios de root, Rclone ahora solo establece los propietarios que puede establecer un usuario normal. La falta de espacio de almacenamiento interrumpe ahora las transferencias multihilo con un error fatal.
- **Validación de parámetros:** Se rechazan valores de tamaño excesivos, NaN y duraciones que desbordan, así como especificaciones de tiempo `--bwlimit` sin dos puntos o con signo.
- **bisync:** `--max-delete` tiene en cuenta `--track-renames`; se rechazan los valores superiores a 100.
- **operations:** `--immutable` se aplica ahora también a `copyto`, `moveto` y a la copia de archivos individuales.
- **Obsoleto:** `--rc-web-gui` y, en `serve s3`, la opción `--no-cleanup`, que ahora es un alias del nuevo `--directory-markers`.

Tras la actualización, debería ejecutar una vez los scripts y unidades que invocan Rclone con parámetros fijos y comprobar si hay mensajes de error sobre valores rechazados.

## Montaje y caché VFS

Para `rclone mount`, el registro de cambios indica una corrección: las instancias de VFS no se liberaban cuando fallaban los montajes ni al desmontar. En la capa VFS, utilizada conjuntamente por Mount y los comandos serve, la 1.76.0 corrige cinco errores:

- Se perdía un truncate que reducía una archivo no almacenado en caché.
- Cambiar el nombre de un directorio mientras expiraba la caché de directorios provocaba un bloqueo.
- Las entradas virtuales permanecían en directorios eliminados.
- Tras un cambio de nombre que solo difería en mayúsculas/minúsculas o normalización Unicode, las entradas aparecían duplicadas.
- Las cargas de un archivo modificado no se iniciaban mientras el archivo seguía leyéndose.

El último punto afecta a montajes con caché VFS en los que se sigue leyendo un archivo modificado mientras debe cargarse. En tales configuraciones, observe la cola de carga después de la actualización y realice una prueba de escritura y lectura, como se describe en el [plan de pruebas para montajes de Rclone](/blog/cloud-mount-testen-dummy-pdfs).

## Backend S3 y Proton Drive

En el backend S3, Rclone ya no almacena temporalmente las cargas con Object Lock si se conoce el valor MD5 de la fuente. Es nuevo el comando de backend `link` con overrides firmados para encabezados de respuesta. Se añaden las regiones Fastly EU Central 1 y Scaleway IT-MIL, varias regiones Huawei OBS y los proveedores Autonomys Auto Drive, Clever Cloud Cellar, Infomaniak Swiss Backup, Neon Object Storage y RelAix.Storage. Las cargas multihilo calculan las sumas de comprobación en operaciones de lectura de 1 MiB; tras una restauración se muestra la Storage Class real. Se corrigieron `rmdir` en el nivel raíz con `--s3-directory-markers` y las URL prefirmadas para GCS, Linode y Ceph.

Para `rclone serve s3`, la 1.76.0 incorpora la opción `--directory-markers` y cambios en etiquetas, ETags, ETags multipartes y escrituras condicionales. También se corrige que los buckets no pudieran eliminarse después de una carga multiparte cancelada.

El registro de cambios de 1.76.0 no contiene ninguna entrada sobre el backend Proton Drive. Las últimas correcciones al respecto proceden de la 1.75.0 (lógica de reintentos, bloqueos en errores de validación, tiempos de modificación incorrectos) y de la 1.75.1 (los archivos cargados con la 1.75.0 no podían leerse en las aplicaciones de Proton). El artículo [Proton Drive en Linux](/blog/proton-drive-linux-status) describe el estado de la compatibilidad de Proton Drive con Linux.

## Otras novedades

Los dos nuevos backends son Dosya (Kaya) e Infomaniak kDrive. El nuevo comando `index` escribe listados estáticos de directorios en un remoto y, en ejecuciones posteriores, puede volver a indexar únicamente los directorios modificados. Rclone admite CRC-32C como hash, `sync` puede controlar el orden de las transferencias mediante patrones, y la vista de directorios de `serve http` y `serve webdav` está ordenada y rediseñada. Según el registro de cambios, la GUI ya no se considera beta. Las estadísticas ya no cuentan `totalBytes` dos veces en copias del lado del servidor, y `serve sftp` informa de un error al ejecutar `rmdir` sobre un archivo, en lugar de eliminarlo.

## Procedimiento recomendado

La versión objetivo es la 1.76.0. La actualización es especialmente urgente en sistemas con `rclone serve sftp --auth-proxy`, con `rclone rcd` o `--rc` sin autenticación HTTP, con servicios serve protegidos mediante `--htpasswd`, así como con remotos de tipo Swift, NetStorage, Seafile o Ulozto. En instalaciones a partir de los binarios oficiales, `rclone selfupdate` actualiza el archivo ejecutable y verifica la descarga mediante hash y firma; con `rclone selfupdate --check`, Rclone muestra antes qué versión se instalaría. Para instalaciones desde paquetes deb o rpm, la documentación indica `--package deb` o `--package rpm`. Los montajes y procesos serve en ejecución solo utilizarán la nueva versión después de reiniciarse. A continuación, revise las reglas de filtro con clases de caracteres, las programaciones `--bwlimit` y las configuraciones que dependen de redirecciones HTTP. El registro de cambios y la página de la versión no mencionan problemas conocidos para la 1.76.0 (a 11 de noviembre de 2026).

## Fuentes

1.  [Rclone: Changelog](https://rclone.org/changelog/): entradas sobre la 1.76.0 (6 de noviembre de 2026), así como sobre la 1.75.0 a la 1.75.2, con correcciones de seguridad y cambios en Mount, VFS, S3 y Proton Drive.

2.  [GitHub: rclone v1.76.0](https://github.com/rclone/rclone/releases/tag/v1.76.0): página de la versión con binarios y referencia al registro de cambios.

3.  [GitHub: Security Advisories de rclone](https://github.com/rclone/rclone/security/advisories): resumen de los advisories publicados el 6 de noviembre de 2026.

4.  [GHSA-66qv-66mg-9h74](https://github.com/rclone/rclone/security/advisories/GHSA-66qv-66mg-9h74): serve sftp, caché del proxy de autenticación sin tipo de autenticación, CVSS 8.1.

5.  [GHSA-vmgx-g9c5-669p](https://github.com/rclone/rclone/security/advisories/GHSA-vmgx-g9c5-669p): la revocación en el proxy de autenticación no surte efecto con una respuesta almacenada en caché, CVSS 4.2.

6.  [GHSA-hwj7-wp9g-wrv9](https://github.com/rclone/rclone/security/advisories/GHSA-hwj7-wp9g-wrv9): detección de nombres de usuario mediante temporización bcrypt con `--htpasswd`, CVSS 5.3.

7.  [GHSA-f8p4-8g4j-q3m2](https://github.com/rclone/rclone/security/advisories/GHSA-f8p4-8g4j-q3m2): agotamiento de memoria en el servidor rc mediante solicitudes JSON excesivamente grandes, CVSS 5.5.

8.  [GHSA-m97j-7x65-wh93](https://github.com/rclone/rclone/security/advisories/GHSA-m97j-7x65-wh93): filtraciones de credenciales durante redirecciones en Swift, NetStorage y Seafile, CVSS 4.8.

9.  [GHSA-3xpx-hjg2-vrjh](https://github.com/rclone/rclone/security/advisories/GHSA-3xpx-hjg2-vrjh): filtración de token durante redirecciones en el backend Ulozto, CVSS 4.8.

10.  [GHSA-r5wv-vqqh-2r9c](https://github.com/rclone/rclone/security/advisories/GHSA-r5wv-vqqh-2r9c): salida mediante enlace simbólico con `--links --metadata` en el backend local, CVSS 4.0.

11.  [CVE.org: CVE-2026-111943](https://www.cve.org/CVERecord?id=CVE-2026-111943): lista de bloqueo para certificados intermedios comprometidos en Go `crypto/x509`, corregido en Go 1.27.3.

12.  [CVE.org: CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432): use-after-free en la pila TCP del kernel Linux, CVSS 9.8, motivo de la desactivación de los listeners TCP multipath.

13.  [Rclone: rclone selfupdate](https://rclone.org/commands/rclone_selfupdate/): documentación sobre actualización automática, `--check` y `--package`.

14.  [CVE-2026-111497: vulnerabilidad en el decodificador Brotli](/blog/brotli-cve-2026-111497): información sobre la vulnerabilidad de Brotli que la 1.76.0 aborda mediante la actualización de dependencias.
