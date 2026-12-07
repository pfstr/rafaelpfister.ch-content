---
title: "RustDesk 1.5.4: IPC Unix con verificación de pares, 2FA de Telegram sin fallback TLS e instalador sin reglas de firewall"
navTitle: "RustDesk 1.5.4"
description: "RustDesk 1.5.4 verifica en Linux y macOS los remitentes de mensajes IPC, evita que el token del bot de Telegram aparezca en registros y conexiones sin certificado válido, y aplica el permiso de teclado en Android. Entre las novedades se incluyen un parámetro del instalador para evitar reglas de firewall y captura DRM en todos los paquetes de Linux. Se recomienda actualizar todos los clientes."
date: "2026-12-07"
kategorie: "Soporte y asistencia remota"
timeToRead: "6 min de lectura"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-4-ipc-unix-con-verificacion-de-pares-2fa-de-telegram-sin-fallback-tls-e-instalador"
translationId: article-7749e048aece8765
translationOf: rustdesk-1-5-4
url: https://rafaelpfister.ch/es/blog/rustdesk-1-5-4-ipc-unix-con-verificacion-de-pares-2fa-de-telegram-sin-fallback-tls-e-instalador
translationSourceHash: 7cdeb674e741531d9d4a541605cf6c2aeb9e07e7c34e567a0d9ea63012af02ca
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T04:24:40.725Z
translationReview: automatic
---

# RustDesk 1.5.4: IPC Unix con verificación de pares, 2FA de Telegram sin fallback TLS e instalador sin reglas de firewall

RustDesk publicó el 5 de diciembre de 2026 la versión 1.5.4 del cliente, casi cuatro semanas después de la 1.5.3. La versión incorpora diez funciones nuevas, dos cambios y 54 correcciones de errores. Son relevantes para la seguridad la verificación de las credenciales de pares en IPC Unix en Linux y macOS, el tratamiento del token del bot de Telegram durante el inicio de sesión con dos factores, la aplicación del permiso de teclado en Android y la omisión de la contraseña predefinida de la libreta de direcciones en la carga de información del sistema. El fabricante no menciona ninguna CVE ni aviso de seguridad al respecto (a 7 de diciembre de 2026). Para los administradores también son relevantes el nuevo parámetro del instalador `FIREWALLRULES` en Windows, la captura DRM en todos los paquetes de Linux y el intervalo de heartbeat configurable hacia el servidor API. El estado anterior se describe en el artículo [RustDesk 1.5.3: conexión con aprobación, destinos de relay verificados e IPC de Windows reforzado](/blog/rustdesk-1-5-3).

## Versiones de un vistazo

| Versión | Fecha | Tipo | Puntos principales |
|---|---|---|---|
| 1.5.4 | 05.12.2026 | Lanzamiento de cliente | Autenticación IPC Unix, token de Telegram sin registro ni fallback TLS, permiso de teclado de Android, sin contraseña de libreta de direcciones en la carga de Sysinfo, `FIREWALLRULES` para el instalador de Windows, captura DRM en todos los paquetes de Linux, intervalo de heartbeat, rustls 0.23.46, 54 correcciones de errores |

Entre la 1.5.3 y la 1.5.4, en la página de lanzamientos solo figura la compilación Nightly. El servidor de código abierto (`rustdesk-server`) no ha recibido un nuevo lanzamiento; la última versión sigue siendo la 1.1.16 del 20 de julio de 2026.

## Correcciones relevantes para la seguridad

### IPC Unix con verificación de credenciales de pares (PR #17235)

En Linux y macOS, el listener principal verifica las credenciales de pares del kernel antes de procesar mensajes IPC. Según el PR, esto afecta entre otros a la sincronización de configuración y a los cambios de contraseñas y credenciales, que hasta ahora no se verificaban frente a la identidad del remitente. El listener ahora solo acepta root o su propia UID y, en las versiones instaladas, además solo el ejecutable esperado. Los comandos de administración de root comprueban la UID y el ejecutable del servidor antes de enviar configuración o credenciales, y los mensajes de sincronización del servicio de clientes no root deben coincidir con la UID y el PID del proceso que mantiene el socket del usuario. El PR se fusionó el 30 de noviembre de 2026.

