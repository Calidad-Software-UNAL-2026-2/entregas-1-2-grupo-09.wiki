# 02e – Requisitos de interfaz

| ID | Sistema externo | Interacción | Notas |
|---|---|---|---|
| RI-01 | Nequi / PayPal | Crear suscripciones recurrentes, recibir *webhooks* de pago exitoso/fallido/cancelado, procesar reembolsos | La plataforma no almacena datos de tarjeta |
| RI-02 | WebRTC (servidor de medios/SFU, STUN/TURN) | Transmisión y recepción de audio/video en tiempo real | Los TURN son críticos para redes restrictivas |
| RI-03 | Servicio de correo transaccional | Verificación de cuenta, recuperación de contraseña, recibos | |
| RI-04 | Servicio de notificaciones push | Aviso de inicio de eventos | Inferido |
| RI-05 | Almacenamiento de objetos / CDN | Guardar grabaciones y entregarlas bajo demanda | Extensión Paso 1 |
| RI-06 | Proveedor de autenticación 2FA (TOTP/SMS) | Segundo factor | Requisito de calidad del enunciado |
| RI-07 | Navegadores (APIs WebRTC, MediaDevices) | Acceso a cámara y micrófono del creador | Compatibilidad con navegadores principales |
