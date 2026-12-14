---
title: "Paperless-ngx 3.5.1 y 3.6.0: plantillas OCR, cookies Secure y actualización del índice de búsqueda"
navTitle: "Paperless-ngx 3.6.0"
description: "Paperless-ngx 3.6.0 incorpora plantillas OCR y la opción PAPERLESS_COOKIE_SECURE, reconstruye el índice de búsqueda con tantivy 0.27 y corrige errores relacionados con bloqueos, cargas y llamadas a la API. Actualice a la versión 3.6.0, revise la opción de cookies si el acceso es exclusivamente por HTTPS y planifique la reindexación necesaria."
date: "2026-12-11"
kategorie: "Paperless-ngx"
timeToRead: "6 min de lectura"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-5-1-y-3-6-0-plantillas-ocr-cookies-secure-y-actualizacion-del-indice-de-busqueda"
translationId: article-5e7eaf764beff600
translationOf: paperless-ngx-3-6-0
url: https://rafaelpfister.ch/es/blog/paperless-ngx-3-5-1-y-3-6-0-plantillas-ocr-cookies-secure-y-actualizacion-del-indice-de-busqueda
translationSourceHash: b699c993611ae85066c1e2627f38aa26c8a9f29863f4c31028e69eb04092d88e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-12T03:19:49.224Z
translationReview: automatic
---

# Paperless-ngx 3.5.1 y 3.6.0: plantillas OCR, cookies Secure y actualización del índice de búsqueda

Paperless-ngx 3.5.1 se publicó el 18 de noviembre de 2026 y la versión 3.6.0 el 11 de diciembre de 2026. La versión de parche corrige errores en el chat de IA, en tareas sin registro de auditoría y en la edición masiva. La versión 3.6.0 añade plantillas OCR, puede marcar las cookies de sesión, CSRF e idioma como Secure e incluye una reindexación forzada tras la actualización de tantivy. Además, la versión corrige, entre otras cosas, interbloqueos durante la edición y el procesamiento simultáneos de documentos. Las actualizaciones están dirigidas a operadores de Paperless-ngx 3.x. El estado anterior se describe en el artículo [Paperless-ngx 3.4.1, 3.4.2 y 3.5.0: ALLOWED_HOSTS más estrictos, OIDC-2FA corregido y operaciones masivas asíncronas](/blog/paperless-ngx-3-5-0).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| 3.5.1 | 18.11.2026 | Versión de corrección | Ajuste del streaming del chat, corrección para tareas sin registro de auditoría, se mantiene la selección tras poner en cola una edición masiva |
| 3.6.0 | 11.12.2026 | Versión de funcionalidades | Plantillas OCR, `PAPERLESS_COOKIE_SECURE`, tantivy 0.27 con reindexación, correcciones para bloqueos, cargas, caché de Redis y API |

## 3.5.1: chat y edición masiva

La versión 3.5.1 ajusta la temporización del streaming del chat y corrige el streaming de respuestas del chat de IA bajo ASGI. Otra corrección evita que las tareas utilicen `set_actor` cuando el registro de auditoría está desactivado. Tras poner en cola una operación masiva, se mantiene la selección en la edición masiva. Las notas de la versión no mencionan ningún aviso de seguridad ni problemas conocidos.

## 3.6.0: plantillas OCR para documentos similares

Las plantillas OCR leen texto de áreas definidas de un documento y escriben el resultado en un campo personalizado, el título, el número de serie de archivo o la fecha de creación. Cada plantilla cuenta con un mecanismo de coincidencia que decide, basándose en el contenido del documento, si se aplica automáticamente. Para un uso exclusivamente manual, se ha previsto `None` como coincidencia.

Las áreas se refieren a la página del documento de ejemplo. Por ello, las plantillas son especialmente adecuadas para documentos con un diseño idéntico. Si coinciden varias plantillas, la primera en orden alfabético rellena un valor; las posteriores no lo sobrescriben. La OCR de áreas iniciada manualmente o de forma masiva sobrescribe los campos que rellena. Si un área no devuelve ningún valor, el campo permanece sin cambios. Para administrarlas se requieren permisos para plantillas OCR; para ejecutarlas, un usuario necesita permiso para modificar los documentos correspondientes y ver la plantilla.

## 3.6.0: cookies Secure y configuración de proxy

Con `PAPERLESS_COOKIE_SECURE=<bool>` se pueden dotar conjuntamente de atributo Secure las cookies de sesión, CSRF e idioma. Los navegadores solo envían estas cookies a través de HTTPS. Paperless-ngx recomienda esta configuración si el acceso se realiza exclusivamente por HTTPS, por ejemplo, detrás de un proxy inverso con terminación TLS. No active la opción mientras Paperless-ngx también deba ser accesible por HTTP, ya que los navegadores no enviarán allí las cookies marcadas de este modo.

La documentación de configuración también precisa `PAPERLESS_ALLAUTH_TRUSTED_PROXY_COUNT`: el valor indica el número de saltos de proxy de confianza en cada cabecera `X-Forwarded-For`, no el número de direcciones IP. Una cabecera `X-Forwarded-For` solo debe tenerse en cuenta si los clientes no confiables no pueden acceder directamente a Paperless-ngx. El valor también influye en qué dirección utiliza Django REST Framework para la limitación de tokens de la API.

