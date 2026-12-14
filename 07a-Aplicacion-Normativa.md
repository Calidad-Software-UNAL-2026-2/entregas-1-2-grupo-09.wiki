# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Procesos del ciclo de vida caracterizados en [[03a-Mapa-Procesos-Caracterizacion]] que intervienen en la gestión de calidad, riesgos y ruta crítica.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | Requisitos involucrados | Cómo se involucra |
|---|---|---|
| Definición de requisitos | RNF-06, 11, 12 (y la redacción de todos) | Fija el enunciado y el umbral medible de cada RNF |
| Definición de arquitectura y diseño | RNF-01, 02, 03, 04, 08 | Las decisiones de SFU, TURN, CDN y autoescalado determinan si se pueden cumplir |
| Implementación | RNF-05, 10 | Cifrado en el código y cobertura de pruebas unitarias ≥ 70 % |
| Integración | RNF-03, 04 | La latencia y la disponibilidad se degradan en las interfaces con pagos, CDN y SFU |
| Verificación | RNF-01, 02, 03, 08, 09 | Comprueba los umbrales con pruebas de carga, estrés y seguridad |
| Validación | RNF-06, 11 | SUS ≥ 80 y WCAG con usuarios reales |
| Aseguramiento de la calidad | RNF-06, 10 | Revisa que las pruebas y revisiones se hagan según lo planificado |
| Medición | Todos | Provee los datos con que se juzga cada umbral |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | Riesgos involucrados | Cómo se involucra |
|---|---|---|
| Gestión de riesgos | RSG-01 a RSG-15 | Identifica, analiza, trata y monitorea todos |
| Definición de arquitectura y diseño | RSG-01, 02, 06, 15 | Sus decisiones originan o previenen latencia, caídas por picos, brechas de seguridad e incompatibilidad |
| Verificación | RSG-01, 02, 06 | Los detecta antes de producción |
| Integración | RSG-03 | La integración con Wompi/PayPal es donde se materializa |
| Evaluación y control del proyecto | RSG-08 | Detecta a tiempo el retraso en la ruta crítica |
| Gestión de configuración | RSG-13 | Protege versiones y grabaciones contra pérdida |
| Suministro | RSG-12 | El control de cambios del contrato contiene el cambio de alcance |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | Actividades críticas involucradas | Cómo se involucra |
|---|---|---|
| Planificación del proyecto | A01 y la estimación de todos los hitos | Una estimación optimista desplaza toda la ruta |
| Definición de requisitos | A02 | Requisitos inestables retrasan el inicio |
| Definición de arquitectura y diseño | A03, A04 | Son las dos actividades que habilitan el incremento 1 |
| Implementación | A06, A08, A10, A14 | Construcción de los módulos críticos |
| Integración y Verificación | A09, A12, A16, A17 | Cierre de cada incremento y pruebas finales |
| Evaluación y control del proyecto | Las 6 revisiones de hito | Decide si se avanza al siguiente hito y dispara el re-planificar |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

**Elementos evaluados (27):** los 6 riesgos de exposición alta (RSG-01, 02, 03, 05, 06, 08), los 6 RNF críticos (RNF-01, 02, 03, 04, 08, 09), las 15 actividades de la ruta crítica.

**Regla de conteo (la misma para todos los procesos):** un proceso suma 1 punto por un elemento si (a) produce la decisión o el artefacto del que depende ese elemento, o (b) es el punto formal de control donde la desviación se detecta y se corrige. Los procesos transversales de gestión (Planificación, Evaluación y control) actúan por hito y no por actividad, así que en la ruta crítica suman 1 punto por cada uno de los 6 hitos (H1–H6) y no por cada una de las 15 actividades. Un elemento puede sumar a varios procesos. *Es un juicio del equipo, aplicado con la misma regla a todos los procesos.*

| # | Proceso | Riesgos altos | RNF críticos | Ruta crítica | Total | % acumulado |
|---|---|---|---|---|---|---|
| 1 | Verificación | 01, 02, 06 (los detecta) | 01, 02, 03, 08, 09 | A09, A12, A16, A17 | **12** | 22 % |
| 2 | Definición de arquitectura y diseño | 01, 02, 06 (los origina) | 01, 02, 03, 04, 08 | A03, A04 | **10** | 41 % |
| 3 | Planificación del proyecto | 08 | — | A01 + 6 hitos estimados | **8** | 56 % |
| 4 | Evaluación y control del proyecto | 08 | — | 6 revisiones de hito | **7** | 69 % |
| 5 | Gestión de riesgos | 01, 02, 03, 05, 06, 08 | — | — | 6 | 80 % |
| 6 | Definición de requisitos | 05 | 06, 11, 12* | A02 | 5 | 89 % |
| 7 | Integración | 03 | — | A09, A12, A16 | 4 | 96 % |
| 8 | Aseguramiento de la calidad | — | 06, 10* | — | 2 | 100 % |
| | **Total** | | | | **54** | |

\* RNF-06, 10, 11 y 12 no están entre los 6 críticos, pero se registran porque el proceso es su origen; no cambian el orden.

