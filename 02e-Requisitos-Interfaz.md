# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

| Sistema/Servicio externo | Tipo de interacción | Justificación/Origen |
|---|---|---|
| **RI-01** Plataforma de pagos **Stripe** | LiveStream le solicita cobrar las suscripciones y pagar a los creadores; Stripe le confirma si cada cobro fue exitoso, falló o fue reembolsado. | Mencionado explícitamente (§3). Es el medio de monetización del proyecto (N-1). Relacionado con RF-06, RF-28 a RF-32, RNF-11 y RNF-18. |
| **RI-02** Plataforma de pagos **PayPal** | La misma interacción de RI-01, como alternativa de pago. | Mencionado explícitamente (§3: "Stripe o PayPal"). **[SUP]** El equipo integra ambas para no depender de una sola. Relacionado con RF-06, RF-28 a RF-32, RNF-11 y RNF-18. |
| **RI-03** Proveedor de identidad (cuenta de Google) | El usuario se registra o inicia sesión con su cuenta de Google; el proveedor confirma su identidad y su correo. | **[SUP]** Inferido: facilita el registro y apoya la meta de captar 10.000 usuarios (N-3). Relacionado con RF-01 y RF-02. |
| **RI-04** Servicio de correo electrónico | LiveStream envía confirmaciones de cuenta, enlaces de recuperación de contraseña, códigos del segundo factor y avisos de eventos y pagos. | Inferido: el registro, la autenticación de dos factores (§6) y los avisos requieren un canal de comunicación con el usuario. Relacionado con RF-01, RF-03, RF-04, RF-40 y RF-41. |
| **RI-05** Servicio de notificaciones del navegador | LiveStream envía avisos de eventos al navegador del usuario aunque no tenga la página abierta. | Inferido: el usuario debe enterarse a tiempo de los eventos en vivo (N-2). Relacionado con RF-40. |
| **RI-06** Navegador del usuario (tecnología WebRTC) | LiveStream accede, con permiso del usuario, a la cámara, el micrófono o la pantalla del anfitrión, y reproduce el video en el navegador del espectador. | Mencionado explícitamente (§3: "WebRTC para la transmisión en tiempo real"). Relacionado con RF-10, RF-14 y RF-15. |
| **RI-07** Servicio de distribución de video en tiempo real | Recibe la señal del anfitrión y la reparte a cientos de espectadores al mismo tiempo, incluidos los que están detrás de redes restringidas. | Inferido: una conexión directa entre navegadores no alcanza para cientos de espectadores; este servicio es necesario para cumplir el bajo retraso y la escalabilidad (§5). Relacionado con RF-10, RF-14, RF-42, RNF-03 y RNF-06. |
| **RI-08** Servicio de almacenamiento y distribución de archivos | Guarda las grabaciones y las imágenes de los eventos, y las entrega a los espectadores. | **[Extensión del equipo]** Necesario para la grabación y repetición bajo demanda ([[01-Extension-Modelo-Verbal]], N-7). Relacionado con RF-08, RF-42 a RF-44 y RNF-17. |
