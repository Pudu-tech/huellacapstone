# Informe consolidado de pruebas de HuellApp

Informe consolidado de pruebas • 6 de diciembre de 2026 · Duoc UC  |  Versión 2.0  |  Uso interno

## 01 Propósito y alcance

Este informe consolida los resultados de las pruebas de HuellApp al **6 de diciembre de 2026**. El equipo verificó el producto en tres capas complementarias: pruebas unitarias con Vitest, pruebas de extremo a extremo con Playwright y pruebas manuales sobre la versión publicada en Vercel (rama develop).

**Resultado: 90 de 90 pruebas aprobadas, 0 fallidas y 0 pendientes.** El 100 % corresponde a la tasa de aprobación, no a la cobertura de código.

### Fuentes consolidadas

| Ref. | Fuente | Fecha | Archivo en el repositorio |
| --- | --- | --- | --- |
| [Q1] | Pruebas unitarias del frontend (Vitest) | 25/11/2026 | Evidencias_Pruebas/Resultados_Vitest_2026-11-25.txt y Resumen_Integracion_Vitest.txt |
| [Q2] | Pruebas de extremo a extremo (Playwright) | Primera corrida y repetición sin fecha registrada | Evidencias_Pruebas/Informe_Playwright_HuellApp.docx y Dashboard_Playwright_HuellApp.xlsx |
| [Q3] | Libro QA de pruebas manuales en Vercel (hojas Pruebas y Hallazgos) | 29/11 – 06/12/2026 | Evidencias_Pruebas/HuellaApp_Resultados_CajaNegra_2026-11-29.xlsx |
| [Q4] | Capturas de pantalla de las ejecuciones manuales | 18/10 – 29/11/2026 | Evidencias_Pruebas/Capturas/ (48 imágenes) |
| [Q5] | Video guía del flujo de pruebas manuales | 06/12/2026 | Evidencias_Pruebas/HuellaApp_Guia_Flujo_Caja.mp4 |
| [Q6] | Plan de pruebas de HuellApp | 27/10/2026 | Plan_Pruebas_HuellApp.docx |

### Ambientes y versiones

| Capa | Ambiente | Versión |
| --- | --- | --- |
| Vitest [Q1] | Node, sin navegador, credenciales ni conexión a Supabase | Rama Test/Vitest/Felipe; Vitest 5.1.2 |
| Playwright [Q2] | Microsoft Edge, Vite y API local, 1 worker | Commit no registrado en el reporte |
| Manuales [Q3] | Despliegue Vercel de la rama develop | Frontend y backend 66de18a |

## 02 Resumen de resultados

| Capa | Tipo de prueba | Qué verifica | Aprob. | Total | Fallas | Tasa |
| --- | --- | --- | --- | --- | --- | --- |
| Vitest | Unitarias | Lógica del código | 31 | 31 | 0 | 100 % |
| Playwright | Extremo a extremo (Edge) | Recorridos de usuario | 22 | 22 | 0 | 100 % |
| Manuales en Vercel | Manuales | Sistema publicado (develop) | 37 | 37 | 0 | 100 % |
| **Total** |  |  | **90** | **90** | **0** | **100 %** |

Operación: 31 + 22 + 37 = **90**. Los totales suman tres registros distintos, que pueden incluir escenarios relacionados entre sí.

**19 casos aprobaron en una repetición:** 11 casos de Playwright que requerían escrituras en la base QA y 8 variantes CB38 de restricción de rutas. El equipo informa estos resultados; su evidencia aún debe adjuntarse (ver sección 05).

### Cómo se complementan las capas

| Aspecto | Vitest | Playwright | Manuales en Vercel |
| --- | --- | --- | --- |
| Reglas de lógica | Sí |  |  |
| Recorridos de usuario |  | Sí | Sí |
| **Permisos por rol y rutas** | Sí | Sí | Sí |
| Versión publicada |  |  | Sí |

Cada riesgo se prueba donde aparece: en el código, en el flujo y en la versión publicada. Los permisos por rol, el aspecto más crítico, se verifican en las tres capas.

## 03 Detalle por capa

