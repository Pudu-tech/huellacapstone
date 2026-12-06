<!-- Transcripción en Markdown del documento de referencia «Arquitectura_HuellApp.docx». La fuente oficial es el .docx. -->

Arquitectura de la solución HuellApp

Equipo desarrollador · Pudú Tech

Matías Eduardo Morales Inzulza  |  Jefe de proyecto

Felipe Ignacio Ferrada Pacheco  |  Ingeniero funcional

Ignacio Alonso Messina Luna  |  Líder de Desarrollo

Control de cambios

Fecha · Descripción del cambio · Responsable del cambio · Estado

27-10-2026 · Elaboración inicial del documento técnico. · Matías Morales · Borrador

30-11-2026 · Incorporación del modelo 4+1, actualización de las vistas, justificación tecnológica, seguridad, atributos de calidad, riesgos, continuidad y organización del informe. · Ignacio Alonso Messina Luna (Líder de Desarrollo) · Para revisión

Responsable técnico del proyecto: líder de desarrollo, Pudú Tech. La revisión documental no implica conformidad de Fundación Huella.

## 01 Propósito y alcance

HuellApp es una aplicación web para la planificación, coordinación y trazabilidad de las actividades de Fundación Huella. Centraliza antecedentes institucionales, programación, participación y asistencia para facilitar la operación de la Directiva, los Coordinadores y los Monitores.

Objetivo de la arquitectura

Separar las responsabilidades de presentación, aplicación y persistencia; resguardar el acceso a los datos según los permisos; y facilitar el mantenimiento de la solución mediante módulos con responsabilidades diferenciadas.

Alcance

Se describe la estructura de la aplicación, sus componentes, las interacciones en ejecución, el despliegue y los escenarios representativos. El ticket de salida y el reporte de espacios realizados asociado a este forman parte del alcance de aceptación, pero no se presentan como funcionalidades implementadas en esta descripción.

Actores y responsabilidades

| Perfil | Responsabilidad |
| --- | --- |
| SuperAdmin | Administración técnica autorizada; no corresponde a un participante operativo. |
| Directiva | Administración de información, planificación y seguimiento institucional según permisos. |
| Coordinador | Organización de instancias y monitores dentro del ámbito de los colegios asociados. |
| Monitor | Consulta de sus instancias, respuesta a invitaciones y registro de asistencia propia. |

Documentos complementarios

El documento de diagramas UML desarrolla los recorridos del sistema. El modelo de datos describe las entidades y restricciones de persistencia. El acta de constitución y los criterios de aceptación y entrega establecen los compromisos del proyecto.

## 02 Estilo arquitectónico y justificación

HuellApp utiliza una arquitectura web cliente-servidor en capas, con tres niveles lógicos y un servidor de aplicación monolítico modular. La interfaz web y la API se despliegan como componentes separados; la API concentra los módulos de negocio, y la persistencia e identidad se apoyan en servicios gestionados.

![Figura 1](diagramas/arquitectura_fig1.png)

Figura 1. Separación de responsabilidades de HuellApp.

| Decisión | Justificación y efecto |
| --- | --- |
| Aplicación web de página única (SPA) | Permite una interfaz responsiva, navegación por perfil y separación de la presentación respecto de la lógica de negocio. |
| API modular única | Reduce la complejidad de operación de un equipo pequeño. Los módulos comparten seguridad, reglas y datos; no requieren orquestar microservicios. |
| Base relacional gestionada | Permite mantener relaciones, restricciones e integridad transaccional en operaciones vinculadas a instancias y participantes. |
| Servicios gestionados de identidad y correo | Evita desarrollar infraestructura propia de autenticación y despacho. Introduce dependencia de disponibilidad y configuración de proveedores. |

### 02.1 Justificación de la arquitectura seleccionada

La arquitectura de HuellApp responde a las necesidades funcionales y técnicas de Fundación Huella, considerando el alcance del sistema, la organización de sus procesos, la seguridad de la información y la capacidad de desarrollo y mantenimiento del equipo.

