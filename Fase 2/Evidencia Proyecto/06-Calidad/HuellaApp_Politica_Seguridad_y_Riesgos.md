<!-- Transcripción en Markdown del documento de referencia «HuellaApp_Politica_Seguridad_y_Riesgos.docx». La fuente oficial es el .docx. -->

Política propuesta para revisión • 6 de diciembre de 2026 Fundación Huella Política de seguridady riesgos de HuellaApp Matías Morales · Felipe Ferrada · Ignacio Messina Proyecto de título de Ingeniería en Informática Duoc UC  \|  Versión 2.1  \|  Uso interno

## 01 Propósito, alcance y gobierno

HuellaApp debe proteger la información operativa de Fundación Huella y permitir que cada persona actúe solo sobre los datos y funciones autorizados. Esta política propuesta define reglas para el desarrollo, validación, entrega y operación; su aprobación y los responsables operativos deberán formalizarse con la Fundación.

El alcance incluye React y TypeScript, la API Python/FastAPI, Supabase Auth y PostgreSQL, despliegues Vercel, correo Brevo, integraciones de notificación, repositorios, cuentas administrativas y evidencias QA. Se revisó estáticamente el ZIP del 06/12/2026 [P7]; no se certifica el despliegue ni se sustituye una auditoría técnica. Incluye seguridad del correo electrónico y concientización de usuarios durante la entrega y operación.

Principios de la política

Se aplicarán mínimo privilegio, denegación por defecto, separación de ambientes y defensa en profundidad. La autenticación identifica a la persona; la autorización determina qué puede hacer sobre cada registro. La confidencialidad limita la exposición, la integridad preserva datos y estados, y la disponibilidad permite recuperar la operación.

| Responsable | Función de seguridad propuesta |
| --- | --- |
| Fundación Huella | Define usos y conservación de datos, designa administrador y acepta el riesgo residual de negocio. |
| Matías Morales | Coordina riesgos, cambios, evidencias QA y condiciones de entrega; mantiene decisiones y pendientes. |
| Felipe Ferrada | Contrasta permisos y reglas funcionales con Huella; verifica recorridos por perfil y material de uso. |
| Ignacio Messina | Coordina controles técnicos, cuentas, secretos, migraciones, recuperación y revisión de incidentes. |

Información y acceso

Identidades, correos, vinculaciones con colegios, asistencias, motivos y ubicación se tratarán como información restringida. Contraseñas, tokens y claves privilegiadas son secretos. Se recogerán solo datos necesarios; capturas y pruebas usarán registros ficticios o anonimizados. Huella debe acordar conservación, eliminación y responsables antes de operar con datos reales.

El acceso será individual y trazable. Las altas, bajas y cambios de rol requerirán autorización; los privilegios administrativos se revisarán al cambiar integrantes y en el traspaso. La aprobación de esta política no acredita que todos sus controles ya estén implementados.

## 01 Protección de datos y ciclo de acceso

Protección de datos personales

Fundación Huella deberá definir las finalidades y bases que legitiman cada tratamiento, los datos necesarios, las personas autorizadas y los plazos de conservación. Se aplicará la Ley N.º 19.628 vigente y se preparará la adecuación a la Ley N.º 21.719, cuya entrada en vigor fue postergada al 15 de octubre de 2027 por la Ley N.º 21.855, publicada el 23/11/2026 [S7–S8]. La política no acredita cumplimiento legal.

| Tipo de información | Regla de tratamiento propuesta |
| --- | --- |
| Identidad y contactos | Limitar a la gestión de usuarios y coordinación institucional. Restringir consultas, modificaciones y exportaciones al ámbito autorizado. |
| Asistencia, motivos y ubicación | Recoger solo lo necesario para la finalidad operativa. Limitar precisión, acceso y conservación; evitar incluir estos datos en correos o registros técnicos innecesarios. |
| Credenciales y tokens | No registrar ni compartir valores. Mantener los secretos en configuración restringida y revocarlos si se exponen. |
| Datos de menores | Si se incorporan, evaluar previamente finalidad, base jurídica, riesgos y protecciones reforzadas. No presumir que el sistema ya los trata. |
| Evidencias y exportaciones | Usar datos ficticios o anonimizados en QA; limitar los campos exportados y proteger los archivos descargados. |

