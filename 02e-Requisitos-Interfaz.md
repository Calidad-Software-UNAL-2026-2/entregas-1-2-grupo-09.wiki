# 02e – Requisitos de interfaz

| ID | Sistema externo | Interacción | Notas |
|---|---|---|---|
| RI-01 | Wompi (tarjetas, Nequi, cuentas Bancolombia) | Tokenizar el medio de pago una vez (en Nequi el usuario acepta la suscripción en su celular), crear la fuente de pago, ejecutar cada cobro mensual sin el usuario presente y recibir los eventos `transaction.updated` y `nequi_token.updated` | Wompi no programa las fechas de cobro: el calendario mensual y los reintentos los ejecuta LiveStream (RF-25). La plataforma no almacena datos de tarjeta. Requiere cuenta de comercio habilitada para suscripciones en Wompi y en Nequi Negocios (con NIT del cliente). **Reembolsos (RF-28):** la anulación automática de Wompi solo aplica a pagos con tarjeta (incluida la tarjeta Nequi Visa); los pagos con saldo Nequi o cuenta Bancolombia se devuelven con el servicio de Pagos a Terceros de Wompi, como transferencia iniciada por el administrador. |
| RI-01b | PayPal | Suscripciones recurrentes para espectadores fuera de Colombia y sus webhooks de pago | Medio secundario; se mantiene del enunciado |
| RI-02 | WebRTC (servidor de medios/SFU, STUN/TURN) | Transmisión y recepción de audio/video en tiempo real | Los TURN son críticos para redes restrictivas |
| RI-03 | Servicio de correo transaccional | Verificación de cuenta, recuperación de contraseña, recibos | |
| RI-04 | Servicio de notificaciones push | Aviso de inicio de eventos | Inferido |
| RI-05 | Almacenamiento de objetos / CDN | Guardar grabaciones y entregarlas bajo demanda | Extensión Paso 1 |
| RI-06 | Proveedor de autenticación 2FA (TOTP/SMS) | Segundo factor | Requisito de calidad del enunciado |
| RI-07 | Navegadores (APIs WebRTC, MediaDevices) | Acceso a cámara y micrófono del creador | Compatibilidad con navegadores principales |
