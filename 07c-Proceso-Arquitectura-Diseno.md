# Paso 7c — Caracterización del proceso: Definición de arquitectura

> **Lidera:** Persona A · **Revisa:** Persona B
> **Fuentes citadas:** ISO/IEC/IEEE 12207:2017, cláusula 6.4.4 *Architecture Definition process* (texto original entre comillas, con traducción del equipo); CMMI para Desarrollo v1.3 (CMU/SEI-2010-TR-033), área *Technical Solution* (TS) y meta genérica GG 2.

---

## 1. Identificación del proceso

- **Nombre del proceso:** Definición de arquitectura (ISO/IEC/IEEE 12207:2017, 6.4.4). En el mapa de procesos ([[03a-Mapa-Procesos-Caracterizacion]]) forma parte de *Definición de arquitectura y diseño*, que agrupa 6.4.4 y 6.4.5; aquí se caracteriza la arquitectura, que es la parte donde se concentra el riesgo, y el diseño detallado de cada incremento queda como su continuación (cláusula d).
- **Relacionado con (de la tabla de selección de [[07a-Aplicacion-Normativa]]):** Calidad y Riesgos.
- **Justificación de la selección:** segundo lugar del Pareto (10 de 54 puntos). Las decisiones de WebRTC/SFU, escalado elástico y cifrado originan cuatro de los cinco RNF más exigentes (RNF-01 respuesta ≤ 2 s, RNF-02 video ≤ 3 s, RNF-03 latencia ≤ 1 s, RNF-04 disponibilidad 99,9 %, RNF-08 capacidad) y los riesgos RSG-01, 02 y 06. Un error aquí no se corrige barato después. Incluye las actividades A03 y A04 de la ruta crítica.
- **Propósito según la norma:** *"The purpose of the Architecture Definition process is to generate system architecture alternatives, to select one or more alternative(s) that frame stakeholder concerns and meet system requirements, and to express this in a set of consistent views."* (6.4.4.1)

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

**Contexto que justifica la adaptación.** Es una propuesta de licitación: la arquitectura se define a nivel de candidatas y decisión, con un prototipo que la valide (A04). Se omiten las tareas de gobierno formal de la arquitectura, que exigen una organización y un comité que el proyecto no tiene.