### Vitest: lógica del código (31/31) [Q1]

Felipe Ferrada integró Vitest 5.1.2 en el frontend. La corrida del 25/11/2026 ejecutó **3 archivos y 31 pruebas en 463 ms**, con código de salida 0. Detecta errores de lógica en milisegundos, antes de que lleguen a una pantalla.

| Función | Archivo | Pruebas | Qué comprueba |
| --- | --- | --- | --- |
| isRoleCode | roles.test.ts | 11 | Reconoce los cuatro roles válidos y rechaza códigos vacíos, alterados, en minúsculas o con espacios. |
| dateSortValue | listSort.test.ts | 7 | Normalización de fechas y zonas horarias; fechas ausentes o inválidas. |
| sortList | listSort.test.ts | 6 | Orden en español con tildes y ñ, orden natural, vacíos al final y estabilidad. |
| ordenarPorFecha | asignacionesListado.test.ts | 4 | Orden por fecha y hora, empates y listas vacías. |
| colegiosDisponibles | asignacionesListado.test.ts | 3 | Excluye colegios inactivos o eliminados sin alterar el catálogo histórico. |
| **Total** |  | **31** |  |

### Playwright: recorridos de usuario (22/22) [Q2]

La suite tiene 22 casos y se ejecuta en Microsoft Edge con Vite y la API local, en 1 worker. Repite el uso real sin intervención humana, en cada versión. El proyecto también pasó la comprobación de TypeScript de tsconfig.node.json.

- **Primera corrida (45,6 s):** 11 casos aprobados y 11 omitidos, porque la variable TEST_QA_WRITES=0 desactiva las escrituras en la base QA.
- **Repetición:** los 11 casos que requerían escrituras se ejecutaron con las escrituras habilitadas y aprobaron, según informa el equipo. No hay duración registrada para esta repetición.

| Módulo | Casos | Casos incluidos | Corrida |
| --- | --- | --- | --- |
| Autenticación | 6 | Formulario de acceso, AUT-01, AUT-02, AUT-04, AUT-05, limpieza de sesión | Primera corrida |
| Roles y permisos | 5 | ROL-02, ROL-03, ROL-04, ROL-06, ROL-07 | Primera corrida |
| Instancias | 5 | INS-01, INS-14, INS-15, INS-21, INS-22 | Repetición |
| Participantes | 2 | PAR-02, PAR-05 | Repetición |
| Colegios | 1 | COL-01 | Repetición |
| Asistencia | 1 | ASI-04 | Repetición |
| Panel del monitor | 1 | MON-01 | Repetición |
| Auditoría | 1 | AUD-04 | Repetición |
| **Total** | **22** |  |  |

### Pruebas manuales en Vercel: sistema publicado (37/37) [Q3]

El libro QA registra 37 ejecuciones sobre el despliegue de la rama develop: **29 pruebas manuales** realizadas por Matías Morales entre el 14 y el 24 de noviembre y **8 variantes CB38** de restricción de rutas. Valida la versión publicada, tal como la usará la Fundación.

- **Primera ejecución (29/11/2026):** las 8 variantes CB38 fallaron porque la sesión no estaba vigente.
- **Repetición:** las 8 variantes se repitieron y aprobaron, según informó el equipo el 06/12/2026.

| Escenario | Flujo | Var. | Perfiles | Resultado |
| --- | --- | --- | --- | --- |
| CB01 | Inicio de sesión por perfil | 3 | Monitor, Coordinador, Directiva | 3 aprobadas |
| CB02 | Rechazo de credenciales inválidas | 3 | Sin sesión | 3 aprobadas |
| CB03 | Acceso con usuario inactivo | 1 | Monitor | 1 aprobada |
| CB04 | Cierre de sesión y páginas protegidas | 4 | Los tres perfiles | 4 aprobadas |
| CB12 | Crear, editar, desactivar y reactivar colegio | 3 | Directiva | 3 aprobadas |
| CB13 | Crear y editar curso; rechazar duplicado | 3 | Directiva | 3 aprobadas |
| CB14 | Crear y editar contacto; rechazar inválido | 3 | Directiva | 3 aprobadas |
| CB15 | Catálogo académico y opciones de creación | 3 | Directiva | 3 aprobadas |
| CB16 | Creación de instancia por tipo y por Coordinador | 6 | Directiva, Coordinador | 6 aprobadas |
| CB38 | Acceso directo a rutas restringidas | 8 | Monitor, Coordinador | 8 aprobadas en repetición |
| **Total** |  | **37** |  | **37 aprobadas** |

