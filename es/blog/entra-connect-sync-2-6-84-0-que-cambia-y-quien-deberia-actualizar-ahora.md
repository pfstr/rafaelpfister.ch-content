---
slug: "entra-connect-sync-2-6-84-0-que-cambia-y-quien-deberia-actualizar-ahora"
title: "Entra Connect Sync 2.6.84.0: qué cambia y quién debería actualizar ahora"
navTitle: "Entra Connect 2.6.84"
description: "La versión de seguridad incorpora compatibilidad con passkeys y cambios en la autenticación de aplicaciones, PowerShell y Password Hash Sync. La versión anterior fue retirada; por ello, la actualización requiere una decisión escalonada."
date: "2026-07-17"
kategorie: "Microsoft Entra"
timeToRead: "11 min de lectura"
themen:
  - microsoft-entra
  - active-directory-entra
draft: false
translationOf: "entra-connect-2-6-84-0"
translationId: article-85bd27acb917e406
translationReview: required
translationSourceHash: 4e86004e407daebf40b699b8d68db7ba6deace4a27e31e29e727635342d2dfd0
translatedAt: 2026-12-07T03:29:21.267Z
translationModel: gpt-5.6-terra
url: https://rafaelpfister.ch/es/blog/entra-connect-sync-2-6-84-0-que-cambia-y-quien-deberia-actualizar-ahora
---

# Entra Connect Sync 2.6.84.0: qué cambia y quién debería actualizar ahora

Microsoft publicó Entra Connect Sync 2.6.84.0 el 7 de julio de 2026 como versión de seguridad y recomienda actualizar cuanto antes. Al mismo tiempo, retiró su predecesora directa, la versión 2.6.79.0, debido a un problema detectado posteriormente en el instalador. La consecuencia no es ni «instalarla inmediatamente en todas partes» ni «esperar e ignorarla»: los sistemas afectados y los que pronto quedarán sin soporte deberían migrar con rapidez; los demás pueden probar primero la actualización de forma controlada.

## Por qué esta versión merece especial cautela

La rama 2.6 de Entra Connect Sync ha tenido un comienzo accidentado. Un breve repaso, porque es relevante para decidir sobre la actualización:

- **2.6.1.0** (febrero de 2026) corrigió, entre otros, un error por el que editar la configuración del conector de Entra ID en Synchronization Service Manager eliminaba los parámetros de Application-Based Authentication, provocando fallos en el asistente y en la rotación de certificados. Por ello, para todas las versiones 2.5 se aplicaba la notable recomendación de simplemente no utilizar la interfaz de administración del producto.
- **2.6.3.0** (marzo de 2026) fue una revisión urgente para un problema por el que Auto-Upgrade podía detener inesperadamente el servidor de Entra Connect. La solución provisional de entonces: Auto-Upgrade detecta los archivos de configuración modificados manualmente y simplemente omite esos servidores.
- **2.6.79.0** (junio de 2026) fue retirada por completo tras su publicación. El instalador ya no está disponible; según Microsoft, quienes hayan instalado esta versión deben desinstalarla e instalar la 2.6.84.0. Microsoft no documenta cuál fue exactamente el problema.

A día de hoy, la versión 2.6.84.0 solo está disponible para descargar desde Microsoft Entra Admin Center («Released for download»). Aún no se ha anunciado un despliegue de Auto-Upgrade. Esto también es una señal: Microsoft todavía no distribuye la versión de forma generalizada a las instalaciones existentes.

## Nuevas funciones

### Inicio de sesión resistente al phishing en el asistente de configuración (vista previa)

El asistente de configuración ahora admite el inicio de sesión con passkeys y claves de seguridad FIDO2 mediante Windows Web Account Manager (WAM). El trasfondo: desde 2024/2025, Microsoft exige gradualmente MFA para los inicios de sesión en las interfaces de administración de Azure y Entra, y muchas organizaciones han restringido sus cuentas de administrador mediante Conditional Access a métodos resistentes al phishing (FIDO2, passkeys, autenticación basada en certificados). Precisamente estas cuentas correctamente protegidas no podían iniciar sesión hasta ahora en el asistente de Entra Connect, porque el cuadro de diálogo de inicio de sesión integrado no admitía esos métodos. En la práctica, esto dio lugar a soluciones poco elegantes, como cuentas de configuración propias con requisitos de autenticación más débiles solo para que el asistente pudiera completarse. Esta brecha queda ahora cerrada, aunque por el momento como vista previa.

