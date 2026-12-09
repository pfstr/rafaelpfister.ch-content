---
title: "PostHog restablece las Personal API Keys: comprobar la notificación, sustituir la clave y detectar fallos"
navTitle: "Restablecimiento de claves de PostHog"
description: "PostHog informa a los clientes de un incidente de seguridad y restablece preventivamente las Personal API Keys. Por el momento falta un comunicado público del fabricante. El artículo distingue entre la información de la notificación y lo que puede verificarse públicamente, y describe los pasos: comprobar la notificación, inventariar las claves, crearlas de nuevo con el alcance mínimo y hacer visibles los fallos silenciosos en las automatizaciones."
date: "2026-12-09"
kategorie: "Cloudflare"
timeToRead: "7 min de lectura"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
  - "mail-header-analyzer"
protokolle:
  - "mail-auth"
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-restablece-las-personal-api-keys-comprobar-la-notificacion-sustituir-la-clave-y"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/es/blog/posthog-restablece-las-personal-api-keys-comprobar-la-notificacion-sustituir-la-clave-y
translationSourceHash: 37db4b8741ad1d1e3fb57c615c1c9c481b53eb911c0b083c0e5dbf3fbef32135
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T09:43:36.972Z
translationReview: automatic
---

# PostHog restablece las Personal API Keys: comprobar la notificación, sustituir la clave y detectar fallos

Desde principios de diciembre de 2026, PostHog envía avisos de seguridad a sus clientes y restablece preventivamente las Personal API Keys. Yo también he recibido la notificación: en mi caso, un Cloudflare Worker consulta una vez al día datos de analítica web mediante la Query API, y precisamente esa clave está afectada. Hasta el 9 de diciembre de 2026 no he encontrado ningún comunicado público de PostHog sobre el incidente. Por ello, la siguiente información procede de la notificación a clientes y se identifica como tal.

## Lo más importante en resumen

| Característica | Información |
|---|---|
| Fuente | Notificación a clientes de PostHog por correo electrónico, identificador interno INC-1107; sin advisory público (a 9 de diciembre de 2026) |
| Incidente según PostHog | El 16 de noviembre de 2026, un atacante pudo leer pequeñas partes de la memoria de trabajo de servidores de PostHog a través de un error en una biblioteca de código abierto |
| Posiblemente afectado | Personal API Keys y otros datos de solicitudes procesadas en ese momento; sesiones de inicio de sesión ya caducadas |
| Corregido según PostHog | en todos los servicios afectados hasta el 6 de diciembre de 2026, 21:29 UTC |
| Indicios de exfiltración | según PostHog, ninguno, ni para claves ni para eventos u otros datos de producto |
| Consecuencia para clientes | las Personal API Keys restablecidas dejan de ser válidas; las automatizaciones que las usan fallarán hasta que se guarde una clave nueva |
| No afectado | la clave de proyecto (`phc_…`) del snippet de seguimiento; es pública y está destinada únicamente al envío de eventos |

## Lo que comunica PostHog

Según la notificación, PostHog utiliza una biblioteca de código abierto para establecer conexiones con bases de datos de clientes. Un error en esta biblioteca permitió que una base de datos controlada por el atacante leyera pequeñas partes de la memoria de trabajo de los servidores de PostHog. En esta memoria podían encontrarse Personal API Keys y otros datos de solicitudes procesadas simultáneamente. Según sus propias declaraciones, PostHog bloqueó las cuentas del atacante y restablece todas las claves utilizadas durante el período en cuestión. Debe enviarse un correo electrónico independiente por cada clave restablecida.

PostHog recomienda tres pasos: sustituir las claves restablecidas, cambiar preventivamente las contraseñas y claves de las fuentes de datos conectadas, y revisar el Activity Log de la organización en busca de cambios desconocidos.

La notificación no menciona la biblioteca, un número CVE ni la cantidad de clientes afectados. El incidente tampoco figura por ahora en la página de Security Advisories del manual de PostHog.

## Lo que puede verificarse públicamente

En el repositorio público `PostHog/posthog` se aprecian varios cambios en las fuentes del Data Warehouse alrededor del momento indicado para la corrección. Coinciden temporal y materialmente con la notificación. PostHog no establece ninguna relación; la atribución es mi valoración.