Ciclo de vida y derechos de acceso

Las altas, modificaciones y bajas deberán ser aprobadas por el responsable designado. Al desvincular a una persona se revocará su acceso y se comprobará el efecto sobre sesiones existentes. Las cuentas administrativas serán individuales; se revisarán al menos trimestralmente, sujeto a aprobación de Huella.

Huella definirá un canal para solicitudes de los titulares, verificación de identidad, rectificación, acceso y eliminación cuando corresponda. Se documentará el inventario de datos, su conservación y eliminación, así como los encargados, ubicación de tratamiento y posibles transferencias internacionales de los proveedores. No se fijan plazos de conservación ni bases jurídicas sin validación de la Fundación.

## 02 Separación de capas y controles

La protección debe mantenerse aunque una persona modifique el navegador o invoque una URL directamente. Cada frontera de confianza requiere controles propios: navegador, API, identidad, base de datos y servicios externos. Una validación visual no reemplaza la autorización de servidor.

| Capa | Responsabilidad y control exigido |
| --- | --- |
| Interfaz React | Presentar solo acciones pertinentes; validar para orientar al usuario y evitar exposición en mensajes, caché o registros. No incluir secretos administrativos. La ocultación de menús no constituye una barrera suficiente. |
| API FastAPI | Verificar credenciales y sesión según la configuración; comprobar rol y ámbito del registro en cada operación. Validar entradas y limitar campos modificables. Rechazar accesos a identificadores ajenos sin devolver sus datos. |
| Supabase Auth | Gestionar identidad y sesión. El rol funcional de HuellaApp y la cuenta activa deben vincularse a una identidad verificable; no se confiará en valores de rol enviados por el formulario. |
| PostgreSQL / Supabase | Aplicar privilegios, integridad y políticas RLS cuando corresponda al acceso. Probar permisos efectivos con el rol y la ruta de conexión reales; una conexión privilegiada puede eludir RLS. |
| Vercel, correo y repositorio | Separar variables y accesos por ambiente. Restringir cambios y despliegues, revisar dependencias, proteger enlaces de invitación y verificar remitente y destinatarios de correo. |

Reglas de negocio que deben protegerse

Directiva dispone de visión general autorizada. Coordinación debe limitarse a su ámbito de colegios y monitores; la participación de una persona en varios colegios no amplía automáticamente esa visibilidad. El Monitor consulta y responde sus participaciones. SUPERADMIN es un perfil técnico y no una cuenta operativa compartida.

Asignación, respuesta, asistencia y ticket son hechos distintos. La API debe conservar sus relaciones y transiciones, impedir duplicados incompatibles y comprobar autoría y condiciones temporales. El DoD exige comprobar asistencia por separado del envío del ticket y exportar datos filtrados respetando permisos [P1].

Comprobación de la frontera

Se probarán peticiones sin sesión, con sesión vencida, con rol insuficiente y sobre datos de otra cuenta. Un HTTP 401 sin token no demuestra autorización de un Monitor; la prueba de permiso debe partir de una identidad válida. CORS o una ruta protegida de React no sustituyen ese control en la API.

## 02 Controles técnicos y seguridad de API

Estado de los controles: “En código” significa que se identificó un mecanismo en el repositorio [P7]; no acredita su cobertura en todos los endpoints ni su efectividad productiva. “Por verificar” requiere evidencia del ambiente; “Propuesto” corresponde a una medida adicional.

