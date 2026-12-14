# Entrega 2 · Paso 4a — Ciclo PDCA

> **Lidera:** Persona B · **Revisa:** Persona A

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** Evaluación y control del proyecto ([[E2-03d-KPI-Evaluacion-Control]]). Es el proceso que debe detectar a tiempo un retraso en la ruta crítica, y el incremento 2 (Monetización) es el tramo del cronograma con más dependencias de terceros: Wompi, Nequi Negocios y PayPal (RSG-03 (#95)). Si el control falla ahí, el retraso se arrastra a las pruebas finales y se materializa RSG-08 (#100).
- **Momento del cronograma en que ocurre:** semana 15 (12 de noviembre de 2027), durante A10 Suscripciones y pagos (#75), hito H3 Incremento 2.
- **KPI que cruzó su umbral de alerta:** KPI-1 Retraso acumulado de la ruta crítica.
- **Qué pasó:** A10 empezó en la semana 13 con un te de 16,67 días. Durante las semanas 13 y 14, su responsable reportó el avance como "80 %", porque la integración con Wompi funcionaba en el sandbox. En el seguimiento del viernes de la semana 15 se intentó la primera prueba de cobro recurrente con Nequi en el entorno real y falló: Wompi no había habilitado el producto de suscripciones para el comercio del cliente. La solicitud se había enviado en la semana 1, como dice la prevención de RSG-03 (#95), pero en la semana 4 Wompi pidió documentos adicionales del cliente (certificado de cámara de comercio actualizado y RUT) y nadie hizo seguimiento a esa respuesta. Con los documentos entregados ese mismo día y una revisión de Wompi de 5 a 8 días hábiles, el equipo proyectó que A10 terminaría 8,5 días hábiles después de su fin planificado.
- **Valor observado del KPI (línea base del ciclo):** 8,5 días de retraso en la ruta crítica (fin proyectado en el día 127,0 frente a 118,5).
- **Umbral de alerta del KPI:** más de 5,75 días (la mitad de la reserva de 11,5 días).
- **Por qué es una señal real de desviación y no una variación normal:**
  1. La desviación típica acumulada de la ruta crítica hasta A10 (A01, A02, A03, A04, A06, A08, A09 y A10) es de 3,51 días. Un retraso de 8,5 días equivale a 2,4 desviaciones típicas: la variación propia de las estimaciones PERT no lo explica.
  2. A10 por sí sola supera su estimación pesimista (24 días frente a un te de 16,67). El PMP (6.3) define esa situación como alerta.
  3. El retraso no viene del trabajo del equipo, sino de una dependencia externa que estaba identificada (RSG-03 (#95)) y que el proceso de control no estaba vigilando.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

![Diagrama de Ishikawa del retraso en A10](ishikawa-evaluacion-control.png)

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Nadie tenía asignado el seguimiento del trámite con Wompi | El dueño de RSG-03 (#95) es Persona B, pero el trámite lo hacía quien desarrollaba pagos. La respuesta de Wompi de la semana 4 llegó a un correo que nadie revisaba como parte del proyecto. |
| Personas | Avance de A10 reportado con optimismo | El responsable reportó 80 % porque el código funcionaba en el sandbox. No contó la prueba en el entorno real, que era la parte con más riesgo. |
| Proceso | Dependencias externas sin fecha ni dueño en el cronograma | El cronograma tiene 23 actividades internas. La habilitación de Wompi, que es condición para cerrar A10, no aparecía como elemento con fecha límite. |
| Proceso | El seguimiento semanal solo revisa issues ACT | La revisión del viernes compara el avance de las actividades con el plan, pero no tiene un paso para revisar trámites con terceros. |
| Proceso | Prevención de RSG-03 (#95) sin control de su ejecución | El plan de respuesta dice "solicitar la habilitación desde la semana 1", y se hizo, pero el registro de riesgos no tiene forma de comprobar que la acción preventiva terminó. |
| Herramientas | El Roadmap no tiene elementos para dependencias externas | El Roadmap del Project solo muestra los issues `[ACT-XX]`. Una dependencia que no es issue no aparece en la línea de tiempo. |
| Herramientas | El sandbox no reproduce la habilitación de cobros recurrentes | En el sandbox de Wompi el cobro recurrente con Nequi funciona sin habilitación previa, así que las pruebas daban una falsa sensación de avance. |
| Proveedores | Wompi pidió documentos adicionales del comercio | Para habilitar suscripciones con Nequi Negocios, Wompi revisa la documentación legal del comercio, y la que había del cliente estaba vencida. |
| Proveedores | Revisión de Wompi de 5 a 8 días hábiles | Es un tiempo del proveedor que el equipo no controla, y por eso debe empezar con anticipación. |
| Medición | Avance medido como porcentaje estimado | El "80 %" no se basaba en criterios de cierre cumplidos. El criterio de cierre que faltaba, un cobro real aprobado, era justo el que no se podía cumplir. |
| Medición | El KPI-1 se calculaba con ese porcentaje declarado | Con un avance inflado, la proyección del fin de A10 no mostró retraso en las semanas 13 y 14. |
| Entorno | El cliente tarda en entregar documentos | La documentación legal la entrega el cliente. Su tiempo de respuesta no estaba considerado en el plan. |

### 1.2 Cinco porqués

Causas seleccionadas del Ishikawa: *dependencias externas sin fecha ni dueño en el cronograma* (Proceso) y *avance medido como porcentaje estimado* (Medición).

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué A10 se va a retrasar 8,5 días? | Porque el cobro recurrente con Nequi no se puede probar en el entorno real: Wompi no ha habilitado el producto de suscripciones para el comercio del cliente. |
| 2 | ¿Por qué Wompi no lo ha habilitado, si se solicitó en la semana 1? | Porque en la semana 4 pidió documentos adicionales del cliente y esa solicitud quedó sin respuesta hasta la semana 15. |
| 3 | ¿Por qué nadie respondió durante 11 semanas? | Porque el trámite no era un elemento del cronograma con dueño y fecha límite: se trataba como una parte implícita de A10, que empezaba en la semana 13. |
| 4 | ¿Por qué el seguimiento semanal no lo detectó en las semanas 13 y 14? | Porque el seguimiento revisa el avance de los issues `[ACT-XX]` con el porcentaje que reporta cada responsable, y A10 aparecía en 80 %, en línea con el plan. |
| 5 | ¿Por qué el proceso permite que eso pase? | Porque el proceso de evaluación y control, tal como se definió en [[07e-Proceso-Evaluacion-Control]], declara que se siguen los compromisos externos (CMMI SP 1.2), pero no define cómo registrarlos ni con qué fecha límite, y no exige medir el avance con criterios de cierre verificables. |

### 1.3 Hipótesis de causa raíz

El proceso de evaluación y control **no trata las dependencias externas como elementos planificados con dueño y fecha límite, y mide el avance con porcentajes declarados en lugar de criterios de cierre**. Las dos causas se agrupan porque actúan juntas: la primera hace que el problema exista sin que nadie lo vea, y la segunda hace que el indicador que debía mostrarlo (KPI-1) siga en verde. Si la hipótesis es correcta, registrar las dependencias y medir el avance por criterios de cierre debería hacer visible un retraso de terceros con al menos dos semanas de anticipación, en lugar de descubrirlo al final de la actividad.

Las causas de las categorías Proveedores y Entorno son reales, pero no se pueden eliminar: el tiempo de revisión de Wompi y la entrega de documentos del cliente no dependen del equipo. Lo que el proceso sí puede hacer es empezar antes y vigilarlas.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| **Contención:** escalar la habilitación con Wompi a través del cliente y, mientras llega, adelantar dentro de A10 lo que no depende de ella: historial de pagos (RF-26), ingresos y comisiones del creador (RF-27) y reembolsos (RF-28), con el sandbox. Pasar una persona de A11 Grabación y VOD (#76), que tiene 5,3 días de holgura, a apoyar A10. | Persona B (gestión con el cliente) y Persona A (reorganización técnica) | Semana 15 |
| Registrar cada dependencia externa del resto del proyecto como un issue `[DEP-XX]` con el label `dependencia-externa`, un dueño y una fecha límite igual al inicio más tardío (LS) de la actividad que la necesita menos 10 días hábiles, y marcarlo como bloqueante del issue `[ACT-XX]`. | Persona B | Semana 15 |
| Agregar al seguimiento del viernes un punto fijo: revisar los `[DEP-XX]` abiertos cuya fecha límite cae en las próximas 3 semanas. | Persona B | Semana 16 |
| Medir el avance de cada actividad abierta con su lista de criterios de cierre (avance = criterios cumplidos / criterios totales) y calcular el KPI-1 con ese avance. Para A10, los criterios incluyen "cobro real aprobado con tarjeta, Nequi y PayPal". | Persona A | Semana 16 |

- **Valor del KPI que se espera alcanzar:** retraso acumulado de la ruta crítica **≤ 3,5 días** al cierre de A12 (#77), semana 17. Es decir, volver por debajo del umbral de 5,75 días y recuperar al menos 5 días: unos 3 por el trabajo adelantado dentro de A10 y 2 por el apoyo desde A11.

## 2. Hacer

El plan se ejecutó a pequeña escala, como piloto, en las semanas 15 a 17, sobre el incremento 2 y las dependencias externas de lo que queda del proyecto.

- **Contención.** El cliente entregó los documentos el lunes de la semana 16 y Wompi habilitó las suscripciones 6 días hábiles después. Mientras tanto, el equipo terminó con el sandbox el historial de pagos (RF-26), los ingresos y comisiones (RF-27) y los reembolsos (RF-28), y la persona que pasó de A11 construyó la cancelación de la suscripción (RF-24). Cuando llegó la habilitación, solo faltaba la prueba con cobros reales, que tomó 2 días.
- **Registro de dependencias.** Se crearon 5 issues `[DEP-XX]`: habilitación de suscripciones de Wompi (A10), webhooks de PayPal en producción (A10), contratación de la prueba de penetración (A18), aumento de capacidad de la nube para las pruebas de carga (A17) y dominio y certificados TLS de producción (A21). Al registrar el segundo se encontró que la cuenta de PayPal del cliente tampoco tenía activados los webhooks de producción. Se solicitó de inmediato y llegó en 3 días, antes de que bloqueara la prueba.
- **Criterios de cierre.** A10 tenía 9 criterios de cierre. Con la nueva medición, su avance real en la semana 15 era de 56 % y no de 80 %, lo que confirmó que el porcentaje anterior ocultaba el retraso.
- **Desviaciones.** El apoyo desde A11 consumió 2 de sus 5,3 días de holgura; A11 terminó a tiempo para A12. Definir los criterios de cierre de las 4 actividades abiertas tomó más de lo planeado (medio día en lugar de dos horas), porque hubo que acordarlos con el líder técnico.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 8,5 días | ≤ 3,5 días | 3,5 días (cierre de A12, semana 17) |

- **Comparación con la línea base y con la meta:** el retraso bajó de 8,5 a 3,5 días, por debajo del umbral de 5,75, y se cumple justo la meta. La reserva de cronograma disponible pasa de 3 a 8 días hábiles para las pruebas finales y la transición.
- **¿Se confirma la hipótesis?** Sí, con un matiz. La mayor parte de la recuperación (unos 5 días) vino de la contención, que es una acción puntual. Pero las dos acciones de proceso demostraron su efecto: el registro de dependencias encontró a tiempo el problema de los webhooks de PayPal, que habría sumado unos 3 días más, y la medición por criterios de cierre mostró el avance real de A10 (56 %), que el porcentaje declarado ocultaba. Con estas prácticas, el retraso de Wompi se habría visto en la semana 5, cuando llegó la solicitud de documentos, y no en la semana 15.

## 4. Actuar

La mejora es suficiente: el KPI-1 volvió por debajo del umbral y la causa raíz quedó atendida. Se estandariza lo siguiente:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| Definición del proceso: [[07e-Proceso-Evaluacion-Control]], tareas a.1, b.6 y b.11 y práctica CMMI SP 1.2 | Los compromisos externos se registran como `[DEP-XX]` con dueño y fecha límite y se revisan en la reunión semanal (SP 1.2). El avance de cada actividad se mide por criterios de cierre cumplidos (b.6). Los indicadores de plazo y costo pasan a ser KPI con meta y umbral (a.1), y la ejecución de los procesos críticos se monitorea con sus KPI (b.11, que pasa de *No se aplica* a *Se aplica*). |
| PMP, sección 6.3 Plan de control del cronograma ([[08a-PMP]]) | Toda dependencia de un tercero se registra como `[DEP-XX]` con dueño y fecha límite (LS de la actividad que la necesita menos 10 días hábiles). El KPI-1 se calcula con el avance por criterios de cierre. |
| PMP, sección 8.3 Gestión de riesgos | Cada acción preventiva de un riesgo que dependa de un tercero se registra también como `[DEP-XX]`, para que su ejecución tenga seguimiento. |
| Plantilla del issue de actividad (`.github/ISSUE_TEMPLATE/actividad.yml`) | Se agregan dos campos: *Criterios de cierre* (lista verificable) y *Dependencias externas* (issues `[DEP-XX]` que la bloquean). |
| Práctica del equipo | Seguimiento semanal con revisión de dependencias externas (práctica 4 de [[E2-05a-Practicas-Mejora-Continua]]). |
