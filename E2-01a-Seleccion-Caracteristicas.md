# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Lidera:** Persona A · **Revisa:** Persona B

---

## 1. Selección (ISO/IEC 25010:2011)

Se seleccionan **4 de las 8 características**: Eficiencia de desempeño, Fiabilidad, Seguridad y Usabilidad. Son las que concentran los RNF más exigentes de la línea base, los riesgos de exposición alta y las promesas del contrato a creadores y espectadores. Las otras cuatro se controlan de otra forma o no son pertinentes para una aplicación web en la nube, como se explica en la tabla.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | No | Cada uno de los 41 RF tiene criterios de aceptación que se comprueban en la verificación de cada incremento (07d). Medirla con la 25023 repetiría ese control sin aportar información nueva, y ningún RNF la pide. | — |
| Eficiencia de desempeño | **Sí** | En un evento en vivo, la rapidez es parte de la función: con más de 1 s de latencia el chat y las encuestas pierden sentido. La piden RNF-01 (#6), RNF-02 (#7), RNF-03 (#8) y RNF-08 (#13), y la amenazan RSG-01 (#65) y RSG-02 (#94), dos riesgos de exposición alta. | [CAR-01] (#108) |
| Compatibilidad | No | LiveStream no comparte entorno con otros productos (no aplica la coexistencia), y la interoperabilidad con Wompi, PayPal, correo y CDN se comprueba con las pruebas de integración de cada interfaz RI-01 a RI-07. Ningún RNF la pide: el RNF-07 (#12), rotulado "Compatibilidad" en el registro de requisitos, corresponde en la norma a Portabilidad. | — |
| Usabilidad | **Sí** | Los usuarios son de todas las edades y entran desde el navegador sin capacitación. La piden RNF-11 (#16) (WCAG 2.1 AA) y RNF-06 (#11) (SUS ≥ 80, que se mide en la calidad en uso), y la amenaza RSG-11 (#103). | [CAR-04] (#111) |
| Fiabilidad | **Sí** | Un evento en vivo no se puede repetir (NN-04): una caída durante una transmisión es pérdida directa de ingresos. La piden RNF-04 (#9), RNF-09 (#14), RNF-13 (#18) y RNF-14 (#19). | [CAR-02] (#109) |
| Seguridad | **Sí** | La plataforma maneja datos personales, credenciales y pagos recurrentes, y tiene acciones de moderación que afectan a otros usuarios. La piden RNF-05 (#10) y RNF-12 (#17), y la amenazan RSG-05 (#97), RSG-06 (#98) y RSG-07 (#99). | [CAR-03] (#110) |
| Mantenibilidad | No | Interesa al equipo, no al cliente ni a los usuarios, en un contrato de precio fijo con garantía de 90 días. El RNF-10 (#15) (cobertura de pruebas ≥ 70 % y APIs documentadas) se controla como práctica del proceso: integración continua con umbral de cobertura en cada pull request (E2-05a). | — |
| Portabilidad | No | Es una aplicación web en la nube: no se instala ni reemplaza a otro producto. Su única subcaracterística pertinente, la adaptabilidad a navegadores (RNF-07 (#12)), se comprueba como criterio de aceptación con pruebas en Chrome, Firefox, Safari y Edge en cada incremento. | — |

### Ubicación de los RNF de la línea base en la ISO/IEC 25010:2011

Todos los RNF quedan ubicados en una característica de la norma y tienen un mecanismo de control.

| RNF | Característica › Subcaracterística (25010:2011) | Cómo se controla |
|---|---|---|
| RNF-01 (#6) Respuesta de la interfaz | Eficiencia de desempeño › Comportamiento temporal | MED-02 (#113) |
| RNF-02 (#7) Carga de video | Eficiencia de desempeño › Comportamiento temporal | Criterio de aceptación del incremento 1, con los mismos clientes de prueba de MED-01 (#112) |
| RNF-03 (#8) Latencia | Eficiencia de desempeño › Comportamiento temporal | MED-01 (#112) |
| RNF-04 (#9) Disponibilidad | Fiabilidad › Disponibilidad | MED-04 (#115) |
| RNF-05 (#10) Cifrado | Seguridad › Confidencialidad | MED-07 (#118) |
| RNF-06 (#11) Satisfacción (SUS) | Calidad en uso › Satisfacción | Medida de satisfacción de [[E2-02a-Calidad-En-Uso]] |
| RNF-07 (#12) Navegadores y dispositivos | Portabilidad › Adaptabilidad | Criterio de aceptación de cada incremento |
| RNF-08 (#13) Capacidad | Eficiencia de desempeño › Capacidad | MED-03 (#114) |
| RNF-09 (#14) Pruebas de carga y estrés | Fiabilidad › Madurez | Criterio de salida de la prueba de carga (A17), la misma en la que se mide MED-03 (#114) |
| RNF-10 (#15) Mantenibilidad | Mantenibilidad › Capacidad de prueba | Práctica de integración continua ([[E2-05a-Practicas-Mejora-Continua]]) |
| RNF-11 (#16) Accesibilidad | Usabilidad › Accesibilidad | MED-09 (#120) |
| RNF-12 (#17) Protección de datos | Seguridad › Confidencialidad | MED-07 (#118) y criterio de aceptación (consentimiento registrado) |
| RNF-13 (#18) Recuperación | Fiabilidad › Recuperabilidad | MED-05 (#116) |
| RNF-14 (#19) Disponibilidad de grabación | Fiabilidad › Recuperabilidad | Criterio de aceptación del incremento 2 (A12) |

## 2. Caracterización y medidas (en Issues)

Cada característica seleccionada es un issue `[CAR-XX]` con su definición adaptada al dominio y las necesidades que la motivan. Cada medida es un issue `[MED-XX]` con su objetivo GQM, su código en la ISO/IEC 25023:2016, la pregunta, la métrica con su definición operativa, la escala, el umbral justificado y el origen, asociado como sub-issue de su característica. En total hay **4 características y 10 medidas**: 7 provienen de un RNF y 3 son necesidades implícitas.

| Característica | Medida | Medida 25023 | Umbral | Origen |
|---|---|---|---|---|
| [CAR-01] (#108) Eficiencia de desempeño | [MED-01] (#112) Comportamiento temporal: Adecuación del tiempo de respuesta (latencia) | PTb-2-G | X ≤ 1,0 (es decir, P95 ≤ 1 s) | RNF-03 (#8) |
| [CAR-01] (#108) Eficiencia de desempeño | [MED-02] (#113) Comportamiento temporal: Tiempo medio de respuesta de la interfaz | PTb-1-G | X ≤ 1,0 s | RNF-01 (#6) |
| [CAR-01] (#108) Eficiencia de desempeño | [MED-03] (#114) Capacidad: Capacidad de acceso de usuarios | PCa-2-G | X ≥ 20.000 espectadores simultáneos, sin errores críticos | RNF-08 (#13) |
| [CAR-02] (#109) Fiabilidad | [MED-04] (#115) Disponibilidad: Disponibilidad del sistema | RAv-1-G | X ≥ 99,9 % mensual, unos 43 minutos de caída al mes como máximo | RNF-04 (#9) |
| [CAR-02] (#109) Fiabilidad | [MED-05] (#116) Recuperabilidad: Tiempo medio de recuperación | RRe-1-G | X ≤ 15 min | RNF-13 (#18) |
| [CAR-02] (#109) Fiabilidad | [MED-06] (#117) Tolerancia a fallos: Evitación de fallas ante cortes breves de red | RFt-1-G | X ≥ 95 % | Necesidad implícita |
| [CAR-03] (#110) Seguridad | [MED-07] (#118) Confidencialidad: Corrección del cifrado de datos | SCo-2-G | X = 100 % | RNF-05 (#10) |
| [CAR-03] (#110) Seguridad | [MED-08] (#119) Responsabilidad: Completitud del registro de auditoría | SAc-1-G | X = 100 % | Necesidad implícita |
| [CAR-04] (#111) Usabilidad | [MED-09] (#120) Accesibilidad: Accesibilidad para usuarios con discapacidad | UAc-1-G | X = 100 % (las 8 funciones) | RNF-11 (#16) |
| [CAR-04] (#111) Usabilidad | [MED-10] (#121) Protección contra errores de usuario: Evitación de errores de operación del usuario | UEp-1-G | X = 100 % | Necesidad implícita |

### Medidas genéricas (G) que no se usan

La ISO/IEC 25023 (cláusula 2 b) pide usar todas las medidas genéricas de cada subcaracterística seleccionada, o justificar las que se excluyen. Las subcaracterísticas de Tolerancia a fallos, Recuperabilidad, Responsabilidad, Accesibilidad y Protección contra errores de usuario tienen una sola medida genérica, y se usa. Las exclusiones son:

| Subcaracterística | Medida G excluida | Justificación |
|---|---|---|
| Comportamiento temporal | PTb-3-G *Mean turnaround time* y PTb-4-G *Turnaround time adequacy* | Miden trabajos asíncronos con inicio y fin. El único trabajo asíncrono relevante es la grabación (RF-36), cuya disponibilidad ya controla el RNF-14 (#19) como criterio de aceptación; ningún RNF fija un tiempo de procesamiento por lotes |
| Comportamiento temporal | PTb-5-G *Mean throughput* | En una plataforma de video en vivo, la carga se expresa en espectadores simultáneos y no en trabajos por unidad de tiempo, así que la capacidad se controla con PCa-2-G (MED-03 (#114)) |
| Capacidad | PCa-1-G *Transaction processing capacity* | Las transacciones (pagos, mensajes de chat) son pocas frente al flujo de video; el límite que exige el RNF-08 (#13) es de usuarios simultáneos, que mide PCa-2-G (MED-03 (#114)). Los pagos dependen además de la capacidad de Wompi y PayPal, no de la plataforma |
| Disponibilidad | RAv-2-G *Mean down time* | Se deduce de MED-04 (#115) (disponibilidad mensual) y de MED-05 (#116) (tiempo medio de recuperación), que juntos ya limitan cuánto puede durar una caída; medirla aparte repetiría el dato |
| Confidencialidad | SCo-1-G *Access controllability* | El control de acceso al contenido exclusivo y a las grabaciones (RF-10, RF-37) y a las funciones de administración (RF-32, RF-33) se comprueba como criterio de aceptación de esos RF en la verificación de cada incremento y en la prueba de penetración (A18); el RNF-05 (#10) que motiva la característica es de cifrado |

### Necesidades implícitas identificadas

Las tres medidas de origen implícito muestran lo que faltó en el levantamiento de requisitos. No modifican la línea base de requisitos: quedan registradas con el label `origen:implicita`.

- **Reconexión ante cortes breves de red (MED-06 (#117)).** Los RNF de la línea base piden disponibilidad del servicio (RNF-04 (#9)), pero no dicen qué pasa cuando falla la red del creador, que es la falla más frecuente en una transmisión desde casa o desde un celular.
- **Registro de auditoría de la moderación (MED-08 (#119)).** Los RF dan poder a administradores y moderadores para cortar transmisiones, expulsar usuarios y aprobar reembolsos, pero ningún requisito exige dejar constancia de esas acciones para responder un reclamo.
- **Protección contra acciones irreversibles (MED-10 (#121)).** Ningún requisito pide confirmar acciones que no se pueden deshacer, como finalizar un evento en vivo o eliminar una grabación.

## 3. Vista "Plan de Medición" del Project

La vista **Plan de Medición** del Project está agrupada por **Parent issue**: cada medida aparece bajo su característica, y la columna *Labels* muestra si proviene de un RNF (`origen:rnf`) o de una necesidad implícita (`origen:implicita`).
