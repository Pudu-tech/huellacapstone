# Sprint Backlog de HuellApp

Sprint Backlog reconstruido desde actas • 6 de diciembre de 2026 · Duoc UC  |  Versión 1.0  |  Uso interno

## 01 Propósito y criterio de reconstrucción

Este documento consolida el **Sprint Backlog** de HuellApp a partir de las actas de reunión del equipo Pudú Tech y de Fundación Huella. Cada sprint agrupa los compromisos registrados entre dos revisiones con evidencia escrita, indica quién los asumió y qué estado consta en las fuentes.

Los sprints se **reconstruyen de forma retrospectiva**: las actas no usaron siempre la palabra «sprint» ni registraron capacidad o duración formal. Por eso cada período se delimita por las reuniones de revisión documentadas y no se agregan tareas, fechas o resultados que no aparezcan en una fuente.

### Estados utilizados

| Estado | Significado |
| --- | --- |
| Hecho con evidencia | Existe un documento, reporte o registro que muestra el resultado. |
| Desarrollado, pendiente de QA | El resultado existe, pero su propia documentación declara pruebas o integración pendientes. |
| En curso | Un acta posterior informa avance, sin registro de cierre. |
| Comprometido | El acta asigna la tarea; no hay registro posterior de su cierre. |
| Postergado | Se acordó dejarlo fuera del sprint o de la primera entrega. |

### Fuentes

| Ref. | Documento | Fecha |
| --- | --- | --- |
| [A1] | Acta de reunión Kick Off (N° 001) | Registrada como 10/04/2021* |
| [A2] | Acta de reunión técnica N° 002 | 06/06/2025 |
| [A3] | Acta de reunión técnica | 13/06/2025 |
| [A4] | Acta de reunión técnica | 12/07/2025 |
| [A5] | Acta de reunión técnica (Teams) | 19/07/2025 |
| [A6] | Acta de reunión técnica — incorporación de Ignacio Messina | 21/07/2025 |
| [A7] | Presentación «Reunión de avances y acuerdos» (HuellApp_Propuesta) y evidencia | 20/10/2026 |
| [A8] | Acta de revisión del segundo incremento (con Fundación Huella) | 03/11/2026 |
| [A9] | Correcciones HuellApp (documento de observaciones de Huella) | 03/11/2026 |
| [A10] | Acta de revisión interna de requerimientos | 03/11/2026 |
| [A11] | Acta de avance y revisión de mejoras ACT-2026-11-12 | 12/11/2026 |
| [A12] | Acta de revisión de la presentación final con el profesor Daniel Carrasco | 14/11/2026 |
| [E1] | Incrementos INC-01, INC-02 e INC-03 (exportación de usuarios, instancias y asistencia) | 15/11/2026 |
| [E2] | Informe consolidado de pruebas de HuellApp (06-Calidad) | 06/12/2026 |

> * El acta de Kick Off registra el año 2021. Por su contenido y por las actas siguientes corresponde al inicio del proyecto en 2025; la fecha debe corregirse en el original.

### Resumen de sprints

| Sprint | Período | Objetivo | Cierre / revisión |
| --- | --- | --- | --- |
| S0 | Abr – jul 2025 | Levantar y validar requerimientos; definir metodología, roles y plan. | Entrevista con monitores y coordinadores (28/07/2025) [A6] |
| S1 | Hasta 20/10/2026 | Primer incremento funcional: acceso, usuarios, actividades y confirmación. | Reunión de avances y prueba guiada con Directiva [A7] |
| S2 | 21/10 – 03/11/2026 | Segundo incremento: respuesta a asignaciones por web y correo. | Product Review del segundo incremento [A8] |
| S3 | 04/11 – 18/11/2026 | Ajustes solicitados por Huella, exportaciones y documentos de entrega. | Revisión con Huella prevista para el 18/11/2026 [A10, A11] |
| S4 | 19/11 – 07/12/2026 | Pruebas, consolidación de evidencias y preparación de la defensa. | Entrega académica del 07/12/2026 [A11] |

## 02 Sprint 0 — Levantamiento de requerimientos

**Objetivo.** Comprender la operación de Fundación Huella, confirmar las necesidades con sus usuarios y preparar la base metodológica del proyecto. **Equipo.** Felipe Ferrada (Ingeniero funcional), Matías Morales (Jefe de proyecto) e Ignacio Messina (Líder de Desarrollo, desde el 21/07/2025). En la nomenclatura Scrum de 2025, Felipe actuó como Ingeniero funcional y Matías como Scrum Master.