Con `PAPERLESS_URL` configurado, Paperless-ngx ahora acepta, además de sus nombres de host, los hosts de loopback `localhost`, `127.0.0.1` y `[::1]`. Se pueden seguir añadiendo otros hosts con `PAPERLESS_ALLOWED_HOSTS`. El valor `*` permite cualquier host.

## 3.6.0: índice de búsqueda, bloqueos y otras correcciones

Paperless-ngx actualiza tantivy a la versión 0.27 y reconstruye el índice de búsqueda. El nuevo stemmer genera raíces de palabras distintas para palabras individuales. Por ello, el proyecto incrementa la versión del esquema, de modo que será necesaria una reindexación en el próximo inicio. Tras la actualización, compruebe el estado del índice y ejecute la reindexación documentada si es necesario.

Una corrección evita interbloqueos entre bloqueos de la base de datos y el bloqueo global del sistema de archivos. Podían producirse con un número suficiente de modificaciones o ingestas simultáneas de documentos en bases de datos con bloqueos a nivel de fila. En este estado, las operaciones de guardado posteriores esperaban tras el bloqueo del sistema de archivos hasta el reinicio. El cambio desplaza los movimientos de archivos al final de la transacción de la base de datos.

Otras correcciones relevantes para la operación son:

- Las cargas se transmiten al directorio temporal en lugar de leerse completamente en memoria.
- Las entradas de caché se firman para que no se deserialicen los valores colocados en Redis.
- Las URL de API no coincidentes y los ID de documentos no numéricos devuelven respuestas JSON 404; una activación de TOTP sin secreto ni código devuelve HTTP 400.
- Se limita el límite de autocompletado para que un valor muy alto no finalice el proceso.
- La lista de contraseñas ya solo se separa en saltos de línea. Esto corrige problemas al eliminar contraseñas de PDF que contienen comas.
- La corrección para la limitación de tokens detrás de proxies de confianza complementa la configuración de proxy descrita anteriormente.

Las notas de la versión también mencionan dependencias actualizadas con avisos de seguridad abiertos. No asignan a estas actualizaciones números CVE, valores CVSS ni versiones afectadas. Por tanto, la evaluación de seguridad de estas actualizaciones individuales de dependencias sigue pendiente a fecha de 11 de diciembre de 2026.

## Problemas conocidos

- **2FA local con OIDC a pesar de AMR `mfa` (3.4.0 a 3.4.2):** El error documentado en el artículo anterior está corregido desde la versión 3.5.0.
- **Problemas conocidos:** Las notas de las versiones 3.5.1 y 3.6.0 no mencionan problemas conocidos (a fecha de 11 de diciembre de 2026).
- **GHSA-c8f3-pqr2-rr24:** El aviso afecta a las versiones 3.0 a 3.3.2 y está corregido a partir de la versión 3.3.2. No tiene entrada CVE y cuenta con un valor CVSS de 4.3 (Moderado). La versión 3.6.0 no está afectada.

## Procedimiento recomendado

Actualice a la versión 3.6.0. Antes de hacerlo, cree una copia de seguridad con Document Exporter; los tokens de API no se incluyen y deben crearse de nuevo después de una importación. En una instalación de Docker, detenga el stack, descargue la imagen con `docker compose pull` y vuelva a iniciarlo. `docker compose up` ejecuta las nuevas migraciones de la base de datos. En una instalación Bare Metal, la documentación exige eliminar el árbol de fuentes existente antes de descomprimir una versión nueva, excepto los directorios persistentes y la configuración; después, actualice las dependencias de Python. Si es necesario, ejecute la reindexación con `python3 manage.py document_index reindex --if-needed` en el directorio `src`. Antes de reiniciar, compruebe si `PAPERLESS_COOKIE_SECURE` se ajusta al acceso HTTPS y si el número de saltos de proxy de confianza está configurado correctamente.

## Fuentes

1.  [GitHub: versión Paperless-ngx v3.5.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1): notas de la versión sobre el streaming del chat, el registro de auditoría y la edición masiva.

2.  [GitHub: versión Paperless-ngx v3.6.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.0): funcionalidades, correcciones de errores y actualizaciones de dependencias.

3.  [API de GitHub: versión v3.5.1](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.5.1): fecha de publicación y texto completo de la versión.

4.  [API de GitHub: versión v3.6.0](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.6.0): fecha de publicación y texto de la versión.

5.  [Paperless-ngx: documentación de configuración 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/configuration.md): `PAPERLESS_COOKIE_SECURE`, hosts permitidos y saltos de proxy.

6.  [Paperless-ngx: documentación de uso 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/usage.md): funcionamiento, coincidencia y permisos de las plantillas OCR.

7.  [GitHub: Pull Request #14989](https://github.com/paperless-ngx/paperless-ngx/pull/14989): tantivy 0.27, raíces de palabras modificadas y reindexación forzada.

8.  [GitHub: Pull Request #14765](https://github.com/paperless-ngx/paperless-ngx/pull/14765): causa y corrección de los interbloqueos durante la edición y el procesamiento simultáneos.

9.  [Paperless-ngx: documentación de administración 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/administration.md): copia de seguridad, actualización de Docker, actualización Bare Metal y reindexación.

10.  [GitHub Security Advisory GHSA-c8f3-pqr2-rr24](https://github.com/paperless-ngx/paperless-ngx/security/advisories/GHSA-c8f3-pqr2-rr24): versiones afectadas y corregidas, así como valor CVSS.
