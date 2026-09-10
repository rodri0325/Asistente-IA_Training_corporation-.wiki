# Sprint 1 (MVP V1)

**Proyecto:** Asistente IA Comercial y Académico — TRAINING Corporation S.A.S.  
**Asignatura:** Proyecto Integrador 2  
**Repositorio:** https://github.com/rodri0325/Asistente-IA_Training_corporation-  
**Rama de trabajo:** `sprint-1-mvp`

---

### Nota de alcance del Sprint 1 (10/09/2026)

La visión completa del producto incluye canal WhatsApp, calificación de leads, transferencia a asesor humano y conexión a SharePoint como fuente de conocimiento.  

**El Sprint 1 actual** comprende únicamente:

- Historias de Usuario: **HU1, HU2, HU3, HU4 y HU10**
- Canal: **Widget Web**
- Puntos: **18**
- Estado: **En validación**

Consulta **Sprint-1-Planning-Detallado** para la planificación completa y los pendientes de revisión con el Product Owner.

---

## Caso de Negocio — Training Corporation S.A.S.

### Sección 1. Descripción del Negocio

#### 1.1 Descripción General del Negocio

Training Corporation S.A.S. es una organización colombiana con presencia en más de 20 departamentos (Antioquia, Atlántico, Santander, Cundinamarca, Valle del Cauca, entre otros) y cobertura internacional en Costa Rica y El Salvador. Está certificada bajo la norma ISO 9001.

Se especializa en servicios de **Formación, Consultoría y Evaluación Organizacional**. Su portafolio B2B está fuertemente orientado al sector industrial y energético (clientes como EPM, ISA, EBSA, CENS, Electrohuila, Emcali) y a entidades públicas o corporaciones ambientales (Gobernaciones, CORNARE, CORANTIOQUIA).

**Problema identificado**  
El equipo comercial y académico destina entre el 30 % y el 40 % de su jornada laboral respondiendo preguntas repetitivas (precios, fechas de inicio, requisitos de ingreso, contenidos y modalidades), tanto dentro como fuera del horario laboral. Esta saturación genera retrasos en la atención de prospectos con alta intención de compra y resta tiempo a la asesoría de mayor valor.

**Solución software propuesta (visión completa)**  
Un Asistente Virtual Conversacional Inteligente (Widget Web + WhatsApp) entrenado con el catálogo oficial de TRAINING Corporation. El sistema opera 24/7, responde preguntas frecuentes en lenguaje natural, califica el nivel de interés del visitante y escala a un asesor humano cuando es necesario, entregando el historial completo de la conversación.

**Alcance del Sprint 1**  
Se entrega únicamente el **Widget Web** con capacidad de consultar precios, fechas, requisitos y modalidades a partir de un catálogo estructurado (actualmente simulado).

#### 1.2 Propósito Empresarial, Misión y Visión

Training Corporation S.A.S. opera bajo el siguiente Propósito Empresarial:

> "Como empresa que fortalece el crecimiento de las organizaciones mediante la transferencia de conocimientos en servicios de evaluación, formación, consultoría y asesoría, Training Corporation S.A.S. proyecta para 2030 alcanzar su meta de ventas y consolidar su presencia nacional e internacional, a partir de la mejora de la calidad de vida de sus grupos de interés."

- **Valores corporativos:** Respeto, Responsabilidad, Unidad, Honestidad.
- **Principios:** Inclusividad, Relevancia, Capacidad de respuesta, Sostenibilidad.

**Coherencia con la solución**  
El asistente entrega respuestas inmediatas, transparentes y basadas exclusivamente en información verificada del catálogo, alineándose directamente con los principios de capacidad de respuesta, honestidad y responsabilidad.

---

### Sección 2. Análisis del Mercado

#### 2.1 Investigación de Mercado

El sector de servicios empresariales en Colombia muestra recuperación impulsada por la transformación digital. En el nicho B2B industrial/energético de TRAINING Corporation, la oferta se orienta al cumplimiento de estándares normativos (ISO 55001, HSEQ, Gestión Ambiental) y a la certificación de competencias.

- Más del 85 % de las interacciones comerciales en Colombia ocurren a través de WhatsApp Business, por lo que la continuidad entre widget web y WhatsApp es crítica a mediano plazo.
- En formación certificada, los errores en fechas o precios generan riesgos legales y de reputación. Por ello la arquitectura debe garantizar **cero alucinaciones**.

#### 2.2 Segmentación del Mercado y Clientes Objetivo

| Segmento                                    | Tipo de Cliente                                | Necesidad Principal                                                              | Canal Principal                     |
|---------------------------------------------|------------------------------------------------|----------------------------------------------------------------------------------|-------------------------------------|
| Grandes Empresas Industriales / Energéticas | B2B (EPM, ISA, CENS, Emcali)                   | Capacitación técnica en normas ISO 55001, HSEQ y Gestión Ambiental               | Asesores corporativos y Sitio Web   |
| Entidades Públicas y Gremiales              | B2G (Gobernaciones, Corporaciones Ambientales) | Formación y evaluación organizacional dentro de marcos regulatorios              | Licitaciones y WhatsApp Business    |
| Aspirantes / Profesionales Individuales     | B2C (Ingenieros, consultores)                  | Consultar precios, fechas de inicio, requisitos y modalidades de diplomados      | Chat Web y WhatsApp                 |
| Estudiantes Activos                         | Alumnos matriculados                           | Horarios, certificados, soporte de plataforma y cambios de cohorte               | Campus Virtual y Chatbot            |

**Perfil del Cliente Objetivo (User Persona)**  
**Ing. Carlos Mendoza** – Coordinador HSEQ / Aspirante a Diplomado  
- Edad: 34 años · Sector Energético · Canal preferido: WhatsApp Business  
- Comportamiento: Busca especializarse en ISO 55001 fuera de su horario laboral (noches y fines de semana).  
- Frustración: Enviar formularios de contacto web y esperar 24-48 horas por una respuesta.  
- Expectativa: Consultar precios, fechas y modalidades de inmediato desde su celular.