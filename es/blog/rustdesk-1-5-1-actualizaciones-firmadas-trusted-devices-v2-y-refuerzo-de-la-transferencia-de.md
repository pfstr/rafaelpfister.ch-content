---
title: "RustDesk 1.5.1: actualizaciones firmadas, Trusted Devices V2 y refuerzo de la transferencia de archivos"
navTitle: "RustDesk 1.5.1"
description: "RustDesk 1.5.1 verifica las actualizaciones de escritorio mediante metadatos firmados, introduce Trusted Devices V2 y refuerza la transferencia de archivos, el instalador de Windows y el inicio de sesión automático. También incorpora unas 35 correcciones, principalmente para la captura DRM y Wayland. Se recomienda actualizar los clientes; el servidor no cambia."
date: "2026-11-02"
kategorie: "Mantenimiento remoto y soporte"
timeToRead: "5 min de lectura"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
slug: "rustdesk-1-5-1-actualizaciones-firmadas-trusted-devices-v2-y-refuerzo-de-la-transferencia-de"
translationId: article-c95ef39dfcc09875
translationOf: rustdesk-1-5-1
translationSourceHash: 2a40d4646da646c6bcc98a518232b166b9cb1a965d2bb3beed2dd9afc9651710
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:27:08.790Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/rustdesk-1-5-1-actualizaciones-firmadas-trusted-devices-v2-y-refuerzo-de-la-transferencia-de
---

# RustDesk 1.5.1: actualizaciones firmadas, Trusted Devices V2 y refuerzo de la transferencia de archivos

RustDesk publicó la versión 1.5.1 del cliente el 1 de noviembre de 2026, algo más de un mes después de la 1.5.0 (30 de septiembre de 2026). La versión incorpora cinco funciones nuevas, entre ellas la verificación de metadatos de actualización firmados y una nueva versión de Trusted Devices para el inicio de sesión con dos factores, tres cambios y unas 35 correcciones. Varias de ellas refuerzan procesos relevantes para la seguridad: validación de rutas de descarga, transferencia protegida al instalador en Windows, advertencia sobre servidores API sin cifrar y un inicio de sesión automático más restringido. El fabricante no menciona ninguna CVE ni ningún Security Advisory al respecto (a fecha de 2 de noviembre de 2026). La versión está dirigida a todos los que utilizan clientes RustDesk en Windows, macOS, Linux, Android o iOS, especialmente con servidor propio. La configuración y operación de un servidor RustDesk propio se describen en el artículo [RustDesk: configurar la alternativa de código abierto a TeamViewer](/blog/rustdesk-teamviewer-alternative).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| 1.5.1 | 01.11.2026 | Lanzamiento del cliente | metadatos de actualización firmados, Trusted Devices V2, atajos de teclado, validación de rutas de descarga, refuerzo del instalador en Windows, advertencia sobre servidor API HTTP, correcciones para DRM, Wayland, X11 y QSV |

El servidor de código abierto (`rustdesk-server`) no se ve afectado por esta versión. Su última versión es la 1.1.16, del 20 de julio de 2026.

## Metadatos de actualización firmados

Con la PR n.º 15914, el actualizador de escritorio en Windows y macOS obtiene su información de metadatos de lanzamiento firmados. Cada lanzamiento incluye los assets `rustdesk-update.json` (versión, URL, nombre de archivo, tamaño y SHA-256 por artefacto) y `rustdesk-update.json.sig` (firma Ed25519). El cliente verifica la firma antes de evaluar los metadatos y solo acepta URL de descarga del lanzamiento de `rustdesk/rustdesk`. Si la verificación falla, la actualización se cancela; no hay alternativa con datos sin firmar. Los instaladores descargados se mantienen en un directorio protegido hasta su inicio y se vuelven a hashear antes de ejecutarse con privilegios elevados.