| Control / estado | Implementación o exigencia de seguridad |
| --- | --- |
| Identidad y RBACEn código | FastAPI obtiene la identidad mediante Supabase Auth (get_user) y consulta el perfil, rol y permisos. require_permission restringe operaciones; el perfil eliminado o inactivo se rechaza. Revisar además el ámbito de cada registro. |
| Sesión y contraseñaEn código | El frontend aplica 60 minutos de inactividad y 12 horas de duración máxima local (localStorage). El formulario de establecimiento exige al menos 8 caracteres. Validar expiración, revocación y política del proveedor por separado. |
| API y trazabilidadEn código | CORS usa orígenes configurados; Swagger, ReDoc y OpenAPI se deshabilitan si el ambiente es producción. El middleware genera UUID por petición. Revisar configuración efectiva y redacción de errores. |
| Auditoría e integridadEn código | El endpoint de auditoría exige VIEW_AUDIT_LOGS. Existen registros audit_logs y migraciones con operaciones atómicas. Verificar cobertura, protección contra alteración y conservación. |
| Cron y webhooksEn código | Los servicios de despacho contemplan secretos independientes. Exigir autenticación, rotación, protección contra repetición y pruebas de acceso denegado. |
| Configuración webPor verificar | Comprobar HTTPS, CORS restringido, cabeceras CSP, HSTS y protección contra enmarcado, sin asumir su activación en producción. |

Prevención de riesgos web y API (OWASP)

Se utilizará OWASP API Security Top 10 2023 [S6] como referencia: verificar autorización por objeto y función, impedir modificación de propiedades no autorizadas, limitar consumo de recursos e intentos de acceso, validar entradas y salidas, evitar XSS e inyección, inventariar endpoints y revisar integraciones. Las medidas no verificadas se registrarán como propuestas, no como vulnerabilidades confirmadas.

Pruebas negativas y revisión de cambios

Incluir pruebas de acceso cruzado por colegio y perfil, cambios de rol o baja con sesión existente, expiración, modificación de campos no autorizados, acceso directo a API y exportaciones, auditoría y secretos de tareas programadas. Revisar dependencias y artefactos antes de cada liberación. Las pruebas pendientes no deben presentarse como aprobadas.

## 03 Política específica de Supabase

Supabase aporta identidad y persistencia, pero la seguridad es compartida: el proyecto conserva responsabilidad sobre cuentas, datos, permisos y configuración. La capacidad del proveedor no demuestra que HuellaApp la utilice correctamente. Se verificará el proyecto y plan efectivos antes de aceptar la operación [S1].

Identidad, permisos y claves

La API deberá verificar los tokens mediante un mecanismo compatible con las claves de firma configuradas y comprobar su vigencia y contexto. Decodificar un JWT no equivale a validar su autenticidad. Los cambios de rol y la deshabilitación requieren pruebas sobre sesiones existentes; cerrar la interfaz no basta como evidencia de revocación [S4].

Las claves publicables o anon identifican el acceso de la aplicación y requieren permisos correctamente acotados. Las claves secretas o service_role son privilegiadas y nunca se incorporarán al frontend, capturas, repositorio ni material de demostración. Se custodiarán en configuración de servidor con acceso restringido y se rotarán si se exponen [S2].

Se habilitará RLS y se definirán permisos por operación en las tablas expuestas que lo requieran. Las políticas deben limitar filas según identidad y relaciones autorizadas. No se utilizarán datos editables por el usuario como autoridad de privilegios. Las funciones con privilegios elevados se revisarán expresamente [S3].

La ruta real de acceso importa

Una clave o conexión con privilegios que omiten RLS desplaza la comprobación del ámbito a la lógica del servidor. Por eso se documentará qué cliente utiliza cada endpoint, qué rol de base de datos ejecuta la consulta y dónde se aplica el filtro. Probar solo desde el panel SQL administrativo no acredita aislamiento entre usuarios [S2–S3].

Datos, cambios y recuperación

Las migraciones y políticas se versionarán y ensayarán con datos QA. Se restringirán cambios directos en producción, se revisarán alertas del servicio y se mantendrá un inventario de cuentas, permisos y configuración. La autenticación multifactor se exigirá para la administración cuando el servicio lo permita; su activación debe verificarse, no presumirse.

La estrategia de respaldo dependerá del plan contratado. En planes gratuitos la documentación recomienda exportaciones y copias externas; no se presumirá recuperación automática. Los respaldos de base no incluyen los archivos almacenados mediante Storage. Se exigirá una restauración ensayada y un inventario de lo recuperable [S5].

Estado de verificación [P7]: se encontraron instrucciones de activación de RLS en cinco archivos de migración, pero no sentencias CREATE POLICY en las migraciones entregadas. Esto no demuestra acceso indebido: RLS sin políticas puede denegar acceso ordinario. No se inspeccionó el proyecto activo, su rol efectivo, políticas, firma JWT, MFA ni respaldos.

