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

## 2. Iteración de HUs

Basado en la evaluación de arquitectura (punto 1) y el feedback del Hito 3, se realizaron las siguientes modificaciones:

### Evaluación Hito 3

El feedback del Hito 3 fue claro:
1.  **Fallo Crítico (Rendimiento):** La HU-6 (Generar Reporte) **FALLÓ** su criterio de aceptación (CP-14), tardando **23 segundos** en lugar de los 10s requeridos.
2.  **Pruebas Débiles:** Se indicó "Falta test de carga y estrés" y "Casos de prueba muy superficiales".

### Modificaciones de Código y Artefactos

[cite_start]Se realizaron las siguientes modificaciones para abordar el feedback:

**1. Modificación de Código (Backend HU-6):**
* **Acción:** Se **refactorizó el *endpoint* de la API (`/api/reportes/:idEnsayo`)** en el backend de Node.js.
* **Rationale (Justificación):** El fallo del CP-14 demostró que la consulta de agregación a la base de datos PostgreSQL era un cuello de botella que violaba el *concern* de **Rendimiento**. La implementación anterior era ineficiente y no escalaba.
* **Resultado:** Tras optimizar la consulta SQL (añadiendo los índices necesarios a las tablas de `respuestas` y `alternativas`), el tiempo de carga del reporte para 100 estudiantes **se redujo de 23 segundos a ~1.4 segundos**, cumpliendo exitosamente el criterio de aceptación.

**2. Modificación de Artefactos (Pruebas HU-6):**
* **Acción:** Se **actualizó el plan de pruebas** de la HU-6 y se implementaron nuevos scripts de prueba.
* **Rationale (Justificación):** Se actuó sobre el feedback "Casos de prueba muy superficiales" y "Falta test de carga".
* **Resultado:**
    * Se añadieron **4 nuevos casos de prueba** funcionales para cubrir "caminos de error" (ej. "Generar reporte de ensayo sin estudiantes", "Generar reporte de ensayo aún no finalizado").
    * Se implementó un **script de prueba de carga** (usando k6) que simula 100 usuarios concurrentes solicitando el reporte, validando formalmente la corrección de rendimiento implementada en el backend.

---