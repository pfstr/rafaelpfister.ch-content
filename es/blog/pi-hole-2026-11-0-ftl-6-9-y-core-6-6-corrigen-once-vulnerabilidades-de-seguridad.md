---
title: "Pi-hole 2026.11.0: FTL 6.9 y Core 6.6 corrigen once vulnerabilidades de seguridad"
navTitle: "Pi-hole 2026.11.0"
description: "La imagen Docker Pi-hole 2026.11.0 reúne FTL v6.9 y Core v6.6 y corrige, entre otros problemas, la ejecución de código por parte de un administrador mediante files.gravity (CVSS 7.2), así como varias vulnerabilidades de enlaces simbólicos en el instalador. Los filtros regex, webserver.acl y la API de sesiones se comportan en parte de forma diferente; revise estos puntos después de actualizar."
date: "2026-11-12"
kategorie: "Redes y DNS"
timeToRead: "7 min de lectura"
themen:
  - smart-home-iot
produkte:
  - "pihole"
protokolle:
  - "releases"
  - "dns"
  - "container"
slug: "pi-hole-2026-11-0-ftl-6-9-y-core-6-6-corrigen-once-vulnerabilidades-de-seguridad"
translationId: article-0eb045e8f65bedd0
translationOf: pihole-2026-11-0
translationSourceHash: 40fc4eb0e3e789a18e4ff99254170e9dec7bb7182e65d094113f0d509b32f3e8
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:30:08.398Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/pi-hole-2026-11-0-ftl-6-9-y-core-6-6-corrigen-once-vulnerabilidades-de-seguridad
---

# Pi-hole 2026.11.0: FTL 6.9 y Core 6.6 corrigen once vulnerabilidades de seguridad

Pi-hole publicó el 11 de noviembre de 2026 la imagen Docker 2026.11.0. Incluye Pi-hole FTL v6.9 y Pi-hole Core v6.6, publicados el mismo día; según el fabricante, la Web Interface se mantiene en v6.6.1. Las dos versiones de los componentes corrigen once avisos de seguridad, entre ellos cuatro con gravedad High (CVSS 7.2 a 7.3). FTL v6.9 también actualiza dnsmasq, SQLite y el motor regex TRE, y modifica el comportamiento de los filtros regex, `webserver.acl` y partes de la API. La versión está dirigida a todos los operadores de Pi-hole, tanto en contenedores Docker como en instalaciones bare metal. Según las notas de la versión, la predecesora 2026.10.1 del 31 de octubre de 2026 incorporó principalmente una imagen base Alpine actualizada (3.24.3).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos principales |
|---|---|---|---|
| Docker 2026.11.0 | 11.11.2026 | Lanzamiento de imagen | reúne FTL v6.9, Core v6.6 y Web v6.6.1; `setpriv` en lugar de `sudo`, logrotate mediante la crontab del contenedor |
| FTL v6.9 | 11.11.2026 | Lanzamiento menor | siete avisos (uno High), dnsmasq v2.93+42, SQLite 3.54.1, actualización de TRE con cambios en el comportamiento de regex |
| Core v6.6 | 11.11.2026 | Lanzamiento menor | cinco avisos (cuatro High, uno Medium), el instalador solo escribe en `/etc/pihole` como usuario `pihole` |
| Web v6.6.1 | 17.10.2026 | sin cambios | ninguna versión nueva en este lanzamiento |

## Correcciones de seguridad con gravedad High

Los avisos se publicaron el 11 de noviembre de 2026. En ese momento no se había asignado ningún ID de CVE a los avisos revisados; según el texto del aviso relativo a `files.gravity`, se ha solicitado uno (a fecha de 12 de noviembre de 2026).

