---
title: "RustDesk 1.5.5: protección IPC para servicios portátiles de Windows y uinput al cambiar de sesión"
navTitle: "RustDesk 1.5.5"
description: "RustDesk 1.5.5 autentica en Windows el servicio IPC de la variante portátil y revoca las conexiones uinput en Linux al cambiar las sesiones de logind. La versión añade opciones para Custom Clients y corrige problemas con el portapapeles, el rechazo de conexiones y el manejo del teclado. Actualice los clientes a la versión 1.5.5 y tenga en cuenta las limitaciones conocidas."
date: "2026-12-09"
kategorie: "Mantenimiento remoto y soporte"
timeToRead: "6 min de lectura"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-5-proteccion-ipc-para-servicios-portatiles-de-windows-y-uinput-al-cambiar-de-sesion"
translationId: article-ba8e0c85975108cf
translationOf: rustdesk-1-5-5
url: https://rafaelpfister.ch/es/blog/rustdesk-1-5-5-proteccion-ipc-para-servicios-portatiles-de-windows-y-uinput-al-cambiar-de-sesion
translationSourceHash: 7c2c8f91d6db3efa1f65730015b8f97fe0616972d5f2c092a2bca9c2bac4bb73
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:23:51.792Z
translationReview: automatic
---

# RustDesk 1.5.5: protección IPC para servicios portátiles de Windows y uinput al cambiar de sesión

RustDesk publicó la versión 1.5.5 el 8 de diciembre de 2026. El cliente autentica el servicio IPC de la variante portátil de Windows antes de transferir el token y, en Linux, desconecta las conexiones uinput cuando cambia la sesión activa de logind. También incorpora opciones de control para Custom Clients, así como correcciones para el portapapeles, las conexiones rechazadas y el manejo del teclado. La versión está dirigida a operadores de clientes RustDesk gestionados y a usuarios de la variante portátil de Windows. El estado anterior se describe en el artículo [RustDesk 1.5.4: Unix-IPC con comprobación de pares, Telegram-2FA sin fallback TLS e instalador sin reglas de firewall](/blog/rustdesk-1-5-4).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| 1.5.5 | 08.12.2026 | Lanzamiento de cliente | Autenticación del servicio IPC de la variante portátil de Windows, revocación de uinput al cambiar de sesión de logind, opciones de Custom Client, correcciones del portapapeles y de conexiones |

El servidor de código abierto `rustdesk-server` no ha recibido una nueva versión para este lanzamiento del cliente. Su lista de versiones sigue indicando la 1.1.16 del 20 de julio de 2026 como versión actual.

## La variante portátil de Windows comprueba IPC antes de transferir el token

En la variante portátil de Windows, el proceso principal de RustDesk posee el listener IPC, mientras que un helper LocalSystem se conecta de vuelta. Según el PR #17455, el proceso principal podía iniciar el helper después de que fallara la creación del listener. El helper transmitía su token de un solo uso antes de comprobar el propietario de la pipe conectada.

La versión 1.5.5 espera a que se cree el listener antes de ambas rutas de elevación. El helper comprueba el proceso iniciado mediante la hora de creación y la ruta nativa del archivo ejecutable. A continuación, comprueba el PID y la sesión del servidor de la pipe y realiza el handshake del token en la misma conexión. Los workers de pantalla y cursor solo reciben memoria compartida tras un handshake correcto. RustDesk rechaza conexiones procedentes de un launcher o archivo ejecutable inesperado.

Para los operadores de clientes portátiles, la comprobación de ruta es relevante: el PR describe una identidad de ruta, pero no una atestación independiente de los bytes cargados en los procesos. Para el inicio de sesión, la cuenta debe disponer del permiso `WRITE_DAC` para el directorio del archivo ejecutable; de lo contrario, el helper no se inicia. En la salida Sciter empaquetada, este directorio se encuentra en `%LOCALAPPDATA%` del usuario que inicia el proceso.

## Linux: revocar uinput al cambiar la sesión activa

