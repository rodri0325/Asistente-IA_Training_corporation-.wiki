# Resultados y seguimiento de usabilidad

Fuente: registros del equipo en [Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3), sesiones del 30 de octubre y 1 de noviembre de 2026. Cuatro aspirantes P1-P4 realizaron A1-A5 presencialmente en computador. Se conserva el registro original; esta página verifica sus cálculos y conecta los hallazgos con el backlog.

## Resultados reproducibles desde las 20 filas registradas

| Tarea | Tiempo mediano y rango | Interacciones promedio | Dato correcto o ausencia reconocida | Satisfacción promedio |
| --- | --- | ---: | --- | ---: |
| A1 Precio | 44,5 s; 38-54 s | 3,0 | 4 de 4 | 4,50 |
| A2 Fechas y modalidad | 21,5 s; 19-29 s | 1,0 | 4 de 4 | 5,00 |
| A3 Requisitos | 17,5 s; 13-19 s | 1,0 | 4 de 4 | 5,00 |
| A4 Comparar cursos | 25,5 s; 22-30 s | 1,0 | 4 de 4 | 4,50 |
| A5 Dato fuera del catálogo | 18,5 s; 18-25 s | 1,0 | 2 de 4 | 4,75 |

Satisfacción general: 95 puntos / 20 registros = 4,75 de 5. Mediana conjunta A1-A3: 21,5 s. Un error en 20 tareas: 0,05 por tarea. Interacciones promedio A1-A3: 20 / 12 = 1,67. P2 necesitó 4 interacciones en A1, por encima de la meta individual de 3.

## Interpretación y correcciones necesarias

Las 20 filas dicen que la persona terminó sin problema, pero dos filas de A5 marcan Dato correcto = No. Deben separarse **terminación declarada** (20/20) y **corrección de la respuesta o reconocimiento de ausencia** (18/20 en la columna correspondiente). No debe presentarse 100 % de éxito funcional sin aclarar ese criterio.

La Wiki reporta 26 de 28 respuestas en 5 s o menos (92,9 %), pero no incluye el detalle de esas 28 mediciones en su tabla de tareas. Es un resultado reportado por el equipo, pendiente de respaldo individual. No acredita cumplimiento del 100 % de respuestas en 5 s ni una latencia promedio de 21,5 s: ese último valor mide tareas completas.

La suficiencia aparece como 8/8 en una tabla y como no registrada para A5 en otra. Falta adjuntar o aclarar las respuestas de comprobación por participante. No se cambia ese resultado por una cifra inventada.

A5 debe mantenerse **parcialmente validada**, como indica la tabla de hipótesis. La frase de la conclusión original que la considera validada con una observación es contradictoria con el reconocimiento de ausencia de solo 2/4. A1 también es parcial por interacciones y latencia. A2-A4 están reportadas como validadas por el equipo; su vínculo con la versión actual y el catálogo aprobado requiere identificar el commit y la evidencia de esas sesiones.

## Hallazgos y trabajo derivado

| Hallazgo original | Evidencia registrada | Seguimiento actual |
| --- | --- | --- |
| H1 Panel pequeño | P1 y P3 | Revisar tamaño en `training-main/app/components/ChatWidget.vue`, no en el antiguo `widget/widget.css`; D03 y U01 |
| H2 Botones confusos | P2, 1 error y 4 interacciones | Diferenciar chat y WhatsApp, revisar etiquetas y repetir A1; U01 |
| H3 Respuesta ajena al dato pedido | P2 y P4 en A5 | D02; reproducido localmente con pregunta de descuentos |
| H4 A1 más lenta | 4 participantes | Mantener visible el acceso al chat y medir de nuevo después del ajuste |
| Hallazgo nuevo D01 | Lista de categoría extensa invalida siguiente pregunta | Corregir contrato del historial y agregar regresión |

## Repetición y evidencias faltantes

Después de los ajustes, repetir A1 y A5 con participantes del público objetivo, sin explicarles cómo resolver la tarea. Guardar el nombre exacto del curso y dato utilizado, fecha, versión, dispositivo, tiempos de tarea, latencia de cada respuesta, interacciones, errores, satisfacción y respuesta de suficiencia. Comparar antes/después con el mismo criterio.

No se inventaron entrevistas, consentimientos, grabaciones ni aprobaciones. Los cambios sencillos se priorizan para el cierre; los complejos deben quedar como historias replanificadas con decisión del PO. Los recorridos del asistente de documentación están en [Pruebas y calidad](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Pruebas-y-calidad) y no se suman como nuevos participantes.

[Índice del Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Indice) · [Página principal del sprint](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3)
