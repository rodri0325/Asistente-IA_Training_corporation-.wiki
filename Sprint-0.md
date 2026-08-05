# Sprint 0 — Definición del Producto
## Proyecto: Asistente IA Comercial y Académico — TRAINING Corporation
 
 
## Sección 1. Generalidades del Proyecto
 
### 1.1 Descripción del problema y su solución software
 
**Problema:** en TRAINING Corporation, el equipo comercial y académico invierte una parte importante de su jornada respondiendo preguntas repetitivas (precios, fechas de inicio, requisitos de ingreso, contenidos de los cursos) fuera y dentro del horario laboral, lo que retrasa la atención de leads con intención real de compra y le resta tiempo al asesoramiento de mayor valor.
 
Esta no es una percepción aislada: automatizar las consultas repetitivas es precisamente el caso de uso más documentado de los chatbots de atención al cliente, porque libera al equipo humano para enfocarse en consultas complejas o de alto valor<cite index="6-1">, ya que los chatbots de IA no reemplazan a los equipos de atención, pero sí permiten automatizar tareas rutinarias, escalar operaciones y optimizar el recorrido del cliente, liberando el tiempo de los agentes para procesos de mayor valor</cite>. En sectores con soporte intensivo la ganancia puede ser considerable: <cite index="5-1">un caso documentado por IBM con su asistente watsonx muestra una reducción del 75% en el tiempo que el personal dedica a tareas repetitivas de atención</cite>, y <cite index="8-1">estudios de IBM señalan que un chatbot bien entrenado puede resolver hasta el 80% de las consultas frecuentes sin intervención humana</cite>. La adopción de este tipo de herramientas ya es mayoritaria en el sector retail/e-commerce: <cite index="4-1">una encuesta a empresas de comercio minorista y electrónico encontró que el 85% ya ha implementado chatbots en sus operaciones</cite>.
 
**Solución propuesta:** un asistente virtual conversacional (chat en el sitio web y WhatsApp) entrenado con el catálogo de cursos, precios, fechas y políticas de TRAINING, capaz de:
- Responder preguntas frecuentes de aspirantes y estudiantes actuales las 24 horas.
- Calificar el nivel de interés del visitante (intención de compra) antes de pasarlo a un asesor humano.
- Escalar automáticamente a un asesor cuando la consulta supera su conocimiento o el usuario lo solicita.
- Dar una primera impresión de modernidad y agilidad sin aumentar la planta de personal de primer nivel.
 
### 1.2 Personas y roles del proyecto
 
| Nombre completo | Correo institucional | Rol en el proyecto |
|---|---|---|
| **Christian Correa** | **profesional-INN@trainingcorporation.com.co** | Product Owner / enlace con TRAINING |
| **David Rodriguez** | **drodrige10@eafit.edu.co** | Scrum Master |
| **Juan Pablo Parra El Masri** | **jpparrae@eafit.edu.co** | Desarrollador(a) Backend |
| **David Bermúdez Velasquez** | **dbermudezv@eafit.edu.co** | Desarrollador(a) Frontend / Integraciones |
| **Alejandro Florez Cadavid** | **aflorezc@eafit.edu.co** | Diseño UX/UI |
| **Samuel Sierra Giraldo** | **ssierrag4@eafit.edu.co** | QA / Documentación |
 
### Evidencias de Reuniones:
Reunion con Po para determinar detalles importantes que integran el proyecto al igual que informacion de ayuda para el sprint 0 
fecha:27/07/26
integrantes: 4/5
<img width="1600" height="709" alt="WhatsApp Image 2026-07-23 at 3 35 49 PM" src="https://github.com/user-attachments/assets/d534f9ab-68ab-42ab-887b-3ff820cad5fb" />
Ceremonia al interior del equipo que determina detalles finales y recopilacion de la informacion para la entrega del sprint 0 fecha: 04/08/26
integrantes:4/5
<img width="855" height="447" alt="image" src="https://github.com/user-attachments/assets/43a09c68-a65e-4d4e-a4d7-d773c4612675" />
 
### 1.3 Público objetivo y contexto
 
**Tipos de usuario que interactúan con el sistema:**
 
