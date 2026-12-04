---
title: "Home Assistant 2026.11.1 a 2026.12.0: Home Assistant Link, nuevo control de cubiertas y correcciones de FRITZ!Box"
navTitle: "Home Assistant 2026.12.0"
description: "Home Assistant 2026.12.0 cambia el nombre de Home Assistant Cloud a Home Assistant Link, incorpora un nuevo diálogo de cubiertas, activadores de botones ampliados y numerosos cambios incompatibles con versiones anteriores. Las versiones de parche 2026.11.1 a 2026.11.3 incluyen correcciones para FRITZ!Box Tools, Midea y el Marketplace. Revise antes de actualizar los cambios relativos a cubiertas, Z-Wave, Matter y los botones de FRITZ!Box."
date: "2026-12-02"
kategorie: "Home Assistant e IoT"
timeToRead: "7 min de lectura"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-1-a-2026-12-0-home-assistant-link-nuevo-control-de-cubiertas-y"
translationId: article-8132b25b4b6da3f7
translationOf: home-assistant-2026-12-0
url: https://rafaelpfister.ch/es/blog/home-assistant-2026-11-1-a-2026-12-0-home-assistant-link-nuevo-control-de-cubiertas-y
translationSourceHash: 575a14efe083d7d4bcf87c38145f13d5e6da5105d274d9b7bd959ef6082157a9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:20:10.929Z
translationReview: automatic
---

# Home Assistant 2026.11.1 a 2026.12.0: Home Assistant Link, nuevo control de cubiertas y correcciones de FRITZ!Box

Desde Home Assistant 2026.11.0 se han publicado las versiones de parche 2026.11.1 (9 de noviembre de 2026), 2026.11.2 (16 de noviembre de 2026) y 2026.11.3 (23 de noviembre de 2026), así como la versión mensual 2026.12.0 el 2 de diciembre de 2026. Las versiones de parche contienen correcciones para integraciones, entre ellas FRITZ!Box Tools, Midea y el Marketplace introducido con 2026.11, así como varios cambios que evitan que las credenciales aparezcan en registros y datos de diagnóstico. 2026.12.0 cambia el nombre de Home Assistant Cloud a Home Assistant Link, introduce un nuevo diálogo para cubiertas, activadores de botones adicionales y 15 integraciones nuevas, y elimina las integraciones Crownstone y Fitbit. Las notas de la versión no mencionan una corrección de seguridad con CVE. La actualización está dirigida a todos los operadores de Home Assistant; quienes utilicen cubiertas, Z-Wave, Matter, ZHA o los botones de FRITZ!Box Tools en automatizaciones deberían leer previamente los cambios incompatibles con versiones anteriores. El estado anterior se describe en el artículo sobre [Home Assistant 2026.11.0](/blog/home-assistant-2026-11-0).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| 2026.11.1 | 09.11.2026 | Versión de parche | Midea cierra las conexiones de los dispositivos al detenerse, correcciones del Marketplace, ID de webhook aleatorio para eventos ONVIF, validación de la codificación de la carga útil MQTT |
| 2026.11.2 | 16.11.2026 | Versión de parche | Detección de la versión de FRITZ!OS y diagnóstico de FRITZ!Repeater antiguos, midea-local 15.2.0, aioftp 0.28.3 (seguridad), contraseñas y valores de configuración ya no aparecen en registros ni datos de diagnóstico |
| 2026.11.3 | 23.11.2026 | Versión de parche | Cinco correcciones de FRITZ!Box Tools, Midea elimina entidades de aire acondicionado no compatibles, correcciones del Marketplace, los valores de cabecera de RESTful Command ya no aparecen en el registro |
| 2026.12.0 | 02.12.2026 | Versión mensual | Home Assistant Link, nuevo diálogo de cubiertas, activadores de botones para pulsaciones múltiples y mantener pulsado, panel de energía con flujos de batería, 15 integraciones nuevas, Crownstone y Fitbit eliminados |

## Versiones de parche 2026.11.1 a 2026.11.3

Las tres versiones de parche no contienen funciones nuevas, sino correcciones y actualizaciones de dependencias para integraciones individuales. Para el funcionamiento, resultan especialmente relevantes los cambios que afectan a datos sensibles:

