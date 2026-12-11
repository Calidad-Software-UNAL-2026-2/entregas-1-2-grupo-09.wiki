# Paso 7e — Caracterización del proceso: Evaluación y control del proyecto

> **Lidera:** Persona B · **Revisa:** Persona A
> **Fuentes citadas:** ISO/IEC/IEEE 12207:2017, cláusula 6.3.2 *Project Assessment and Control process* (texto original entre comillas, con traducción del equipo); CMMI para Desarrollo v1.3 (CMU/SEI-2010-TR-033), área *Project Monitoring and Control* (PMC) y meta genérica GG 2.

---

## 1. Identificación del proceso

- **Nombre del proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, 6.3.2).
- **Relacionado con (de la tabla de selección de [[07a-Aplicacion-Normativa]]):** Ruta crítica y Riesgos.
- **Justificación de la selección:** cuarto lugar del Pareto (7 de 54 puntos); el tercero, Planificación del proyecto, ya se caracterizó en el Paso 6. Es el punto de control de los 6 hitos: si un retraso en la ruta crítica de 23,7 semanas no se detecta en la revisión de hito, el colchón de 2,3 semanas se consume y se materializa RSG-08 (entrega fuera de plazo).
- **Propósito según la norma:** *"The purpose of the Project Assessment and Control process is to assess if the plans are aligned and feasible; determine the status of the project, technical and process performance; and direct execution to help ensure that the performance is according to plans and schedules, within projected budgets, to satisfy technical objectives."* (6.3.2.1)

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

**Contexto que justifica la adaptación.** Proyecto de 26 semanas con un solo cliente y sin organización real detrás. Se aplican las tres actividades; se omiten las tareas que suponen roles organizacionales o auditorías formales.

| Actividad / tarea de 6.3.2.3 (texto de la norma) | Decisión | Justificación |
|---|---|---|
| **a) "Plan for project assessment and control."** (*Planificar la evaluación y el control del proyecto*) | **Se aplica** | |
| a.1) "Define the project assessment and control strategy." | Se aplica | Reunión semanal, revisión de hito al cierre de cada incremento y cuatro indicadores: avance vs. Gantt, costo vs. curva S, defectos abiertos y riesgos. Desde la versión 2.0 del PMP, los indicadores de plazo y costo se formalizan como KPI con meta y umbral de alerta ([[E2-03d-KPI-Evaluacion-Control]]) |
| **b) "Assess the project."** (*Evaluar el proyecto*) | **Parcial** | De sus 11 tareas, 9 se aplican completas, b.7 se aplica de forma parcial y b.4 no se aplica. La evaluación se hace completa en lo que afecta al plazo, al costo y al avance, que es donde está el riesgo de este proyecto |
| b.1) "Assess alignment of project objectives and plans with the project context." | Se aplica | En cada hito se revisa si cambió el contexto (por ejemplo, la habilitación de Wompi) |
| b.2) "Assess management and technical plans against objectives to determine adequacy and feasibility." | Se aplica | En cada hito: ¿el resto del plan cabe en el plazo? |
| b.3) "Assess project and technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances." | Se aplica | Real vs. PERT por actividad y costo acumulado vs. curva S |
| b.4) "Assess the adequacy of roles, responsibilities, accountabilities, and authorities." | No se aplica | Roles estables y equipo pequeño |
| b.5) "Assess the adequacy and availability of resources." | Se aplica | Disponibilidad de los 5 desarrolladores (máximo 5 por semana) |
| b.6) "Assess progress using measured achievement and milestone completion." | Se aplica | Hito cumplido = incremento verificado sin defectos críticos. El avance de cada actividad se mide por criterios de cierre cumplidos, no por un porcentaje estimado |
| b.7) "Conduct required management and technical reviews, audits and inspections." | **Parcial** | Se hacen revisiones de gestión (reunión semanal), revisiones técnicas (al cierre de cada hito, con el cliente) e inspecciones informales (revisión de cada pull request antes de integrarlo). No se hacen auditorías formales porque exigen un auditor independiente del equipo, que la consultora no tiene para este proyecto (brecha declarada en el PMP). La nota de la norma acepta revisiones formales o informales, así que el propósito de la tarea (decidir si se puede pasar al siguiente hito) se cumple |
| b.8) "Monitor critical processes and new technologies." | Se aplica | Seguimiento especial de WebRTC y de la integración con Wompi |
| b.9) "Analyze measurement results and make recommendations." | Se aplica | Usa las medidas definidas en el Paso 6 (6.3.7) |
| b.10) "Record and provide status and findings from assessment tasks." | Se aplica | Informe de estado semanal en GitHub |
| b.11) "Monitor process execution within the project." | Se aplica | Los tres procesos críticos (Verificación, Arquitectura y diseño, y este proceso) se monitorean con 3 KPI cada uno, con meta y umbral de alerta. Las metas se fijaron con los datos del propio plan (PERT, reservas y RNF), ya que no hay datos históricos. Si un KPI cruza su umbral, se abre un ciclo PDCA ([[E2-04a-Ciclo-PDCA]]) |
| **c) "Control the project."** (*Controlar el proyecto*) | **Se aplica** | |
| c.1) "Initiate necessary actions needed to address identified issues." | Se aplica | Acciones correctivas como issues con responsable y fecha |
| c.2) "Initiate necessary project replanning." | Se aplica | Si la desviación pasa del 15 % en dos hitos seguidos, se re-estima |
| c.3) "Initiate change actions when there is a contractual change to cost, time or quality due to the impact of an acquirer or supplier request." | Se aplica | Orden de cambio del contrato (cláusula 3) |
| c.4) "Authorize the project to proceed toward the next milestone or event, if justified." | Se aplica | Al cierre de cada hito se decide si se avanza al siguiente incremento |