El servicio de Linux puede mantener una conexión uinput con una sesión de escritorio después de perder el seat. Por ello, el PR #17483 se suscribe a los cambios de la sesión `seat0` activa de logind y revoca las conexiones de teclado, ratón y control en cuanto la supervisión informa de un cambio. Después, el servidor Wayland gestionado puede reiniciarse para la sesión activa y abrir nuevos canales de entrada.

Este reinicio desconecta los viewers y las sesiones de terminal activos. Un reinicio de logind o del D-Bus del sistema suspende uinput hasta que la supervisión vuelva a estar disponible; después, el Wayland-`--server` gestionado se reinicia una vez. En servidores root-greeter sin DRM o con `RUSTDESK_FORCED_DISPLAY_SERVER=x11`, la comprobación de seat sigue aplicándose. Si se produce un cambio de sesión entre la actualización del servicio y el inicio, este espera hasta el siguiente ciclo del servicio.

## Funciones para el control de conexiones y Custom Clients

Con la opción local `allow-close-other-connections-on-remote-desktop-window-close` y el valor `Y`, RustDesk puede cerrar otras conexiones con el mismo par al cerrar la última pestaña o ventana de escritorio remoto. Esto afecta a la transferencia de archivos, túneles TCP, RDP, cámara y terminal. La opción está desactivada de forma predeterminada. Varias vistas de escritorio del mismo par permanecen abiertas mientras alguna de ellas siga abierta.

La asignación se realiza dentro de un proceso controlador mediante el ID del par. Un ID de par y una dirección IP de la misma máquina se consideran destinos distintos. Una conexión en curso de establecimiento puede no recibir la orden de cierre si el canal de comandos Rust y el flujo de eventos Flutter aún no se han inicializado.

Custom Clients reciben tres nuevas opciones para las acciones de conexión saliente en el dispositivo controlador:

- `hide-view-camera-menu` oculta «View camera».
- `hide-terminal-menu` oculta «Terminal» y «Terminal (Run as administrator)».
- `hide-tcp-tunneling-menu` oculta «TCP tunneling and RDP».

Las opciones afectan a las tarjetas de pares, los menús de ID remoto, los submenús de aprobación de solicitudes y la barra de herramientas de sesión, siempre que la plataforma correspondiente ofrezca la acción. Un valor ausente o `N` mantiene los menús habituales. Los inicios desde la línea de comandos, los enlaces `rustdesk://` , la creación de sesiones y los permisos en el dispositivo controlado no cambian.

## Otras correcciones

- **Portapapeles de macOS:** RustDesk revierte la comprobación del propietario de URL de archivos de la versión 1.5.4 después de que los usuarios informaran de bloqueos al acceder al portapapeles. Con ello, el código vuelve al estado de la versión 1.5.3. Un archivo copiado desde el par debe pegarse de nuevo en el Mac en un plazo de 30 segundos.
- **Portapapeles de Windows:** En el modo File-only, RustDesk rechaza solicitudes de formatos no válidos o no permitidos. Las transferencias de archivos mediante el portapapeles se conservan.
- **Conexiones rechazadas:** Tras un rechazo manual, el host espera hasta un segundo a que la otra parte cierre la conexión. Así, la otra parte tiene tiempo de recibir el motivo del cierre. Si un relay está bloqueado, no se garantiza la entrega.
- **Manejo del teclado:** Con la tecla Tab, el foco puede volver a los botones del diálogo en el grabador de atajos. Las combinaciones de Tab modificadas siguen disponibles para la grabación.
- **Nombres de sesión:** La lista desplegable de la pestaña CM muestra nombres de sesión.

Las notas de la versión no mencionan números CVE ni valores CVSS. La página de Security Advisories del proyecto no mostraba avisos publicados el 9 de diciembre de 2026.

## Problemas conocidos