- **2026.11.1:** ONVIF utiliza un ID de webhook aleatorio para los eventos, MQTT valida la codificación de la carga útil y gestiona una codificación desconocida durante la recepción.
- **2026.11.2:** La contraseña de Solar-Log y los identificadores de cuenta de Alexa Devices se ocultan en los datos de diagnóstico, `empty_config_schema` ya no registra valores de configuración, y la dependencia aioftp de la integración Yi se actualiza a 0.28.3 con la indicación «(seguridad)». `input_text.set_value` rechaza valores que no coinciden con el patrón definido.
- **2026.11.3:** RESTful Command ya no escribe valores de cabecera en el registro, go2rtc no vuelve a añadir flujos con credenciales en la URL y las credenciales de Switcher se ocultan en los datos de diagnóstico. Para el inicio de sesión, Home Assistant acepta cabeceras de respuesta grandes al recuperar el IndieAuth-`client_id`.

Las notas de la versión no mencionan un número de CVE ni de aviso para ninguno de estos puntos. Si ha compartido datos de diagnóstico o registros de versiones anteriores, compruebe si contenían contraseñas o cabeceras de API.

El Marketplace recibió correcciones en 2026.11.1 y 2026.11.3: los errores de conexión por límite de tasa se registran sin traceback, el README se vuelve a cargar después de una instalación o desinstalación, el contenido resuelto se conserva si la instalación desde el catálogo toma otra vía y el archivo gzip de una tarjeta del panel recibe los mismos permisos de archivo que la propia tarjeta.

## FRITZ!Box Tools

2026.11.2 corrige la detección de la versión de FRITZ!OS y el diagnóstico de FRITZ!Repeater antiguos. 2026.11.3 contiene otras cinco correcciones: la disponibilidad de los interruptores de perfil se muestra correctamente, la integración llama con menos frecuencia a la API de FRITZ!Box, se añade la opción SSL ausente en entradas de configuración antiguas, ya no se produce un ID único duplicado durante la migración de interruptores y el diálogo para volver a iniciar sesión remite a la documentación sobre las credenciales.

Según el registro de cambios, 2026.12.0 elimina de FRITZ!Box Tools los botones marcados como obsoletos para Cleanup y actualización de firmware. Según la documentación de la integración, una entidad de actualización muestra el estado del firmware. Antes de actualizar, compruebe si las automatizaciones, los scripts o los paneles utilizan uno de estos dos botones. Además, el registro de cambios menciona sensores de enlace para dispositivos conectados, notas de la versión en la entidad de actualización, una corrección para limpiar dispositivos obsoletos, la conservación de sensores registrados durante el reinicio de FRITZ!Box y una solución alternativa para consultas fallidas de la WLAN de invitados. FRITZ!Box Call Monitor recibe un flujo de reconfiguración que permite modificar la configuración posteriormente.

Para la detección de presencia mediante FRITZ!Box, tal como se describe en el [artículo de digitalSTROM](/blog/digitalstrom-home-assistant), las notas de la versión no mencionan ningún otro cambio de comportamiento en los rastreadores de dispositivos. Sigue siendo válido lo indicado en el artículo anterior sobre los rastreadores recién creados: se crean desactivados y deben activarse antes de utilizarlos.

## Midea y digitalSTROM

La integración oficial `Midea` cierra las conexiones de los dispositivos cuando Home Assistant se detiene a partir de 2026.11.1, y omite una recuperación duplicada de dispositivos tras comprobar la clave. 2026.11.2 actualiza la biblioteca midea-local a 15.2.0 y añade traducciones para los modos de los humidificadores. 2026.11.3 actualiza midea-local a 15.2.1 y elimina de los equipos de aire acondicionado las entidades de funciones que el dispositivo no admite. Tras la actualización, compruebe si los paneles o automatizaciones hacen referencia a una entidad de este tipo, ahora eliminada. En 2026.12.0 se añaden entidades para microondas y un interruptor de aniones para deshumidificadores de tipo A1.

La Custom Integration `Midea AC LAN`, utilizada en los artículos sobre [Midea PortaSplit](/blog/midea-portasplit-home-assistant), es independiente de estos cambios. Para ella son relevantes las correcciones del Marketplace, siempre que esté instalada a través del Marketplace; para ello, 2026.12.0 lee, entre otras cosas, valores antiguos de `hacs.json` y trata la ausencia de una versión de HACS como no establecida.

