# Identificación de Alphas (SEMAT) – Proyecto Plataforma PAES SIP

Este documento aplica el marco **SEMAT Essence Kernel** al proyecto universitario desarrollado en colaboración con la **red de colegios SIP de Chile**, con el fin de identificar el estado de los **Alphas** principales del proyecto.

---

## 1. Oportunidad

- **Descripción**: El proyecto nace de la necesidad de mejorar la preparación de estudiantes de enseñanza media en la PAES, proporcionando una herramienta digital que centralice ensayos, preguntas y seguimiento pedagógico.
  
- **Estado actual**:
  - La oportunidad está **claramente identificada y validada** por el contexto educativo y la colaboración con la red SIP.
  - Existe un **problema real y urgente**: la preparación efectiva de +22.000 estudiantes y +900 docentes.
  
- **Posible estado SEMAT**: Identificada → Clarificada → Viable.

---

## 2. Stakeholders

- **Principales involucrados**:
  - **Estudiantes**: usuarios finales que realizan los ensayos.
  - **Docentes**: responsables de crear preguntas, gestionar ensayos y analizar reportes.
  - **Institución SIP**: organización colaboradora que valida y apoya el uso de la plataforma.
  - **Equipo de desarrollo**: estudiantes universitarios responsables de implementar la solución.

- **Estado actual**:
  - Stakeholders están **identificados** y participando **indirectamente** (docentes y SIP).
  - Se observa **compromiso parcial** (ej. requisitos definidos, pruebas de integración en desarrollo).

- **Posible estado SEMAT**: Reconocidos → Representados.

---

## 3. Requisitos

- **Principales requisitos funcionales**:
  - Creación y edición de preguntas tipo PAES.
  - Generación de ensayos automáticos o personalizados.
  - Acceso de estudiantes con historial de desempeño.
  - Estadísticas y reportes para docentes.
  - Integración con APIs institucionales de SIP (autenticación y datos).

- **Requisitos no funcionales**:
  - Escalabilidad para +22.200 estudiantes y +913 docentes.
  - Accesibilidad y usabilidad (interfaz intuitiva y responsiva).
  - Seguridad en manejo de datos.

- **Estado actual**:
  - La mayoría de requisitos **fueron implementados parcialmente o completamente** (ej. creación de ensayos, cuentas, reportes).
  - Algunos criterios de éxito aún requieren **validación en producción** (ej. pruebas de escalabilidad, integración APIs).

- **Posible estado SEMAT**: Identificados → Establecidos → En parte Cumplidos.

---

## 4. Software System

- **Arquitectura técnica**:
  - Frontend: React.
  - Backend: Node.js + Express (Dockerizado).
  - Base de datos: PostgreSQL (Dockerizado).
  - Orquestación: docker-compose.

- **Funcionalidades ya implementadas**:
  - Creación de ensayos.
  - Creación de cuentas.
  - Manejo de banco de preguntas.
  - Seguimiento de progreso.
  - Realización de ensayos.

- **Estado actual**:
  - El sistema está **operativo** y probado en el entorno académico, aunque faltan validaciones en un entorno real de producción.

- **Posible estado SEMAT**: Arquitectura definida → Demostrado → Operativo (versión inicial).

---

## 5. Trabajo

- **Organización**:
  - Equipo de 3 integrantes.
  - Uso de nuevas herramientas durante el proyecto (aprendizaje en proceso).
  - Problemas reportados: inexperiencia, carga académica, desincronización de horarios.

- **Estado actual**:
  - El trabajo fue **planificado** y ejecutado parcialmente con éxito, aunque con dificultades de coordinación.

- **Posible estado SEMAT**: Iniciado → Coordinado.

---

## 6. Equipo

- **Integrantes**:
  - Bruno Alejandro Yáñez Salas
  - Matías Alejandro Ramos Echeverria
  - Ignacio Fernando Cubillos Leal

- **Estado actual**:
  - Equipo multidisciplinario en formación, con motivación pero con **brechas en experiencia técnica**.
  - Colaboración limitada por la carga académica y horarios.

- **Posible estado SEMAT**: Formado → Colaborando (con dificultades).

---

## 7. Modo de Trabajo

- **Metodología usada**:  
  El equipo no aplicó formalmente una metodología completa como Scrum o Cascada. Sin embargo, se adoptaron prácticas ágiles básicas, principalmente:  
  - **Comunicación y coordinación vía Discord** (mensajes y reuniones rápidas).  
  - **Control de versiones con GitHub** para seguimiento de cambios en el código.  
  - Uso de un **backlog informal de tareas** compartido en notas y mensajes, sin un tablero visual estructurado.  

- **Estado actual**:  
  - El flujo de trabajo presentó **desincronización** debido a la falta de un tablero de gestión y a la carga académica individual.  
  - La comunicación fue constante, pero se evidenciaron problemas en la **distribución clara de responsabilidades** y en la **trazabilidad de tareas**.  
  - No hubo revisiones semanales formales, aunque se realizaron ajustes ad hoc en reuniones espontáneas por Discord.  

- **Posible estado SEMAT**: **Iniciado → En uso parcial**.  
  El equipo alcanzó un estado inicial de trabajo colaborativo con ciertas prácticas ágiles, pero no consolidó un método formal de gestión.  

- **Acciones recomendadas para el próximo semestre**:  
  - Implementar un **tablero Kanban** en GitHub Projects o Trello, con columnas “Por hacer / En progreso / Hecho”.  
  - Establecer **sprints semanales** de una semana con reuniones de seguimiento cortas (10 minutos) vía Discord.  
  - Documentar en un backlog las **historias de usuario y requisitos priorizados**.  

---

## Resumen de Estados

| Alpha             | Estado actual aproximado                                     |
|-------------------|--------------------------------------------------------------|
| Oportunidad       | Clarificada – Viable                                         |
| Stakeholders      | Reconocidos – Representados                                  |
| Requisitos        | Establecidos – Parcialmente Cumplidos                        |
| Software System   | Demostrado – Operativo (versión inicial)                     |
| Trabajo           | Iniciado – Coordinado (limitado)                             |
| Equipo            | Formado – Colaborando (con dificultades)                     |
| Modo de Trabajo   | Iniciado – En uso parcial (prácticas ágiles informales)      |

---

Este mapeo inicial permite **evaluar el estado del proyecto bajo SEMAT** y sirve de base para identificar áreas de mejora:

- **Requisitos**: validar completamente criterios de éxito en entorno real.  
- **Trabajo y Equipo**: mejorar sincronización y distribución de tareas.  
- **Modo de trabajo**: documentar y aplicar una metodología clara.