La separación de responsabilidades facilita la modificación de la interfaz, la incorporación de funcionalidades en la API y la administración de los datos, manteniendo contratos de comunicación entre componentes.

El servidor de aplicación concentra las funcionalidades de HuellApp mediante módulos que responden a distintos ámbitos del negocio, tales como usuarios, colegios, coordinación, catálogo académico, instancias, participantes, asistencia, notificaciones y auditoría.

Esta organización permite mantener una estructura modular sin incorporar la complejidad operativa asociada a una arquitectura de microservicios, que requeriría administrar múltiples servicios independientes, mecanismos de comunicación distribuida y procesos de despliegue adicionales.

Asimismo, la utilización de servicios de infraestructura gestionados permite concentrar los esfuerzos de desarrollo en las funcionalidades propias de Fundación Huella, aprovechando capacidades existentes para la autenticación, persistencia de datos, alojamiento de la aplicación y envío de notificaciones.

### 02.2 Análisis de alternativas arquitectónicas

| Criterio | Monolito tradicional | Monolito modular | Microservicios |
| --- | --- | --- | --- |
| Organización | Aplicación centralizada | Aplicación centralizada con módulos diferenciados | Servicios independientes |
| Complejidad de implementación | Baja a media | Media | Alta |
| Complejidad operativa | Baja | Baja a media | Alta |
| Despliegue del backend | Único | Único | Independiente por servicio |
| Escalabilidad | General de la aplicación | General de la aplicación | Independiente por servicio |
| Mantenibilidad | Depende del acoplamiento interno | Favorecida por la separación modular | Requiere coordinación entre servicios |
| Consistencia de datos | Centralizada | Centralizada | Puede requerir mecanismos distribuidos |
| Adecuación a HuellApp | Posible, pero menos favorable si existe alto acoplamiento | Adecuada al alcance del proyecto | Mayor complejidad para el alcance actual |

La comparación es de carácter técnico y considera las características generales de cada enfoque; no corresponde a una medición de rendimiento ni a un registro histórico de evaluación.

Considerando las características de HuellApp, el enfoque monolítico modular resulta adecuado debido a que permite organizar las funcionalidades en módulos con responsabilidades diferenciadas, manteniendo un servidor de aplicación centralizado.

Esta alternativa facilita la gestión de las reglas de negocio, la autorización de usuarios y la consistencia de las operaciones sobre la base de datos, sin requerir mecanismos adicionales de comunicación y coordinación entre servicios distribuidos.

La arquitectura permite incorporar nuevas funcionalidades de manera incremental y evaluar la separación de determinados componentes en servicios independientes si las necesidades futuras lo justifican.

## 03 Justificación de las tecnologías seleccionadas

### 03.1 Criterios de selección tecnológica

La selección tecnológica de HuellApp se fundamenta en la necesidad de disponer de una aplicación web responsiva, mantenible, segura y económicamente viable, que permita centralizar la información operativa de Fundación Huella y facilitar su evolución.

Se seleccionaron tecnologías modernas y de uso extendido en el desarrollo de software, con documentación especializada y ecosistemas que favorecen su mantenimiento y evolución. La vigencia tecnológica y el acceso a herramientas sin costo inicial son criterios relevantes para el proyecto.

La selección consideró los siguientes criterios:

Vigencia tecnológica: utilización de tecnologías modernas y alineadas con las prácticas actuales de desarrollo de software.

Viabilidad económica: preferencia por herramientas de código abierto y plataformas que ofrecen planes gratuitos, cuyas capacidades resultan suficientes para las necesidades actuales de desarrollo y pruebas de HuellApp.

Mantenibilidad: utilización de tecnologías que faciliten la comprensión, modificación y continuidad del sistema por parte de otros equipos de desarrollo.

Escalabilidad: posibilidad de ampliar las capacidades de la solución conforme aumenten las necesidades operativas de Fundación Huella.

Seguridad: disponibilidad de mecanismos de autenticación, autorización, validación e integridad de la información.

