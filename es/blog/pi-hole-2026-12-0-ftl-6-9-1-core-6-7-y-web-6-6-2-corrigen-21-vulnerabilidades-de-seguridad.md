---
title: "Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 y Web 6.6.2 corrigen 21 vulnerabilidades de seguridad"
navTitle: "Pi-hole 2026.12.0"
description: "La imagen de Docker Pi-hole 2026.12.0 reúne FTL v6.9.1, Core v6.7 y Web v6.6.2, y corrige 21 avisos de seguridad, incluido un fallo de FTL sin autenticación (CVSS 7.5). Actualice pronto y compruebe después la desactivación temporal del bloqueo, las instalaciones SysV y el directorio de la interfaz web."
date: "2026-12-20"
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
slug: "pi-hole-2026-12-0-ftl-6-9-1-core-6-7-y-web-6-6-2-corrigen-21-vulnerabilidades-de-seguridad"
translationId: article-cd1f47c6ddb5325e
translationOf: pihole-2026-12-0
url: https://rafaelpfister.ch/es/blog/pi-hole-2026-12-0-ftl-6-9-1-core-6-7-y-web-6-6-2-corrigen-21-vulnerabilidades-de-seguridad
translationSourceHash: 920fd94f9c6085945a6cdc115730f24d3aafcc0b25498ea8c7495460850f45a6
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:20:27.899Z
translationReview: automatic
---

# Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 y Web 6.6.2 corrigen 21 vulnerabilidades de seguridad

Pi-hole publicó la imagen de Docker 2026.12.0 el 20 de diciembre de 2026. Incluye Pi-hole FTL v6.9.1, Pi-hole Core v6.7 y Web Interface v6.6.2, publicados el mismo día. En conjunto, las versiones corrigen 21 avisos de seguridad en FTL, Core, Web Interface e imagen de Docker, siete de ellos con gravedad High (CVSS 7.1 a 7.5). Según el fabricante, cuatro vulnerabilidades pueden explotarse sin autenticación, incluido un fallo de FTL mediante JSON anidado que detiene conjuntamente DNS, DHCP y Web Interface. Un aviso afecta a la corrección incompleta de `files.gravity` de la versión anterior. Además, FTL y Core cambian el comportamiento al desactivar temporalmente el bloqueo, en instalaciones SysV y con `pihole -up`. La versión está dirigida a todos los operadores de Pi-hole, tanto en contenedores Docker como en instalaciones bare metal. El estado anterior se describe en el artículo sobre [Pi-hole 2026.11.0](/blog/pihole-2026-11-0).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos principales |
|---|---|---|---|
| Docker 2026.12.0 | 20.12.2026 | Lanzamiento de imagen | reúne FTL v6.9.1, Core v6.7 y Web v6.6.2; la tarea semanal de Gravity se ejecuta como `pihole`, Alpine 3.25.1, lista de bloqueo predeterminada en volúmenes nuevos |
| FTL v6.9.1 | 20.12.2026 | Lanzamiento de parche | doce avisos (tres High), dnsmasq v2.93+73, desactivación temporal del bloqueo solo en memoria |
| Core v6.7 | 20.12.2026 | Lanzamiento menor | seis avisos (tres High), `pihole -up` requiere un directorio de Web Interface propiedad de root, inicio de FTL bajo SysV mediante `setpriv` |
| Web v6.6.2 | 20.12.2026 | Lanzamiento de parche | dos avisos (Low) sobre inyección HTML |

Según las notas de la versión, FTL v6.9.1 es una retroportación de correcciones de la rama `development` a v6.9, sin incluir el trabajo de v7. FTL v6.9.1 y Core v6.7 están coordinados: solo con Core v6.7, `pihole status` muestra correctamente el estado del bloqueo durante una desactivación limitada en el tiempo.

## Correcciones de seguridad con gravedad High

Los avisos se publicaron el 20 de diciembre de 2026. Los avisos revisados no tenían asignado ningún ID CVE (a fecha de 20 de diciembre de 2026).