## 03 Gestión de secretos y servicios externos

Custodia de credenciales y distribución segura

La revisión estática del ZIP detectó archivos de entorno con valores no vacíos: backend/.env, frontend/.env y frontend/.env.playwright.local. No se reproducen sus valores. No se comprobó si son credenciales reales o vigentes; deben tratarse como potencialmente expuestas hasta verificarlo. Excluir archivos de Git no impide incluirlos en un archivo comprimido.

Antes de distribuir el código se deberá generar un paquete limpio que excluya secretos, credenciales de pruebas, tokens y datos reales. Si los valores corresponden a credenciales vigentes, se deberán revocar o rotar, sustituir en el servidor, comprobar el funcionamiento y revisar accesos relacionados. Utilizar plantillas .env.example sin valores sensibles y restringir el acceso al ZIP original.

| Servicio / recurso | Control exigido |
| --- | --- |
| Supabase | Mantener claves privilegiadas solo en servidor. Inventariar los roles efectivos y confirmar la protección de la API y base de datos; rotar credenciales expuestas. |
| Vercel | Separar producción y QA; restringir acceso al panel, cambios de configuración y despliegues. No exponer variables secretas en el bundle del frontend. |
| Brevo y notificaciones | Custodiar claves y secretos de despacho; verificar remitentes, destinos, enlaces y contenido. No incluir datos innecesarios en mensajes. |
| Repositorio y QA | Usar cuentas individuales y de prueba separadas; revisar artefactos, historial, variables, archivos comprimidos y capturas antes de compartirlos. |

Evidencia para cierre

Registrar fecha, responsable, servicio afectado, acción de rotación o justificación de no aplicabilidad y resultado de la prueba posterior, sin copiar secretos. El cierre requiere una nueva revisión del paquete limpio y validación de que las credenciales antiguas, cuando corresponda, ya no permiten acceso. La detección no confirma un incidente ni una filtración pública.

## 03 Seguridad del correo y notificaciones

HuellApp contempla correos transaccionales mediante Brevo y procesos de identidad mediante Supabase Auth. Se deberá inventariar el canal real de cada mensaje (invitación, recuperación y notificación operativa), el remitente autorizado y el servicio responsable. Los siguientes controles son exigencias propuestas o pendientes de verificación, no configuraciones acreditadas.

| Control de correo | Regla y comprobación exigida |
| --- | --- |
| Dominio y remitente | Autenticar el dominio de envío con los registros DNS exigidos por Brevo; verificar DKIM y DMARC, y SPF según la ruta de envío efectiva. Comprobar alineación DMARC y cabeceras de correos de prueba [S9]. |
| Transporte y credenciales | Exigir HTTPS para llamadas a la API y TLS en los tramos SMTP según configuración y capacidades del servicio; no confundir TLS con cifrado de extremo a extremo. Restringir y rotar claves. |
| Destinatarios y contenido | Validar destinatario, ámbito y finalidad en el servidor; limitar datos personales. No enviar contraseñas ni secretos administrativos; evitar registrar enlaces de autenticación o su contenido sensible. |
| Invitación y recuperación | Verificar vigencia y uso único de enlaces, HTTPS y destinos permitidos; probar enlaces vencidos y reutilizados. Evitar revelar la existencia de cuentas en las respuestas de recuperación [S10]. |
| Prevención de abuso | Verificar límites de solicitudes de recuperación y envío; controlar duplicados, reintentos y abuso. No permitir envíos arbitrarios a destinatarios no autorizados [S10]. |
| Monitoreo y fallos | Revisar rebotes, errores, tasas anómalas y entregas; registrar identificadores y estados sin secretos. Un fallo de correo no debe alterar indebidamente los hechos operativos. |

Evidencia y respuesta ante correo sospechoso

Registrar pruebas con datos ficticios, configuración saneada y cabeceras de autenticación. Informar a los usuarios los canales oficiales; ante phishing, no abrir enlaces ni adjuntos, no entregar credenciales y reportar al responsable de Huella. Si se sospecha compromiso, activar el procedimiento de incidentes. Los controles efectivos de DNS, TLS, Brevo y Auth deberán verificarse antes de cerrar R14.