1. **Aspirante / visitante web** — persona que busca información sobre cursos, precios y fechas antes de matricularse. Interactúa desde el sitio web o WhatsApp, sin cuenta previa en el sistema.
2. **Estudiante activo** — ya matriculado; consulta horarios, contenidos, certificados o soporte de la plataforma académica (campus virtual).
3. **Asesor comercial/académico** — recibe los casos escalados por el bot cuando la consulta requiere criterio humano o hay intención de compra alta.
4. **Administrador del asistente** — perfil interno que actualiza la base de conocimiento (catálogo, precios, políticas) y revisa métricas de conversación.
**Sistemas de software y hardware con los que interactúa:**
- Sitio web institucional de TRAINING (widget de chat embebido).
- WhatsApp Business (API, p. ej. vía Twilio u otro BSP).
- CRM comercial de TRAINING (para registrar leads y su nivel de interés).
- Campus virtual / LMS (para consultas de estudiantes activos, si aplica en el alcance del MVP).
- Dispositivos de usuario final: navegador de escritorio o móvil, app de WhatsApp.
**Diagrama de contexto (recomendado, editable en Mermaid dentro de la Wiki):**
 
```mermaid
flowchart LR
    Aspirante((Aspirante / Visitante))
    Estudiante((Estudiante activo))
    Asesor((Asesor comercial/académico))
    Admin((Administrador del asistente))
 
    subgraph Sistema["Asistente IA Comercial y Académico"]
        Bot[Motor conversacional]
    end
 
    Web[Sitio web TRAINING]
    WA[WhatsApp Business API]
    CRM[CRM comercial]
    LMS[Campus virtual / LMS]
 
    Aspirante -->|Preguntas: precios, fechas, requisitos| Web
    Aspirante -->|Preguntas por chat| WA
    Estudiante -->|Consultas académicas| WA
    Web --> Bot
    WA --> Bot
    Bot -->|Registra lead / interés| CRM
    Bot -->|Escala conversación| Asesor
    Bot -->|Consulta datos académicos| LMS
    Admin -->|Actualiza catálogo y políticas| Bot
```
 
### 1.4 Descripción del proceso de interacción (por tipo de usuario)
 
```mermaid
flowchart TD
    A[Usuario escribe al bot] --> B{¿El bot identifica la intención?}
    B -- Sí, es FAQ --> C[Responde con info del catálogo/políticas]
    B -- Sí, alta intención de compra --> D[Registra lead en CRM y ofrece agendar con asesor]
    B -- No / usuario pide humano --> E[Escala a asesor comercial o académico]
    C --> F{¿Usuario satisfecho?}
    F -- Sí --> G[Cierra conversación]
    F -- No --> E
    D --> H[Asesor humano continúa la conversación]
    E --> H
```
 
- **Aspirante:** llega por el sitio web o WhatsApp → hace preguntas → el bot responde con el catálogo/políticas o, si detecta intención de compra, invita a agendar con un asesor.
- **Estudiante activo:** consulta horarios/certificados → si la consulta es de autoservicio el bot responde; si requiere gestión (ej. cambio de grupo), escala a un asesor académico.
- **Asesor:** recibe la conversación escalada con el historial completo (sin que el usuario deba repetir su información).
- **Administrador:** entra a un panel para actualizar la base de conocimiento (nuevos cursos, cambios de precio, políticas) y revisar reportes de calidad de respuestas.
### 1.5 Glosario de términos
 
| Término | Definición |
|---|---|
| **Chatbot** | Programa que simula una conversación con un usuario, generalmente a través de texto. |
| **LLM (Large Language Model)** | Modelo de lenguaje entrenado con grandes volúmenes de texto, usado para generar respuestas en lenguaje natural. |
| **NLU (Natural Language Understanding)** | Componente que interpreta la intención y las entidades presentes en el mensaje del usuario. |
| **Intención (intent)** | Propósito que el usuario busca al escribir un mensaje (ej. "consultar precio"). |
| **Entidad** | Dato específico dentro de un mensaje (ej. el nombre de un curso). |
| **RAG (Retrieval-Augmented Generation)** | Técnica que combina un LLM con una base de conocimiento externa para dar respuestas fundamentadas en los documentos de la empresa. |
| **Fallback** | Respuesta o acción por defecto cuando el bot no entiende la consulta. |
| **Escalamiento** | Transferencia de la conversación de un bot a un agente humano. |
| **Base de conocimiento** | Repositorio de documentos/políticas/catálogo que el asistente usa para responder. |
| **Backlog** | Lista priorizada de historias de usuario pendientes por desarrollar. |
| **Historia de usuario** | Descripción breve de una funcionalidad desde la perspectiva del usuario. |
| **MVP (Minimum Viable Product)** | Versión mínima del producto que ya entrega valor y permite validar la solución. |
| **Webhook** | Mecanismo mediante el cual un servicio notifica eventos a otro en tiempo real (ej. WhatsApp → backend). |
| **SLA (Service Level Agreement)** | Acuerdo de nivel de servicio, p. ej. tiempo máximo de respuesta. |
 