### Compatibilidad con la Sovereign Cloud francesa

La versión 2.6.84.0 incorpora compatibilidad con el entorno de Sovereign Cloud francesa, incluidos Pass-through Authentication, Seamless Single Sign-On, Password Writeback y la supervisión mediante Health Agent. En consonancia con ello, se corrigió un error por el que el nombre de nube de Application Proxy no se resolvía correctamente en France Cloud y el registro de PTA fallaba con «EnvironmentName attribute is invalid».

## Cambios de comportamiento en detalle

La parte más interesante de esta versión no son las nuevas funciones, sino los comportamientos modificados. Varios de ellos corrigen decisiones de diseño que en la práctica han provocado sorpresas.

### Auto-Upgrade ya no destruye archivos de configuración personalizados

Este es el cambio con la historia más larga. Hasta ahora, Auto-Upgrade sobrescribía por completo el archivo `miiserver.exe.config` durante la actualización. Se perdían las modificaciones manuales. Parece un caso excepcional, pero no lo era: el propio Microsoft había indicado a los administradores de entornos FIPS que editaran precisamente este archivo para que Password Hash Synchronization funcionara con el modo FIPS activado. Por tanto, quien hubiera seguido las instrucciones oficiales tenía un archivo de configuración «modificado».

Las consecuencias se hicieron patentes al actualizar a 2.5.190.0 y 2.6.1.0 como problema conocido: si el instalador detecta un `miiserver.exe.config` modificado, no toca el archivo; pero entonces falta el nuevo enlace de ensamblado, y el servicio de sincronización falla tras la actualización con `System.IO.FileLoadException: Could not load file or assembly 'System.Diagnostics.DiagnosticSource, Version=6.0.0.1'`. La solución documentada: añadir manualmente un bindingRedirect en la sección `assemblyBinding` de `miiserver.exe.config` (en `%programfiles%\Microsoft Azure AD Sync\Bin`):

```xml
<dependentAssembly>
  <assemblyIdentity name="System.Diagnostics.DiagnosticSource" publicKeyToken="cc7b13ffcd2ddd51" culture="neutral" />
  <bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
</dependentAssembly>
```

Después, reinicie el servicio ADSync. La revisión urgente 2.6.3.0 solo mitigó el problema para Auto-Upgrade: los servidores afectados simplemente se omitían y permanecían en la versión anterior. Con 2.6.84.0 llega la solución propiamente dicha: el proceso de actualización combina las personalizaciones del cliente con la nueva configuración y valida el resultado antes de aplicarlo. Quien realice una actualización manual desde una versión afectada debería comprobar previamente el estado de su `miiserver.exe.config` y hacer una copia de seguridad del archivo: el mecanismo de combinación es nuevo y, por tanto, todavía no ha sido probado en la práctica.

### Application-Based Authentication: fin del respaldo silencioso y de la migración silenciosa

Como recordatorio: desde la versión 2.5.76.0, Application-Based Authentication (ABA) está generalmente disponible y es el estándar. En lugar de la antigua cuenta de Directory Synchronization (una cuenta en la nube con contraseña almacenada), el servidor de sincronización se autentica como aplicación de Entra ID con un certificado, idealmente protegido por TPM. Esta es una arquitectura mucho más robusta: no hay contraseña que pueda filtrarse y la credencial está vinculada a la máquina.

La versión 2.6.84.0 corrige dos comportamientos que socavaban esta mejora de seguridad:

**Ya no hay respaldo silencioso.** Si la configuración de ABA fallaba en el asistente, hasta ahora el proceso de instalación volvía silenciosamente a la cuenta heredada. El resultado: el administrador creía tener un inicio de sesión basado en certificados, pero el servidor funcionaba realmente con la antigua cuenta basada en contraseña. Un patrón clásico de fallo abierto. Ahora el asistente se detiene con un mensaje de error claro («Microsoft Entra Connect could not configure application-based authentication for this server. Setup cannot continue.»), para que se solucione la causa real en lugar de ocultarla.

**Ya no hay migración automática en segundo plano.** Hasta ahora, Entra Connect migraba por sí mismo los servidores existentes de la cuenta heredada a ABA durante la sincronización en curso. Bienintencionado desde el punto de vista de la seguridad, pero un riesgo considerable desde el punto de vista operativo: se cambia un método de autenticación sin consultar, sin ventana de cambios y sin que nadie lo sepa. Y si algo sale mal (problemas de TPM, conflictos de Conditional Access o firewall), se detiene la sincronización. A partir de ahora: solo las instalaciones nuevas configuran ABA automáticamente; los servidores existentes no cambian hasta que un administrador inicia el asistente y selecciona explícitamente **Configure application-based authentication to Microsoft Entra ID**. Así, el cambio vuelve a estar donde corresponde: en un cambio planificado.

Además, se mejoró el tratamiento de TPM: la configuración comprueba ahora de antemano la capacidad de un certificado para firmar y trata correctamente la comprobación de firma de TPM. En servidores con firmware TPM defectuoso que no pueden generar una firma válida, la configuración recurre de forma controlada a un certificado basado en software. Esto también tiene antecedentes: los fallos de ABA relacionados con TPM se prolongaron durante varias versiones anteriores (2.5.79.0, 2.5.190.0), entre otros motivos por incompatibilidades entre implementaciones TPM y el procedimiento de firma estándar de la biblioteca MSAL.

### Los cmdlets de PowerShell ahora requieren un inicio de sesión explícito de administrador

Un cambio que deben conocer quienes operan scripts: los cmdlets `Set-ADSyncAADCompanyFeature` y `Set-ADSyncAADPasswordSyncState`, que modifican la configuración en la nube, ahora requieren el parámetro `-AADUsername` para una autenticación interactiva de administrador. El propio asistente tampoco escribe ya cambios en la nube mediante credenciales de servicio almacenadas, sino a través de un inicio de sesión interactivo con MSAL. Y el asistente de desinstalación solicita credenciales de administrador para limpiar la configuración en la nube; si se omite, solo se limpia localmente.

El trasfondo sigue el mismo hilo conductor que ABA: las acciones contra el tenant deben poder atribuirse a una identidad de administrador real y trazable, en lugar de a una cuenta de servicio anónima. Esto encaja con una corrección de errores de la misma versión: hasta ahora, el registro de auditoría de administrador registraba la identidad de la cuenta de servicio en lugar de la del administrador que realmente actuaba cuando se modificaban reglas de sincronización; un rastro de auditoría que no cumplía su propósito. Juntos, ambos cambios dan como resultado una auditoría utilizable. La consecuencia práctica: quien hasta ahora haya invocado estos cmdlets de forma desatendida en scripts debe rediseñar estos procesos; la autenticación interactiva y la automatización no son compatibles.

### Se elimina la autorreparación de PHS

El cambio más discreto, pero conceptualmente interesante: Password Hash Synchronization ya no reactiva por sí misma su marca de característica en la nube en segundo plano. Si la marca está desactivada, un administrador debe volver a activarla explícitamente.

Hasta ahora ocurría lo siguiente: si PHS se desactivaba a nivel de tenant, de forma consciente o accidental, la característica se «curaba» sola y volvía a activarse. Para los entornos que habían desactivado PHS deliberadamente —por ejemplo, por motivos de cumplimiento, porque no deben fluir hashes de contraseña a la nube, o durante una fase de migración—, era una característica que anulaba una decisión documentada del administrador. Resultaba difícil de justificar que precisamente un mecanismo que sincroniza hashes de contraseña se reactivara por iniciativa propia.

