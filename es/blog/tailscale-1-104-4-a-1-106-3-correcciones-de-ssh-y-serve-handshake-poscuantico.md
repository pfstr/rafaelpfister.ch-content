---
title: "Tailscale 1.104.4 a 1.106.3: correcciones de SSH y Serve, handshake poscuántico"
navTitle: "Tailscale 1.106.3"
description: "Tailscale 1.104.4 a 1.104.7 corrigen cuatro vulnerabilidades en Tailscale SSH y Serve, una escalada de privilegios en el instalador de Windows y una vulnerabilidad en el proxy del servidor API del Kubernetes Operator. La versión 1.106.3 protege los handshakes de WireGuard con ML-KEM-768 e incorpora la Windowed UI como beta en Windows. Actualice los clientes a la versión 1.106.3."
date: "2026-12-03"
kategorie: "Red y VPN"
timeToRead: "6 min de lectura"
themen:
  - tailscale
  - vpn-fernzugriff
produkte:
  - "tailscale"
protokolle:
  - "releases"
  - "ssh"
  - "verschluesselung"
slug: "tailscale-1-104-4-a-1-106-3-correcciones-de-ssh-y-serve-handshake-poscuantico"
translationId: article-bf403f0f4a474256
translationOf: tailscale-1-106-3
url: https://rafaelpfister.ch/es/blog/tailscale-1-104-4-a-1-106-3-correcciones-de-ssh-y-serve-handshake-poscuantico
translationSourceHash: 3c34d8848adfc79004104863ec1a15a507d10fc94f208b909c215973bf0fb515
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T00:33:53.595Z
translationReview: automatic
---

# Tailscale 1.104.4 a 1.106.3: correcciones de SSH y Serve, handshake poscuántico

Tailscale publicó las versiones de cliente 1.104.4, 1.104.5, 1.104.6, 1.104.7 y 1.106.3 entre el 28 de octubre y el 2 de diciembre de 2026. Las cuatro versiones de parche de la rama 1.104 corrigen los boletines de seguridad TS-2026-014 a TS-2026-017 en Tailscale SSH y Tailscale Serve, una escalada de privilegios en el instalador de Windows, varios problemas de conexión y, con Kubernetes Operator 1.104.7, el boletín TS-2026-018. La 1.106.3 es la nueva versión estable: los handshakes de WireGuard entre pares compatibles utilizan ML-KEM-768, Windows recibe la Windowed UI como beta y nuevas políticas, además de correcciones para todas las plataformas. Las versiones están dirigidas a todos los operadores de clientes Tailscale, especialmente a los administradores que utilizan Tailscale SSH, Tailscale Serve o Kubernetes Operator. El artículo [¿Qué es exactamente Tailscale y qué ventajas ofrece frente a las conexiones VPN tradicionales?](/blog/tailscale-vorteile-vpn) explica los fundamentos de Tailscale.

## Resumen de las versiones

| Versión | Fecha | Tipo | Puntos principales |
|---|---|---|---|
| 1.104.4 | 28.10.2026 | Versión de seguridad | TS-2026-014 a TS-2026-017 (Tailscale SSH y Serve) |
| 1.104.5 | 02.11.2026 | Versión de parche | Corregida una escalada de privilegios en el instalador .exe de Windows; correcciones de SSH y Serve |
| 1.104.6 | 10.11.2026 | Versión de parche | Problemas de conexión en conexiones inactivas, tras Modern Standby (Windows) y con DNS (macOS) |
| 1.104.7 | 12.11.2026 | Versión de parche | Go 1.27.4 (problema de TLS ClientHello con middleboxes), Kubernetes Operator con corrección para TS-2026-018 |
| 1.106.3 | 02.12.2026 | Versión estable | ML-KEM-768 en el handshake de WireGuard, Windowed UI (beta) en Windows, nuevas políticas, correcciones para todas las plataformas |

Según el changelog, la versión 1.104.3 se publicó solo internamente; 1.106.0, 1.106.1 y 1.106.2 fueron release candidates exclusivamente para pruebas.

