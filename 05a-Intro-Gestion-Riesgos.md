# Paso 5.1 — Tailoring normativo de la gestión de riesgos

> **Lidera:** Persona A · **Revisa:** Persona B
> **Fuentes citadas:** ISO/IEC/IEEE 12207:2017, cláusula 6.3.4 (texto original en inglés entre comillas, con traducción del equipo) y CMMI para Desarrollo v1.3 (CMU/SEI-2010-TR-033), área de proceso *Risk Management* (RSKM) y meta genérica GG 2.

---

## 1. Introducción

### 1.1 Propósito del documento

Este documento describe cómo se lleva a cabo, bajo criterios normativos, la **gestión de riesgos** del proyecto LiveStream. La norma define el propósito del proceso así: *"The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually"* (12207, 6.3.4.1). El CMMI lo complementa: *"The purpose of Risk Management (RSKM) is to identify potential problems before they occur so that risk handling activities can be planned and invoked as needed across the life of the product or project to mitigate adverse impacts on achieving objectives."*

Su resultado es el **Registro de Riesgos** (línea base de riesgos del proyecto), con causa, efecto, responsable, análisis cualitativo, estrategia de respuesta y plan de acción por riesgo.

### 1.2 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[01-Extension-Modelo-Verbal]] | Supuestos de concurrencia y riesgos inferidos del dominio | Fuente de riesgos iniciales |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones y alcance | Contexto del proceso (tarea 6.3.4.3 a.2) |
| [[04c-Modelo-Ciclo-Vida]] | Modelo incremental | Define cuándo se reevalúan los riesgos (al cierre de cada incremento) |
| Issues `[RSG-XX]` + vista **Registro de Riesgos** | Los 15 riesgos con todos sus campos | Resultado de este proceso |
| [[06b-Presupuesto-Curva-S]] | Reserva de contingencia (10 %) | Financia los planes de contingencia |
| [[07e-Proceso-Evaluacion-Control]] | Control semanal del proyecto | Donde se revisan los disparadores de cada riesgo |

---

## 2. Uso y adaptación de las normas (*tailoring*)

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.4 Gestión de riesgos

**Contexto que justifica la adaptación.** LiveStream es un proyecto de 6 meses, con un solo cliente y tecnologías de alto riesgo (WebRTC, pasarela de pagos, picos de audiencia). Se aplican todas las actividades del proceso, porque los riesgos del dominio son la principal amenaza al plazo; se adaptan las tareas que suponen interesados reales disponibles o un análisis cuantitativo, para el que no hay datos históricos de proyectos similares.

| Actividad / tarea de 6.3.4.3 (texto de la norma) | Decisión | Justificación |
|---|---|---|
| **a) "Plan risk management"** (*Planificar la gestión del riesgo*) | **Se aplica** | Sin escalas y umbrales comunes, "impacto alto" significaría cosas distintas para cada integrante |
| a.1) "Define the risk management strategy." | Se aplica | Estrategia: identificación por categorías, análisis cualitativo P × I, respuesta con dueño y disparador, revisión semanal |
| a.2) "Define and record the context of the Risk Management process." | Se aplica | Se registran las categorías (técnico, pagos, legal, seguridad, gestión, negocio) y los objetivos y restricciones de [[04b-Declaracion-Alcance]] |
| **b) "Manage the risk profile"** (*Gestionar el perfil de riesgo*) | **Se aplica** | |
| b.1) "Define and record the risk thresholds and conditions under which a level of risk may be accepted." | Se aplica | Umbrales: Bajo < 8, Medio 8–14, Alto ≥ 15 (P × I en escala 1–5). Solo se aceptan sin acción los riesgos bajos o los que el cliente asume (RSG-14) |
| b.2) "Establish and maintain a risk profile." | Se aplica | El perfil de riesgo es la vista **Registro de Riesgos** del Project |
| b.3) "Periodically provide the relevant risk profile to stakeholders based upon their needs." | **Parcial** | Se comunica en la revisión de cada hito; no hay interesados reales que lo reciban semanalmente |
| **c) "Analyze risks"** (*Analizar los riesgos*) | **Se aplica** | |
| c.1) "Identify risks in the categories described in the risk management context." | Se aplica | Lluvia de ideas por categoría |
| c.2) "Estimate the likelihood of occurrence and consequences of each identified risk." | Se aplica | Probabilidad e impacto en escala 1–5 |
| c.3) "Evaluate each risk against its risk thresholds." | Se aplica | Nivel bajo, medio o alto según b.1 |
| c.4) "For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures." | Se aplica | Estrategia (evitar, transferir, mitigar, aceptar) y plan de acción en cada issue |
| **d) "Treat risks"** (*Tratar los riesgos*) | **Parcial** | Se planifica el tratamiento; la ejecución real ocurre en la fase de ejecución del proyecto |
| d.1) "Identify recommended alternatives for risk treatment." | Se aplica | Prevención y contingencia por riesgo |
| d.2) "Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable." | Parcial | Las acciones de prevención se convierten en actividades del cronograma (A04 prototipo WebRTC, A17 pruebas de carga, A18 prueba de penetración) |
| d.3) "When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually…" | Se aplica | RSG-14 (baja adopción) lo acepta el cliente y se monitorea en cada hito |
| d.4) "Once a risk treatment is selected, coordinate management action." | Se aplica | Cada respuesta tiene responsable (Assignee) |
| **e) "Monitor risks"** (*Monitorear los riesgos*) | **Se aplica** | |
| e.1) "Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed." | Se aplica | Revisión semanal de disparadores (ver [[07e-Proceso-Evaluacion-Control]]) |
| e.2) "Implement and monitor measures to evaluate the effectiveness of risk treatments." | **Parcial** | Se mide con la suma de P × I de los riesgos abiertos por hito; no se definen métricas formales de efectividad por tratamiento porque no hay datos históricos con qué compararlas |
| e.3) "Continually monitor for the emergence of new risks and sources throughout the life cycle." | Se aplica | Ejemplo real: RSG-09 se materializó durante la planificación (salida de 3 integrantes) |

