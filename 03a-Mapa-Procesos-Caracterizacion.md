# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

En esta página se caracteriza el mapa de procesos completo de LiveStream: 4 procesos estratégicos, 4 de apoyo y 7 clave. Los 7 procesos clave (los técnicos del ciclo de vida) también quedan representados en `docs/mapa-procesos.md`, generado por el workflow `mapa-procesos-flujo-unico.yml`. Se usa el flujo único porque el modelo de ciclo de vida es incremental ([[04c-Modelo-Ciclo-Vida]]): la cadena técnica es secuencial y se repite en cada incremento, sin ramas que corran en paralelo.

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí (sección 3.1) |
| De apoyo | Solo aquí (sección 3.2) |
| Clave / misional | Aquí (sección 3.3) **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

La ISO/IEC/IEEE 12207:2017 define 30 procesos. El mapa tiene **15 procesos seleccionados**, que cubren 17 de la norma, porque dos de ellos agrupan procesos que se ejecutan juntos (6.4.2 con 6.4.3 y 6.4.4 con 6.4.5). Otros **4 se integran** dentro de un proceso seleccionado, porque el proyecto necesita sus resultados pero no justifica gestionarlos por separado, y **9 se excluyen**.

| Grupo de la norma | Cláusula | Proceso | Decisión | Justificación |
|---|---|---|---|---|
| Acuerdo | 6.1.1 | Adquisición | Excluido | La consultora no adquiere un sistema; los servicios que compra (nube, prueba de penetración) se tratan en el plan de compras del PMP. |
| Acuerdo | 6.1.2 | Suministro | **Seleccionado** | Somos el proveedor que responde a la licitación. |
| Organizacional | 6.2.1 | Gestión del modelo de ciclo de vida | **Seleccionado** | Fija el modelo incremental y el tailoring. |
| Organizacional | 6.2.2 | Gestión de infraestructura | Excluido | Se usa la infraestructura existente de la consultora y servicios en la nube contratados. |
| Organizacional | 6.2.3 | Gestión del portafolio | Excluido | Es un solo proyecto; el portafolio es responsabilidad de la dirección de la consultora. |
| Organizacional | 6.2.4 | Gestión de recursos humanos | Excluido | El equipo de ejecución ya está conformado; no hay contratación durante el proyecto. |
| Organizacional | 6.2.5 | Gestión de la calidad | Excluido | Es la política de calidad de la organización; en el proyecto la cubre Aseguramiento de la calidad (6.3.8). |
| Organizacional | 6.2.6 | Gestión del conocimiento | Excluido | Las lecciones aprendidas se recogen en el cierre del proyecto (PMP 7.2), sin un proceso organizacional aparte. |
| Gestión técnica | 6.3.1 | Planificación del proyecto | **Seleccionado** | Alcance, estimación, cronograma y presupuesto. |
| Gestión técnica | 6.3.2 | Evaluación y control del proyecto | **Seleccionado** | Seguimiento semanal y por hito. |
| Gestión técnica | 6.3.3 | Gestión de decisiones | Integrado en 6.3.2 | Las decisiones de avance se toman en las revisiones de hito, las de alcance con orden de cambio y las técnicas en Arquitectura (PMP 8.2). |
| Gestión técnica | 6.3.4 | Gestión de riesgos | **Seleccionado** | Riesgos técnicos y de pagos de alto impacto. |
| Gestión técnica | 6.3.5 | Gestión de configuración | **Seleccionado** | Código, wiki e issues bajo control de versiones. |
| Gestión técnica | 6.3.6 | Gestión de la información | Integrado en 6.3.5 | La información del proyecto vive en el repositorio y su wiki, bajo el mismo control de versiones (PMP 8.5). |
| Gestión técnica | 6.3.7 | Medición | **Seleccionado** | Alimenta el control y verifica los umbrales. |
| Gestión técnica | 6.3.8 | Aseguramiento de la calidad | **Seleccionado** | Cumplimiento del plan y de los RNF. |
| Técnico | 6.4.1 | Análisis de negocio o misión | Integrado en Definición de requisitos | Las necesidades de negocio NN-01 a NN-07 se definieron en la extensión del modelo verbal y 02c. |
| Técnico | 6.4.2 | Definición de necesidades y requisitos de interesados | **Seleccionado** (con 6.4.3) | Necesidades NI y su tailoring en 02a. |
| Técnico | 6.4.3 | Definición de requisitos del sistema/software | **Seleccionado** (con 6.4.2) | 41 RF y 14 RNF; se gestionan como un solo proceso de requisitos. |
| Técnico | 6.4.4 | Definición de arquitectura | **Seleccionado** (con 6.4.5) | SFU/WebRTC, pagos y escalabilidad (tailoring en 07c). |
| Técnico | 6.4.5 | Definición del diseño | **Seleccionado** (con 6.4.4) | El diseño detallado se hace al inicio de cada incremento. |
| Técnico | 6.4.6 | Análisis del sistema | Integrado en Arquitectura y diseño | Los análisis de capacidad y latencia se hacen con el prototipo WebRTC de la fase 0. |
| Técnico | 6.4.7 | Implementación | **Seleccionado** | Construcción de los 3 incrementos. |
| Técnico | 6.4.8 | Integración | **Seleccionado** | WebRTC, chat, pagos y almacenamiento. |
| Técnico | 6.4.9 | Verificación | **Seleccionado** | Un informe de verificación por incremento (tailoring en 07d). |
| Técnico | 6.4.10 | Transición | **Seleccionado** | Despliegue en producción y entrega. |
| Técnico | 6.4.11 | Validación | **Seleccionado** | SUS y piloto con usuarios. |
| Técnico | 6.4.12 | Operación | Excluido | El proyecto termina en la transición; la operación queda a cargo del cliente. |
| Técnico | 6.4.13 | Mantenimiento | Excluido | Solo hay soporte de garantía por 90 días (contrato, cláusula 9); el mantenimiento posterior requiere otro contrato. |
| Técnico | 6.4.14 | Disposición | Excluido | No hay sistema anterior que retirar ni retiro previsto del producto. |