| Actividad / tarea de 6.4.4.3 (texto de la norma) | Decisión | Justificación |
|---|---|---|
| **a) "Prepare for architecture definition."** (*Preparar la definición de la arquitectura*) | **Se aplica** | |
| a.1) "Review pertinent information and identify key drivers of the architecture." | Se aplica | Impulsores clave: latencia ≤ 1 s, 2.000 espectadores por evento, 200 transmisiones simultáneas, 99,9 % |
| a.2) "Identify stakeholder concerns." | Se aplica | Creador (emitir sin cortes), espectador (latencia, móvil), administrador (cortar transmisiones), cliente (costo de nube) |
| a.3) "Define the Architecture Definition roadmap, approach, and strategy." | Se aplica | Se define en la fase 0 (A03), se valida con el prototipo (A04) y se congela como línea base antes del incremento 1 |
| a.4) "Define architecture evaluation criteria based on stakeholder concerns and key requirements." | Se aplica | Criterios: latencia medida, costo mensual de nube, capacidad de escalar, riesgo de integración |
| a.5) "Identify and plan for the necessary enabling systems or services needed to support the Architecture Definition process." | Se aplica | Entorno de prueba para el prototipo WebRTC y cuentas sandbox de Wompi |
| a.6) "Obtain or acquire access to the enabling systems or services to be used." | **Parcial** | Se planifica; el acceso real ocurre al iniciar la ejecución |
| **b) "Develop architecture viewpoints."** (*Desarrollar los puntos de vista de la arquitectura*) | **Parcial** | |
| b.1) "Select, adapt, or develop viewpoints and model kinds based on stakeholder concerns." | Se aplica | Cuatro vistas: lógica (módulos MOD-01 a MOD-08), despliegue (SFU, TURN, CDN), datos y seguridad |
| b.2) "Establish or identify potential architecture framework(s) to be used in developing models and views." | Se aplica | Modelo C4 (contexto, contenedores, componentes) |
| b.3) "Capture rationale for selection of framework(s), viewpoints and model kinds." | Se aplica | C4 es ligero y suficiente para un equipo de 5 desarrolladores |
| b.4) "Select or develop supporting modelling techniques and tools." | No se aplica | Se usa cualquier herramienta libre de diagramas; no amerita decisión formal |
| **c) "Develop models and views of candidate architectures."** (*Desarrollar modelos y vistas de las arquitecturas candidatas*) | **Se aplica** | |
| c.1) "Define the software system context and boundaries in terms of interfaces and interactions with external entities." | Se aplica | Límites con Wompi, PayPal, correo, push, CDN y navegadores (RI-01 a RI-07) |
| c.2) "Identify architectural entities and relationships between entities that address key stakeholder concerns and critical software system requirements." | Se aplica | Servicio de señalización, SFU, servicio de chat, servicio de pagos, servicio de grabación |
| c.3) "Allocate concepts, properties, characteristics, behaviors, functions, or constraints that are significant to architecture decisions of the software system to architectural entities." | Se aplica | Latencia → SFU y TURN; disponibilidad → autoescalado; pagos → servicio aislado con programador de cobros |
| c.4) "Select, adapt, or develop models of the candidate architectures of the software system." | Se aplica | Dos candidatas: (A) SFU gestionada por un proveedor + monolito modular; (B) SFU propia + servicios separados |
| c.5) "Compose views from the models in accordance with identified viewpoints…" | Se aplica | Vistas C4 de cada candidata |
| c.6) "Harmonize the architecture models and views with each other." | **Parcial** | Revisión cruzada entre las vistas; sin herramienta de consistencia formal |
| **d) "Relate the architecture to design."** (*Relacionar la arquitectura con el diseño*) | **Parcial** | El diseño detallado (6.4.5) se hace en cada incremento |
| d.1) "Identify software system elements that relate to architectural entities and the nature of these relationships." | Se aplica | Cada módulo MOD-XX se asigna a una entidad arquitectónica |
| d.2) "Define the interfaces and interactions among the software system elements and external entities." | Se aplica | Contratos de API internos y con Wompi/PayPal |
| d.3) "Partition, align and allocate requirements to architectural entities and system elements." | Se aplica | Trazabilidad RF/RNF → entidad (por ejemplo, RNF-03 → SFU) |
| d.4) "Map software system elements and architectural entities to design characteristics." | No se aplica | Corresponde al diseño detallado de cada incremento |
| d.5) "Define principles for the software system design and evolution." | Se aplica | Principios: servicios sin estado, pagos aislados, todo cambio de arquitectura por pull request |
| **e) "Assess architecture candidates."** (*Evaluar las arquitecturas candidatas*) | **Se aplica** | |
| e.1) "Assess each candidate architecture against constraints and requirements." | Se aplica | Contra RNF-01 a RNF-04, RNF-08 y el plazo de 26 semanas |
| e.2) "Assess each candidate architecture against stakeholder concerns using evaluation criteria." | Se aplica | Matriz ponderada con los criterios de a.4 |
| e.3) "Select the preferred architecture(s) and capture key decisions and rationale." | Se aplica | Registro de decisiones de arquitectura en la wiki |
| e.4) "Establish the architecture baseline of the selected architecture." | Se aplica | Línea base de arquitectura al cerrar el hito H1 |
| **f) "Manage the selected architecture."** (*Gestionar la arquitectura seleccionada*) | **Parcial** | |
| f.1) "Formalize the architecture governance approach and specify governance-related roles…" | No se aplica | No hay comité de arquitectura; el líder técnico decide y Persona A revisa |
| f.2) "Obtain explicit acceptance of the architecture by stakeholders." | Se aplica | Aprobación del cliente como entregable del hito H1 (cláusula 6 del contrato) |
| f.3) "Maintain concordance and completeness of the architectural entities and their architectural characteristics." | No se aplica | Se cubre con el control de cambios de f.4 |
| f.4) "Organize, assess and control evolution of the architecture models and views…" | Se aplica | Cambios a la línea base solo por pull request revisado |
| f.5) "Maintain the architecture definition and evaluation strategy." | No se aplica | La estrategia no cambia durante 6 meses |
| f.6) "Maintain traceability of the architecture." | Se aplica | La trazabilidad de d.3 se actualiza en cada incremento |
| f.7) "Provide key artifacts and information items that have been selected for baselines." | Se aplica | Documento de arquitectura y decisiones en la línea base |

## 3. Caracterización según CMMI

### 3.1 Meta y prácticas genéricas

| Meta / práctica genérica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **GG 2 "Institutionalize a Managed Process"** (*Institucionalizar un proceso administrado*) | Se aplica | La arquitectura no puede depender de la intuición de una persona |
| GP 2.2 "Plan the Process" | Se aplica | Este documento y las actividades A03 y A04 del cronograma |
| GP 2.3 "Provide Resources" | Se aplica | Líder técnico y 1 desarrollador durante A03–A04; entorno de prototipo |
| GP 2.4 "Assign Responsibility" | Se aplica | Persona A es dueña del proceso; el líder técnico ejecuta |
| GP 2.6 "Control Work Products" | Se aplica | Línea base de arquitectura bajo control de cambios |
| GP 2.7 "Identify and Involve Relevant Stakeholders" | Se aplica | Aprobación del cliente al cierre de H1 |
| GP 2.1, 2.5, 2.8, 2.9, 2.10 | No se aplica | Sin política organizacional (2.1); formación en WebRTC queda como brecha del PMP (2.5); el monitoreo del proceso se hace en Evaluación y control (2.8); sin evaluador independiente (2.9); la revisión con el cliente ya cubre 2.10 |

### 3.2 Área de proceso Solución Técnica (TS)

Propósito: *"The purpose of Technical Solution (TS) is to select, design, and implement solutions to requirements."*