Compatibilidad e integración: capacidad de integrar los componentes tecnológicos dentro de una arquitectura cliente-servidor en capas.

Documentación y comunidad: disponibilidad de recursos técnicos, documentación oficial y comunidades de desarrollo que faciliten la resolución de problemas.

La utilización de tecnologías de código abierto, junto con las modalidades gratuitas disponibles en plataformas como Supabase, Vercel, Brevo y GitHub, permitió reducir los costos iniciales de infraestructura y desarrollo. Estas modalidades son suficientes para las necesidades de desarrollo y pruebas abordadas por el equipo, dentro de sus límites y condiciones de uso.

Esta estrategia permite aprovechar servicios especializados y concentrar los esfuerzos del equipo en el desarrollo de las funcionalidades requeridas por Fundación Huella.

Sin embargo, la utilización de planes gratuitos durante el desarrollo no garantiza que la operación futura de HuellApp esté permanentemente exenta de costos. El crecimiento en la cantidad de usuarios, almacenamiento, solicitudes y notificaciones podría requerir la contratación de planes superiores, dependiendo de las necesidades de la fundación y de las condiciones comerciales de cada proveedor.

### 03.2 Ecosistema tecnológico de HuellApp

![Figura 2](diagramas/arquitectura_fig2.png)

Figura 2. Tecnologías utilizadas en HuellApp (vista de alto nivel).

El esquema agrupa las tecnologías por responsabilidad. La autenticación también se realiza directamente entre la interfaz web y Supabase Auth; Vercel, GitHub y Playwright apoyan el despliegue, el versionamiento y las pruebas, respectivamente. Las conexiones de esta figura son conceptuales y no representan todas las comunicaciones de ejecución.

### 03.3 Fundamentos técnicos por componente

Presentación. React facilita la composición de interfaces reutilizables; TypeScript aporta verificación estática de tipos; Vite agiliza el desarrollo y la compilación; React Router organiza la navegación de la aplicación.

Aplicación. Python favorece la legibilidad del código. FastAPI permite estructurar la API HTTP por módulos y Pydantic define y valida las estructuras de intercambio de datos.

Datos e identidad. PostgreSQL aporta relaciones, restricciones y transacciones. Supabase proporciona la infraestructura gestionada de datos y Supabase Auth administra identidades y sesiones, evitando implementar desde cero estas capacidades.

Infraestructura y calidad. Vercel facilita el despliegue; Brevo permite el envío de correos mediante un proveedor especializado. Git y GitHub mantienen el historial del desarrollo, mientras que Playwright apoya las pruebas funcionales de extremo a extremo. Estas herramientas de desarrollo y pruebas no son dependencias de ejecución de los usuarios finales.

## 04 Decisiones arquitectónicas

Las decisiones arquitectónicas de HuellApp consideran las necesidades operativas de Fundación Huella, los recursos disponibles, la seguridad de la información y la continuidad del sistema. A continuación, se describen las principales decisiones que sustentan la estructura de la solución.

### 04.1 Separación de responsabilidades

La interfaz, la lógica de negocio y la persistencia se organizan en niveles diferenciados, lo que favorece el mantenimiento y limita el impacto de cambios entre componentes.

### 04.2 Modularidad del servidor de aplicación

Los módulos funcionales de FastAPI comparten una unidad de despliegue. Esta organización mantiene responsabilidades diferenciadas sin la complejidad operativa de los microservicios.

### 04.3 Centralización de las reglas de negocio

La API centraliza las validaciones, los permisos y las operaciones protegidas, con el apoyo de restricciones y funciones de la base de datos. La interfaz no sustituye los controles del servidor.

### 04.4 Gestión de identidad y control de acceso

Supabase Auth gestiona las identidades y sesiones. HuellApp aplica roles, permisos y ámbitos de acceso para distinguir la autenticación de la autorización.

### 04.5 Integridad y trazabilidad de la información

