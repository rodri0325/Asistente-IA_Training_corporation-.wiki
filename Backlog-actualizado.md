# Backlog actualizado del producto

Corte: 4 de noviembre de 2026. Base de código `b93830c`. Fuente histórica: [Sprint 1 Planning](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-1-Planning-Detallado).

## Criterio de actualización

Se conservan los identificadores, estimaciones y criterios originales de HU1 a HU11. Las historias nuevas HU12 a HU17 hacen explícitas capacidades que aparecen en el producto actual; su estimación y compromiso formal de sprint deben ratificarse con el equipo. No se reconstruye una planificación retrospectiva como si hubiera sido acordada antes del desarrollo.

En validación significa implementación y evidencia parcial, pendiente de aceptación. Parcial significa que falta una parte del criterio. No implementada significa que no existe la capacidad en la versión revisada. Fuera del alcance indica una decisión documentada que debe ratificar el PO. Una prueba automatizada aprobada no cambia por sí sola una historia a Hecha.

## Historias originales

| ID | Historia | Puntos | Estado actual | Prioridad | Responsable por rol |
| --- | --- | ---: | --- | --- | --- |
| HU1 | Consultar precios | 5 | En validación | P1 | PO y Backend |
| HU2 | Consultar fechas de inicio | 3 | En validación | P1 | PO y QA |
| HU3 | Consultar requisitos | 3 | Parcial | P1 | PO y Backend |
| HU4 | Consultar modalidades | 2 | En validación | P1 | PO y QA |
| HU5 | Horario personal por WhatsApp | 8 | No implementada | P3 | PO |
| HU6 | Instrucciones para certificado personal | 2 | No implementada | P3 | PO |
| HU7 | Comprender preguntas informales | 5 | Parcial | P2 | QA y Backend |
| HU8 | Atención fuera de horario con cola humana | 3 | Parcial | P3 | PO y Backend |
| HU9 | Asistente automatizado por WhatsApp | 8 | Fuera del alcance final documentado | P3 | PO e Integraciones |
| HU10 | Chat flotante en el sitio | 5 | En validación | P1 | Frontend y QA |
| HU11 | Continuidad entre web y WhatsApp | 8 | No implementada | P3 | PO y Backend |

**Total histórico: 52 puntos.** Los 18 puntos seleccionados originalmente en Sprint 1 se conservan como referencia histórica. No se declara velocidad, puntos aceptados ni cierre del sprint sin registro del PO.

## Evidencia y condición de cierre por historia

### HU1 Consultar precios

**Evidencia actual:** Precio y moneda desde JSON; prueba local de Trabajo Seguro en Alturas.

**Para cerrar o replanificar:** Validar oferta vigente con PO, curso inexistente y criterio de respuesta en 5 s.

### HU2 Consultar fechas de inicio

**Evidencia actual:** Instrucciones filtran fechas según America/Bogota; proveedor simulado en pruebas.

**Para cerrar o replanificar:** Confirmar próximas cohortes con PO y ejecutar fechas reales, múltiples y ausentes.

### HU3 Consultar requisitos

**Evidencia actual:** Existe respuesta de dato ausente; 0 de 84 cursos tienen requisitos no vacíos.

**Para cerrar o replanificar:** Cargar requisitos oficiales o aprobar su ausencia; probar evaluación individual.

### HU4 Consultar modalidades

**Evidencia actual:** 41 de 84 cursos tienen modalidades; respuesta local identifica ausencia.

**Para cerrar o replanificar:** Completar o validar las modalidades y registrar aceptación de casos faltantes.

### HU5 Horario personal por WhatsApp

**Evidencia actual:** No hay identidad de estudiante ni conexión a un LMS.

**Para cerrar o replanificar:** Replanificar con alcance, permisos y fuente académica; propuesta de Sprint 4.

### HU6 Instrucciones para certificado personal

**Evidencia actual:** Los certificados de la web son institucionales; no hay procedimiento de estudiante.

**Para cerrar o replanificar:** Obtener y validar el procedimiento oficial antes de incorporarlo.

### HU7 Comprender preguntas informales

**Evidencia actual:** Normalización de acentos y uso de Gemini; sin matriz de variantes completa.

**Para cerrar o replanificar:** Definir al menos 10 variantes por intención y medir la meta original del 90 %.

### HU8 Atención fuera de horario con cola humana

**Evidencia actual:** El bot puede responder si el servidor está disponible; no hay horario ni cola humana.

