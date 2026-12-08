# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

> Este PMP sigue la estructura obligatoria de **ISO/IEC/IEEE 16326:2009, cláusula 5, Figura 1** ("The PMP shall contain all the items in Figure 1, ordered as shown in Figure 1"). Cada sección resume con redacción propia lo desarrollado en los Pasos 1 a 7 y enlaza al detalle solo como referencia. Las secciones que el proyecto no cubre se declaran como brechas, dentro de la propia sección y en el resumen del final.

---

## Portada

| Campo | Valor |
|---|---|
| Proyecto | Plataforma de Transmisiones en Vivo "LiveStream" |
| Organización emisora | NodoNueve Software S.A.S. — Grupo 09, Calidad de Software 2026-2, Universidad Nacional de Colombia, Sede Medellín |
| Identificador | PMP-LS-001, versión 1.0 (línea base de la Entrega 1) |
| Fecha de emisión | 27 de julio de 2027 |

## Página de firmas

| Rol | Nombre / usuario de GitHub | Responsabilidad sobre el PMP | Firma |
|---|---|---|---|
| Persona A — líder de requisitos, riesgos y calidad del producto | Santiago (smierl) | Revisa y aprueba | |
| Persona B — líder de planificación y control | Adrián (Adrian-Iquira) | Elabora y aprueba | |

## Historial de cambios

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | 27 de julio de 2027 | Documento completo | Línea base de la Entrega 1 (PMP inicial) |

Las versiones siguientes se registran en esta tabla (la Entrega 2 agrega la versión 1.1). Las páginas modificadas se pueden comparar en el historial de la wiki.

## Prefacio

Este plan describe cómo la consultora planificará, ejecutará, controlará y cerrará el desarrollo de LiveStream, una plataforma web de transmisiones en vivo con interacción en tiempo real y monetización por suscripción. Se elabora en el contexto de una licitación: el enunciado del curso funciona como solicitud de propuesta y este PMP, junto con el contrato ([[08b-Contrato]]), es la oferta. Está dirigido al cliente (comité de la licitación), al equipo de ejecución de la consultora y a los evaluadores del curso.

## Tabla de contenido

1. Visión general del proyecto · 2. Referencias · 3. Definiciones · 4. Contexto del proyecto · 5. Planificación del proyecto · 6. Evaluación y control del proyecto · 7. Entrega del producto · 8. Planes de procesos de apoyo · 9. Planes adicionales · Anexos · Resumen de brechas

## Lista de figuras

| Figura | Dónde está |
|---|---|
| Mapa de procesos | [[03a-Mapa-Procesos-Caracterizacion]] |
| EDT / WBS | [[04b-Declaracion-Alcance]] |
| Modelo de ciclo de vida | [[04c-Modelo-Ciclo-Vida]] |
| Diagrama de Gantt | [[06a-Intro-Estimacion]] y vista **Roadmap** del Project |
| Curva S | [[06b-Presupuesto-Curva-S]] |

## Lista de tablas

| Tabla | Dónde está |
|---|---|
| Registro de requisitos (41 RF, 14 RNF) | Issues + vista **Registro de Requisitos** |
| Registro de riesgos (15 riesgos) | Issues + vista **Registro de Riesgos** |
| PERT y ruta crítica (23 actividades) | [[06a-Intro-Estimacion]] e issues `[ACT-XX]` |
| Presupuesto y reservas | [[06b-Presupuesto-Curva-S]] |
| Plan de pagos | [[08b-Contrato]], cláusula 6 |

---

## 1. Visión general del proyecto

### 1.1 Resumen del proyecto

#### 1.1.1 Propósito, alcance y objetivos

El negocio necesita una plataforma accesible y robusta donde artistas, instituciones educativas y empresas transmitan eventos en vivo, interactúen con su audiencia y moneticen con suscripciones, algo que las plataformas existentes no resuelven bien. El proyecto entrega, en 26 semanas, una plataforma web responsiva con transmisión por WebRTC, chat, reacciones, encuestas y preguntas en vivo, suscripciones (Wompi con tarjeta, Nequi o cuenta Bancolombia; PayPal para pagos internacionales), analítica, panel de administración y, como extensión propuesta por el equipo, grabación automática con reproducción bajo demanda (VOD).