- **GHSA-x9cg-8x46-m9cp (FTL), CVSS 7.5:** FTL analiza el cuerpo de cada solicitud de API como JSON antes de comprobar la autenticación. Los corchetes profundamente anidados desbordaban la pila de los hilos del servidor web (CWE-674); todo el proceso `pihole-FTL` fallaba, y con él DNS, DHCP y Web Interface. Solo se requiere acceso de red al puerto web (por defecto, 80/443 en todas las interfaces). Se ven afectadas las versiones de FTL hasta la 6.9; corregido en la 6.9.1 con una pila de worker de 1 MiB.
- **GHSA-6c3v-crx4-3m84 (FTL), CVSS 7.5:** Con `debug.api` activado, FTL escribía ID de sesión y tokens CSRF en el registro, lo que permitía secuestrar una sesión de administrador. Se ha eliminado el registro de estos valores.
- **GHSA-6pg7-pmq5-4h96 (FTL), CVSS 7.3:** `pihole-FTL --config` seguía como root un enlace simbólico manipulado en `/etc/pihole` y podía sobrescribir archivos. Ahora los archivos se crean sin seguir enlaces simbólicos.
- **GHSA-w7rx-qw93-3qff (Core), CVSS 7.3:** `pihole -up`, `pihole -r` y la desinstalación ejecutaban git como root en el directorio que `webserver.paths.webroot` especifica en `pihole.toml` (CWE-73). Quien pudiera ejecutar código como usuario `pihole` podía colocar allí un repositorio; si posteriormente un administrador iniciaba `sudo pihole -up`, se ejecutaba un comando del atacante como root. Se ven afectadas las versiones de Core hasta la 6.6.
- **GHSA-f93f-5q2v-8j5p (Core), CVSS 7.2:** Un tipo de lista no numérico en una `gravity.db` importada mediante Teleporter se evaluaba como aritmética Bash en `gravity.sh`. Con una sesión de administrador o mediante una copia de seguridad restaurada, era posible ejecutar comandos como usuario `pihole`. `gravity.sh` ahora omite esas listas.
- **GHSA-vr2p-4hp8-g79m (Core), CVSS 7.2:** La corrección de Core v6.6 para `files.gravity` estaba incompleta. Una ruta derivada de ella seguía utilizándose sin protección en dos scripts `sed` y permitía ejecutar comandos como `pihole`. Ahora las rutas se sustituyen como texto sin formato.
- **GHSA-hpcg-cr66-qwx8 (Docker), CVSS 7.1:** La crontab de root de la imagen redirigía la salida de la actualización semanal de Gravity a `/var/log/pihole/pihole_updateGravity.log`, un directorio del usuario `pihole` (CWE-59). Un enlace simbólico colocado allí permitía a root truncar y sobrescribir archivos arbitrarios. El requisito es la ejecución de código como `pihole` en el contenedor. Se ven afectadas las imágenes hasta 2026.11.0; desde 2026.12.0, la tarea se ejecuta como `pihole`. Según el aviso, la plantilla de cron para instalaciones bare metal no se ve afectada.

## Correcciones de seguridad con gravedad Medium

- **GHSA-98xj-5r5x-f23f (FTL), CVSS 5.9:** Desbordamiento de heap al reescribir una respuesta CNAME bloqueada con EDNS0. Según el fabricante, puede explotarse sin autenticación.
- **GHSA-26pj-8pxh-x5rj (FTL), CVSS 5.9:** Fallo en FTL v6.7 a v6.9 ante una respuesta de regex `;reply=CNAME` debido a un puntero no válido. Solo se ven afectados los filtros regex con este destino.
- **GHSA-rq38-vgp4-7mff (FTL), CVSS 6.6:** Una ruta de registro bajo `/proc/self/root` eludía la comprobación de la raíz web y permitía la ejecución de Lua como root.
- **GHSA-6xgq-xmm6-w3c4 (FTL), CVSS 4.3:** Las respuestas sin autenticación podían llenar la memoria compartida hasta que FTL terminaba.
- **GHSA-v533-5hm8-mf45 (Core), CVSS 6.7:** `pihole -r` y `pihole -up` ejecutaban `git reset --hard` y `chmod -R` como root en el directorio indicado en `pihole.toml`, sin comprobar si era Web Interface.
- **GHSA-x2mh-9q5v-9x64 (Core), CVSS 5.0:** `pihole -d` seguía leyendo como root rutas de registro configuradas fuera de `/var/log/pihole`; la corrección de Core v6.6 solo cubría este directorio.
- **GHSA-83v3-2gr8-2982 (Core), CVSS 4.4:** En sistemas sin systemd ni OpenRC, el script de inicio SysV configuraba las capabilities de FTL como file capabilities en un binario ejecutable por todos; así, cualquier usuario local las obtenía. FTL ahora se inicia mediante `setpriv` con ambient capabilities.

## Correcciones de seguridad con gravedad Low

