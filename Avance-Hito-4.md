# Concerns de Arquitectura del Proyecto

## Concern 1: Rendimiento (Performance) en Reportes

**Explicación del Concern:**
El cliente (docentes) necesita que la plataforma entregue retroalimentación en *tiempo real*. Si 100 estudiantes terminan un ensayo, el profesor debe poder generar reportes estadísticos (promedios, porcentajes de corrección, etc.) de forma instantánea, idealmente en menos de **10 segundos** (según HU-6).

**Impacto en la Arquitectura:**
Afecta el atributo de **Rendimiento (Performance)**, especialmente la **Latencia** (tiempo de respuesta) y la **Gestión de Carga** (mantener la respuesta bajo uso concurrente).
El diseño actual utiliza **Node.js (Backend)** y **PostgreSQL (Base de Datos)** para generar los reportes.

**Análisis y Riesgo:**
El feedback del *Hito 3* mostró que el diseño **NO abordaba este concern**.
La prueba **CP-14 (100 estudiantes)** falló, con un tiempo de carga de **23 segundos**.
El riesgo es que el sistema sea inaceptable en entornos reales de producción.

**Trade-off Identificado:**
Se priorizó la **velocidad de entrega** (desarrollo rápido de la HU-6) sobre la **optimización del rendimiento**, lo que generó deuda técnica y fallos detectados.

---

## Concern 2: Modificabilidad y Extensibilidad

**Explicación del Concern:**
La prueba PAES cambia temarios y formatos cada año. Por ello, la plataforma debe **adaptarse a cambios anuales** y permitir agregar **nuevos tipos de reportes** o funcionalidades no previstas en el diseño inicial.

**Impacto en la Arquitectura:**
Afecta el atributo de **Modificabilidad**, una preocupación común identificada por ATAM.
Se justifica así la decisión de **desacoplar el Frontend (React)** del **Backend (Node.js)**, lo que permite modificar vistas sin alterar la lógica de negocio.

**Análisis y Riesgo:**
El diseño actual aborda bien este concern.
El uso de una **API RESTful modular** en Node.js facilita la **extensibilidad** (agregar nuevos endpoints).
El principal riesgo se encuentra en el **esquema de base de datos (PostgreSQL)**: si es muy rígido, puede dificultar la incorporación de nuevos tipos de preguntas o métricas.

---

## Concern 3: Desplegabilidad (Deployability) y Mantenimiento

**Explicación del Concern:**
Al pasar de “prototipo” a “validación real”, el cliente requiere que las **correcciones y nuevas funciones** se desplieguen **rápida y seguramente**, sin interrumpir el trabajo de los estudiantes.

**Impacto en la Arquitectura:**
Afecta el atributo de **Desplegabilidad**, cuyo objetivo es **reducir la complejidad y los riesgos del despliegue** y de las pruebas.

**Análisis y Riesgo:**
La arquitectura **aborda este concern** mediante el uso de **Docker** y **docker-compose**, que permiten “conteneurizar” cada servicio (React, Node, Postgres) y asegurar consistencia entre entornos de desarrollo y producción.
Esta decisión además **reduce la complejidad del despliegue** y habilita la implementación futura de un pipeline de **CI/CD (Integración Continua / Despliegue Continuo)**.

---

# Iteración de Historias de Usuario (HUs)

Basado en la **evaluación de arquitectura** (punto 1) y el **feedback del Hito 3**, se realizaron las siguientes modificaciones al sistema.

---

## Evaluación del Hito 3

El feedback del Hito 3 fue concluyente:

1. **Fallo Crítico (Rendimiento):**
   La **HU-6 (Generar Reporte)** no cumplió con su criterio de aceptación (**CP-14**), registrando un tiempo de **23 segundos** en lugar de los **10 segundos requeridos**.

2. **Pruebas Débiles:**
   Se observó **falta de pruebas de carga y estrés**, además de **casos de prueba demasiado superficiales**.

---

## Modificaciones de Código y Artefactos

Se aplicaron los siguientes cambios para abordar los problemas identificados:

---

### 1. Modificación de Código (Backend HU-6)

* **Acción:**
  Se **refactorizó el endpoint de la API** (`/api/reportes/:idEnsayo`) en el backend desarrollado con **Node.js**.

* **Justificación (Rationale):**
  El fallo del CP-14 evidenció que la consulta de agregación en **PostgreSQL** era un cuello de botella que comprometía el **concern de Rendimiento**.
  La implementación previa resultaba ineficiente y no escalable.

* **Resultado:**
  Tras optimizar las consultas SQL (añadiendo índices a las tablas `respuestas` y `alternativas`), el tiempo de generación del reporte para 100 estudiantes se **redujo de 23 s a ~1.4 s**, cumpliendo exitosamente el criterio de aceptación.

---

### 2. Modificación de Artefactos (Pruebas HU-6)

* **Acción:**
  Se **actualizó el plan de pruebas** de la HU-6 e implementaron **nuevos scripts de prueba**.

* **Justificación (Rationale):**
  Se abordó el feedback que señalaba “casos de prueba muy superficiales” y “falta de test de carga”.

* **Resultado:**

  * Se añadieron **4 nuevos casos de prueba funcionales** que cubren escenarios de error (por ejemplo: “Generar reporte de ensayo sin estudiantes” o “Generar reporte de ensayo aún no finalizado”).
  * Se implementó un **script de prueba de carga** (usando `k6`) que simula 100 usuarios concurrentes generando reportes, validando formalmente la corrección del rendimiento optimizado en el backend.

---

**Conclusión:**
Las modificaciones permitieron eliminar el cuello de botella identificado, mejorar el rendimiento de la HU-6 y fortalecer la cobertura de pruebas, asegurando la estabilidad del sistema bajo carga.