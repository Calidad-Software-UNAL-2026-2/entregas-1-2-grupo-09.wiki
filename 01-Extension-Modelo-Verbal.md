# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

## Funcionalidad adicional propuesta por el equipo: grabación automática y repetición bajo demanda

Se propone que la plataforma grabe automáticamente cada transmisión cuyo anfitrión haya activado la opción de grabación al configurar el evento, y que al finalizar el evento la grabación quede disponible como repetición bajo demanda. La repetición conservará la misma configuración de privacidad del evento original, de modo que un evento exclusivo para suscriptores solo podrá ser visto nuevamente por ellos. Por defecto, la repetición se publica automáticamente en el canal del creador, quien podrá ocultarla, volver a publicarla o eliminarla en cualquier momento. Los espectadores autorizados podrán reproducirla cuando lo deseen, con controles para pausar, adelantar y retroceder, junto con el registro de las preguntas y encuestas realizadas durante el evento. Los administradores podrán supervisar y retirar grabaciones, del mismo modo que supervisan el contenido transmitido en vivo.

## Requisito de calidad asociado

En términos de eficiencia y confiabilidad, la repetición de una transmisión de hasta dos horas deberá estar disponible para los espectadores en un tiempo no superior a 15 minutos después de finalizado el evento. Asimismo, al menos el 99% de las transmisiones con una duración superior a un minuto deberán quedar grabadas de forma completa, sin interrupciones mayores a 5 segundos.

## Justificación de la decisión

El modelo verbal describe la plataforma únicamente durante el desarrollo del evento en vivo, sin establecer que ocurre con el contenido una vez finaliza la transmisión. El modelo de negocio "LiveStream" se sustenta en la monetización mediante suscripciones. Por eso el equipo se encuentra un vacío relevante: un suscriptor que no logra conectarse a tiempo a un concierto, una clase magistral o una conferencia pierde el contenido por el cual esta pagando, lo que constituye un motivo directo para cancelar su suscripción.
