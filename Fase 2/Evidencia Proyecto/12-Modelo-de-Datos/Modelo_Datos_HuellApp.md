<!-- Transcripción en Markdown del documento de referencia «Modelo_Datos_HuellApp.docx». La fuente oficial es el .docx. -->

Documento técnico para revisión • 30 de noviembre de 2026 Fundación Huella Modelo de datosde HuellApp Matías Morales · Felipe Ferrada · Ignacio Messina Proyecto de título de Ingeniería en Informática Duoc UC  \|  Versión 1.1  \|  Uso interno

## 00 Control de cambios

| Fecha | Descripción del cambio | Responsable | Estado |
| --- | --- | --- | --- |
| 27-10-2026 | Elaboración inicial del documento técnico. | No consignado | Borrador |
| 30-11-2026 | Actualización del diseño conceptual, lógico y físico; incorporación de relaciones, reglas y diccionario de datos principales. | Ignacio Alonso Messina Luna, Líder de Desarrollo | Para revisión |
| 06-12-2026 | Aplicación del formato documental de Pudú Tech, sin cambios de contenido. | Matías Eduardo Morales Inzulza, Jefe de proyecto | Para revisión |

Equipo desarrollador. Matías Eduardo Morales Inzulza (Jefe de proyecto), Felipe Ignacio Ferrada Pacheco (Ingeniero funcional) e Ignacio Alonso Messina Luna (Líder de Desarrollo).

Responsable técnico del proyecto: líder de desarrollo, Pudú Tech. La revisión documental no implica conformidad de Fundación Huella.

## 01 Propósito y alcance

El modelo de datos de HuellApp organiza la información necesaria para la gestión de usuarios, colegios, coordinación, catálogo académico, programación de instancias, participación, asistencia, notificaciones y seguimiento. Su objetivo es mantener datos consistentes, relacionables y trazables durante el ciclo operativo.

Enfoque de modelamiento

| Nivel | Descripción |
| --- | --- |
| Conceptual | Entidades del negocio y relaciones generales, independientes de la tecnología. |
| Lógico | Entidades relacionales, asociaciones, cardinalidades y claves representativas. |
| Físico | Tablas PostgreSQL, tipos de datos, restricciones y mecanismos de persistencia. |

Alcance y nomenclatura

El modelo se organiza en 31 tablas de aplicación del esquema público, sin contar estructuras administradas por Supabase Auth o Storage. Los identificadores físicos se conservan en su forma técnica, incluso cuando su nombre difiere de la denominación funcional. Los diagramas se concentran en las relaciones de dominio; omiten claves auxiliares de auditoría. La notación 1:N representa una relación de uno a muchos, sin expresar por sí sola la obligatoriedad mínima; las condiciones de nulabilidad y negocio se precisan en el texto.

Una instancia es una actividad planificada y se almacena en asignaciones. Una asignatura se representa físicamente mediante ramos; un curso corresponde a un grupo escolar concreto. La asistencia corresponde a una participación individual y no a la actividad completa.

Límite del modelo

El ticket de salida forma parte del alcance de entrega, pero no se incorpora como entidad física implementada. Salas se conserva como estructura histórica, sin uso en nuevas instancias. El modelo describe el diseño de aplicación y no sustituye la comprobación de las estructuras efectivamente aplicadas en un ambiente.

## 02 Modelo conceptual

El modelo conceptual distingue la organización institucional, el contexto académico, la planificación y el registro de ejecución. Los perfiles autorizados organizan instancias; cada participante mantiene su propia respuesta y asistencia.

Figura 1. Modelo conceptual del dominio de HuellApp.

Distinciones relevantes

Colegio y curso identifican el contexto escolar; asignatura y espacio identifican el contenido académico. El contacto institucional no constituye por sí mismo un usuario de la aplicación. La participación relaciona una persona usuaria con una instancia y conserva su respuesta. El historial y las notificaciones son registros complementarios, no sustitutos de la información de planificación.

## 03 Modelo lógico: acceso e institución

