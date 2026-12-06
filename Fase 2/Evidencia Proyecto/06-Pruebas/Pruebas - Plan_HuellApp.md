# Plan de pruebas de HuellApp

Plan de pruebas actualizado • 6 de diciembre de 2026 · Duoc UC  |  Versión 1.0  |  Uso interno

## 00 Control de cambios

| Fecha | Versión | Descripción | Estado |
| --- | --- | --- | --- |
| 27-10-2026 | 0.1 | Borrador inicial: niveles, criterios de entrada, recorridos y pruebas negativas. | Borrador |
| 06-12-2026 | 1.0 | Actualización según el Informe consolidado de pruebas: estrategia en tres capas, herramientas, casos ejecutados, hallazgos y criterios de salida. Formato Pudú Tech. | Para revisión |

## 01 Propósito y alcance

El plan organiza la comprobación de HuellApp sobre versiones identificadas. Define qué se prueba, con qué herramienta, en qué ambiente y con qué criterio se da por aprobado. Sus resultados se consolidan en el **Informe consolidado de pruebas de HuellApp** (06-Calidad) y su registro operativo es el libro QA de Evidencias_Pruebas.

El alcance cubre el frontend React y TypeScript, la API FastAPI, Supabase Auth y PostgreSQL, y el despliegue en Vercel. Los casos se vinculan con requisitos e issues sin sobrescribir resultados históricos.

### Estrategia en tres capas

| Capa | Tipo de prueba | Herramienta y ambiente | Qué verifica |
| --- | --- | --- | --- |
| 1. Código | Unitarias | Vitest 5.1.2 en Node, sin navegador ni Supabase | Reglas de lógica: roles, ordenación por fechas y catálogos. |
| 2. Flujo | Extremo a extremo e integración | Playwright en Microsoft Edge, con Vite y la API local | Recorridos de usuario, sesiones, permisos por rol y escrituras en la base QA. |
| 3. Sistema publicado | Manuales (caja negra) | Libro QA sobre Vercel, rama develop | La versión publicada tal como la usará la Fundación, por perfil. |

Los **permisos por rol y rutas** se prueban en las tres capas por ser el riesgo más crítico. Cada riesgo se prueba donde aparece: en el código, en el flujo y en la versión publicada.

### Niveles complementarios

| Nivel | Qué comprobar | Registro |
| --- | --- | --- |
| Revisión estática | Requisitos, permisos, migraciones y configuración declarada. | Archivo y commit; no cuenta como prueba ejecutada. |
| Validación con usuarios | Lenguaje, secuencia y adecuación al trabajo de Huella. | Acta con observación, decisión y responsable. |
| Regresión | Funciones afectadas tras una corrección o cambio. | Versión corregida, resultado y evidencia de repetición. |

## 02 Preparación y criterios de entrada

- Fijar el commit de frontend y backend, la URL del despliegue y la versión de migraciones.
- Preparar cuentas de prueba por rol (Directiva, Coordinador, Monitor) con dominio pudutech.cl, datos ficticios y actividades con horarios libres.
- Para Playwright con escrituras: base QA aislada, TEST_QA_WRITES habilitado, notificaciones a destinatarios reales desactivadas y registros preparados para INS-22 y ASI-04.
- Verificar que la sesión de cada perfil esté vigente antes de las pruebas automatizadas de rutas (lección de CB38).
- No usar información personal real ni contraseñas o tokens en capturas y planillas.

### Ejecución

| Capa | Comando o procedimiento | Resultado registrado |
| --- | --- | --- |
| Vitest | Desde frontend: npm run test:run (una vez) o npm run test:txt (exporta reporte) | frontend/.vitest/resultados.txt |
| Playwright | Suite frontend/e2e según frontend/e2e/README.md | frontend/playwright-report/index.html |
| Manuales | Seguir los pasos del libro QA por escenario y perfil | Fila con resultado, evidencia, fecha, ejecutor y versiones |

## 03 Casos de prueba

### Capa 1: Vitest (31 casos)

| Función | Casos | Qué comprueba |
| --- | --- | --- |
| isRoleCode | 11 | Roles válidos y rechazo de códigos vacíos, alterados, en minúsculas o con espacios. |
| dateSortValue | 7 | Fechas, zonas horarias y valores ausentes o inválidos. |
| sortList | 6 | Orden en español, orden natural, vacíos al final y estabilidad. |
| ordenarPorFecha | 4 | Orden por fecha y hora, empates y listas vacías. |
| colegiosDisponibles | 3 | Exclusión de colegios inactivos o eliminados. |

### Capa 2: Playwright (22 casos)

| Módulo | Casos | Identificadores |
| --- | --- | --- |
| Autenticación | 6 | Formulario, AUT-01, AUT-02, AUT-04, AUT-05, limpieza de sesión |
| Roles y permisos | 5 | ROL-02, ROL-03, ROL-04, ROL-06, ROL-07 |
| Instancias | 5 | INS-01, INS-14, INS-15, INS-21, INS-22 |
| Participantes | 2 | PAR-02, PAR-05 |
| Colegios, asistencia, panel del monitor, auditoría | 4 | COL-01, ASI-04, MON-01, AUD-04 |

### Capa 3: manuales en Vercel (37 ejecuciones)

| Escenario | Flujo | Ejecuciones |
| --- | --- | --- |
| CB01 – CB04 | Inicio de sesión, credenciales inválidas, usuario inactivo, cierre de sesión | 11 |
| CB12 – CB15 | Colegios, cursos, contactos y catálogo académico | 12 |
| CB16 | Creación de instancias por tipo y por Coordinador | 6 |
| CB38 | Acceso directo a rutas restringidas por perfil | 8 |

