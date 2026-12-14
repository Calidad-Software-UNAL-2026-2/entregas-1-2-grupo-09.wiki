# Entrega 2 · Paso 3d — KPI del proceso crítico: Evaluación y control del proyecto

> **Lidera:** Persona B · **Revisa:** Persona A

---

## 1. Identificación del proceso

- **Proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, 6.3.2).
- **Caracterización en la Entrega 1:** [[07e-Proceso-Evaluacion-Control]]
- **Por qué fue crítico:** cuarto lugar del Pareto de [[07a-Aplicacion-Normativa]] (7 de 54 puntos), relacionado con ruta crítica y riesgos. Es el punto de control de los 6 hitos (H1 a H6): si un retraso en la ruta crítica de 23,7 semanas no se detecta a tiempo, se consume la reserva de 2,3 semanas y se materializa RSG-08 (#100) (entrega fuera de plazo).

## 2. Objetivo GQM

> Objetivo: **Analizar** el proceso de evaluación y control del proyecto **con el propósito de** controlarlo **con respecto a** la detección oportuna de desviaciones de plazo y costo y el cierre de las acciones correctivas, **desde el punto de vista de** el gerente del proyecto, **en el contexto de** el contrato de precio fijo de LiveStream (26 semanas, 6 hitos y pagos ligados a los hitos).

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Cuánto retraso acumula la ruta crítica frente al plan, y cuánto de la reserva de cronograma consume? | Las 15 actividades de la ruta crítica, de A01 (#66) a A23 (#88); riesgo RSG-08 (#100) |
| P2 | ¿El costo real se mantiene dentro de lo presupuestado para el trabajo efectivamente hecho? | Presupuesto y curva S de [[06b-Presupuesto-Curva-S]]; riesgo RSG-08 (#100) (el retraso también consume la reserva de contingencia) |
| P3 | ¿Las acciones correctivas que se deciden en el seguimiento se cierran a tiempo? | Revisiones de hito H1 a H6 y seguimiento semanal de [[07e-Proceso-Evaluacion-Control]] (actividad c, *Control the project*); riesgo RSG-03 (#95) (las dependencias externas generan acciones que dependen de terceros) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Retraso acumulado de la ruta crítica | P1 | **Retraso = fin proyectado de la ruta crítica − fin planificado (EF = 118,5 días hábiles)**, en días hábiles. El fin proyectado se calcula cada semana con el CPM de [[06a-Intro-Estimacion]], reemplazando la duración de cada actividad crítica cerrada por la real y la de cada actividad abierta por días consumidos más días restantes estimados. **Fuente:** fechas *Start date* y *Target date* de los issues `[ACT-XX]` (#66 a #88) en el Roadmap del Project. **Momento:** cada viernes, en el seguimiento semanal. | Razón (días) | **0 días** | **> 5,75 días** (la mitad de la reserva) | La reserva de cronograma es de 2,3 semanas (11,5 días hábiles). El PMP (6.3) ya fija que una actividad entra en alerta cuando consume más de la mitad de su holgura; se aplica la misma regla a la reserva del proyecto. Con más de 5,75 días de retraso antes del incremento 3, el resto del proyecto queda sin colchón para A17 a A23, que son actividades de pruebas y transición con alta incertidumbre. |
| KPI-2 Desviación de costo (valor ganado) | P2 | **Desviación = (AC − EV) / EV × 100.** **AC** = costo real acumulado: horas registradas en los issues × 45.000 COP/h, más los gastos de nube y herramientas. **EV** = valor ganado: suma del presupuesto de [[06b-Presupuesto-Curva-S]] de cada actividad multiplicado por su porcentaje de avance, medido por criterios de cierre cumplidos (no por porcentaje estimado a ojo). **Momento:** cada semana, junto al KPI-1, y se grafica sobre la curva S. | Razón (%) | **≤ 5 %** | **> 10 %** | La reserva de contingencia es el 10 % del costo base (20.806.000 COP). Si el sobrecosto pasa de ese valor, la reserva ya no alcanza para financiar las contingencias de los 6 riesgos altos, y el proyecto, de precio fijo, empieza a perder margen. La meta del 5 % deja la mitad de la reserva libre para los riesgos que se activen más adelante. |
| KPI-3 Acciones correctivas cerradas a tiempo | P3 | **Cierre a tiempo = A / B × 100.** **A** = issues con el label `accion-correctiva` cerrados en o antes de su *Target date*. **B** = issues con ese label cuya *Target date* ya pasó. **Momento:** cada semana; se reporta en cada revisión de hito. | Razón (%) | **≥ 90 %** | **< 75 %** | Una desviación detectada pero no corregida es igual a una no detectada. La meta deja espacio para una acción de cada diez que se reprograme con justificación. Si se cierran menos de 3 de cada 4 a tiempo, las acciones se están acumulando y el seguimiento perdió su efecto, que es la situación que lleva a RSG-08 (#100). |