El alcance son 9 módulos (MOD-00 a MOD-08), 41 requisitos funcionales, 14 no funcionales y 8 interfaces externas. La satisfacción se determina con los criterios medibles de aceptación del contrato: interfaz ≤ 2 s, carga de video ≤ 3 s, latencia ≤ 1 s, disponibilidad del 99,9 %, SUS ≥ 80, 200 transmisiones simultáneas, entre otros. La declaración oficial de requisitos es el Registro de Requisitos del repositorio, que es el Anexo 1 del contrato. Es un proyecto independiente: no se integra con otros proyectos del cliente. Detalle: [[04b-Declaracion-Alcance]], [[02c-Necesidades-Negocio]].

#### 1.1.2 Supuestos y restricciones

*Supuestos:* 2.000 espectadores por evento, 200 transmisiones simultáneas y 20.000 espectadores concurrentes en total; registro solo para mayores de 18 años; el cliente aporta su NIT para habilitar las cuentas de comercio en Wompi y Nequi Negocios; las pasarelas asumen el manejo de datos de tarjeta.

*Restricciones:* plazo de 6 meses; equipo de ejecución de 5 desarrolladores; WebRTC como tecnología de transmisión; navegadores Chrome, Firefox, Safari y Edge en sus dos últimas versiones; infraestructura en la nube con escalado elástico; Ley 1581 de 2012 de protección de datos.

*Excluido:* aplicaciones móviles nativas, ingesta por RTMP/OBS, publicidad, gestión de campañas de patrocinio (se incluye solo el reporte exportable del RF-41), propinas, venta de entradas por evento, múltiples idiomas, DRM, detección automática de derechos de autor, operación y mantenimiento después de la garantía.

#### 1.1.3 Entregables del proyecto

| Entregable | Hito | Semana | Medio de entrega |
|---|---|---|---|
| PMP y contrato | H1 | 2 | Wiki del repositorio |
| Especificación de requisitos | H1 | 3 | Issues + vista Registro de Requisitos |
| Arquitectura y prototipo WebRTC aprobados | H1 | 6 | Wiki + entorno de prueba |
| Incremento 1: cuentas, transmisiones y chat, con informe de verificación | H2 | 13 | Entorno de pruebas del cliente |
| Incremento 2: suscripciones, pagos y VOD, con informe de verificación | H3 | 17 | Entorno de pruebas del cliente |
| Incremento 3: analítica, administración y notificaciones, con informe de verificación | H4 | 20 | Entorno de pruebas del cliente |
| Informes de carga, seguridad y usabilidad (SUS) | H5 | 22 | Wiki |
| Producto desplegado, manuales, documentación de APIs y acta de aceptación | H6 | 24 | Producción en la nube del cliente + wiki |

*Entregables internos:* mapa de procesos (`docs/mapa-procesos.md`), registro de riesgos, cronograma en el Project y hoja de estimación. No hay medios físicos ni empaques: todo se entrega en forma digital.

#### 1.1.4 Resumen de cronograma y presupuesto

El cronograma tiene una fase 0 (semanas 1–6), tres incrementos (semanas 6–13, 13–17 y 17–20), pruebas finales y transición (semanas 20–24), y dos semanas de reserva (25–26). La ruta crítica suma 118,5 días hábiles (23,7 semanas), con un 99,8 % de probabilidad de terminar en las 26 semanas del contrato.

El costo base es de 208.060.000 COP. Con la reserva de contingencia del 10 % (20.806.000) y la de gestión del 5 % (11.443.300), el presupuesto total es de 240.309.300 COP. El precio del contrato es de 276.400.000 COP más IVA, de precio fijo, pagado por hitos: 20 % a la firma, 10 % en H1 (semana 6), 20 % en H2 (semana 13), 20 % en H3 (semana 17), 10 % en H4 (semana 20), 15 % en la aceptación final (semana 24) y 5 % de retención al terminar la garantía de 90 días. Detalle: [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]], [[08b-Contrato]].

### 1.2 Evolución del plan

Este PMP es un documento vivo en la wiki. Hay actualizaciones programadas al cierre de cada hito (H1 a H6) y en cada entrega del curso, y no programadas cuando se aprueba una orden de cambio o se re-planifica por una desviación (ver sección 6). La versión 1.0 es la línea base y queda bajo control de configuración en el historial de la wiki. Cada cambio posterior lo hace un integrante, lo revisa el otro y se registra en el **Historial de cambios** con versión, fecha, secciones y motivo. Las actualizaciones se comunican al cliente en la siguiente revisión de hito.

## 2. Referencias