## 3. Caracterización de los procesos seleccionados

### 3.1 Procesos estratégicos

### Proceso: Suministro (6.1.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** Somos la consultora que responde a la licitación; el contrato y la aceptación del cliente rigen todo el proyecto.
- **Entradas:** Solicitud del cliente (enunciado/RFP), propuesta, contrato
- **Actividades:** Preparar la propuesta, acordar el contrato, ejecutarlo, entregar el producto y cerrar con el acta de aceptación
- **Salidas:** Contrato firmado, actas de aceptación de hitos y acta final
- **Recursos:** Gerente de proyecto de la consultora, plantilla de contrato

### Proceso: Planificación del proyecto (6.3.1)

- **Tipo:** Estratégico
- **Justificación de la selección:** Define alcance, EDT, cronograma y presupuesto; una mala estimación es causa frecuente de desvíos.
- **Entradas:** Contrato, extensión del modelo verbal, requisitos de alto nivel (se actualiza con la línea base de requisitos en H1)
- **Actividades:** Definir alcance y EDT, estimar esfuerzo (FPA, Planning Poker, PERT), elaborar cronograma, presupuesto y plan de recursos
- **Salidas:** PMP, línea base de alcance, cronograma y costo
- **Recursos:** Los 2 integrantes que gestionan el plan, hoja de estimación, GitHub Projects

### Proceso: Gestión del modelo de ciclo de vida (6.2.1)

- **Tipo:** Estratégico
- **Justificación de la selección:** Fija el modelo incremental y qué procesos se aplican y cómo.
- **Entradas:** Procesos de la 12207, restricciones del proyecto (plazo, equipo, riesgos técnicos)
- **Actividades:** Elegir el modelo de ciclo de vida, adaptar los procesos (tailoring) y revisar el modelo al cierre de cada incremento
- **Salidas:** Modelo de ciclo de vida incremental, procesos adaptados
- **Recursos:** Norma 12207, CMMI-DEV v1.3, wiki

