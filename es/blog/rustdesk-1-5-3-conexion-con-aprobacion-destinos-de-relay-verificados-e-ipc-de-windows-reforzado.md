---
title: "RustDesk 1.5.3: conexión con aprobación, destinos de relay verificados e IPC de Windows reforzado"
navTitle: "RustDesk 1.5.3"
description: "RustDesk 1.5.3 incorpora conexiones sin contraseña con aprobación de la otra parte, solo acepta solicitudes de relay para direcciones ofrecidas y autentica las tuberías IPC en Windows. Las estrategias del servidor ya no pueden modificar configuraciones sensibles. Se recomienda actualizar todos los clientes."
date: "2026-11-11"
kategorie: "Asistencia remota y soporte"
timeToRead: "5 min de lectura"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-3-conexion-con-aprobacion-destinos-de-relay-verificados-e-ipc-de-windows-reforzado"
translationId: article-557eece28ec889f1
translationOf: rustdesk-1-5-3
translationSourceHash: 514f53bd3d54bedf2f91dd04006d448eed435ae9f456d14aab12ed2aa032295d
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:36:12.241Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/rustdesk-1-5-3-conexion-con-aprobacion-destinos-de-relay-verificados-e-ipc-de-windows-reforzado
---

# RustDesk 1.5.3: conexión con aprobación, destinos de relay verificados e IPC de Windows reforzado

RustDesk publicó el 9 de noviembre de 2026 la versión 1.5.3 del cliente, ocho días después de la 1.5.1. La página de lanzamientos no incluye una versión 1.5.2. El lanzamiento incorpora una nueva función (establecer conexiones con aprobación de la otra parte), un cambio en la lógica de relay y 22 correcciones de errores. Varias de ellas afectan a procesos relevantes para la seguridad: validación de direcciones de relay y UUID de relay, autenticación de las Named Pipes en Windows, claves de configuración bloqueadas en estrategias del servidor y, de nuevo, la transferencia al instalador en Windows. El fabricante no menciona ninguna CVE ni aviso de seguridad al respecto (a 11 de noviembre de 2026). El lanzamiento se dirige a todos quienes operan clientes de RustDesk, especialmente en Windows y con servidor propio. El estado anterior, con actualizaciones firmadas y Trusted Devices V2, se describe en el artículo [RustDesk 1.5.1: actualizaciones firmadas, Trusted Devices V2 y refuerzo de la transferencia de archivos](/blog/rustdesk-1-5-1).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos principales |
|---|---|---|---|
| 1.5.3 | 09.11.2026 | Lanzamiento del cliente | Request approval, relay solo a direcciones ofrecidas, autenticación IPC en Windows, claves bloqueadas en estrategias, correcciones del instalador (F-Secure, Junction), correcciones para macOS, DRM, Wayland, Android e iOS |

El servidor de código abierto (`rustdesk-server`) no ha recibido ningún lanzamiento nuevo; la última versión sigue siendo la 1.1.16, del 20 de julio de 2026.

## Nueva función: Request approval

Con la PR #16784 se puede establecer una conexión sin contraseña de RustDesk. La otra parte debe aceptarla en un diálogo. Según la PR, en este modo el cliente no envía ninguna contraseña desde ninguna fuente, tampoco desde el almacenamiento local ni desde la libreta de direcciones. Se ignora una contraseña proporcionada explícitamente. La selección aparece como el submenú «Request approval» en el desplegable de ID y en los menús de las tarjetas de pares, respectivamente con los tipos de conexión admitidos por la plataforma y la otra parte (conexión, transferencia de archivos y otros).

Para scripts y accesos directos, la PR menciona el parámetro de línea de comandos `--request-approval` y el parámetro URI `request-approval=true`. El modo se conserva al reconectar, al mover una sesión a otra ventana y en conexiones adicionales desde la barra de herramientas remota. Las conexiones normales mantienen su comportamiento de contraseña anterior.

Según la PR, se aplican los siguientes límites:

- Los métodos de autenticación disponibles no se negocian con la otra parte. Si allí solo se permite el inicio de sesión con contraseña o se aplican restricciones en la pantalla de inicio de sesión, estas siguen aplicándose como hasta ahora.
- Si ya existe una ventana para el mismo par y el mismo tipo de conexión, RustDesk la activa sin cambiar el tipo de inicio de sesión. Para una nueva conexión con aprobación, cierre primero la sesión existente.
- Con multiplexación de túneles, un túnel ya aprobado puede reutilizarse sin una nueva confirmación.

La PR no contiene información sobre la compatibilidad con versiones anteriores de la otra parte.

## Relay solo a direcciones ofrecidas