PostgreSQL proporciona relaciones, restricciones y transacciones. La auditoría y la conservación de antecedentes históricos permiten revisar modificaciones y operaciones relevantes.

### 04.6 Utilización de servicios gestionados

Supabase, Vercel y Brevo reducen la administración directa de infraestructura y los costos iniciales. Su utilización implica considerar disponibilidad, límites y condiciones de servicio.

### 04.7 Procesamiento de notificaciones

Una cola persistida desacopla el despacho de correos de las operaciones principales. El registro de intentos permite dar seguimiento al procesamiento y a posibles fallas.

### 04.8 Evolución y continuidad tecnológica

La separación de responsabilidades facilita la incorporación incremental de funcionalidades. Las futuras modificaciones deben responder a necesidades verificables, sin introducir complejidad innecesaria.

## 05 Modelo de vistas 4+1

El modelo de vistas 4+1 de Philippe Kruchten (1995) organiza la descripción de una arquitectura en cuatro perspectivas complementarias y un conjunto de escenarios que las vincula. No modifica el estilo arquitectónico ni implica adoptar una tecnología adicional.

![Figura 3](diagramas/arquitectura_fig3.png)

Figura 3. Modelo de vistas 4+1 aplicado a HuellApp.

| Vista | Interés principal | Representación |
| --- | --- | --- |
| Lógica | Funcionalidades y conceptos del dominio. | Mapa de módulos y entidades. |
| Desarrollo | Organización estática y dependencias del software. | Diagrama de componentes. |
| Procesos | Interacciones, ejecución, transacciones y coordinación. | Flujos de ejecución y despacho. |
| Física | Distribución de componentes e infraestructura. | Diagrama de despliegue. |
| Escenarios (+1) | Necesidades de los usuarios y recorridos que integran las vistas. | Escenarios de uso y correspondencia con aceptación. |

Las vistas se describen a continuación de forma complementaria. Los diagramas son representaciones de alto nivel; no sustituyen el detalle de los módulos ni el modelo relacional.

## 06 Vista lógica

La vista lógica representa el dominio funcional. Una instancia organiza la programación y su contexto; las participaciones vinculan a los usuarios con dicha instancia. La respuesta a una invitación, la asistencia y el estado de la actividad son conceptos diferentes.

![Figura 4](diagramas/arquitectura_fig4.png)

Figura 4. Módulos funcionales y relaciones de dominio.

| Dominio | Responsabilidad |
| --- | --- |
| Identidad y acceso | Usuarios, roles, permisos y estado de habilitación. |
| Información institucional | Colegios, cursos asociados, contactos y coordinación por establecimiento. |
| Catálogo académico | Asignaturas, niveles y espacios de reflexión o encuentro. |
| Instancias y participación | Programación, contexto, participantes, estados y respuestas. |
| Asistencia | Registro individual, geolocalización y regularización autorizada. |
| Seguimiento | Historial, auditoría, consultas y exportaciones. |
| Notificaciones | Invitaciones, recordatorios y registro de intentos de despacho. |

## 07 Vista de desarrollo

La vista de desarrollo organiza los elementos de software en módulos. React, TypeScript, Vite y React Router estructuran la interfaz. FastAPI y Pydantic concentran los puntos de acceso de la API, validaciones y esquemas de intercambio. PostgreSQL conserva los datos y las funciones transaccionales.

![Figura 5](diagramas/arquitectura_fig5.png)

Figura 5. Organización de componentes y dependencias.

| Componente | Responsabilidad técnica |
| --- | --- |
| Presentación | Rutas, páginas, componentes, formularios y clientes de servicios. Incluye generación de exportaciones mediante bibliotecas PDF y Excel. |
| API y esquemas | Enrutadores por dominio, validación de solicitudes y respuestas, control de acceso y coordinación de operaciones. |
| Servicios transversales | Configuración, identidad, auditoría, notificaciones y geocodificación cuando se habilita. |
| Persistencia | Tablas, restricciones, índices, disparadores y funciones SQL. |