### Pruebas negativas obligatorias

Credenciales inválidas y perfiles inactivos; consultas sin sesión y con rol insuficiente; acceso a registros de otro usuario; duplicados; campos inválidos; respuestas fuera de plazo; edición concurrente; rechazo y reconfirmación; denegación de GPS y errores de proveedor. Para autorización de la API, una URL abierta sin token prueba la ausencia de autenticación, no el permiso de un Monitor autenticado.

## 04 Resultados vigentes

Al 6 de diciembre de 2026 se registran **90 de 90 pruebas aprobadas, 0 fallidas y 0 pendientes**. El 100 % es la tasa de aprobación, no la cobertura de código.

| Capa | Aprob. | Total | Fallas | Observación |
| --- | --- | --- | --- | --- |
| Vitest | 31 | 31 | 0 | Corrida del 25/11/2026, 463 ms. |
| Playwright | 22 | 22 | 0 | 11 en la primera corrida; 11 con escrituras en la repetición. |
| Manuales en Vercel | 37 | 37 | 0 | 29 manuales; 8 variantes CB38 aprobadas en la repetición. |
| **Total** | **90** | **90** | **0** |  |

> Las repeticiones de los 19 casos (11 de Playwright y 8 de CB38) son un resultado informado por el equipo; su evidencia está por adjuntar.

### Hallazgos

El libro QA registra 13 hallazgos: 9 cerrados (8 variantes CB38 y CB04-16) y **4 abiertos de usabilidad**: instancia sin espacio asociado, formato de fecha mm/dd/yyyy, instancia con fecha pasada sin confirmaciones y detalle de asignación sin asignatura.

## 05 Registro, defectos y criterios de salida

### Estados de una prueba

| Estado | Requisito de registro |
| --- | --- |
| Aprobado | Resultado observado, evidencia, fecha, responsable, rol, entorno y versiones. |
| Fallido | Vincula el hallazgo y conserva el comportamiento observado. |
| Bloqueado | Identifica la causa (dato, sesión, dependencia) y la siguiente acción. |
| Pendiente | No hay resultado de ejecución registrado. |

Cada hallazgo se cierra solo con una nueva ejecución o con una referencia explícita a un caso aprobado equivalente. La gravedad se decide por impacto y no se deduce del código HTTP.

### Trazabilidad con los criterios de aceptación del DoD

| Criterio | Flujo | Cobertura actual |
| --- | --- | --- |
| CA-01 / CA-02 | Crear e invitar cuenta; habilitar e ingresar | Parcial: AUT-01..05 y CB01–CB04 (inicio de sesión). Falta el caso de invitación y habilitación. |
| CA-03 | Programar y asignar | Cubierto: INS-01, INS-14, INS-15, INS-21, INS-22 y CB16. |
| CA-04 | Responder a la asignación | Parcial: PAR-02, PAR-05. Falta la respuesta desde el correo. |
| CA-05 | Consultar la programación | Cubierto: MON-01. |
| CA-06 / CA-08 | Registrar y consultar asistencia | Parcial: ASI-04. Falta el reporte de asistencias. |
| CA-07 / CA-09 | Ticket de salida y espacios realizados | Sin casos: la funcionalidad no está implementada (Arquitectura §13.5). |
| CA-10 | Exportar PDF y Excel | Sin casos. |

### Criterios de salida

- Criterios CA-01 a CA-10 del documento HuellApp - DoD - Aceptación y Entrega comprobados en al menos una capa, cada uno registrado como Cumple, No cumple o Pendiente de verificar; permisos por rol en las tres capas.
- Todo problema que impida un flujo comprometido o permita acceder fuera de los permisos se corrige y se vuelve a probar antes de la firma; las demás observaciones quedan en el acta con responsable y plazo aceptados por Huella.
- Evidencia adjunta de toda ejecución aprobada, incluidas las repeticiones.
- Indicadores calculados sobre el plan definido; el número de issues cerradas no se transforma en cobertura.

## 06 Pendientes y evolución del plan

| N.º | Acción | Resultado esperado |
| --- | --- | --- |
| 1 | Adjuntar el reporte de Playwright de la repetición y las capturas de Vercel de CB38. | Evidencia de los 19 casos repetidos. |
| 2 | Definir si los 4 hallazgos de usabilidad se corrigen o pasan a mejoras futuras. | Hallazgos con estado definido. |
| 3 | Incorporar pruebas de rendimiento de acciones críticas con una carga definida. | Evidencia para el requisito HU-RNF-05. |
| 4 | Incorporar pruebas de seguridad más allá del control de acceso (npm audit, revisión de RLS, CORS y claves). | Cobertura del tipo de prueba de seguridad. |
| 5 | Agregar casos para exportación PDF/Excel (CA-10), invitación y habilitación (CA-01/02) y respuesta por correo (CA-04). | Cobertura de los criterios del DoD. |
| 6 | Diseñar los casos de ticket de salida y reporte de espacios realizados (CA-07/CA-09) cuando la funcionalidad se incorpore. | Criterios de entrega verificables. |

### Documentos relacionados

- Informe consolidado de pruebas de HuellApp (06-Calidad).
- Evidencias_Pruebas: libro QA, reportes de Vitest y Playwright, capturas y video guía.
- Requisitos no funcionales de HuellApp (04-Requisitos) y HuellApp - DoD - Aceptación y Entrega (01-Inicio).
- Arquitectura de la solución HuellApp (05-Diseno) y Política de seguridad y riesgos (06-Calidad).
