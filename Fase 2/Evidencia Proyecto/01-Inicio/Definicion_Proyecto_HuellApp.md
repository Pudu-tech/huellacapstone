# Definición del proyecto HuellApp

Documento de proyecto para revisión • 6 de diciembre de 2026 · Duoc UC  |  Versión 1.0  |  Uso interno

## 00 Control de cambios

| Fecha | Versión | Descripción | Estado |
| --- | --- | --- | --- |
| 27-10-2026 | 0.1 | Borrador inicial: problema, objetivos, alcance, interesados, límites e hitos. | Borrador |
| 06-12-2026 | 1.0 | Alineación con el Acta de Constitución V2.0 y el DoD de aceptación y entrega: objetivos vinculados a CA-01..CA-10, entregables, regla de conformidad y fuentes. Formato Pudú Tech. | Para revisión |

Este documento fija una base común sobre qué se entregará a Fundación Huella y cómo se reconocerá su cumplimiento. La entrega funcional se compromete para **diciembre de 2026**, sin fijar todavía un día específico (Acta de Constitución V2.0).

## 01 Problema y contexto

Fundación Huella coordina espacios de reflexión con colegios y monitores. La información distribuida entre planillas, mensajería y documentos dificulta saber qué se programó, quién participará y qué ocurrió después. La solución debe conservar la relación entre actividad, personas y registros, para reducir consultas dispersas y facilitar el seguimiento.

### Propósito

Desarrollar e implementar una aplicación web para Fundación Huella que apoye la planificación, coordinación, registro y seguimiento de sus espacios de reflexión y actividades. HuellApp centraliza la información operativa y facilita el trabajo de la Directiva, los Coordinadores y los Monitores, con trazabilidad desde la planificación hasta el cierre mediante el ticket de salida.

### Objetivos y criterios de aceptación

Cada objetivo se verifica con los criterios del documento **HuellApp - DoD - Aceptación y Entrega**.

| Objetivo | Resultado esperado | Criterios DoD |
| --- | --- | --- |
| OE-01 | Centralizar usuarios, colegios, cursos y contactos, con acceso según el perfil. | CA-01, CA-02 |
| OE-02 | Planificar y coordinar espacios, asignar participantes y registrar sus respuestas. | CA-03, CA-04, CA-05 |
| OE-03 | Respaldar la ejecución mediante el registro de asistencia y el ticket de salida. La ubicación informada es un complemento y no acredita por sí sola la presencia. | CA-06, CA-07 |
| OE-04 | Apoyar el seguimiento con reportes de asistencias y de espacios realizados, exportaciones y auditoría. | CA-08, CA-09, CA-10 |
| OE-05 | Entregar y validar una aplicación funcional y documentada en diciembre de 2026. | Entregables, conformidad y firma (DoD §02–§04) |

> Un espacio se considera realizado cuando se envía su ticket de salida y HuellApp muestra el estado «Enviado». La confirmación de una participación, la asistencia y el cierre por ticket son registros distintos.

## 02 Alcance de la entrega

- Gestión de usuarios y accesos según roles: creación, invitación y habilitación de cuentas.
- Administración de colegios, cursos y contactos necesaria para organizar las actividades.
- Planificación de espacios de reflexión y actividades, con asignación de participantes y registro de sus respuestas.
- Consulta de la programación propia: fecha, hora, ubicación y detalle.
- Registro de asistencia asociado al participante y al espacio.
- Ticket de salida para registrar el espacio realizado.
- Reportes de asistencias y de espacios realizados; exportación de programación y asistencia en PDF y Excel (.xlsx), respetando filtros y permisos.
- Registros de auditoría de operaciones relevantes.

Según la Arquitectura (§13.5), el ticket de salida y el reporte de espacios realizados aún requieren incorporación y validación. El formato descargable de los reportes figura como «por confirmar» en el DoD §03, aunque CA-10 exige PDF y Excel; debe resolverse con Huella.