La PR #16858 cierra una brecha en la negociación de relay. Hasta ahora, el lado controlado adoptaba sin comprobar la dirección de relay y el UUID de un mensaje `RequestRelay` reenviado y se conectaba a la dirección indicada. Ahora, el lado controlado guarda las direcciones de relay que se le ofrecieron, así como el relay que elegiría él mismo (como máximo 32 entradas, válidas durante diez minutos desde el último mensaje). Descarta las solicitudes con otro relay antes de la resolución de nombres. Además, ambas partes rechazan UUID vacíos o de más de 128 bytes, así como los que contienen caracteres distintos de letras ASCII, cifras, `-` y `_`. Según la PR, esto coincide con la comprobación que ya realiza hbbs.

Una solicitud rechazada no recibe respuesta, por lo que el intento de relay del controlador expira en lugar de mostrar un mensaje de error. Un relay que elimine de la configuración dejará de aceptarse como muy tarde diez minutos después de su último mensaje.

Para los operadores de un servidor propio, una limitación es relevante: si hbbs se ejecuta con la opción marcada como obsoleta `--mask`, se rechaza la alternativa a un relay tras un intento fallido de WebRTC cuando hbbs ha reescrito la dirección de relay para la LAN. Este punto seguía abierto al realizarse el merge. Compruebe si su instancia de hbbs utiliza `--mask` y pruebe las conexiones de relay después de la actualización.

## Otras correcciones relevantes para la seguridad