Según la PR, la firma acredita autenticidad e integridad, pero no actualidad: no incluye protección contra la reinstalación de lanzamientos antiguos firmados correctamente (rollback). La variante portable en Windows sigue descomprimiendo e iniciando desde un directorio en el que el usuario puede escribir; según la PR, su refuerzo se ha trasladado a una rama independiente.

## Trusted Devices V2

La PR n.º 16548 sustituye la confianza anterior basada en el ID de hardware por tokens emitidos por el host. Para un nuevo registro siguen siendo necesarios la contraseña permanente y TOTP; posteriormente, un token de dispositivo de confianza solo evita introducir el TOTP. El host únicamente almacena el hash SHA-256 del token de forma cifrada, mientras que el controlador vincula su token a la clave pública verificada del host. En conexiones IP directas no se ofrece confianza, ya que en ellas no se verifica la identidad del host.

Para la operación, son relevantes los siguientes puntos de la PR:

- **Validez:** configurable en 1, 7, 30 o 90 días, o ilimitada; el valor predeterminado es 90 días. Las relaciones de confianza se pueden renovar, eliminar individualmente o borrar en conjunto desde los ajustes.
- **Revocación:** Cambiar la contraseña, 2FA o la configuración de Trusted Devices revoca los tokens afectados. El host mantiene un máximo de 128 entradas.
- **Versiones mixtas:** Las relaciones de confianza existentes que no hayan caducado siguen siendo válidas después de actualizar el host. Los registros nuevos requieren la versión 1.5.1 en ambos lados; en sesiones mixtas, RustDesk solicita TOTP y no ofrece «Trust this device».
- **Downgrade:** Según la PR, no es seguro, ya que las versiones anteriores no pueden leer las relaciones de confianza importadas.
- **Limitaciones conocidas:** Una revocación se guarda primero de forma local y se aplica de manera asíncrona a la configuración raíz; un reinicio antes de la sincronización puede restaurar una relación de confianza anterior. La fecha de caducidad depende del reloj del sistema del host.

Por ello, planifique la actualización de modo que los hosts y controladores pasen pronto a la versión 1.5.1, y evite volver a la 1.5.0.

## Otras correcciones relevantes para la seguridad

- **Rutas de descarga (PR n.º 16601):** Las descargas rechazan nombres de archivo y rutas inseguras que salen del directorio de destino seleccionado o pasan por enlaces simbólicos. Las listas de archivos remotos se verifican antes de la descarga; sobrescribir archivos existentes y reanudar descargas interrumpidas requieren confirmación.
- **Instalador de Windows (PR n.º 16554, n.º 16562):** Los scripts para transferir el instalador con privilegios elevados ya no se encuentran en `System32`, sino en un directorio bajo Windows Temp con una DACL restringida (Administrators y SYSTEM). El servicio se controla mediante el control de servicios nativo. Uno de los motivos fue que Bitdefender bloqueaba el script Batch temporal (Issue n.º 16557).
- **Servidor API sin cifrar (PR n.º 16616):** Los ajustes del servidor muestran una advertencia si el servidor API está vacío o utiliza una dirección HTTP remota. HTTPS y las direcciones locales no activan ninguna advertencia. La conexión no se bloquea.
- **Inicio de sesión automático (PR n.º 16520):** El inicio de sesión automático solo introduce la contraseña del sistema operativo en la pantalla de inicio de sesión o de bloqueo.
- **Privacy Mode (PR n.º 16507):** Una solicitud de Privacy Mode rechazada ya no desactiva el Privacy Mode de otra conexión.

Si opera un servidor propio con una dirección `http://` como servidor API, la nueva advertencia aparecerá para sus usuarios. Cambie el servidor API a HTTPS antes de distribuir la versión 1.5.1 para evitar consultas.

## Nuevas funciones y cambios

Además de los puntos ya mencionados, la versión 1.5.1 incorpora atajos de teclado (PR n.º 14933), un botón en la libreta de direcciones para abrir la consola web y, en Android, transferencia directa de archivos a carpetas SAF. Se modificaron la codificación del contenido de imagen estático tras el desplazamiento (representación más nítida) y los presupuestos de actualización para MediaCodec. Se eliminó el procesamiento de `ConfigUpdate`.

