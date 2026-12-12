# Paso 6.1 — Tailoring normativo de la estimación, el cronograma y el presupuesto

> **Lidera:** Persona B · **Revisa:** Persona A
> **Fuentes citadas:** ISO/IEC/IEEE 12207:2017, cláusulas 6.3.1 (Planificación del proyecto) y 6.3.7 (Medición), texto original entre comillas con traducción del equipo; CMMI para Desarrollo v1.3 (CMU/SEI-2010-TR-033), áreas *Project Planning* (PP) y *Measurement and Analysis* (MA), y meta genérica GG 2.

---

## 1. Introducción

### 1.1 Propósito del documento

Este documento describe cómo se estiman el esfuerzo, el cronograma y el presupuesto de LiveStream bajo criterios normativos. Continúa el ejercicio de [[04a-Tailoring-Normativo-Planificacion-Proyecto]]: allí se ejecutó la actividad a) *Define the project* de la 6.3.1; aquí se ejecuta la actividad b) *Plan project and technical management*, que el modelo de referencia dejó explícitamente para el Paso 6. Se agrega el proceso de Medición (6.3.7), porque las estimaciones se calibran con datos reales a lo largo de los incrementos.

Sus resultados son: la estimación con FPA y Planning Poker, el cronograma con PERT, ruta crítica y Gantt, y el presupuesto con reservas y curva S.

