---
title: "Multipath TCP (MPTCP) en Linux: funcionamiento, historia y comprobación antes de desactivarlo"
navTitle: "MPTCP en Linux"
description: "Multipath TCP distribuye una conexión TCP entre varias rutas de red. Desde Go 1.24, muchos servicios Go escuchan mediante MPTCP en Linux sin que nadie lo haya configurado. Con CVE-2026-98432, esto ha cobrado relevancia. Este artículo explica el protocolo, su historia y cómo comprobar si puede desactivar MPTCP."
date: "2026-11-02"
kategorie: "Kernel de Linux"
timeToRead: "10 min de lectura"
themen:
  - linux-kernel
  - sicherheitsluecken
produkte:
  - "linux-kernel"
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "haertung"
hauptthema: "linux-kernel"
slug: "multipath-tcp-mptcp-en-linux-funcionamiento-historia-y-comprobacion-antes-de-desactivarlo"
translationId: "article-1caab37cb0d7fce7"
translationOf: multipath-tcp-mptcp-erklaert
translationSourceHash: ed286b7e2e46aad3c6af5ec50235f2ec86e8c2479e47d26bc6bae91108b62236
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:20:35.806Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/es/blog/multipath-tcp-mptcp-en-linux-funcionamiento-historia-y-comprobacion-antes-de-desactivarlo
---

Al comprobar mi servidor doméstico para CVE-2026-98432, descubrí que varios servicios escuchaban mediante Multipath TCP, entre ellos Prometheus-node-exporter, Pi-hole-Exporter y `tailscaled`, todos escritos en Go. Nunca lo había configurado. El exploit de root descrito públicamente hasta ahora para esta vulnerabilidad requiere precisamente un listener MPTCP de este tipo.

Conclusión breve: MPTCP forma parte del kernel oficial de Linux desde el kernel 5.6 y está permitido de forma predeterminada. Desde Go 1.24, los programas Go abren automáticamente sus listeners como sockets MPTCP. Puede aclarar si es posible desactivar MPTCP con dos comandos y algunos contadores del kernel. En la mayoría de los servidores, ningún cliente utiliza el protocolo, y Go vuelve por sí solo a TCP normal tras desactivarlo.

## Qué es Multipath TCP

Una conexión TCP normal está vinculada a exactamente un par de direcciones: IP y puerto de origen, IP y puerto de destino. Si un smartphone cambia de Wi-Fi a red móvil, cambia la IP de origen y la conexión se interrumpe. Multipath TCP amplía TCP para que una conexión pueda usar varias rutas simultánea o sucesivamente, por ejemplo Wi‑Fi y red móvil.

Técnicamente, una conexión MPTCP consta de varios `Subflows`. Cada subflow es, para la red, una conexión TCP convencional a través de una ruta. La aplicación no percibe nada de ello: trabaja con un único socket y el kernel distribuye los datos entre los subflows. Para que los datos lleguen en el orden correcto, MPTCP incorpora su propio número de secuencia de 64 bits en el nivel de conexión (Data Sequence Number), además de los números de secuencia de los subflows individuales.

MPTCP se negocia durante el handshake TCP normal. SYN, SYN/ACK y el primer ACK incluyen la opción TCP `MP_CAPABLE` (Option Kind 30), mediante la cual ambos extremos declaran que hablan MPTCP e intercambian claves. Otros subflows se incorporan posteriormente a la conexión con la opción `MP_JOIN`. Si falta `MP_CAPABLE` en la respuesta porque el otro extremo no conoce MPTCP o una middlebox elimina la opción, la conexión continúa como TCP convencional. Este fallback forma parte del estándar y es la razón por la que los servidores compatibles con MPTCP funcionan con todos los clientes TCP.

En Linux, MPTCP es opt-in por socket: una aplicación debe crear expresamente el socket con el protocolo `IPPROTO_MPTCP` (valor 262). Un programa que no lo haga seguirá utilizando TCP normal, incluso si MPTCP está activo en el kernel.

## La historia

MPTCP nació en universidades y entró en funcionamiento a gran escala a través de Apple. La implementación de Linux permaneció durante más de una década fuera del kernel oficial antes de adoptarse en una nueva forma.