El servidor mantiene un único punto de entrada FastAPI. La modularidad es interna; los módulos no se presentan como servicios desplegados de manera independiente.

## 08 Vista de procesos

Autenticación y autorización

El navegador inicia sesión mediante Supabase Auth. Para consumir la API envía el token (JWT) de acceso en el encabezado Authorization. La API valida la identidad, el perfil activo y los permisos efectivos antes de ejecutar la operación. La protección de rutas de la interfaz no reemplaza esta validación.

Operaciones transaccionales y procesamiento diferido

Las operaciones críticas utilizan funciones SQL para coordinar cambios relacionados. El despacho de notificaciones se separa de la acción funcional mediante una cola persistida; las reservas y los registros de intentos permiten coordinar trabajos y reintentos. Esto no garantiza por sí solo la recepción del correo.

![Figura 6](diagramas/arquitectura_fig6.png)

Figura 6. Flujo de ejecución y procesamiento de notificaciones.

La concurrencia se controla mediante restricciones, validaciones de solapamiento y bloqueos transaccionales para las participaciones. La geocodificación textual de la asistencia puede complementar las coordenadas registradas cuando el proveedor está habilitado.

Evaluación del ciclo de vida

La base de datos contempla una tarea pg_cron cada 15 minutos para evaluar las instancias pendientes o confirmadas. Esta automatización es independiente del despacho de correos; su ejecución efectiva depende de la configuración del ambiente.

## 09 Vista física

La vista física muestra la distribución de la solución entre el navegador, Vercel, Supabase y el proveedor de correo. Representa la topología tecnológica, no una certificación de disponibilidad del ambiente productivo.

![Figura 7](diagramas/arquitectura_fig7.png)

Figura 7. Distribución de componentes de HuellApp.

| Nodo o servicio | Función |
| --- | --- |
| Navegador | Ejecuta la SPA, presenta la información y obtiene la sesión. |
| Vercel | Alojamiento de interfaz y API; ejecución programada de notificaciones según configuración. |
| Supabase | Identidad, persistencia PostgreSQL y acceso gestionado mediante API de datos. |
| Brevo | Proveedor de correo para avisos de participación y recordatorios configurados. |

Los ambientes se parametrizan mediante variables de entorno y orígenes CORS. Las claves privilegiadas se mantienen en el servidor. La estrategia de despliegue y los requisitos de operación se desarrollan en el capítulo 14.

## 10 Escenarios (+1)

Los escenarios vinculan las vistas anteriores mediante recorridos de usuario. Para su aceptación se debe comprobar el comportamiento de los perfiles que intervienen, incluyendo restricciones de acceso y persistencia de los cambios.

![Figura 8](diagramas/arquitectura_fig8.png)

Figura 8. Recorrido representativo de una instancia y su participación.

| Escenario | Interacción y resultado esperado | Criterio |
| --- | --- | --- |
| Acceso e invitación | Perfil autorizado crea e invita una cuenta; la persona completa la habilitación y accede a las funciones de su rol. | CA-01/02 |
| Planificación y participación | Perfil autorizado programa y asigna; participante consulta, acepta o rechaza; coordinación consulta la respuesta. | CA-03/04/05 |
| Asistencia | Participante registra asistencia; perfil autorizado consulta o regulariza según permisos. | CA-06/08 |
| Cierre por ticket | El envío del ticket debe permitir identificar el espacio realizado en el reporte. Capacidad pendiente de incorporación y validación. | CA-07/09 |
| Exportación | Consulta y descarga de programación y asistencia con filtros y permisos; requiere comprobación de aceptación. | CA-10 |

Por ejemplo, el escenario de programación articula las entidades Instancia y Participación (vista lógica), los formularios y enrutadores (desarrollo), la operación transaccional y el despacho diferido (procesos), y la comunicación entre navegador, API y Supabase (física). La correspondencia identifica criterios relacionados, no aprobación de la entrega.

## 11 Arquitectura de seguridad

