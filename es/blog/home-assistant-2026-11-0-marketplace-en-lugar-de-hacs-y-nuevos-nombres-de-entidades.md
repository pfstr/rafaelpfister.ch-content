---
title: "Home Assistant 2026.11.0: Marketplace en lugar de HACS y nuevos nombres de entidad"
navTitle: "Home Assistant 2026.11.0"
description: "Home Assistant 2026.11.0 incorpora HACS como Marketplace integrado, vuelve a componer los nombres de entidad a partir del dispositivo y la entidad e introduce numerosos cambios incompatibles con versiones anteriores. Antes de actualizar, revise los paneles, las plantillas y la detección de presencia mediante la FRITZ!Box."
date: "2026-11-05"
kategorie: "Home Assistant e IoT"
timeToRead: "6 min de lectura"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-0-marketplace-en-lugar-de-hacs-y-nuevos-nombres-de-entidades"
translationId: article-6fe587829541b0ff
translationOf: home-assistant-2026-11-0
translationSourceHash: d07c8ff4aef287cb9685483d8e49b9d03dc0e61cb6ccbf0ef655e3243ef8284a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:20:10.582Z
translationReview: automatic
url: https://rafaelpfister.ch/es/blog/home-assistant-2026-11-0-marketplace-en-lugar-de-hacs-y-nuevos-nombres-de-entidades
---

# Home Assistant 2026.11.0: Marketplace en lugar de HACS y nuevos nombres de entidad

Home Assistant 2026.11.0 se publicó el 4 de noviembre de 2026 y sucede a 2026.10.4. La versión integra el anterior Home Assistant Community Store (HACS) como Marketplace directamente en Home Assistant, modifica la formación de los nombres de entidad e incluye una larga lista de cambios incompatibles con versiones anteriores, entre ellos cambios en los rastreadores de dispositivos de FRITZ!Box Tools y en el inicio de sesión mediante direcciones no locales. Según la publicación del blog de la versión, se añaden 38 integraciones nuevas. Las notas de la versión no mencionan ninguna corrección de seguridad con CVE. La versión está dirigida a todos los operadores de Home Assistant, especialmente a instalaciones con integraciones personalizadas de HACS, como las utilizadas en los artículos sobre [Midea PortaSplit](/blog/midea-portasplit-home-assistant) y [digitalSTROM](/blog/digitalstrom-home-assistant).

## Las versiones de un vistazo

| Versión | Fecha | Tipo | Puntos clave |
|---|---|---|---|
| 2026.11.0 | 04.11.2026 | Lanzamiento mensual | HACS se convierte en Marketplace, nuevos nombres de entidad, rastreadores de dispositivos de escáneres de red siempre con dispositivo, comprobación de autenticación con direcciones no locales, ya no hay carpeta `deps`, 38 integraciones nuevas |

## Marketplace: HACS pasa a formar parte de Home Assistant

Con 2026.11, HACS pasa a formar parte de Home Assistant según la publicación del blog de la versión y ahora se llama Marketplace. Los administradores lo encuentran en Ajustes > Marketplace e instalan allí integraciones, tarjetas de panel, temas y plantillas; no se necesita una cuenta de GitHub. Tras instalar una integración, ya no es necesario reiniciar, pero las actualizaciones siguen requiriendo un reinicio.

Home Assistant migra las instalaciones de HACS existentes durante el primer inicio después de la actualización. Los proyectos instalados permanecen instalados y siguen recibiendo actualizaciones; se conservan los repositorios personalizados y las entidades de actualización. Según el fabricante, no es necesaria ninguna intervención. El instalador de HACS finaliza con Home Assistant 2026.11, ya no es posible instalar HACS por separado en esta versión y el HACS anterior no recibirá nuevas versiones. En adelante, informe de los errores en el rastreador de incidencias de Home Assistant.

Al acceder por primera vez, Marketplace muestra un aviso de que los proyectos de la comunidad no son probados, revisados ni compatibles por el proyecto Home Assistant. Debe confirmar este aviso antes de instalar o actualizar. Los proyectos fuera del catálogo se pueden añadir mediante «Add from link»; para ello se requiere una conexión de GitHub mediante inicio de sesión por dispositivo, que solo lee información pública.

Para Midea PortaSplit, esto afecta a la integración personalizada `Midea AC LAN` y a la tarjeta `apexcharts-card`, siempre que ambas se hayan instalado mediante HACS. Según la información sobre la migración, permanecen instaladas y siguen recibiendo actualizaciones. El riesgo de cadena de suministro de las integraciones personalizadas, que describe el artículo sobre [la protección de PortaSplit](/blog/midea-portasplit-home-assistant-absichern), se mantiene con Marketplace, como muestra el aviso de riesgos del fabricante. Después de actualizar, compruebe en Ajustes > Marketplace que estén presentes todos los proyectos y repositorios personalizados instalados anteriormente mediante HACS.