La estructura de acceso relaciona usuarios con roles y estos con permisos. La organización institucional vincula colegios con catálogos territoriales, contactos y relaciones de coordinación. Las asociaciones permiten delimitar el ámbito operativo del Coordinador.

Figura 2. Relaciones principales de acceso, territorio y coordinación.

| Relación | Cardinalidad y regla |
| --- | --- |
| rol_permiso | Cada vínculo refiere a un rol y un permiso; un rol puede tener varios permisos y un permiso pertenecer a varios roles. |
| usuario_colegio | Asocia un usuario y un colegio. Un coordinador puede estar asociado a varios colegios. |
| coordinador_monitor_colegio | Asocia un coordinador, un monitor y un colegio. La combinación es única; ambos usuarios deben ser distintos. |
| contactos_colegio | Un colegio puede tener varios contactos. Cada contacto corresponde a un colegio. |

La relación del perfil con la identidad de Supabase Auth es lógica mediante el identificador de usuario. El registro histórico del perfil puede conservarse aunque la identidad de autenticación sea eliminada.

## 04 Modelo lógico: contexto académico

El contexto escolar y el catálogo académico representan conceptos distintos. Los cursos pertenecen a colegios y a niveles; las asignaturas se relacionan con niveles a través de ramo_nivel y pueden contener espacios de reflexión o encuentro.

Figura 3. Relaciones del contexto escolar y catálogo académico.

| Entidad | Regla principal |
| --- | --- |
| cursos_colegio | Grupo escolar identificado por colegio, nivel, sección y año. |
| ramo_nivel | Relación muchos a muchos entre asignaturas y niveles, con clave primaria compuesta. |
| espacios_reflexion / espacios_encuentro | Cada espacio pertenece a una asignatura. Las referencias de la instancia deben corresponder a la asignatura seleccionada. |
| asignaciones | El contexto escolar y académico es obligatorio, opcional o no aplicable según el tipo de actividad. |

La columna de nivel directo en ramos se conserva por compatibilidad; la relación vigente se administra mediante ramo_nivel. La estructura histórica de salas se omite del diagrama operativo.

## 05 Modelo lógico: planificación y ejecución

La instancia contiene la programación, el tipo, el estado y, cuando corresponde, el coordinador responsable. Los participantes y los contactos se relacionan con la instancia mediante entidades independientes.

Figura 4. Relaciones de instancias, participación y asistencia.

| Relación | Cardinalidad y alcance |
| --- | --- |
| Asignación – participación | Una instancia puede tener múltiples registros de participación; cada participación refiere a una instancia y un usuario. |
| Participación – asistencia | La clave foránea única admite a lo más una asistencia por participación; el flujo de creación inicializa el registro correspondiente. |
| Asignación – contacto | La tabla asignacion_contactos vincula instancias y contactos, evitando duplicar el mismo vínculo. |
| Asignación – historial | Una instancia puede conservar múltiples eventos de historial. |

Las referencias al coordinador responsable y al contexto escolar pueden ser nulas en los casos previstos por el tipo de actividad o por registros históricos. En un colegio con un único coordinador activo, la instancia lo asigna automáticamente; si hay varios, debe resolverse el responsable. Si crea la instancia un Coordinador, debe ser él mismo y contar con los vínculos de coordinación exigidos. Los diagramas no representan todas las reglas de obligatoriedad.

## 06 Modelo lógico: notificaciones y auditoría

Las notificaciones registran el aviso para un destinatario. Los envíos representan el procesamiento por canal y los intentos conservan el detalle de las ejecuciones. La auditoría registra acciones transversales de la aplicación.

Figura 5. Relaciones de notificaciones y auditoría.

| Entidad | Responsabilidad |
| --- | --- |
| notificaciones | Destinatario, aviso, referencia al evento, participación, vigencia e identificación de invitación cuando aplica. |
| notificacion_envios | Canal, estado de despacho, cantidad de intentos, próximo intento y reserva de procesamiento. |
| notificacion_intentos | Registra inicio, término, estado y antecedentes del intento de envío. |
| audit_logs | Actor, acción, entidad, cambios y contexto de la solicitud. La referencia genérica a una entidad no es una clave foránea universal. |