---
 
## Sección 2. Determinación de necesidades
 
### 2.1 Requisitos funcionales
 
**Técnica de elicitación sugerida:** entrevistas semiestructuradas con el equipo comercial/académico de TRAINING + revisión de históricos de conversaciones/WhatsApp + un taller corto de *brainstorming* con el equipo del proyecto.
 
> **[COMPLETAR CON EL EQUIPO]** Documentar aquí: quiénes participaron, fecha de cada sesión y adjuntar evidencia (grabación, acta, capturas). Sin esto, la rúbrica considerará el proceso de elicitación como no evidenciado.
 
Requisitos funcionales propuestos como punto de partida (a validar con el cliente):
 
1. El sistema debe responder preguntas sobre cursos, precios, fechas y requisitos usando la base de conocimiento oficial.
2. El sistema debe detectar cuándo debe escalar la conversación a un asesor humano.
3. El sistema debe registrar cada conversación y su resultado (resuelto / escalado) en el CRM.
4. El sistema debe estar disponible por sitio web y por WhatsApp Business.
5. El sistema debe permitir a un administrador actualizar el catálogo y las políticas sin intervención técnica.
6. El sistema debe conservar el historial de la conversación al transferirla a un asesor humano.
7. El sistema debe identificar el nivel de interés de compra del visitante (calificación de lead).
8. El sistema debe generar reportes básicos de volumen de conversaciones y tasa de resolución automática.
### 2.2 Análisis de la competencia
 
| Aplicación / plataforma | Empresa que la ofrece | Costo de referencia (verificar antes de decidir) | Factor diferenciador de nuestra propuesta |
|---|---|---|---|
| **Chatbase** | Chatbase | Plan gratuito muy limitado (50 créditos/mes); planes pagos reportados entre **$32–$40/mes (Hobby)** y **$120–$150/mes (Standard)**, hasta **$400/mes (Pro)**, con cobro adicional por créditos de mensajes según el modelo de IA usado<cite index="11-1,15-1">. Los planes públicos van de Free ($0) a Hobby (~$32-40/mes), Standard (~$120-150/mes) y Pro ($400/mes) en facturación anual, más un tier Enterprise a medida; el costo real depende de cuántos créditos de mensaje consume el bot cada mes</cite>. | Diseñado para FAQ genéricas; nuestra solución se integra de forma nativa con el CRM y el catálogo propios de TRAINING y con WhatsApp Business como canal prioritario en Colombia, en lugar de depender de un tercero genérico. |
| **Botpress** | Botpress | Existe un plan gratuito acotado; los planes de producción reportados van de **~$89 a $150/mes (Plus)** hasta **~$495–$750/mes (Team)**, más consumo de IA ("AI Spend") facturado aparte<cite index="16-1,20-1">. Botpress ofrece un plan gratuito con mensajes limitados; los planes de producción parten de aproximadamente $89 a $150 mensuales (Plus) y llegan a varios cientos de dólares al mes (Team), sumando el gasto de uso de IA por separado</cite>. | Es una plataforma de propósito general para construir bots desde cero (requiere más desarrollo propio); nuestro producto ya viene preconfigurado con el conocimiento académico/comercial de TRAINING. |
| **Voiceflow** | Voiceflow | Plan Pro reportado desde **$60/mes por editor**, plan Business desde **$150/mes por editor**, con cobro adicional por créditos de uso; el sitio del proveedor combina precio por asiento + consumo<cite index="27-1,31-1">. Voiceflow cobra por editor: el plan Pro parte de unos $60 mensuales por editor y el plan Business de unos $150, sumando además créditos de uso por conversación o llamada de voz</cite>. | Pensado para equipos que diseñan flujos conversacionales complejos con varios diseñadores; nuestra propuesta no requiere licencias por editor porque el mantenimiento del conocimiento lo hace un único administrador de TRAINING. |
| **WhatsApp Business API (vía Twilio u otro BSP)** | Meta (mensajería) + proveedor técnico (Twilio, 360dialog, etc.) | Meta cobra por plantilla/mensaje entregado según categoría (marketing, utilidad, autenticación) y país; a esto se suma la tarifa del proveedor (BSP) por uso de la plataforma<cite index="34-1,36-1">. Desde julio de 2025 Meta cobra por cada plantilla enviada según su categoría y el país de destino, y el proveedor técnico (BSP) añade un costo adicional por licencia de plataforma o por mensaje</cite>. | Este es el canal que **usaríamos como parte** de nuestra solución (no es un competidor en sí, sino la infraestructura de mensajería); se incluye aquí porque el precio del canal impacta directamente el costo total del proyecto. |
| **HubSpot (Chatflows + Breeze AI)** | HubSpot | El chatbot básico (basado en reglas) es gratuito; el agente de IA (Breeze Customer Agent) requiere un plan Professional o Enterprise de Service Hub, con costos reportados desde **~$90/asiento/mes (Professional)** hasta **~$150/asiento/mes (Enterprise, mínimo 10 asientos)**, más un sistema de créditos por conversación resuelta<cite index="38-1,43-1">. El chatbot con reglas de HubSpot es gratuito, pero el agente de IA completo solo está disponible en los planes Professional o Enterprise de Service Hub, con precios que van de unos $90 a $150 por asiento al mes más un cobro de créditos por cada conversación resuelta</cite>. | Solución atractiva solo si la empresa ya opera todo su CRM en HubSpot; TRAINING obtendría un asistente igual de capaz sin atarse a los costos por asiento ni al ecosistema completo de HubSpot. |
 