- **GHSA-pj9m-9623-2g75 (FTL) y GHSA-cq9w-mv93-mxh7 (Core), CVSS 7.2:** Ejecución de código por parte de un administrador autenticado (CWE-78, CWE-89). FTL 6.8 había relajado la validación de rutas, de modo que `files.gravity` podía contener una comilla simple. `gravity.sh` insertaba este valor sin protección en una sentencia SQL `ATTACH`; mediante la shell sqlite3 de FTL se podían ejecutar así comandos del sistema operativo como usuario `pihole`, tanto en instalaciones Docker como bare metal, según el aviso. Están afectadas las versiones de Core hasta la 6.5 y FTL 6.8. Core ahora escapa el valor y FTL vincula la ruta como parámetro en Teleporter. El fabricante subraya que ambos paquetes deben actualizarse conjuntamente.
- **GHSA-wp3p-45h3-2v82 (Core), CVSS 7.3:** Corrección incompleta de las vulnerabilidades de enlaces simbólicos de octubre (CWE-59, CWE-61). `pihole -r` y `pihole -up` seguían enlaces simbólicos en `/etc/pihole` al escribir `install.log`, `migration_backup_v6` y `hosts/custom.list`. El requisito es ejecución de código como usuario `pihole` y un administrador que posteriormente inicie una reparación o actualización como root. Están afectadas las versiones hasta la 6.5.
- **GHSA-5w4v-f65m-323f (Core), CVSS 7.3:** root seguía enlaces simbólicos y rutas de la configuración al descargar `macvendor.db`, en `pihole checkout` y en `pihole uninstall`.
- **GHSA-jvg9-fm8x-2jqq (Core), CVSS 7.3:** `pihole -d` seguía enlaces simbólicos en directorios propiedad del usuario `pihole`. root podía así copiar archivos arbitrarios al registro de depuración y sobrescribir otros o cambiar su propietario.

Por ello, Core v6.6 solo escribe `install.log`, la copia de seguridad de migración, `hosts/custom.list` y `macvendor.db` como usuario `pihole`. `pihole -d` tampoco trabaja ya como root en estos directorios.

## Hashes de contraseñas en el registro de depuración

**GHSA-qfq3-88xg-765w (Core), CVSS 5.3:** El registro de depuración de `pihole -d`, y por tanto también las cargas al servicio Tricorder, contenían el hash de la contraseña web, el hash de la contraseña de la aplicación y el secreto TOTP. Core v6.6 elimina estos valores del registro. Si ha cargado un registro de depuración en el pasado, el fabricante recomienda cambiar la contraseña y las contraseñas de aplicaciones, y volver a configurar la autenticación de dos factores.

## Correcciones de seguridad con gravedad Low en FTL

- **GHSA-x6xh-vxcm-g8rm, CVSS 3.8:** Las sesiones de aplicaciones sin `webserver.api.app_sudo` y las sesiones de CLI podían listar todas las sesiones de API y finalizar cualquiera de ellas.
- **GHSA-87wp-wm3p-8cxm, CVSS 3.7:** Las entradas IPv4 en `webserver.acl` no se aplicaban a clientes IPv4 en un `webserver.port` de doble pila como `+80`.
- **GHSA-cg4p-5r3r-m54p, CVSS 3.1:** Un cambio de contraseña mediante `pihole-FTL --config` o `pihole setpassword` podía revertirse mediante una escritura simultánea de configuración a través de la API; en ese caso, la contraseña antigua y sus sesiones seguían siendo válidas.
- **GHSA-fj2f-pgf2-j888, CVSS 2.2:** Las consultas registradas con `misc.privacylevel` 3 podían llegar a la base de datos a largo plazo después de bajar el nivel.
- **GHSA-9mh9-95wj-4w4q y GHSA-9hh4-j8jf-6c96, ambos CVSS 2.2:** Un bloqueo al leer las métricas durante la recarga de un archivo hosts, así como un use-after-free durante una importación de Teleporter en formato v5. Ambos requieren una sesión válida.

## Comportamiento modificado tras la actualización

Según las notas de la versión, FTL v6.9 no es deliberadamente una v6.8.1, ya que la actualización de TRE modifica la evaluación de algunos filtros regex guardados:

- **Regex:** Un límite inferior ausente (`{,n}`, `{,}`) significa ahora `{0,n}` o `{0,}`. Se rechazan más de tres grupos anidados con coincidencia aproximada y referencias inversas en repeticiones sin límite.
- **DNS local:** Se rechazan las entradas de `dns.cnameRecords` con nombres de dominio no válidos o un TTL que no cabe en un entero.
- **webserver.acl:** Las entradas IPv4 se aplican en todos los puertos, incluidos los puertos de doble pila. Las entradas IPv6, salvo `::ffff:a.b.c.d`, solo coinciden con clientes IPv6; por tanto, `[::]/0` ya no permite clientes IPv4.
- **API de sesiones:** Las sesiones de aplicaciones sin `webserver.api.app_sudo` y las sesiones de CLI reciben el estado 403 con `GET /api/auth/sessions` y `DELETE /api/auth/session/{id}`. Una sesión puede seguir finalizándose a sí misma con `DELETE /api/auth`.
- **Servidor web:** Se rechazan las solicitudes con más de 64 cabeceras. `/api/info/system` devuelve un error en lugar de valores nulos cuando no se pueden leer los promedios de carga.
- **API DHCP:** `DELETE /api/dhcp/leases/{ip}` responde con 503 en lugar de 400 si el resolvedor no ha procesado la solicitud a tiempo.
- **Contraseña:** Una contraseña establecida mediante `pihole setpassword` o `pihole-FTL --config` ya no se sobrescribe con el siguiente cambio de configuración en la Web Interface.

Tras la actualización, revise los filtros regex con límites inferiores o referencias inversas, las entradas en `webserver.acl` (en particular `[::]/0`) y los scripts o integraciones que enumeran o finalizan sesiones con contraseñas de aplicaciones.

## DNS, DHCP y otras correcciones en FTL v6.9

El dnsmasq integrado se actualiza a v2.93+42 e incluye además una corrección en `blockdata_alloc()` que aún no se ha incorporado upstream. Según las notas de la versión, se corrigen, entre otros problemas, una lectura heap out-of-bounds en `zone_status()` (DNSSEC), una escritura heap out-of-bounds en `blockdata_read()`, un desbordamiento del búfer de nombres DNS, un off-by-one en la opción DHCPv6 FQDN, así como SERVFAIL en respuestas wildcard de mayor profundidad y respuestas perdidas con TCP pipelining. Con DNSSEC activado, dnsmasq reserva ranuras TCP adicionales para sus propias consultas de validación, de modo que la validación también funcione cuando los clientes agotan el límite de conexiones TCP. El upstream sin filtrar de Quad9 se marca ahora como validador de DNSSEC.

En la configuración y la API, FTL v6.9 corrige, entre otros problemas, cambios perdidos con dos modificaciones simultáneas de configuración, un trabajador TCP que retenía `pihole.toml.lock` hasta 300 segundos y variables `FTLCONF_` ignoradas cuando FTL se iniciaba sin `pihole.toml`. Antes, el servidor web podía quedarse bloqueado con una carga de CPU del 100 % y dejar de aceptar conexiones. En contenedores, `/api/info/system` informaba hasta ahora de la carga del host. También es relevante para la operación que `gravity.db` solo se vuelve a abrir cuando el archivo ha cambiado; según el fabricante, esto representaba la mayor parte de la carga de CPU de FTL en inactividad. SQLite se actualiza a 3.54.1.

## Cambios en Core v6.6 y en la imagen Docker