El PR indica las siguientes limitaciones:

- Si un listener aún en ejecución no puede resolver su propia ruta de ejecutable tras una actualización de paquete, rechaza la transferencia. Solución según el PR: reiniciar el proceso que mantiene el socket.
- Si una copia instalada y otra portátil comparten UID y socket, el resultado depende de qué copia mantiene el socket. Administre un listener instalado con la GUI de la misma instalación.
- En Nix, el listener rechaza pares cuyo ejecutable apunta a otra ruta de `/nix/store`. Según el autor, no se ha probado una actualización con generaciones mezcladas.

### Token del bot de Telegram durante el inicio de sesión con dos factores (PR #17375)

La API del bot de Telegram espera el token en la ruta de la URL. Según el PR, RustDesk escribía hasta ahora el token en el archivo de registro en cada inicio de sesión 2FA si `api.telegram.org` no era accesible. Además, ante un error TLS, el cliente repetía la solicitud aceptando certificados no válidos, de modo que una parte en la ruta de red podía obtener el token y el código 2FA. Ahora RustDesk envía las solicitudes de Telegram una vez mediante rustls con verificación de certificados (en el escritorio, frente a los certificados raíz del sistema operativo), sin fallback y sin URL en los mensajes de error. La salida de depuración enmascara los campos de token.

Las redes con interceptación TLS cuya CA no sea de confianza para el sistema operativo ya no pueden acceder a Telegram; el autor lo describe como intencionado. Si utiliza Telegram para 2FA detrás de un proxy de este tipo, la CA de interceptación debe estar en el almacén de certificados del sistema o Telegram debe quedar excluido de la interceptación. El PR no menciona medidas para archivos de registro de versiones anteriores.

### Otras correcciones