**Para cerrar o replanificar:** No cerrar por disponibilidad del chat: falta aviso de horario y cola para el siguiente turno.

### HU9 Asistente automatizado por WhatsApp

**Evidencia actual:** Webhook implementado y probado con dobles; la Wiki excluye su integración por ahora.

**Para cerrar o replanificar:** Ratificar decisión del PO y conservar como trabajo opcional; enlace wa.me no cumple esta HU.

### HU10 Chat flotante en el sitio

**Evidencia actual:** Componente Vue integrado, envío local, cierre y reintento; capturas del manual.

**Para cerrar o replanificar:** Validar URL pública, Gemini real, accesibilidad y aceptación del PO.

### HU11 Continuidad entre web y WhatsApp

**Evidencia actual:** Hay contexto web en memoria de página; sin identidad o almacenamiento multicanal.

**Para cerrar o replanificar:** Replanificar sin confundir el historial web reciente con continuidad entre canales.

## Capacidades incorporadas en Sprint 3

Las siguientes historias están sin estimar. La prioridad es una propuesta para ordenar el cierre, no un compromiso de capacidad ya aprobado.

### HU12 Explorar cursos por categoría

Como aspirante quiero conocer cursos de una categoría para elegir uno.

**Estado:** En validación. **Prioridad:** P1. **Estimación:** pendiente del equipo.

**Aceptación:** Lista solo los cursos de la categoría; permite una consulta posterior sin error de contexto.

**Evidencia:** backend/asistente.js; defecto D01

### HU13 Preguntas de seguimiento en el chat web

Como visitante quiero preguntar otro dato del mismo curso sin repetir su nombre.

**Estado:** Parcial. **Prioridad:** P1. **Estimación:** pendiente del equipo.

**Aceptación:** Identifica el curso anterior; recorta el historial según límites del servidor y permite recuperación.

**Evidencia:** ChatWidget.vue; prueba precio y modalidad; defecto D01

### HU14 Continuar por un canal de atención humana

Como aspirante quiero contactar a TRAINING cuando falta un dato o deseo inscribirme.

**Estado:** En validación. **Prioridad:** P1. **Estimación:** pendiente del equipo.

**Aceptación:** El enlace abre el canal correcto, no afirma transferencia ni matrícula, y la persona controla el envío.

**Evidencia:** accion whatsapp y enlace observado; no se envió mensaje

### HU15 Explorar el portafolio corporativo

Como representante de una organización quiero buscar servicios por norma o tema.

**Estado:** En validación. **Prioridad:** P2. **Estimación:** pendiente del equipo.

**Aceptación:** La búsqueda filtra resultados y permite abrir el detalle; existe una salida cuando no hay coincidencias.

**Evidencia:** Búsqueda 55001 observada con 4 resultados

### HU16 Preparar una solicitud de cotización

Como cliente quiero seleccionar varios servicios y revisarlos antes de solicitar una cotización.

**Estado:** En validación. **Prioridad:** P2. **Estimación:** pendiente del equipo.

**Aceptación:** Agregar y quitar no duplica servicios, conserva la selección y la muestra en contacto sin cobrar.

**Evidencia:** useQuote y recorrido de un servicio al formulario

### HU17 Enviar una solicitud desde el formulario

Como visitante quiero enviar una solicitud y saber si fue entregada.

**Estado:** Parcial. **Prioridad:** P1. **Estimación:** pendiente del equipo.

**Aceptación:** Valida campos y consentimiento; receptor real recibe el mensaje; error no muestra éxito ni pierde datos.

**Evidencia:** Validación UI revisada; recepción externa pendiente de configuración y evidencia

## Defectos y tareas de cierre

