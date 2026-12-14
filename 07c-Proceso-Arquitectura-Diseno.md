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

**Contexto que justifica la adaptación.** La arquitectura se define en la fase 0 a nivel de candidatas y decisión, con un prototipo que la valide (A04), y el diseño detallado se hace en cada incremento. Se omiten las tareas de gobierno formal de la arquitectura, que exigen una organización y un comité que el proyecto no tiene.

**Regla de decisión.** Una actividad se marca *Se aplica* solo si todas sus tareas se aplican; *Parcial* si al menos una tarea es parcial o no se aplica; *No se aplica* si ninguna se aplica. La misma regla vale para las metas del CMMI respecto a sus prácticas. En cada actividad y meta se indica qué tareas o prácticas la dejan en parcial.

| Actividad / tarea de 6.4.4.3 (texto de la norma) | Decisión | Justificación |
|---|---|---|
| **a) "Prepare for architecture definition."** (*Preparar la definición de la arquitectura*) | **Se aplica** | Sus 6 tareas se aplican |
| a.1) "Review pertinent information and identify key drivers of the architecture." | Se aplica | Impulsores clave tomados de los RNF y del modelo verbal: latencia ≤ 1 s (RNF-03), 2.000 espectadores por evento y 200 transmisiones simultáneas (RNF-08), 99,9 % de disponibilidad (RNF-04) y cobros recurrentes con Wompi, Nequi y PayPal. Encaja porque son los requisitos que más restringen la arquitectura de una plataforma de video en vivo |
| a.2) "Identify stakeholder concerns." | Se aplica | Creador (emitir sin cortes desde el navegador), espectador (poca latencia, uso en celular), administrador (poder cortar transmisiones y auditar) y cliente (costo de nube predecible). Cada preocupación se convierte en un criterio de evaluación (a.4) |
| a.3) "Define the Architecture Definition roadmap, approach, and strategy." | Se aplica | Se define en la fase 0 (A03), se valida con el prototipo (A04) y se congela como línea base antes del incremento 1 |
| a.4) "Define architecture evaluation criteria based on stakeholder concerns and key requirements." | Se aplica | Criterios ponderados: latencia medida en el prototipo, costo mensual de nube, capacidad de escalar a 20.000 espectadores y riesgo de integración. Encaja porque permiten comparar las candidatas con datos y no por preferencia del equipo |
| a.5) "Identify and plan for the necessary enabling systems or services needed to support the Architecture Definition process." | Se aplica | Servidor de prueba en la nube para el prototipo WebRTC, una SFU de prueba del proveedor candidato y cuentas sandbox de Wompi y PayPal. Encaja porque la decisión depende de medir la latencia real, no de suponerla |
| a.6) "Obtain or acquire access to the enabling systems or services to be used." | Se aplica | El servidor de prueba, la SFU de prueba y las cuentas sandbox se obtienen al iniciar A03, antes del prototipo de A04. No dependen del cliente ni de habilitaciones de producción, así que el acceso queda listo dentro de la fase 0 |
| **b) "Develop architecture viewpoints."** (*Desarrollar los puntos de vista de la arquitectura*) | **Parcial** | b.1 a b.3 se aplican y b.4 no se aplica |
| b.1) "Select, adapt, or develop viewpoints and model kinds based on stakeholder concerns." | Se aplica | Cuatro vistas: lógica (módulos MOD-01 a MOD-08), despliegue (SFU, TURN, CDN), datos y seguridad |
| b.2) "Establish or identify potential architecture framework(s) to be used in developing models and views." | Se aplica | Modelo C4 (contexto, contenedores, componentes) |
| b.3) "Capture rationale for selection of framework(s), viewpoints and model kinds." | Se aplica | Se registra por qué se eligió C4: es ligero, lo entiende el cliente sin formación en notaciones y alcanza para un equipo de 5 desarrolladores |
| b.4) "Select or develop supporting modelling techniques and tools." | No se aplica | No se toma una decisión formal de herramientas: con C4 sirve cualquier herramienta libre de diagramas, y el modelo vive como imagen y texto en el repositorio. La tarea tiene sentido cuando la herramienta condiciona el modelo (por ejemplo, SysML o un repositorio de arquitectura), que no es el caso |
| **c) "Develop models and views of candidate architectures."** (*Desarrollar modelos y vistas de las arquitecturas candidatas*) | **Parcial** | c.1 a c.5 se aplican; c.6 es parcial |
| c.1) "Define the software system context and boundaries in terms of interfaces and interactions with external entities." | Se aplica | Límites con Wompi, PayPal, correo, push, CDN y navegadores (RI-01 a RI-07) |
| c.2) "Identify architectural entities and relationships between entities that address key stakeholder concerns and critical software system requirements." | Se aplica | Servicio de señalización, SFU, servicio de chat, servicio de pagos, servicio de grabación |
| c.3) "Allocate concepts, properties, characteristics, behaviors, functions, or constraints that are significant to architecture decisions of the software system to architectural entities." | Se aplica | Latencia → SFU y TURN; disponibilidad → autoescalado; pagos → servicio aislado con programador de cobros |
| c.4) "Select, adapt, or develop models of the candidate architectures of the software system." | Se aplica | Dos candidatas: (A) SFU gestionada por un proveedor + monolito modular; (B) SFU propia + servicios separados |
| c.5) "Compose views from the models in accordance with identified viewpoints…" | Se aplica | Vistas C4 de cada candidata |
| c.6) "Harmonize the architecture models and views with each other." | **Parcial** | Las vistas se armonizan con una revisión cruzada en la sesión de arquitectura: el líder técnico y Persona A comprueban que cada contenedor de la vista lógica aparezca en la de despliegue y que los datos personales de la vista de datos estén protegidos en la de seguridad. Es parcial porque no se usa una herramienta que verifique la consistencia de forma sistemática; con 4 vistas mantenidas a mano, la revisión cruzada basta |
| **d) "Relate the architecture to design."** (*Relacionar la arquitectura con el diseño*) | **Parcial** | d.1, d.2, d.3 y d.5 se aplican; d.4 no se aplica, porque el diseño detallado (6.4.5) se hace en cada incremento |
| d.1) "Identify software system elements that relate to architectural entities and the nature of these relationships." | Se aplica | Cada módulo MOD-XX se asigna a una entidad arquitectónica |
| d.2) "Define the interfaces and interactions among the software system elements and external entities." | Se aplica | Contratos de API internos y con Wompi/PayPal |
| d.3) "Partition, align and allocate requirements to architectural entities and system elements." | Se aplica | Trazabilidad RF/RNF → entidad (por ejemplo, RNF-03 → SFU) |
| d.4) "Map software system elements and architectural entities to design characteristics." | No se aplica | Asignar elementos a características de diseño detallado (estructuras de datos, algoritmos y patrones internos de cada módulo) es trabajo del diseño (6.4.5), que en el modelo incremental se hace al inicio de cada incremento y no en la fase 0 |
| d.5) "Define principles for the software system design and evolution." | Se aplica | Principios: servicios sin estado, pagos aislados, todo cambio de arquitectura por pull request |
| **e) "Assess architecture candidates."** (*Evaluar las arquitecturas candidatas*) | **Se aplica** | Sus 4 tareas se aplican |
| e.1) "Assess each candidate architecture against constraints and requirements." | Se aplica | Contra RNF-01 a RNF-04, RNF-08 y el plazo de 26 semanas |
| e.2) "Assess each candidate architecture against stakeholder concerns using evaluation criteria." | Se aplica | Matriz ponderada con los criterios de a.4 |
| e.3) "Select the preferred architecture(s) and capture key decisions and rationale." | Se aplica | Cada decisión queda en un registro de decisiones de arquitectura (ADR) en la carpeta `docs/adr` del repositorio, con contexto, alternativas, decisión y consecuencias |
| e.4) "Establish the architecture baseline of the selected architecture." | Se aplica | Línea base de arquitectura al cerrar el hito H1 |
| **f) "Manage the selected architecture."** (*Gestionar la arquitectura seleccionada*) | **Parcial** | f.2 a f.7 se aplican; f.1 no se aplica |
| f.1) "Formalize the architecture governance approach and specify governance-related roles…" | No se aplica | No se formaliza un esquema de gobierno con arquitecto, junta de arquitectura o comité de cambios: el proyecto tiene un solo líder técnico, que decide, y Persona A revisa. El control que busca la tarea se logra con los pull requests revisados de f.4, sin crear roles que un equipo de 5 no puede sostener |
| f.2) "Obtain explicit acceptance of the architecture by stakeholders." | Se aplica | Aprobación del cliente como entregable del hito H1 (cláusula 6 del contrato) |
| f.3) "Maintain concordance and completeness of the architectural entities and their architectural characteristics." | Se aplica | En la revisión de arquitectura al inicio de cada incremento se comprueba que cada entidad siga teniendo sus características asignadas y que todo RNF esté atendido por un elemento y un ADR (cobertura de trazabilidad, [[E2-03c-KPI-Arquitectura-Diseno]]) |
| f.4) "Organize, assess and control evolution of the architecture models and views…" | Se aplica | Cambios a la línea base solo por pull request revisado |
| f.5) "Maintain the architecture definition and evaluation strategy." | Se aplica | En esa misma revisión por incremento se confirma si la estrategia y los criterios de a.4 siguen siendo válidos con las mediciones del incremento anterior (por ejemplo, la latencia medida); si una medición los invalida, se ajustan con un ADR |
| f.6) "Maintain traceability of the architecture." | Se aplica | La trazabilidad de d.3 se actualiza en cada incremento |
| f.7) "Provide key artifacts and information items that have been selected for baselines." | Se aplica | Documento de arquitectura y decisiones en la línea base |