**Decisiones del sprint.** Se adopta Scrum por la familiaridad del equipo con sus herramientas [A2]; se fijan una reunión de inicio de mes y otra intermedia [A2]; el backlog se priorizará con MoSCoW [A3]; se confirman como requisitos inamovibles la aplicación móvil, las notificaciones y el acceso a calendario [A3].

| ID | Elemento del sprint | Responsable | Estado registrado | Origen y evidencia |
| --- | --- | --- | --- | --- |
| S0-01 | Definir objetivos, actores y requerimientos generales con Huella (Kick Off). | Felipe y Matías | Hecho con evidencia | Acta Kick Off con objetivos, actores y lista priorizada [A1] |
| S0-02 | Esquematizar las fases del proyecto en la Carta Gantt. | Felipe Ferrada | Hecho con evidencia | Tarea en [A2]; Carta Gantt en Fase 1 |
| S0-03 | Diseñar el cuestionario Form para monitores y coordinadores. | Matías Morales | En curso | Asignado en [A2]; «casi completo» en [A3]; finalización reasignada en [A4] |
| S0-04 | Confirmar fecha de lanzamiento del cuestionario con Lili. | Matías Morales | Comprometido | [A3]; plazo antes del 15/06/2025 |
| S0-05 | Definir fecha del focus group y disponibilidad presencial con Huella. | Felipe Ferrada | Hecho con evidencia | [A2]; entrevista fijada para el 28/07/2025 en [A6] |
| S0-06 | Estructurar y priorizar el backlog con MoSCoW. | Felipe Ferrada | Comprometido | [A3]; plazo antes del 04/07/2025 |
| S0-07 | Documentar requerimientos funcionales y no funcionales (seguridad, usuarios simultáneos, estabilidad). | Felipe Ferrada | Comprometido | [A4]; estructura del informe definida en [A5] |
| S0-08 | Redactar el guion de la entrevista (rompehielos, semáforo de procesos, priorización con puntos). | Matías Morales | Comprometido | [A5]; plazo domingo 20/07/2025 |
| S0-09 | Coordinar con Lili la fecha y convocatoria de la entrevista (10–20 personas). | Felipe Ferrada | Hecho con evidencia | [A5]; fecha confirmada en [A6] |
| S0-10 | Integrar a Ignacio Messina al equipo (accesos, documentos, rol). | Felipe y Matías | Hecho con evidencia | Reunión de bienvenida del 21/07/2025 [A6] |
| S0-11 | Registrar las reuniones con Tactiq y mantener actas. | Felipe y Matías | Hecho con evidencia | [A2], [A5]; actas N° 001 a 006 |

> Fuera del sprint: la evaluación de frameworks (React para la interfaz; Node.js u otra opción para el backend) quedó para la fase de análisis [A6].

## 03 Sprint 1 — Primer incremento funcional

**Objetivo.** Entregar a Huella un primer recorrido operable de la aplicación web, desde la incorporación de un monitor hasta la confirmación de su participación. El sprint culmina en la reunión del 20/10/2026, que retoma el trabajo tras la revisión del mockup del 12/05/2026 [A7].

| ID | Elemento del sprint | Responsable | Estado registrado | Origen y evidencia |
| --- | --- | --- | --- | --- |
| S1-01 | Incorporar un monitor: la Directiva completa sus datos, define el rol y se envía la invitación. | Pudú Tech | Hecho con evidencia | Recorrido demostrado en [A7] |
| S1-02 | Establecer el acceso: la persona invitada abre el enlace y define su contraseña. | Pudú Tech | Hecho con evidencia | Recorrido demostrado en [A7] |
| S1-03 | Organizar una actividad con fecha, horario, lugar y participantes. | Pudú Tech | Hecho con evidencia | Recorrido demostrado en [A7] |
| S1-04 | Confirmar participación: el monitor responde y la Directiva consulta la respuesta. | Pudú Tech | Hecho con evidencia | Recorrido demostrado en [A7] |
| S1-05 | Consultar próximas actividades con su horario y lugar desde el perfil Monitor. | Pudú Tech | Hecho con evidencia | Recorrido demostrado en [A7] |
| S1-06 | Ejecutar la prueba guiada con la usuaria de Directiva. | Pudú Tech | Hecho con evidencia | Lámina 10 y evidencia fotográfica [A7] |
| S1-07 | Presentar a firma el Definition of Done, el alcance actualizado y el acta de la reunión. | Matías Morales | Comprometido | Lámina 12 [A7]; firma pendiente según [A11] |

> Las responsabilidades individuales de S1-01 a S1-06 no constan en la presentación [A7]; se registran a nombre del equipo. Las issues #1 a #15 del repositorio de desarrollo cubren la base de usuarios, autenticación y colegios de este incremento.