| Hora (UTC) | Cambio |
|---|---|
| 3 de diciembre de 2026 | FreeTDS publica dos advisories sobre errores de memoria al procesar respuestas del servidor, corregidos en la versión 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 de diciembre de 2026, 18:26 | PR #148798: indicador para pausar todas las sincronizaciones de un tipo de fuente |
| 7 de diciembre de 2026, 10:08 | PR #148862: la fuente MSSQL pasa a usar `python-tds` en lugar de `pymssql` y FreeTDS |
| 7 de diciembre de 2026, 15:31 | PR #149029: tratamiento más estricto de las conexiones MSSQL |
| 8 de diciembre de 2026, 22:56 | PR #149766: el secreto de una fuente debe volver a introducirse si cambia la URL o el puerto |

FreeTDS es la biblioteca C mediante la cual `pymssql` se comunica con Microsoft SQL Server. El advisory GHSA-p7hq-f8v8-57jp describe una lectura fuera de los límites del búfer que puede desencadenar un servidor manipulado. Esto corresponde al patrón descrito por PostHog. No está confirmado que se trate exactamente de este error.

## Compruebe la notificación antes de actuar

Un correo electrónico con el contenido «incidente de seguridad, renueve las API Keys» también es una plantilla habitual de phishing. Mientras el fabricante no confirme públicamente el incidente, la autenticidad solo puede verificarse en el propio correo y en la aplicación.

- **Compruebe las cabeceras:** El dominio del remitente debe ser `posthog.com` y DKIM y DMARC deben ser válidos (`dkim=pass`, `dmarc=pass` en la cabecera `Authentication-Results`).
- **No use enlaces del correo electrónico:** Abra PostHog desde su marcador (`eu.posthog.com` o `us.posthog.com`) e inicie sesión allí.
- **Consulte el estado en la aplicación:** En Settings, Personal API keys puede ver qué claves existen y cuándo se usaron por última vez. Una clave restablecida deja de ser válida allí.

Nunca introduzca una clave o contraseña en un formulario al que haya llegado mediante un enlace de correo electrónico. Una clave nueva se genera exclusivamente en la aplicación de PostHog.

## Qué claves están afectadas

PostHog tiene dos tipos de claves que se confunden con frecuencia.

| Clave | Prefijo | Finalidad | Afectada por el restablecimiento |
|---|---|---|---|
| Project API Key | `phc_` | Enviar eventos; aparece en el snippet de seguimiento y es visible en el navegador | no |
| Personal API Key | `phx_` | Acceso de lectura y escritura a la API en nombre de un usuario, limitado por scopes | sí, si se utilizó durante el período en cuestión |

El posible daño de una Personal API Key filtrada depende de sus scopes. Una clave con el único scope `query:read` permite realizar consultas sobre los datos de los proyectos autorizados, pero no modificar proyectos, usuarios ni Feature Flags. Una clave con acceso completo permite todo lo que el propio usuario puede hacer.

## Medidas

### 1. Inventariar las claves

Busque todos los lugares donde se haya almacenado una Personal API Key: secretos de Cloudflare Workers, secretos de GitHub Actions, variables de CI, archivos `.env`, scripts en servidores y herramientas de BI. En el código puede buscarse el nombre de la variable; el valor en sí solo debe estar en el almacén de secretos.

```powershell
npx wrangler secret list
```

```powershell
gh secret list --repo <owner>/<repo>
```

En mi caso era exactamente un lugar: un secreto en un Worker.

### 2. Crear una clave nueva con el scope mínimo

Cree una clave nueva en PostHog, en Settings, Personal API keys. Limítela a los scopes que realmente necesita la automatización y a los proyectos que consulta. Para una evaluación exclusivamente mediante la Query API basta con `query:read`. PostHog muestra el valor una sola vez.

Elimine después todas las claves antiguas que ya no pueda identificar.

### 3. Sustituir el secreto y probarlo

En un Cloudflare Worker, el secreto se sobrescribe sin necesidad de realizar un nuevo despliegue del código. Wrangler solicita el valor de forma interactiva, por lo que no aparece en el historial de la shell.

```powershell
npx wrangler secret put POSTHOG_PERSONAL_API_KEY
```

Una consulta mínima a la Query API muestra si la nueva clave funciona:

```powershell
$params = @{
  Method      = "Post"
  Uri         = "https://eu.posthog.com/api/projects/<Projekt-ID>/query/"
  Headers     = @{ Authorization = "Bearer $env:POSTHOG_PERSONAL_API_KEY" }
  ContentType = "application/json"
  Body        = '{"query":{"kind":"HogQLQuery","query":"select 1"}}'
}
Invoke-RestMethod @params
```