## 3. Caracterización según CMMI

### 3.1 Meta y prácticas genéricas

| Meta / práctica genérica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **GG 2 "Institutionalize a Managed Process"** (*Institucionalizar un proceso administrado*) | **Parcial** | Se aplican 7 prácticas, GP 2.5 es parcial y GP 2.1 y 2.9 no se aplican. La arquitectura no puede depender de la intuición de una persona |
| GP 2.2 "Plan the Process" | Se aplica | Este documento y las actividades A03 y A04 del cronograma, con su criterio de cierre en el hito H1 |
| GP 2.3 "Provide Resources" | Se aplica | Líder técnico y 1 desarrollador durante A03–A04; servidor y SFU de prueba para el prototipo |
| GP 2.4 "Assign Responsibility" | Se aplica | Persona A es dueña del proceso; el líder técnico ejecuta |
| GP 2.5 "Train People" | Parcial | WebRTC es tecnología nueva para el equipo. Hay autoformación en WebRTC y en la API de Wompi durante la fase 0, al construir el prototipo, pero sin un plan de formación ni horas presupuestadas aparte (brecha del PMP, 5.1.4) |
| GP 2.6 "Control Work Products" | Se aplica | Línea base de arquitectura y ADR bajo control de cambios en el repositorio |
| GP 2.7 "Identify and Involve Relevant Stakeholders" | Se aplica | El cliente aprueba la arquitectura al cierre de H1 (f.2) |
| GP 2.8 "Monitor and Control the Process" | Se aplica | El proceso se monitorea con sus 3 KPI (validación temprana de los RNF críticos, cambios a la línea base y cobertura de trazabilidad) en la revisión de arquitectura de cada incremento ([[E2-03c-KPI-Arquitectura-Diseno]]) |
| GP 2.10 "Review Status with Higher Level Management" | Se aplica | La arquitectura se presenta en la revisión del hito H1 con el cliente, y sus cambios se reportan en las revisiones de los hitos siguientes |
| GP 2.1, 2.9 | No se aplica | Sin política organizacional: la consultora no tiene políticas escritas de arquitectura (2.1); no hay un evaluador independiente del equipo que compruebe que el proceso se sigue (2.9) |
| **GG 3 "Institutionalize a Defined Process"** (*Institucionalizar un proceso definido*) | No se aplica | El proceso se lleva hasta el nivel de capacidad 2 (proceso administrado). El nivel 3 exige que el proceso del proyecto se derive del conjunto de procesos estándar de la organización con sus guías de adaptación, y la consultora no tiene ese conjunto definido; además, GG 2 no se cumple completa. Ver la sección 4 de [[07a-Aplicacion-Normativa]] |
| GP 3.1 "Establish a Defined Process" | No se aplica | No hay un proceso estándar de la organización del cual derivar este: el proceso se define directamente en esta página y en el PMP |
| GP 3.2 "Collect Process Related Experiences" | No se aplica | La práctica pide aportar las experiencias a los activos de procesos de la organización. Las lecciones del proyecto se recogen en las retrospectivas de hito y en los ciclos PDCA, pero se usan dentro del mismo proyecto (GP 2.8), no en un repositorio organizacional |

