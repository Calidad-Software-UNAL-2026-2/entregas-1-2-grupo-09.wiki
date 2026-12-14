# Entrega 2 · Paso 2a — Calidad en uso

> **Lidera:** Persona B · **Revisa:** Persona A

---

La calidad en uso de LiveStream se define para tres escenarios que concentran el valor del producto: salir en vivo (creador), pagar una suscripción (espectador) y participar en un evento (espectador). Se seleccionan **3 de las 5 características**: Efectividad, Eficiencia y Satisfacción, con una medida de la ISO/IEC 25022:2016 cada una.

---

## 1. Escenarios de uso

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| ESC-01 | Creador de contenido ([[02b-Actores]]) | Salir en vivo por primera vez con un evento ya programado: abrir el evento, hacer la prueba de cámara y micrófono e iniciar la transmisión (RF-08, RF-09) | Computador portátil con cámara web, navegador Chrome o Edge, red doméstica de 10 Mbps; sin capacitación previa; el evento ya fue anunciado y sus suscriptores esperan que empiece |
| ESC-02 | Espectador | Suscribirse a un creador pagando con Nequi para ver un evento exclusivo (RF-23) | Celular Android o iPhone, navegador móvil, red 4G; primera vez en la plataforma, pocos minutos antes de que empiece el evento |
| ESC-03 | Espectador | Participar en un evento en vivo: enviar mensajes al chat y votar en una encuesta del creador (RF-15, RF-17) | Celular con red 4G, evento con unos 2.000 espectadores conectados; la encuesta dura 60 segundos |