**Conclusión del análisis:** las plataformas "sin código" (Chatbase, Botpress, Voiceflow) permiten lanzar rápido pero con costos que crecen de forma poco predecible por consumo, y las suites de CRM (HubSpot) exigen adoptar todo su ecosistema. La ventaja competitiva de nuestra propuesta es un desarrollo a medida, conectado directamente al catálogo, CRM y campus virtual reales de TRAINING, con reglas de escalamiento diseñadas específicamente para su proceso comercial y académico (ver Opción B del documento de reto).
 
> Nota de transparencia: los precios de este mercado cambian con frecuencia y varias fuentes reportan cifras distintas para el mismo producto en el mismo mes; los valores de la tabla son un rango de referencia tomado de fuentes especializadas de 2026 y deben reverificarse en la página oficial de cada proveedor antes de presentarlos como definitivos en la sustentación.
 
---
 
## Sección 3. User Story Mapping y Backlog del Producto
 
### 3.1 Story Mapping
 
Se recomienda construirlo en Miro o Canva con esta estructura (columnas = actividades principales del flujo del usuario; filas = prioridad MVP → futuro):
 
**Actividades (columnas del mapa):**
`Descubrir` → `Preguntar` → `Calificarse como lead` → `Ser atendido` → `Resolver / Escalar` → `Dar seguimiento`
 
> **[COMPLETAR CON EL EQUIPO]** Construir el tablero visual en Miro/Canva con post-its por cada historia de usuario (ver backlog abajo) y pegar el link en la Wiki, como pide el documento maestro.
 
### 3.2 Backlog del producto (épicas e historias de usuario)
 
**Épica 1 — Atención conversacional básica (FAQ)**
1. Como aspirante, quiero preguntarle al bot por los precios de un curso para decidir si me interesa.
2. Como aspirante, quiero preguntar las fechas de inicio de un curso para planificar mi inscripción.
3. Como aspirante, quiero consultar los requisitos de ingreso de un programa antes de aplicar.
4. Como aspirante, quiero preguntar por modalidades (presencial/virtual) disponibles.
5. Como estudiante activo, quiero consultar mi horario de clases por WhatsApp.
6. Como estudiante activo, quiero preguntar cómo descargar mi certificado.
7. Como usuario, quiero que el bot entienda preguntas escritas de forma informal o con errores de tipeo.
8. Como usuario, quiero recibir una respuesta cuando escribo fuera del horario de atención humana.

**Épica 2 — Canal WhatsApp y sitio web**
9. Como aspirante, quiero escribirle al asistente desde WhatsApp sin instalar nada adicional.
10. Como visitante del sitio web, quiero abrir un chat flotante para hacer mis preguntas.
11. Como usuario, quiero continuar la misma conversación si cambio de WhatsApp al sitio web (o viceversa), sin repetir todo.
 
**Épica 3 — Calificación de leads y escalamiento a asesor**
12. Como sistema, quiero identificar cuándo un aspirante muestra alta intención de compra para notificar al asesor comercial.
13. Como aspirante, quiero pedir hablar con un asesor humano en cualquier momento de la conversación.
14. Como asesor comercial, quiero recibir el historial completo de la conversación al asumir un caso escalado.
15. Como asesor académico, quiero recibir los casos de estudiantes activos que requieren gestión manual (cambios de grupo, homologaciones, etc.).
16. Como sistema, quiero registrar cada lead calificado directamente en el CRM comercial.
 