### Proceso: Evaluación y control del proyecto (6.3.2)

- **Tipo:** Estratégico
- **Justificación de la selección:** Detecta desvíos de cronograma y costo en cada incremento; incluye la gestión de decisiones (6.3.3).
- **Entradas:** PMP, avance real, informes de medición
- **Actividades:** Seguimiento semanal, revisión de hitos con el cliente, decisiones de avance y acciones correctivas
- **Salidas:** Informes de estado, acciones correctivas, cambios aprobados
- **Recursos:** GitHub Project, Milestones, reunión semanal

### 3.2 Procesos de apoyo

### Proceso: Gestión de riesgos (6.3.4)

- **Tipo:** De apoyo
- **Justificación de la selección:** WebRTC, pagos y picos de audiencia son riesgos de alto impacto; empieza en la fase 0 y sigue todo el proyecto. Se clasifica como de apoyo porque no define la dirección del proyecto ni construye el producto: el software podría desarrollarse sin prever riesgos, solo que con más probabilidad de fallar. Su papel es respaldar a los demás procesos con prevención y contingencias.
- **Entradas:** Alcance, requisitos, cronograma, presupuesto
- **Actividades:** Planificar la gestión, identificar, analizar (P × I), tratar y monitorear los riesgos
- **Salidas:** Registro de riesgos RSG-01 a RSG-15 con planes de respuesta
- **Recursos:** Issues [RSG-XX], matriz probabilidad × impacto

### Proceso: Gestión de configuración (6.3.5)

- **Tipo:** De apoyo
- **Justificación de la selección:** Controla las versiones entre los 5 desarrolladores y los 2 integrantes; incluye la gestión de la información del proyecto (6.3.6).
- **Entradas:** Código, wiki, issues, documentos
- **Actividades:** Identificar ítems de configuración, controlar cambios, establecer líneas base por hito, versionar
- **Salidas:** Líneas base, historial de cambios, versiones etiquetadas
- **Recursos:** Git, ramas, pull requests, wiki

### Proceso: Aseguramiento de la calidad (6.3.8)

- **Tipo:** De apoyo
- **Justificación de la selección:** Asegura el cumplimiento de los RNF (SUS ≥ 80, 99,9 %, latencia ≤ 1 s).
- **Entradas:** PMP, productos de trabajo, criterios de calidad (RNF)
- **Actividades:** Revisiones cruzadas entre integrantes, revisión de cumplimiento del proceso y del producto, gestión de no conformidades
- **Salidas:** Informes de calidad, no conformidades y acciones correctivas
- **Recursos:** Listas de verificación, revisión entre pares

### Proceso: Medición (6.3.7)

- **Tipo:** De apoyo
- **Justificación de la selección:** Da los datos con que se controlan el avance y los umbrales de calidad.
- **Entradas:** Necesidades de información del proyecto, datos de avance y de calidad
- **Actividades:** Definir métricas, recolectar, analizar y reportar
- **Salidas:** Informes de medición (entrada de Evaluación y control)
- **Recursos:** Hojas de cálculo, herramientas de monitoreo

### 3.3 Procesos clave / misionales

> Estos 7 procesos, además de caracterizarse aquí, quedan representados en `docs/mapa-procesos.md` mediante el workflow `mapa-procesos-flujo-unico.yml`.

### Proceso: Definición de requisitos (6.4.2 y 6.4.3)

- **Tipo:** Clave
- **Justificación de la selección:** Base de todo el desarrollo; incluye el análisis de negocio (6.4.1). Se ejecuta en la fase 0 y se ajusta por control de cambios.
- **Entradas:** Necesidades de negocio e interesados, extensión del modelo verbal
- **Actividades:** Analizar el negocio, elicitar, analizar, especificar y validar requisitos
- **Salidas:** 41 RF, 14 RNF, 8 interfaces, trazabilidad a necesidades
- **Recursos:** BABOK v3, issues de requisitos