| ID | Prioridad | Trabajo y criterio verificable de cierre | Estado | Rol propuesto |
| --- | --- | --- | --- | --- |
| D01 | P1 | Ajustar historial: tras Cursos de Gestión de Activos (respuesta de 1870 caracteres), otra pregunta debe responder y no devolver contexto inválido; cubrir mensajes y suma de caracteres | Reproducido | Frontend y Backend |
| D02 | P1 | Responder explícitamente al dato fuera del catálogo; una pregunta de descuentos debe reconocer ausencia y ofrecer contacto, sin sustituirla por una ficha de precio/modalidad | Reproducido; coincide con H3 de usabilidad | Backend y QA |
| D03 | P2 | Evitar que la cabecera del sitio tape el título y cierre del chat en 1265 × 712; revisar además móvil y teclado | Observado en captura | Frontend |
| D04 | P2 | Comparación de dos cursos: responder los dos o pedir aclaración, sin seleccionar silenciosamente uno; diseñar regresión | Riesgo identificado por código | Backend y QA |
| D05 | P2 | Fijar una versión de pnpm compatible y comprobar instalación limpia, scripts permitidos, tipos y build | Aviso de instalación registrado | Tech Lead |
| C01 | P1 | Validar fuente, moneda, IVA, vigencia y aprobaciones de los 84 cursos; documentar los datos ausentes | Pendiente PO | PO y Backend |
| C02 | P1 | Confirmar URL pública accesible, HTTPS y commit desplegado; repetir chat desde otra red | URL de Wiki sin respuesta en revisión | Infraestructura |
| C03 | P1 | Completar matriz de consultas con Gemini real y medir 5 s; conservar preguntas, respuestas y tiempos individuales | Pendiente | QA |
| C04 | P1 | Configurar receptor del formulario y comprobar entrega, error, reintento y destinatario | Pendiente de evidencia | Integraciones |
| C05 | P2 | Reconciliar datos del sitio y catálogo del asistente; ningún precio/fecha contradictorio | Pendiente | PO y Frontend |
| U01 | P2 | Repetir tareas A1 y A5 después de corregir H1-H3; registrar resultados por participante | Pendiente | UX y QA |
| U02 | P2 | Aclarar suficiencia, adjuntar las 28 latencias y corregir conclusión contradictoria de A5 | Conclusión corregida; suficiencia y latencias pendientes | QA |
| DOC01 | P2 | Publicar documentación técnica y manual con capturas y comprobar enlaces | Documentación y manual incorporados; entrega al cliente pendiente | Documentación |
| DOC02 | P2 | Actualizar backlog y registrar decisión del PO para cada historia no aceptada | Backlog actualizado; decisiones del PO pendientes | Scrum Master y PO |
| DOC03 | P2 | Completar viabilidad, riesgos residuales y alcance del presupuesto: sitio nuevo frente a supuesto de widget existente | Pendiente de aprobación | PO y Scrum Master |
| CER01 | P2 | Adjuntar actas o evidencias auténticas de planning, seguimiento, review y retrospectiva de Sprint 3 | Pendiente de enlaces | Scrum Master |
| SP01 | P3 | Decidir con el PO el destino de SharePoint; documentar fuente, permisos y sincronización si se retoma | No implementado; propuesta de replanificación | PO e Integraciones |

## Cierre de sprints

| Sprint | Entrega de desarrollo identificada | Tratamiento del cierre |
| --- | --- | --- |
| Sprint 1 | Chat y HU1-HU4/HU10, según su planificación histórica | Registrar aceptación o trasladar formalmente pendientes; no cerrar con la sola evidencia del código |
| Sprint 2 | Plugin WordPress y código de Meta, conservados en su rama | Registrar cambio de arquitectura y destino de pendientes; conservar pruebas como históricas |
| Sprint 3 | Sitio Nuxt, chat con contexto, catálogo ampliado y documentación de cierre | Abierto para aceptación: D01, D02, catálogo, despliegue y evidencia real son prioridades |

Para cerrar un sprint no es necesario borrar los pendientes: se documentan las historias aceptadas, las no aceptadas, la causa y el siguiente destino acordado. La fecha de cierre, aprobador y compromiso de Sprint 4 se registrarán al tomar esa decisión; este documento no la inventa.

## Definición de terminado para la entrega

- Criterios de la historia cumplidos con la versión y datos acordados.
- Pruebas relevantes ejecutadas y evidencias enlazadas, distinguiendo simulación y proveedor real.
- Defectos que impiden el objetivo corregidos o excepción aceptada expresamente por el PO.
- Manual y documentación alineados con el producto desplegado.
- Aprobación, responsable y fecha registrados en la Wiki.

La propuesta de evolución incluye HU5, HU6, HU8, HU11, SP01 y cualquier mejora compleja que el PO decida posponer. HU9 se conserva fuera del alcance final documentado, sin convertir su exclusión en aceptación funcional.

## Trazabilidad

Consultar [pruebas y calidad](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Pruebas-y-calidad), [usabilidad](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Usabilidad-y-hallazgos), [documentación técnica](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Documentacion-tecnica) e [informe de cierre](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Informe-de-cierre). Los roles históricos están en Sprint 0; la asignación individual y las estimaciones nuevas requieren ratificación del equipo.

[Índice del Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Indice) · [Página principal del sprint](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3)