- **Permiso de teclado de Android (PR #17061):** según el PR, las entradas de ratón, táctiles y de teclado de una contraparte se seguían transmitiendo incluso cuando el permiso de teclado estaba desactivado. Ahora los tres manejadores verifican antes el permiso. Como cambio de comportamiento, un clic de la contraparte ya no despierta la pantalla si no se permite la entrada; en sesiones de solo visualización, el usuario debe encender la pantalla en el dispositivo.
- **Carga de Sysinfo (PR #17130):** la contraseña predefinida de la libreta de direcciones ya no se envía al servidor API junto con la información del sistema. El resto de la información del sistema se sigue transfiriendo.
- **Modo de privacidad (PR #17090, #17333):** correcciones en la inicialización y en la restauración tras un bloqueo de la pantalla.
- **Terminales root en Linux (PR #17395):** limitados al escritorio root activo.
- **Portapapeles (PR #17065, #17113):** los servicios del portapapeles solo se inician tras la autorización; en Windows se ha corregido una fuga en las respuestas del portapapeles.
- **rustls (PR #17371):** actualizado a 0.23.46.

## Nuevas funciones para operaciones y despliegue

### Instalador de Windows sin reglas de firewall (PR #17107)

El instalador reconoce el parámetro `FIREWALLRULES`. El PR menciona las siguientes llamadas:

```powershell
msiexec /i RustDesk.msi /qn FIREWALLRULES=N
RustDesk.exe --silent-install FIREWALLRULES=N
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `/i RustDesk.msi` | instala el paquete MSI |
| `/qn` | instalación sin interfaz de usuario |
| `--silent-install` | instalación silenciosa con el instalador EXE |
| `FIREWALLRULES=N` | no crea reglas de firewall; `Y`, `y` o `1` las crean, `N`, `n` o `0` las omiten |

</details>

Sin parámetros, el instalador utiliza la selección guardada; de lo contrario, crea las reglas. Ambos instaladores guardan la selección en el registro, por lo que las actualizaciones MSI y las reinstalaciones EXE la adoptan. Una desinstalación elimina siempre las reglas de firewall y también borra la selección guardada; tras una desinstalación completa, una nueva instalación necesita de nuevo el parámetro. La opción solo existe en la línea de comandos. Según el PR, la desinstalación de actualización de un paquete anterior puede volver a crear brevemente las reglas antes de que el nuevo paquete las elimine.

### Captura DRM en todos los paquetes de Linux (PR #17089)

La captura DRM/KMS ya no está en el paquete independiente `rustdesk-unattended-wayland`, sino incluida en todos los paquetes de Linux (deb, rpm, SUSE-rpm, Arch). El paquete deb sustituye a `rustdesk-unattended-wayland`. La función está desactivada de forma predeterminada y se activa mediante la opción `allow-drm-capture`: en la GUI (casilla «Use DRM screen capture» en el área Wayland de la configuración general), mediante `sudo rustdesk --option allow-drm-capture Y` o mediante una política o un Custom Client.

Según el PR:

- Quien cambie desde `rustdesk-unattended-wayland` encontrará la captura DRM desactivada y deberá activarla.
- Un cambio de la opción reinicia todos los procesos `--server`, desconecta las sesiones en curso y finaliza las sesiones de terminal abiertas.
- Cualquier usuario local que pueda abrir la GUI puede activar la opción para todo el sistema. Si esto no debe ser posible, establezca el valor mediante una política o un Custom Client.
- Si no se puede cargar libdrmtap (por ejemplo, con una glibc antigua), la opción y el aviso quedan ocultos y la captura continúa mediante PipeWire.

### Otras novedades

- **Intervalo de heartbeat (PR #17256):** la opción `api-idle-heartbeat-interval-seconds` establece con qué frecuencia un dispositivo inactivo envía un heartbeat al servidor API. El valor predeterminado es de 15 segundos y se permiten entre 15 y 300 segundos. Según el PR, está pensado para dispositivos con conexión basada en volumen. Al cambiar de servidor API se envía inmediatamente un heartbeat.
- **Custom Clients (PR #16968, #17092, #17318):** texto propio para el botón Quit en clientes solo entrantes, ocultación del inicio de sesión con nombre de usuario y contraseña, ocultación de acciones y menús de la barra de herramientas de sesión.
- **macOS (PR #17135):** visualización de una cámara remota.
- **Otros:** modo de teclado en la configuración de visualización (PR #17236), compilación Linux para riscv64 en la CI (PR #16374), barras laterales redimensionables para la libreta de direcciones y los dispositivos accesibles (PR #17153). Se ha eliminado la tarjeta de aviso obsoleta de SELinux (PR #17197).

## Correcciones de errores por plataforma

- **macOS:** panic al iniciar, grabación de audio interrumpida al interrumpirse el flujo de ScreenCaptureKit, expulsión del DMG durante la actualización, URL de archivos en el portapapeles.
- **Windows:** visualización de unidades al ordenar, tamaños de archivos en listas de archivos, Unicode en Auto-Type, teclas de navegación con indicador Extended, comprobación de actualizaciones en el registro, aviso cuando falta el servicio, helper de terminal de 32 bits (ConPTY), tamaños de iconos.
- **Linux:** diseño de ventana tras minimizar, desplazamiento horizontal mediante uinput, movimiento relativo del ratón, cursores X11 vacíos, fondo transparente desde Flutter 3.27, no iniciar `--server` en suspensión, AppImage en aarch64.
- **Wayland:** flujos no asignados, portales solo con DMA-BUF (p. ej., niri), sin aviso de selección cuando existe un token de restauración, pasos de desplazamiento discretos.
- **Android:** interruptor de registro, sincronización del servicio de entrada, orientación del ratón virtual, gestor de archivos sobre la barra de navegación.
- **Otros:** selección de idioma para noruego, orden de inicialización de libsodium, propagación de errores en TCP y WebSocket, entrega del motivo de cierre durante el apagado, comparación de archivos con hora de modificación en segundos enteros.

## Problemas conocidos

- **Protección contra reversión en actualizaciones firmadas (desde 1.5.1):** sigue abierta. Las notas de la versión 1.5.4 no mencionan ningún cambio al respecto.
- **Variante portátil en Windows (desde 1.5.1):** las notas de la versión 1.5.4 no mencionan ningún cambio al respecto.
- **Trusted Devices V2 (desde 1.5.1):** los límites conocidos (revocación asíncrona, caducidad según el reloj del sistema del host) no se abordan en las notas de la versión 1.5.4.
- **Fallback de relay con `--mask` (desde 1.5.3):** las notas de la versión 1.5.4 no mencionan ningún cambio al respecto.
- **Nombre de pipe ocupado previamente (desde 1.5.3):** las notas de la versión 1.5.4 no mencionan ningún cambio al respecto.
- **Respuestas de políticas (desde 1.5.3):** siguen sin autenticarse. Las notas de la versión 1.5.4 no mencionan ningún cambio al respecto.
- **Transferencia del listener IPC Unix (nuevo):** tras una actualización de paquete, la transferencia puede fallar si el listener antiguo no resuelve su ruta de ejecutable (PR #17235). En macOS, según la revisión, el listener antiguo registra un rechazo aunque la transferencia tiene éxito.
- **Gestos de Android (nuevo):** si el permiso se revoca durante un gesto de deslizamiento o arrastre, el servicio de entrada puede, según el PR #17061, permanecer a mitad del gesto.
- **Captura DRM (nuevo):** según el PR #17089, los paquetes aarch64 y Arch, la pantalla de bienvenida de GDM y SELinux en Fedora/RHEL no se habían verificado en el momento de la fusión.

## Procedimiento recomendado

Actualice todos los clientes a la versión 1.5.4. En Linux y macOS, tras la actualización del paquete, asuma que debe reiniciarse el proceso RustDesk en ejecución si la GUI no establece conexión con el listener (PR #17235). Antes del despliegue, compruebe si utiliza la 2FA de Telegram detrás de un proxy de interceptación TLS, si deben suprimirse las reglas de firewall en Windows mediante `FIREWALLRULES=N` y si los dispositivos Linux utilizaban hasta ahora `rustdesk-unattended-wayland`; allí deberá activarse la captura DRM tras la actualización. El servidor de código abierto no necesita actualizarse para esta versión. Las notas de la versión no contienen información sobre plazos de soporte (a 7 de diciembre de 2026).

## Fuentes

1.  [GitHub: RustDesk Release 1.5.4](https://github.com/rustdesk/rustdesk/releases/tag/1.5.4): notas de la versión con fecha, funciones nuevas, cambios y correcciones de errores.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): lista de versiones; entre 1.5.3 y 1.5.4, solo compilación Nightly.

3.  [GitHub: PR #17235, autenticación IPC Unix](https://github.com/rustdesk/rustdesk/pull/17235): verificación de credenciales de pares, compatibilidad y limitaciones.

4.  [GitHub: PR #17375, token del bot de Telegram](https://github.com/rustdesk/rustdesk/pull/17375): token en registros, fallback TLS y comportamiento tras la interceptación TLS.

5.  [GitHub: PR #17061, permiso de teclado de Android](https://github.com/rustdesk/rustdesk/pull/17061): aplicación del permiso y cambio de comportamiento.

6.  [GitHub: PR #17130, Sysinfo sin contraseña de libreta de direcciones](https://github.com/rustdesk/rustdesk/pull/17130): eliminación de la contraseña de la carga.

7.  [GitHub: PR #17107, instalador sin reglas de firewall](https://github.com/rustdesk/rustdesk/pull/17107): parámetro `FIREWALLRULES`, llamadas y comportamiento durante actualización y desinstalación.

8.  [GitHub: PR #17089, captura DRM en todos los paquetes de Linux](https://github.com/rustdesk/rustdesk/pull/17089): opción `allow-drm-capture`, cambio de paquete y verificaciones pendientes.

9.  [GitHub: PR #17256, intervalo de heartbeat](https://github.com/rustdesk/rustdesk/pull/17256): opción `api-idle-heartbeat-interval-seconds`, valor predeterminado e intervalo.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): ningún aviso publicado (a 7 de diciembre de 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): última versión del servidor 1.1.16 del 20 de julio de 2026.

12.  [RustDesk 1.5.3: conexión con aprobación, destinos de relay verificados e IPC de Windows reforzado](/blog/rustdesk-1-5-3): estado de la versión anterior.
