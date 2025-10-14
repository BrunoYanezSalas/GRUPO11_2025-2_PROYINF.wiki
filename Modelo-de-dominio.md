# Modelo de Dominio

<img width="1312" height="850" alt="image" src="https://github.com/user-attachments/assets/0256522b-6898-487a-9e63-ce47f65cc3f5" />

# Justificación del Modelo de Dominio

El siguiente modelo de dominio representa el flujo completo del proceso de **creación, realización y análisis de ensayos académicos** dentro del sistema de colegios SIP.  
Cada entidad y relación fue definida con el propósito de reflejar la estructura real de la gestión educativa, desde los colegios hasta los reportes generados por los docentes.

---

## Colegios SIP
**Atributos:** nombre, comuna  
**Justificación:**  
Representa la institución principal dentro del sistema educativo SIP.  
Agrupa los cursos que se imparten en un mismo establecimiento, permitiendo la escalabilidad del sistema a múltiples colegios.

**Relaciones:**  
- Un colegio **agrupa** uno o varios cursos (1..*).

---

## Curso
**Atributos:** nivel, letra  
**Justificación:**  
Permite organizar a los estudiantes por nivel educativo y sección dentro del colegio.  
Es la base para asociar docentes y estudiantes.

**Relaciones:**  
- Cada curso **pertenece** a un colegio (1).  
- Un curso **tiene** muchos estudiantes (0..*).  
- Un curso **tiene** uno o varios docentes (1..*).

---

## Docente
**Atributos:** nombre, especialidad, curso  
**Justificación:**  
Representa al profesor encargado de crear ensayos y analizar resultados.  
Su función es fundamental para la planificación y evaluación del aprendizaje.

**Relaciones:**  
- Crea **ensayos** (0..*).  
- Analiza **reportes** (1..*).  
- Está asociado a uno o varios cursos (1..*).

---

## Estudiante
**Atributos:** nombre, RUT, curso  
**Justificación:**  
Representa a los alumnos que participan en los ensayos.  
Permite vincular los resultados de los ensayos con su curso y desempeño individual.

**Relaciones:**  
- Pertenece a un curso (1).  
- **Realiza** sesiones de ensayo (0..*).

---

## Ensayo
**Atributos:** título, tiempo, asignatura, fecha  
**Justificación:**  
Es el instrumento de evaluación diseñado por el docente para medir conocimientos.  
Puede incluir diversas preguntas y asociarse a varias sesiones realizadas por distintos estudiantes.

**Relaciones:**  
- Un ensayo **posee** preguntas (1..*).  
- Una sesión de ensayo **corresponde** a un ensayo (1).

---

## Pregunta
**Atributos:** enunciado, alternativas, respuesta correcta  
**Justificación:**  
Define los ítems evaluativos dentro de un ensayo.  
Permite el almacenamiento, reutilización y modificación de preguntas en diferentes evaluaciones.

**Relaciones:**  
- Cada pregunta **pertenece** a un ensayo (1).

---

## Sesión de Ensayo
**Atributos:** horaInicio, horaFin, estado, puntajeObtenido  
**Justificación:**  
Representa la instancia en que un estudiante realiza un ensayo.  
Registra datos de tiempo, estado y resultados, vinculando estudiante y ensayo.

**Relaciones:**  
- Es **realizada** por un estudiante (1).  
- Está **asociada** a un ensayo (1).  
- Genera un **reporte** (1).

---

## Reporte
**Atributos:** fecha, puntajeTotal, detalles  
**Justificación:**  
Contiene los resultados consolidados de una o varias sesiones de ensayo.  
Permite el seguimiento y análisis del rendimiento de los estudiantes.

**Relaciones:**  
- Es **creado** y **analizado** por un docente (1..*).  
- Está **asociado** a una sesión de ensayo (1).

---

## Flujo General del Sistema

1. El **docente crea un ensayo** con sus preguntas.  
2. El **estudiante realiza una sesión de ensayo** respondiendo el examen.  
3. Esa sesión **genera un reporte**, que el **docente analiza**.  
4. Todo el proceso ocurre dentro de un **curso**, el cual pertenece a un **colegio SIP**.

---

Este modelo de dominio permite representar de forma clara la relación entre los distintos actores del proceso educativo, asegurando coherencia entre los datos, las acciones y los resultados obtenidos.