Ni las versiones de parche ni el registro de cambios de 2026.12.0 contienen una entrada sobre digitalSTROM.

## Home Assistant Link y nuevas funciones en 2026.12.0

Home Assistant Cloud pasa a llamarse Home Assistant Link a partir de 2026.12. Según la entrada del blog de la versión, el servicio es el mismo y no hay que hacer nada; la integración sigue utilizando el dominio `cloud`, y la configuración YAML, las automatizaciones y los scripts siguen funcionando. Las copias de seguridad en la nube pasan a llamarse copias de seguridad fuera del sitio. El registro de cambios también menciona para la conexión remota mediante Link la opción de exigir certificados de cliente, y Home Assistant registra ahora cuándo se utilizó por última vez un Long-lived Access Token.

El nuevo diálogo de cubiertas muestra una representación de la cubierta con la que se puede establecer la posición; las cubiertas con inclinación reciben un conmutador entre posición e inclinación, así como posiciones favoritas. El activador «Button pressed» cubre ahora mandos físicos e interruptores de pared con pulsaciones dobles, triples y cuádruples; son nuevos los activadores «Button held» y «Button hold ended», así como la condición «Button is being held». Según la entrada del blog de la versión, ZHA e ISY/IoX los admiten por completo.

En el panel de energía, las baterías pueden informar por separado de los flujos de red, solar, doméstico e inyección, la capacidad de batería puede tomarse de un sensor y el gráfico de electricidad muestra los costes netos. Para la resolución de problemas hay un diálogo con detalles sobre el inicio, un elemento de menú Health por integración y, en la página de almacenamiento para todos los tipos de instalación, una tarjeta para la base de datos. El servidor MCP de Home Assistant ofrece un conjunto de herramientas «Home Assistant» disponible únicamente para administradores y que puede limitarse al acceso de lectura. La próxima generación del control por voz está disponible como vista previa en Labs.

## Cambios incompatibles con versiones anteriores en 2026.12.0

La lista completa con 38 entradas se encuentra en la entrada del blog de la versión. Para el funcionamiento, son especialmente relevantes estos puntos:

- **Cubiertas con inclinación:** En BleBox, Lutron Caséta y Qbus, el conmutador de inclinación abre lamas que están cerradas al 100. Para cerrar al 0, utilice la acción Close tilt. En Overkiz, abrir la inclinación de una pérgola bioclimática de Somfy establece el valor en 60; para la posición anterior, establezca la posición de inclinación en 100. Las persianas Somfy RTS que solo admiten inclinación pierden Open, Close y Stop.
- **Z-Wave:** Las Device Classes de las persianas cambian y los activadores de ventana dejan de detectarlas. Utilice activadores de cubiertas. Se requieren zwave-js-server 3.12.0 o posterior, la Z-Wave JS App desde 1.11.0 o Z-Wave JS UI desde v11.26.2.
- **Matter, ZHA y HomeKit Device:** Los dispositivos con varias salidas reciben un Child Device por salida y los nombres mostrados cambian. En Matter también cambian las Device Classes de las cubiertas. Compruebe agrupaciones, plantillas y automatizaciones.
- **UniFi Network:** Las entidades de puerto y toma de corriente se asignan a Child Devices, lo que afecta a `device_entities()` y `device_id()` en las plantillas. Los ID de entidad se conservan.
- **Supervisor:** El comando Websocket `supervisor/api` requiere permisos de administrador. Las solicitudes Ingress contienen la cabecera `X-Forwarded-Prefix`; `X-Ingress-Path` está obsoleta y se eliminará en 2027.12. Las aplicaciones solo deberían evaluar una de las dos cabeceras; de lo contrario, la ruta se aplica dos veces.
- **Recorder y SQL:** Los nombres de bases de datos en URL se descodifican como URL. Un `%` literal se escribe como `%25`.
- **SmartThings:** Las nuevas configuraciones ya no pueden utilizar el inicio de sesión mediante Home Assistant Cloud y requieren un Personal Access Token con el plan de API activado.
- **System Bridge:** Las acciones para Power, Open, Keypress y Text requieren permisos de administrador; los errores hacen que la acción falle.
- **AprilAire:** Las direcciones MAC se migran en el primer inicio. La migración no se puede revertir; tras una degradación de versión, la configuración falla con «Invalid MAC address».
- **Fitbit y Crownstone:** Ambas integraciones se eliminan. Los usuarios de Fitbit configuran Google Health y después eliminan las entradas de Fitbit; no hay migración automática.
- **Custom Integrations:** Los Data Entry Flows con cadenas simples como tipo de paso provocan un `TypeError`. Las integraciones afectadas deben utilizar `FlowResultType` o los auxiliares de flujo.