| Momento | Acontecimiento |
|---|---|
| desde aproximadamente 2009 | Investigadores de la Université catholique de Louvain (UCLouvain) desarrollan la primera implementación para Linux como una rama propia del kernel (multipath-tcp.org). |
| marzo de 2011 | RFC 6182 describe la arquitectura de Multipath TCP (Informational). |
| enero de 2013 | RFC 6824 especifica MPTCP versión 0 como protocolo experimental. |
| septiembre de 2013 | Se lanza iOS 7 con MPTCP, el primer uso comercial a gran escala. Apple utiliza MPTCP, entre otros, para Siri. |
| junio de 2015 | KT (Korea Telecom) lanza un servicio comercial que combina Wi‑Fi y LTE mediante MPTCP y permite smartphones de hasta 1 Gbit/s; presentado en la IETF 93. |
| 2017 | iOS 11 abre MPTCP a desarrolladores de aplicaciones mediante `URLSession` (`multipathServiceType`). |
| marzo de 2020 | RFC 8684 define MPTCP versión 1 como Proposed Standard y sustituye RFC 6824. |
| 29 de marzo de 2020 | Se lanza Linux 5.6 con un soporte inicial de MPTCP en el kernel oficial, reescrito y solo para la versión 1. Los subflows adicionales se incorporaron en las versiones posteriores. |
| 2020 | 3GPP especifica ATSSS (Access Traffic Steering, Switching, Splitting) para 5G en Release 16; allí MPTCP distribuye el tráfico entre red móvil y Wi‑Fi. |
| agosto de 2023 | Go 1.21 introduce `SetMultipathTCP` para dialers y listeners, desactivado de forma predeterminada. |
| febrero de 2025 | Go 1.24 activa MPTCP de forma predeterminada para listeners (`ListenConfig`), los dialers siguen usando TCP. |
| octubre de 2026 | CVE-2026-98432: use-after-free en el código IPv4-TCP; el exploit de root mostrado requiere un listener MPTCP. |

La rama out-of-tree de UCLouvain admitía las versiones 0 y 1. El kernel oficial conoce solo la versión 1; el proyecto recomienda actualmente exclusivamente esta implementación.

## Por qué MPTCP está activo en muchos servidores

Coinciden dos valores predeterminados. El kernel permite sockets MPTCP por defecto: el ajuste sysctl `net.mptcp.enabled` está establecido en `1`. Y los programas Go a partir de la versión 1.24 crean cada listener como socket MPTCP, siempre que el kernel lo permita. Por ello, servicios Go como los exportadores de Prometheus o Tailscale escuchan mediante MPTCP en cuanto se compilan con Go 1.24 o una versión posterior.

Para los clientes normales, esto no cambia nada: no envían `MP_CAPABLE`, y la conexión se ejecuta como TCP. Sin embargo, la superficie de ataque adicional surge en el lado del servidor, porque cualquier cliente que incluya `MP_CAPABLE` alcanza el código MPTCP en el kernel.

## CVE-2026-98432

CVE-2026-98432 es un use-after-free al establecer conexiones IPv4-TCP con opciones IP (CVSS 3.1: 9.8). Según la entrada CVE, Linux está afectado a partir de la versión 4.4. El fallo en sí afecta a cualquier listener TCP, no solo a MPTCP. Sin embargo, hasta ahora solo se ha mostrado una cadena para obtener privilegios de root a través de un listener MPTCP; según lilting.ch, Anthropic la demostró el 27 de octubre de 2026 en un entorno de laboratorio. No se sabe si también es posible alcanzar privilegios de root sin MPTCP.

