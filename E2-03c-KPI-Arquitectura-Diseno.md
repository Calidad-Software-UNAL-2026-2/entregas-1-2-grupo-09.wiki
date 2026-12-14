# Entrega 2 · Paso 3c — KPI del proceso crítico: Definición de arquitectura y diseño

> **Lidera:** Persona A · **Revisa:** Persona B

---

## 1. Identificación del proceso

- **Proceso:** Definición de arquitectura y diseño (ISO/IEC/IEEE 12207:2017, 6.4.4 y 6.4.5).
- **Caracterización en la Entrega 1:** [[07c-Proceso-Arquitectura-Diseno]]
- **Por qué fue crítico:** segundo lugar del Pareto de [[07a-Aplicacion-Normativa]] (10 de 54 puntos), relacionado con calidad y riesgos. Las decisiones de WebRTC con SFU, escalado elástico y cifrado originan los RNF más exigentes (RNF-01 (#6), 02, 03, 04 y 08) y los riesgos RSG-01 (#65), 02 y 06. Incluye las actividades A03 (#68) y A04 (#69) de la ruta crítica. Un error de arquitectura no se corrige barato después.

## 2. Objetivo GQM

> Objetivo: **Analizar** el proceso de definición de arquitectura y diseño **con el propósito de** controlarlo **con respecto a** la validación temprana de las decisiones que sostienen los RNF críticos y la estabilidad de la línea base de arquitectura, **desde el punto de vista de** el líder técnico, **en el contexto de** el desarrollo incremental de LiveStream.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Las decisiones de arquitectura que sostienen los RNF críticos se validan con evidencia antes de construir sobre ellas? | Actividad A04 Prototipo WebRTC/SFU (#69), hito H1; RNF-01 (#6), 02, 03, 04 y 08; riesgos RSG-01 (#65) y RSG-02 (#94) |
| P2 | ¿Qué tan estable es la línea base de arquitectura una vez aprobada? | Actividad A03 Arquitectura y diseño (#68); riesgo RSG-08 (#100) (un cambio de arquitectura tardío obliga a rehacer módulos ya construidos y retrasa la ruta crítica) |
| P3 | ¿Cada RNF tiene un elemento de arquitectura y una decisión que lo atiendan? | Los 14 RNF de [[02f-Requisitos-Solucion-Issues]]; riesgo RSG-06 (#98) (toma de cuentas), que depende de decisiones de seguridad explícitas |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Validación temprana de los RNF críticos | P1 | **Validación = A / B × 100.** **A** = RNF críticos (RNF-01 (#6), 02, 03, 04 y 08) con evidencia medida en el prototipo o en una prueba de concepto, enlazada en la decisión de arquitectura (ADR) que los atiende. **B** = 5 RNF críticos. **Momento:** al cierre de A04 (#69), en la revisión del hito H1. | Razón (%) | **100 %** (5 de 5) | **< 80 %** (menos de 4 de 5) | La razón de hacer el prototipo en la fase 0 es no construir los incrementos sobre una arquitectura sin probar. La meta es validar los 5. Se tolera que uno quede pendiente solo si su validación necesita la carga completa (por ejemplo, la capacidad de RNF-08 (#13), que se confirma en A17) y queda planificada. Si faltan dos o más, el incremento 1 empieza con demasiada incertidumbre técnica, que es justamente el riesgo RSG-01 (#65). |
| KPI-2 Cambios a la línea base de arquitectura | P2 | **Cambios = número de ADR aprobados en el incremento que modifican o reemplazan una decisión de la línea base de H1** (no se cuentan las decisiones nuevas de diseño detallado que no cambian una anterior). **Momento:** al cierre de cada incremento (A09, A12, A16), contando los ADR con estado *Reemplaza a…* del periodo. | Razón (conteo) | **≤ 1 por incremento** | **> 2 por incremento** | Es normal ajustar alguna decisión cuando aparecen datos reales. Más de dos cambios de línea base en un incremento indican que la arquitectura no se validó bien en H1 o que los requisitos cambiaron sin control. Cada cambio arrastra retrabajo en los módulos ya construidos, y en un proyecto de precio fijo ese retrabajo sale de la reserva (RSG-08 (#100)). |
| KPI-3 Cobertura de trazabilidad RNF → arquitectura | P3 | **Cobertura = A / B × 100.** **A** = RNF con al menos un elemento de arquitectura (contenedor o componente del modelo C4) y un ADR que los atienden, registrados en la matriz de trazabilidad del documento de arquitectura. **B** = 14 RNF de la línea base. **Momento:** al cierre de A03 (#68) y en cada revisión de arquitectura de incremento. | Razón (%) | **100 %** | **< 90 %** (más de 1 RNF sin atender) | Un RNF sin elemento ni decisión que lo atienda es un RNF que nadie diseñó y que se descubre en las pruebas finales (A17, A18), cuando corregirlo es más caro. Se admite como máximo uno pendiente de forma transitoria, por ejemplo uno de documentación como RNF-10 (#15), siempre que tenga fecha. |

**ADR (Architecture Decision Record):** registro corto de una decisión de arquitectura con su contexto, las alternativas, la decisión y sus consecuencias. Es la forma en que se documentan las decisiones técnicas de [[07c-Proceso-Arquitectura-Diseno]] (matriz de criterios ponderados) y la práctica técnica 3 de [[E2-05a-Practicas-Mejora-Continua]].