Un intento procesado no equivale necesariamente a la recepción del mensaje por parte de su destinatario.

## 07 Modelo físico: inventario de tablas

PostgreSQL en Supabase almacena las 31 tablas del modelo de aplicación. El siguiente inventario agrupa los nombres físicos por responsabilidad funcional; no incluye tablas internas de identidad o almacenamiento.

| Módulo | Tablas | N.º |
| --- | --- | --- |
| Acceso y permisos | roles, permisos, rol_permiso, usuarios | 4 |
| Institución y territorio | tipos_dependencia, regiones, comunas, colegios | 4 |
| Coordinación y contactos | usuario_colegio, coordinador_monitor_colegio, contactos_colegio, asignacion_contactos | 4 |
| Cursos y catálogo académico | niveles_curso, cursos_colegio, ramos, ramo_nivel, espacios_reflexion, espacios_encuentro, salas* | 7 |
| Instancias | tipos_actividad, estados_asignacion, asignaciones, historial_asignacion | 4 |
| Participación y asistencia | tipos_participacion, estados_participacion, asignacion_participantes, asistencias_asignacion | 4 |
| Notificaciones | notificaciones, notificacion_envios, notificacion_intentos | 3 |
| Auditoría | audit_logs | 1 |
| Total | Tablas de aplicación | 31 |

* salas se conserva para mantener referencias históricas, no para la planificación de nuevas instancias.

Convenciones físicas

La mayoría de las entidades utiliza identificadores UUID. Se emplean fechas, horas, marcas temporales con zona horaria, texto, valores booleanos y tipos numéricos según la naturaleza del dato. Las claves foráneas, índices únicos y restricciones permiten mantener consistencia entre entidades.

## 08 Diccionario de datos principales

Diccionario de atributos seleccionados del núcleo de operación. PK: clave primaria; FK: clave foránea; UQ: restricción de unicidad. Se presentan campos representativos, no un catálogo exhaustivo de columnas.

| Tabla | Atributos y tipos representativos | Finalidad |
| --- | --- | --- |
| usuarios | id (UUID, PK); rut, email (varchar); rol_id (UUID, FK); activo (boolean); deleted_at (timestamptz) | Perfil y estado de la cuenta. |
| colegios | id (UUID, PK); rbd, nombre (varchar); comuna_id, region_id (UUID, FK) | Información del establecimiento. |
| cursos_colegio | id (UUID, PK); colegio_id, nivel_curso_id (UUID, FK); seccion (varchar); anio (integer) | Grupo escolar concreto. |
| ramo_nivel | ramo_id, nivel_curso_id (UUID, PK/FK) | Asignatura vinculada a nivel. |
| asignaciones | id (UUID, PK); tipo_actividad_id, estado_id, coordinador_id (UUID, FK); fecha (date); hora_inicio, hora_fin (time) | Planificación y estado. |
| asignacion_participantes | id (UUID, PK); asignacion_id, usuario_id, tipo_participacion_id, estado_participacion_id (UUID, FK); invitacion_version (UUID) | Vínculo, respuesta e invitación. |
| asistencias_asignacion | id (UUID, PK); asignacion_participante_id (UUID, FK/UQ); estado (varchar); latitud, longitud (numeric); fecha_geolocalizacion (timestamptz) | Asistencia y ubicación informada. |
| audit_logs | id (UUID, PK); action, entity_type (varchar); old_values, new_values (jsonb); request_id (UUID) | Trazabilidad transversal. |

Los catálogos, relaciones auxiliares y registros de control complementan estos atributos. Los nombres físicos se preservan para facilitar su identificación técnica.

## 09 Reglas de negocio e integridad

Contexto según tipo de actividad

| Tipo | Contexto requerido | Restricciones |
| --- | --- | --- |
| Espacio de reflexión | Colegio, curso, asignatura y espacio de reflexión. | No utiliza espacio de encuentro ni lugar libre. |
| Espacio de encuentro | Colegio, curso, asignatura y espacio de encuentro. | No utiliza espacio de reflexión ni lugar libre. |
| Reunión | Colegio; curso opcional. | No admite asignatura, espacios ni lugar libre. |
| Capacitación / evento de casa central | Lugar. | No admite contexto escolar ni académico. |