| Documento | Versión / fecha | Uso en este plan |
|---|---|---|
| Enunciado "Plataforma de Transmisiones en Vivo LiveStream", Calidad de Software, Prof. Albeiro Espinosa Bedoya | 2025-2 | Modelo verbal (solicitud de propuesta) |
| Rúbrica de evaluación, Entrega 1 | 2026-2 | Pasos de trabajo |
| ISO/IEC/IEEE 12207:2017, *Software life cycle processes* | 2017 | Procesos del ciclo de vida y tailoring |
| ISO/IEC/IEEE 16326:2009, *Project management* | 2009 | Estructura de este PMP |
| CMMI para Desarrollo v1.3 (CMU/SEI-2010-TR-033) | 2010 | Áreas de proceso y prácticas |
| BABOK v3 | 2015 | Estructura de necesidades y requisitos |
| Ley 1581 de 2012 (Colombia) | 2012 | Protección de datos personales |
| Documentación de Wompi (fuentes de pago y eventos) | consultada 2026-12 | Interfaz de pagos |
| Wiki del repositorio `entregas-1-2-grupo-09` | Historial de la wiki | Detalle de cada sección |

*Desviaciones de las normas:* la 16326:2009 cita la 12207 de 2008, mientras el proyecto usa la 12207:2017; la numeración de procesos se toma de la versión 2017. Las demás adaptaciones se justifican en los ejercicios de tailoring (05a, 06a, 07c–07e).

## 3. Definiciones

| Término | Definición |
|---|---|
| RF / RNF | Requisito funcional / no funcional |
| WebRTC | Tecnología de navegador para audio y video en tiempo real |
| SFU | Servidor que reenvía el video de un emisor a muchos espectadores |
| TURN | Servidor de retransmisión para redes que bloquean conexiones directas |
| CDN | Red de distribución de contenido, usada para el VOD |
| VOD | Video bajo demanda (grabación del evento) |
| SUS | System Usability Scale, cuestionario de usabilidad de 0 a 100 |
| FPA / PF | Análisis de puntos de función / puntos de función |
| SP | Puntos de historia (Planning Poker) |
| PERT | Estimación de tres puntos (optimista, más probable, pesimista) |
| EDT / WBS | Estructura de desglose del trabajo |
| P × I | Probabilidad × impacto (exposición al riesgo) |
| RSG / ACT / MOD | Prefijos de los issues de riesgo, actividad y módulo |
| GG / GP / SG / SP (CMMI) | Meta genérica / práctica genérica / meta específica / práctica específica |

## 4. Contexto del proyecto

### 4.1 Modelo de proceso

El proyecto sigue un modelo **incremental** con una fase inicial secuencial. En la fase 0 se ejecutan en orden Suministro, Planificación, Gestión del modelo de ciclo de vida, requisitos y arquitectura (con un prototipo WebRTC). Luego vienen tres incrementos, cada uno con su propio ciclo de diseño, implementación, integración y verificación, y al final la validación (SUS y piloto) y la transición. Los procesos transversales (riesgos, evaluación y control, configuración, calidad y medición) corren en paralelo durante todo el proyecto. Las líneas base se establecen al cerrar cada hito, y cada uno requiere la aprobación del cliente. De los 30 procesos de la 12207, el mapa selecciona 15 (que cubren 17 de la norma), integra 4 dentro de ellos (análisis de negocio, análisis del sistema, gestión de decisiones y gestión de la información) y excluye 9, cada uno con su justificación. Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[04c-Modelo-Ciclo-Vida]], `docs/mapa-procesos.md`.

### 4.2 Plan de mejora de procesos

Al cierre de cada hito, la revisión incluye una pregunta sobre el proceso: qué falló, cuál fue la causa raíz y qué se cambia para el siguiente incremento. Las lecciones se registran como issues y los cambios al proceso se reflejan en este PMP. **Brecha parcial:** no hay un plan formal de evaluación de procesos (por ejemplo, contra CMMI). La Entrega 2 lo complementa con KPI por proceso crítico y un ciclo PDCA.

### 4.3 Plan de infraestructura

*Entorno de desarrollo:* repositorio en GitHub (código, wiki, issues, Project y Actions), integración continua y tres entornos en la nube (desarrollo, pruebas y producción). *Entorno del producto:* SFU y servidores TURN, almacenamiento de objetos y CDN para el VOD, autoescalado. El costo de la nube es de 3.500.000 COP/mes y el de herramientas de 2.500.000 COP. **Brecha:** no se planifican espacios físicos, equipos de cómputo ni personal administrativo; la consultora trabaja de forma remota con sus propios equipos.

