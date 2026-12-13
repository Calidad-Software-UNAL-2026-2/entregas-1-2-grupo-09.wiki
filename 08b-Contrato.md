# Paso 8.3 — Contrato


## Verificación del contrato (lista de control)

| Aspecto                                                               | Cómo lo cubre este contrato                                             |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Capacidad del proveedor                                               | Cláusula 1.3: equipo, experiencia y plan; RSG-08, RSG-09                |
| Requisitos coherentes y que cubren necesidades                        | Anexo 1: 41 RF y 14 RNF trazados a necesidades de negocio e interesados |
| Cambios y escalamiento de problemas                                   | Cláusulas 3 y 11; Anexo 6 (orden de cambio)                             |
| Cooperación, propiedad, garantía, derechos de autor, confidencialidad | Cláusulas 5, 6, 7 y 8                                                   |
| Criterios y procedimientos de aceptación                              | Cláusula 4 y Anexo 4                                                    |

## 1. Identificación

**Lugar y fecha:** Medellín, 27 de julio de 2027.
**Partes:** **"Cliente":** Arthur Smith, persona natural que actúa en nombre propio, NIT 800.123.456-7, con domicilio en Medellín. **"Proveedor":** NodoNueve Software S.A.S., NIT 901.909.009-9, con domicilio en Medellín, representada legalmente por Adrián (Persona B).
**Preámbulo.** El Cliente requiere una plataforma que permita transmitir eventos en vivo con interacción en tiempo real y monetización por suscripción; las plataformas existentes no ofrecen la flexibilidad necesaria. El Proveedor presentó una propuesta en respuesta a la solicitud del Cliente y fue seleccionado. Las partes acuerdan lo siguiente.
**1.3 Capacidad del Proveedor.** El Proveedor declara contar con un equipo de ejecución de 5 desarrolladores, ciclo de vida definido, plan de gestión de proyecto y de aseguramiento de la calidad (PMP, `08a`), que forman parte del contrato.

## 2. Objeto y alcance

**Objeto.** Desarrollar la plataforma **"LiveStream"** según el **Anexo 1** (especificación de requisitos), que es la base para decidir si el producto cumple.
**Alcance incluido.** Diseño, desarrollo, pruebas, implementación y soporte durante el periodo de garantía de los 9 módulos (MOD-00 a MOD-08), 41 RF y 14 RNF, incluidos grabación y reproducción bajo demanda, integración con Wompi (tarjeta, Nequi y cuenta Bancolombia) y PayPal, panel de administración y analítica.
**Exclusiones.** Aplicaciones móviles nativas, ingesta RTMP/OBS, publicidad, gestión de campañas de patrocinio dentro de la plataforma (se incluye solo el reporte exportable para patrocinadores, RF-41) y propinas, múltiples idiomas, DRM, detección automática de derechos de autor, operación y mantenimiento posteriores a la garantía. Cualquier trabajo excluido solo se hace mediante orden de cambio (cláusula 3).
**Límites de capacidad.** El producto se dimensiona para 2.000 espectadores por evento, 200 transmisiones simultáneas y 20.000 espectadores concurrentes totales; una capacidad mayor es un cambio de alcance.
**Tipo de contrato.** Precio fijo con control de cambios: es apropiado porque los requisitos quedan acordados en el Anexo 1; el riesgo de sobrecosto lo asume el Proveedor y el riesgo de cambios lo asume el Cliente (cláusula 3).

## 3. Control de cambios

1. Todo cambio al Anexo 1 se solicita por escrito (Anexo 6) y el Proveedor responde en 5 días hábiles con impacto en alcance, plazo, costo y riesgos.
2. Los cambios se cobran a **tiempo y materiales**, a la tarifa de **51.750 COP por hora** (más IVA), y el plazo se ajusta con base en el cronograma crítico.
3. El Proveedor puede rechazar cambios que pongan en riesgo los RNF; ningún cambio verbal obliga a las partes.
4. **Escalamiento:** el gerente de proyecto de cada parte → representantes legales → mediación (cláusula 10).
5. _Escenarios previstos:_ (a) el Cliente pide módulos excluidos (apps nativas, propinas) → orden de cambio y nuevo cronograma; (b) el Cliente pide una capacidad superior al límite → cambio con prueba de carga adicional; (c) cambios de las pasarelas de pago que obliguen a rehacer la integración → cambio por causa de un tercero, sin penalización para el Proveedor.

## 4. Entregables, criterios y procedimiento de aceptación

