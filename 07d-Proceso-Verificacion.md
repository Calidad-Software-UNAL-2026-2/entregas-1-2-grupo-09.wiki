# Paso 7d — Caracterización del proceso: Verificación

> **Lidera:** Persona A · **Revisa:** Persona B
> **Fuentes citadas:** ISO/IEC/IEEE 12207:2017, cláusula 6.4.9 *Verification process* (texto original entre comillas, con traducción del equipo); CMMI para Desarrollo v1.3 (CMU/SEI-2010-TR-033), área *Verification* (VER) y meta genérica GG 2.

---

## 1. Identificación del proceso

- **Nombre del proceso:** Verificación (ISO/IEC/IEEE 12207:2017, 6.4.9).
- **Relacionado con (de la tabla de selección de [[07a-Aplicacion-Normativa]]):** Calidad, Riesgos y Ruta crítica.
- **Justificación de la selección:** primer lugar del Pareto (12 de 54 puntos). Es donde se comprueba con evidencia si se cumplen UI ≤ 2 s, video ≤ 3 s, latencia ≤ 1 s, 99,9 % y la carga de 200 transmisiones (RNF-01, 02, 03, 08, 09). Detecta los riesgos RSG-01, 02 y 06 antes de producción y tiene 4 actividades en la ruta crítica (A09, A12, A16, A17): una verificación débil afecta la calidad, y una tardía, el plazo.
- **Propósito según la norma:** *"The purpose of the Verification process is to provide objective evidence that a system or system element fulfils its specified requirements and characteristics."* (6.4.9.1)

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

**Contexto que justifica la adaptación.** El proceso se ejecuta al cierre de cada incremento y en el bloque final de pruebas. Las actividades a) y b) se aplican completas; la c) queda parcial porque el acuerdo del cliente se obtiene por incremento entregado y no por cada acción de verificación.

**Regla de decisión.** Una actividad se marca *Se aplica* solo si todas sus tareas se aplican; *Parcial* si al menos una tarea es parcial o no se aplica; *No se aplica* si ninguna se aplica. La misma regla vale para las metas del CMMI respecto a sus prácticas. En cada actividad y meta se indica qué tareas o prácticas la dejan en parcial.

| Actividad / tarea de 6.4.9.3 (texto de la norma) | Decisión | Justificación |
|---|---|---|
| **a) "Prepare for verification."** (*Preparar la verificación*) | **Se aplica** | Sus 6 tareas se aplican |
| a.1) "Define the verification strategy, which includes… i) Identify the verification scope, including the software system, element, or artifact, the properties to be verified, and the expected results." | Se aplica | Alcance: cada incremento integrado, el código (por revisión), las APIs y los RNF; resultados esperados: los umbrales de los RNF |
| a.2) "Identify constraints from the verification strategy to be incorporated in the system/software requirements, architecture, or design." | Se aplica | La arquitectura debe exponer métricas de latencia y permitir pruebas de carga sin afectar producción |
| a.3) "Define the purpose, conditions and conformance criteria for each verification action." | Se aplica | Ejemplo: prueba de carga, 120 % de la carga objetivo durante 1 h, criterio de 0 fallos críticos (RNF-09) |
| a.4) "Select appropriate verification methods or techniques and associated criteria for verification actions, such as inspection, analysis, demonstration, or testing." | Se aplica | Inspección (revisión de código por pull request), pruebas funcionales, de integración, de carga, de seguridad y de compatibilidad |
| a.5) "Identify and plan for the necessary enabling systems or services needed to support verification." | Se aplica | Entorno de pruebas separado de producción, generador de tráfico para la carga, sandbox de Wompi y PayPal, navegadores para compatibilidad y proveedor externo para la prueba de penetración. Encaja porque los RNF de carga y seguridad no se pueden comprobar en el entorno de desarrollo |
| a.6) "Obtain or acquire access to the enabling systems or services to be used to support verification." | Se aplica | El entorno de pruebas y las cuentas sandbox se obtienen en A05 (CI/CD y entornos). La capacidad de nube para la prueba de carga y el proveedor de la prueba de penetración dependen de terceros, así que se gestionan como dependencias externas con fecha límite (`[DEP-04]` y `[DEP-03]`), para que estén listos antes de A17 y A18 |
| **b) "Perform verification."** (*Realizar la verificación*) | **Se aplica** | Sus 2 tareas se aplican |
| b.1) "Define the verification procedures, each supporting one or a set of verification actions." | Se aplica | Un procedimiento por tipo de prueba (funcional, integración, carga, seguridad, compatibilidad), con datos de prueba, pasos y criterio de aprobación. Encaja porque la verificación se repite en 4 momentos y debe hacerse igual cada vez |
| b.2) "Perform the verification procedures." | Se aplica | Al cierre de cada incremento (A09, A12, A16) y en el bloque final: A17 (carga y estrés) y A18 (seguridad, con la prueba de penetración externa). Las cuatro primeras están en la ruta crítica |
| **c) "Manage results of verification."** (*Gestionar los resultados de la verificación*) | **Parcial** | c.1, c.2, c.4 y c.5 se aplican; c.3 es parcial |
| c.1) "Review verification results and anomalies encountered and identify follow-up actions." | Se aplica | Los resultados se analizan por severidad; los defectos críticos bloquean el cierre del incremento y las correcciones del bloque final se programan en A20 |
| c.2) "Record incidents and problems during verification and track their resolution." | Se aplica | Cada defecto es un issue enlazado al requisito que incumple, y se sigue hasta cerrarlo; esos issues alimentan la eficacia de detección de defectos ([[E2-03b-KPI-Verificacion]]) |
| c.3) "Obtain stakeholder agreement that the software system or element meets the specified requirements." | **Parcial** | El acuerdo del cliente se obtiene en la entrega de cada incremento: recibe el informe de verificación y lo acepta u observa en 10 días hábiles (cláusula 4 del contrato). Es parcial porque ese acuerdo cubre el incremento entregado y los RNF medidos en él, no cada acción de verificación interna (revisiones de pull request o pruebas de un módulo), que el equipo da por cumplida con sus propios criterios |
| c.4) "Maintain traceability of the verified software system elements." | Se aplica | Requisito → caso de prueba → resultado → defecto, enlazados en los issues. Encaja porque la aceptación del contrato exige mostrar con qué evidencia se cumple cada requisito |
| c.5) "Provide key artifacts and information items that have been selected for baselines." | Se aplica | El informe de verificación de cada incremento queda en la línea base del hito, junto con la versión verificada |