## Correcciones de seguridad en 1.104.4

Los cuatro boletines están fechados el 26 de octubre de 2026 y se corrigen en la versión 1.104.4. Tailscale no indica números CVE, valores CVSS ni una severidad en la página de boletines (a fecha de 3 de diciembre de 2026).

- **TS-2026-014, reenvío de sockets Unix en Tailscale SSH:** La comprobación de rutas se realizaba solo de forma léxica y las operaciones se ejecutaban como root. Mediante `ssh -L` eran posibles conexiones privilegiadas, con `ssh -R` se podían sustituir sockets y una condición de carrera eludía la lista de permitidos de rutas. Así se podía acceder a sockets exclusivos de root, como el socket de Docker o el socket de API local de `tailscaled`. Tailscale SSH se ve afectado cuando las políticas de acceso permiten reenvío local o remoto. Desde la versión 1.104.4, el reenvío se ejecuta en nombre del usuario autenticado. Como solución temporal, el boletín indica la variable de entorno `TS_SSH_DISABLE_FORWARDING=1` para el servicio `tailscaled`, seguido de un reinicio; Tailscale SSH permanece activo.
- **TS-2026-015, denegación de servicio en Tailscale SSH:** Mensajes repetidos de cambio de ventana y variables de entorno adjuntas permitían que el consumo de memoria de `tailscaled` creciera sin límite, incluso después de finalizar la conexión. Esto provoca un OOM kill de `tailscaled`, que interrumpe todas las conexiones del nodo. Requiere una sesión SSH autenticada y permitida por la política.
- **TS-2026-016, Tailscale Serve con backends Unix:** Los reenvíos TCP a sockets Unix se ejecutaban como root y la protección contra enlaces simbólicos solo se aplicaba al cargar la configuración. Según el boletín, era posible tomar el control completo del nodo a través del socket de API local. Se ven afectados los nodos en los que un operador local puede escribir configuraciones de Serve o usuarios locales tienen acceso de escritura a las rutas de backend configuradas. La versión 1.104.4 vuelve a comprobar las rutas de backend en cada conexión.
- **TS-2026-017, capacidades en Tailscale Serve:** Una condición de carrera con flujos HTTP/2 paralelos permitía que las `Tailscale-App-Capabilities` de un montaje llegaran a solicitudes de otro montaje. Afecta a Serve con TLS y al menos dos montajes con distintos requisitos de capacidades en el mismo nodo.

Revise en la Tailnet Policy qué nodos permiten Tailscale SSH con reenvío y en cuáles está configurado Serve con backends de sockets Unix o varios montajes. Estos nodos deben actualizarse primero.

## Instalador de Windows y correcciones de conexión en 1.104.5 y 1.104.6

Según el changelog, la versión 1.104.5 corrige un problema en el instalador .exe de Windows que podía provocar una escalada de privilegios durante la instalación. Según el fabricante, las instalaciones existentes no requieren reinstalación. Tailscale no proporciona un número de boletín para ello. Para todas las plataformas, 1.104.5 corrige bloqueos de conexión en Tailscale SSH, Serve y tsnet en redes con pérdida de paquetes. Las sesiones SSH ya no se desconectan cuando expira una autorización de Check Mode y los reinicios de SSH ya no se bloquean. En macOS, iOS y tvOS, las conexiones son más fiables cuando la red informa de que un destino no es accesible.

La versión 1.104.6 corrige un problema poco frecuente de conexión en conexiones inactivas. En Windows, los dispositivos sin Always On ni modo Unattended restablecen correctamente la conexión al despertar de Modern Standby. En macOS, se ha mejorado el tratamiento de errores con varias Network Extensions, corregido una condición de carrera en la configuración DNS y MagicDNS deja de seleccionar un resolver vinculado a un sufijo como resolver global al cambiar de red.

## Go 1.27.4 y Kubernetes Operator en 1.104.7

