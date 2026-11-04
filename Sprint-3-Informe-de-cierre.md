# Informe de cierre técnico y pendientes de aceptación

Fecha de corte: 4 de noviembre de 2026. Producto evaluado: código `b93830c5bf8d919d23419e0eaefd8fe025ad9b13`. Este informe registra la entrega técnica y las condiciones pendientes; no constituye aprobación del PO ni cierre administrativo de las historias.

## Resumen ejecutivo

El Sprint 3 integra el sitio corporativo en Nuxt/Vue con el asistente de cursos, contexto reciente de conversación, reglas directas de catálogo y consulta a Gemini para los casos restantes. Incorpora búsqueda de servicios, selección para cotización y formulario de contacto con un receptor configurable. El catálogo del asistente contiene 84 cursos en 9 categorías.

Se produjo un manual visual y se actualizó la trazabilidad del backlog. El código conserva el webhook opcional de Meta, pero la Wiki excluye WhatsApp automatizado del alcance final. El enlace de contacto a WhatsApp sí aparece en la interfaz. SharePoint automático, LMS, certificados personales, cola de atención humana y continuidad multicanal no están implementados.

## Calidad y métricas

| Métrica | Resultado | Interpretación |
| --- | --- | --- |
| Pruebas Node actuales | 68/68 | Contratos y reglas con proveedores simulados |
| Análisis estático y tipos | ESLint y Nuxt typecheck aprobados | No certifica exactitud del modelo o despliegue |
| Usabilidad registrada por el equipo | 4 personas, 20 tareas, satisfacción 4,75/5 | A1 y A5 requieren seguimiento; conservar datos y límites |
| Reconocimiento de dato ausente en A5 | 2/4 | Hallazgo de alta prioridad |
| Catálogo con requisitos informados | 0/84 | HU3 requiere intervención del PO |
| Catálogo con alguna fecha | 30/84 | Revisar vigencia, no asumir cohortes abiertas |
| Catálogo con modalidades | 41/84 | Confirmar ausencias y consistencia |
| URL pública registrada | Sin respuesta en el intento actual | No se acredita disponibilidad de nube en este corte |

## Riesgos residuales y tratamiento

| Riesgo | Control existente | Residual y siguiente acción |
| --- | --- | --- |
| R1 Disponibilidad de VM | Guía de Nginx y systemd | URL debe confirmarse; comprobar recuperación y responsable de operación |
| R2 Cuotas o caída de IA | Reglas locales y errores controlados | Validar proveedor real, consumo y alternativa de contacto |
| R3 Canal automatizado de WhatsApp | Código y pruebas simuladas | Fuera del alcance final documentado; reactivar solo con decisión del PO |
| R4 Respuesta incorrecta o irrelevante | Catálogo e instrucciones | D02 sigue abierto; evitar declarar cero errores con modelo real |
| R5 Latencia | Feedback visual; límites 60 s servidor y 70 s cliente | No garantiza 5 s; medir y acordar aceptación |
| R6 Datos incompletos | Catálogo central del asistente | Validar 84 cursos y coherencia con páginas; C01 y C05 |
| R7 Credenciales y transporte | Secretos fuera del frontend | HTTPS y operación segura pendientes de comprobar en nube |
| R8 Orígenes y proxy | CORS explícito y mismo origen | Revisar configuración efectiva e IP de cuota detrás del proxy |
| R9 Conversación interrumpida | Historial limitado en API | D01 bloquea la siguiente consulta tras respuestas largas |
| R10 Solicitud sin entrega | El formulario devuelve error si no hay receptor | C04 pendiente; no prometer recepción comercial sin evidencia |

La tolerancia de cada riesgo residual debe aprobarla el PO con el responsable técnico. No se asignó una aceptación que no figura en las evidencias.

## Viabilidad y caso de negocio

La implementación demuestra viabilidad técnica local de los componentes principales. La viabilidad operativa depende de disponibilidad de nube, datos vigentes, proveedor y receptor de contacto. No se ha medido ahorro de horas, conversión comercial o retorno financiero.

La sección financiera ya existente en [Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3) es una estimación académica para integrar un widget en infraestructura existente, con 37-40 horas y exclusión de WhatsApp. El código revisado incluye un sitio Nuxt completo. El equipo debe decidir si ese sitio es un insumo existente o parte del costo del proyecto antes de ratificar el presupuesto. No se modificaron las cifras del equipo ni se presentaron las tarifas del proveedor allí citadas como nuevamente verificadas.

## Condiciones para cerrar la entrega

1. Corregir y volver a probar D01 y D02; revisar D03 y el hallazgo H2 de usabilidad.
2. Validar catálogo y criterios pendientes de HU1-HU4 y HU10 con el PO.
3. Verificar URL pública, commit desplegado, HTTPS y consultas reales; completar la recepción del formulario si se mantiene en alcance.
4. Adjuntar los datos faltantes de usabilidad y repetir las tareas afectadas por cambios.
5. Registrar las ceremonias y decisiones de aceptación o replanificación.
6. Entregar el manual al cliente y confirmar que corresponde a la versión que utilizará.

El [backlog](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Backlog-actualizado) contiene responsables por rol y condiciones de cierre. Los estados históricos no se sustituyen por Hecho únicamente porque el sprint terminó en el calendario.

[Índice del Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Indice) · [Página principal del sprint](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3)