<details class="options-details">
<summary>Opciones explicadas</summary>

| Opción | Efecto |
|---|---|
| `Method` | Método HTTP; la Query API espera `POST` |
| `Uri` | Endpoint de la Query API; `eu.posthog.com` para la nube de la UE, `us.posthog.com` para la nube de EE. UU., más el ID numérico del proyecto |
| `Headers` | La Personal API Key como token Bearer; aquí se lee desde una variable de entorno para que no figure en el script |
| `ContentType` | La API espera JSON |
| `Body` | Una consulta HogQL sin acceso a datos (`select 1`) que solo comprueba la autenticación y el scope |

</details>

Una clave válida devuelve un resultado con el valor `1`. Una clave restablecida devuelve el estado 401 y una clave sin el scope adecuado, 403.

### 4. Revisar el Activity Log y las fuentes de datos

Revise en el Activity Log de la organización el período desde el 16 de noviembre de 2026 en busca de cambios que no pueda atribuir: miembros nuevos, Personal API Keys nuevas, destinos o exportaciones modificados. Si ha conectado fuentes de datos externas en el Data Warehouse, cambie sus contraseñas y claves. Estas credenciales se almacenan en PostHog y forman parte de los datos procesados en las solicitudes.

## Hacer visibles los fallos silenciosos

El restablecimiento puso de manifiesto una debilidad en mi propia automatización. El Worker solo envía un correo electrónico cuando la evaluación contiene algo que merece notificarse. Un error en la consulta solo se escribía en el log. Por tanto, con una clave no válida el Worker habría dejado de enviar correos electrónicos, y no habría sido posible distinguirlo de un día sin hallazgos.

El cambio es pequeño: si falla la ejecución programada, el Worker envía un breve correo electrónico con el mensaje de error. Con el estado 401 o 403, el asunto indica que la clave no es válida.

```ts
ctx.waitUntil(
  runDigest(env).catch(async (err) => {
    console.error("digest failed:", err);
    await reportFailure(env, err).catch((e) =>
      console.error("failure mail failed:", e),
    );
  }),
);
```

Esto es aplicable a cualquier automatización que normalmente no informa de nada: un fallo de autenticación necesita su propia notificación. Un proveedor puede revocar una clave en cualquier momento, ya sea por un incidente, una filtración detectada o una fecha de caducidad.

## Consideración en materia de protección de datos (Suiza)

PostHog es encargado del tratamiento en esta configuración. Según el art. 24 párr. 3 de la Ley de Protección de Datos (LPD), el encargado del tratamiento comunica al responsable del tratamiento una violación de la seguridad de los datos lo antes posible. Con la notificación, PostHog cumple esta obligación.

El responsable del tratamiento, es decir, el operador del sitio web o la aplicación, debe evaluar por sí mismo si es necesaria una notificación al PFPDT. El art. 24 párr. 1 LPD la exige cuando es probable que la violación implique un alto riesgo para la personalidad o los derechos fundamentales de las personas afectadas. Son determinantes los datos accesibles con la clave y la cuestión de si hay indicios de acceso. En el caso de datos de analítica web seudonimizados sin indicios de exfiltración, por regla general no existe un riesgo alto. Documente por escrito la evaluación, con fecha y justificación. Para los responsables del tratamiento sujetos adicionalmente al RGPD, se aplica el art. 33 del RGPD, con un plazo de 72 horas y un umbral de notificación más bajo.

## Fuentes

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): lista de los advisories publicados; el incidente no aparece allí el 9 de diciembre de 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes y autenticación.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): procedimiento mediante el cual PostHog revoca las claves detectadas e informa al propietario.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): lectura y escritura fuera de límites al procesar Compute Results, corregido en 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): escritura en la pila con valores NUMERIC de precisión entre 75 y 77, corregido en 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): indicador para pausar todas las sincronizaciones de un tipo de fuente.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): migración de la fuente MSSQL de pymssql y FreeTDS a python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): tratamiento más estricto de las conexiones MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): nueva introducción del secreto cuando cambia la URL o el puerto de una fuente.

10.  [Cloudflare Docs: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/): establecer y listar secretos en Workers.

11.  [Fedlex: Ley de Protección de Datos (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): notificación de violaciones de la seguridad de los datos.