### 4.4 Métodos, herramientas y técnicas

Requisitos en historias de usuario con criterios de aceptación (BABOK v3); arquitectura con el modelo C4 y registro de decisiones; desarrollo web con WebRTC; control de versiones con Git, ramas cortas y pull requests revisados; pruebas unitarias (cobertura ≥ 70 %), de integración, de carga, de seguridad y de usabilidad (SUS); estimación con FPA, Planning Poker y PERT; gestión en GitHub Projects. Detalle: [[02a-Tailoring-Normativo-Requisitos]], [[07c-Proceso-Arquitectura-Diseno]], [[07d-Proceso-Verificacion]].

### 4.5 Plan de aceptación del producto

Cada incremento se entrega con su informe de verificación. El cliente tiene 10 días hábiles para aceptarlo u observarlo por escrito; si no responde, se considera aceptado. Si hay incumplimientos, la consultora corrige en 15 días hábiles, con hasta 2 reintentos. Los criterios objetivos son los RNF-01 a RNF-14 (Anexo 4 del contrato) y se comprueban con pruebas, demostración e inspección. La aceptación final exige el acta firmada por ambas partes. Detalle: [[08b-Contrato]], cláusula 4.

### 4.6 Organización del proyecto

#### 4.6.1 Interfaces externas

- **Cliente (adquiriente):** aprueba los hitos, acepta los entregables y aporta el NIT para las cuentas de comercio.
- **Wompi y PayPal:** proveedores de pagos (habilitación de suscripciones, sandbox, eventos).
- **Proveedor de nube y CDN:** infraestructura.
- **Proveedores de correo y notificaciones push:** servicios contratados.
- **Comité de la licitación (docente y monitor):** evalúa la propuesta.

#### 4.6.2 Interfaces internas

Hay dos niveles. El *equipo que elabora y gestiona el plan* está formado por 2 integrantes; el equipo inició con 5 y 3 salieron durante la planificación (RSG-09 materializado, ver [[05b-Registro-Riesgos]]); los aportes iniciales de uno de ellos (viduquev) a los Pasos 1 y 2 se conservan en el historial de la wiki y fueron revisados y actualizados por el equipo actual. El *equipo de ejecución* son 5 desarrolladores de la consultora: 1 líder técnico, 3 desarrolladores y 1 responsable de pruebas. Los procesos de apoyo no los hace un área separada: configuración y verificación las ejecuta el equipo de ejecución, y aseguramiento de la calidad y control, los 2 integrantes de gestión. La comunicación va por la reunión semanal y los issues de GitHub. **Brecha:** no se incluye organigrama gráfico.

#### 4.6.3 Autoridades y responsabilidades

| Proceso o actividad | Responsable | Participa / revisa |
|---|---|---|
| Requisitos (Paso 2), riesgos (Paso 5), contrato | Persona A | Persona B |
| Mapa de procesos y ciclo de vida (Pasos 3 y 4), estimación (Paso 6), PMP | Persona B | Persona A |
| Arquitectura (07c) y Verificación (07d) | Persona A (dueña); líder técnico y responsable de pruebas (ejecutan) | Persona B |
| Evaluación y control (07e) | Persona B (dueña); gerente de proyecto (ejecuta) | Persona A |
| Implementación e integración | Líder técnico y desarrolladores | Persona A |
| Gestión de configuración | Líder técnico | Ambos |

## 5. Planificación del proyecto

### 5.1 Inicio del proyecto

#### 5.1.1 Plan de estimación

El tamaño se estimó con dos técnicas. El FPA da 296,4 PF y 4.150 h a 14 h/PF, con la complejidad de cada función calculada con sus conteos DET y RET/FTR. El Planning Poker de los 41 RF, hecho por los dos integrantes en dos rondas, da 193 SP, es decir, 2.316 h a 12 h/SP; la diferencia con el FPA se debe a que el Poker solo mide el desarrollo de las historias, sin gestión, pruebas finales ni transición. Ambas se contrastan con la suma PERT de las actividades más la gestión continua (3.968 h). La base de las estimaciones son los RF y sus criterios de aceptación; las tasas por PF y por SP son supuestos que se recalibran al cierre de cada hito con las horas reales. Si la desviación pasa del 15 % en dos hitos seguidos, se re-estima el resto del proyecto. La confianza del cronograma es del 99,8 % de terminar en 26 semanas. Detalle: [[06a-Intro-Estimacion]].