La arquitectura de seguridad de HuellApp se fundamenta en la protección de la información, la gestión de identidades y el control de las operaciones que los usuarios pueden realizar dentro del sistema.

La solución incorpora mecanismos de seguridad en los distintos niveles de la arquitectura, diferenciando las responsabilidades de autenticación, autorización, validación y persistencia de la información.

### 11.1 Autenticación de usuarios

HuellApp utiliza Supabase Auth como servicio de gestión de identidades y autenticación. Este componente permite administrar las credenciales y sesiones de los usuarios sin almacenar directamente sus contraseñas en las tablas de negocio de la aplicación.

Una vez autenticado, el usuario obtiene un token de acceso que se utiliza para identificarlo en las solicitudes realizadas al servidor de aplicación.

El backend verifica la identidad del usuario, la vigencia de su acceso y las condiciones necesarias para autorizar las operaciones solicitadas.

### 11.2 Control de acceso basado en roles y permisos

La aplicación utiliza un modelo de control de acceso basado en roles, conocido como RBAC (Role-Based Access Control), complementado con permisos específicos y restricciones asociadas al ámbito de responsabilidad de cada usuario.

HuellApp contempla cuatro perfiles principales:

- Superadministrador: administración técnica del sistema.

- Directiva: administración y gestión operativa de Fundación Huella.

- Coordinador: gestión de actividades y participantes dentro de su ámbito de coordinación.

- Monitor: consulta de sus instancias, respuesta a participaciones y registro de asistencia.

La autorización de las operaciones se verifica en el backend. La visibilidad de los módulos y opciones en la interfaz constituye un mecanismo complementario de navegación, pero no reemplaza las validaciones de seguridad del servidor.

### 11.3 Seguridad de la comunicación

En los ambientes desplegados, la comunicación con los servicios se realiza mediante HTTPS. En desarrollo local puede utilizarse HTTP; esta configuración no debe trasladarse al ambiente de entrega.

Las solicitudes a los recursos protegidos de la API incorporan un token de acceso mediante el mecanismo Bearer Token.

El backend contempla la configuración de CORS (intercambio de recursos entre orígenes), que restringe las solicitudes entre orígenes efectuadas por navegadores. CORS no reemplaza la autenticación ni la autorización de la API.

### 11.4 Protección e integridad de los datos

La persistencia de información se realiza mediante PostgreSQL, utilizando mecanismos como claves primarias, claves foráneas, restricciones de integridad y funciones transaccionales para las operaciones que lo requieren.

Las operaciones de negocio se canalizan mediante el servidor de aplicación, donde se verifican los permisos y las reglas correspondientes antes de acceder o modificar la información.

La seguridad a nivel de filas (RLS, Row Level Security) complementa la protección de PostgreSQL. Las operaciones con credenciales privilegiadas pueden omitir estas políticas, por lo que deben aplicar controles de autorización explícitos en el backend.

### 11.5 Gestión de credenciales y configuración

Las credenciales privadas y los parámetros sensibles de configuración se administran mediante variables de entorno, separándolos del código fuente de la aplicación.

Las claves privadas de acceso a Supabase y las credenciales de los servicios externos deben permanecer exclusivamente en el entorno del servidor de aplicación.

Esta separación permite reducir el riesgo de exposición de información sensible y facilita la configuración de los distintos ambientes del sistema.

### 11.6 Auditoría y trazabilidad

HuellApp incorpora mecanismos de auditoría que permiten registrar determinadas operaciones realizadas por los usuarios, facilitando el seguimiento de las modificaciones y la revisión de eventos relevantes.

Asimismo, el sistema conserva antecedentes históricos asociados a las instancias y sus participantes, permitiendo mantener información sobre los cambios realizados durante su gestión.

Estos mecanismos contribuyen a la trazabilidad operativa y al análisis de eventuales incidencias.

### 11.7 Protección de datos personales

Debido a la naturaleza de las actividades de Fundación Huella, la aplicación administra información personal y registros asociados a la participación y asistencia de sus usuarios.