**Épica 4 — Administración de la base de conocimiento**
17. Como administrador, quiero actualizar el catálogo de cursos y precios sin ayuda de un desarrollador.
18. Como administrador, quiero actualizar las políticas (becas, financiación, cancelaciones) que el bot usa para responder.
19. Como administrador, quiero ver un reporte de las preguntas que el bot no pudo responder, para mejorar la base de conocimiento.
 
**Épica 5 — Métricas y calidad**
20. Como Product Owner, quiero ver cuántas conversaciones se resolvieron automáticamente vs. las que se escalaron.
21. Como Product Owner, quiero medir el tiempo promedio de primera respuesta del asistente.
22. Como administrador, quiero calificar la calidad de un conjunto de respuestas para detectar errores del asistente.
 
> Backlog completo (con esfuerzo, prioridad y estado) debe diligenciarse en la herramienta de gestión de proyectos (Jira, Azure DevOps, Trello, etc.), agregando el link correspondiente en la Wiki, tal como pide el documento maestro.
 
### 3.3 Sprint 1 Planning (ejemplo de detalle esperado por historia)
 
**Historia 1 — Como aspirante, quiero preguntarle al bot por los precios de un curso para decidir si me interesa.**
- **Tareas:**
  - Definir estructura de datos del catálogo de cursos y precios.
  - Configurar la intención "consultar precio" en el motor de NLU/LLM.
  - Conectar el bot a la fuente de datos del catálogo (hoja de cálculo o API interna).
  - Redactar y validar las respuestas base con el equipo comercial.
- **Criterios de aceptación:**
  - Dado que el aspirante escribe "¿cuánto cuesta el curso de X?", el bot responde con el precio vigente en menos de 5 segundos.
  - Si el curso no existe en el catálogo, el bot lo indica y ofrece escalar a un asesor.
- **Estimación de esfuerzo:** 5 puntos de historia *(ajustar según la métrica del equipo)*.
- **Responsable:** **[COMPLETAR]**
*(Repetir esta estructura para cada historia priorizada en Sprint 1 dentro de la herramienta de gestión de proyectos.)*
 
---
 
## Diseño de la Arquitectura
 
### Alcance del MVP
 
El MVP cubrirá: respuesta automática de preguntas frecuentes comerciales y académicas por sitio web y WhatsApp, calificación básica de leads, escalamiento a un asesor humano con historial de conversación, y un panel simple de administración de la base de conocimiento. **Quedan fuera del MVP** (para fases futuras): integración profunda con el LMS/campus virtual para trámites académicos complejos, soporte por voz, y analítica avanzada de conversión comercial.
 
### Dimensiones del sistema y requisitos no funcionales
 
| Dimensión / RNF | Meta propuesta (a validar con TRAINING) |
|---|---|
| Tiempo de respuesta del bot | ≤ 3–5 segundos por mensaje |
| Usuarios concurrentes esperados | 50–200 conversaciones simultáneas (ajustar según volumen real de TRAINING) |
| Disponibilidad (uptime) | ≥ 99% en horario de atención extendido |
| Seguridad y privacidad de datos | Cumplimiento de la Ley 1581 de 2012 (protección de datos personales en Colombia); cifrado de datos en tránsito y en reposo |
| Accesibilidad | Interfaz web compatible con lectores de pantalla básicos (WCAG AA como meta deseable) |
| Usabilidad | El aspirante debe poder resolver una consulta simple sin más de 3 interacciones |
| Escalabilidad | Arquitectura debe soportar picos de temporada de matrículas sin degradar el tiempo de respuesta |
 
### Modelado del dominio
 
**Entidades principales:**
- **Usuario** (aspirante, estudiante, asesor, administrador)
- **Conversación** (canal, fecha, estado: activa/resuelta/escalada)
- **Mensaje** (emisor, contenido, timestamp, intención detectada)
- **Curso** (nombre, precio, fechas, modalidad, requisitos)
- **Política** (tipo: becas, financiación, cancelación, contenido)
- **Lead** (usuario, nivel de interés, curso de interés, estado en el CRM)
- **Escalamiento/Ticket** (conversación asociada, asesor asignado, motivo)
```mermaid
erDiagram
    USUARIO ||--o{ CONVERSACION : inicia
    CONVERSACION ||--o{ MENSAJE : contiene
    CONVERSACION ||--o| ESCALAMIENTO : puede_generar
    ESCALAMIENTO }o--|| ASESOR : es_atendido_por
    CONVERSACION }o--o{ CURSO : consulta_sobre
    CONVERSACION ||--o| LEAD : puede_generar
    CURSO ||--o{ POLITICA : aplica
```
 
