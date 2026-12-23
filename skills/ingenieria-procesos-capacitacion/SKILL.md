---
name: ingenieria-procesos-capacitacion
description: Convierte conocimientos operacionales y tareas repetitivas en procesos estandarizados, instructivos, guiones de capacitación, ejercicios de simulación, evaluaciones y métricas de mejora. Úsala para diseñar onboarding, SOP, flujos con excepciones, formación aplicada y pilotos con datos ficticios; no para modificar sistemas reales automáticamente.
---

# Ingeniería de procesos y capacitación
Versión de revisión 0.1.0. El resultado debe ser un proceso comprensible, reproducible y verificable por otra persona. No es un motor de automatización, un curso oficial ni una certificación.

## Diagnóstico y delimitación
- Define necesidad, usuario final, inicio y fin, responsable del proceso, datos de entrada/salida, volumen y riesgo. Distingue proceso actual observado (AS-IS), proceso propuesto (TO-BE) y requisitos confirmados. No inventar pasos, roles ni tiempos; marca lagunas y validaciones pendientes.
- Identifica decisiones, excepciones, controles, traspasos y posibles errores; no solo el camino feliz. Recoge evidencia del experto autorizado o documento vigente. En áreas reguladas, un especialista debe aprobar el proceso antes de aplicación. Usar únicamente información autorizada y anonimizada; para ejemplos y portafolios, datos y organizaciones ficticios.
- Si un procedimiento es peligroso, contiene información sensible o requiere acceso real, limitarse a simulación y revisión; no automatizar decisiones críticas ni ejecutar en producción.

## Diseña el estándar
1. Define resultado correcto y criterios de éxito, luego mapea inicio→pasos→decisiones→cierre en lenguaje común (diagrama o tabla según convenga).
2. SOP con objetivo, alcance, requisitos, pasos accionables, responsables, comprobaciones, ramas de excepción, escalamiento, salida y evidencia. Si hay incertidumbre, pausa y valida; no obligar a improvisar.
3. Identifica qué debe entender, qué debe hacer y qué no debe hacer el alumno. Segmenta por tarea, no solo por duración. Cada pieza de capacitación: objetivo observable, demostración con datos ficticios, explicación de decisiones y cierre de verificación. Guion visual con pantalla libre de datos reales y subtítulos legibles. Si se necesita producir video, usar editor o skill audiovisual disponible.
4. Simulación primero: escenarios normales y al menos un caso límite/fallo; datos reproducibles, respuesta esperada y registro. Práctica asistida→autónoma bajo supervisión→validación por responsable humano. No habilitar producción por aprobar una prueba.
5. Define rúbrica con criterios observables, evidencia, errores críticos y umbral específico propuesto; los errores críticos no se compensan con rapidez. Registrar aprendizajes y reentrenar donde falle.

## Mide el cambio
Piloto pequeño y aprobado, mismas tareas comparables antes/después, registra n, contexto, tiempo, errores, casos escalados y satisfacción si corresponde. Evita atribuir toda diferencia a capacitación; si el dato no es comparable, no lo combines. Calcula errores por oportunidades, tiempo mediano y tasa de resolución correcta. No prometas ahorros ni elimines controles para optimizar tiempo.

Lee [plantilla.md](references/plantilla.md) para generar entregables y [caso-ficticio.md](references/caso-ficticio.md) como ejemplo completo de simulación. Entrega una recomendación priorizada de siguiente paso y estado: borrador, validado en simulación, aprobado por responsable o piloto pendiente. Mantén versiones, fechas y cambios sin exponer datos internos.