## 04 Hallazgos

El libro QA registra **13 hallazgos: 9 cerrados y 4 abiertos**.

| ID | Descripción | Estado |
| --- | --- | --- |
| CB38-07 a CB38-14 | Variantes de restricción de rutas que fallaron el 29/11 por sesión no vigente. | Cerrados (8): aprobados en la repetición |
| CB04-16 | Cierre de sesión como Coordinador sin sesión vigente. | Cerrado por referencia: el caso consta aprobado en CB04-3 |
| MANUAL-01 | Una instancia de reflexión o encuentro se puede guardar sin asignar el espacio correspondiente. | Abierto |
| MANUAL-02 | El campo Fecha muestra el formato mm/dd/yyyy y puede inducir a invertir día y mes. | Abierto |
| MANUAL-03 | Se puede crear una instancia con fecha pasada; no se envía el correo y no se admiten confirmaciones. | Abierto |
| MANUAL-04 | El detalle de una asignación no muestra la asignatura asociada. | Abierto |

> Los cuatro hallazgos abiertos son de usabilidad y no se informaron corregidos. Pueden presentarse como mejoras futuras o cerrarse si ya se resolvieron.

## 05 Salvedades y pendientes

### Salvedades para la defensa

- **Los totales no equivalen a cobertura de código:** suman tres registros distintos que pueden incluir escenarios relacionados.
- **Las repeticiones son un resultado informado por el equipo:** las 8 variantes CB38 y los 11 casos de Playwright con escrituras. En el libro QA, esas filas indican «Evidencia de la repetición: por adjuntar».
- **Los tipos de prueba de rendimiento y de seguridad** que pide el instructivo no tienen una corrida específica: la seguridad se cubre con pruebas de control de acceso por rol y rutas en las tres capas.

### Pendientes

| N.º | Acción | Resultado esperado |
| --- | --- | --- |
| 1 | Adjuntar el reporte de Playwright de la repetición y las capturas de Vercel de CB38. | Evidencia de los 19 casos repetidos. |
| 2 | Decidir si los 4 hallazgos de usabilidad se cierran o se presentan como mejoras futuras. | Hallazgos con estado definido. |
| 3 | Actualizar HuellaApp_Contexto_y_Defensa_Pruebas_Unitarias.md con las cifras vigentes (31, 22 y 37; total 90). | Las cifras anteriores (71 = 31 + 11 + 29 y «29/4/4») dejan de usarse. |

## 06 Evidencias en el repositorio

| Ruta | Contenido |
| --- | --- |
| Evidencias_Pruebas/Resultados_Vitest_2026-11-25.txt | Salida de la corrida de Vitest (31 de 31). |
| Evidencias_Pruebas/Resumen_Integracion_Vitest.txt | Estructura, comandos y alcance de las pruebas unitarias. |
| Evidencias_Pruebas/Informe_Playwright_HuellApp.docx | Detalle de los 22 casos de Playwright. |
| Evidencias_Pruebas/Dashboard_Playwright_HuellApp.xlsx | Resumen por módulo y detalle de Playwright. |
| Evidencias_Pruebas/HuellaApp_Resultados_CajaNegra_2026-11-29.xlsx | Libro QA con las 37 ejecuciones manuales y los 13 hallazgos. |
| Evidencias_Pruebas/Capturas/ | 48 capturas de las ejecuciones manuales y hallazgos. |
| Evidencias_Pruebas/HuellaApp_Guia_Flujo_Caja.mp4 | Video guía del flujo de pruebas manuales. |

> Las planillas usan cuentas de prueba con dominio pudutech.cl y enlaces a capturas en OneDrive; no contienen contraseñas ni tokens.