## 04 Sprint 2 — Segundo incremento

**Objetivo.** Completar la respuesta de los monitores a sus asignaciones y presentar el segundo incremento a Fundación Huella. **Revisión.** 03/11/2026, con Isadora Roos, Matías Morales y Felipe Ferrada [A8].

| ID | Elemento del sprint | Responsable | Estado registrado | Origen y evidencia |
| --- | --- | --- | --- | --- |
| S2-01 | Permitir responder a las asignaciones desde la aplicación web y desde el correo. | Pudú Tech | Hecho con evidencia | Informado y mostrado en [A8] |
| S2-02 | Diseñar el carrusel de la interfaz. | Felipe Ferrada | En curso | Mostrado en [A8]; requiere cinco fotografías de Huella |
| S2-03 | Presentar el incremento y recoger observaciones por perfil. | Matías y Felipe | Hecho con evidencia | [A8] y documento de correcciones [A9] |
| S2-04 | Enviar el acta de constitución y el documento de confidencialidad. | Matías Morales | Hecho con evidencia | [A8]; envío del 04/11/2026 citado en [A11] |

### Resultado de la revisión

Isadora valoró el avance y entregó observaciones para los perfiles Monitor, Coordinador y Directiva [A9]. Quedaron por definir el ticket de salida, la encuesta de línea base, el acompañamiento y el uso de WhatsApp como canal de recordatorios [A8]. Estas observaciones forman la entrada del Sprint 3.

## 05 Sprint 3 — Ajustes solicitados por Huella

**Objetivo.** Adaptar la aplicación al lenguaje y la operación de Huella, priorizando los cambios simples de interfaz y reservando tiempo para verificar los flujos [A10]. La exportación de reportes quedó inicialmente al final de la prioridad [A10] y se incorporó a la primera entrega el 12/11/2026 (D-08) [A11].

### Planificación interna (03/11/2026)

| ID | Elemento del sprint | Responsable | Estado registrado | Origen y evidencia |
| --- | --- | --- | --- | --- |
| S3-01 | Ajustes de interfaz: tarjetas, navegación, «Tema» y tipos de participación. | Felipe Ferrada | En curso | [A10]; avance informado el 12/11 [A11] |
| S3-02 | Consolidar y registrar las tareas en GitHub; coordinar consultas a Huella; enviar propuesta de ticket de salida. | Matías Morales | Comprometido | [A10] |
| S3-03 | Preparar el cuadro de costos y condiciones de WhatsApp. | Ignacio Messina | Comprometido | [A10]; fecha por confirmar |
| S3-04 | Preparar el material de la presentación Capstone. | Matías Morales | Hecho con evidencia | [A10]; material revisado el 14/11 [A12] |
| S3-05 | Probar las correcciones con cuentas por perfil y preparar la demostración. | Pudú Tech | Hecho con evidencia | [A10]; pruebas de caja negra del 14/11 al 24/11 [E2] |

### Compromisos con Huella (12/11/2026)

| ID | Elemento del sprint | Responsable | Estado registrado | Origen y evidencia |
| --- | --- | --- | --- | --- |
| T-01 | Cambiar los nombres del panel principal y «Asignaciones» por «Instancias Huella». | Pudú Tech (Matías) | En curso | [A11]; plazo semana del 16/11 |
| T-02 | Distinguir y filtrar por tipo de participación (monitor / acompañante). | Pudú Tech | Comprometido | D-04 y D-07 [A11] |
| T-03 | Ajustar vinculaciones y permisos por colegio, coordinador y monitor. | Pudú Tech | Comprometido | D-05 [A11]; issue #61 pendiente según [E1] |
| T-04 | Eliminar el campo sala de los formularios. | Pudú Tech (Ignacio) | Comprometido | D-06 [A11] |
| T-05 | Evaluar y presentar una alternativa para seleccionar varios participantes. | Matías Morales | Comprometido | [A11] |
| T-06 | Registrar en el backlog los filtros por colegio, curso, monitor y coordinador. | Ignacio Messina | Hecho con evidencia | Registro declarado en la reunión [A11] |
| T-07 | Exportar el listado filtrado a PDF y Excel. | Matías Morales | Desarrollado, pendiente de QA | INC-01, INC-02 e INC-03 del 15/11; cambios locales sin commit al documentarse [E1] |
| T-08 | Reenviar la documentación con espacio de firma. | Matías Morales | Comprometido | [A11] |
| T-10 | Entregar código, manual técnico y orientación sobre arquitectura. | Pudú Tech | Comprometido | Al cierre y entrega formal [A11] |
| T-11 | Dejar cuentas y accesos de los servicios bajo control de Huella. | Pudú Tech y Huella | Comprometido | [A11] |
| T-12 | Proponer el nombre del correo destinado a los servicios. | Ignacio Messina | Comprometido | [A11] |
| T-13 | Elaborar el acta de la reunión del 12/11/2026. | Matías Morales | Hecho con evidencia | Acta ACT-2026-11-12 [A11] |