El acceso a esta información debe limitarse a los perfiles autorizados y a las finalidades operativas correspondientes.

Los registros de geolocalización asociados a la asistencia requieren especial consideración, pues contienen información vinculada a la ubicación de una persona. La ubicación informada por el dispositivo no acredita por sí sola la presencia física. Su acceso, tratamiento y conservación deben ajustarse a las necesidades institucionales y a las disposiciones aplicables en materia de protección de datos personales.

### 11.8 Consideraciones de seguridad operativa

La seguridad de HuellApp no depende exclusivamente de su arquitectura de software, sino también de la correcta configuración y administración de los servicios utilizados.

Por esta razón, la continuidad operativa requiere mantener protegidas las credenciales, administrar adecuadamente los permisos, actualizar las dependencias tecnológicas y verificar periódicamente los mecanismos de acceso y autorización del sistema.

## 12 Atributos de calidad

Los atributos de calidad describen las propiedades que la arquitectura favorece y los aspectos que deben comprobarse durante su validación. No constituyen compromisos de rendimiento ni niveles de servicio medidos.

### 12.1 Mantenibilidad y evolución

La separación entre interfaz, API y datos, junto con la organización modular del backend, permite localizar responsabilidades y desarrollar cambios de forma incremental. La documentación de interfaces, el historial de Git y las pruebas de regresión apoyan la continuidad técnica.

### 12.2 Seguridad, integridad y trazabilidad

La autorización en el servidor, las restricciones y las operaciones transaccionales de PostgreSQL protegen la consistencia de los registros. El historial de instancias, la auditoría y los intentos de notificación permiten revisar eventos relevantes. La seguridad se desarrolla en el capítulo 11.

### 12.3 Rendimiento y escalabilidad

El procesamiento diferido de notificaciones separa el despacho de correos del flujo principal. La API y la base de datos deben evaluarse frente al crecimiento de usuarios, registros y solicitudes; si se identifican cuellos de botella, corresponde analizar consultas, recursos y límites del proveedor. No se establecen tiempos de respuesta ni capacidad máxima sin mediciones.

### 12.4 Disponibilidad y confiabilidad

El uso de servicios gestionados reduce la administración directa de infraestructura, pero la disponibilidad depende de cada proveedor y de la configuración de los ambientes. Las transacciones y el registro de intentos apoyan la recuperación frente a determinadas fallas; no se garantiza alta disponibilidad ni recuperación automática de todos los componentes.

### 12.5 Usabilidad y compatibilidad

La aplicación web responsiva permite presentar la información desde distintos tamaños de pantalla y centraliza el acceso a las funcionalidades según el perfil. La compatibilidad de los navegadores y la experiencia de uso deben comprobarse, especialmente en el registro de asistencia y la geolocalización.

### 12.6 Verificación de la calidad

Las pruebas de extremo a extremo complementan las verificaciones del servidor y de la persistencia. La aprobación de cada flujo debe sustentarse en los resultados registrados para el ambiente y la entrega correspondientes. La existencia de una implementación no equivale a su aceptación por Fundación Huella.

## 13 Riesgos y limitaciones arquitectónicas

Los siguientes riesgos derivan de las características de la solución. Las medidas descritas corresponden a consideraciones para el desarrollo, la operación y el traspaso; no se presentan como controles ya ejecutados o certificados.

### 13.1 Dependencia de servicios externos

La disponibilidad de Vercel, Supabase y Brevo, sus condiciones de uso y los límites de sus planes pueden afectar la operación. Se requiere revisar los consumos y acordar con Fundación Huella los titulares, responsables y eventuales costos de los servicios.

### 13.2 Capacidad y crecimiento

El servidor de aplicación concentra los módulos de negocio y la persistencia es compartida. Un aumento de la demanda puede requerir ajustes de consultas, capacidad de procesamiento o planes de servicio. La necesidad de separar módulos en servicios independientes deberá sustentarse en mediciones y requerimientos reales.

### 13.3 Seguridad y privacidad