#### 5.1.2 Plan de personal

| Perfil | Cantidad | Fases en que se necesita | Fuente |
|---|---|---|---|
| Gerente de proyecto | 1 (parcial) | Semanas 1–26 | Interno |
| Líder técnico | 1 | Semanas 1–24 | Interno |
| Desarrolladores web/WebRTC | 3 | Semanas 5–23 | Interno |
| Responsable de pruebas | 1 | Semanas 6–24 | Interno |

Nunca se asignan más de 5 personas a la vez (comprobado en la columna "Personas" del PERT). No hay personal del cliente alojado en el equipo.

#### 5.1.3 Plan de adquisición de recursos

Se contratan la nube (desde la semana 1, con aumento de capacidad para las pruebas de carga de la semana 20), herramientas y licencias (semana 1), la prueba de penetración externa (semana 20) y las cuentas sandbox de Wompi y PayPal (semana 1). El recurso con más tiempo de espera es la habilitación de suscripciones en Wompi y Nequi Negocios, que depende del NIT del cliente y se solicita en la semana 1 (ver RSG-03). Al final del proyecto, los entornos de desarrollo y pruebas se liberan y el de producción pasa al cliente.

#### 5.1.4 Plan de formación del personal

**Brecha parcial:** solo hay autoformación en WebRTC y en la API de Wompi durante la fase 0, sin horas presupuestadas aparte. La capacitación a usuarios del cliente sí está prevista en la transición (A22).

### 5.2 Planes de trabajo del proyecto

#### 5.2.1 Actividades de trabajo

La EDT tiene 7 ramas: gestión del proyecto, requisitos y arquitectura, los tres incrementos, pruebas finales y transición. De ellas salen 23 actividades, cada una con su issue `[ACT-XX]`, personas asignadas, estimación PERT, predecesoras y semanas. Detalle: [[04b-Declaracion-Alcance]], issues `[ACT-XX]`.

#### 5.2.2 Asignación del cronograma

El cronograma está en la vista **Roadmap** del Project, con 6 Milestones (H1–H6). La ruta crítica es A01 → A02 → A03 → A04 → A06 → A08 → A09 → A10 → A12 → A14 → A16 → A17 → A20 → A21 → A23. La restricción externa principal es la habilitación de Wompi antes de la semana 13 (A10). Cada hito se cumple cuando el incremento queda verificado sin defectos críticos.

#### 5.2.3 Asignación de recursos

Cada actividad tiene su número de personas en el PERT (de 1 a 5). La infraestructura se asigna por fase: entorno de pruebas desde la semana 5, capacidad extra para A17 y prueba de penetración en A18. Detalle: hoja `PERT_CPM` de `06c-Estimacion-LiveStream.xlsx`.

#### 5.2.4 Asignación del presupuesto

| Concepto | Valor (COP) |
|---|---|
| Mano de obra de las 23 actividades (PERT × 45.000 COP/h) | 155.160.000 |
| Gestión continua (520 h) | 23.400.000 |
| Infraestructura en la nube (6 meses) | 21.000.000 |
| Herramientas y licencias | 2.500.000 |
| Prueba de penetración externa | 6.000.000 |
| **Costo base** | **208.060.000** |

El costo por actividad está en la hoja de cálculo y la distribución semanal en la curva S de [[06b-Presupuesto-Curva-S]].

#### 5.2.5 Plan de adquisiciones

Se compran servicios, no se subcontrata desarrollo: nube y CDN (contrato por consumo), herramientas (licencia), prueba de penetración (contrato de precio fijo con un proveedor externo, a contratar antes de la semana 18), y las comisiones de Wompi y PayPal, que asume el cliente en producción. La consultora conduce las compras durante el proyecto. **Brecha parcial:** no hay documentos estándar de compra ni tiempos de proceso definidos más allá de las fechas límite.

## 6. Evaluación y control del proyecto

### 6.1 Plan de gestión de requisitos

Los requisitos son issues con historial propio. Todo cambio a un requisito de la línea base se solicita con el formato de orden de cambio del contrato (Anexo 6). La consultora responde en 5 días hábiles con el impacto en alcance, plazo, costo y riesgos. La trazabilidad requisito → arquitectura → prueba se mantiene en los procesos de Arquitectura y Verificación.

### 6.2 Plan de control del cambio de alcance