### 1.2 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| Issues `[RF-XX]` + vista **Registro de Requisitos** | 41 RF con criterios de aceptación | Insumo del FPA y del Planning Poker |
| [[04b-Declaracion-Alcance]] | Alcance y EDT | Los hitos del cronograma salen de la EDT |
| [[04c-Modelo-Ciclo-Vida]] | Modelo incremental | Ordena las actividades en fase 0 + 3 incrementos |
| [[05a-Intro-Gestion-Riesgos]] y registro `[RSG-XX]` | Riesgos y sus contingencias | Base de la reserva de contingencia |
| [`06c-Estimacion-LiveStream.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-09/blob/main/docs/06c-Estimacion-LiveStream.xlsx) (carpeta `docs` del repositorio) | FPA, Planning Poker, PERT, presupuesto | Detalle de los cálculos |
| Milestones + issues `[ACT-XX]` + vista **Roadmap** | Cronograma | Resultado de este proceso |
| [[06b-Presupuesto-Curva-S]] | Presupuesto, reservas y curva S | Resultado de este proceso |

---

## 2. Uso y adaptación de las normas (*tailoring*)

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Planificación del proyecto (actividad b)

**Contexto que justifica la adaptación.** La actividad a) ya se ejecutó en el Paso 4. De la actividad b) se aplican las tareas que producen cronograma y presupuesto; la activación del proyecto (actividad c) no aplica porque esta entrega es una propuesta de licitación, no el arranque real.

| Actividad / tarea de 6.3.1.3 (texto de la norma) | Decisión | Justificación |
|---|---|---|
| **b) "Plan project and technical management"** (*Planificar la gestión del proyecto y la gestión técnica*) | **Se aplica** | Es la actividad que produce el cronograma y el presupuesto |
| b.1) "Define and maintain a project schedule based on management and technical objectives and work estimates." | Se aplica | Cronograma PERT de 23 actividades basado en las estimaciones |
| b.2) "Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs." | Se aplica | 6 hitos (H1–H6) con criterio de cierre: incremento verificado sin defectos críticos; dependencia externa: habilitación de Wompi |
| b.3) "Define the costs and plan a budget." | Se aplica | Presupuesto por actividad, reservas y curva S |
| b.4) "Define roles, responsibilities, accountabilities, and authorities." | **Parcial** | Se definen personas por actividad (máximo 5) y los perfiles del equipo de ejecución; la matriz completa se resume en el PMP |
| b.5) "Define the infrastructure and services required." | Se aplica | Nube con SFU/TURN, almacenamiento y CDN (3,5 M COP/mes), entornos de prueba |
| b.6) "Plan the acquisition of materials and enabling systems and services supplied from outside the project." | **Parcial** | Se presupuestan la nube, las herramientas y la prueba de penetración externa; no hay plan formal de compras |
| b.7) "Generate and communicate a plan for project and technical management and execution, including reviews." | **No se aplica aquí** | Se consolida en el PMP (Paso 8) |
| **c) "Activate the project"** (*Activar el proyecto*) | **No se aplica** | Supone la aprobación y el arranque real de la ejecución |

### 2.2 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.7 Medición

**Contexto que justifica la adaptación.** Las tasas de 14 h/PF y 12 h/SP son supuestos; la medición permite recalibrarlas con la velocidad real. Se aplica la preparación completa y la ejecución solo en lo que sirve a la estimación.

| Actividad / tarea de 6.3.7.3 (texto de la norma) | Decisión | Justificación |
|---|---|---|
| **a) "Prepare for measurement"** (*Preparar la medición*) | **Parcial** | |
| a.1) "Define the measurement strategy." | Se aplica | Medir horas reales por actividad y SP completados por incremento |
| a.2) "Describe the characteristics of the organization that are relevant to measurement, such as business and technical objectives." | No se aplica | Es una consultora hipotética sin datos organizacionales |
| a.3) "Identify and prioritize the information needs." | Se aplica | ¿Las tasas h/PF y h/SP son realistas? ¿Se cumple el cronograma? |
| a.4) "Select and specify measures that satisfy the information needs." | Se aplica | Horas reales vs. estimadas, velocidad (SP por incremento), desviación por actividad crítica |
| a.5) "Define data collection, analysis, access, and reporting procedures." | Se aplica | Horas en cada issue `[ACT-XX]`; análisis al cierre de cada hito |
| a.6) "Define criteria for evaluating the information items and the Measurement process." | No se aplica | Con un proyecto de 26 semanas y solo tres medidas (horas, puntos de historia y costo acumulado), no se justifica definir criterios formales para evaluar el propio proceso de medición |
| a.7) "Identify and plan for the necessary enabling systems or services to be used." | Se aplica | GitHub Projects y la hoja de cálculo |
| **b) "Perform measurement"** (*Realizar la medición*) | **Parcial** | Ocurre durante la ejecución; aquí solo se define cómo |
| b.1) "Integrate manual or automated procedures for data generation, collection, analysis and reporting into the relevant processes." | Se aplica | El registro de horas se integra al cierre de cada issue |
| b.2) "Collect, store, and verify data." / b.3) "Analyze data and develop information items." / b.4) "Record results and inform the measurement users." | Parcial | Se ejecutan tras el incremento 1, cuando haya datos reales |

### 2.3 CMMI — Meta y prácticas genéricas

Se persigue **GG 2 "Institutionalize a Managed Process"** (*Institucionalizar un proceso administrado*).

| Práctica genérica (CMMI v1.3) | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 "Plan the Process"** | Definir cómo se ejecutará | Este documento, con el orden: tamaño → esfuerzo → cronograma → presupuesto |
| **GP 2.3 "Provide Resources"** | Disponer de recursos | Hoja de cálculo, GitHub Projects (Milestones, Roadmap), los RF del Paso 2 |
| **GP 2.4 "Assign Responsibility"** | Designar responsables | Persona B lidera; Persona A participa en el Planning Poker y revisa |
| **GP 2.6 "Control Work Products"** | Controlar los productos de trabajo | El Excel y el cronograma quedan como línea base en la wiki y en el Project |
| **GP 2.7 "Identify and Involve Relevant Stakeholders"** | Involucrar a los interesados | Ambos integrantes votan en el Planning Poker; el cliente hipotético conoce el plazo y el precio por el contrato |
| **GP 2.10 "Review Status with Higher Level Management"** | Revisar con la alta gerencia | El cronograma y el presupuesto se presentan al comité de la licitación junto con la propuesta |

*Prácticas genéricas no seleccionadas:* GP 2.1 (sin política organizacional), GP 2.5 (los integrantes ya dominan FPA, Planning Poker y PERT, así que no se programa formación aparte), GP 2.8 (el monitoreo del proceso de estimación se hace dentro de Evaluación y control, Paso 7) y GP 2.9 (sin evaluador independiente).

### 2.4 CMMI — Área de proceso Planificación del Proyecto (PP)

Se continúa la selección de [[04a-Tailoring-Normativo-Planificacion-Proyecto]], completando lo que allí quedó preliminar.

| Meta / práctica específica (CMMI v1.3) | Aplicación |
|---|---|
| **SG 1 "Establish Estimates"** (*Establecer estimaciones*) | Aplica |
| SP 1.2 "Establish Estimates of Work Product and Task Attributes" | Aplica: tamaño funcional con FPA (DET, RET/FTR por función) y puntos de historia por RF |
| SP 1.4 "Estimate Effort and Cost" | Aplica: FPA × 14 h/PF, Planning Poker × 12 h/SP, PERT por actividad |
| **SG 2 "Develop a Project Plan"** (*Desarrollar un plan de proyecto*) | Aplica parcialmente |
| SP 2.1 "Establish the Budget and Schedule" | Aplica: PERT, ruta crítica, Gantt, presupuesto y curva S |
| SP 2.2 "Identify Project Risks" | No se aplica aquí: corresponde al Paso 5; se usa su resultado para la reserva |
| SP 2.4 "Plan the Project's Resources" | Aplica: personas por actividad e infraestructura |
| SP 2.7 "Establish the Project Plan" | No se aplica aquí: Paso 8 (PMP) |
| SG 3 "Obtain Commitment to the Plan" | No se aplica: se sustituye por GP 2.10 |

### 2.5 CMMI — Área de proceso Medición y Análisis (MA)

| Meta / práctica específica (CMMI v1.3) | Aplicación |
|---|---|
| **SG 1 "Align Measurement and Analysis Activities"** (*Alinear las actividades de medición y análisis*) | Aplica |
| SP 1.1 "Establish Measurement Objectives" | Aplica: calibrar las tasas de estimación y detectar desvíos del cronograma |
| SP 1.2 "Specify Measures" | Aplica: horas reales, velocidad, desviación por actividad |
| SP 1.3 "Specify Data Collection and Storage Procedures" | Aplica: horas en cada issue `[ACT-XX]` |
| SP 1.4 "Specify Analysis Procedures" | Aplica: comparación real vs. PERT al cierre de cada hito |
| **SG 2 "Provide Measurement Results"** | **Profundidad acotada**: SP 2.1 a SP 2.4 ocurren durante la ejecución |

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

> **Caso.** Continúa LiveStream, con la línea base de requisitos (41 RF), el alcance, la EDT y el modelo incremental ya aprobados. Entre paréntesis se indica la cláusula que respalda cada decisión.

### 3.1 Un proceso planificado, con recursos y responsables

Persona B abrió este paso como un proceso administrado (**GG 2**): redactó el orden de trabajo y el criterio de salida, un cronograma y un presupuesto que quepan en 26 semanas (**GP 2.2**). Declaró como recursos la hoja de cálculo, los Milestones y la vista Roadmap de GitHub, y los RF del Paso 2 (**GP 2.3**). Persona B quedó como responsable y Persona A como co-estimadora en el Planning Poker y revisora (**GP 2.4**, **GP 2.7**).

### 3.2 Medir el tamaño y el esfuerzo con dos técnicas

Primero se estimó el tamaño (**CMMI SP 1.2**). Con el FPA, Persona B descompuso los 41 RF en 57 funciones (10 ILF, 2 EIF, 28 EI, 9 EO y 8 EQ) y contó sus DET y RET/FTR; la complejidad salió de las matrices IFPUG y dio 260 PF sin ajustar, 296,4 PF con un VAF de 1,14. En paralelo, ambos integrantes estimaron cada RF con Planning Poker: votaron en secreto, discutieron las diferencias en una segunda ronda y registraron el argumento de cada consenso; el total fue de 343 SP. Luego se convirtió el tamaño en esfuerzo (**SP 1.4**): 4.150 h con FPA a 14 h/PF y 4.116 h con Planning Poker a 12 h/SP.

### 3.3 Cronograma con hitos y ruta crítica

Con las estimaciones, Persona B construyó el cronograma (**12207 6.3.1.3 b.1**, **SP 2.1**): 23 actividades agrupadas en los 6 hitos de la EDT, cada una con tres estimaciones PERT. La ruta crítica pasa por 15 actividades y suma 118,5 días hábiles (23,7 semanas), con σ = 4,06 días; la probabilidad de terminar en las 26 semanas del contrato es del 99,8 %. Cada hito tiene un criterio de cierre y se marcó la dependencia externa más delicada, la habilitación de suscripciones en Wompi y Nequi Negocios (**b.2**). Las personas por actividad nunca pasan de 5, la capacidad del equipo de ejecución (**b.4** parcial, **SP 2.4**).

### 3.4 Presupuesto y reservas

Persona B costeó cada actividad a 45.000 COP/h y sumó gestión continua, infraestructura en la nube, herramientas y la prueba de penetración (**b.3**, **b.5**, **b.6** parcial). El costo base es de 208.060.000 COP; con la reserva de contingencia del 10 % (que financia las contingencias de los 6 riesgos altos del Paso 5) y la de gestión del 5 %, el presupuesto total es de 240.309.300 COP, distribuido en una curva S por semana.

### 3.5 Medir para recalibrar

Como las tasas por PF y por SP son supuestos, el equipo definió cómo se corregirán con datos (**12207 6.3.7.3 a.1, a.3, a.4**, **CMMI SP 1.1, SP 1.2**): se registrarán las horas reales en cada issue de actividad (**a.5**, **SP 1.3**, **b.1**) y, al cierre de cada hito, se compararán con el PERT (**SP 1.4**). Si la desviación pasa del 15 % en dos hitos seguidos, se re-estima el resto del proyecto. La recolección y el análisis (**b.2 a b.4**, **SG 2**) ocurren durante la ejecución.

### 3.6 Revisión y línea base

Antes de cerrar, Persona A revisó los conteos del FPA y la lógica de dependencias del cronograma. El cronograma y el presupuesto se presentan al comité de la licitación junto con la propuesta (**GP 2.10**) y quedan como línea base de tiempo y costo (**GP 2.6**); todo cambio posterior debe registrarse en el historial del Project y de la wiki. La consolidación en un plan único (**b.7**, **SP 2.7**) se hace en el PMP.

---

## Resultados de las dos técnicas
| Técnica | Tamaño | Esfuerzo (horas) | Persona-mes (160 h) |
|---|---|---|---|
| FPA (IFPUG, VAF 1,14) | 296,4 PF (260 PF sin ajustar) | 4.150 | 25,9 |
| Planning Poker (41 RF, 2 votantes) | 343 SP | 4.116 | 25,7 |
| *Referencia:* PERT + gestión continua | — | 3.968 | 24,8 |

**Detalle del FPA por tipo de función** (la complejidad de cada función sale de sus conteos DET y RET/FTR con las matrices IFPUG; ver hoja `FPA`):

| Tipo | Baja | Media | Alta | PF sin ajustar |
|---|---|---|---|---|
| ILF (archivos lógicos internos) | 7 | 3 | 0 | 79 |
| EIF (archivos de interfaz externa) | 2 | 0 | 0 | 10 |
| EI (entradas externas) | 16 | 9 | 3 | 102 |
| EO (salidas externas) | 4 | 4 | 1 | 43 |
| EQ (consultas externas) | 6 | 2 | 0 | 26 |
| **Total** | | | | **260** |

**Planning Poker.** Lo hicieron los dos integrantes que planifican la propuesta (Santiago y Adrián), en dos rondas: 22 de los 41 RF tuvieron consenso en la primera ronda y 19 necesitaron discusión y segunda ronda. Después de la sesión hubo una revisión de coherencia en la que se corrigió un error de digitación (RF-01) y se bajaron dos consensos que pesaban más que RF comparables (RF-34 de 13 a 8, RF-41 de 8 a 5). Cada consenso tiene su argumento registrado en la hoja `PlanningPoker`. En la sesión, cada RF se estimó con todo lo que hay detrás de él: las funciones de datos y transacciones que lo componen, los flujos alternos, las integraciones externas y su definición de terminado (diseño detallado, pruebas, revisión del pull request e integración en el incremento). El RF más pesado es el RF-09 (transmisión WebRTC, 34 SP), seguido del chat en tiempo real (RF-15), pagos (RF-23), grabación (RF-36) y notificación de inicio (RF-39), con 21 SP cada uno.

Capacidad del equipo de desarrollo de la consultora: 5.200 h (5 personas × 26 semanas × 40 h). Las tres cifras caben en ella: PERT 3.968 h (76 %), Planning Poker 4.116 h (79 %) y FPA 4.150 h (80 %).

**Lectura de la comparación.** Las dos técnicas convergen: el Planning Poker da 34 h menos que el FPA (menos del 1 %), y ambas quedan un 4 % por encima de la suma PERT de las actividades más la gestión continua. Que dos técnicas independientes, una por tamaño funcional y otra por juicio del equipo, lleguen a valores tan cercanos da confianza en el orden de magnitud del esfuerzo. Como los SP incluyen la definición de terminado de cada historia, el Poker no se compara con las actividades de construcción del cronograma (A06 a A08, A10, A11 y A13 a A15) por separado, sino con el total: su esfuerzo se reparte entre la construcción, la integración y verificación de cada incremento, las pruebas finales y la corrección de hallazgos. El cronograma y el presupuesto se basan en el PERT, porque es la única técnica que ordena el trabajo en el tiempo; el FPA y el Poker sirven para juzgarlo, y la diferencia del 4 % queda cubierta por la reserva de contingencia. La tasa de 14 h/PF está en el extremo alto de los rangos de referencia para "sistema empresarial mediano" (10–15 h/PF) y "plataforma cloud-native madura" (8–15 h/PF), porque el tiempo real con WebRTC exige más que un sistema transaccional típico. Ambas tasas (14 h/PF y 12 h/SP) se calibran con la velocidad real tras el incremento 1.

## Cronograma: PERT y ruta crítica (días hábiles)
| ID | Actividad | Hito | Pers. | O | M | P | Pred. | te | σ | ES | EF | LS | LF | Holgura | Crítica | Sem. ini–fin |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A01 | Contrato y PMP | H1 | 5 | 4 | 5 | 8 | — | 5.33 | 0.67 | 0.0 | 5.3 | 0.0 | 5.3 | 0.0 | SÍ | 1–2 |
| A02 | Especificación de requisitos | H1 | 3 | 6 | 8 | 12 | A01 | 8.33 | 1.00 | 5.3 | 13.7 | 5.3 | 13.7 | 0.0 | SÍ | 2–3 |
| A03 | Arquitectura y diseño | H1 | 2 | 5 | 7 | 11 | A02 | 7.33 | 1.00 | 13.7 | 21.0 | 13.7 | 21.0 | 0.0 | SÍ | 3–5 |
| A04 | Prototipo WebRTC/SFU | H1 | 2 | 5 | 7 | 12 | A03 | 7.50 | 1.17 | 21.0 | 28.5 | 21.0 | 28.5 | 0.0 | SÍ | 5–6 |
| A05 | Configuración de CI/CD y entornos | H1 | 1 | 3 | 4 | 6 | A03 | 4.17 | 0.50 | 21.0 | 25.2 | 24.3 | 28.5 | 3.3 | NO | 5–6 |
| A06 | Cuentas y autenticación (RF-01 a 06) | H2 | 2 | 8 | 10 | 14 | A04, A05 | 10.33 | 1.00 | 28.5 | 38.8 | 28.5 | 38.8 | 0.0 | SÍ | 6–8 |
| A07 | Gestión de transmisiones y reproductor (RF-07 a 14) | H2 | 3 | 15 | 20 | 28 | A04, A05 | 20.50 | 2.17 | 28.5 | 49.0 | 32.7 | 53.2 | 4.2 | NO | 6–10 |
| A08 | Chat e interacción (RF-15 a 21) | H2 | 2 | 10 | 14 | 20 | A06 | 14.33 | 1.67 | 38.8 | 53.2 | 38.8 | 53.2 | 0.0 | SÍ | 8–11 |
| A09 | Integración y verificación Inc. 1 | H2 | 3 | 5 | 7 | 10 | A07, A08 | 7.17 | 0.83 | 53.2 | 60.3 | 53.2 | 60.3 | 0.0 | SÍ | 11–13 |
| A10 | Suscripciones y pagos (RF-22 a 28) | H3 | 2 | 12 | 16 | 24 | A09 | 16.67 | 2.00 | 60.3 | 77.0 | 60.3 | 77.0 | 0.0 | SÍ | 13–16 |
| A11 | Grabación y VOD (RF-36 a 38) | H3 | 2 | 8 | 11 | 16 | A09 | 11.33 | 1.33 | 60.3 | 71.7 | 65.7 | 77.0 | 5.3 | NO | 13–15 |
| A12 | Integración y verificación Inc. 2 | H3 | 3 | 4 | 6 | 9 | A10, A11 | 6.17 | 0.83 | 77.0 | 83.2 | 77.0 | 83.2 | 0.0 | SÍ | 16–17 |
| A13 | Analítica (RF-29 a 31 y 41) | H4 | 2 | 6 | 8 | 12 | A12 | 8.33 | 1.00 | 83.2 | 91.5 | 84.2 | 92.5 | 1.0 | NO | 17–19 |
| A14 | Administración y moderación (RF-32 a 35) | H4 | 2 | 7 | 9 | 13 | A12 | 9.33 | 1.00 | 83.2 | 92.5 | 83.2 | 92.5 | 0.0 | SÍ | 17–19 |
| A15 | Notificaciones (RF-39, 40) | H4 | 1 | 4 | 5 | 8 | A12 | 5.33 | 0.67 | 83.2 | 88.5 | 87.2 | 92.5 | 4.0 | NO | 17–18 |
| A16 | Integración y verificación Inc. 3 | H4 | 3 | 4 | 5 | 8 | A13, A14, A15 | 5.33 | 0.67 | 92.5 | 97.8 | 92.5 | 97.8 | 0.0 | SÍ | 19–20 |
| A17 | Pruebas de carga y estrés | H5 | 2 | 5 | 7 | 10 | A16 | 7.17 | 0.83 | 97.8 | 105.0 | 97.8 | 105.0 | 0.0 | SÍ | 20–21 |
| A18 | Pruebas de seguridad | H5 | 1 | 3 | 4 | 7 | A16 | 4.33 | 0.67 | 97.8 | 102.2 | 100.7 | 105.0 | 2.8 | NO | 20–21 |
| A19 | Pruebas de usabilidad (SUS) y piloto | H5 | 2 | 5 | 6 | 9 | A16 | 6.33 | 0.67 | 97.8 | 104.2 | 98.7 | 105.0 | 0.8 | NO | 20–21 |
| A20 | Corrección de hallazgos | H5 | 3 | 4 | 6 | 10 | A17, A18, A19 | 6.33 | 1.00 | 105.0 | 111.3 | 105.0 | 111.3 | 0.0 | SÍ | 22–23 |
| A21 | Despliegue en producción | H6 | 2 | 3 | 4 | 6 | A20 | 4.17 | 0.50 | 111.3 | 115.5 | 111.3 | 115.5 | 0.0 | SÍ | 23–24 |
| A22 | Documentación y capacitación | H6 | 2 | 3 | 4 | 6 | A19 | 4.17 | 0.50 | 104.2 | 108.3 | 111.3 | 115.5 | 7.2 | NO | 21–22 |
| A23 | Aceptación y cierre | H6 | 5 | 2 | 3 | 4 | A21, A22 | 3.00 | 0.33 | 115.5 | 118.5 | 115.5 | 118.5 | 0.0 | SÍ | 24–24 |

**Ruta crítica:** A01 → A02 → A03 → A04 → A06 → A08 → A09 → A10 → A12 → A14 → A16 → A17 → A20 → A21 → A23.
**Duración esperada:** 118.5 días hábiles (≈ 23.7 semanas), σ de la ruta crítica = 4.06 días; con 95 % de confianza, 125.2 días. El plazo contractual es 130 días (26 semanas): probabilidad de cumplirlo ≈ 99.8 % y **reserva de cronograma de 2.3 semanas** (semanas 25–26), que se gestiona como parte de la reserva de gestión.
**Observaciones de consistencia:** A08 (chat) está en la ruta crítica porque depende de A06 (cuentas), no de A07; A07 tiene holgura. Ninguna semana asigna más de 5 personas simultáneas (verificado con la columna "Personas").

## Gantt
![Gantt](gantt.png)

## Hitos (Milestones de GitHub) y sus actividades
- **H1 Inicio y planificación:** A01 (1–2), A02 (2–3), A03 (3–5), A04 (5–6), A05 (5–6)
- **H2 Incremento 1 – Núcleo:** A06 (6–8), A07 (6–10), A08 (8–11), A09 (11–13)
- **H3 Incremento 2 – Monetización y VOD:** A10 (13–16), A11 (13–15), A12 (16–17)
- **H4 Incremento 3 – Analítica y administración:** A13 (17–19), A14 (17–19), A15 (17–18), A16 (19–20)
- **H5 Pruebas finales y validación:** A17 (20–21), A18 (20–21), A19 (20–21), A20 (22–23)
- **H6 Transición y cierre:** A21 (23–24), A22 (21–22), A23 (24–24)