Upstream ha corregido el fallo en los kernels Stable 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56 y 7.2.10, así como en Mainline 7.3 (commit «ipv4: free inet_opt and ireq_opt after an RCU grace period"). Ubuntu ya proporciona las correcciones para las versiones LTS 22.04, 24.04 y 26.04: en `linux` 5.15.0-203.213, 6.8.0-149.149 y 7.0.0-43.43, respectivamente. Las distribuciones retroportan correcciones; por tanto, lo determinante es la versión del paquete indicada en el advisory de la distribución, no la versión principal del kernel.

Desactivar MPTCP elimina el requisito previo del exploit mostrado. La vulnerabilidad en el código IPv4-TCP sigue existiendo hasta que se instala y arranca el kernel actualizado.

## Comprobar si MPTCP está activo y se utiliza

### 1. ¿Permite el kernel MPTCP?

```bash
sysctl net.mptcp.enabled
```

`1` significa que las aplicaciones pueden crear sockets MPTCP. Si `sysctl` informa de que la clave es desconocida, MPTCP no está compilado en el kernel y no está disponible en este host.

### 2. ¿Qué servicios escuchan mediante MPTCP?

```bash
sudo ss -Mlnp
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `-M` | mostrar solo sockets MPTCP |
| `-l` | mostrar solo sockets en escucha (listeners) |
| `-n` | direcciones y puertos numéricos, sin resolución de nombres |
| `-p` | mostrar el proceso asociado al socket; requiere privilegios de root para procesos de otros usuarios |

</details>

Cada línea es un listener MPTCP. El mismo puerto aparece adicionalmente con `ss -tln` como listener TCP; esto es normal, porque el kernel mantiene internamente un socket TCP para cada listener MPTCP. Los nombres de proceso muestran qué programas están afectados. Por regla general, son programas Go.

### 3. ¿Algún cliente ha utilizado MPTCP?

El kernel cuenta los handshakes MPTCP desde el último arranque. Los contadores relevantes:

```bash
nstat -asz |
  grep -E 'MPTcpExt(MPCapable|MPCurrEstab)'
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `-a` | valores absolutos desde el arranque del sistema en lugar de la diferencia respecto a la última llamada |
| `-s` | no actualizar el archivo de historial de `nstat` |
| `-z` | mostrar también contadores con valor 0 |

</details>

| Contador | Significado |
|---|---|
| `MPTcpExtMPCapableSYNRX` | SYN entrantes con `MP_CAPABLE` en un listener MPTCP |
| `MPTcpExtMPCapableACKRX` | conexiones MPTCP entrantes cuyo handshake se ha completado |
| `MPTcpExtMPCapableSYNTX` | SYN salientes con `MP_CAPABLE`, es decir, conexiones que este host quería establecer mediante MPTCP |
| `MPTcpExtMPCapableSYNACKRX` | conexiones salientes en las que el otro extremo confirmó MPTCP |
| `MPTcpExtMPCapableFallbackACK` | conexiones que volvieron a TCP en el lado del servidor durante el handshake |
| `MPTcpExtMPCapableFallbackSYNACK` | conexiones que volvieron a TCP en el lado del cliente |
| `MPTcpExtMPCurrEstab` | conexiones MPTCP existentes actualmente |

Si `MPCapableSYNRX` y `MPCapableACKRX` están en 0 tras un tiempo de ejecución representativo, ningún cliente ha utilizado MPTCP. Si `MPCapableSYNTX` es mayor que 0, una aplicación en el propio host establece conexiones MPTCP salientes; debería identificar esa aplicación antes de desactivarlo. `ss -Mani` muestra las conexiones MPTCP existentes con detalles sobre los subflows.

Los contadores se aplican desde el último reinicio. Por ello, un servidor que solo se arrancó hace una hora no proporciona una afirmación fiable. Además, el kernel cuenta por namespace de red; más información en la siguiente sección.

### 4. Comprobar los contenedores por separado

`net.mptcp.enabled` se aplica por namespace de red. Cada contenedor con red propia (Docker Bridge, Podman, pods de Kubernetes) tiene su propio valor, y un nuevo namespace comienza con el valor predeterminado `1`, independientemente del ajuste en el host. En mi servidor doméstico, tras la desactivación en el host, todos los contenedores Bridge continuaban en `1`; solo los contenedores con `network_mode: host` adoptaron `0`.

```bash
for c in $(docker ps -q); do
  pid=$(docker inspect -f '{{.State.Pid}}' "$c")
  name=$(docker inspect -f '{{.Name}}' "$c")
  echo "$name $(sudo nsenter -t "$pid" -n sysctl -n net.mptcp.enabled)"
done
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `docker ps -q` | ID de todos los contenedores en ejecución |
| `docker inspect -f '{{.State.Pid}}'` | PID del proceso principal en el contenedor, mediante el cual `nsenter` encuentra el namespace |
| `nsenter -t <pid>` | entrar en los namespaces del proceso indicado |
| `-n` | entrar solo en el namespace de red; el sistema de archivos y las herramientas siguen siendo los del host |
| `sysctl -n` | mostrar solo el valor, sin el nombre de la clave |

</details>

`nsenter` tiene la ventaja de que en el contenedor no es necesario que existan `sysctl` ni `cat`; muchas imágenes (distroless, scratch) no contienen shell. Del mismo modo se pueden consultar `ss -Mln` y los contadores de `nstat` en el namespace de un contenedor.

## Cuándo puede desactivar MPTCP

La desactivación no presenta problemas si los contadores del paso 3 en el host y en los contenedores no muestran uso de MPTCP. Los programas Go que escuchan no pierden nada: Go intenta el socket MPTCP, recibe un error del kernel y crea silenciosamente un socket TCP. Otros programas que solicitan explícitamente `IPPROTO_MPTCP` reciben el error `ENOPROTOOPT`. Que entonces vuelvan a TCP o se interrumpan depende del software; pruebe esos servicios después del cambio.

Conviene tener precaución en estos casos:

- **Acceso híbrido y agregación de enlaces:** los routers o proxies que combinan DSL, fibra y red móvil mediante MPTCP (por ejemplo, OpenMPTCProuter o gateways de acceso híbrido de proveedores) dependen de MPTCP.
- **Servidores para aplicaciones móviles:** una aplicación iOS propia con `multipathServiceType` solo se beneficia al cambiar de red si el servidor habla MPTCP. Los contadores `MPCapableACKRX` indican si existen estos clientes.
- **MPTCP saliente:** los programas iniciados con `mptcpize` o ejecutados en Go con `GODEBUG=multipathtcp=1` o `3` establecen MPTCP de salida. Se reconoce porque `MPCapableSYNTX` es mayor que 0.

## Desactivar MPTCP

Hay tres posibilidades, según el alcance deseado.

### Para todo el host

```bash
echo "net.mptcp.enabled = 0" |
  sudo tee /etc/sysctl.d/99-no-mptcp.conf
sudo sysctl --system
```

<details class="options-details">
<summary>Explicación de las opciones</summary>

| Opción | Efecto |
|---|---|
| `/etc/sysctl.d/99-no-mptcp.conf` | archivo de configuración que se lee durante el arranque; el ajuste se conserva tras reinicios |
| `sysctl --system` | volver a cargar todos los archivos bajo `/etc/sysctl.d/` y las demás rutas predeterminadas, y aplicarlos inmediatamente |

</details>

El ajuste solo impide crear nuevos sockets MPTCP. Los listeners ya abiertos siguen siendo sockets MPTCP hasta que se reinicia el servicio. Lo más sencillo es reiniciar el host; después, `ss -Mln` debe devolver una lista vacía.

### Para contenedores

En contenedores con red propia, establezca el valor por contenedor. Docker permite sysctls del ámbito `net.*`, siempre que el contenedor no utilice la red del host:

```yaml
services:
  app:
    sysctls:
      net.mptcp.enabled: 0
```

En la llamada directa, esto equivale a `docker run --sysctl net.mptcp.enabled=0 …`. El cambio se aplica al volver a crear el contenedor (`docker compose up -d`).

### Solo para programas Go individuales

En lugar de desactivar MPTCP en el kernel, es posible restablecer el comportamiento predeterminado de Go por servicio. La variable de entorno `GODEBUG=multipathtcp=0` desactiva MPTCP para listeners y dialers. En un servicio systemd, esto se realiza con un drop-in:

```bash
sudo systemctl edit node_exporter
```

```ini
[Service]
Environment=GODEBUG=multipathtcp=0
```

Si el servicio ya establece una variable `GODEBUG`, las entradas se combinan en una variable separadas por comas. Esta posibilidad solo afecta a programas Go y solo si el código no llama por sí mismo a `SetMultipathTCP`; una llamada explícita en el programa tiene prioridad sobre `GODEBUG`. Para proyectos Go propios, el mismo ajuste está disponible como `godebug multipathtcp=0` en `go.mod` o como `//go:debug multipathtcp=0` en el paquete principal.

## Comprobación tras el cambio

```bash
sysctl net.mptcp.enabled
ss -Mln
```

Se esperan `0` y ninguna línea bajo el encabezado de tabla de `ss`. Los servicios siguen escuchando después en los mismos puertos, visibles con `ss -tln`. Puede revertir el cambio eliminando el archivo bajo `/etc/sysctl.d/` y reiniciando el host.

## Historial de cambios

- **13 de diciembre de 2026:** Añadido: Ubuntu proporciona paquetes de corrección para CVE-2026-98432 en 22.04, 24.04 y 26.04. Corregido: la indicación anterior sobre correcciones de Ubuntu aún pendientes ya no está actualizada.

## Fuentes

1.  [RFC 8684: TCP Extensions for Multipath Operation with Multiple Addresses](https://datatracker.ietf.org/doc/html/rfc8684): especificación de MPTCP versión 1 (marzo de 2020) con subflows, `MP_CAPABLE`, Data Sequence Number y fallback.

2.  [RFC 6824](https://datatracker.ietf.org/doc/rfc6824/): MPTCP versión 0, experimental (enero de 2013), sustituida por RFC 8684.

3.  [RFC 6182: Architectural Guidelines for Multipath TCP Development](https://datatracker.ietf.org/doc/rfc6182/): documento de arquitectura de marzo de 2011.

4.  [Linux Kernel Documentation: Multipath TCP](https://docs.kernel.org/networking/mptcp.html): opt-in mediante `IPPROTO_MPTCP`, códigos de error al crear sockets, Path Manager.

5.  [Linux Kernel Documentation: MPTCP Sysfs variables](https://docs.kernel.org/networking/mptcp-sysctl.html): significado y valor predeterminado de `net.mptcp.enabled` y las demás sysctls de MPTCP.

6.  [mptcp.dev](https://www.mptcp.dev/): sitio web del proyecto upstream con FAQ, guía de depuración (`ss -Mani`, `nstat`) e indicaciones sobre macOS e iOS.

7.  [KernelNewbies: Linux 5.6](https://kernelnewbies.org/Linux_5.6): resumen de lanzamiento con el primer soporte de MPTCP en el kernel oficial.

8.  [Notas de lanzamiento de Go 1.21](https://go.dev/doc/go1.21): introducción del soporte MPTCP en el paquete `net`, desactivado de forma predeterminada, con fallback silencioso a TCP.

9.  [Notas de lanzamiento de Go 1.24](https://go.dev/doc/go1.24): MPTCP activado de forma predeterminada para `ListenConfig` en Linux.

10.  [Go: ajustes GODEBUG](https://go.dev/doc/godebug): valores de 0 a 3 de `multipathtcp`, así como `godebug` en `go.mod` y `//go:debug`.

11.  [Wikipedia: Multipath TCP](https://en.wikipedia.org/wiki/Multipath_TCP): visión general de implementaciones y usos (UCLouvain, Apple, KT, 3GPP ATSSS).

12.  [Ubuntu Security: CVE-2026-98432](https://ubuntu.com/security/CVE-2026-98432): estado de los kernels de Ubuntu por versión y paquetes de corrección.

13.  [Anthropic: Discovering and exploiting vulnerabilities in critical, real-world software with Claude](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude): documentación del exploit de root mostrado contra un listener MPTCP.

14.  [lilting.ch: CVE-2026-98432 Linux TCP Use-After-Free](https://lilting.ch/en/articles/linux-ipv4-tcp-options-uaf-mptcp-rce): evaluación de la explotabilidad, papel de MPTCP y versiones corregidas de los kernels Stable.
