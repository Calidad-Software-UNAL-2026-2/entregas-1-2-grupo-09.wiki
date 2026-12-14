# Entrega 2 · Paso 3b — KPI del proceso crítico: Verificación

> **Lidera:** Persona A · **Revisa:** Persona B

---

## 1. Identificación del proceso

- **Proceso:** Verificación (ISO/IEC/IEEE 12207:2017, 6.4.9).
- **Caracterización en la Entrega 1:** [[07d-Proceso-Verificacion]]
- **Por qué fue crítico:** primer lugar del Pareto de [[07a-Aplicacion-Normativa]] (12 de 54 puntos), relacionado con calidad, riesgos y ruta crítica. Es el punto donde se comprueba con evidencia si se cumplen los RNF más exigentes (RNF-01 (#6), 02, 03, 08 y 09), detecta los riesgos RSG-01 (#65), 02 y 06 antes de producción, y tiene 4 actividades en la ruta crítica: A09 (#74), A12 (#77), A16 (#81) y A17 (#82).

## 2. Objetivo GQM

> Objetivo: **Analizar** el proceso de verificación **con el propósito de** controlarlo **con respecto a** su eficacia para detectar defectos antes de la entrega y su cumplimiento del cronograma, **desde el punto de vista de** el responsable de pruebas y el gerente del proyecto, **en el contexto de** el desarrollo incremental de LiveStream (tres incrementos y un bloque final de pruebas).

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Qué proporción de los defectos la verificación encuentra antes de que lleguen al piloto o a producción? | RNF-09 (#14) (0 fallos críticos al 120 % de la carga) y riesgos RSG-01 (#65), RSG-02 (#94) y RSG-06 (#98), que la verificación debe detectar antes de producción |
| P2 | ¿Las actividades de verificación de la ruta crítica terminan en el tiempo estimado? | Actividades de la ruta crítica A09 (#74), A12 (#77), A16 (#81) y A17 (#82); riesgo RSG-08 (#100) (retraso en la ruta crítica) |
| P3 | ¿Qué proporción de los requisitos de cada incremento se verifica con evidencia antes de cerrar el hito? | RNF-01 (#6), 02, 03, 04 y 08 (umbrales que solo se aceptan con medición) y los hitos H2 a H5, cuyo criterio de cierre es la verificación aprobada |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Eficacia de detección de defectos (DRE) | P1 | **DRE = A / (A + B) × 100.** **A** = defectos registrados como issue con el label `defecto` y detectados en la verificación de un incremento (A09, A12, A16) o en las pruebas finales (A17, A18). **B** = defectos del mismo alcance detectados después: en el incremento siguiente, en el piloto (A19) o en producción durante la garantía. Se cuenta cada defecto una sola vez, en la actividad donde se detectó, que se anota en el issue del defecto. **Momento:** se recalcula al cierre de cada hito (H2 a H6) y al final de la garantía. | Razón (%) | **≥ 90 %** | **< 85 %** | La meta de 90 % es un valor habitual en equipos que combinan revisión de código por pull request con pruebas automatizadas, que es lo que define [[07d-Proceso-Verificacion]]. El umbral de 85 % deja margen para la variación de un incremento a otro. Por debajo de ese valor, más de 1 de cada 7 defectos se escapa de la verificación, y con la carga de 2.000 espectadores por evento un defecto que llega a producción lo ve todo el público a la vez. |
| KPI-2 Desviación de duración de la verificación | P2 | **Desviación = (D real − te) / te × 100**, por actividad. **D real** = días hábiles entre el inicio y el cierre de la actividad en el Project (campos *Start date* y fecha de cierre del issue). **te** = duración esperada PERT de [[06a-Intro-Estimacion]]: A09 = 7,17; A12 = 6,17; A16 = 5,33; A17 = 7,17 días. Durante la ejecución se usa la proyección: días consumidos más días restantes estimados por el responsable. **Momento:** cada semana mientras la actividad está abierta. | Razón (%) | **≤ 0 %** (terminar dentro de te) | **> 15 %** | Las cuatro actividades están en la ruta crítica, sin holgura propia: cualquier día de más se resta de la reserva de 2,3 semanas. La desviación típica de estas actividades está entre el 12 % y el 14 % de su te (σ / te en la tabla PERT), así que pasar de 15 % significa estar más de una desviación típica por encima de lo esperado: ya no es variación normal. |
| KPI-3 Cobertura de verificación de requisitos | P3 | **Cobertura = A / B × 100**, por incremento. **A** = requisitos del incremento (RF con sus criterios de aceptación y RNF que le aplican) con al menos un caso de verificación ejecutado y aprobado, enlazado en el issue del requisito. **B** = requisitos del alcance del incremento según el cronograma de [[06a-Intro-Estimacion]]: RF-01 a RF-21 en el incremento 1; RF-22 a RF-28 y RF-36 a RF-38 en el 2; RF-29 a RF-35 y RF-39 a RF-41 en el 3; más los RNF que aplican a cada uno. **Momento:** al cierre de A09, A12 y A16, antes de la revisión de hito. | Razón (%) | **100 %** | **< 95 %** | Un requisito sin verificar no se puede aceptar (Anexo 4 del contrato). La meta es 100 % porque el hito no debería cerrar con requisitos sin evidencia. El umbral de 95 % admite, como máximo, uno o dos requisitos de prioridad baja pendientes por un bloqueo externo, con su verificación reprogramada y registrada en el issue. |