Una configuración incorrecta de permisos o credenciales puede permitir accesos indebidos. Corresponde comprobar la autorización por rol y ámbito, limitar los accesos administrativos y definir el tratamiento y conservación de datos personales, en particular los registros de ubicación.

### 13.4 Integridad y continuidad de los datos

La evolución del esquema requiere aplicar cambios de forma ordenada y evaluar sus dependencias. Antes de operar en un ambiente de entrega se debe acordar un procedimiento de respaldo y recuperación, junto con la verificación de las operaciones críticas y su trazabilidad.

### 13.5 Alcance pendiente de aceptación

El ticket de salida y el reporte de espacios realizados asociado a este forman parte de los criterios de aceptación y requieren incorporación y validación conforme al alcance acordado. La confirmación de una participación, la asistencia y el cierre mediante ticket son registros distintos. Las exportaciones y los avisos requieren su correspondiente comprobación funcional.

## 14 Estrategia de despliegue y continuidad operativa

La estrategia de despliegue de HuellApp utiliza Vercel para los componentes de aplicación, Supabase para identidad y persistencia y Brevo para el correo. La puesta en marcha requiere configurar y comprobar estos servicios en el ambiente acordado.

### 14.1 Ambientes y configuración

El ambiente local permite desarrollar y ejecutar pruebas; el despliegue de desarrollo compartido permite revisar los cambios integrados. Para la entrega se debe identificar el ambiente autorizado, su configuración y los accesos correspondientes. No se presupone que exista un ambiente productivo independiente ni que una URL de desarrollo constituya una entrega aceptada.

### 14.2 Preparación y despliegue

El proceso contempla compilar la interfaz web, preparar el servidor de aplicación y revisar la compatibilidad de la estructura de datos. Las variables de entorno, los orígenes CORS, las URL de autenticación y las credenciales de los proveedores deben configurarse según el ambiente, manteniendo las claves privadas fuera del cliente web. Se deben comprobar los flujos de acceso y operaciones críticas antes de la puesta en marcha.

### 14.3 Operación y recuperación

Previo al traspaso corresponde definir los titulares de las cuentas, los responsables de administración, la gestión de accesos y los procedimientos de respaldo y recuperación. Se debe comprobar la ejecución de las tareas programadas y del despacho de notificaciones cuando estén habilitados, sin asumir que los trabajos configurados se ejecutan correctamente por el solo hecho de existir.

### 14.4 Traspaso y soporte

La entrega contempla la aplicación, el código fuente, la documentación y los accesos acordados. Conforme al acta de constitución, el soporte correctivo previsto es de tres meses desde la firma de conformidad. La administración posterior, los costos de servicios externos y las nuevas funcionalidades se sujetan a los acuerdos correspondientes con Fundación Huella.

## 15 Conclusión

HuellApp adopta una arquitectura web cliente-servidor en capas, con tres niveles lógicos y un servidor de aplicación monolítico modular. Esta estructura permite separar la presentación, las reglas de negocio y la persistencia, manteniendo una solución proporcional al alcance del proyecto y a los recursos del equipo.

La combinación de tecnologías de código abierto y servicios gestionados permite aprovechar capacidades especializadas de autenticación, almacenamiento, despliegue y correo, reduciendo los costos iniciales y la carga de administración de infraestructura. Los límites y las condiciones de dichos servicios deben considerarse para la continuidad operativa.

El modelo de vistas 4+1 permite comprender la arquitectura desde su organización funcional, estructura de software, comportamiento en ejecución, distribución física y escenarios de uso. Estas perspectivas complementan los documentos UML y de modelo de datos, y facilitan la comprensión técnica del sistema durante su entrega y mantenimiento.

La aceptación de la solución requiere verificar los flujos comprometidos, las reglas de acceso, la persistencia de los datos y la configuración del ambiente de entrega. Las capacidades pendientes y las necesidades de evolución deben abordarse conforme a los criterios de aceptación y acuerdos con Fundación Huella.
