# Modelo de datos de HuellApp

Consolidado de los artefactos del modelo de datos de HuellApp, la aplicación web de Pudú Tech para Fundación Huella. El documento principal es [Modelo_Datos_HuellApp.docx](Modelo_Datos_HuellApp.docx): versión 1.1, actualizada el 30/11/2026 por Ignacio Messina (Líder de Desarrollo) y en estado *Para revisión*.

## Contenido de la carpeta

| Archivo | Descripción |
| --- | --- |
| [Modelo_Datos_HuellApp.docx](Modelo_Datos_HuellApp.docx) | Documento técnico con el modelo conceptual, lógico y físico, el diccionario de datos, las reglas de negocio y la seguridad. |
| [diagramas/01_modelo_conceptual.png](diagramas/01_modelo_conceptual.png) | Figura 1. Modelo conceptual del dominio. |
| [diagramas/02_acceso_institucion.png](diagramas/02_acceso_institucion.png) | Figura 2. Acceso, territorio y coordinación. |
| [diagramas/03_contexto_academico.png](diagramas/03_contexto_academico.png) | Figura 3. Contexto escolar y catálogo académico. |
| [diagramas/04_planificacion_ejecucion.png](diagramas/04_planificacion_ejecucion.png) | Figura 4. Instancias, participación y asistencia. |
| [diagramas/05_notificaciones_auditoria.png](diagramas/05_notificaciones_auditoria.png) | Figura 5. Notificaciones y auditoría. |

### Artefactos relacionados en el repositorio

| Archivo | Relación |
| --- | --- |
| [05-Diseno/Arquitectura_HuellApp.docx](../05-Diseno/Arquitectura_HuellApp.docx) | Arquitectura de la solución (vistas 4+1). |
| [Fase 2/Grupal/Esquema_public_supabase.png](../../Grupal/Esquema_public_supabase.png) | Captura del esquema `public` en Supabase. |
| [Fase 2/Grupal/Esquema_auth_supabase.png](../../Grupal/Esquema_auth_supabase.png) | Captura del esquema `auth` administrado por Supabase. |

## Enfoque

| Nivel | Qué representa |
| --- | --- |
| Conceptual | Entidades del negocio y sus relaciones, sin depender de la tecnología. |
| Lógico | Entidades relacionales, asociaciones, cardinalidades y claves. |
| Físico | Tablas de PostgreSQL en Supabase, tipos, restricciones y persistencia. |

El modelo tiene **31 tablas de aplicación** en el esquema `public`. Las tablas internas de Supabase Auth y Storage no se cuentan. Algunos nombres físicos difieren del lenguaje funcional:

- Una **instancia** (actividad planificada) se guarda en `asignaciones`.
- Una **asignatura** se guarda en `ramos`.
- Un **curso** es un grupo escolar concreto (`cursos_colegio`).
- La **asistencia** se registra por cada participación, no por la actividad completa.

## Modelo conceptual

![Modelo conceptual](diagramas/01_modelo_conceptual.png)

El modelo distingue la organización institucional, el contexto académico, la planificación y el registro de ejecución. Los perfiles autorizados organizan instancias, y cada participante tiene su propia respuesta y asistencia. Un contacto del colegio no es por sí mismo un usuario de la aplicación.

## Modelo lógico

### Acceso e institución

![Acceso e institución](diagramas/02_acceso_institucion.png)

- `rol_permiso` relaciona roles y permisos en una relación N:M.
- `usuario_colegio` vincula a un coordinador con uno o más colegios.
- `coordinador_monitor_colegio` vincula coordinador, monitor y colegio. La combinación es única y el coordinador y el monitor deben ser personas distintas.
- `contactos_colegio`: un colegio tiene muchos contactos.
- El perfil de `usuarios` se enlaza con Supabase Auth mediante el identificador de usuario. El registro histórico puede conservarse aunque se elimine la identidad de autenticación.

### Contexto académico

![Contexto académico](diagramas/03_contexto_academico.png)

- `cursos_colegio` identifica un grupo por colegio, nivel, sección y año.
- `ramo_nivel` es la relación N:M entre asignaturas y niveles, con clave primaria compuesta.
- `espacios_reflexion` y `espacios_encuentro` pertenecen a una asignatura.

### Planificación y ejecución

![Planificación y ejecución](diagramas/04_planificacion_ejecucion.png)

- Una asignación tiene muchas participaciones (`asignacion_participantes`).
- Cada participación tiene a lo más una asistencia (`asistencias_asignacion`, con FK única).
- `asignacion_contactos` vincula instancias con contactos y `historial_asignacion` guarda los eventos de cada instancia.
- Si un colegio tiene un solo coordinador activo, la instancia se le asigna automáticamente. Si tiene varios, hay que definir el responsable.

### Notificaciones y auditoría

![Notificaciones y auditoría](diagramas/05_notificaciones_auditoria.png)

Las tablas forman la cadena `notificaciones` → `notificacion_envios` (por canal) → `notificacion_intentos`. `audit_logs` registra el actor, la acción, la entidad y los cambios de cada operación. Que un intento quede procesado no garantiza que el destinatario recibió el mensaje.

