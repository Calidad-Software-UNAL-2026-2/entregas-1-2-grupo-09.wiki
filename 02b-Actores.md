# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| **Visitante** | Persona sin cuenta que explora los eventos públicos de la plataforma. | Inferido (§4: los espectadores "podrán registrarse") |
| **Espectador** | Usuario registrado que ve eventos en vivo, interactúa mediante comentarios, reacciones y preguntas, y puede suscribirse a creadores. | Mencionado explícitamente (§2, §3, §4) |
| **Suscriptor** | Rol del espectador que paga la suscripción de un creador y accede a su contenido exclusivo y a sus repeticiones. | Mencionado explícitamente (§4) + extensión del equipo (Paso 1) |
| **Creador de contenido / Anfitrión** | Artista independiente, institución educativa o empresa que crea, programa y transmite eventos, gestiona sus suscripciones y modera su chat. | Mencionado explícitamente (§2, §4) |
| **Moderador** | Usuario al que el anfitrión delega la moderación del chat durante sus transmisiones. | Inferido (§4: "herramientas de moderación de chat") |
| **Patrocinador** | Marca u organización interesada en asociarse a las transmisiones. En esta versión no interactúa con el sistema: queda fuera del alcance  (ver [[04b-Declaracion-Alcance]]). | Mencionado explícitamente (§2) |
| **Administrador de la plataforma** | Gestiona usuarios, supervisa el contenido transmitido y analiza los datos de rendimiento de la plataforma. | Mencionado explícitamente (§4) |
| **Plataforma de pagos (Stripe / PayPal)** | Sistema externo que procesa los cobros recurrentes de las suscripciones y los pagos a creadores. | Mencionado explícitamente (§2, §3) |
| **Servicio de notificaciones** | Sistema externo que hace llegar avisos a los usuarios por correo y en el navegador. | Inferido (avisos de eventos y de pagos; §6: autenticación de dos factores) |
| **Servicio de almacenamiento y distribución de video (CDN)** | Sistema externo que almacena las grabaciones y entrega el video en vivo y bajo demanda a los espectadores con baja latencia. | Inferido (§5: retraso mínimo y calidad estable; §6: carga de video ≤ 3 s) + extensión del equipo (Paso 1) |