## 04 Resultados QA y lectura de seguridad

Las pruebas aportan evidencia de comportamiento y regresión; su valor depende del caso, la versión y el ambiente. Se conservan los resultados positivos sin convertir un 100 % de aprobación de una suite en cobertura completa, prueba de penetración o certificación de seguridad.

| Evidencia inspeccionada | Resultado | Qué respalda |
| --- | --- | --- |
| Vitest, 25/11/2026 [P2] | 31 de 31 aprobadas; tres archivos; salida 0. | Cinco funciones de ordenación, fechas, colegios disponibles y códigos de rol; ejecución aislada en Node. |
| Playwright, reporte aportado [P3] | 22 detectadas: 11 aprobadas y 11 omitidas. | Acceso, sesión, navegación y restricciones incluidas. Las escrituras QA estaban desactivadas en esa corrida. |
| Libro QA, corte inspeccionado [P4] | 29 aprobados, 4 fallidos y 4 bloqueados. | Observaciones de acceso y gestión institucional. Las 35 filas Por ejecutar fueron retiradas por solicitud; no ejecutadas por esa eliminación. |

Por qué las pruebas aprobadas son relevantes

Vitest verifica datos ausentes, fechas inválidas, listas vacías, estabilidad, conservación de entradas y rechazo de códigos de rol alterados. Son condiciones que ayudan a prevenir errores silenciosos. isRoleCode reconoce códigos válidos, pero no demuestra que un endpoint bloquee a una persona sin permiso.

Playwright aporta evidencia de recorridos desde el navegador y el QA funcional permite contrastar datos y mensajes. La separación de capas mejora el diagnóstico: un fallo de sesión no equivale automáticamente a fuga de datos, y una pantalla correcta no acredita protección de la consulta subyacente.

Conciliación con la presentación más reciente

La presentación consultada después declara 90/90 aprobaciones: 31 unitarias, 22 de Playwright y 37 manuales en Vercel, además de 19 repeticiones aprobadas [P5]. No se aportaron en esta revisión los reportes nuevos que acrediten esas repeticiones. Se registra como resultado declarado, pendiente de conciliación; no como cierre técnico verificado.

Vercel es el despliegue donde se revisa la aplicación. No constituye una tercera herramienta automática. Los totales de fuentes distintas pueden contener escenarios relacionados y no deben presentarse como requisitos únicos ni como tasa de cobertura del catálogo original.

Evidencia necesaria para cerrar hallazgos

Cada repetición debe identificar caso anterior, commit, migraciones, ambiente, perfil, fecha, resultado y captura o respuesta saneada. Las variantes fallidas o bloqueadas de permisos requieren nueva ejecución válida. No se borrará el antecedente ni se sustituirá su resultado por la cifra agregada de una diapositiva.

## 05 Matriz de riesgos del proyecto y producto

La siguiente valoración es una propuesta cualitativa de priorización, no una medición estadística. Probabilidad (P) e impacto (I) van de 1 a 3; P × I de 6–9 es Alto, 3–4 Medio y 1–2 Bajo. El riesgo residual seguirá sin determinar hasta comprobar el control y aceptar su resultado.