## Modelo físico: inventario de tablas

| Módulo | Tablas | N.º |
| --- | --- | --- |
| Acceso y permisos | roles, permisos, rol_permiso, usuarios | 4 |
| Institución y territorio | tipos_dependencia, regiones, comunas, colegios | 4 |
| Coordinación y contactos | usuario_colegio, coordinador_monitor_colegio, contactos_colegio, asignacion_contactos | 4 |
| Cursos y catálogo académico | niveles_curso, cursos_colegio, ramos, ramo_nivel, espacios_reflexion, espacios_encuentro, salas\* | 7 |
| Instancias | tipos_actividad, estados_asignacion, asignaciones, historial_asignacion | 4 |
| Participación y asistencia | tipos_participacion, estados_participacion, asignacion_participantes, asistencias_asignacion | 4 |
| Notificaciones | notificaciones, notificacion_envios, notificacion_intentos | 3 |
| Auditoría | audit_logs | 1 |
| **Total** | | **31** |

\* `salas` se mantiene solo por las referencias históricas y no se usa en instancias nuevas.

La mayoría de las tablas usa identificadores UUID. Las fechas con zona horaria usan `timestamptz` y los registros de auditoría usan `jsonb`.

## Diccionario de datos (núcleo)

| Tabla | Atributos representativos | Finalidad |
| --- | --- | --- |
| usuarios | id (PK), rut, email, rol_id (FK), activo, deleted_at | Perfil y estado de la cuenta |
| colegios | id (PK), rbd, nombre, comuna_id, region_id (FK) | Establecimiento |
| cursos_colegio | id (PK), colegio_id, nivel_curso_id (FK), seccion, anio | Grupo escolar |
| ramo_nivel | ramo_id, nivel_curso_id (PK/FK) | Asignatura por nivel |
| asignaciones | id (PK), tipo_actividad_id, estado_id, coordinador_id (FK), fecha, hora_inicio, hora_fin | Planificación y estado |
| asignacion_participantes | id (PK), asignacion_id, usuario_id, tipo_participacion_id, estado_participacion_id (FK), invitacion_version | Vínculo, respuesta e invitación |
| asistencias_asignacion | id (PK), asignacion_participante_id (FK/UQ), estado, latitud, longitud, fecha_geolocalizacion | Asistencia y ubicación informada |
| audit_logs | id (PK), action, entity_type, old_values, new_values (jsonb), request_id | Trazabilidad |

## Reglas de negocio

| Tipo de actividad | Contexto requerido | Restricciones |
| --- | --- | --- |
| Espacio de reflexión | Colegio, curso, asignatura y espacio de reflexión | Sin espacio de encuentro ni lugar libre |
| Espacio de encuentro | Colegio, curso, asignatura y espacio de encuentro | Sin espacio de reflexión ni lugar libre |
| Reunión | Colegio; curso opcional | Sin asignatura, espacios ni lugar libre |
| Capacitación / evento de casa central | Lugar | Sin contexto escolar ni académico |

Cada entidad tiene sus propios estados, que cambian por separado:

| Ciclo | Estados |
| --- | --- |
| Instancia | PENDIENTE, CONFIRMADA, REALIZADA, CANCELADA, NO_REALIZADA |
| Participación | PENDIENTE, ACEPTADA, RECHAZADA |
| Asistencia | PENDIENTE, PRESENTE, AUSENTE, JUSTIFICADA |
| Tipo de participación | MONITOR, ACOMPANAMIENTO (RELATOR y OBSERVADOR quedan como históricos inactivos) |

**Cierre automático** (hora de Chile, America/Santiago):

- Si la instancia terminó y tiene al menos una asistencia PRESENTE, pasa a REALIZADA.
- Si pasan 24 horas desde el término sin ninguna asistencia PRESENTE, pasa a NO_REALIZADA.
- La regla no se aplica a instancias CANCELADA.

Además, el sistema valida que un participante activo no tenga dos instancias con horarios superpuestos.

## Integridad y seguridad

| Mecanismo | Aplicación |
| --- | --- |
| Integridad referencial | Claves foráneas entre datos maestros, asignaciones, participantes y registros dependientes |
| Unicidad | RUT y correo de usuarios no eliminados, vínculos de coordinación, una participación activa por usuario e instancia, una asistencia por participación |
| Atomicidad | Funciones SQL (RPC) que agrupan las operaciones críticas y la verificación de permisos |
| Autorización | La API valida identidad, rol, permiso y ámbito; PostgreSQL aplica RLS y restringe la ejecución de funciones |
| Eliminación lógica | Estado y marcas de eliminación que preservan el historial |

El esquema evoluciona mediante migraciones SQL ordenadas en el repositorio [Desarrollo_HuellApp](https://github.com/Pudu-tech/Desarrollo_HuellApp).

## Pendientes del modelo

- El **ticket de salida** está en el alcance de entrega, pero todavía no existe como entidad física.
- Falta definir la política de conservación, respaldo, restauración y eliminación definitiva con Fundación Huella.
- El documento describe el diseño. No reemplaza verificar las estructuras aplicadas en cada ambiente.
- El documento está *Para revisión*: no implica conformidad de Fundación Huella.
