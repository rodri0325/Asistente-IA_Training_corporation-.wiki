# Pruebas Automáticas de Software

# Protocolo de pruebas de usabilidad — Asistente IA Comercial y Académico (TRAINING Corporation)

Protocolo para evaluar con usuarios reales el widget web del asistente, siguiendo el enfoque HDD de la clase: hipótesis → tareas → preguntas → criterios medibles. Es una prueba moderada, presencial, de unos 35 minutos por participante. Reemplazar \[CURSO\] por un curso del catálogo real de TRAINING.

## 1. Objetivo

Evaluar si los aspirantes pueden completar las tareas principales del asistente sin ayuda ni frustraciones, y verificar si los ajustes pedidos tras la prueba del prototipo (Sprint 0) resolvieron los problemas detectados.

## 2. Participantes

| Perfil | Cantidad | Criterio de inclusión |
| --- | --- | --- |
| Aspirante | 3–4 | Persona que consideraría estudiar un curso de formación; sin conocimiento previo del asistente |

Se recomienda que no sean los mismos 4 participantes de Sprint 0, para evitar el efecto de aprendizaje.

## 3. Tareas, hipótesis y preguntas

Cada tarea sigue la cadena de la clase: hipótesis → tarea → preguntas → criterios. Las tareas se leen como escenarios realistas y dicen qué lograr, sin indicar cómo hacerlo. Todos los participantes son aspirantes y hacen A1–A5 en el widget web. El asistente solo cuenta con el catálogo de cursos y su información (precio, fechas, modalidad, requisitos); WhatsApp queda fuera de esta ronda.

**Preguntas previas (a todos, antes de las tareas)**

1. ¿Sueles preguntar por cursos o inscripciones a través de un chat en un sitio web? ¿Cómo te ha ido?
2. Cuando buscas información sobre un curso, ¿qué es lo más importante para ti?

### A1 · Consultar el precio de un curso (aspirante)

- **Hipótesis:** Si el asistente ofrece una invitación visible a chatear con opciones rápidas y responde el precio desde el catálogo, entonces los aspirantes encontrarán el precio sin ayuda, lo que resultará en ≥ 85 % de éxito, ≤ 3 interacciones y una respuesta en ≤ 5 s. *Base: el Participante 1 de Sprint 0 tardó en notar la burbuja; requisitos de la Wiki (≤ 3 interacciones, ≤ 5 s).*
- **Tarea:** «Estás pensando en estudiar \[CURSO\] y quieres saber cuánto cuesta. Averígualo.»
- **Éxito si:** informa el precio correcto según el catálogo, sin ayuda.
- **Preguntas durante la tarea:** ¿Qué esperabas ver para empezar a preguntar? ¿Qué estás buscando ahora? ¿Qué te parece la respuesta que recibiste?
- **Preguntas posteriores:** ¿Cómo describirías la facilidad para conseguir el precio? ¿Hubo algo que te hizo dudar?
- **Criterios:** éxito sin ayuda ≥ 85 %; ≤ 3 interacciones; respuesta del bot ≤ 5 s; satisfacción (1–5) ≥ 4,0.

### A2 · Consultar fechas de inicio y modalidad (aspirante)

- **Hipótesis:** Si el asistente responde fecha de inicio y modalidad en la misma conversación (y lista las cohortes cuando hay varias), entonces los aspirantes no tendrán que preguntar lo mismo dos veces, lo que resultará en ≥ 85 % de éxito y ≤ 3 interacciones. *Base: el Participante 2 de Sprint 0 esperaba recibir más información (el horario) sin preguntarla aparte; criterio de aceptación de la Historia 2.*
- **Tarea:** «Quieres saber cuándo empieza ese curso y si lo puedes tomar desde tu casa.»
- **Éxito si:** informa la(s) fecha(s) de inicio y la(s) modalidad(es) correctas.
- **Preguntas durante la tarea:** ¿Qué información esperabas recibir? ¿Qué harías si no encontraras la fecha?
- **Preguntas posteriores:** ¿Te faltó algún dato para decidir? ¿Cuál?
- **Criterios:** éxito sin ayuda ≥ 85 %; ≤ 3 interacciones; mediana de tiempo ≤ 2 min; satisfacción ≥ 4,0.

### A3 · Consultar requisitos de ingreso (aspirante)

- **Hipótesis:** Si el asistente lista los requisitos oficiales y ofrece un asesor cuando dependen de una evaluación individual, entonces los aspirantes sabrán qué necesitan para aplicar sin contactar a nadie más, lo que resultará en ≥ 90 % de suficiencia. *Base: criterio de aceptación de la Historia 3; ejemplo de criterio de suficiencia (90 %) de la clase.*
- **Tarea:** «Antes de aplicar, necesitas saber qué requisitos te piden para entrar.»
- **Éxito si:** informa los requisitos correctos o reconoce que dependen de una evaluación individual.
- **Preguntas durante la tarea:** ¿Qué esperabas encontrar? ¿Qué harías si no estuvieras seguro de cumplir un requisito?
- **Preguntas posteriores:** Con tus palabras, ¿qué necesitas para entrar al curso? *(comprobación de suficiencia)*
- **Criterios:** ≥ 90 % identifica correctamente los requisitos; dato correcto 100 %; ≤ 3 interacciones; satisfacción ≥ 4,0.

### A4 · Comparar dos cursos (aspirante)