Se considera fuera de alcance todo lo que no esté en [[04b-Declaracion-Alcance]] ni en el Registro de Requisitos, y cualquier capacidad mayor a los límites del contrato. Ante una solicitud así, se evalúa el impacto y se acuerda una orden de cambio cobrada por tiempo y materiales (51.750 COP/h) o se pospone. Ningún cambio verbal obliga a las partes (cláusula 3 del contrato).

### 6.3 Plan de control del cronograma

Cada semana se compara el avance real de cada actividad con su estimación PERT. Una actividad crítica entra en alerta si consume más de la mitad de su holgura o supera su estimación pesimista. Al cierre de cada hito se decide formalmente si se avanza; si el incremento 2 se retrasa, se recorta parte del incremento 3. **Brecha parcial:** no se usa valor ganado (EVM), que la norma recomienda; el avance se mide por actividades e hitos cumplidos. Detalle: [[07e-Proceso-Evaluacion-Control]].

### 6.4 Plan de control del presupuesto

Cada semana se compara el costo acumulado real con la curva S. La reserva de contingencia la libera el gerente cuando se activa la contingencia de un riesgo identificado, con registro en su issue; la de gestión requiere aprobación del cliente. **Brecha parcial:** sin valor ganado, igual que en 6.3.

### 6.5 Plan de aseguramiento de la calidad

La calidad del producto se controla con verificación por incremento (pruebas funcionales, de integración, carga, seguridad y compatibilidad), validación con usuarios (SUS ≥ 80) y revisión entre pares de cada pull request. La calidad del proceso, con revisiones cruzadas entre los 2 integrantes y no conformidades registradas como issues. **Brecha:** no hay evaluación de proveedores (Wompi y la nube se tratan como riesgos de terceros) ni evaluación formal de procesos. La Entrega 2 desarrolla el plan de calidad completo.

### 6.6 Planes de gestión de subcontratistas

**No aplica.** No se subcontrata desarrollo. La nube, la CDN, las pasarelas y la prueba de penetración son servicios comprados (ver 5.2.5) y sus riesgos están en el registro (RSG-03, RSG-10).

### 6.7 Plan de cierre del proyecto

Al aceptar el producto (A23), el equipo de ejecución se reasigna a otros proyectos de la consultora; el repositorio, la wiki y los informes se archivan como lectura; se hace una sesión de lecciones aprendidas con los 5 desarrolladores y los 2 integrantes; y se redacta un informe final con los objetivos alcanzados, las desviaciones y su causa. La retención del 5 % se libera al terminar la garantía de 90 días.

## 7. Entrega del producto

El producto se entrega por incrementos en el entorno de pruebas del cliente (semanas 13, 17 y 20) y la versión final se despliega en producción en la nube del cliente (A21, semana 23–24). Cada entrega va con su informe de verificación y notas de versión. La entrega final incluye manuales de usuario y de administración, documentación de APIs al 100 %, capacitación al personal del cliente (A22) y el acta de aceptación. No hay empaques ni medios físicos.

## 8. Planes de procesos de apoyo

### 8.1 Supervisión del proyecto y ambiente de trabajo

El gerente de proyecto dirige el trabajo diario con una reunión semanal de 30 minutos y el tablero del Project, donde cada persona ve sus actividades. Cada desarrollador decide dentro de su actividad; las decisiones que afectan la ruta crítica o la arquitectura las toma el líder técnico con el gerente. Los desacuerdos se resuelven primero en la reunión semanal y, si persisten, con el escalamiento de la cláusula 3 del contrato. **Brecha parcial:** no se fijan metas de desempeño individuales.

### 8.2 Gestión de decisiones

Este proceso (12207 6.3.3) se ejecuta integrado en Evaluación y control (ver [[03a-Mapa-Procesos-Caracterizacion]]). Hay tres categorías de decisión: técnicas (arquitectura, comprar o construir), de alcance (órdenes de cambio) y de avance (pasar al siguiente hito). Las técnicas se deciden con matriz de criterios ponderados y se registran con su justificación (ver [[07c-Proceso-Arquitectura-Diseno]]); las de alcance, con la orden de cambio del contrato; las de avance, en la revisión de hito con el cliente. **Brecha parcial:** no hay criterios de éxito medibles por categoría de decisión.

### 8.3 Gestión de riesgos