Participación, asistencia y estados

Los estados de instancia incluyen PENDIENTE, CONFIRMADA, REALIZADA, CANCELADA y NO_REALIZADA. La participación puede estar PENDIENTE, ACEPTADA o RECHAZADA. La asistencia utiliza PENDIENTE, PRESENTE, AUSENTE y JUSTIFICADA. Son ciclos independientes.

Las nuevas participaciones utilizan MONITOR y ACOMPANAMIENTO; RELATOR y OBSERVADOR se conservan como valores históricos inactivos. El solapamiento de horarios se valida respecto de los participantes activos. La edición integral de una instancia NO_REALIZADA se trata como corrección administrativa, sin reabrirla ni reenviar invitaciones automáticamente; CANCELADA permanece cerrada a edición normal.

La evaluación automática del estado operativo utiliza la fecha y hora de término en horario de Chile (America/Santiago). Si la instancia terminó y existe al menos una asistencia PRESENTE, puede pasar a REALIZADA; si transcurren 24 horas desde el término sin ninguna asistencia PRESENTE, pasa a NO_REALIZADA. Esta regla no se aplica a instancias CANCELADA ni revierte automáticamente los estados de cierre. El criterio de aceptación de cierre por ticket de salida es distinto; no se declara implementado el reporte de espacios realizados por ticket.

## 10 Seguridad, conservación y evolución

Integridad y seguridad

| Mecanismo | Aplicación |
| --- | --- |
| Integridad referencial | Claves foráneas para datos maestros, asignaciones, participantes y registros dependientes. |
| Unicidad | RUT y correo de usuarios no eliminados; vínculos de coordinación y contactos; participación activa por usuario e instancia; asistencia única por participación. |
| Atomicidad | Funciones SQL agrupan operaciones críticas y verificaciones de permisos, evitando cambios parciales dentro de la transacción. |
| Autorización | Validación de identidad, rol, permiso y ámbito en la API. PostgreSQL utiliza seguridad a nivel de fila (RLS) y las funciones críticas restringen ejecución a roles autorizados; las operaciones privilegiadas requieren controles explícitos. |
| Eliminación lógica | Preserva historial mediante estado y marcas de eliminación; en usuarios puede eliminarse la identidad de autenticación sin eliminar el registro histórico de aplicación. |

Protección de información y evolución

Los datos personales de usuarios y contactos, coordenadas de asistencia y registros de auditoría requieren acceso restringido. La geolocalización respalda la ubicación informada por el dispositivo, pero no prueba de forma infalible la presencia física. La política de conservación, respaldos, restauración y eliminación definitiva debe definirse con los responsables de operación.

El esquema se mantiene mediante migraciones SQL ordenadas. Antes de aplicar cambios a un ambiente se deben considerar las dependencias, el historial aplicado y la preservación de los datos. La entidad de ticket de salida deberá definirse e incorporarse con sus restricciones y reglas de acceso una vez completado su diseño.

## 11 Referencias

Documentación del proyecto

- Pudú Tech. Acta de constitución del proyecto HuellApp.

- Pudú Tech. Definition of Done de HuellApp: criterios de aceptación y entrega.

- Pudú Tech. Arquitectura de la solución HuellApp.

- Pudú Tech. Diagramas de análisis y diseño de HuellApp.

- Pudú Tech. README de HuellApp.

Glosario

| Término | Significado |
| --- | --- |
| PK | Clave primaria; identifica de forma única un registro. |
| FK | Clave foránea; referencia un registro de otra entidad. |
| UQ | Unicidad; evita duplicidades bajo las condiciones establecidas. |
| UUID | Identificador universal único. |
| RPC | Llamada a una función remota; en HuellApp permite ejecutar funciones SQL. |
| timestamptz | Marca temporal PostgreSQL con zona horaria. |
| jsonb | Tipo PostgreSQL para almacenar estructuras JSON. |