### 3.2 Área de proceso Solución Técnica (TS)

Propósito: *"The purpose of Technical Solution (TS) is to select, design, and implement solutions to requirements."*

| Meta / práctica específica (CMMI v1.3) | Decisión | Justificación |
|---|---|---|
| **SG 1 "Select Product Component Solutions"** (*Seleccionar soluciones de componentes de producto*) | Se aplica | Sus 2 prácticas se aplican |
| SP 1.1 "Develop Alternative Solutions and Selection Criteria" | Se aplica | Dos candidatas y criterios ponderados (equivale a 6.4.4.3 a.4 y c.4) |
| SP 1.2 "Select Product Component Solutions" | Se aplica | Equivale a 6.4.4.3 e.3 |
| **SG 2 "Develop the Design"** (*Desarrollar el diseño*) | Parcial | SP 2.3 y 2.4 se aplican; SP 2.1 es parcial y SP 2.2 no se aplica |
| SP 2.1 "Design the Product or Product Component" | Parcial | En la fase 0 se diseña el producto a nivel de arquitectura (entidades, interfaces y principios). El diseño detallado de cada componente se hace al inicio de cada incremento, fuera de este proceso |
| SP 2.2 "Establish a Technical Data Package" | No se aplica | El paquete de datos técnicos (especificaciones detalladas de cada componente para construirlo) corresponde al diseño detallado de cada incremento |
| SP 2.3 "Design Interfaces Using Criteria" | Se aplica | Contratos de API con pagos, correo, push y almacenamiento |
| SP 2.4 "Perform Make, Buy, or Reuse Analyses" | Se aplica | Comprar SFU/CDN vs. construir; reutilizar librerías WebRTC |
| **SG 3 "Implement the Product Design"** (*Implementar el diseño del producto*) | No se aplica | Sus prácticas, SP 3.1 (implementar el diseño) y SP 3.2 (documentación de soporte), corresponden al proceso de Implementación (6.4.7), que no es un proceso crítico seleccionado |