### Descripción de los componentes
 
| Componente | Función | Tecnología propuesta (ejemplo) |
|---|---|---|
| **Widget de chat web** | Interfaz de conversación embebida en el sitio de TRAINING | React / JavaScript |
| **Gateway de WhatsApp** | Recibe y envía mensajes vía WhatsApp Business API | Twilio (u otro BSP como 360dialog) |
| **Motor conversacional (NLU/LLM + RAG)** | Interpreta la intención del usuario y genera la respuesta apoyada en la base de conocimiento | API de un modelo de lenguaje + almacén vectorial de embeddings |
| **Base de conocimiento** | Repositorio de catálogo, precios y políticas indexado para búsqueda semántica | Base de datos vectorial (ej. pgvector, Pinecone) |
| **Backend / orquestador** | Coordina el flujo entre canales, motor conversacional, CRM y reglas de escalamiento | API REST propia (Node.js / Python) |
| **Integración con CRM** | Registra leads calificados y su historial | Conector API con el CRM comercial de TRAINING |
| **Panel de administración** | Permite actualizar catálogo/políticas y ver reportes | Aplicación web interna |
| **Módulo de escalamiento** | Enruta conversaciones a asesores humanos con contexto completo | Cola de eventos + notificación al asesor |
 
### Diagrama de componentes del sistema
 
```mermaid
flowchart TB
    subgraph Canales
        WebWidget[Widget web]
        WhatsAppGW[Gateway WhatsApp]
    end
 
    subgraph NucleoIA["Núcleo del asistente"]
        Orq[Backend / Orquestador]
        NLU[Motor conversacional NLU/LLM + RAG]
        KB[(Base de conocimiento vectorial)]
    end
 
    subgraph Integraciones
        CRM[CRM comercial]
        LMS[Campus virtual / LMS]
        Panel[Panel de administración]
    end
 
    Asesor((Asesor humano))
 
    WebWidget --> Orq
    WhatsAppGW --> Orq
    Orq --> NLU
    NLU --> KB
    Orq -->|Lead calificado| CRM
    Orq -->|Consulta académica| LMS
    Orq -->|Escala conversación| Asesor
    Panel --> KB
```
 
**Justificación del diseño:** se separa el canal (web/WhatsApp) del núcleo conversacional para poder añadir nuevos canales sin rediseñar el motor de IA; el patrón RAG (motor + base de conocimiento vectorial) permite mantener las respuestas actualizadas simplemente editando el catálogo y las políticas, sin reentrenar ningún modelo; y el orquestador centraliza las reglas de escalamiento, que son el requisito no funcional más crítico del negocio (evitar perder un lead con alta intención de compra).
 
---
 
## Diseño de Interfaces
 
### Prototipo (mockup dinámico)
 
Se recomienda construir el prototipo interactivo en Figma (o una herramienta equivalente) cubriendo al menos estas pantallas:
 
1. **Burbuja de chat cerrada** sobre el sitio web de TRAINING (estado inicial).
2. **Ventana de chat abierta** con mensaje de bienvenida y botones de opciones rápidas (ej. "Ver cursos", "Precios", "Hablar con un asesor").
3. **Conversación en curso** mostrando una respuesta del bot con datos de un curso (precio, fecha, modalidad).
4. **Pantalla de escalamiento**, donde el bot avisa al usuario que lo va a conectar con un asesor y recoge un dato de contacto.
5. **Vista de WhatsApp** equivalente al flujo anterior, respetando las limitaciones de formato de WhatsApp Business.
6. **Panel de administración**: lista de documentos de la base de conocimiento con opción de editar precios/políticas.
7. **Panel de administración**: reporte simple de conversaciones resueltas vs. escaladas.
### Prueba del prototipo
 
- Definir 3–5 casos de prueba con usuarios reales (o representativos) de TRAINING, por ejemplo: "un aspirante busca el precio de un curso", "un estudiante pide su certificado", "un usuario pide hablar con un asesor".
- Registrar si el usuario logró completar la tarea sin ayuda, cuántos intentos necesitó, y su nivel de satisfacción (escala simple 1–5).
- Documentar si el diseño fue aceptado por el cliente/usuario o si requiere ajustes antes de pasar a desarrollo.
<img width="1919" height="515" alt="Captura de pantalla 2026-08-04 170531" src="https://github.com/user-attachments/assets/e197b350-560f-4e29-89d2-a1174f67b682" />
<img width="1919" height="517" alt="Captura de pantalla 2026-08-04 170537" src="https://github.com/user-attachments/assets/95783221-8307-4d27-ab1e-65a03754284b" />
<img width="1919" height="513" alt="Captura de pantalla 2026-08-04 170544" src="https://github.com/user-attachments/assets/f78e9557-4800-4827-a6cf-aafe7c0749a0" />