> T-09 (firma de documentos) corresponde a Fundación Huella y no forma parte del backlog del equipo.

### Elementos postergados

| Elemento | Decisión | Fuente |
| --- | --- | --- |
| Carga de fotografías, justificativos y documentos | Postergado; requiere evaluar almacenamiento y servicios (D-02). | [A10], [A11] |
| Integración con Google Calendar | Fuera de la primera entrega (D-03). | [A10], [A11] |
| WhatsApp para recordatorios | Sujeto a evaluación de costos y decisión de Huella. | [A8], [A10] |
| Encuesta de línea base, seguimiento mensual y pagos | Ampliación futura. | [A9], [A10] |
| Alerta de asignaciones simultáneas a un monitor | Propuesta sin plazo. | [A11] |

## 06 Sprint 4 — Pruebas y cierre académico

**Objetivo.** Probar los módulos antes de la entrega académica del 07/12/2026, consolidar las evidencias y preparar la defensa. La decisión D-01 prioriza un producto completo y probado dentro del alcance de la primera entrega [A11].

| ID | Elemento del sprint | Responsable | Estado registrado | Origen y evidencia |
| --- | --- | --- | --- | --- |
| S4-01 | Ejecutar las pruebas manuales por perfil sobre Vercel (rama develop). | Matías Morales | Hecho con evidencia | 37 de 37 aprobadas; 8 variantes CB38 aprobadas en repetición (06/12/2026) [E2] |
| S4-02 | Integrar Vitest y crear las primeras pruebas unitarias del frontend. | Felipe Ferrada | Hecho con evidencia | 31 de 31 aprobadas el 25/11/2026; rama Test/Vitest/Felipe [E2] |
| S4-03 | Ejecutar la suite de extremo a extremo con Playwright. | Pudú Tech | Hecho con evidencia | 22 de 22 aprobadas; 11 con escrituras aprobadas en repetición [E2] |
| S4-04 | Registrar y tratar los hallazgos de QA. | Pudú Tech | En curso | 13 hallazgos: 9 cerrados y 4 abiertos de usabilidad [E2] |
| S4-05 | Adjuntar la evidencia de las repeticiones (Playwright con escrituras y CB38). | Pudú Tech | Comprometido | Marcada «por adjuntar» en el libro QA [E2] |
| S4-06 | Actualizar el Plan de pruebas según el informe consolidado (90 de 90). | Matías Morales | Hecho con evidencia | Plan de pruebas v1.0 (06/12/2026) |
| P-01 | Reorganizar el relato de la presentación en problema, solución y valor. | Pudú Tech | Comprometido | [A12] |
| P-02 | Preparar el recorrido de demostración o video. | Pudú Tech | Comprometido | [A12] |
| P-03 | Revisar el esquema de arquitectura y los servicios utilizados. | Pudú Tech | Comprometido | [A12] |
| P-04 | Preparar respuestas sobre seguridad, costos y alcance. | Pudú Tech | Comprometido | [A12]; política de seguridad v2.1 en 06-Calidad |
| P-05 | Distribuir los bloques de la exposición y ensayar juntos. | Pudú Tech | Comprometido | [A12] |
| P-06 | Coordinar una nueva revisión con el profesor Daniel Carrasco. | Pudú Tech | Comprometido | [A12]; fecha tentativa 21/11/2026 |

> Las acciones P-01 a P-06 surgen como propuestas de la reunión del 14/11/2026; el acta indica que su asignación y fechas debían definirse dentro del equipo [A12].

## 07 Pendientes para mantener el backlog

- Registrar en GitHub Projects el sprint de cada issue y vincular su evidencia de cierre, para que el estado no dependa solo de las actas.
- Actualizar los estados «Comprometido» y «En curso» cuando exista un registro de cierre (commit, acta, prueba o conformidad de Huella).
- Corregir la fecha del acta de Kick Off y completar la nómina y responsables individuales de la reunión del 20/10/2026.
- Registrar la revisión del 18/11/2026 y la retrospectiva de cada sprint, si se realizaron, en el mismo formato de acta.