Core v6.6 cambia, al reducir privilegios de root al usuario `pihole`, de `sudo` a `setpriv`; por tanto, `sudo` deja de ser una dependencia. Según el fabricante, los comandos administrativos como `pihole -up` siguen requiriendo privilegios de root. La rotación de registros pasa ahora a estar a cargo del logrotate diario del sistema; se elimina la rotación nocturna forzada de Pi-hole porque entraba en conflicto con la ejecución del sistema y rotaba los registros dos veces. Otras correcciones afectan a `pihole flush quiet`, `pihole updatechecker` y a una advertencia cuando un repositorio local para git no está marcado como seguro (hasta ahora, `pihole -v` mostraba entonces solo N/A). Se eliminó la capacidad no necesaria `CAP_IPC_LOCK`.

La imagen Docker adopta el cambio a `setpriv` y programa la rotación de registros mediante la crontab del contenedor. La imagen nocturna se construye ahora desde la rama `development`.

## Procedimiento recomendado

La versión objetivo es la imagen Docker 2026.11.0 o, en instalaciones bare metal, FTL v6.9 con Core v6.6. Dado que la vulnerabilidad a través de `files.gravity` solo se corrige con ambos componentes, debería actualizar FTL y Core conjuntamente. Antes, cree una copia de seguridad con Teleporter (Settings, Teleporter en la Web Interface o `pihole-FTL --teleporter`), como recomienda el fabricante, y lea los changelogs debido a los cambios de comportamiento. Actualice las instalaciones bare metal con `pihole -up`. Según la documentación, `pihole -up` y `pihole -r` están desactivados en el contenedor; allí debe sustituir la imagen. Con Docker Compose, ejecute los siguientes comandos en el directorio de `docker-compose.yml`, según la documentación:

```bash
docker compose pull
docker compose down
docker compose up -d
```

Para instalaciones con `docker run`, la documentación indica `docker pull pihole/pihole:latest`, seguido de `docker stop pihole` y `docker rm pihole`, y un nuevo `docker run` con los argumentos anteriores. Si anteriormente cargó un registro de depuración, cambie además las contraseñas y vuelva a configurar 2FA. Las notas de la versión no contienen indicaciones sobre problemas conocidos ni plazos de soporte (a fecha de 12 de noviembre de 2026).

## Fuentes

1.  [GitHub: pi-hole/docker-pi-hole Release 2026.11.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.11.0): Notas de la versión de la imagen Docker con versiones de componentes, cambios de Docker y lista de los once avisos.

2.  [GitHub: pi-hole/FTL Release v6.9](https://github.com/pi-hole/FTL/releases/tag/v6.9): Correcciones de seguridad, actualización de dnsmasq y SQLite, cambios de comportamiento en regex, ACL y API.

3.  [GitHub: pi-hole/pi-hole Release v6.6](https://github.com/pi-hole/pi-hole/releases/tag/v6.6): Correcciones de seguridad de Core, cambio a setpriv, cambios en la rotación de registros.

4.  [GitHub: pi-hole/web Release v6.6.1](https://github.com/pi-hole/web/releases/tag/v6.6.1): Estado de la Web Interface del 17 de octubre de 2026, sin cambios en 2026.11.0.

5.  [GitHub: pi-hole/docker-pi-hole Release 2026.10.1](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.10.1): Imagen predecesora con Alpine 3.24.3.

6.  [GitHub Advisory GHSA-pj9m-9623-2g75](https://github.com/pi-hole/FTL/security/advisories/GHSA-pj9m-9623-2g75): Ejecución de código de administrador mediante files.gravity, CVSS 7.2, versiones afectadas y corregidas, CVE solicitado.

7.  [GitHub Advisory GHSA-wp3p-45h3-2v82](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-wp3p-45h3-2v82): Corrección incompleta de enlaces simbólicos en el instalador, CVSS 7.3, requisitos.

8.  [Pi-hole Blog: Pi-hole FTL v6.9 and Core v6.6 released](https://pi-hole.net/blog/2026/11/11/pi-hole-ftl-v6-9-and-core-v6-6-released/): Anuncio con indicaciones de actualización y recomendación tras cargas de registros de depuración.

9.  [Pi-hole Docs: Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/): Comandos de actualización para Docker Compose y docker run; pihole -up está desactivado en el contenedor.