## Problemas conocidos

El artículo anterior no enumeraba problemas conocidos pendientes. Las notas de la versión de 2026.11.1 a 2026.12.0 tampoco mencionan problemas conocidos. Los avisos de seguridad en el repositorio de GitHub de Home Assistant Core no contienen, a 2 de diciembre de 2026, ninguna entrada publicada en noviembre o diciembre de 2026.

## Procedimiento recomendado

Actualice a 2026.12.0. Antes de la actualización, lea los cambios incompatibles con versiones anteriores de la entrada del blog de la versión para las integraciones que utiliza, especialmente los relativos a cubiertas, Z-Wave, Matter, ZHA y UniFi. Cree antes una copia de seguridad, ya que migraciones como la de AprilAire no se pueden revertir. En Z-Wave, actualice primero zwave-js-server o la Z-Wave JS App. Sustituya en automatizaciones y paneles los botones eliminados para Cleanup y actualización de firmware de FRITZ!Box Tools, y compruebe tras la actualización los equipos de aire acondicionado Midea en busca de entidades eliminadas, así como en el Marketplace si se han cargado todas las Custom Integrations. Quienes deseen permanecer en 2026.11.x deberían instalar al menos 2026.11.3, que contiene las correcciones para FRITZ!Box Tools, Midea y el Marketplace.

## Fuentes

1.  [Home Assistant: 2026.12: Under cover](https://www.home-assistant.io/blog/2026/12/02/release-202612/): Entrada del blog de la versión con Home Assistant Link, diálogo de cubiertas, activadores de botones, panel de energía, integraciones eliminadas y cambios incompatibles con versiones anteriores.

2.  [Home Assistant: Full changelog for Home Assistant 2026.12](https://www.home-assistant.io/changelogs/core-2026.12): Registro de cambios completo, incluidas las entradas sobre FRITZ!Box Tools, FRITZ!Box Call Monitor, Midea, Marketplace y HTTP.

3.  [GitHub: home-assistant/core Releases](https://github.com/home-assistant/core/releases): Versión 2026.12.0 del 2 de diciembre de 2026 y 2026.11.3 del 23 de noviembre de 2026 con la lista completa de cambios.

4.  [GitHub: home-assistant/core Release 2026.11.1](https://github.com/home-assistant/core/releases/tag/2026.11.1): Versión de parche del 9 de noviembre de 2026 con correcciones de Midea, Marketplace, ONVIF y MQTT.

5.  [GitHub: home-assistant/core Release 2026.11.2](https://github.com/home-assistant/core/releases/tag/2026.11.2): Versión de parche del 16 de noviembre de 2026 con actualizaciones de FRITZ!Box, Midea y aioftp, así como credenciales ocultas en los datos de diagnóstico.

6.  [Home Assistant: AVM FRITZ!Box Tools](https://www.home-assistant.io/integrations/fritz/): Documentación de la integración con entidades de botones y actualización.

7.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Avisos de seguridad publicados, a fecha de 2 de diciembre de 2026 sin entradas de noviembre ni diciembre de 2026.

8.  [Home Assistant 2026.11.0: Marketplace en lugar de HACS y nuevos nombres de entidades](/blog/home-assistant-2026-11-0): Estado anterior con Marketplace y cambios en los rastreadores de dispositivos de FRITZ!Box.

9.  [Midea PortaSplit en Home Assistant: configuración y panel](/blog/midea-portasplit-home-assistant): Instalación de la Custom Integration Midea AC LAN.

10.  [Conectar digitalSTROM con Home Assistant](/blog/digitalstrom-home-assistant): Integración local de digitalSTROM y presencia mediante FRITZ!Box.