## 4. Narrativa de implementación consolidada

> **Caso.** Fase 0 de LiveStream, semanas 3 a 6. El líder técnico de la consultora ejecuta; Persona A es dueña del proceso. Entre paréntesis se indica la cláusula que respalda cada decisión.

**Un proceso con plan, recursos y dueño.** Persona A planificó la definición de arquitectura como un proceso administrado (**GG 2** parcial, **GP 2.2**): se hace en las actividades A03 (arquitectura y diseño, 7,3 días) y A04 (prototipo WebRTC/SFU, 7,5 días), ambas en la ruta crítica. Asignó al líder técnico y a un desarrollador (**GP 2.3**) y quedó como responsable de que el resultado cumpla los RNF (**GP 2.4**).

**Preparar.** El líder técnico revisó los requisitos y fijó los impulsores clave (**6.4.4.3 a.1**): latencia ≤ 1 s, 2.000 espectadores por evento, 200 transmisiones simultáneas y 99,9 % de disponibilidad. Identificó las preocupaciones de cada actor (**a.2**): el creador quiere emitir sin cortes desde el navegador, el espectador quiere ver en el celular con poca demora y el cliente quiere un costo de nube predecible. Con eso definió la estrategia, que es decidir en la fase 0 y validar con prototipo (**a.3**); los criterios de evaluación, que son latencia, costo, escalado y riesgo de integración (**a.4**); y el entorno necesario, que es un servidor de prueba, una SFU de prueba y las cuentas sandbox de Wompi y PayPal, obtenidos al iniciar A03 (**a.5**, **a.6**). El líder técnico y un desarrollador se forman en WebRTC y en la API de Wompi mientras construyen el prototipo (**GP 2.5** parcial).