## Nuevos nombres de entidad

A partir de 2026.11, los nombres de entidad se componen del nombre de la entidad y de su contexto, por regla general el nombre del dispositivo. Los nombres asignados manualmente se migran conforme a las mismas reglas y el nombre antiguo se conserva como alias. Las tarjetas, insignias y filas sin nombre propio muestran ahora el nombre del dispositivo seguido del nombre de entidad, en lugar del Friendly Name. Según las notas de la versión, los ID de entidad, las automatizaciones y los scripts no se ven afectados.

Para las plantillas, el fabricante recomienda las funciones `entity_name()`, `device_name()` y `area_name()`; el atributo `friendly_name` se marcará posteriormente como obsoleto. Tras la actualización, revise sus paneles para detectar etiquetas modificadas y adapte las plantillas que evalúan `friendly_name`.

## FRITZ!Box Tools y rastreadores de dispositivos

Los rastreadores de escáneres de red —se mencionan expresamente, entre otros, FRITZ!Box Tools, UniFi Network, NETGEAR y Nmap Tracker— ahora siempre tienen un dispositivo. Las entidades de rastreadores renombradas reciben el nombre del dispositivo al inicio de su nombre. Los nuevos rastreadores de estas integraciones siempre se crean desactivados; anteriormente estaban activos si otra integración ya conocía la dirección MAC del dispositivo. Los rastreadores existentes conservan su estado, activado o desactivado.

Para las automatizaciones de presencia mediante la FRITZ!Box, como se describe en el [artículo de digitalSTROM](/blog/digitalstrom-home-assistant) para la salida automática, esto significa que los rastreadores existentes siguen funcionando. Sin embargo, primero debe activar el rastreador de un smartphone añadido recientemente antes de que proporcione un estado en las automatizaciones.

El registro de cambios también enumera varias correcciones para FRITZ!Box Tools, entre ellas la creación de los interruptores WLAN, el filtrado de hosts de FRITZ!Box sin dirección IP de los rastreadores de dispositivos, un bucle de recarga en dispositivos sin datos de tráfico y un mensaje de error más comprensible cuando el inicio de sesión no es válido en el diálogo de configuración. La integración FRITZ!Box Call Monitor informa ahora de un error de configuración cuando faltan permisos.

## Midea y digitalSTROM

Las mejoras de Midea en la publicación del blog de la versión afectan a la integración oficial `Midea`, que forma parte de Core desde Home Assistant 2026.8. La integración personalizada `Midea AC LAN` (dominio `midea_ac_lan`) es independiente de ella. Son nuevos los controles y un sensor de progreso para lavadoras y secadoras, sensores de puerta para frigoríficos, entidades para calentadores de agua, un interruptor de encendido/apagado para purificadores de aire y un interruptor para el tono de señal en deshumidificadores. Para los aparatos de aire acondicionado, el registro de cambios menciona un botón `reset_filter`, que permite marcar el filtro como limpiado. La integración ha alcanzado el nivel de calidad Platinum. Según la página de la integración, el control y las consultas de estado funcionan localmente; la nube solo es necesaria para el token y la clave de dispositivos V3.

El registro de cambios de 2026.11.0 no contiene ninguna entrada sobre digitalSTROM. La integración descrita en el [artículo de digitalSTROM](/blog/digitalstrom-home-assistant) es una integración personalizada; si está integrada mediante HACS como repositorio personalizado, se aplica la adopción en Marketplace descrita anteriormente.

## Más cambios incompatibles con versiones anteriores

La lista completa está disponible en la publicación del blog de la versión. Para el funcionamiento, son especialmente relevantes estos puntos:

- **Autenticación:** Al acceder mediante una dirección IP no local, el esquema, el host y el puerto del navegador deben coincidir con la dirección que ve Home Assistant; de lo contrario, el inicio de sesión falla con «Invalid client id». La comprobación anterior aceptaba estas direcciones debido a un error en cuanto contenían un puerto. En este caso, introduzca su proxy inverso entre los Trusted Proxies de la integración HTTP o utilice un nombre de dominio.
- **Dependencias de Python:** Home Assistant ya no instala paquetes en la carpeta `deps` del directorio de configuración. Solo se ven afectadas las instalaciones Core fuera de un entorno virtual; no las instalaciones OS, Supervised ni de contenedor. Después de actualizar, se puede eliminar la carpeta `deps`.
- **SMTP:** Un adjunto que no se puede leer ahora provoca un error; anteriormente, el mensaje se enviaba sin el adjunto.
- **Telegram:** La antigua plataforma `notify` se elimina. Utilice las entidades Notify del bot de Telegram y la acción `notify.send_message`.
- **Z-Wave:** Se requieren zwave-js-server 3.11.0 o posterior (esquema 51), la aplicación Z-Wave JS a partir de 1.9.0 o Z-Wave JS UI a partir de v11.24.2.
- **Uptime Kuma:** Las versiones anteriores a 2.0.0 dejan de ser compatibles.
- **Philips Hue:** El efecto de luz `"None"` se elimina; en su lugar se aplica `"off"`.
- **Matter y Electra Smart:** `climate.turn_on` reanuda el último modo activo. Para un modo concreto, utilice `climate.set_hvac_mode`.
- **Intervalo de sondeo:** En Hayward Omnilogic, Hive, Keenetic NDMS2, Kraken, Plaato y Risco se ignora un intervalo propio y se utiliza el predeterminado. Control4 consulta siempre cada 5 segundos; para otro intervalo, desactive el sondeo y llame a `homeassistant.update_entity` desde una automatización.

La integración Flipr se ha eliminado porque la empresa responsable fue liquidada.

## Nuevas funciones

Además de Marketplace, la publicación del blog de la versión menciona, entre otras cosas, la exclusión de entidades, dispositivos, áreas, plantas o etiquetas individuales de un destino, copiar y pegar secciones de paneles, una tarjeta de fecha y una tarjeta de alertas con editor visual. El panel de energía puede derivar un sensor de energía a partir de un sensor de potencia. Para la resolución de problemas, hay un filtro «Triggered by» en la actividad, registros en directo por integración y la eliminación de estadísticas en un periodo determinado. Las copias de seguridad y los medios pueden almacenarse en unidades locales. Se incorporan compatibilidad con cámaras Matter 1.5 con WebRTC, así como con LoRaWAN (ChirpStack, The Things Network, SenseCAP) y Zigbee Green Power.

En la tarjeta de alertas, la opción `color` pasa a llamarse `alert_color`; solo debe adaptar los paneles que haya creado usted mismo en YAML. La nueva integración Debug console ejecuta código Python dentro de Home Assistant, tiene acceso completo y, por ello, debe activarse en `configuration.yaml`; solo pueden utilizarla los administradores.

## Procedimiento recomendado

La versión objetivo es 2026.11.0. Antes de actualizar, lea los cambios incompatibles con versiones anteriores en la publicación del blog de la versión para las integraciones que utiliza. Tras la actualización, compruebe en Marketplace si se han adoptado todos los proyectos de HACS anteriores, revise los paneles y las plantillas por los nuevos nombres de entidad y active, si es necesario, los rastreadores de dispositivos recién creados. Si accede mediante un proxy inverso, pruebe el inicio de sesión. Los avisos de seguridad en el repositorio de GitHub de Home Assistant Core no contienen, a 5 de noviembre de 2026, ninguna entrada asignada a 2026.11.0; la publicación del blog de la versión no incluye información sobre problemas conocidos.

## Fuentes

1.  [Home Assistant: 2026.11: A lot in store!](https://www.home-assistant.io/blog/2026/11/04/release-202611/): Publicación del blog de la versión con Marketplace, nombres de entidad, nuevas integraciones y cambios incompatibles con versiones anteriores.

2.  [Home Assistant: Full changelog for Home Assistant 2026.11](https://www.home-assistant.io/changelogs/core-2026.11): Registro de cambios completo, incluidas las entradas sobre FRITZ!Box Tools, FRITZ!Box Call Monitor y Midea.

3.  [GitHub: home-assistant/core Release 2026.11.0](https://github.com/home-assistant/core/releases/tag/2026.11.0): Etiqueta de la versión con publicación el 4 de noviembre de 2026.

4.  [Home Assistant: Midea](https://www.home-assistant.io/integrations/midea/): Documentación de la integración oficial de Midea, introducida en 2026.8, con control local.

5.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Avisos de seguridad publicados, a 5 de noviembre de 2026 sin entrada para 2026.11.0.

6.  [Midea PortaSplit in Home Assistant: Einrichtung und Dashboard](/blog/midea-portasplit-home-assistant): Instalación de Midea AC LAN y apexcharts-card mediante HACS.

7.  [Midea PortaSplit in Home Assistant absichern](/blog/midea-portasplit-home-assistant-absichern): Riesgo de cadena de suministro de las integraciones personalizadas.

8.  [digitalSTROM mit Home Assistant verbinden](/blog/digitalstrom-home-assistant): Integración local de digitalSTROM y presencia mediante la FRITZ!Box.
