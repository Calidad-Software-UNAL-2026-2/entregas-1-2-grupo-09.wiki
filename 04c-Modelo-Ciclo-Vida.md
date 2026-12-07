# Paso 4.4 — Modelo de Ciclo de Vida

## Modelo seleccionado: **incremental e iterativo, con una fase inicial secuencial**
El proyecto de 6 meses se organiza en una fase de inicio (requisitos y arquitectura) y tres incrementos, cada uno con su propio ciclo corto de diseño → implementación → integración → verificación, seguido de validación y transición al final.

## Orden y relación de los procesos (12207, ver 03a)
1. **Fase 0 (semanas 1–6) – secuencial:** Suministro → Planificación del proyecto → Gestión del modelo de ciclo de vida → Definición de requisitos → Definición de arquitectura (incluye prototipo WebRTC). La gestión de riesgos arranca aquí y sigue como proceso transversal.
2. **Incremento 1 (semanas 6–13):** Diseño → Implementación → Integración → Verificación del núcleo: cuentas, transmisiones, reproducción, chat.
3. **Incremento 2 (semanas 13–17):** monetización (suscripciones/pagos) y grabación/VOD, con el mismo ciclo.
4. **Incremento 3 (semanas 17–20):** analítica, administración, notificaciones y refuerzo de desempeño, con el mismo ciclo.
5. **Pruebas finales, validación y transición (semanas 20–24; semanas 25–26 de reserva de cronograma):** Validación (pruebas SUS y piloto) → Transición (despliegue, entrega y aceptación).
6. **Transversales, durante todo el proyecto:** Evaluación y control, Gestión de riesgos, Gestión de configuración, Aseguramiento de calidad y Medición acompañan todas las fases.

## Justificación
- **Riesgo técnico temprano:** WebRTC y la integración con pasarelas de pago son lo más incierto; el incremento 1 y el prototipo de la fase 0 los retan primero.
- **Valor temprano y retroalimentación:** un núcleo de transmisión funcional hacia la semana 13 permite probar usabilidad real antes del lanzamiento, clave para alcanzar SUS ≥ 80.
- **Requisitos parcialmente inciertos:** el enunciado es intencionalmente incompleto y se amplió con decisiones del equipo; la iteración permite ajustar.
- **Plazo fijo de 6 meses:** si hay retraso, se puede recortar el incremento 3 (menor prioridad) sin perder lo vendible (transmisión + suscripción).
- **Descartados:** cascada (riesgo alto con requisitos inciertos y sin retroalimentación temprana) y cascada con subproyectos en paralelo (con 5 desarrolladores no hay capacidad para construir módulos en ramas independientes sin conflictos de integración). La cadena de procesos clave es secuencial dentro de cada incremento y no tiene ramas técnicas en paralelo; por eso `docs/mapa-procesos.md` se genera con el workflow de flujo único (`mapa-procesos-flujo-unico.yml`). Los procesos estratégicos y de apoyo acompañan a esa cadena durante todo el proyecto y se caracterizan en [[03a-Mapa-Procesos-Caracterizacion]].

## Diagrama
![Modelo de ciclo de vida incremental](ciclo-vida.png)