**Entregables:** PMP y contrato; especificación de requisitos; arquitectura y diseño; incrementos 1, 2 y 3; informes de verificación y validación; producto desplegado; manuales y documentación de APIs; acta de aceptación.
**Criterios de aceptación (medibles, Anexo 4):** interfaz ≤ 2 s (P95); carga de video ≤ 3 s (P95, red ≥ 5 Mbps); latencia de transmisión ≤ 1 s (P95); 200 transmisiones y 2.000 espectadores por evento sin degradar; cifrado y 2FA; SUS ≥ 80 con al menos 10 usuarios; grabación disponible ≤ 15 min tras el evento, pérdida ≤ 1 % y retención de 90 días; sin defectos críticos abiertos; cobertura de pruebas unitarias ≥ 70 %.
**Procedimiento.** El Proveedor entrega cada incremento con su informe de verificación; el Cliente tiene **10 días hábiles** para aceptar u observar por escrito; si no se pronuncia, el incremento se considera aceptado. Ante incumplimiento de criterios, el Proveedor corrige en un plazo de 15 días hábiles y vuelve a entregar (hasta 2 reintentos). La aceptación final exige el acta firmada.

## 5. Plazos

| Fase                            | Semanas | Entrega                                         |
| ------------------------------- | ------- | ----------------------------------------------- |
| H1 Inicio y planificación       | 1–6     | PMP, requisitos, arquitectura, prototipo WebRTC |
| H2 Incremento 1                 | 6–13    | Cuentas, transmisiones y chat                   |
| H3 Incremento 2                 | 13–17   | Suscripciones, pagos y VOD                      |
| H4 Incremento 3                 | 17–20   | Analítica, administración, notificaciones       |
| H5 Pruebas finales y validación | 20–23   | Informes de carga, seguridad y SUS              |
| H6 Transición y cierre          | 21–24   | Despliegue, documentación y acta                |

**Fecha límite contractual: semana 26** desde la firma (el plan esperado termina en la semana 24; las semanas 25–26 son reserva del cronograma). Los hitos intermedios son fechas objetivo: un retraso se corrige con un plan de recuperación del Proveedor. El plazo se suspende mientras el Cliente no entregue información o aprobaciones debidas en 5 días hábiles.

## 6. Precio y forma de pago

**Precio total:** **276.400.000 COP** más IVA, de precio fijo. Los pagos están ligados a hitos, lo que reduce el riesgo para ambas partes:
| # | Hito | % | Valor (COP) | Fecha objetivo |
|---|---|---|---|---|
| 1 | Anticipo a la firma del contrato | 20% | 55.280.000 | Firma (semana 0) |
| 2 | Hito H1 – Inicio y planificación (PMP, requisitos, arquitectura y prototipo WebRTC aprobados) | 10% | 27.640.000 | Semana 6 |
| 3 | Hito H2 – Incremento 1: núcleo de transmisión (cuentas, transmisiones, chat) verificado | 20% | 55.280.000 | Semana 13 |
| 4 | Hito H3 – Incremento 2: suscripciones, pagos y VOD verificados | 20% | 55.280.000 | Semana 17 |
| 5 | Hito H4 – Incremento 3: analítica, administración y notificaciones verificados | 10% | 27.640.000 | Semana 20 |
| 6 | Hito H6 – Aceptación final (tras pruebas finales, despliegue y acta de aceptación) | 15% | 41.460.000 | Semana 24 |
| 7 | Retención liberada al terminar la garantía (90 días) | 5% | 13.820.000 | Aceptación + 90 días |

Las facturas se pagan en 15 días calendario; el retraso en el pago causa interés moratorio a la tasa legal máxima. Si el Cliente se retrasa más de 15 días en un pago, el Proveedor puede suspender el trabajo y el plazo se amplía por el mismo tiempo. Los costos de infraestructura de producción posteriores a la aceptación (nube, CDN, almacenamiento, comisiones de pasarela) son del Cliente; durante el desarrollo ya están incluidos en el precio.

## 7. Propiedad intelectual

Al terminar y pagar todo el precio, el Cliente será dueño del software desarrollado: el Proveedor **cede los derechos patrimoniales** (usar, copiar, distribuir y explotar la obra). Los **derechos morales** (reconocimiento de la autoría) se mantienen en los autores conforme al Convenio de Berna, art. 6bis. Las librerías de terceros y componentes de código abierto conservan sus licencias y el Proveedor los lista en un anexo. **Contenido de los creadores:** el Cliente es responsable de la licencia del contenido transmitido (música, imágenes); la plataforma incluye reporte y baja de contenido (RF-34 y RF-33), y el Proveedor no responde por reclamos de derechos de autor de terceros sobre ese contenido.

## 8. Confidencialidad y protección de datos

El Proveedor no divulgará la información del Cliente durante el contrato ni durante **5 años** después. Frente a la **Ley 1581 de 2012**, el Cliente es responsable del tratamiento de datos de los usuarios finales y el Proveedor actúa como encargado únicamente para desarrollar y probar; en pruebas usará datos sintéticos. La plataforma no almacena datos de tarjeta (los gestionan Wompi y PayPal). El registro está limitado a mayores de 18 años.