| Riesgo / P×I | Tratamiento y evidencia de cierre | Responsable propuesto |
| --- | --- | --- |
| R01. Acceso ajeno3×3 = 9 Alto | Revisar autorización por rol y colegio en API y RLS. Ejecutar lectura y escritura cruzadas con dos cuentas; demostrar denegación sin exposición. | Ignacio / Felipe |
| R02. Exposición de secretos2×3 = 6 Alto | Inventariar variables y revisar repositorio y ZIP. Rotar credenciales vigentes expuestas; verificar paquete limpio y registrar cierre sin valores. | Ignacio |
| R03. Datos o estados incorrectos2×3 = 6 Alto | Probar transiciones, duplicados y concurrencia. Conservar independencia entre respuesta, asistencia y ticket; comprobar persistencia. | Ignacio / Matías |
| R04. Pérdida o caída del servicio2×3 = 6 Alto | Definir copias, acceso alternativo y procedimiento. Ensayar restauración y registrar tiempos y datos recuperados. | Ignacio / Huella |
| R05. Uso indebido de datos2×3 = 6 Alto | Minimizar ubicación y motivos, restringir exportaciones, revisar conservación, derechos de titulares y acceso; documentar tratamiento y proveedores. | Huella / Felipe |
| R06. QA no trazable3×2 = 6 Alto | Conciliar 90 declaradas con reportes y versiones. Conservar resultados anteriores y ejecutar controles negativos de servidor. | Matías |
| R07. Dependencias y despliegue2×3 = 6 Alto | Revisar dependencias y cambios, fijar versión, separar QA/producción y ensayar reversión. Cerrar hallazgos de exposición aplicables. | Ignacio |
| R08. Traspaso o alcance incompleto2×2 = 4 Medio | Designar administrador, entregar inventario y manuales, acordar costos y límites del soporte y registrar pendientes con dueño y plazo. | Matías / Huella |

Regla de tratamiento

Cada riesgo tendrá estado, evidencia, responsable y próxima revisión. Los accesos indebidos o pérdida de integridad que impidan el recorrido comprometido deben corregirse y repetirse antes de la conformidad, de acuerdo con el criterio propuesto en el DoD [P1]. La aceptación excepcional requiere decisión expresa de Huella y tratamiento documentado; no cambia un fallo en aprobación.

El impacto de una falla de permisos se evaluará por los datos y acciones alcanzables, no solo por el código HTTP o la ausencia de un botón. Los riesgos de proveedor, capacidad académica y continuidad deben revisarse junto con los del código.

## 05 Matriz de riesgos — ampliación

Los siguientes riesgos complementan los ocho originales. Las puntuaciones son propuestas y deben validarse con Huella; no constituyen una medición de incidentes. La exposición potencial por distribución del ZIP se incorpora en R02 para evitar duplicidad.

| Riesgo / P×I | Tratamiento y evidencia de cierre | Responsable propuesto |
| --- | --- | --- |
| R09. Robo de cuenta o sesión2×3 = 6 Alto | Verificar revocación y expiración en Auth; revisar MFA administrativo y recuperación de cuenta. Ejecutar pruebas con sesiones existentes. | Ignacio / Huella |
| R10. Abuso de API o fuerza bruta2×3 = 6 Alto | Verificar límites de solicitudes, intentos de acceso y tamaño de entradas. Probar rechazo controlado en QA. | Ignacio |
| R11. Fallos de integraciones externas2×3 = 6 Alto | Identificar dependencias, tiempos de espera, manejo de errores y reintentos; comprobar que un fallo de notificación no altere estados indebidamente. | Ignacio / Matías |
| R12. Incumplimiento de datos personales2×3 = 6 Alto | Formalizar finalidades, bases, conservación, derechos y proveedores; revisar adecuación normativa con Huella. | Huella / Felipe |
| R13. Detección tardía de incidentes2×3 = 6 Alto | Definir alertas, responsables y escalamiento; comprobar trazabilidad y realizar un ejercicio de respuesta. | Ignacio / Huella |
| R14. Phishing o correo fraudulento2×2 = 4 Medio | Verificar autenticación del dominio, remitentes, enlaces y destinatarios. Revisar cabeceras y comunicar canales oficiales; probar reporte de phishing. | Huella / Felipe |
| R15. Falta de capacitación en ciberseguridad3×3 = 9 Alto | Capacitar por perfil, realizar inducciones y reforzamientos; conservar material, asistencia y evaluación. Registrar brechas y acciones correctivas. | PuduTech / Huella |

Seguimiento y riesgo residual

Registrar para cada riesgo: estado (abierto, en tratamiento, verificado o aceptado), control, evidencia, responsable, fecha objetivo, próxima revisión y valoración residual. Si no se dispone de evidencia, mantener el riesgo abierto; ninguna aceptación sustituye la corrección de una exposición crítica. Las funciones y los plazos propuestos requieren aprobación de Huella.

## 06 Operación, aceptación y referencias

Gestión de incidentes y cambios