15 riesgos identificados por categoría (técnico, pagos, legal, seguridad, gestión, negocio), analizados con P × I en escala 1–5 y priorizados. Seis son altos: latencia WebRTC (RSG-01), picos de audiencia (RSG-02), integración con Wompi/PayPal (RSG-03), contenido infractor (RSG-05), seguridad (RSG-06) y retraso en la ruta crítica (RSG-08). Cada riesgo tiene dueño, estrategia, prevención, contingencia y disparador; los disparadores se revisan cada semana y los riesgos se reevalúan al cierre de cada incremento. RSG-09 (salida de integrantes) ya se materializó y se aplicó su contingencia. La norma pide considerar riesgos de la relación cliente-proveedor, contractuales, tecnológicos, de tamaño, de entorno, de personal, de cronograma y presupuesto y de aceptación; todos tienen al menos un riesgo en el registro. Detalle: [[05a-Intro-Gestion-Riesgos]], [[05b-Registro-Riesgos]].

### 8.4 Gestión de configuración

Los ítems de configuración son el código, la wiki, los issues, la hoja de estimación y los documentos de arquitectura y pruebas. El control se hace con Git: rama principal protegida, ramas cortas, pull request revisado por otra persona y etiquetas de versión (SemVer) en cada línea base, al cierre de cada hito. Las solicitudes de cambio son issues; el comité de cambios lo forman el gerente y el líder técnico, y el cliente aprueba los que afectan la línea base de requisitos. Al establecer o cambiar una línea base se avisa en la reunión semanal. **Brecha parcial:** no hay auditorías de configuración formales.

### 8.5 Gestión de la información

Este proceso (12207 6.3.6) se ejecuta integrado en Gestión de configuración (ver [[03a-Mapa-Procesos-Caracterizacion]]). La información del proyecto (requisitos, riesgos, cronograma, decisiones e informes) vive en el repositorio y su wiki, con acceso para el equipo y los evaluadores. Los datos personales de usuarios no se usan en pruebas: se usan datos sintéticos (Ley 1581). La información del cliente es confidencial durante el contrato y 5 años después (cláusula 8).

#### 8.5.1 Documentación

| Documento | Plantilla / norma | Elabora | Revisa |
|---|---|---|---|
| Requisitos, riesgos, contrato | Formularios del repositorio, BABOK v3 | Persona A | Persona B |
| PMP, mapa de procesos, estimación | ISO 16326, 12207 | Persona B | Persona A |
| Arquitectura, informes de verificación | C4, 12207 6.4.9 | Líder técnico / responsable de pruebas | Persona A |
| Manuales y documentación de APIs | — | Equipo de ejecución | Persona A |

#### 8.5.2 Comunicación y publicidad

| Qué | A quién | Cómo | Frecuencia | Responsable |
|---|---|---|---|---|
| Estado del proyecto | Equipo | Reunión y tablero del Project | Semanal | Gerente |
| Revisión de hito e informe de verificación | Cliente | Reunión y wiki | En cada hito | Gerente / Persona B |
| Cambios al PMP | Cliente y equipo | Historial de cambios | En cada versión | Persona B |
| Incidentes críticos en garantía | Cliente | Correo | Inmediato | Líder técnico |

Si un asunto no se resuelve en la reunión semanal, se escala según la cláusula 3 del contrato. El marketing y la promoción de la plataforma son responsabilidad del cliente y están fuera del alcance. El glosario es la sección 3.

### 8.6 Aseguramiento de la calidad

Se asegura que el proceso y el producto cumplan este PMP, los requisitos y las normas adoptadas, mediante revisiones cruzadas entre los 2 integrantes, revisión entre pares de cada pull request, verificación por incremento y validación con usuarios. Relación con otros procesos: QA revisa que la verificación y la gestión de configuración se ejecuten como se planificó. **Brecha parcial:** sin auditorías de calidad independientes; el plan de calidad detallado (medidas de producto, calidad en uso y KPI de procesos) es el objeto de la Entrega 2.

### 8.7 Medición

Necesidades de información: ¿las tasas de estimación son realistas? ¿Se cumple el cronograma? ¿Se cumplen los RNF? Medidas: horas reales vs. estimadas por actividad, velocidad en SP por incremento, costo acumulado, defectos abiertos por severidad, cobertura de pruebas y los umbrales de los RNF. Los datos se registran en los issues y se analizan al cierre de cada hito. Detalle: [[06a-Intro-Estimacion]] (proceso 6.3.7).

### 8.8 Revisiones y auditorías