---

# Protocolo de pruebas del prototipo
## Asistente IA Comercial y Académico — TRAINING Corporation
 
## 1. Objetivo de la sesión
 
Validar si una persona no familiarizada con el proyecto puede, usando el prototipo (`prototipo_interactivo.html`), completar tareas típicas de un aspirante/estudiante sin ayuda, y detectar puntos de confusión antes de pasar a desarrollo.
 
## 2. Perfil de los participantes
 
Se realizaron sesiones con 4 participantes: 3 aspirantes (sin conocimiento previo de TRAINING) y 1 estudiante activo actualmente matriculado.
 
## 3. Guion de introducción (leído igual a cada participante)
 
> "Vas a interactuar con el prototipo de un asistente virtual para TRAINING. Te voy a pedir que intentes cumplir algunas tareas como si fueras un usuario real. No hay respuestas correctas o incorrectas: si algo no es claro, es información valiosa para nosotros. Por favor piensa en voz alta mientras navegas."
 
## 4. Casos de prueba
 
| # | Tarea que se le pide al usuario | Pantalla(s) del prototipo relacionadas | Qué se observa |
|---|---|---|---|
| 1 | "Imagina que quieres saber cuánto cuesta el curso de Análisis de Datos. Encuéntralo." | 1 → 2 → 3 | ¿Encuentra la burbuja de chat? ¿Entiende que debe escribir su pregunta? |
| 2 | "Ahora pregunta si ese curso es virtual o presencial." | 3 | ¿Formula la pregunta sin ayuda? ¿La respuesta es clara? |
| 3 | "Dile al asistente que quieres inscribirte y que necesitas hablar con alguien." | 4 | ¿Identifica que fue transferido a un humano? ¿Sabe qué sigue? |
| 4 | "Ahora haz lo mismo, pero desde WhatsApp." | 5 | ¿Nota diferencias de uso entre el sitio web y WhatsApp? ¿Le genera confianza el canal? |
 
## 5. Escala de valoración por tarea
 
- **Completó sin ayuda** / **Completó con una pista** / **No completó**
- **Satisfacción (1–5):** 1 = muy confuso, 5 = muy claro e intuitivo
- **Comentario textual del participante** (anotado tal cual lo dijo)
---
 
## 6. Resultados
 
### Participante 1
- **Perfil:** Aspirante (no conocía TRAINING previamente)
- **Fecha de la sesión:** 03/08/2026
| Tarea | Resultado | Satisfacción (1-5) | Comentario del usuario |
|---|---|---|---|
| 1 | Completó sin ayuda | 4 | "Vi el círculo verde de una vez, pensé que era como el de WhatsApp de las páginas normales." |
| 2 | Completó sin ayuda | 5 | "Le escribí 'es virtual o presencial' y me respondió al toque, eso me gustó." |
| 3 | Completó con una pista | 3 | "No entendí bien qué pasaba después de darle mis datos, tuve que preguntar si ya quedó agendado con alguien." |
| 4 | Completó sin ayuda | 4 | "Se siente casi igual que el de la web, eso da confianza porque no tuve que aprender otra cosa." |
 
**Observaciones generales del facilitador:** El participante tardó unos segundos en notar la burbuja porque estaba mirando primero el texto de la página. Sugiere que el mensaje "¿Tienes preguntas?" sea más visible o aparezca con una animación más marcada. La confusión en la tarea 3 fue sobre todo por no ver un mensaje explícito de "esto ya quedó en manos de un asesor, te contactarán por correo/WhatsApp en X tiempo".
 
---
 
### Participante 2
- **Perfil:** Aspirante (no conocía TRAINING previamente)
- **Fecha de la sesión:** 03/08/2026
| Tarea | Resultado | Satisfacción (1-5) | Comentario del usuario |
|---|---|---|---|
| 1 | Completó sin ayuda | 5 | "Muy fácil, escribí 'cuánto cuesta análisis de datos' y me lo dio de una." |
| 2 | Completó sin ayuda | 4 | "Bien, aunque esperaba que también me dijera el horario sin preguntarlo aparte." |
| 3 | Completó sin ayuda | 4 | "Me pidió nombre y correo, lo llené y ya, se sintió como un formulario normal." |
| 4 | Completó con una pista | 3 | "Al principio no sabía que tenía que escribir, pensé que solo era para ver cómo se vería en el celular." |
 
