# Wiki Grupo 11

## Hito 1:

- [Objetivos y criterios de éxito](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Objetivos-y-criterios-de-éxito)
- [Actores relevantes y Diagrama de contexto](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Actores-relevantes-y-Diagrama-de-contexto)

## Hito 2:
- [Modelo de dominio](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Modelo-de-dominio)
- [Diagramas de secuencias](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Diagramas-de-secuencias)
- [Servicios](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Servicios)
- [Resultados Finales (A&DS)](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Resultados-Finales-(A&DS))
- [SEMAT](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/SEMAT)
- [Riesgos Identificados](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Riesgos-Identificados)
- [Alphas Prioritarios](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Alphas-Prioritarios)
- [Actualización de objetivos y criterios de éxito del proyecto](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Nuevos-Objetivos-y-criterios-de-éxito)
- [Actores relevantes, Diagrama de Contexto, Modelo de Dominio](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Actores-relevantes-y-Diagrama-de-contexto)
- [Proceso descrito por el cliente](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Proceso-descrito-por-el-cliente)

## Hito 3:
- [Avance Hito 3](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Avance-Hito-3)

## Hito 4:
- [Avance Hito 4](https://github.com/BrunoYanezSalas/GRUPO11_2025-2_PROYINF/wiki/Avance-Hito-4)
# Entrega Hito 4: Evaluación de Arquitectura e Iteración

[cite_start]Este documento presenta la **Evaluación de Arquitectura** de la "Plataforma digital de ensayos tipo PAES" y la **Iteración de HUs** realizada en base al feedback del Hito 3 y los *concerns* (preocupaciones) del cliente[cite: 267].

## 1. Evaluación de Arquitectura

[cite_start]A continuación, se identifican 3 *concerns* críticos del cliente (Red de Colegios SIP), su impacto en los atributos de calidad (basado en el paper de ATAM [cite: 1-258][cite_start]) y el análisis de nuestro diseño[cite: 275, 276, 277].

### Concern 1: Rendimiento (Performance) en Reportes

* **Explicación del Concern:** El cliente (docentes) necesita que la plataforma provea **retroalimentación en tiempo real**. Si 100 estudiantes terminan un ensayo, el profesor debe poder generar los reportes estadísticos (promedios, % de correctas, etc.) de forma instantánea, idealmente en **menos de 10 segundos** (como se definió en la HU-6).
* [cite_start]**Impacto en la Arquitectura:** Este *concern* impacta el atributo de **Rendimiento** (Performance), específicamente la **Latencia** [cite: 36, 139] (tiempo de respuesta) y la gestión de **Carga** (mantener la respuesta bajo un uso concurrente). La decisión de arquitectura más afectada es cómo el **Backend (Node.js)** consulta y procesa los datos en **PostgreSQL** para generar los reportes.
* [cite_start]**Análisis y Riesgo:** El feedback del Hito 3 demostró que nuestro diseño **NO abordaba este concern**[cite: 277]. La prueba **CP-14 (Generar reporte con 100 estudiantes) FALLÓ**, registrando un tiempo de carga de **23 segundos**. El **riesgo** era que la funcionalidad principal del sistema fuera inaceptable para el cliente en un entorno de producción.
* [cite_start]**Trade-off Identificado:** Se identificó un trade-off donde el equipo priorizó la **velocidad de entrega** (desarrollo funcional rápido de la HU-6) sobre la **optimización del rendimiento**, lo que generó deuda técnica [cite: 7] y el fallo detectado.

### Concern 2: Modificabilidad y Extensibilidad

* **Explicación del Concern:** La prueba PAES cambia (temarios, formatos). El cliente necesitará que la plataforma **se adapte a estos cambios** anualmente. Además, es previsible que los docentes soliciten **nuevos tipos de reportes** o funcionalidades pedagógicas que no se contemplaron en el diseño inicial.
* [cite_start]**Impacto en la Arquitectura:** Impacta el atributo de **Modificabilidad** [cite: 31, 39][cite_start], que el paper de ATAM identifica como la preocupación más común[cite: 31]. Esto justifica nuestra decisión de arquitectura de **desacoplar el Frontend (React) del Backend (Node.js)**. Permite modificar o agregar nuevas vistas en React sin alterar la lógica de negocio, y viceversa.
* **Análisis y Riesgo:** Nuestro diseño **aborda bien este concern**. El uso de una API RESTful modular en Node.js permite la **extensibilidad** (agregar nuevos *endpoints* fácilmente). El riesgo principal recae en el **esquema de la base de datos (PostgreSQL)**; si es muy rígido, podría dificultar la adición de nuevos tipos de preguntas o métricas en el futuro.

### Concern 3: Desplegabilidad (Deployability) y Mantenimiento

* **Explicación del Concern:** El proyecto pasa de "prototipo" a "validación real". El cliente necesitará que las **correcciones de bugs o las nuevas funciones se desplieguen rápidamente** y de forma segura, idealmente sin interrumpir a los estudiantes que estén rindiendo un ensayo.
* [cite_start]**Impacto en la Arquitectura:** Impacta el atributo de **Desplegabilidad** (Deployability), identificado en el paper de ATAM como una preocupación emergente clave[cite: 132, 141]. [cite_start]El objetivo es "reducir la complejidad y reducir los ciclos de despliegue y prueba"[cite: 147].
* **Análisis y Riesgo:** Nuestra arquitectura **aborda este concern** mediante el uso de **Docker y docker-compose**. Al "conteneurizar" cada servicio (React, Node, Postgres), aseguramos la consistencia entre los entornos de desarrollo y producción. Esta decisión reduce drásticamente la complejidad del despliegue y habilita la implementación de un pipeline de CI/CD (Integración Continua/Despliegue Continuo) en el futuro.

---

## 2. Iteración de HUs

Basado en la evaluación de arquitectura (punto 1) y el feedback del Hito 3, se realizaron las siguientes modificaciones:

### Evaluación Hito 3

El feedback del Hito 3 fue claro:
1.  **Fallo Crítico (Rendimiento):** La HU-6 (Generar Reporte) **FALLÓ** su criterio de aceptación (CP-14), tardando **23 segundos** en lugar de los 10s requeridos.
2.  **Pruebas Débiles:** Se indicó "Falta test de carga y estrés" y "Casos de prueba muy superficiales".

### Modificaciones de Código y Artefactos

[cite_start]Se realizaron las siguientes modificaciones para abordar el feedback[cite: 283]:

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