- **GHSA-gf3w-7wxc-j4qx (FTL), CVSS 2.5:** En instalaciones SysV, la lista DNS personalizada podía escribirse por todos porque FTL restablecía la umask.
- **GHSA-vq9w-xj6w-rh9q (FTL), CVSS 3.8:** Una importación de Teleporter en formato v5 ignoraba `misc.readOnly`. Las importaciones ahora se rechazan en modo de solo lectura.
- **GHSA-p3p4-4hfw-mmww (FTL), CVSS 3.3:** No había bloqueo para los códigos 2FA. Tras diez códigos no válidos, ahora se bloquea el inicio de sesión.
- **GHSA-g8j4-29cw-fhvc (FTL), CVSS 3.1:** Un inicio de sesión durante un cambio de contraseña podía tener éxito con la contraseña anterior.
- **GHSA-mr56-6wh4-727j (FTL), CVSS 3.1:** Con `debug.api` se registraban hashes y salts de contraseñas, y eran legibles para sesiones de aplicaciones de solo lectura.
- **GHSA-hvwr-4qf7-6223 y GHSA-g47g-4gqx-cmf6 (Web), CVSS 2.8 cada uno:** Inyección HTML en la visualización de versión del pie de página y en la tabla de concesiones DHCP por parte de un usuario local `pihole`. Web v6.6.2 escapa ambas salidas.

Si tiene `debug.api` activado y ha compartido registros, GHSA-6c3v-crx4-3m84 y GHSA-mr56-6wh4-727j también afectan a esos registros. Las notas de la versión y la entrada del blog no incluyen una recomendación de cambiar contraseñas (a fecha de 20 de diciembre de 2026).

## Comportamiento modificado tras la actualización

- **Desactivación temporal del bloqueo:** FTL v6.9.1 mantiene una desactivación limitada en el tiempo únicamente en memoria. Hasta ahora se escribía en `pihole.toml`; un reinicio antes de que venciera el temporizador dejaba el bloqueo desactivado permanentemente. Ahora un reinicio finaliza la desactivación. Mientras el temporizador está activo, `dns.blocking.active` y `GET /api/config/dns/blocking/active` muestran el valor configurado, y `GET /api/dns/blocking` el valor real. Establecer `active = true` solo surte efecto tras el vencimiento del temporizador.
- **Caché DNS:** Desactivar el bloqueo ya no vacía la caché DNS; activarlo sigue vaciándola.
- **Instalaciones SysV:** Sin systemd ni OpenRC, FTL no se inicia si no se puede conceder una capability necesaria. El servicio informa de cuáles faltan.
- **`pihole -up`, `pihole -r` y desinstalación:** El directorio de Web Interface debe ser un checkout propiedad de root; de lo contrario, los comandos rechazan la ejecución. Los scripts de Pi-hole también se instalan con root como propietario.
- **Docker:** La tarea semanal de Gravity se ejecuta como `pihole` en lugar de root. Los volúmenes nuevos reciben la lista de bloqueo predeterminada en la base de datos de Gravity.

Después de actualizar, compruebe los scripts o integraciones que desactivan temporalmente el bloqueo mediante la API y evalúan `dns.blocking.active`: para el estado real, `GET /api/dns/blocking` es determinante. En instalaciones SysV, compruebe tras la actualización si FTL se ha iniciado.

## DNS y otras correcciones en FTL v6.9.1

El dnsmasq integrado está en v2.93+73 e incluye correcciones de la rama upstream `master` para la validación DNSSEC y los accesos a memoria fuera de límites. FTL ahora responde a coincidencias regex con `;reply=CNAME` con `NOERROR`. Las consultas que deben descartarse también se descartan mediante TCP, y las consultas duplicadas reciben la respuesta de nuevo. FTL ahora comprueba cada dominio de una cadena CNAME desde la caché. Las entradas de lista con punto final se contaban hasta ahora como válidas, pero nunca se aplicaban; ahora sí se aplican. Otras correcciones afectan a errores de conteo en consultas duplicadas y páginas de bloqueo del upstream respondidas desde la caché, así como a ID reutilizados para dominios y clientes con `database.DBimport = false`.

En el servidor web, los puertos de escucha ya no llegan a los workers TCP bifurcados, y un servidor web detenido sin puerto ya no se bloquea. Las respuestas `GET /api/config` y `PATCH` podían leer un valor que un cambio simultáneo ya había liberado. La recuperación WAL después de una detención incorrecta ya no aparece como error en el registro. Respecto a DHCP, las notas de la versión no mencionan cambios aparte de la actualización de dnsmasq.

