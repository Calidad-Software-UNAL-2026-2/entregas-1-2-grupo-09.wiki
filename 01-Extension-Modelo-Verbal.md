# 01 – Extensión del modelo verbal

> **Convención:** el bloque "Enunciado original" resume lo que ya trae el modelo verbal. Todo lo marcado como **[DECISIÓN DEL EQUIPO]** es una extensión propia, no parte del enunciado.

## Aclaraciones y ambigüedades detectadas en el enunciado original
- No se define cuántos espectadores **concurrentes** debe soportar la plataforma (solo "10.000 usuarios en 3 meses"). *Supuesto del equipo:* 10.000 usuarios registrados no implican 10.000 concurrentes; se dimensiona para 2.000 espectadores concurrentes en un evento, 200 transmisiones simultáneas y 20.000 espectadores concurrentes totales.
- No se indica el modelo de monetización exacto (suscripción mensual por creador). *Supuesto:* suscripción recurrente mensual por creador, con comisión de la plataforma sobre cada pago.
- "Usuarios de todas las edades" abre el tema de menores de edad y consentimiento. *Supuesto:* registro solo para mayores de 18 años, o con autorización de acudiente (a definir con el cliente).

## **[DECISIÓN DEL EQUIPO] Funcionalidad adicional: grabación automática y reproducción bajo demanda (VOD)**
El equipo decide que toda transmisión se **grabe automáticamente** y quede disponible como contenido bajo demanda una vez finalizada. El creador podrá decidir si la grabación es pública, solo para suscriptores o se elimina, y los suscriptores podrán ver eventos que se perdieron. Esta decisión nace del dominio: el valor de una suscripción baja si el contenido desaparece al terminar el evento, y los creadores educativos (clases, conferencias) necesitan repetición del contenido. También reduce el riesgo de reclamos por "evento pagado y no visto" cuando hay caídas de red.

## **[DECISIÓN DEL EQUIPO] Requisito de calidad asociado**
*Eficiencia de desempeño / confiabilidad:* la grabación de un evento debe estar disponible para reproducción **a más tardar 15 minutos después de finalizada la transmisión**, con una **pérdida máxima del 1 % de la duración grabada**, y mantenerse almacenada **90 días** como mínimo salvo que el creador la elimine. Se verificará con pruebas de carga de transmisión + comprobación automática de duración grabada frente a duración emitida.

## **[DECISIÓN DEL EQUIPO] Riesgos y requisitos adicionales inferidos del dominio**
- **Derechos de autor:** transmisiones con música o contenido de terceros (conciertos, eventos deportivos) pueden generar reclamos; se prevé mecanismo de reporte y baja de contenido.
- **Protección de datos personales:** cumplimiento de la Ley 1581 de 2012 (Colombia) y manejo de datos de pago delegado a la pasarela (la plataforma no almacena números de tarjeta).
- **Contenido ilegal o dañino en vivo:** capacidad del administrador de cortar una transmisión en curso.
- **Picos de audiencia:** eventos populares generan tráfico súbito; la escalabilidad debe ser elástica, no solo "continua".