### Proceso: Definición de arquitectura y diseño (6.4.4 y 6.4.5)

- **Tipo:** Clave
- **Justificación de la selección:** Define SFU/WebRTC, pagos, almacenamiento y escalabilidad; incluye el análisis del sistema (6.4.6).
- **Entradas:** Requisitos, RNF
- **Actividades:** Definir la arquitectura (fase 0, con prototipo WebRTC), evaluar alternativas y diseñar los componentes de cada incremento
- **Salidas:** Documento de arquitectura, diseño por incremento
- **Recursos:** UML/C4, prototipo WebRTC

### Proceso: Implementación (6.4.7)

- **Tipo:** Clave
- **Justificación de la selección:** Construye cada uno de los 3 incrementos.
- **Entradas:** Diseño, requisitos del incremento
- **Actividades:** Programar, pruebas unitarias, revisión de código
- **Salidas:** Software del incremento
- **Recursos:** Equipo de ejecución de 5 desarrolladores, IDE, Git, CI

### Proceso: Integración (6.4.8)

- **Tipo:** Clave
- **Justificación de la selección:** Integra WebRTC, chat, pagos y almacenamiento.
- **Entradas:** Componentes implementados
- **Actividades:** Integrar, probar interfaces, resolver defectos
- **Salidas:** Incremento integrado
- **Recursos:** Entorno de integración, Wompi y PayPal en modo sandbox

### Proceso: Verificación (6.4.9)

- **Tipo:** Clave
- **Justificación de la selección:** Comprueba que cada incremento cumple los requisitos, incluidas carga y estrés.
- **Entradas:** Incremento integrado, plan de verificación
- **Actividades:** Revisión entre pares, pruebas funcionales, de carga y de seguridad
- **Salidas:** Informe de verificación por incremento
- **Recursos:** Herramientas de prueba de carga y seguridad

### Proceso: Validación (6.4.11)

- **Tipo:** Clave
- **Justificación de la selección:** Comprueba que el producto cumple las necesidades reales (SUS ≥ 80).
- **Entradas:** Producto verificado, usuarios piloto
- **Actividades:** Pruebas de usabilidad (SUS), piloto con usuarios
- **Salidas:** Informe de validación
- **Recursos:** Usuarios piloto, cuestionario SUS

### Proceso: Transición (6.4.10)

- **Tipo:** Clave
- **Justificación de la selección:** Despliega en producción y entrega al cliente.
- **Entradas:** Producto validado, plan de despliegue
- **Actividades:** Desplegar en producción, capacitar, entregar documentación
- **Salidas:** Producto en producción, acta de entrega
- **Recursos:** Infraestructura en la nube, manuales

## 4. Diagrama del mapa de procesos

![Mapa de procesos de LiveStream](mapa-procesos.png)

**Cómo leerlo:** el diagrama tiene tres franjas: estratégicos arriba, clave en el centro y apoyo abajo. El cliente entra por Suministro, que entrega el contrato a Planificación; Planificación y Gestión del modelo de ciclo de vida definen cómo se ejecutarán los procesos técnicos. Los procesos clave arrancan con requisitos y arquitectura en la fase 0; luego la cadena implementación → integración → verificación se repite en los 3 incrementos, y cada verificación alimenta el diseño del siguiente. Tras el tercer incremento vienen la validación y la transición, cuya acta de entrega deja el producto aceptado por el cliente y cierra el contrato. Evaluación y control actúa sobre cada incremento con acciones correctivas. Los procesos de apoyo acompañan todo el proyecto: Gestión de riesgos aporta las respuestas a los riesgos de cada incremento, y Medición entrega sus informes a Evaluación y control.