**Puntos de vista y candidatas.** Se eligieron cuatro vistas (lógica, despliegue, datos y seguridad) y el modelo C4, por ser ligero para un equipo de 5 (**b.1–b.3**). Las cuatro vistas se armonizan con una revisión cruzada, sin herramienta de consistencia (**c.6** parcial). Se definió el contexto del sistema y sus límites con Wompi, PayPal, correo, push y CDN (**c.1**), y las entidades principales: señalización, SFU, chat, pagos y grabación (**c.2**). A cada entidad se le asignaron las propiedades que la condicionan; por ejemplo, la latencia al SFU y a los servidores TURN (**c.3**). Con eso se modelaron dos candidatas (**c.4**, **c.5**, **CMMI SP 1.1**): A, con SFU gestionada por un proveedor y monolito modular, y B, con SFU propia y servicios separados.

**Evaluar y decidir.** Las dos candidatas se compararon contra los RNF y el plazo (**e.1**) y con la matriz de criterios (**e.2**). El prototipo de A04 midió la latencia real con red degradada. En el análisis de comprar o construir (**CMMI SP 2.4**) pesó que construir una SFU propia consume semanas de la ruta crítica. Se eligió la candidata A y la decisión quedó registrada con su justificación en un ADR (**e.3**, **SP 1.2**). Esa arquitectura se volvió línea base al cerrar H1 (**e.4**, **GP 2.6**), con la aprobación del cliente como entregable del hito (**f.2**, **GP 2.7**).

**Relacionar con el diseño y mantenerla.** Cada módulo MOD-XX se asignó a una entidad (**d.1**). Se definieron los contratos de API internos y con Wompi y PayPal (**d.2**, **CMMI SP 2.3**) y la trazabilidad de cada RNF a la entidad que lo cumple, por ejemplo RNF-03 → SFU (**d.3**). Se fijaron principios de evolución: servicios sin estado, pagos aislados y cambios solo por pull request (**d.5**). Durante los incrementos, todo cambio a la línea base pasa por revisión (**f.4**), la trazabilidad se actualiza (**f.6**) y el documento de arquitectura se mantiene en la línea base (**f.7**). Al inicio de cada incremento, una revisión de arquitectura comprueba que las entidades y los RNF sigan cubiertos (**f.3**) y que la estrategia y los criterios sigan vigentes (**f.5**); su resultado se presenta en la revisión del hito (**GP 2.10**) y alimenta los KPI del proceso (**GP 2.8**). El diseño detallado de cada módulo (**SP 2.1** parcial) se hace dentro de cada incremento.

**Resultado.** Al cerrar la fase 0, LiveStream cuenta con una arquitectura evaluada con datos del prototipo, aprobada por el cliente y trazada a los RNF críticos. Esto ataca la causa raíz de RSG-01 (latencia), RSG-02 (picos de audiencia) y RSG-06 (seguridad), y la verificación de A17 confirmará si las decisiones fueron correctas.