## 2. Selección de características de calidad en uso

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| Efectividad | **Sí** | El pago de la suscripción es el único punto en que la plataforma genera ingresos (NN-01). Si un espectador no logra completarlo en el celular, el creador pierde ese ingreso y el espectador se pierde el evento. Escenario ESC-02. |
| Eficiencia | **Sí** | El creador sale en vivo con su público ya esperando. Cada minuto de configuración retrasa el evento, y la fricción en el primer uso es una causa directa de baja adopción (RSG-14 (#106)). Escenario ESC-01. |
| Satisfacción | **Sí** | La pide el RNF-06 (#11) (SUS ≥ 80, con al menos 10 usuarios) y la amenaza el RSG-11 (#103). Abarca a creadores y espectadores en los tres escenarios. |
| Ausencia de riesgo | No | El riesgo económico para el usuario (cobros indebidos) se controla con la calidad de producto en Seguridad ([CAR-03] (#110)) y con los reembolsos (RF-28). Los riesgos de salud y ambientales no aplican a una plataforma de video. Medirla exige datos de pérdidas reales de operación, que no existen dentro del horizonte del proyecto (26 semanas más 90 días de garantía). |
| Cobertura del contexto | No | Los contextos de uso ya están acotados: navegadores y dispositivos por el RNF-07 (#12), y red móvil 4G por las condiciones de ESC-02 y ESC-03. La plataforma no promete uso fuera de esos contextos (no hay app nativa ni modo sin conexión), así que no hay contextos adicionales que medir. |

## 3. Medidas de calidad en uso

| Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|
| Efectividad | Analizar el módulo de suscripciones y pagos (MOD-04) con el propósito de evaluarlo con respecto a la efectividad, desde el punto de vista del espectador, en el contexto de ESC-02 (suscribirse con Nequi desde el celular). | Ef-1-G — Tasks completed (Tareas completadas) | ESC-02 | X = A / B. **A** = tareas de suscripción completadas correctamente sin ayuda (una por participante): pago aprobado por Nequi y acceso al evento exclusivo. **B** = tareas de suscripción intentadas. Se excluyen de A y de B los intentos rechazados por el banco o por falta de fondos, porque no dependen de la plataforma. **Fuente:** observación en la prueba de usabilidad con al menos 10 espectadores y registro de eventos del flujo de pago (inicio del pago y pago aprobado). **Momento:** pruebas de usabilidad y piloto (A19). | Razón | **X ≥ 90 %.** El pago es el único punto donde la plataforma genera ingresos (NN-01): se acepta como máximo un fracaso de cada diez participantes por causas de la interfaz. Por debajo de ese valor se revisa el flujo antes de la transición (A20). | [CAR-04] (#111) Usabilidad (MED-10 (#121)), [CAR-01] (#108) Eficiencia de desempeño (MED-02 (#113)), [CAR-03] (#110) Seguridad |
| Eficiencia | Analizar el módulo de transmisiones (MOD-02) con el propósito de evaluarlo con respecto a la eficiencia, desde el punto de vista del creador de contenido, en el contexto de ESC-01 (salir en vivo por primera vez). | Ey-1-G — Task time (Tiempo de la tarea) | ESC-01 | X = Σ Ti / n. **Ti** = minutos desde que el creador abre su evento programado hasta que la transmisión aparece "en vivo" para los espectadores, incluida la prueba de cámara y micrófono. **n** = creadores participantes que hacen la tarea por primera vez (mínimo 8). **Fuente:** grabación de pantalla de cada sesión de prueba y hora de inicio de la transmisión en los registros del servidor. **Momento:** pruebas de usabilidad y piloto (A19). | Razón | **X ≤ 3 min.** Lo fija el dominio: cuando el creador entra, sus suscriptores ya están esperando. Más de 3 minutos de configuración retrasan visiblemente el evento y hacen que los primeros espectadores se vayan. Un creador que tiene problemas en su primera transmisión tiende a volver a la plataforma que ya conocía (RSG-14 (#106)). | [CAR-04] (#111) Usabilidad (MED-10 (#121)), [CAR-01] (#108) Eficiencia de desempeño (MED-01 (#112), MED-02 (#113)) |
| Satisfacción | Analizar la plataforma LiveStream con el propósito de evaluarla con respecto a la satisfacción, desde el punto de vista del creador y del espectador, en el contexto de ESC-01, ESC-02 y ESC-03. | SUs-1-G — Overall satisfaction (Satisfacción general), medida con el cuestionario SUS | ESC-01, ESC-02, ESC-03 | X = promedio del puntaje SUS de los participantes. Puntaje SUS de cada participante = (Σ (respuesta de los ítems impares − 1) + Σ (5 − respuesta de los ítems pares)) × 2,5, sobre los 10 ítems del cuestionario, cada uno de 1 a 5. **Fuente:** cuestionario SUS aplicado al terminar los escenarios, a mínimo 10 participantes (al menos 3 creadores y 7 espectadores). **Momento:** pruebas de usabilidad y piloto (A19). | Intervalo (0 a 100) | **X ≥ 80.** Sale del RNF-06 (#11) y del Anexo 4 del contrato. En la tabla de interpretación del SUS, el promedio de referencia es 68, y 80 corresponde a una calificación A− en la escala de Sauro y Lewis. Es una meta exigente, coherente con usuarios de todas las edades que no reciben capacitación. | [CAR-04] (#111) Usabilidad (MED-09 (#120), MED-10 (#121)), [CAR-01] (#108) Eficiencia de desempeño (MED-01 (#112)), [CAR-02] (#109) Fiabilidad (MED-06 (#117)) |

### Medidas generales (G) que no se usan

La ISO/IEC 25022 (cláusula 2 b) pide usar todas las medidas generales de cada característica seleccionada, o justificar las que se excluyen. Eficiencia tiene una sola medida general (Ey-1-G) y se usa. Las exclusiones son:

| Característica | Medida G excluida | Justificación |
|---|---|---|
| Efectividad | Ef-3-G *Errors in a task*, Ef-4-G *Tasks with errors* y Ef-5-G *Task error intensity* | En ESC-02 el resultado que importa es si el pago se completa (Ef-1-G): un error que el usuario corrige solo no le cuesta el ingreso al creador. Los errores sí se registran en la observación de cada sesión, para explicar los fracasos y corregir la interfaz, pero no se les fija umbral |
| Satisfacción | SUs-2-G a SUs-6-G (utilidad), STr-1-G (confianza), SPl-1-G (placer) y SCo-1-G (comodidad física) | Son medidas de las subcaracterísticas de la satisfacción. Se mide la satisfacción como característica completa con la medida general SUs-1-G, operacionalizada con el cuestionario SUS, que es el que pide el RNF-06 (#11); medir cada subcaracterística aparte exigiría cuestionarios adicionales a los mismos 10 participantes |

La calidad de producto influye en estas medidas, pero no las garantiza. Por ejemplo, una latencia dentro del umbral (MED-01 (#112)) no asegura que el espectador logre votar a tiempo en la encuesta de ESC-03, si no encuentra el botón en la pantalla del celular. Por eso las tres medidas se toman con usuarios reales en el piloto, y no solo con pruebas automatizadas.