Sin embargo, no debe ocultarse la otra cara: la autorreparación también ha salvado entornos en los que la marca se desactivó por un error o un script fallido sin que nadie se diera cuenta. Esta protección desaparece ahora. Quien utilice PHS en producción, aunque solo sea como respaldo para el inicio de sesión de emergencia, debería supervisar activamente el estado de PHS en el futuro, por ejemplo mediante Entra Connect Health o revisando los valores de heartbeat de la sincronización.

### Componentes actualizados: SQL LocalDB 2022, MSAL y runtime de VC++

Menos espectacular, pero necesaria, es la modernización de los componentes incluidos:

- **SQL Server LocalDB 2019 → 2022.** La base de datos interna de Entra Connect se basaba hasta ahora en SQL Server 2019 Express LocalDB, una versión cuyo soporte general finalizó en febrero de 2025. Con SQL Server 2022, la instalación vuelve a utilizar una versión con soporte vigente.
- **MSAL 4.64.1 → 4.83.3.** Microsoft Authentication Library es el componente central para toda la obtención de tokens (ABA, inicio de sesión del asistente, PowerShell). El salto de unas veinte versiones menores incorpora las correcciones y mejoras acumuladas de la biblioteca.
- **Visual C++ Redistributable 2013 → 2015–2022 (14.42).** Aquí llama menos la atención la actualización que la deuda técnica: hasta esta versión, Entra Connect requería un entorno de ejecución cuyo soporte finalizó en abril de 2024. La dependencia de VC++ 2013 ya se ha eliminado por completo.

A esto se suma la indicación general de las notas de la versión de que se han corregido «multiple security vulnerabilities in bundled third-party dependencies». Este es probablemente el motivo principal de la clasificación como versión de seguridad: los componentes incluidos obsoletos no son un problema meramente cosmético en un producto que opera con permisos cercanos a Domain Admin en el centro de la infraestructura de identidad.

## Las demás correcciones de errores

Por completitud, las correcciones restantes:

- **Búsqueda de metaverso en Synchronization Service Manager** reparada. Tras la advertencia de no utilizar la interfaz en versiones anteriores, ahora parece que vuelve a recibir mantenimiento.
- **Informe de diagnóstico de PowerShell (HTML)** vuelve a renderizarse correctamente; relevante para quienes utilizan `Invoke-ADSyncDiagnostics` en casos de soporte.
- **Conector Generic-SQL:** la creación de perfiles fallaba porque no se rellenaban parámetros obligatorios durante la configuración. Afecta a entornos que conectan directorios adicionales mediante el conector GSQL.
- **China Cloud:** el nombre de instancia no se resolvía correctamente mediante la API de punto de conexión de detección, lo que podía hacer fallar la detección de la instancia de nube.
- **Registro de auditoría de administrador** ahora registra al administrador real en lugar de la cuenta de servicio cuando se modifican reglas de sincronización (véase arriba).

## Plazos de soporte: quién debe actuar pese a todo

Desde marzo de 2023, se aplica una estricta política de retirada para Entra Connect Sync 2.x: cada versión queda sin soporte doce meses después de la publicación de la versión sucesora. Los plazos actuales:

| Versión | Fin de soporte |
| --- | --- |
| 2.5.3.0 | **31 de julio de 2026** |
| 2.5.76.0 | 1 de septiembre de 2026 |
| 2.5.79.0 | 23 de octubre de 2026 |
| 2.5.190.0 | 2 de febrero de 2027 |
| 2.6.1.0 | 10 de marzo de 2027 |
| 2.6.3.0 | 7 de julio de 2027 |

Quien siga utilizando la versión 2.5.3.0 tiene, por tanto, solo dos semanas de soporte. La cuestión aquí no es si actualizar, sino a qué versión. Microsoft también subraya que las versiones sin soporte pueden dejar de funcionar «unexpectedly»; en las versiones 1.x retiradas, de hecho, la sincronización ya ha sido desactivada en el lado del servidor. Los requisitos mínimos siguen siendo .NET Framework 4.7.2 y TLS 1.2; el instalador está disponible exclusivamente en Entra Admin Center (Entra ID → Entra Connect → Get started), ya no en Download Center.