## 3. Caracterización según CMMI

### 3.1 Meta y prácticas genéricas

| Meta / práctica genérica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **GG 2 "Institutionalize a Managed Process"** (*Institucionalizar un proceso administrado*) | **Parcial** | Se aplican 6 prácticas, GP 2.7 es parcial y GP 2.1, 2.5 y 2.9 no se aplican. La verificación se repite 4 veces y debe hacerse igual cada vez |
| GP 2.2 "Plan the Process" | Se aplica | Plan de verificación por incremento con los umbrales de los RNF |
| GP 2.3 "Provide Resources" | Se aplica | Responsable de pruebas y 2 desarrolladores; herramientas de carga; presupuesto de la prueba de penetración (6 M COP) |
| GP 2.4 "Assign Responsibility" | Se aplica | Persona A es dueña del proceso; el responsable de pruebas ejecuta |
| GP 2.6 "Control Work Products" | Se aplica | Planes, procedimientos e informes de verificación bajo control de versiones |
| GP 2.8 "Monitor and Control the Process" | Se aplica | Defectos abiertos y cobertura revisados cada semana, y 3 KPI del proceso (eficacia de detección, desviación de duración y cobertura de verificación) con meta y umbral de alerta ([[E2-03b-KPI-Verificacion]]) |
| GP 2.7 "Identify and Involve Relevant Stakeholders" | Parcial | El cliente participa al recibir y aceptar el informe de verificación de cada incremento (c.3), y el proveedor externo ejecuta la prueba de penetración. No participan en la planificación ni en las demás pruebas, que son internas; los usuarios se involucran en la Validación |
| GP 2.10 "Review Status with Higher Level Management" | Se aplica | El estado de la verificación (cobertura, defectos abiertos y umbrales cumplidos) se presenta en la revisión de cada hito con el cliente |
| GP 2.1, 2.5, 2.9 | No se aplica | Sin política organizacional de pruebas en la consultora (2.1); el responsable de pruebas ya maneja las herramientas de carga y de pruebas automatizadas, así que no se programa formación (2.5); no hay un evaluador independiente que compruebe que el proceso se sigue; la prueba de penetración externa evalúa el producto, no el proceso (2.9) |
| **GG 3 "Institutionalize a Defined Process"** (*Institucionalizar un proceso definido*) | No se aplica | El proceso se lleva hasta el nivel de capacidad 2 (proceso administrado). El nivel 3 exige que el proceso del proyecto se derive del conjunto de procesos estándar de la organización con sus guías de adaptación, y la consultora no tiene ese conjunto definido; además, GG 2 no se cumple completa. Ver la sección 4 de [[07a-Aplicacion-Normativa]] |
| GP 3.1 "Establish a Defined Process" | No se aplica | No hay un proceso estándar de la organización del cual derivar este: el proceso se define directamente en esta página y en el PMP |
| GP 3.2 "Collect Process Related Experiences" | No se aplica | La práctica pide aportar las experiencias a los activos de procesos de la organización. Las lecciones del proyecto se recogen en las retrospectivas de hito y en los ciclos PDCA, pero se usan dentro del mismo proyecto (GP 2.8), no en un repositorio organizacional |

### 3.2 Área de proceso Verificación (VER)

Propósito: *"The purpose of Verification (VER) is to ensure that selected work products meet their specified requirements."*