| Tipo | Cuándo | Quién |
|---|---|---|
| Revisión conjunta cliente-proveedor | Cierre de cada hito (H1–H6) | Cliente, gerente, Persona B |
| Revisión de avance de gestión | Semanal | Gerente, Persona B |
| Revisión entre pares | Cada pull request | Desarrolladores |
| Revisión cruzada de artefactos del plan | Antes de cada entrega | Personas A y B |
| Prueba de penetración externa | Semana 20 (A18) | Proveedor externo |

Entidades externas que regulan el producto: la Superintendencia de Industria y Comercio (Ley 1581) y las políticas de las pasarelas de pago. **Brecha parcial:** no hay auditorías de calidad del proceso.

### 8.9 Verificación y validación

*Verificación:* al cierre de cada incremento y en las pruebas finales. Incluye revisión entre pares, pruebas funcionales por criterios de aceptación, de integración con Wompi y PayPal, de carga (120 % de la carga objetivo durante 1 h), de seguridad (prueba de penetración externa) y de compatibilidad, con trazabilidad requisito → prueba → defecto. *Validación:* pruebas de usabilidad con al menos 10 usuarios (SUS ≥ 80) y un piloto en A19. El responsable de pruebas verifica el trabajo de los desarrolladores y la prueba de penetración la hace un tercero independiente. Detalle: [[07d-Proceso-Verificacion]].

## 9. Planes adicionales

- **Seguridad y privacidad:** 2FA obligatorio para creadores y administradores, cifrado en tránsito y en reposo, sin almacenar datos de tarjeta, consentimiento de datos (Ley 1581) y prueba de penetración.
- **Instalación y transición:** despliegue en producción (A21) y capacitación al cliente (A22).
- **Soporte:** garantía de 90 días con tiempos de respuesta por severidad (cláusula 9 del contrato).
- **Brecha:** no se elaboran un plan de desarrollo de software (SDP) ni un plan de ingeniería de sistemas (SEMP) separados; su contenido está repartido en este PMP y en las páginas de arquitectura y verificación. Tampoco hay plan de mantenimiento después de la garantía, que está fuera del alcance.

## Anexos

- Anexo A — Hoja de estimación [`06c-Estimacion-LiveStream.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-09/blob/main/docs/06c-Estimacion-LiveStream.xlsx) (FPA, Planning Poker, PERT, presupuesto).
- Anexo B — Contrato ([[08b-Contrato]]).
- Anexo C — Ejercicios de tailoring: [[05a-Intro-Gestion-Riesgos]], [[06a-Intro-Estimacion]], [[07c-Proceso-Arquitectura-Diseno]], [[07d-Proceso-Verificacion]], [[07e-Proceso-Evaluacion-Control]].

*Índice:* no se incluye (opcional según la norma); la wiki tiene buscador.

---

## Resumen de brechas frente a ISO/IEC/IEEE 16326:2009

| Sección de la norma | Estado | Razón |
|---|---|---|
| 4.2 Plan de mejora de procesos | Parcial | Solo lecciones por hito; se complementa en la Entrega 2 |
| 4.3 Plan de infraestructura | Parcial | Sin espacios físicos ni personal administrativo (trabajo remoto) |
| 4.6.2 Interfaces internas | Parcial | Sin organigrama gráfico |
| 5.1.4 Plan de formación | Parcial | Solo autoformación, sin horas presupuestadas |
| 5.2.5 Plan de adquisiciones | Parcial | Sin documentos estándar de compra |
| 6.3 y 6.4 Control de cronograma y presupuesto | Parcial | No se usa valor ganado (EVM) |
| 6.5 Plan de aseguramiento de la calidad | Parcial | Sin evaluación de proveedores; plan completo en la Entrega 2 |
| 6.6 Gestión de subcontratistas | No aplica | No se subcontrata desarrollo |
| 8.1 Supervisión del proyecto | Parcial | Sin metas de desempeño individuales |
| 8.2 Gestión de decisiones | Parcial | Sin criterios de éxito medibles por categoría |
| 8.4 Gestión de configuración | Parcial | Sin auditorías de configuración formales |
| 8.6 y 8.8 Aseguramiento de la calidad, revisiones y auditorías | Parcial | Sin auditorías independientes del proceso |
| 9 Planes adicionales | Parcial | Sin SDP ni SEMP separados; sin plan de mantenimiento post-garantía |
| Índice | Omitido | Opcional según la norma (5.10) |