## 3. Caracterización según CMMI

### 3.1 Meta y prácticas genéricas

| Meta / práctica genérica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **GG 2 "Institutionalize a Managed Process"** (*Institucionalizar un proceso administrado*) | Se aplica | El control debe ocurrir cada semana, no solo cuando hay problemas |
| GP 2.2 "Plan the Process" | Se aplica | La estrategia de 6.3.2.3 a.1 |
| GP 2.3 "Provide Resources" | Se aplica | GitHub Projects, Milestones, vista Roadmap, hoja de cálculo; 520 h de gestión continua presupuestadas |
| GP 2.4 "Assign Responsibility" | Se aplica | Persona B es dueña del proceso |
| GP 2.6 "Control Work Products" | Se aplica | Informes de estado y líneas base de cronograma y costo bajo control de versiones |
| GP 2.7 "Identify and Involve Relevant Stakeholders" | Se aplica | El cliente participa en las revisiones de hito |
| GP 2.10 "Review Status with Higher Level Management" | Se aplica | Revisión de hito con el cliente, que hace de alta gerencia |
| GP 2.1, 2.5, 2.8, 2.9 | No se aplica | Sin política organizacional (2.1); formación asumida (2.5); el proceso de control no se mide aparte: su efecto se ve en el cumplimiento de los hitos (2.8); sin evaluador independiente (2.9) |

### 3.2 Área de proceso Monitoreo y Control del Proyecto (PMC)

Propósito: *"The purpose of Project Monitoring and Control (PMC) is to provide an understanding of the project's progress so that appropriate corrective actions can be taken when the project's performance deviates significantly from the plan."*

| Meta / práctica específica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **SG 1 "Monitor the Project Against the Plan"** (*Monitorear el proyecto respecto al plan*) | Se aplica | |
| SP 1.1 "Monitor Project Planning Parameters" | Se aplica | Avance, esfuerzo y costo cada semana |
| SP 1.2 "Monitor Commitments" | Parcial | Se monitorean solo los compromisos externos de los que depende la ruta crítica: la habilitación de suscripciones en Wompi (depende del NIT del cliente), las aprobaciones del cliente en 10 días hábiles y la contratación de la prueba de penetración antes de A18. Cada compromiso externo se registra como issue `[DEP-XX]` con dueño y fecha límite, y se revisa en la reunión semanal. Los compromisos internos del equipo no se siguen aparte, porque ya se ven en el avance semanal de cada actividad (SP 1.1) |
| SP 1.3 "Monitor Project Risks" | Se aplica | Revisión de los disparadores del registro de riesgos |
| SP 1.4 "Monitor Data Management" | No se aplica | No hay un plan de datos separado: la información del proyecto se gestiona dentro de Gestión de configuración (PMP 8.5) y se controla allí, con las líneas base de cada hito |
| SP 1.5 "Monitor Stakeholder Involvement" | Parcial | Se monitorea la participación de los dos interesados que tienen compromisos en el plan: el cliente, que asiste y aprueba cada revisión de hito, y los usuarios piloto, que participan en la validación (H5). Los demás interesados (creadores, espectadores, patrocinadores) no tienen actividades asignadas en el cronograma, así que no hay participación que medir |
| SP 1.6 "Conduct Progress Reviews" | Se aplica | Reunión semanal |
| SP 1.7 "Conduct Milestone Reviews" | Se aplica | Revisión al cierre de H1 a H6 |
| **SG 2 "Manage Corrective Action to Closure"** (*Gestionar las acciones correctivas hasta su cierre*) | Se aplica | |
| SP 2.1 "Analyze Issues" | Se aplica | Desvíos frente al umbral de alerta |
| SP 2.2 "Take Corrective Action" | Se aplica | Issue con responsable y fecha |
| SP 2.3 "Manage Corrective Actions" | Se aplica | Seguimiento hasta el cierre del issue |