- **Protección contra rollback en actualizaciones firmadas:** pendiente. Las fuentes de la versión 1.5.5 no mencionan ningún cambio.
- **Variante portátil de Windows:** Un nuevo inicio puede fallar si hay un helper bloqueado. Según el PR #17455, el listener se recupera en un plazo de 15 segundos. Para el inicio de sesión se requiere `WRITE_DAC` en el directorio del archivo ejecutable.
- **Trusted Devices V2:** Las limitaciones conocidas sobre la revocación asíncrona y el vencimiento según el reloj del sistema del host no se tratan en las fuentes de la versión 1.5.5.
- **Fallback de relay con `--mask`, nombre de pipe previamente ocupado y respuestas de estrategia no autenticadas:** Las fuentes de la versión 1.5.5 no mencionan ningún cambio al respecto.
- **Toma del listener Unix-IPC, gestos de Android y captura DRM:** Las fuentes de la versión 1.5.5 no mencionan ningún cambio al respecto.
- **Portapapeles de archivos de macOS:** Los archivos del par deben pegarse en un plazo de 30 segundos. La limitación vuelve a aplicarse porque la corrección de la versión 1.5.4 se revirtió debido a bloqueos.
- **Linux-uinput:** Al reiniciar logind o el D-Bus del sistema, RustDesk suspende uinput hasta que se restablece la supervisión y reinicia el Wayland-`--server` gestionado. Los viewers activos y los terminales abiertos se desconectan durante este proceso.
- **Cierre de otras conexiones:** Una conexión en curso de establecimiento puede no recibir la orden de cierre si los canales necesarios aún no se han inicializado.

## Procedimiento recomendado

Actualice los clientes a la versión 1.5.5. En instalaciones portátiles de Windows, compruebe el permiso `WRITE_DAC` para el directorio del archivo ejecutable si RustDesk se utiliza en el inicio de sesión. En dispositivos Linux con servidor Wayland gestionado, prevea interrupciones de sesión al reiniciar logind o el D-Bus del sistema. Active la nueva opción para cerrar otras conexiones solo después de realizar pruebas si desea que las transferencias de archivos, sesiones de terminal o túneles también finalicen al cerrar la última ventana de escritorio remoto. Las notas de la versión no indican comandos de actualización ni plazos de soporte (a fecha de 9 de diciembre de 2026).

## Fuentes

1.  [GitHub: lanzamiento de RustDesk 1.5.5](https://github.com/rustdesk/rustdesk/releases/tag/1.5.5): notas de la versión con fecha, funciones y correcciones.

2.  [GitHub: lanzamientos de RustDesk](https://github.com/rustdesk/rustdesk/releases): lista de versiones con 1.5.5 y 1.5.4.

3.  [GitHub: PR #17455, IPC del servicio portátil](https://github.com/rustdesk/rustdesk/pull/17455): autenticación del servicio IPC, handshake del token y limitaciones conocidas.

4.  [GitHub: PR #17483, uinput al cambiar sesiones de logind](https://github.com/rustdesk/rustdesk/pull/17483): revocación de conexiones uinput, reinicio de Wayland y limitaciones.

5.  [GitHub: PR #17447, cerrar otras conexiones](https://github.com/rustdesk/rustdesk/pull/17447): opción, comportamiento y limitación temporal conocida.

6.  [GitHub: PR #17442, ocultar menús en Custom Clients](https://github.com/rustdesk/rustdesk/pull/17442): opciones y ámbito para cámara, terminal y TCP tunneling.

7.  [GitHub: PR #17476, portapapeles de archivos de macOS](https://github.com/rustdesk/rustdesk/pull/17476): reversión de la comprobación de propietario, informes de bloqueos y limitación de 30 segundos.

8.  [GitHub: PR #17463, modo File-only en Windows](https://github.com/rustdesk/rustdesk/pull/17463): rechazo de formatos de portapapeles no permitidos.

9.  [GitHub: PR #17445, conexiones rechazadas](https://github.com/rustdesk/rustdesk/pull/17445): tiempo de espera para transmitir el motivo del cierre.

10.  [GitHub: PR #17421, Tab en el grabador de atajos](https://github.com/rustdesk/rustdesk/pull/17421): foco del teclado y grabación de atajos.

11.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): ningún aviso publicado el 9 de diciembre de 2026.

12.  [GitHub: lanzamientos de rustdesk-server](https://github.com/rustdesk/rustdesk-server/releases): sigue en la versión 1.1.16 del 20 de julio de 2026.

13.  [RustDesk 1.5.4: Unix-IPC con comprobación de pares, Telegram-2FA sin fallback TLS e instalador sin reglas de firewall](/blog/rustdesk-1-5-4): estado de la versión anterior.
