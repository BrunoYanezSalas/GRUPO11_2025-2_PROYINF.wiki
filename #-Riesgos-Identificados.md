# Riesgos Identificados – Proyecto Plataforma PAES SIP

Este documento presenta los **riesgos identificados** en el proyecto, su impacto, probabilidad de ocurrencia y medidas de mitigación.  
El análisis sigue la recomendación de ordenar los riesgos según su **exposición** (Impacto × Probabilidad).  

---

## Riesgos Identificados

### 1. Requisitos incompletos o poco validados
- **Descripción**: Los requisitos funcionales y no funcionales no están completamente formalizados ni validados con los stakeholders (docentes y SIP).  
- **Objetivo afectado**: Correctitud del producto (que la plataforma cumpla lo esperado).  
- **Impacto**: Alto  
- **Probabilidad**: Alta  
- **Medidas de mitigación**:  
  - Talleres de levantamiento y validación de requisitos con tutor y representantes de SIP.  
  - Uso de historias de usuario con criterios de aceptación claros.  
- **Estado del riesgo**: Activo y no mitigado  

---

### 2. Desincronización y falta de coordinación en el equipo
- **Descripción**: El equipo de 3 integrantes presenta dificultades para coordinarse debido a carga académica y horarios distintos.  
- **Objetivo afectado**: Cumplimiento de plazos y calidad de entregas.  
- **Impacto**: Medio-Alto  
- **Probabilidad**: Alta  
- **Medidas de mitigación**:  
  - Establecer reuniones breves de seguimiento por Discord (10 minutos, 2 veces por semana).  
  - Implementar tablero Kanban compartido (GitHub Projects o Trello).  
- **Estado del riesgo**: Activo y no mitigado  

---

### 3. Complejidad técnica en el despliegue en producción
- **Descripción**: El sistema utiliza React, Node.js, PostgreSQL y Docker. Aunque está operativo en entorno académico, no se ha probado en un entorno real de producción en la nube.  
- **Objetivo afectado**: Disponibilidad y escalabilidad del sistema.  
- **Impacto**: Alto  
- **Probabilidad**: Media  
- **Medidas de mitigación**:  
  - Configurar un entorno de pruebas en la nube (ej. Render, Railway, Heroku).  
  - Documentar el proceso de despliegue.  
  - Implementar pruebas de rendimiento.  
- **Estado del riesgo**: Activo y no mitigado  

---

### 4. Brechas en experiencia técnica del equipo
- **Descripción**: El equipo aún está en proceso de aprendizaje de tecnologías como Docker, React y CI/CD.  
- **Objetivo afectado**: Velocidad de desarrollo y calidad técnica.  
- **Impacto**: Medio  
- **Probabilidad**: Media  
- **Medidas de mitigación**:  
  - Dividir tareas según fortalezas individuales.  
  - Realizar capacitaciones cortas (tutoriales, pair programming).  
  - Apoyo del tutor en revisiones técnicas.  
- **Estado del riesgo**: Activo y mitigado parcialmente  

---

### 5. Escasa validación pedagógica con usuarios finales
- **Descripción**: La plataforma fue probada en un entorno académico, pero no con estudiantes y docentes reales de la red SIP.  
- **Objetivo afectado**: Aceptación del producto y utilidad real.  
- **Impacto**: Medio  
- **Probabilidad**: Baja  
- **Medidas de mitigación**:  
  - Realizar pruebas piloto con un curso de la red SIP.  
  - Incorporar feedback temprano en el rediseño.  
- **Estado del riesgo**: Activo y no mitigado  

---

## Tabla Resumen de Riesgos Ordenados por Exposición

| Riesgo                                     | Objetivo afectado             | Impacto | Probabilidad | Exposición | Mitigación principal                       | Estado                  |
|--------------------------------------------|-------------------------------|---------|--------------|------------|--------------------------------------------|-------------------------|
| Requisitos incompletos o poco validados    | Correctitud del producto      | Alto    | Alta         | **Muy Alto** | Talleres y validación con stakeholders      | Activo – No mitigado    |
| Desincronización del equipo                | Cumplimiento de plazos        | Medio   | Alta         | **Alto**   | Reuniones por Discord + tablero Kanban      | Activo – No mitigado    |
| Despliegue en producción complejo          | Disponibilidad y escalabilidad| Alto    | Media        | **Alto**   | Pruebas en la nube y documentación          | Activo – No mitigado    |
| Brechas en experiencia técnica             | Calidad técnica               | Medio   | Media        | **Medio**  | Capacitación interna y apoyo del tutor      | Activo – Parcialmente mitigado |
| Escasa validación pedagógica               | Aceptación del producto       | Medio   | Baja         | **Bajo**   | Prueba piloto con un curso de la red SIP    | Activo – No mitigado    |

---

✅ Con esto tienes una **página clara y académica de riesgos**, con análisis, mitigación y tabla ordenada por exposición.  

¿Quieres que también te arme un **diagrama de riesgos en Mermaid** (con colores según nivel de exposición) para que se vea más visual en el README?