## 4. Narrativa de implementación consolidada

> **Caso.** Ejecución de LiveStream, semanas 1 a 26. El gerente de proyecto de la consultora ejecuta; Persona B es dueña del proceso. Entre paréntesis se indica la cláusula que respalda cada decisión.

**Un proceso con plan, recursos y dueño.** Persona B estableció el control como un proceso administrado (**GG 2**) y definió su estrategia (**6.3.2.3 a.1**, **GP 2.2**). Hay una reunión semanal de 30 minutos y una revisión al cierre de cada hito, y se siguen cuatro indicadores: avance contra el Gantt, costo acumulado contra la curva S, defectos abiertos y estado del registro de riesgos. Los recursos son el Project de GitHub y las 520 horas de gestión continua presupuestadas (**GP 2.3**), y Persona B es la responsable (**GP 2.4**).

**Evaluar cada semana.** En la reunión semanal se compara cada actividad en curso con su estimación PERT y el costo acumulado con la curva S (**6.3.2.3 b.3**, **CMMI SP 1.1**, **SP 1.6**). Se revisa que estén disponibles las personas que necesita la semana siguiente (**b.5**) y los disparadores de los riesgos altos (**SP 1.3**). Hay seguimiento especial a las dos tecnologías críticas, WebRTC y la integración con Wompi (**b.8**), y a los compromisos externos de los que depende la ruta crítica: la habilitación de suscripciones en Wompi, que depende de que el cliente entregue su NIT, las aprobaciones del cliente y la contratación de la prueba de penetración (**SP 1.2** parcial), cada uno registrado como issue `[DEP-XX]` con dueño y fecha límite. Se analizan las medidas definidas en el Paso 6 (**b.9**) y el estado queda registrado en GitHub (**b.10**, **GP 2.6**).

**Una regla de alerta concreta.** Como el plan solo tiene 2,3 semanas de colchón, una actividad crítica entra en alerta si consume más de la mitad de su holgura o supera su estimación pesimista. Si la desviación pasa del 15 % en dos hitos seguidos, se re-estima el resto del proyecto (**c.2**).

**Evaluar en cada hito.** Al cierre de H1 a H6 hay una revisión con el cliente (**SP 1.7**, **GP 2.7**, **GP 2.10**). En ella se revisa si los objetivos siguen alineados con el contexto (**b.1**) y si el resto del plan sigue siendo factible (**b.2**). El avance se mide por hitos cumplidos: un incremento cuenta solo si está verificado y sin defectos críticos (**b.6**). También se revisan los KPI de los tres procesos críticos y, si alguno cruzó su umbral de alerta, se decide abrir un ciclo PDCA (**b.11**). Estas revisiones de gestión y técnicas, junto con la revisión de cada pull request, cubren la tarea de revisiones e inspecciones; no se hacen auditorías formales porque no hay un auditor independiente (**b.7** parcial). En la revisión de H5 se confirma además que los usuarios piloto participaron en la validación (**SP 1.5** parcial).

**Controlar.** Cada desvío se analiza (**SP 2.1**) y se convierte en una acción correctiva con responsable y fecha, registrada como issue (**6.3.2.3 c.1**, **SP 2.2**), que se sigue hasta cerrarla (**SP 2.3**). Los cambios que pida el cliente pasan por la orden de cambio del contrato (**c.3**). Al final de cada revisión de hito se decide formalmente si el proyecto avanza al siguiente incremento (**c.4**). Ya hay una acción prevista: si el incremento 2 se retrasa, se recorta parte del incremento 3, que es el de menor prioridad.

**Resultado.** Cada desvío de la ruta crítica se detecta en una semana y no al final del proyecto. Así se ataca la causa raíz de RSG-08 y se protege el plazo contractual de 26 semanas.