El cliente 1.104.7 está compilado con Go 1.27.4. Con ello se corrige un problema de TLS ClientHello por el que determinadas middleboxes interferían con las conexiones al Control Plane. La imagen de contenedor 1.104.7 no contiene cambios aparte de actualizaciones de bibliotecas.

Kubernetes Operator 1.104.7 corrige TS-2026-018 del 12 de noviembre de 2026: el proxy del servidor API identificaba alternativamente a los llamantes mediante la cabecera `X-Forwarded-For`. Un host sin identidad Tailscale propia, accesible mediante una Subnet Route, podía hacerse pasar por cualquier nodo del Tailnet, incluido un nodo con permisos de administrador del clúster. Se ven afectadas las ProxyGroups con `spec.type: kube-apiserver` o `k8s-proxy` en funcionamiento independiente, cuando `acceptRoutes` está activo y una concesión ACL permite conexiones desde hosts de subredes. El proxy en proceso del operador no se ve afectado. Desde la versión 1.104.7, solo se aplica la dirección de origen de la conexión. Si los hosts de las subredes podían acceder al proxy, el boletín recomienda revisar los registros de auditoría de Kubernetes en busca de identidades inesperadas.

## Novedades en 1.106.3 para todas las plataformas

- **Protección poscuántica:** Los handshakes de WireGuard entre pares compatibles usan ML-KEM-768 (Noise IKhfs) como protección frente a ataques del tipo «almacenar ahora, descifrar después».
- **Workload Identity Federation:** La generación automática de tokens de ID ahora también es compatible con Microsoft Azure. La nueva bandera `auth-exchange-attempts` para `tailscale up` determina con qué frecuencia se intenta el intercambio de tokens para Workload Identity Federation o clientes OAuth.
- **Correcciones:** Los registros del cliente vuelven a cargarse tras un fallo de red sin reiniciar Tailscale, y `tailscale status` ya no muestra advertencias de estado irrelevantes al iniciarse.

El changelog no indica qué pares admiten el handshake ML-KEM (a fecha de 3 de diciembre de 2026). Según la información disponible, la protección se aplica entre pares que ambos usan una versión compatible; los clientes antiguos del Tailnet no se benefician de ella.

## Cambios específicos por plataforma en 1.106.3

### Windows

La Windowed UI está disponible como beta en dispositivos de 64 bits con Windows 10 versión 1903 o posterior, siempre que Side Loading esté activado, y se instala de forma predeterminada en los dispositivos aptos. Se puede bloquear con la nueva política `HideWindowedUI`. También es nueva en Windows la política `HiddenNetworkDevices`. Las advertencias y notificaciones de Device Posture aparecen en la Windowed UI. El menú de la bandeja aplica cambios en `AlwaysOn.Enabled` sin reiniciar el cliente.

Se han corregido, entre otros, un error al reiniciar la GUI durante una actualización que podía revertir toda la actualización; una configuración DNS fallida cuando otro proceso, como Windows DNS Client, tenía abierto el archivo hosts; políticas del sistema modificadas directamente en el registro que `tailscale syspolicy reload` notificaba, pero no aplicaba hasta reiniciar el servicio; y un cliente que, con la política `AlwaysOn.OverrideWithReason` activa, aparecía erróneamente como desconectado tras iniciarse. Las conexiones salientes, incluido DNS-over-HTTPS, se inician más rápido en dispositivos con muchas rutas o interfaces de red.

Quienes distribuyan Tailscale mediante políticas y no quieran introducir aún la Windowed UI pueden configurar `HideWindowedUI` antes de desplegar la versión 1.106.3.

### macOS

Las configuraciones administradas desde MDM tienen ahora prioridad sobre los valores predeterminados locales modificables por el usuario; anteriormente era al revés. Tras la actualización, compruebe que sus perfiles MDM contengan los valores deseados. También se han corregido un problema de inicio causado por la opción «Launch Tailscale at login», la selección por MagicDNS de un resolver local específico de sufijo como resolver global, un error que impedía a MagicSock recibir paquetes y una caché DNS que no se vaciaba cuando cambiaban los pares. Las transferencias grandes de Taildrop requieren menos memoria.