## 9. Garantía y soporte

Durante **90 días** desde el acta de aceptación el software funcionará conforme al Anexo 1, sin defectos importantes, con soporte sin costo adicional. Los defectos críticos (caída o pérdida de cobros) tienen respuesta en 4 horas hábiles y resolución en 48 horas; los mayores en 5 días hábiles; los menores en el siguiente incremento. La disponibilidad objetivo del 99,9 % se mide sobre los componentes bajo control del Proveedor; **no cubre** caídas de la nube, de pasarelas de pago u otros terceros, mantenimientos programados ni mal uso. Quedan fuera de garantía los cambios hechos por terceros al código y las capacidades superiores al límite de la cláusula 2. Después de la garantía, el soporte se pacta en un contrato aparte.

## 10. Penalizaciones por retraso e incumplimientos

**Retraso.** Si el Proveedor entrega el producto aceptado después de la semana 26 por causas que le sean imputables, pagará **0,5 % del precio total por cada semana de retraso, con tope del 10 %**. Decisión del equipo sobre las preguntas de la clase: (1) **sí hay límite máximo** (10 %), para que el riesgo del Proveedor sea acotado y asegurable; (2) se calcula sobre el **total** y solo a la fecha final, porque el daño al Cliente es el lanzamiento tardío, mientras los retrasos de hitos se gestionan con planes de recuperación. No hay penalización por retrasos causados por el Cliente, cambios aprobados, fuerza mayor o fallas de terceros.
**Incumplimiento de calidad.** Si el producto no cumple los criterios de aceptación tras 2 reintentos, el Cliente puede retener hasta el 10 % del siguiente pago hasta corregirlos, o terminar el contrato (cláusula 11).
**Incumplimientos del Cliente.** Falta de aprobaciones o de pagos: suspensión y ampliación de plazo (cláusulas 5 y 6).
**Salida de personal clave.** El Proveedor reemplaza a un integrante con perfil equivalente en 10 días hábiles sin costo ni cambio de plazo.
**Fuerza mayor.** Hechos imprevisibles y externos suspenden las obligaciones afectadas mientras duren.
**Límite de responsabilidad.** La responsabilidad total del Proveedor se limita al precio del contrato, excepto dolo o culpa grave.

## 11. Terminación anticipada

Cualquiera de las partes puede terminar el contrato ante un **incumplimiento importante** no corregido en 30 días calendario tras aviso escrito. El Cliente paga los servicios ya prestados y los hitos aceptados; el Proveedor entrega el trabajo hecho hasta la fecha. Si el Cliente termina por conveniencia, paga lo ejecutado más el 10 % del saldo pendiente. Sobreviven las cláusulas de confidencialidad, propiedad y disputas.

## 12. Resolución de disputas

Primero **mediación** (un tercero ayuda a acordar) en un centro de conciliación de Medellín; si no hay acuerdo en 30 días, **arbitraje** (un tercero decide de forma obligatoria) ante el Centro de Arbitraje y Conciliación de la Cámara de Comercio de Medellín para Antioquia, con un árbitro, sede en Medellín y en español.

## 13. Ley aplicable, disposiciones generales y firmas

**Ley aplicable:** leyes de la República de Colombia. Los cambios se hacen siempre por escrito. Si una cláusula es inválida, las demás siguen vigentes. El contrato se firma en dos ejemplares.
| Parte | Nombre | Rol | Fecha | Firma |
|---|---|---|---|---|
| Cliente | Arthur Smith | Cliente (en nombre propio) | 27/07/2027 | |
| Proveedor | NodoNueve Software S.A.S., por Adrián (Persona B) | Representante legal | 27/07/2027 | |

## Anexos

1. Especificación de requisitos (41 RF y 14 RNF, `02f`) · 2. Cronograma (`06a`) · 3. Presupuesto y plan de pagos (`06b`, cláusula 6) · 4. Criterios de aceptación · 5. Acuerdo de nivel de servicio en garantía (cláusula 9) · 6. Formato de orden de cambio · 7. Lista de componentes de terceros.

## Limitaciones y adaptaciones de este modelo

- El precio y la utilidad (15 %) son supuestos de la oferta; el contrato debe revisarlo un abogado antes de firmarse.
- Entre los tipos de contrato de la clasificación FAR se eligió precio fijo con control de cambios porque los requisitos están documentados; el costo más porcentaje del costo se descartó por incentivar el sobrecosto.
- Las cláusulas (cambios, capacidad, terceros, contenido, datos, penalización) se adaptaron a los riesgos RSG-01 a RSG-15 y al dominio de streaming.