## Correcciones por plataforma

- **Linux, captura DRM:** tamaño correcto en pantallas rotadas, no despertar pantallas en reposo al iniciar, descarte de fotogramas duplicados y frecuencia de imagen adaptada al codificador.
- **Linux, Wayland:** captura PipeWire sin tiempos de espera, asignación correcta del flujo del portal a la salida, distribución de teclado al introducir texto y una solicitud de portal abierta ya no bloquea el servidor.
- **Linux, general:** usuario activo correcto con Flatpak, bloqueo al cerrar la ventana GTK, consulta de sudo sin el falso «Sorry, try again.» y con compatibilidad con sudo-rs, nombres de salida de xrandr, consulta de monitores RandR en X11.
- **Windows:** lectura de `host=` desde rutas de programas con caracteres no ASCII, ejecutable nombrado explícitamente para la ventana Privacy, bloqueos del codificador QSV.
- **macOS:** enlace a los ajustes de grabación de pantalla, soltar el botón del ratón.
- **Móvil:** ya no se produce Mouse-Down retardado tras soltar el botón flotante.
- **Red:** errores 407 de la API HTTP mediante proxies HTTPS, servidor de ID IPv6 sin corchetes al derivar el servidor API, un mensaje de error en lugar de dos si fallan ambos intentos de conexión WebRTC.
- **Otros:** se conservan las impresoras eliminadas, buffer de reproducción en el terminal, navegación por teclado en la lista de archivos, carga de peers sin directorio de aplicación establecido, clics en tarjetas de peers en el cliente web.

## Procedimiento recomendado

La versión objetivo para todos los clientes es la 1.5.1. Actualice hosts y controladores preferiblemente en el mismo periodo para que funcionen los nuevos registros de Trusted Devices; según la PR n.º 16548, un downgrade a la versión 1.5.0 no es seguro. Antes del despliegue, compruebe si su propio servidor API es accesible mediante HTTPS. El servidor de código abierto no requiere actualización para esta versión. Las notas de lanzamiento no incluyen información sobre Known Issues ni plazos de soporte (a fecha de 2 de noviembre de 2026).

## Fuentes

1.  [GitHub: RustDesk Release 1.5.1](https://github.com/rustdesk/rustdesk/releases/tag/1.5.1): notas de lanzamiento con fecha, funciones nuevas, cambios y correcciones.

2.  [GitHub: RustDesk Release 1.5.0](https://github.com/rustdesk/rustdesk/releases/tag/1.5.0): versión anterior del 30 de septiembre de 2026.

3.  [GitHub: PR n.º 15914, verify signed update metadata](https://github.com/rustdesk/rustdesk/pull/15914): proceso de verificación de firma, falta de protección contra rollback, variante portable.

4.  [GitHub: PR n.º 16548, Trusted Devices V2](https://github.com/rustdesk/rustdesk/pull/16548): modelo de tokens, compatibilidad con versiones anteriores, downgrade y limitaciones conocidas.

5.  [GitHub: PR n.º 16601, Download path validation](https://github.com/rustdesk/rustdesk/pull/16601): verificación de nombres de archivo, rutas y enlaces simbólicos en descargas.

6.  [GitHub: PR n.º 16554, scripts del instalador en directorios temporales protegidos](https://github.com/rustdesk/rustdesk/pull/16554): traslado desde System32, DACL y relación con Bitdefender.

7.  [GitHub: PR n.º 16616, advertencia sobre servidor API inseguro](https://github.com/rustdesk/rustdesk/pull/16616): condiciones y texto de la nueva advertencia.

8.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): no hay Advisories publicados (a fecha de 2 de noviembre de 2026).

9.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): última versión del servidor, 1.1.16, del 20 de julio de 2026.

10.  [RustDesk: configurar la alternativa de código abierto a TeamViewer](/blog/rustdesk-teamviewer-alternative): configuración del cliente y de un servidor propio.