**Procesos relacionados no seleccionados aquí:** *Decision Management* (6.3.3) se usa de forma implícita para elegir entre alternativas de tratamiento, pero no se caracteriza por separado; el seguimiento de los riesgos se apoya en *Project Assessment and Control* (6.3.2), caracterizado en el Paso 7.

### 2.2 CMMI — Meta y prácticas genéricas

Se persigue **GG 2 "Institutionalize a Managed Process"** (*Institucionalizar un proceso administrado*), para que la gestión de riesgos no dependa de la memoria de quien la lidera.

| Práctica genérica (CMMI v1.3) | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 "Plan the Process"** | Definir cómo se ejecutará el proceso | Este documento y las escalas del registro |
| **GP 2.3 "Provide Resources"** | Disponer de recursos | GitHub (formulario Riesgo, label `riesgo`, vista del Project), reserva de contingencia del 10 % |
| **GP 2.4 "Assign Responsibility"** | Designar responsables | Persona A lidera el proceso; cada riesgo tiene dueño (Assignee): A para producto, seguridad, contenido y legal; B para cronograma, costo, alcance, proveedores y equipo |
| **GP 2.6 "Control Work Products"** | Controlar los productos de trabajo | Cada issue `[RSG-XX]` guarda su historial; la versión inicial del registro es la línea base |
| **GP 2.7 "Identify and Involve Relevant Stakeholders"** | Involucrar a los interesados | El cliente revisa el registro de riesgos en cada hito y acepta formalmente los riesgos que se aceptan (RSG-14) |
| **GP 2.8 "Monitor and Control the Process"** | Monitorear el proceso | Revisión semanal de disparadores dentro del control del proyecto |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no hay una política organizacional de riesgos más allá del proyecto), GP 2.5 (los integrantes ya manejan el análisis P × I, así que no se programa formación aparte), GP 2.9 (no hay un auditor independiente del proceso) y GP 2.10 (la revisión con la alta gerencia se hace en las revisiones de hito del Paso 7, no por separado).

*Nota de terminología:* el modelo de referencia del curso (02a, 04a) usa "Administrar la configuración" para GP 2.6, que es el nombre de la v1.2; en la v1.3 la práctica se llama "Control Work Products". Aquí se cita la v1.3.

### 2.3 CMMI — Área de proceso Gestión de Riesgos (RSKM)

| Meta / práctica específica (CMMI v1.3) | Aplicación |
|---|---|
| **SG 1 "Prepare for Risk Management"** (*Preparar la gestión de riesgos*) | Aplica |
| SP 1.1 "Determine Risk Sources and Categories" | Aplica: seis categorías (técnico, pagos, legal, seguridad, gestión, negocio) |
| SP 1.2 "Define Risk Parameters" | Aplica: escalas 1–5 de probabilidad e impacto y umbrales de nivel |
| SP 1.3 "Establish a Risk Management Strategy" | Aplica: la estrategia de 6.3.4.3 a.1 |
| **SG 2 "Identify and Analyze Risks"** (*Identificar y analizar los riesgos*) | Aplica |
| SP 2.1 "Identify Risks" | Aplica: 15 riesgos en formato causa → efecto |
| SP 2.2 "Evaluate, Categorize, and Prioritize Risks" | Aplica: P × I y prioridad por nivel |
| **SG 3 "Mitigate Risks"** (*Mitigar los riesgos*) | Aplica parcialmente |
| SP 3.1 "Develop Risk Mitigation Plans" | Aplica: prevención, contingencia y disparador por riesgo |
| SP 3.2 "Implement Risk Mitigation Plans" | **Profundidad acotada**: solo se programan las acciones de prevención en el cronograma; su ejecución corresponde a la fase de ejecución |

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

