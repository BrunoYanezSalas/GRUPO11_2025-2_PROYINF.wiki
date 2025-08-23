# Alphas Prioritarios – Proyecto Plataforma PAES SIP

## 1. Modo de Trabajo (Way of Working)

- **Estado actual**: Iniciado → En uso parcial.  
  El equipo utiliza prácticas ágiles informales (Discord para coordinación, GitHub para control de versiones, backlog simple), pero no existe una metodología formal consolidada. Esto generó desincronización y problemas de coordinación en el semestre anterior.

- **Objetivo a alcanzar (siguiente estado SEMAT)**: **En uso → Mejorado**.  
  Que el equipo adopte un marco ligero pero estructurado que permita coordinarse mejor, distribuir tareas y dar seguimiento constante al avance.

- **Medidas concretas y operacionales**:  
  - Implementar un **tablero Kanban** en GitHub Projects con columnas: *Por hacer / En progreso / En revisión / Hecho*.  
  - Realizar **reuniones rápidas por Discord** dos veces por semana (10–15 minutos).  
  - Establecer **sprints semanales** con objetivos claros (ej. “terminar módulo de autenticación”).  
  - Documentar tareas en un **backlog compartido** con historias de usuario priorizadas.  
  - Hacer una **mini retrospectiva** al final de cada semana: qué funcionó, qué mejorar.  

---

## 2. Software System

- **Estado actual**: Arquitectura definida → Demostrado → Operativo (versión inicial).  
  El sistema funciona en entorno académico, pero no cuenta con despliegue en producción ni con un set sólido de pruebas automatizadas.

- **Objetivo a alcanzar (siguiente estado SEMAT)**: **Usable en producción**.  
  Que la plataforma pueda estar desplegada en un entorno estable en la nube y cuente con pruebas básicas que garanticen su correcto funcionamiento.

- **Medidas concretas y operacionales**:  
  - Desplegar el sistema en un **entorno cloud** (ej. Render, Railway, Heroku).  
  - Incorporar **pruebas unitarias y de integración** (Jest para backend, React Testing Library para frontend).  
  - Configurar un **pipeline CI/CD en GitHub Actions** que ejecute pruebas y actualice automáticamente el despliegue.  
  - Monitorear métricas de uso y rendimiento (ej. respuesta del backend, consumo de recursos de PostgreSQL).  

---

## ✅ Conclusión

El equipo prioriza los Alphas **Modo de Trabajo** y **Software System**, porque:  
- Un **modo de trabajo estructurado y ligero** permitirá coordinarse mejor, reducir retrasos y mantener el ritmo de avance.  
- Un **sistema desplegado y probado en producción** asegurará que el esfuerzo del grupo se traduzca en un producto útil y validado en condiciones reales.
