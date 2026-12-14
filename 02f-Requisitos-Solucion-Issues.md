# 02f – Requisitos de solución

> Resumen de los requisitos registrados como issues. Cada módulo es un issue `[MOD-XX]` (label `tipo:modulo`). Cada RF/RNF es sub-issue de su módulo. Formato RF: **Como** rol, **quiero** funcionalidad, **para** beneficio + criterios de aceptación.
> (E) = proviene de la extensión del Paso 1. RF-41 se agregó al final de la numeración para no renumerar issues existentes; pertenece a MOD-05.

## [MOD-00] Transversal

Requisitos globales de calidad del sistema.

| ID         | Característica  | Enunciado                                                          | Métrica / umbral                                                                                                          |
| ---------- | --------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| RNF-01     | Eficiencia      | Respuesta de la interfaz                                           | ≤ 2 s en el percentil 95                                                                                                  |
| RNF-02     | Eficiencia      | Tiempo de carga de video                                           | ≤ 3 s en el percentil 95 con red ≥ 5 Mbps                                                                                 |
| RNF-03     | Eficiencia      | Latencia de transmisión creador→espectador (_supuesto del equipo_) | ≤ 1 s en el percentil 95 (WebRTC permite interacción en tiempo real: preguntas y encuestas pierden sentido con más retraso)                                                                                                                     |
| RNF-04     | Disponibilidad  | Disponibilidad del servicio                                        | ≥ 99,9 % mensual                                                                                                          |
| RNF-05     | Seguridad       | Cifrado en tránsito y en reposo                                    | TLS 1.2+ y AES-256; 0 datos de tarjeta almacenados                                                                        |
| RNF-06     | Usabilidad      | Satisfacción de uso                                                | SUS ≥ 80 en pruebas con ≥ 10 usuarios                                                                                     |
| RNF-07     | Compatibilidad  | Navegadores y dispositivos                                         | Últimas 2 versiones de Chrome, Firefox, Safari, Edge; móvil y escritorio                                                  |
| RNF-08     | Escalabilidad   | Capacidad concurrente (_supuesto_)                                 | 2.000 espectadores en un evento, 200 transmisiones simultáneas y 20.000 espectadores totales sin degradar RNF-01 a RNF-03 |
| RNF-09     | Confiabilidad   | Pruebas de estrés y carga                                          | 0 fallos críticos con 120 % de la carga objetivo durante 1 h                                                              |
| RNF-10     | Mantenibilidad  | Código modular y documentado                                       | Cobertura de pruebas unitarias ≥ 70 %; documentación de APIs al 100 %                                                     |
| RNF-11     | Accesibilidad   | Interfaz accesible para todas las edades                           | Cumplimiento WCAG 2.1 nivel AA                                                                                            |
| RNF-12     | Cumplimiento    | Protección de datos personales                                     | Conformidad con Ley 1581 de 2012; consentimiento registrado                                                               |
| RNF-13     | Recuperabilidad | Recuperación ante falla (RTO)                                      | ≤ 15 min                                                                                                                  |
| RNF-14 (E) | Confiabilidad   | Disponibilidad de grabación                                        | Disponible ≤ 15 min tras fin del evento; pérdida ≤ 1 %; retención ≥ 90 días                                               |

## [MOD-01] Cuentas y autenticación

- **RF-01** Como espectador, quiero registrarme con correo y contraseña, para acceder a la plataforma. _Criterios:_ correo único; verificación por enlace; contraseña con mínimo 8 caracteres.
- **RF-02** Como usuario, quiero iniciar y cerrar sesión, para proteger mi cuenta. _Criterios:_ bloqueo temporal tras 5 intentos fallidos; sesión expira por inactividad.
- **RF-03** Como usuario, quiero activar autenticación de dos factores, para mayor seguridad. _Criterios:_ obligatorio para creadores y administradores; códigos de respaldo.
- **RF-04** Como usuario, quiero recuperar mi contraseña, para recuperar el acceso. _Criterios:_ enlace con vigencia de 30 min.
- **RF-05** Como creador, quiero tener un perfil público (nombre, descripción, imagen), para que la audiencia me conozca.
- **RF-06** Como espectador, quiero solicitar el rol de creador, para poder transmitir. _Criterios:_ el administrador aprueba o rechaza con motivo.

## [MOD-02] Gestión y reproducción de transmisiones

- **RF-07** Como creador, quiero crear un evento (título, descripción, categoría, imagen), para promocionarlo.
- **RF-08** Como creador, quiero programar fecha y hora del evento, para anunciarlo con anticipación. _Criterios:_ no se permite fecha pasada; se puede editar hasta 10 min antes.
- **RF-09** Como creador, quiero iniciar y finalizar la transmisión desde el navegador, para emitir sin software adicional. _Criterios:_ prueba previa de cámara/micrófono; estado visible "en vivo".
- **RF-10** Como creador, quiero configurar la privacidad (pública, solo suscriptores, enlace privado), para controlar quién ve mi evento.
- **RF-11** Como espectador, quiero explorar y buscar eventos por categoría, creador o fecha, para encontrar contenido de interés.
- **RF-12** Como espectador, quiero que el video se adapte a mi conexión, para ver sin cortes. _Criterios:_ calidad adaptativa automática.
- **RF-13** Como espectador, quiero elegir manualmente la calidad de video, para ahorrar datos.
- **RF-14** Como espectador, quiero compartir el enlace de un evento público, para invitar a otros.