> **Caso.** La consultora responde a la licitación de LiveStream. El plan lo elaboran Persona A y Persona B; la ejecución la haría el equipo de 5 desarrolladores de la consultora (líder técnico, 3 desarrolladores y responsable de pruebas). Entre paréntesis se indica la cláusula que respalda cada decisión.

### 3.1 Un proceso planificado, con recursos y responsables

Antes de buscar riesgos, el equipo decidió que su gestión sería un proceso administrado (**GG 2**). Persona A redactó este plan con los pasos, su orden y el criterio de salida: un registro de riesgos completo y revisado por Persona B (**GP 2.2**). Como recursos se declararon el formulario *Riesgo* de GitHub, la vista **Registro de Riesgos** del Project y una reserva de contingencia del 10 % del costo base (**GP 2.3**). Persona A quedó como dueña del proceso, y cada riesgo tendría un responsable propio según su categoría (**GP 2.4**).

### 3.2 Planificar: estrategia, contexto y parámetros

Persona A definió la estrategia (**12207 6.3.4.3 a.1**, **CMMI SP 1.3**): identificar por categorías, analizar con probabilidad × impacto, responder con dueño, disparador y contingencia, y revisar cada semana. Luego registró el contexto (**a.2**): los objetivos y restricciones de [[04b-Declaracion-Alcance]], como el plazo de 26 semanas, el 99,9 % de disponibilidad, la latencia ≤ 1 s y la dependencia de Wompi. Con eso fijó seis categorías de riesgo (**SP 1.1**) y las escalas de 1 a 5 para probabilidad e impacto (**SP 1.2**).

### 3.3 Perfil de riesgo y umbrales

Con las escalas definidas, el equipo fijó los umbrales (**6.3.4.3 b.1**): bajo por debajo de 8, medio de 8 a 14 y alto desde 15. Los riesgos altos exigen respuesta activa; los bajos pueden aceptarse con vigilancia. El perfil de riesgo quedó como la vista del Project, que se mantiene viva (**b.2**) y cuyos cambios quedan en el historial de cada issue (**GP 2.6**). Como no hay un cliente real que reciba reportes semanales, la entrega del perfil a los interesados se limita a las revisiones de hito (**b.3**, parcial).

### 3.4 Analizar: identificar, estimar y evaluar

El equipo hizo una lluvia de ideas por categoría (**6.3.4.3 c.1**, **SP 2.1**), apoyándose en la extensión del Paso 1 y en los supuestos de concurrencia. Surgieron 15 riesgos, cada uno redactado como causa → efecto; por ejemplo, RSG-01: redes inestables y servidores TURN insuficientes pueden llevar la latencia por encima de 1 s y causar abandono. A cada uno se le asignó probabilidad e impacto (**c.2**) y se comparó con los umbrales (**c.3**, **SP 2.2**): seis quedaron en nivel alto (RSG-01, 02, 03, 05, 06 y 08). Para los que superan el umbral se registró una estrategia y un plan (**c.4**).

### 3.5 Tratar: alternativas, responsables y prevención en el cronograma

Para cada riesgo se identificaron alternativas de prevención y de contingencia (**6.3.4.3 d.1**, **SP 3.1**). Las acciones de prevención de los riesgos altos se convirtieron en actividades del cronograma (**d.2**, parcial, **SP 3.2** con profundidad acotada): el prototipo WebRTC (A04) para RSG-01, las pruebas de carga al 120 % (A17) para RSG-02, la solicitud temprana de habilitación en Wompi y Nequi Negocios para RSG-03 y la prueba de penetración (A18) para RSG-06. El riesgo de baja adopción (RSG-14) lo asume el cliente y se vigila en cada hito, aunque esté por encima del umbral (**d.3**). Cada respuesta quedó con un responsable como Assignee del issue (**d.4**).

### 3.6 Monitorear: disparadores, nuevos riesgos y un riesgo que sí ocurrió

El monitoreo ocurre dentro del control semanal del proyecto (**6.3.4.3 e.1**, **GP 2.8**): se revisan los disparadores de los riesgos altos y se reevalúan probabilidades al cierre de cada incremento. La efectividad del tratamiento se sigue con la suma de P × I de los riesgos abiertos por hito (**e.2**, parcial). Y la búsqueda de riesgos nuevos es continua (**e.3**): durante la propia planificación se materializó RSG-09, cuando 3 de los 5 integrantes salieron del equipo. Se activó su contingencia: los artefactos se reasignaron entre Persona A y Persona B y se mantuvo la revisión cruzada obligatoria.

### 3.7 Resultado

El proyecto cuenta con un registro de 15 riesgos priorizados, con dueño y plan de acción, cuyos tratamientos de prevención ya están en el cronograma y cuyo costo de contingencia está en el presupuesto. El proceso quedó documentado y con responsables (**GG 2**), de modo que el registro sigue vivo durante toda la ejecución.

---

> El Registro de Riesgos completo se lleva como **Issues** con label `riesgo` (vista "Registro de Riesgos" del Project). Su contenido base está en [[05b-Registro-Riesgos]].