## Cambios en Core v6.7 y en la imagen de Docker

Core v6.7 evita ejecuciones paralelas de `pihole -g`, corrige la restauración de copias de seguridad e incorpora cambios de listas realizados durante una ejecución de Gravity. `pihole status` ahora consulta el estado del bloqueo a FTL, y `pihole tail` procesa rutas de registro con espacios. Las tareas cron del usuario `pihole` también se ejecutan con cronie porque el archivo cron establece `HOME=/`. Se ha eliminado el código de migración para bases de datos Gravity anteriores a v5.

La imagen de Docker se basa en Alpine 3.25.1 y genera atestaciones SBOM con BuildKit durante la compilación.

## Procedimiento recomendado

Actualice a la imagen de Docker 2026.12.0 o, en instalaciones bare metal, a FTL v6.9.1, Core v6.7 y Web v6.6.2. El fabricante cita la actualización como la medida más importante, ya que cuatro vulnerabilidades pueden explotarse sin autenticación. Si Web Interface de Pi-hole es accesible desde Internet o desde redes no confiables, GHSA-x9cg-8x46-m9cp le afecta directamente. Antes, cree una copia de seguridad con Teleporter (Settings, Teleporter en Web Interface o `pihole-FTL --teleporter`) y lea los changelogs, tal como recomienda el fabricante. Actualice las instalaciones bare metal con `pihole -up`; para ello, el directorio de Web Interface debe ser un checkout propiedad de root. En el contenedor, `pihole -up` y `pihole -r` están desactivados según la documentación; allí sustituya la imagen y conserve los volúmenes. Con Docker Compose, ejecute los siguientes comandos en el directorio de `docker-compose.yml` según la documentación:

```bash
docker compose pull
docker compose down
docker compose up -d
```

Para instalaciones con `docker run`, la documentación indica `docker pull pihole/pihole:latest`, seguido de `docker stop pihole` y `docker rm pihole`, y un nuevo `docker run` con los argumentos anteriores. Ni las notas de la versión ni la entrada del blog mencionan problemas conocidos o plazos de soporte; el artículo sobre 2026.11.0 tampoco contenía puntos pendientes (a fecha de 20 de diciembre de 2026).

## Fuentes

1.  [GitHub: pi-hole/docker-pi-hole Release 2026.12.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.12.0): Notas de la versión de la imagen de Docker con versiones de componentes, cambios de Docker y lista de los 21 avisos.

2.  [GitHub: pi-hole/FTL Release v6.9.1](https://github.com/pi-hole/FTL/releases/tag/v6.9.1): doce avisos, cambios de comportamiento al desactivar el bloqueo, dnsmasq v2.93+73, correcciones de DNS y del servidor web.

3.  [GitHub: pi-hole/pi-hole Release v6.7](https://github.com/pi-hole/pi-hole/releases/tag/v6.7): seis avisos de Core, requisito para pihole -up, cambios para SysV y Gravity.

4.  [GitHub: pi-hole/web Release v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2): dos avisos sobre inyección HTML y correcciones menores.

5.  [GitHub Advisory GHSA-x9cg-8x46-m9cp](https://github.com/pi-hole/FTL/security/advisories/GHSA-x9cg-8x46-m9cp): fallo de FTL sin autenticación mediante JSON anidado, CVSS 7.5, versiones afectadas hasta 6.9.

6.  [GitHub Advisory GHSA-w7rx-qw93-3qff](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff): git como root en una ruta de pihole.toml, CVSS 7.3, requisitos.

7.  [GitHub Advisory GHSA-hpcg-cr66-qwx8](https://github.com/pi-hole/docker-pi-hole/security/advisories/GHSA-hpcg-cr66-qwx8): enlace simbólico en el directorio de registros de la tarea Gravity en la imagen de Docker, CVSS 7.1, bare metal no afectado.

8.  [Pi-hole Blog: Pi-hole FTL v6.9.1, Core v6.7, Web v6.6.2 and Docker 2026.12.0 released](https://pi-hole.net/blog/2026/12/20/pi-hole-ftl-v6-9-1-core-v6-7-web-v6-6-2-and-docker-2026-12-0-released/): anuncio con indicaciones de actualización, copia de seguridad de Teleporter y priorización de vulnerabilidades sin autenticación.

9.  [Pi-hole Docs: Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/): comandos de actualización para Docker Compose y docker run, pihole -up desactivado en el contenedor.
