# Paso 6.4 — Presupuesto y Curva S

Valores en pesos colombianos (COP). Supuestos en `06c-Estimacion-LiveStream.xlsx`, hoja `Supuestos` (tarifa de 45.000 COP/h, infraestructura 3,5 M/mes, herramientas 2,5 M, prueba de penetración 6 M: **supuestos del equipo, validar con cotizaciones**).

| Concepto | Valor (COP) |
|---|---|
| Mano de obra de actividades (PERT) | 155.160.000 |
| Gestión continua del proyecto | 23.400.000 |
| Infraestructura en la nube | 21.000.000 |
| Herramientas y licencias | 2.500.000 |
| Prueba de penetración externa | 6.000.000 |
| Costo base (línea base de costos) | 208.060.000 |
| Reserva de contingencia | 20.806.000 |
| Línea base con contingencia | 228.866.000 |
| Reserva de gestión | 11.443.300 |
| PRESUPUESTO TOTAL (precio de costo) | 240.309.300 |

## Reservas
- **Reserva de contingencia (10 % del costo base = 20.806.000 COP):** cubre los riesgos *identificados* en el registro (RSG-01 a RSG-15). Se libera por decisión del gerente del proyecto cuando un riesgo se materializa, con registro en el issue del riesgo.
  - **Por qué 10 %:** la reserva financia los planes de contingencia de los 6 riesgos de exposición alta, que son los que tienen costo directo si se activan: servidor de medios de respaldo (RSG-01), capacidad extra en la nube durante picos (RSG-02), conciliación manual de pagos (RSG-03), retiro de contenido y atención de reclamos (RSG-05), respuesta a incidentes de seguridad (RSG-06) y horas extra en la ruta crítica (RSG-08). Las acciones de *prevención* de esos riesgos (prototipo WebRTC, pruebas de carga, prueba de penetración) ya están dentro del costo base.
  - **Cuánto representa:** 20.806.000 COP ≈ 462 horas a la tarifa de 45.000 COP/h, es decir, unas 2,3 semanas del equipo completo de 5 personas. Es el mismo orden de la holgura de cronograma (2,3 semanas), lo que hace coherente el colchón de tiempo con el de dinero.
  - **Límite del método:** como el análisis de riesgos de esta entrega es cualitativo (P × I en escala 1–5), el porcentaje es un juicio del equipo y no un valor monetario esperado; se recalcula con datos reales al cierre de cada incremento.
- **Reserva de gestión (5 % sobre línea base con contingencia = 11.443.300 COP):** cubre riesgos *desconocidos*; solo se usa con aprobación del cliente y se incorpora a la línea base al usarse. Incluye la reserva de cronograma de 2,3 semanas.
- La línea base de costos **no** incluye la reserva de gestión.

## Curva S (línea base de costos)
![Curva S](curva-s.png)

| Semana | Costo semanal | Acumulado | % acumulado |
|---|---|---|---|
| 1 | 10.803.846 | 10.803.846 | 5.2% |
| 2 | 7.443.846 | 18.247.692 | 8.8% |
| 3 | 6.723.846 | 24.971.538 | 12.0% |
| 4 | 5.403.846 | 30.375.385 | 14.6% |
| 5 | 6.843.846 | 37.219.231 | 17.9% |
| 6 | 7.083.846 | 44.303.077 | 21.3% |
| 7 | 10.803.846 | 55.106.923 | 26.5% |
| 8 | 10.803.846 | 65.910.769 | 31.7% |
| 9 | 10.803.846 | 76.714.615 | 36.9% |
| 10 | 9.723.846 | 86.438.462 | 41.5% |
| 11 | 6.063.846 | 92.502.308 | 44.5% |
| 12 | 7.203.846 | 99.706.154 | 47.9% |
| 13 | 8.883.846 | 108.590.000 | 52.2% |
| 14 | 9.003.846 | 117.593.846 | 56.5% |
| 15 | 6.603.846 | 124.197.692 | 59.7% |
| 16 | 6.483.846 | 130.681.538 | 62.8% |
| 17 | 8.523.846 | 139.205.385 | 66.9% |
| 18 | 10.263.846 | 149.469.231 | 71.8% |
| 19 | 7.383.846 | 156.853.077 | 75.4% |
| 20 | 8.763.846 | 165.616.923 | 79.6% |
| 21 | 15.783.846 | 181.400.769 | 87.2% |
| 22 | 9.603.846 | 191.004.615 | 91.8% |
| 23 | 5.883.846 | 196.888.462 | 94.6% |
| 24 | 7.563.846 | 204.452.308 | 98.3% |
| 25 | 1.803.846 | 206.256.154 | 99.1% |
| 26 | 1.803.846 | 208.060.000 | 100.0% |

**Lectura:** el gasto se concentra en las semanas 6 a 16 (incrementos 1 y 2, que incluyen más personas en paralelo) y se aplana en las semanas 25 y 26, donde solo corren infraestructura y gestión (reserva de cronograma).

## Resumen y conclusión del trabajo práctico en GitHub Projects

- **Hitos:** 6 Milestones (H1 a H6) en las semanas 6, 13, 17, 20, 23 y 24, cada uno con su entregable y su revisión con el cliente.
- **Actividades:** 23 issues de actividad (ACT-01 a ACT-23), cada uno con su hito, predecesoras, número de personas y las tres estimaciones PERT (optimista, más probable y pesimista); en la vista **Roadmap** se ven como barras con fechas de inicio y fin, que forman el diagrama de Gantt.
- **Ruta crítica:** 15 actividades con el label `ruta-critica` (A01 → A02 → A03 → A04 → A06 → A08 → A09 → A10 → A12 → A14 → A16 → A17 → A20 → A21 → A23). Su duración esperada es de 118,5 días hábiles (unas 23,7 semanas), con una desviación de 4,06 días, lo que da un 99,8 % de probabilidad de terminar dentro de las 26 semanas disponibles.
- **Conclusión:** el cronograma cabe en el plazo con 2,3 semanas de reserva, y el costo base de 208.060.000 COP se distribuye según la curva S de esta página. Las desviaciones se controlan cada semana comparando el avance del Project con esta línea base (ver [[07e-Proceso-Evaluacion-Control]]).

