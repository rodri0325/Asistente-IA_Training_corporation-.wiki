> **Nota de alcance del Sprint 1 (10/09/2026):** la propuesta Web + WhatsApp, operación 24/7, calificación de leads, transferencia automática e integración con CRM corresponde a la visión completa del producto y a entregas futuras. El Sprint 1 actual comprende **HU1, HU2, HU3, HU4 y HU10**, con canal web y **18 puntos**, en estado **En validación**. Consulte [[Sprint-1-Planning-Detallado]] para la planificación vigente y los pendientes de revisión con el PO.

#  Sprint 1 (MVP V1)
> **Proyecto:** Asistente IA Comercial y Académico — TRAINING Corporation S.A.S.  
> **Asignatura:** Proyecto Integrador 2  
> **Repositorio:** `https://github.com/rodri0325/Asistente-IA_Training_corporation-`  
> **Rama de Trabajo:** `sprint-1-mvp`# Caso de Negocio — Training Corporation S.A.S.
 
> **Proyecto Integrador 2 — Documento Maestro (Sprint 1)**
 
---
 
## Sección 1. Descripción del Negocio
 
### 1.1 Descripción General del Negocio
 
**Training Corporation S.A.S.** es una organización colombiana con presencia en más de 20 departamentos (incluyendo Antioquia, Atlántico, Santander, Cundinamarca, Valle del Cauca) y cobertura internacional en Costa Rica y El Salvador, certificada bajo la norma de calidad **ISO 9001**. La empresa se especializa en brindar servicios de **Formación, Consultoría y Evaluación Organizacional**. Su portafolio B2B está fuertemente enfocado en el sector industrial y energético (con clientes como EPM, ISA, EBSA, CENS, Electrohuila, Emcali) y entidades públicas o corporaciones ambientales (Gobernaciones, CORNARE, CORANTIOQUIA).
 
#### Problema Identificado
 
El equipo comercial y académico invierte entre un 30% y 40% de su jornada laboral respondiendo preguntas repetitivas (precios, fechas de inicio, requisitos de ingreso, contenidos y modalidades) dentro y fuera del horario laboral. Esta saturación genera retrasos en la atención de prospectos (*leads*) con alta intención real de compra y resta tiempo a la asesoría de mayor valor de programas especializados como el *Diplomado en Gestión de Activos (ISO 55001)* o capacitaciones en *HSEQ*.
 
#### Solución Software Propuesta
 
Un **Asistente Virtual Conversacional Inteligente (Web Widget y WhatsApp)** entrenado con el catálogo, precios, fechas y políticas de TRAINING Corporation. El sistema opera 24/7, responde preguntas frecuentes en lenguaje natural, cualifica el nivel de interés del visitante (calificación de *lead*) y escala automáticamente hacia un asesor humano entregando el historial completo de la conversación.
 
---
 
### 1.2 Misión y Visión (Propósito Empresarial)
 
En lugar de secciones separadas de misión y visión tradicionales, Training Corporation S.A.S. opera bajo un **Propósito Empresarial** formal publicado:
 
> *"Como empresa que fortalece el crecimiento de las organizaciones mediante la transferencia de conocimientos en servicios de evaluación, formación, consultoría y asesoría, Training Corporation S.A.S. proyecta para 2030 alcanzar su meta de ventas y consolidar su presencia nacional e internacional, a partir de la mejora de la calidad de vida de sus grupos de interés".*
 
- **Valores Corporativos:** Respeto, Responsabilidad, Unidad, Honestidad.
- **Principios:** Inclusividad, Relevancia, Capacidad de respuesta, Sostenibilidad.
- **Coherencia con la Solución:** La herramienta proporciona una respuesta inmediata y transparente (sin respuestas inventadas), cumpliendo de forma directa con los principios de capacidad de respuesta, honestidad y responsabilidad de la empresa.
---
 
## Sección 2. Análisis del Mercado
 
### 2.1 Investigación de Mercado
 
El sector de servicios empresariales en Colombia mostró señales de recuperación impulsadas por procesos de transformación digital. En el nicho B2B industrial/energético de TRAINING Corporation, la oferta no se orienta a formación masiva de consumo general, sino al cumplimiento de estándares normativos, HSEQ y certificación de competencias.
 
- **Omnicanalidad por WhatsApp:** Más del 85% de las interacciones comerciales en Colombia ocurren a través de WhatsApp Business, haciendo que la continuidad entre el widget web y WhatsApp sea crítica para la conversión.
- **Cero Alucinaciones en Formación Certificada:** Errores en fechas o precios generan problemas legales y de reputación, por lo que la arquitectura RAG y el aislamiento estricto de la base de conocimiento resultan indispensables.
---
 
### 2.2 Segmentación del Mercado y Clientes Objetivo
 
#### Criterios de Segmentación
 
| Segmento | Tipo de Cliente | Necesidad Principal | Canal Principal |
| :--- | :--- | :--- | :--- |
| **Grandes Empresas Industriales / Energéticas** | B2B (EPM, ISA, CENS, Emcali) | Capacitación técnica de personal en normas ISO 55001, HSEQ y Gestión Ambiental. | Asesores corporativos y Sitio Web. |
| **Entidades Públicas y Gremiales** | B2G (Gobernaciones, Corporaciones Ambientales) | Formación y evaluación organizacional dentro de marcos regulatorios. | Licitaciones y WhatsApp Business. |
| **Aspirantes / Profesionales Individuales** | B2C (Ingenieros, consultores) | Consultar precios, fechas de inicio, requisitos y modalidades de diplomados. | Chat Web y WhatsApp. |
| **Estudiantes Activos** | Alumnos matriculados | Horarios, certificados, soporte de plataforma y cambios de cohorte. | Campus Virtual y Chatbot. |
 