- **IPC de Windows (PR #16755):** Según la PR, hasta ahora otros usuarios podían crear instancias adicionales del servidor de las Named Pipes para la IPC principal y de servicio, interceptando así conexiones a RustDesk, leyendo datos IPC o falsificando respuestas de configuración. Los clientes ahora abren las tuberías sin ese derecho y autentican el servidor antes del intercambio de datos. Las tuberías de servicio deben pertenecer a SYSTEM. Según la PR, sigue siendo posible un ataque de denegación de servicio si un atacante ocupa primero el nombre de la tubería, y las versiones anteriores con reglas de acceso más abiertas no pueden establecer conexión hasta la actualización.
- **Estrategias (PR #16696):** Las estrategias distribuidas por el servidor mediante heartbeat ya no pueden modificar configuraciones sensibles. Entre las claves bloqueadas se encuentran `api-server`, `custom-rendezvous-server`, `relay-server`, `key`, `2fa`, `bot`, `enable-trusted-devices`, `trusted-device-expiration-days` y `websocket-port`. Siguen siendo configurables, por ejemplo, `approve-mode`, `verification-method`, `access-mode`, `whitelist`, `id-whitelist` y `allow-auto-update`. Las claves rechazadas se registran sin su valor. El autor describe explícitamente el cambio como un refuerzo limitado: las respuestas de estrategia siguen sin autenticarse.
- **Instalador de Windows (PR #16889, #16908, #16871):** Se ha eliminado de nuevo la transferencia mediante una Named Pipe introducida con la 1.5.1, ya que, según la PR, impedía la instalación y «Stop service» en sistemas con F-Secure DeepGuard (error `0x800700E8`). La protección de los archivos preparados se basa ahora en las DACL restrictivas de la 1.5.1 y en directorios de staging propios cuyos handles permanecen abiertos durante la transferencia. Si `C:\Windows\Temp` se redirige mediante una Junction, el instalador utiliza en su lugar la carpeta ProgramData del sistema, en vez de abortar con un error.
- **macOS (PR #16729, #16879):** El Privacy Mode se desactiva al finalizar la sesión antes de bloquearse, y el daemon de servicio se inicia directamente en lugar de mediante `sh`.
- **Lista blanca de IP (PR #16692):** Se ignoran los espacios alrededor de las entradas de la lista blanca de IP.

Si la instalación se interrumpe en Windows con F-Secure, pruebe la 1.5.3 en un dispositivo afectado antes de realizar un despliegue generalizado. Según la PR #16889, la confirmación de la corrección de F-Secure por parte de quien la notificó seguía pendiente al realizarse el merge. Si hasta ahora distribuye valores de configuración como servidores de API, ID o relay mediante estrategias, deberá configurarlos por otra vía en el futuro.

## Correcciones de errores por plataforma

- **Windows:** La desinstalación continúa después de errores en la sincronización de la configuración, se vuelve a intentar el IPC de servicio antes de cerrar la GUI y primero se escribe el marcador de propietario del portapapeles.
- **Linux:** La pantalla de inicio de sesión con greetd y Wayland se proporciona mediante DRM, el contenido de pantalla sin cambios no se vuelve a codificar bajo DRM y los errores de captura Wayland no asignados aparecen con su mensaje real en lugar de «x11 expected».
- **Android:** Ya no hay bloqueos con contenido del portapapeles superior a 1 MB, los frames se copian antes de liberar la imagen y el hebreo y el indonesio se asignan correctamente desde códigos de configuración regional antiguos.
- **iOS:** La pantalla de inicio sigue el modo oscuro del sistema.
- **Otros:** El reenvío de puertos mantiene abierto el handle de KCP y envía un motivo de cierre, las barras laterales de la ventana de aceptación permanecen en el monitor actual en Windows, los dispositivos de entrada de audio se buscan solo entre los dispositivos de entrada y el tamaño mínimo de la ventana principal de Sciter deja de escalarse dos veces.

## Problemas conocidos

- **Protección contra rollback en actualizaciones firmadas (de la 1.5.1):** pendiente. Las notas de lanzamiento de la 1.5.3 no mencionan ningún cambio al respecto.
- **Variante portátil en Windows (de la 1.5.1):** Según la PR #15914, el refuerzo se trasladó a una rama separada. Las notas de lanzamiento de la 1.5.3 no mencionan ningún cambio al respecto.
- **Trusted Devices V2 (de la 1.5.1):** Los límites conocidos (revocación asíncrona, vencimiento según el reloj del sistema del host) no se tratan en las notas de lanzamiento de la 1.5.3.
- **Fallback de relay con `--mask` (nuevo):** pendiente según la PR #16858.
- **Nombre de tubería ocupado previamente (nuevo):** Según la PR #16755, sigue siendo posible una denegación de servicio.
- **Solicitud de UAC cancelada (nuevo):** Según la PR #16889, los archivos preparados permanecen en el directorio protegido y un administrador puede eliminarlos.
- **Respuestas de estrategia (nuevo):** siguen sin autenticarse. En despliegues con HTTP en lugar de HTTPS, las opciones aún permitidas son manipulables según la PR #16696.

## Procedimiento recomendado

La versión objetivo para todos los clientes es la 1.5.3. Dado que, según la PR #16755, las versiones anteriores no pueden establecer conexión con las tuberías IPC reforzadas hasta actualizarse, actualice conjuntamente todos los componentes de RustDesk de un dispositivo en Windows. Antes del despliegue, compruebe si distribuye direcciones o claves de servidor mediante estrategias, si hbbs se ejecuta con `--mask` y si se utiliza F-Secure en los sistemas de destino. El servidor API debe ser accesible mediante HTTPS, como ya se recomendaba para la 1.5.1. El servidor de código abierto no necesita actualizarse para este lanzamiento. Las notas de lanzamiento no contienen información sobre plazos de soporte (a 11 de noviembre de 2026).

## Fuentes

1.  [GitHub: RustDesk Release 1.5.3](https://github.com/rustdesk/rustdesk/releases/tag/1.5.3): notas de lanzamiento con fecha, nueva función, cambio y correcciones de errores.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): lista de versiones sin lanzamiento 1.5.2.

3.  [GitHub: PR #16784, request approval](https://github.com/rustdesk/rustdesk/pull/16784): proceso, parámetros y límites de la conexión con aprobación.

4.  [GitHub: PR #16858, relay solo a direcciones ofrecidas](https://github.com/rustdesk/rustdesk/pull/16858): lista de permitidas para direcciones de relay, validación de UUID y limitación con `--mask`.

5.  [GitHub: PR #16755, Windows IPC server auth](https://github.com/rustdesk/rustdesk/pull/16755): protección de las Named Pipes, compatibilidad y riesgo restante.

6.  [GitHub: PR #16696, claves bloqueadas en estrategias](https://github.com/rustdesk/rustdesk/pull/16696): opciones bloqueadas y aún permitidas, ausencia de autenticación de las respuestas.

7.  [GitHub: PR #16889, eliminación de la transferencia por Pipe en el instalador](https://github.com/rustdesk/rustdesk/pull/16889): relación con F-Secure DeepGuard y comportamiento al cancelar una solicitud de UAC.

8.  [GitHub: PR #16908, protección del directorio del instalador](https://github.com/rustdesk/rustdesk/pull/16908): directorios de staging propios con handles abiertos.

9.  [GitHub: PR #16871, staging del instalador con Junction](https://github.com/rustdesk/rustdesk/pull/16871): uso de ProgramData como alternativa cuando Windows Temp está redirigido.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): no hay avisos publicados (a 11 de noviembre de 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): última versión del servidor 1.1.16, del 20 de julio de 2026.

12.  [RustDesk 1.5.1: actualizaciones firmadas, Trusted Devices V2 y refuerzo de la transferencia de archivos](/blog/rustdesk-1-5-1): estado del lanzamiento anterior.