### Entregables

| Entregable | Cómo se verifica su recepción |
| --- | --- |
| Aplicación web y accesos | Versión identificada disponible en el ambiente acordado; cuentas que permiten recorrer las funciones de cada perfil. |
| Resumen de validación | Versión revisada, resultado de cada criterio y observaciones pendientes. |
| Material de uso y traspaso | Guías, código fuente, documentación técnica y accesos; responsables de cuentas y servicios identificados. |
| Acta de entrega y conformidad | Versión recibida, entregables y observaciones acordadas. Su firma inicia los tres meses de soporte correctivo. |

## 03 Interesados y responsabilidades

| Participante | Rol | Responsabilidad principal |
| --- | --- | --- |
| Matías Eduardo Morales Inzulza | Jefe de proyecto | Coordinar alcance, planificación, documentación y seguimiento de evidencias. |
| Felipe Ignacio Ferrada Pacheco | Ingeniero funcional | Canalizar la comunicación con Huella, aclarar y priorizar necesidades y revisar el valor funcional. |
| Ignacio Alonso Messina Luna | Líder de Desarrollo | Coordinar decisiones técnicas, desarrollo, integración y corrección de defectos. |
| Isadora Roos Pizarro | Directora Ejecutiva, Fundación Huella | Representar a la fundación en la validación del alcance y firmar la conformidad. |

Pudú Tech es el nombre del equipo y no una empresa constituida. Los informes de 2025 asignaban a Matías el rol de Scrum Master; los cargos vigentes son los de la presentación final del proyecto.

## 04 Límites y continuidad

La aplicación móvil nativa, la integración completa con e-learning, la gamificación y la analítica avanzada quedan para ampliaciones posteriores. WhatsApp no se presume contratado ni incluido. Cada ampliación requerirá un acuerdo con alcance, plazos, criterios y costos.

El desarrollo no considera honorarios a Huella; los costos de servicios externos se acuerdan por separado. Huella recibe una licencia de uso no exclusiva, gratuita y de duración indefinida, y Pudú Tech conserva los derechos patrimoniales. Se incluye soporte correctivo durante **tres meses desde la firma del acta de entrega y conformidad**; no incorpora nuevas funcionalidades.

### Fases e hitos

| Fase | Referencia temporal |
| --- | --- |
| Definición y planificación | Actualización de acuerdos (Acta V2.0, 20/10/2026). |
| Desarrollo e integración | Octubre y noviembre de 2026. |
| Pruebas y ajustes | Noviembre de 2026 (Informe consolidado de pruebas). |
| Validación y puesta en marcha | Diciembre de 2026. |
| Entrega y traspaso | Diciembre de 2026; día por confirmar. |

## 05 Aceptación de la entrega

La revisión recorre una misma actividad de principio a fin con cuentas de cada perfil. Cada criterio CA-01 a CA-10 se registra como **Cumple, No cumple o Pendiente de verificar**, junto con el resultado observado.

- Si un problema impide completar un flujo comprometido o permite acceder a información fuera de los permisos, se corrige y se vuelve a probar antes de la firma.
- Las demás observaciones pueden quedar en el acta si Huella acepta expresamente su tratamiento, con responsable y plazo.

### Pendientes de validación

- Fijar el día de entrega dentro de diciembre de 2026.
- Incorporar y validar el ticket de salida y el reporte de espacios realizados (CA-07, CA-09).
- Confirmar el formato de exportación de reportes (CA-10 frente a DoD §03).
- Definir titulares y costos de los servicios externos para la operación.

### Documentos de referencia

- Acta de Constitución HuellApp V2.0 (01-Inicio).
- HuellApp - DoD - Aceptación y Entrega (01-Inicio).
- Arquitectura de la solución HuellApp (05-Diseno) y Modelo de datos (12-Modelo-de-Datos).
- Política de seguridad y riesgos e Informe consolidado de pruebas (06-Calidad).