- **Hipótesis:** Si el asistente responde en una misma conversación el precio y la fecha de inicio de dos cursos, entonces los aspirantes podrán compararlos sin iniciar una consulta aparte por curso, lo que resultará en ≥ 85 % de éxito y ≤ 4 interacciones. *Base: supuesto de diseño, porque el catálogo tiene precio y fechas por curso (Historias 1 y 2); la Wiki fija ≤ 3 interacciones para una consulta simple y esta combina dos. No hay evidencia previa de Sprint 0.*
- **Tarea:** «Estás dudando entre \[CURSO 1\] y \[CURSO 2\]. Averigua cuál es más económico y cuál empieza primero.»
- **Éxito si:** informa correctamente el precio y la fecha de inicio de ambos cursos y señala cuál es más económico y cuál empieza primero.
- **Preguntas durante la tarea:** ¿Cómo piensas obtener la información de los dos cursos? ¿Qué estás pensando ahora?
- **Preguntas posteriores:** ¿Cómo describirías la facilidad para comparar los cursos? ¿Qué información adicional habrías querido para decidir?
- **Criterios:** éxito sin ayuda ≥ 85 %; dato correcto 100 %; ≤ 4 interacciones; satisfacción (1–5) ≥ 4,0.

### A5 · Preguntar algo que no está en el catálogo (aspirante)

- **Hipótesis:** Si el asistente reconoce que no tiene una información y lo dice con claridad en lugar de inventarla, entonces los aspirantes entenderán que deben buscarla por otro medio, lo que resultará en 0 respuestas inventadas y ≥ 90 % de suficiencia. *Base: el asistente solo cuenta con el catálogo de cursos; la Wiki define el fallback (respuesta por defecto cuando el bot no entiende) y pide que el bot indique cuándo un curso no existe (Historia 1).*
- **Tarea:** «Quieres saber \[DATO QUE NO ESTÁ EN EL CATÁLOGO, p. ej. si \[CURSO\] ofrece algún descuento\]. Averígualo.» Antes de la sesión, elegir un dato que se confirme que no está en la base de conocimiento.
- **Éxito si:** concluye correctamente que el asistente no tiene esa información y no toma como cierto ningún dato inventado.
- **Preguntas durante la tarea:** ¿Qué esperabas que respondiera? ¿Qué harías si el asistente no te puede ayudar con esto?
- **Preguntas posteriores:** Con tus palabras, ¿qué te dijo el asistente sobre eso? ¿Qué tan confiable te pareció esa respuesta y por qué?
- **Criterios:** 0 respuestas con datos inventados (cada caso se registra como defecto crítico); suficiencia ≥ 90 %; satisfacción registrada, sin meta, porque el asistente no puede resolver la consulta.

Se evitan preguntas con sesgo como «¿Te pareció fácil?»; se usa «¿Cómo describirías la facilidad de uso?».

## 4. Criterios de evaluación

Basados en ISO 9241-11 (eficacia, eficiencia, satisfacción) y el criterio de suficiencia visto en clase.

| Dimensión | Métrica | Cómo se mide | Meta |
| --- | --- | --- | --- |
| Eficacia | Tasa de éxito sin ayuda por tarea | Observador: sin ayuda / con una pista / no completó | ≥ 85 % |
| Eficacia | Exactitud del dato entregado | Comparación con el catálogo real | 100 %; toda discrepancia es un defecto |
| Eficiencia | Tiempo por tarea | Cronómetro | Mediana ≤ 2 min en A1–A3 |
| Eficiencia | Interacciones (mensajes del usuario) | Conteo en la grabación | ≤ 3 en A1–A3 |
| Eficiencia | Tiempo de respuesta del bot | Cronómetro | ≤ 5 s |
| Errores | Reformulaciones, fallbacks, clics erróneos | Conteo por tarea | ≤ 1 por tarea en promedio |
| Satisfacción | Calificación 1–5 tras cada tarea (1 = muy confuso, 5 = muy claro) | Pregunta inmediata | Promedio ≥ 4,0; toda nota ≤ 2 se analiza |
| Suficiencia | Entiende qué pasó y qué sigue | Pregunta de comprobación tras A3 y A5 | ≥ 90 % correcto |

Las metas son propuestas del equipo, tomadas de los requisitos de la Wiki y de los ejemplos de la clase; deben validarse con el PO. Una hipótesis queda validada si cumple todas sus metas, parcialmente validada si cumple al menos una, y no validada en los demás casos.

## 5. Procedimiento y registro

| Minutos | Actividad |
| --- | --- |
| 0–5 | Guion de introducción y consentimiento |
| 5–8 | Preguntas previas |
| 8–28 | Tareas, con calificación 1–5 tras cada una |
| 28–35 | Preguntas posteriores |

**Guion de introducción:** «Vas a probar un asistente virtual de TRAINING. Te pediré que cumplas algunas tareas como si fueras un usuario real. No hay respuestas correctas o incorrectas: lo que se evalúa es el asistente, no tú. Por favor piensa en voz alta.»

**Reglas del moderador:** no explica cómo hacer la tarea; da una sola pista tras \~3 min sin avance (la tarea queda «con pista»); usa preguntas abiertas y neutras. Los resultados se reportan con códigos (P1, P2…).

Hoja de registro, una fila por participante y tarea:

| Participante | Perfil | Dispositivo | Tarea | Resultado | Tiempo (s) | Interacciones | Errores | Dato correcto | Satisfacción (1–5) | Comentario |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P1 |  |  |  |  |  |  |  |  |  |  |

## Fuentes

- Universidad EAFIT, diapositivas Semana 11: Pruebas automatizadas y Pruebas de usabilidad, 2026-2 (estructura HDD, tareas, preguntas, criterios).
- Wiki del proyecto, páginas Sprint 0 y Sprint 1 Planning Detallado, editadas el 5 de agosto de 2026: https://github.com/rodri0325/Asistente-IA\_Training\_corporation-/wiki
- ISO 9241-11 y Noreña et al. (2024), tal como se citan en las diapositivas; no consulté los originales.


# Desarrollo MVP V2