---
 
#### Perfil del Cliente Objetivo (User Persona)
 
> **PERFIL: Ing. Carlos Mendoza (Coordinador HSEQ / Aspirante a Diplomado)**
>
> **Edad:** 34 años · **Ocupación:** Sector Energético · **Canal preferido:** WhatsApp Business
>
> - **Comportamiento:** Busca especializarse en ISO 55001 fuera de su horario laboral (noches y fines de semana) mientras atiende proyectos en planta.
> - **Frustración:** Enviar formularios de contacto web y esperar 24-48 horas por una cotización.
> - **Expectativa:** Consultar precios, fechas de inicio y modalidades de inmediato desde su celular y ser conectado con un asesor si la información satisface su necesidad.
 
---
 
## Sección 3. Producto o Servicio
 
### 3.1 Descripción del Producto / Servicio
 
El **Asistente IA Comercial y Académico** es una solución software conversacional basada en arquitectura **RAG (Retrieval-Augmented Generation)**, diseñada para automatizar la atención inicial, la calificación de prospectos y el soporte estudiantil de TRAINING Corporation S.A.S.
 
El sistema se conecta a un catálogo estructurado que actúa como fuente única de verdad, garantizando que el modelo de lenguaje solo entregue información verificada.
 
#### Módulos y Funcionalidades del Sistema (Sprint 1 MVP vs. Backlog Futuro)
 
| # | Funcionalidad | Alcance | Descripción |
| :---: | :--- | :--- | :--- |
| 1 | **Consultas de Precios** | Sprint 1 (MVP) | Identifica el programa consultado y devuelve el costo exacto en COP sin inventar descuentos. |
| 2 | **Consultas de Fechas** | Sprint 1 (MVP) | Informa las fechas de inicio oficiales registradas para cada curso o diplomado. |
| 3 | **Consultas de Requisitos** | Sprint 1 (MVP) | Muestra los prerrequisitos académicos o de experiencia requeridos para la inscripción. |
| 4 | **Consultas de Modalidades** | Sprint 1 (MVP) | Detalla si el programa está disponible en modalidad Virtual, Presencial e Híbrida. |
| 5 | **Widget de Chat Web** | Sprint 1 (MVP) | Interfaz gráfica flotante e interactiva para los usuarios del sitio web institucional. |
| 6 | **Canal WhatsApp Business** | Backlog Futuro | Integración mediante API (Twilio / BSP) para atención directa desde el celular. |
| 7 | **Calificación de Leads** | Backlog Futuro | Identificación automática del nivel de interés de compra (Lead Scoring) antes de escalar. |
| 8 | **Escalamiento a Humano** | Backlog Futuro | Transferencia de la sesión hacia asesores comerciales enviando el historial completo del chat. |
| 9 | **Panel Administrativo** | Backlog Futuro | Módulo web para actualizar el catálogo de programas y políticas sin necesidad de programar. |
 
> **Aclaración sobre los Datos de Prueba (Sprint 1):**
> El catálogo utilizado en esta primera entrega consta de **14 programas simulados** (Excel Avanzado, Python, Power BI, SQL, IA Generativa, etc.). Este conjunto de datos permite validar el motor conversacional, el rendimiento del widget y las 25 pruebas automatizadas con Gemini simulado verificadas el 10/09/2026. En los siguientes Sprints se actualizará con la oferta formativa real B2B de la empresa (*Diplomado en Gestión de Activos ISO 55001*, *HSEQ*, *Gestión Ambiental*).
 
### 3.2 Propuesta de Valor
 
> "El único asistente conversacional del sector de formación corporativa en Colombia que integra WhatsApp + web con continuidad de contexto, califica leads en tiempo real y escala a asesores con historial completo, bajo la marca propia de TRAINING Corporation."
 
#### Beneficios Clave para TRAINING Corporation
 
- **Atención Ininterrumpida 24/7:** Cobertura inmediata fuera del horario laboral, capturando y cualificando prospectos que de otro modo buscarían alternativas en la competencia.
- **Cero Alucinaciones y Garantía de Información:** Respuestas estrictamente fundamentadas en el catálogo oficial de la empresa, protegiendo la reputación y los valores de *Responsabilidad* y *Honestidad* de TRAINING Corporation.
- **Reducción de Latencia (< 3 segundos):** Respuestas instantáneas sobre precios, requisitos y fechas en lenguaje natural.
- **Eficiencia Comercial Aumentada:** El equipo de ventas deja de perder tiempo respondiendo preguntas repetitivas de primer nivel y se enfoca exclusivamente en cerrar negociaciones B2B con *leads* calificados.
---
 
### Fuentes Consultadas
 
1. Training Corporation S.A.S. — Página Oficial: [https://www.trainingcorporation.com.co/](https://www.trainingcorporation.com.co/)
2. Training Corporation S.A.S. — Empresa: [https://www.trainingcorporation.com.co/empresa/](https://www.trainingcorporation.com.co/empresa/)
3. América Retail (2025) — *Servicios empresariales retoman impulso en 2025*: [https://americaretail-malls.com/paises/colombia/servicios-empresariales-retoman-impulso-en-2025/](https://americaretail-malls.com/paises/colombia/servicios-empresariales-retoman-impulso-en-2025/)