## [MOD-03] Chat e interacción

- **RF-15** Como espectador, quiero enviar mensajes en el chat en tiempo real, para participar. _Criterios:_ entrega a todos en ≤ 2 s; límite de 300 caracteres.
- **RF-16** Como espectador, quiero enviar reacciones, para expresar mi opinión rápidamente.
- **RF-17** Como creador, quiero lanzar encuestas en vivo, para conocer la opinión de la audiencia. _Criterios:_ un voto por usuario; resultados en tiempo real.
- **RF-18** Como espectador, quiero enviar preguntas y votar las de otros, para que el creador responda las más relevantes.
- **RF-19** Como creador o moderador, quiero silenciar o expulsar usuarios y borrar mensajes, para mantener un ambiente sano.
- **RF-20** Como creador, quiero definir palabras bloqueadas, para filtrar el chat automáticamente.
- **RF-21** Como creador, quiero delegar moderación a otro usuario, para repartir la carga durante eventos grandes.

## [MOD-04] Suscripciones y pagos

- **RF-22** Como creador, quiero definir planes de suscripción (precio, beneficios), para monetizar mi contenido.
- **RF-23** Como espectador, quiero suscribirme a un creador pagando con tarjeta, Nequi o cuenta Bancolombia (vía Wompi) o con PayPal si estoy fuera de Colombia, para acceder a su contenido exclusivo. _Criterios:_ acceso inmediato tras confirmación del pago (evento `transaction.updated` en APPROVED); con Nequi, el acceso se activa cuando el usuario acepta la suscripción en su celular.
- **RF-24** Como espectador, quiero cancelar mi suscripción, para dejar de pagar. _Criterios:_ acceso hasta fin del periodo pagado.
- **RF-25** Como espectador, quiero que mi suscripción se renueve automáticamente y ser avisado si el pago falla, para no perder acceso. _Criterios:_ LiveStream programa el cobro de cada periodo contra la fuente de pago guardada en Wompi (la pasarela no lo hace sola); 3 reintentos en días distintos y notificación tras cada fallo; si los 3 fallan, el acceso se suspende al final del periodo pagado.
- **RF-26** Como espectador, quiero ver mi historial de pagos y recibos, para llevar control de mis gastos.
- **RF-27** Como creador, quiero ver mis ingresos y comisiones, para conocer lo que gano.
- **RF-28** Como administrador, quiero gestionar reembolsos y disputas, para atender reclamos de pago. _Criterios:_ si el pago fue con tarjeta, el reembolso se solicita como anulación en Wompi o PayPal; si fue con saldo Nequi o cuenta Bancolombia, se ejecuta como transferencia por Pagos a Terceros de Wompi; cada reembolso queda registrado con su estado y motivo.

## [MOD-05] Analítica

- **RF-29** Como creador, quiero ver espectadores concurrentes y actividad del chat durante el evento, para ajustar la transmisión.
- **RF-30** Como creador, quiero un reporte posterior (pico de audiencia, duración promedio, nuevas suscripciones), para evaluar el evento.
- **RF-31** Como administrador, quiero ver métricas de calidad de transmisión (latencia, desconexiones), para detectar problemas técnicos.
- **RF-41** Como creador, quiero exportar en PDF un reporte de audiencia de un evento (pico y promedio de espectadores, duración media de visualización, mensajes y reacciones), para compartirlo con mis patrocinadores como evidencia del alcance logrado. _Criterios:_ las cifras coinciden con el reporte post-evento (RF-30); el reporte no incluye datos personales de los espectadores (Ley 1581, RNF-12); disponible a más tardar 15 min después de finalizado el evento. _Atiende NI-12 (patrocinador)._

## [MOD-06] Administración y moderación de la plataforma

- **RF-32** Como administrador, quiero listar, suspender y reactivar usuarios, para hacer cumplir las normas.
- **RF-33** Como administrador, quiero ver las transmisiones activas y cortarlas si infringen las normas, para evitar contenido ilegal o dañino.
- **RF-34** Como espectador, quiero reportar un evento o grabación (inapropiado o derechos de autor), para proteger a la comunidad.
- **RF-35** Como administrador, quiero un panel con métricas globales (usuarios, ingresos, uso), para optimizar la plataforma.

## [MOD-07] (E) Grabación y contenido bajo demanda

- **RF-36** Como creador, quiero que mis transmisiones se graben automáticamente, para ofrecerlas luego.
- **RF-37** Como espectador, quiero ver grabaciones según mi nivel de suscripción, para recuperar eventos perdidos.
- **RF-38** Como creador, quiero publicar, restringir o eliminar mis grabaciones, para controlar mi contenido.

## [MOD-08] Notificaciones

- **RF-39** Como espectador, quiero ser notificado cuando un creador que sigo inicie un evento, para no perderlo.
- **RF-40** Como usuario, quiero configurar mis preferencias de notificación, para recibir solo lo que me interesa.