| Meta / práctica específica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **SG 1 "Select Product Component Solutions"** (*Seleccionar soluciones de componentes de producto*) | Se aplica | |
| SP 1.1 "Develop Alternative Solutions and Selection Criteria" | Se aplica | Dos candidatas y criterios ponderados (equivale a 6.4.4.3 a.4 y c.4) |
| SP 1.2 "Select Product Component Solutions" | Se aplica | Equivale a 6.4.4.3 e.3 |
| **SG 2 "Develop the Design"** (*Desarrollar el diseño*) | Parcial | |
| SP 2.1 "Design the Product or Product Component" | Parcial | Solo a nivel de arquitectura; el detalle se hace por incremento |
| SP 2.2 "Establish a Technical Data Package" | No se aplica | Corresponde al diseño detallado |
| SP 2.3 "Design Interfaces Using Criteria" | Se aplica | Contratos de API con pagos, correo, push y almacenamiento |
| SP 2.4 "Perform Make, Buy, or Reuse Analyses" | Se aplica | Comprar SFU/CDN vs. construir; reutilizar librerías WebRTC |
| **SG 3 "Implement the Product Design"** | No se aplica | Corresponde al proceso de Implementación |

## 4. Narrativa de implementación consolidada

> **Caso.** Fase 0 de LiveStream, semanas 3 a 6. El líder técnico de la consultora ejecuta; Persona A es dueña del proceso. Entre paréntesis se indica la cláusula que respalda cada decisión.

**Un proceso con plan, recursos y dueño.** Persona A planificó la definición de arquitectura como un proceso administrado (**GG 2**, **GP 2.2**): se hace en las actividades A03 (arquitectura y diseño, 7,3 días) y A04 (prototipo WebRTC/SFU, 7,5 días), ambas en la ruta crítica. Asignó al líder técnico y a un desarrollador (**GP 2.3**) y quedó como responsable de que el resultado cumpla los RNF (**GP 2.4**).

**Preparar.** El líder técnico revisó los requisitos y fijó los impulsores clave (**6.4.4.3 a.1**): latencia ≤ 1 s, 2.000 espectadores por evento, 200 transmisiones simultáneas y 99,9 % de disponibilidad. Identificó las preocupaciones de cada actor (**a.2**): el creador quiere emitir sin cortes desde el navegador, el espectador quiere ver en el celular con poca demora y el cliente quiere un costo de nube predecible. Con eso definió la estrategia, que es decidir en la fase 0 y validar con prototipo (**a.3**); los criterios de evaluación, que son latencia, costo, escalado y riesgo de integración (**a.4**); y el entorno necesario, que es un servidor de prueba y la cuenta sandbox de Wompi (**a.5**, **a.6** parcial).

**Puntos de vista y candidatas.** Se eligieron cuatro vistas (lógica, despliegue, datos y seguridad) y el modelo C4, por ser ligero para un equipo de 5 (**b.1–b.3**). Se definió el contexto del sistema y sus límites con Wompi, PayPal, correo, push y CDN (**c.1**), y las entidades principales: señalización, SFU, chat, pagos y grabación (**c.2**). A cada entidad se le asignaron las propiedades que la condicionan; por ejemplo, la latencia al SFU y a los servidores TURN (**c.3**). Con eso se modelaron dos candidatas (**c.4**, **c.5**, **CMMI SP 1.1**): A, con SFU gestionada por un proveedor y monolito modular, y B, con SFU propia y servicios separados.

**Evaluar y decidir.** Las dos candidatas se compararon contra los RNF y el plazo (**e.1**) y con la matriz de criterios (**e.2**). El prototipo de A04 midió la latencia real con red degradada. En el análisis de comprar o construir (**CMMI SP 2.4**) pesó que construir una SFU propia consume semanas de la ruta crítica. Se eligió la candidata A y la decisión quedó registrada con su justificación (**e.3**, **SP 1.2**). Esa arquitectura se volvió línea base al cerrar H1 (**e.4**, **GP 2.6**), con la aprobación del cliente como entregable del hito (**f.2**, **GP 2.7**).

**Relacionar con el diseño y mantenerla.** Cada módulo MOD-XX se asignó a una entidad (**d.1**). Se definieron los contratos de API internos y con Wompi y PayPal (**d.2**, **CMMI SP 2.3**) y la trazabilidad de cada RNF a la entidad que lo cumple, por ejemplo RNF-03 → SFU (**d.3**). Se fijaron principios de evolución: servicios sin estado, pagos aislados y cambios solo por pull request (**d.5**). Durante los incrementos, todo cambio a la línea base pasa por revisión (**f.4**), la trazabilidad se actualiza (**f.6**) y el documento de arquitectura se mantiene en la línea base (**f.7**). El diseño detallado de cada módulo (**SP 2.1** parcial) se hace dentro de cada incremento.

**Resultado.** Al cerrar la fase 0, LiveStream cuenta con una arquitectura evaluada con datos del prototipo, aprobada por el cliente y trazada a los RNF críticos. Esto ataca la causa raíz de RSG-01 (latencia), RSG-02 (picos de audiencia) y RSG-06 (seguridad), y la verificación de A17 confirmará si las decisiones fueron correctas.