## Recomendación según la versión de origen

Microsoft recomienda actualizar «lo antes posible». Sin embargo, esta recomendación figuraba con exactamente las mismas palabras sobre la versión 2.6.79.0, la que posteriormente fue retirada. El historial reciente de versiones —instalador retirado, revisión urgente por servidores detenidos, advertencias sobre la interfaz durante varias versiones— justifica una evaluación sobria en lugar de un reflejo.

Mi valoración para entornos típicos:

**Esperar unas semanas es defendible** si utiliza una versión que aún cuenta con soporte (2.5.190.0 o posterior), ninguno de los problemas corregidos le afecta de forma urgente y no necesita ninguna de las nuevas funciones. Según las notas de la versión, las vulnerabilidades corregidas se encuentran en componentes de terceros incluidos; un servidor de Entra Connect debería estar de todos modos tan aislado —sin acceso a Internet salvo a los puntos de conexión de Microsoft, sin inicios de sesión interactivos y con tratamiento de nivel 0— que este margen de tiempo sea asumible. Si la versión permanece unas semanas sin retirada y Microsoft inicia el despliegue de Auto-Upgrade, será una señal de calidad mucho mejor que cualquier anuncio.

**Debería actuar rápidamente** si se cumple alguno de estos puntos:

- **Tiene instalada la versión 2.6.79.0.** En ese caso, la instrucción es inequívoca: desinstálela e instale la 2.6.84.0; no espere.
- **Utiliza la versión 2.5.3.0** (fin de soporte el 31 de julio de 2026) o una versión aún más antigua cuyo soporte ya haya expirado.
- **Uno de los problemas corregidos le afecta específicamente**, como la configuración de ABA en servidores TPM, el conector GSQL o el requisito de auditoría de atribuir los cambios de reglas al administrador correcto.

Para la actualización en sí, se aplica el procedimiento habitual, especialmente recomendable con este historial de versiones: exporte antes la configuración (el asistente ofrece **View or export current configuration**), instale primero la actualización en un servidor en modo de ensayo y compruebe allí los ciclos de sincronización, el asistente y la rotación de certificados; solo después actualice el servidor activo. Quien tenga un `miiserver.exe.config` personalizado debe hacer una copia de seguridad antes de la actualización y comprobar posteriormente si el nuevo mecanismo de combinación ha aplicado correctamente las personalizaciones. Y quien opere scripts con `Set-ADSyncAADCompanyFeature` o `Set-ADSyncAADPasswordSyncState` debe probarlos antes del despliegue en producción; de lo contrario, fallarán debido al nuevo parámetro obligatorio.

## Fuentes

1. [Microsoft Entra Connect: Version release history – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history): Notas oficiales de la versión 2.6.84.0, incluida la indicación de retirada de la 2.6.79.0, la tabla de retirada y el problema conocido con miiserver.exe.config modificado.
1. [Microsoft Entra Connect: Upgrade from a previous version to the latest – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version): Procedimiento de actualización, incluida la migración Swing mediante un servidor en modo de ensayo.
1. [Authenticate to Microsoft Entra ID by using application identity – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/authenticate-application-id): Funcionamiento de Application-Based Authentication, que sustituye a la cuenta de servicio heredada.
1. [Microsoft Entra Connect: Phishing-resistant authentication – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-passwordless-authentication): El nuevo inicio de sesión con passkey/FIDO2 en el asistente de configuración mediante Windows Web Account Manager.
1. [Microsoft Entra Connect: Automatic upgrade – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-automatic-upgrade): Funcionamiento y requisitos de Auto-Upgrade, cuyo despliegue para la versión 2.6.84.0 aún está pendiente.
1. [Auditing administrator events in Microsoft Entra Connect Sync – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/admin-audit-logging): El registro de auditoría de administrador, cuya asignación de identidad en las reglas de sincronización se corrigió en esta versión.
1. [SQL Server 2019 – Microsoft Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/sql-server-2019): Datos de soporte sobre la base LocalDB incluida hasta ahora, cuyo soporte general finalizó en febrero de 2025.