**Procesos seleccionados.** Los cuatro primeros acumulan el 69 % de los puntos. *Planificación del proyecto* (3.º) ya tiene su ejercicio de tailoring completo en el Paso 6 (`06a`), igual que *Gestión de riesgos* (5.º) en el Paso 5 (`05a`); por eso no se repiten aquí y se caracterizan los otros tres, que además cubren los tres ámbitos que pide el paso:
1. **Verificación** → `07d-Proceso-Verificacion` (calidad, riesgos y ruta crítica). Es el punto donde se comprueba si se cumplen 2 s, 3 s, latencia ≤ 1 s, 99,9 % y la carga de 200 transmisiones; tiene 4 actividades de la ruta crítica, así que una verificación débil o tardía afecta calidad y plazo a la vez.
2. **Definición de arquitectura y diseño** → `07c-Proceso-Arquitectura-Diseno` (calidad y riesgos). Las decisiones de WebRTC/SFU, escalado elástico y cifrado originan cuatro de los cinco RNF más exigentes y no se corrigen barato después.
3. **Evaluación y control del proyecto** → `07e-Proceso-Evaluacion-Control` (ruta crítica y riesgos). Es el control de los 6 hitos; si un retraso no se detecta en la revisión de hito, se convierte en RSG-08 (entrega fuera de plazo).

**Tabla consolidada de selección:**

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| Verificación → [[07d-Proceso-Verificacion]] | Calidad, riesgos y ruta crítica | primer lugar del Pareto (12 de 54 puntos). Es donde se comprueba con evidencia si se cumplen UI ≤ 2 s, video ≤ 3 s, latencia ≤ 1 s, 99,9 % y la carga de 200 transmisiones (RNF-01, 02, 03, 08, 09). Detecta los riesgos RSG-01, 02 y 06 antes de producción y tiene 4 actividades en la ruta crítica (A09, A12, A16, A17): una verificación débil afecta la calidad, y una tardía, el plazo. |
| Definición de arquitectura y diseño → [[07c-Proceso-Arquitectura-Diseno]] | Calidad y riesgos | segundo lugar del Pareto (10 de 54 puntos). Las decisiones de WebRTC/SFU, escalado elástico y cifrado originan cuatro de los cinco RNF más exigentes (RNF-01 respuesta ≤ 2 s, RNF-02 video ≤ 3 s, RNF-03 latencia ≤ 1 s, RNF-04 disponibilidad 99,9 %, RNF-08 capacidad) y los riesgos RSG-01, 02 y 06. Un error aquí no se corrige barato después. Incluye las actividades A03 y A04 de la ruta crítica. |
| Evaluación y control del proyecto → [[07e-Proceso-Evaluacion-Control]] | Ruta crítica y riesgos | cuarto lugar del Pareto (7 de 54 puntos); el tercero, Planificación del proyecto, ya se caracterizó en el Paso 6. Es el punto de control de los 6 hitos: si un retraso en la ruta crítica de 23,7 semanas no se detecta en la revisión de hito, el colchón de 2,3 semanas se consume y se materializa RSG-08 (entrega fuera de plazo). |

**Lectura del Pareto:** *Integración* (7.º) queda fuera aunque toca pagos (RSG-03), porque su riesgo principal ya está mitigado por la integración temprana en el incremento 2 y lo cubre la Verificación al cierre de cada incremento.

## 3. Asignación de liderazgo de tailoring
| Ejercicio | Líder |
|---|---|
| Paso 5 – Gestión de riesgos | Persona A |
| Paso 6 – Estimación, cronograma y presupuesto | Persona B |
| Paso 7 – Definición de arquitectura y diseño | Persona A |
| Paso 7 – Verificación | Persona A |
| Paso 7 – Evaluación y control del proyecto | Persona B |

El equipo quedó de 2 integrantes (ver RSG-09 en `05b`), así que cada uno lidera más de un ejercicio: A los ligados a requisitos de calidad y riesgos, B los ligados a cronograma y control. Cada ejercicio lo revisa el otro integrante y ambos deben poder defender los cinco.

## 4. Limitaciones y adaptaciones de las normas al proyecto
- 12207 está pensada para organizaciones y ciclos de vida completos; aquí se adapta a un proyecto de 6 meses con un equipo de ejecución de 5 desarrolladores (planificado por 2 integrantes), omitiendo operación, mantenimiento y disposición.
- **CMMI y niveles.** Se usa la representación continua de CMMI-DEV v1.3: cada área de proceso se trata por separado y el objetivo es el nivel de capacidad 2 (proceso administrado, GG 2) en cada una. En la representación por etapas, PMC (07e) pertenece al nivel de madurez 2, y TS (07c) y VER (07d) al nivel 3, igual que RSKM (05a). Usar prácticas de un área de nivel 3 no lleva el proyecto a ese nivel: para eso cada área tendría que cumplir GG 3 (*Institutionalize a Defined Process*), con GP 3.1 (derivar el proceso del conjunto de procesos estándar de la organización) y GP 3.2 (aportar las experiencias a los activos de procesos de la organización). Las dos prácticas suponen una organización con procesos estándar definidos, que la consultora no tiene para este proyecto, y además GG 2 queda parcial en las tres áreas (GP 2.1 y 2.9 no se aplican). Por eso cada caracterización declara GG 3 como *No se aplica*, con su justificación, y no se reclama ningún nivel de madurez.
- **Regla de decisión.** En las tablas de 07c a 07e, una actividad de la 12207 se marca *Se aplica* solo si todas sus tareas se aplican; *Parcial* si al menos una es parcial o no se aplica; y *No se aplica* si ninguna se aplica. La misma regla vale para las metas del CMMI respecto a sus prácticas.
- Las citas textuales de las páginas 05a, 06a y 07c–07e se tomaron de ISO/IEC/IEEE 12207:2017 (copia descargada de IEEE Xplore con la licencia de la UNAL) y de CMMI para Desarrollo v1.3 (CMU/SEI-2010-TR-033), en su idioma original entre comillas, con traducción del equipo.
- Las páginas de referencia del curso (02a, 04a) usan nombres de la traducción de la v1.2 del CMMI en algunas prácticas genéricas (por ejemplo, GP 2.6 "Administrar la configuración"); aquí se cita la v1.3 (GP 2.6 "Control Work Products").