### Linux

El rendimiento aumenta cuando Tailscale se comunica simultáneamente con varios pares. `tailscale status` vuelve a informar cuando hay una versión más reciente disponible; la misma corrección también está incluida en Windows.

### iOS y tvOS

En iOS, Tailscale puede utilizarse para iniciar sesión en un dispositivo tvOS; en tvOS es el método predeterminado. El código QR y la Auth Key siguen siendo accesibles mediante el botón Play/Pause. La política `ExitNodesPicker=hide` oculta el selector de Exit Node en iOS. tvOS muestra en Top Shelf acciones rápidas para conectarse, usar o funcionar como Exit Node. En ambas plataformas se han corregido la caché DNS al cambiar los pares y un error de búfer que podía bloquear las conexiones. El artículo [Tailscale: comparación entre Exit Node y rutas de subred](/blog/tailscale-exit-node-subnet-routes) ofrece más información sobre los Exit Nodes.

### Android

Los accesos directos del launcher para conectar y desconectar están disponibles al mantener pulsado el icono de la aplicación y pueden utilizarse desde aplicaciones de automatización. La resolución DNS al alternar entre Wi-Fi y datos móviles es más fiable. Se han corregido un bloqueo en segundo plano, la ausencia de actualizaciones del backend en Tailnets grandes o muy utilizados y una lista de dispositivos que, tras cerrar sesión o cambiar de cuenta, mostraba dispositivos del Tailnet anterior.

## Problemas conocidos

El changelog no menciona problemas conocidos para las versiones 1.104.4 a 1.106.3 (a fecha de 3 de diciembre de 2026). Sigue aplicándose lo indicado en 1.104.1: se requiere macOS 13 Ventura o posterior e iOS 16 o posterior. El changelog no aclara si 1.106.3 modifica estos requisitos.

## Procedimiento recomendado

Actualice los clientes a la versión 1.106.3. Como mínimo, la versión 1.104.4 debería estar instalada en todas partes, ya que corrige TS-2026-014 a TS-2026-017; los nodos con Tailscale SSH y reenvío o con Serve tienen prioridad. Hasta la actualización, el reenvío en Tailscale SSH puede desactivarse con `TS_SSH_DISABLE_FORWARDING=1` en el entorno de `tailscaled`, como indica TS-2026-014. Actualice Kubernetes Operator a la versión 1.104.7 o posterior si se utilizan ProxyGroups de tipo `kube-apiserver` o `k8s-proxy` con `acceptRoutes`, y revise los registros de auditoría. En Windows, antes de desplegar 1.106.3 debe decidir si bloquea la Windowed UI mediante `HideWindowedUI`; en macOS, tras la actualización debe comprobar que los valores de MDM se apliquen como se espera. El changelog y los boletines no contienen información sobre el fin de soporte de versiones de cliente anteriores (a fecha de 3 de diciembre de 2026).

## Fuentes

1.  [Tailscale: Changelog](https://tailscale.com/changelog): entradas sobre 1.104.4, 1.104.5, 1.104.6, 1.104.7 y 1.106.3 con fecha y cambios por plataforma, así como notas sobre 1.104.3 y los release candidates 1.106.0 a 1.106.2.

2.  [Tailscale: Security Bulletins](https://tailscale.com/security-bulletins): TS-2026-014 a TS-2026-017 (corregidos en 1.104.4) y TS-2026-018 (corregido en 1.104.7), con descripción, requisitos y medidas.

3.  [¿Qué es exactamente Tailscale y qué ventajas ofrece frente a las conexiones VPN tradicionales?](/blog/tailscale-vorteile-vpn): fundamentos de Tailscale.

4.  [Tailscale: comparación entre Exit Node y rutas de subred](/blog/tailscale-exit-node-subnet-routes): información sobre Exit Nodes y Subnet Routes.