Ante exposición de datos, credenciales o alteración de registros: registrar detección y alcance; informar al coordinador y contraparte; contener la vía afectada; preservar evidencia saneada; corregir y verificar; recuperar y documentar la causa. Si hay un secreto expuesto, revocarlo o rotarlo. No destruir registros para ocultar el incidente ni enviar tokens por correo.

Las liberaciones identificarán versión, cambios, migraciones, pruebas y reversión. Se prohíben escrituras de prueba sobre datos reales sin autorización. La retención y los destinatarios de avisos de incidentes deberán acordarse con Huella, considerando las obligaciones aplicables; este informe no acredita cumplimiento legal ni fija plazos normativos.

Condiciones mínimas de entrega segura

Antes de la conformidad se debe: comprobar permisos negativos de API y datos; conciliar resultados QA; revisar RLS, claves y cuentas administrativas; ensayar recuperación; y entregar inventario de servicios y responsables. Los objetivos de pérdida máxima de datos (RPO) y tiempo de recuperación (RTO) serán acordados y probados. No se presume un SLA del proveedor ni una copia semestral como garantía suficiente.

El acta identificará versión, controles verificados, pendientes y aceptación del riesgo residual. Los tres meses de soporte correctivo se vinculan a la firma efectiva de entrega y conformidad [P1]; no al cierre académico por sí solo. La política se revisará ante cambios de roles, integraciones, incidentes o nuevo despliegue relevante.

Respuesta y escalamiento

Priorizar como críticos la exposición de credenciales vigentes, el acceso no autorizado a datos o la alteración de registros. El responsable designado deberá evaluar alcance, contener y preservar evidencia; Huella determinará notificaciones a titulares o autoridades cuando corresponda. Registrar las decisiones, recuperación y lecciones aprendidas.

## 06 Capacitación y concientización

Como condición propuesta de entrega, PuduTech realizará una capacitación inicial en ciberseguridad para los usuarios de Fundación Huella. El objetivo es reducir riesgos del factor humano y enseñar el uso seguro y responsable de HuellApp. Huella designará un responsable de continuidad e inducción tras el traspaso.

Contenidos comunes y enfoque por perfil

La capacitación abordará contraseñas robustas y únicas, prohibición de compartir cuentas, phishing e ingeniería social, identificación de correos legítimos, cierre de sesión en equipos compartidos, actualización de dispositivos, protección de datos personales, manejo de exportaciones y reporte de incidentes. Incluir ejercicios sencillos con datos ficticios.

| Perfil | Énfasis de la capacitación |
| --- | --- |
| Directiva | Confidencialidad institucional, reportes, acceso a información y escalamiento de incidentes. |
| Coordinador | Uso responsable de datos de colegios, monitores y asignaciones; permisos y exportaciones. |
| Monitor | Protección de credenciales, identificación de correos falsos, sesiones y uso seguro de la aplicación. |
| SUPERADMIN | Gestión de accesos privilegiados, MFA cuando esté disponible, secretos, auditoría, respaldo y respuesta a incidentes. |

Plan de capacitación y seguimiento propuesto

| Momento / frecuencia | Actividad y responsable |
| --- | --- |
| Entrega del sistema | PuduTech: capacitación inicial, demostración y material de apoyo. |
| Alta de nuevos usuarios | Huella: inducción antes de habilitar el uso operativo. |
| Cada seis meses | Huella: reforzamiento de prácticas y revisión de amenazas. |
| Por cambio o incidente | Huella: actualización o capacitación correctiva según necesidad. |
| Después de cada sesión | Responsable de capacitación: evaluación breve, asistencia y acciones de mejora. |

Evidencia de cumplimiento: programa, material, fecha, perfiles asistentes y resultado de evaluación. Registrar pendientes y definir refuerzos. Las frecuencias y responsables deberán acordarse con Huella; no se acredita que la capacitación ya se haya realizado.

## 06 Mantenimiento y condiciones operativas

Las frecuencias siguientes son propuestas para acordar en el traspaso. Se deberá confirmar el plan contratado, disponibilidad de herramientas, responsables y capacidad operativa.