| Meta / práctica específica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **SG 1 "Prepare for Verification"** (*Preparar la verificación*) | Se aplica | Sus 3 prácticas se aplican |
| SP 1.1 "Select Work Products for Verification" | Se aplica | Código, APIs, documento de arquitectura y requisitos |
| SP 1.2 "Establish the Verification Environment" | Se aplica | Entorno con generador de tráfico y sandbox de pagos |
| SP 1.3 "Establish Verification Procedures and Criteria" | Se aplica | Umbrales de los RNF como criterios |
| **SG 2 "Perform Peer Reviews"** (*Realizar revisiones entre pares*) | Se aplica | Sus 3 prácticas se aplican |
| SP 2.1 "Prepare for Peer Reviews" | Se aplica | Lista de verificación por tipo de cambio |
| SP 2.2 "Conduct Peer Reviews" | Se aplica | Todo pull request lo revisa otra persona |
| SP 2.3 "Analyze Peer Review Data" | Se aplica | Los defectos encontrados en cada revisión se registran en el pull request y se analizan al cierre de cada incremento: cuántos se detectaron en revisión frente a los que se escaparon a pruebas o al piloto. Con ese análisis se ajusta la lista de verificación de la revisión. No se hace análisis estadístico de tendencias porque no hay datos históricos |
| **SG 3 "Verify Selected Work Products"** (*Verificar los productos de trabajo seleccionados*) | Se aplica | Sus 2 prácticas se aplican |
| SP 3.1 "Perform Verification" | Se aplica | Equivale a 6.4.9.3 b.2 |
| SP 3.2 "Analyze Verification Results" | Se aplica | Equivale a 6.4.9.3 c.1 |

## 4. Narrativa de implementación consolidada

> **Caso.** Ejecución de LiveStream, semanas 11 a 23. El responsable de pruebas de la consultora ejecuta; Persona A es dueña del proceso. Entre paréntesis se indica la cláusula que respalda cada decisión.

**Un proceso con plan, recursos y dueño.** Como la verificación se repite al cierre de cada incremento, Persona A la estableció como un proceso administrado (**GG 2**, parcial por las prácticas que dependen de una organización). Hay un plan común para los tres incrementos y el bloque final (**GP 2.2**), con el responsable de pruebas, dos desarrolladores, las herramientas de carga y el presupuesto de la prueba de penetración (**GP 2.3**). Persona A es la dueña del proceso (**GP 2.4**).

**Preparar.** Para cada incremento se define qué se verifica y qué resultado se espera (**6.4.9.3 a.1**, **CMMI SP 1.1**). Por ejemplo, en el incremento 1 se verifican las cuentas, las transmisiones y el chat contra sus criterios de aceptación y contra RNF-01 a RNF-03. La estrategia le impuso una condición a la arquitectura: exponer métricas de latencia y permitir pruebas de carga aisladas (**a.2**). Cada acción tiene propósito, condiciones y criterio (**a.3**, **SP 1.3**); por ejemplo, la prueba de carga corre al 120 % de la carga objetivo durante una hora y exige 0 fallos críticos. Se eligieron los métodos (**a.4**): revisión de código, pruebas funcionales, de integración, de carga, de seguridad y de compatibilidad en Chrome, Firefox, Safari y Edge. Se planificó el entorno con generador de tráfico y sandbox de Wompi y PayPal, que se obtiene en A05; la capacidad de nube para la carga y el proveedor de la prueba de penetración se siguen como dependencias externas con fecha (**a.5**, **a.6**, **SP 1.2**).

**Revisar entre pares.** Antes de que algo llegue a las pruebas, cada pull request lo revisa otra persona con una lista de verificación (**SP 2.1**, **SP 2.2**). Así se detectan defectos cuando corregirlos cuesta menos. Los defectos hallados en revisión se analizan al cierre de cada incremento frente a los que se escaparon, y con eso se ajusta la lista de verificación (**SP 2.3**).

**Realizar.** Cada tipo de prueba tiene su procedimiento (**6.4.9.3 b.1**). Se ejecutan al cierre de cada incremento (A09, A12, A16) y en el bloque final: carga y estrés en A17 y seguridad en A18, con la prueba de penetración externa (**b.2**, **SP 3.1**).

**Gestionar los resultados.** Los resultados se analizan por severidad y se definen acciones de seguimiento (**6.4.9.3 c.1**, **SP 3.2**); las correcciones del bloque final se programan en A20. Cada defecto es un issue enlazado al requisito que incumple, y se sigue hasta cerrarlo (**c.2**). Un incremento solo se cierra sin defectos críticos abiertos. En lugar de una firma formal de los interesados, cada entrega al cliente va con su informe de verificación, que el cliente acepta u observa en 10 días hábiles según el contrato (**c.3** parcial). La trazabilidad requisito → prueba → resultado se mantiene (**c.4**) y el informe queda en la línea base (**c.5**, **GP 2.6**). Cada semana se revisan los defectos abiertos y la cobertura de pruebas contra el umbral del 70 % del RNF-10 (**GP 2.8**). El estado de la verificación se presenta en la revisión de cada hito (**GP 2.10**), donde el cliente es el interesado que acepta el resultado (**GP 2.7** parcial).

**Resultado.** Cada incremento llega al cliente con evidencia objetiva de que cumple sus requisitos. Los umbrales de latencia, carga y seguridad se comprueban antes de producción, lo que ataca la causa raíz de RSG-01, RSG-02 y RSG-06, y las 4 actividades críticas de verificación tienen criterio de salida claro.