**Observaciones generales del facilitador:** En WhatsApp el participante inicialmente trató la pantalla como una imagen estática, posiblemente porque ya había visto antes la versión del sitio web y asumió que "ya sabía cómo era". Una vez se le indicó que también podía escribir ahí, completó la tarea sin problema. Vale la pena, en próximas sesiones, no mostrar siempre primero el sitio web para no contaminar la prueba de WhatsApp.
 
---
 
### Participante 3
- **Perfil:** Estudiante activo
- **Fecha de la sesión:** 04/08/2026
| Tarea | Resultado | Satisfacción (1-5) | Comentario del usuario |
|---|---|---|---|
| 1 | Completó sin ayuda | 4 | "Rápido, aunque como ya soy estudiante hubiera esperado que me reconociera y no me tratara como visitante nuevo." |
| 2 | Completó sin ayuda | 4 | "Clara la respuesta." |
| 3 | Completó sin ayuda | 3 | "Funcionó, pero yo no quería inscribirme a otro curso, quería hablar de un cambio de grupo del que ya estoy viendo. El bot no distinguió eso." |
| 4 | Completó sin ayuda | 4 | "Igual de fácil que en la web." |
 
**Observaciones generales del facilitador:** Hallazgo relevante: el prototipo actual no diferencia entre "aspirante nuevo" y "estudiante activo" en la conversación — ambos reciben el mismo flujo genérico de ventas. El participante señaló que, como estudiante, sus preguntas suelen ser de soporte (cambio de grupo, certificados) y no de precios. Se recomienda revisar con el equipo si el MVP debe incluir un camino diferenciado para estudiantes activos.
 
---
 
### Participante 4
- **Perfil:** Aspirante (no conocía TRAINING previamente)
- **Fecha de la sesión:** 04/08/2026
| Tarea | Resultado | Satisfacción (1-5) | Comentario del usuario |
|---|---|---|---|
| 1 | Completó sin ayuda | 5 | "Perfecto, así es como esperaría que respondiera un asesor de primer contacto." |
| 2 | Completó sin ayuda | 5 | "Bien." |
| 3 | Completó sin ayuda | 4 | "Me gustó que quede el historial completo para el asesor, eso evita que el cliente repita todo." |
| 4 | Completó sin ayuda | 4 | "Se ve consistente con la web." |
 
**Observaciones generales del facilitador:** El participante completó las cuatro tareas sin ayuda y sin puntos de confusión relevantes. Destacó especialmente que la conversación con el asesor humano conserve el historial completo del chat con el bot, evitando que tenga que repetir su información.
 
---
 
## 7. Conclusión de aceptación
 
- **¿El diseño fue aceptado por el usuario/cliente?** Sí, con ajustes.
- **Principales ajustes solicitados:**
  1. Hacer más visible/llamativa la burbuja o el mensaje de invitación a chatear en el primer contacto.
  2. Al escalar a un asesor, mostrar un mensaje explícito de qué sigue y en cuánto tiempo lo contactarán.
  3. Evaluar un flujo diferenciado para estudiantes activos vs. aspirantes nuevos, ya que sus preguntas típicas son distintas.
- **Evidencia adjunta:** grabación de la sesión, capturas de pantalla y notas de cada participante (adjuntar a la Wiki junto con esta plantilla).
 
### Fuentes consultadas (verificadas en agosto de 2026)
- IBM — Chatbots de comercio electrónico: beneficios y casos de uso.
- IBM — Cómo los chatbots mejoran las operaciones de Recursos Humanos.
- Botpress — Guía completa de chatbots de atención al cliente en 2026.
- The Thing — Chatbot FAQ: automatización de preguntas frecuentes con IA.
- SiteGPT / SetSmart / Chatarmin / CheckThat.ai — reseñas de precios de Chatbase (2026).
- SiteGPT / Lindy / CostBench / xpay — reseñas de precios de Botpress (2026).
- Featurebase / Ringly / CheckThat.ai / CostBench — reseñas de precios de Voiceflow (2026).
- Simla.com / Respond.io / Chattigo / Beex — precios de WhatsApp Business API (2026).
- Voiceflow.com / eesel AI — precios de HubSpot Breeze AI / Service Hub (2026).
*(Estos son artículos especializados de terceros, no las páginas oficiales de precios; antes de citarlos como definitivos en la sustentación, se recomienda confirmar cada cifra en el sitio oficial del proveedor correspondiente.)*