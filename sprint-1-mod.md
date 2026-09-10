#  Sprint 1 (MVP V1)
> **Proyecto:** Asistente IA Comercial y Académico — TRAINING Corporation S.A.S.  
> **Asignatura:** Proyecto Integrador 2  
> **Repositorio:** `https://github.com/rodri0325/Asistente-IA_Training_corporation-`  
> **Rama de Trabajo:** `sprint-1-mvp`  

---

##  1. Caso de Negocio (Secciones 1, 2 y 3)

### 1.1 Sección 1. Descripción del Negocio

#### Descripción General del Negocio
**Training Corporation S.A.S.** es una organización colombiana con presencia en más de 20 departamentos (incluyendo Antioquia, Atlántico, Santander, Cundinamarca, Valle del Cauca) y cobertura internacional en Costa Rica y El Salvador, certificada bajo la norma de calidad **ISO 9001**. La empresa se especializa en brindar servicios de **Formación, Consultoría y Evaluación Organizacional**. Su portafolio B2B está fuertemente enfocado en el sector industrial y energético (con clientes como EPM, ISA, EBSA, CENS, Electrohuila, Emcali) y entidades públicas o corporaciones ambientales (Gobernaciones, CORNARE, CORANTIOQUIA).

#### Problema Identificado
El equipo comercial y académico invierte entre un 30% y 40% de su jornada laboral respondiendo preguntas repetitivas (precios, fechas de inicio, requisitos de ingreso, contenidos y modalidades) dentro y fuera del horario laboral. Esta saturación genera retrasos en la atención de prospectos (*leads*) con alta intención real de compra y resta tiempo a la asesoría de mayor valor de programas especializados como el *Diplomado en Gestión de Activos (ISO 55001)* o capacitaciones en *HSEQ*.

#### Solución Software Propuesta
Un **Asistente Virtual Conversacional Inteligente (Web Widget y WhatsApp)** entrenado con el catálogo, precios, fechas y políticas de TRAINING Corporation. El sistema opera 24/7, responde preguntas frecuentes en lenguaje natural, cualifica el nivel de interés del visitante (calificación de *lead*) y escala automáticamente hacia un asesor humano entregando el historial completo de la conversación.

---

#### Misión y Visión (Propósito Empresarial)
En lugar de secciones separadas de misión y visión tradicionales, Training Corporation S.A.S. opera bajo un **Propósito Empresarial** formal publicado:

> *"Como empresa que fortalece el crecimiento de las organizaciones mediante la transferencia de conocimientos en servicios de evaluación, formación, consultoría y asesoría, Training Corporation S.A.S. proyecta para 2030 alcanzar su meta de ventas y consolidar su presencia nacional e internacional, a partir de la mejora de la calidad de vida de sus grupos de interés"*.

* **Valores Corporativos:** Respeto, Responsabilidad, Unidad, Honestidad.
* **Principios:** Inclusividad, Relevancia, Capacidad de respuesta, Sostenibilidad[cite: 1].
* **Coherencia con la Solución:** La herramienta proporciona una respuesta inmediata y transparente (sin respuestas inventadas), cumpliendo de forma directa con los principios de capacidad de respuesta, honestidad y responsabilidad de la empresa[cite: 1].

---

### 1.2 Sección 2. Análisis del Mercado

#### Investigación de Mercado
El sector de servicios empresariales en Colombia mostró señales de recuperación impulsadas por procesos de transformación digital[cite: 1]. En el nicho B2B industrial/energético de TRAINING Corporation, la oferta no se orienta a formación masiva de consumo general, sino al cumplimiento de estándares normativos, HSEQ y certificación de competencias[cite: 1].

* **Omnicanalidad por WhatsApp:** Más del 85% de las interacciones comerciales en Colombia ocurren a través de WhatsApp Business, haciendo que la continuidad entre el widget web y WhatsApp sea crítica para la conversión[cite: 1].
* **Cero Alucinaciones en Formación Certificada:** Errores en fechas o precios generan problemas legales y de reputación, por lo que la arquitectura RAG y el aislamiento estricto de la base de conocimiento resultan indispensables[cite: 1].

---

#### Segmentación del Mercado y Clientes Objetivo

| Segmento | Tipo de Cliente | Necesidad Principal | Canal Principal |
| :--- | :--- | :--- | :--- |
| **Grandes Empresas Industriales / Energéticas** | B2B (EPM, ISA, CENS, Emcali)[cite: 1] | Capacitación técnica de personal en normas ISO 55001, HSEQ y Gestión Ambiental[cite: 1]. | Asesores corporativos y Sitio Web[cite: 1]. |
| **Entidades Públicas y Gremiales** | B2G (Gobernaciones, Corporaciones Ambientales)[cite: 1] | Formación y evaluación organizacional dentro de marcos regulatorios[cite: 1]. | Licitaciones y WhatsApp Business[cite: 1]. |
| **Aspirantes / Profesionales Individuales** | B2C (Ingenieros, consultores)[cite: 1] | Consultar precios, fechas de inicio, requisitos y modalidades de diplomados[cite: 1]. | Chat Web y WhatsApp[cite: 1]. |
| **Estudiantes Activos** | Alumnos matriculados[cite: 1] | Horarios, certificados, soporte de plataforma y cambios de cohorte[cite: 1]. | Campus Virtual y Chatbot[cite: 1]. |

---

#### Perfil del Cliente Objetivo (*User Persona*)

```text
+-------------------------------------------------------------------------------------------------+
|  PERFIL: Ing. Carlos Mendoza (Coordinador HSEQ / Aspirante a Diplomado)                         |
|  EDAD: 34 años | OCUPACIÓN: Sector Energético | CANAL PREFERIDO: WhatsApp Business              |
|                                                                                                 |
|  • Comportamiento: Busca especializarse en ISO 55001 fuera de su horario laboral (noches y      |
|    fines de semana) mientras atiende proyectos en planta.                                       |
|  • Frustración: Enviar formularios de contacto web y esperar 24-48 horas por una cotización.    |
|  • Expectativa: Consultar precios, fechas de inicio y modalidades de inmediato desde su celular |
|    y ser conectado con un asesor si la información satisface su necesidad.                      |
+-------------------------------------------------------------------------------------------------+