| Frecuencia propuesta | Actividad y evidencia |
| --- | --- |
| Inmediata / por evento | Revocar accesos de personas desvinculadas; rotar secretos expuestos; registrar y escalar incidentes. Inducir a nuevos usuarios; reforzar tras incidentes cuando corresponda. |
| Semanal | Revisar errores y alertas; verificar ejecución y accesibilidad de respaldos según estrategia acordada. Revisar errores y rebotes de correo. |
| Mensual | Revisar usuarios, permisos y dependencias; registrar cambios y remediaciones. |
| Antes de cada despliegue | Revisar cambios, dependencias, secretos, pruebas negativas, migraciones y reversión. |
| Trimestral | Revisar cuentas administrativas, ensayar recuperación y actualizar inventarios. |
| Anual o ante cambios | Revisar política, riesgos, responsables, proveedores, datos y acuerdos operativos. Mantener el refuerzo semestral de ciberseguridad. |

Continuidad y recuperación

Definir con Huella el RPO (pérdida máxima de datos tolerable) y el RTO (tiempo máximo objetivo de recuperación). Mantener copias protegidas y separadas del entorno, según el plan contratado; incluir información no cubierta por respaldos de base si existe. Probar restauración en un ambiente aislado, comprobar integridad y registrar tiempos reales. No declarar objetivos alcanzados sin un ensayo.

Criterios adicionales de conformidad

Antes de entregar: revisar el paquete libre de secretos; verificar el alcance de RBAC y RLS; comprobar gestión de sesiones, auditoría y tareas protegidas; conciliar las evidencias QA; definir responsables y plan de respaldo. Entregar inventario, procedimientos de incidentes y registros de aceptación. Los pendientes deben tener dueño y fecha; las decisiones no aprobadas se conservan como propuestas. Incorporar evidencia de verificación del correo y de capacitación inicial o registrar sus pendientes, responsables y fechas acordadas.

## 06 Fuentes y referencias

Fuentes del proyecto

[P1] HuellApp - DoD - Aceptacion y Entrega.docx: criterios CA-01 a CA-10, conformidad y traspaso. Documento de referencia visual y funcional aportado por el usuario.

[P2] resultados.txt, 25/11/2026; RESUMEN_INTEGRACION_VITEST (1).txt: 31 casos, comandos y alcance unitario. [P3] Dashboard_Playwright_HuellApp (1).xlsx, hoja Casos, e Informe_Playwright_HuellApp (1).docx: corrida con escrituras QA desactivadas.

[P4] HuellaApp_Resultados_QA-2026_11_29.xlsx: corte inspeccionado en la sesión y cambios solicitados. [P5] Presentación Final - Huellapp Capstone.pptx, lámina QA: declaración posterior de 90 aprobaciones. Son cortes distintos; no se suman como cobertura única.

[P6] Plan_Pruebas_HuellApp.docx e Informe_Estado_QA_HuellApp.docx, 27/10/2026: antecedentes de autenticación frente a autorización. No representan el estado final de diciembre.

[P7] HuellaApp(20261206-210802).zip: revisión estática de backend/app/core/security.py, main.py, middleware/request_id.py, api/audit.py, api/notification_dispatch.py; frontend/src/services/sessionPolicy.ts, pages/EstablecerPasswordPage.tsx; supabase/migrations y archivos de entorno. No se ejecutaron pruebas ni se accedió a producción.

Referencias técnicas oficiales — consulta 06/12/2026

[S1] Supabase: responsabilidad compartida

[S2] Supabase: claves API y privilegios

[S3] Supabase: seguridad por fila (RLS)

[S4] Supabase: verificación de JWT

[S5] Supabase: respaldos y recuperación

[S6] OWASP API Security Top 10 (2023): https://owasp.org/projects/api-security-project/

[S7] BCN, Ley 21.719: https://www.bcn.cl/leychile/navegar?idNorma=1209272

[S8] BCN, Ley 21.855 (23/11/2026): https://www.bcn.cl/leychile/navegar?idNorma=1230520

[S9] Brevo: autenticación del dominio (DKIM, DMARC y SPF) — Documentación oficial

[S10] Supabase: límites de Auth — Documentación oficial

[S10, complemento] Supabase: seguridad en producción y enlaces de Auth — Documentación oficial
