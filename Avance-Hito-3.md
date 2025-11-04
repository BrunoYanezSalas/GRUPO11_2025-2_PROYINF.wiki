## Informe de Trabajo - Hito 3

Este issue documenta el trabajo realizado para cumplir con los requisitos del Hito 3 del proyecto.

### 1. Nueva Historia de Usuario Implementada (HU6)

Se implementó la siguiente Historia de Usuario, priorizada por su alto valor para la labor docente en la plataforma.

-   **HU6:** "Como profesor, quiero ver las preguntas y respuestas de un estudiante en concreto para poder ayudar de forma enfocada a un estudiante de interés."
-   **Criterios de Aceptación:**
    -   El profesor puede acceder a una sección de "Seguimiento de estudiantes".
    -   Dentro de la sección, puede seleccionar a un alumno de una lista y ver los resultados detallados de su último ensayo rendido.

#### **Trabajo Técnico Realizado:**

-   **Backend:**
    -   Se creó el endpoint `GET /api/usuarios/estudiantes` para obtener la lista de todos los alumnos.
    -   Se creó el endpoint `GET /api/resultados/seguimiento/:usuarioId` que busca en la base de datos el último ensayo de un estudiante y devuelve las preguntas junto a sus respuestas.
-   **Frontend:**
    -   Se modificó el componente `SeguimientoEstudiante.jsx` para incluir la lógica de selección de estudiante y la visualización de los resultados en una tabla.
    -   Se actualizaron las funciones en `api.js` para conectar con los nuevos endpoints del backend.

-   **Tiempo Estimado:** 4horas.

---

### 2. Pruebas Unitarias

Se diseñaron e implementaron 4 casos de prueba para 2 endpoints de la API, utilizando Python y el framework `unittest`, como solicita la pauta.

-   **Endpoints Seleccionados:**
    1.  `POST /api/usuarios/register`
    2.  `GET /api/ensayos/:id`

-   **Ubicación del Código:** El script `test_api.py` se encuentra en la carpeta `/tests` del repositorio.

#### **Resultados de la Ejecución:**

La ejecución de las pruebas arrojó **1 FALLO y 1 ERROR**, demostrando que los casos de prueba fueron exitosos en detectar defectos en el sistema, cumpliendo un objetivo clave de la evaluación.

-   **Pruebas de Registro de Usuario:** Ambas pruebas (registro exitoso y con email duplicado) **pasaron correctamente**.
-   **Pruebas de Obtención de Ensayos:**
    -   **FALLO (FAIL):** La prueba que busca un ensayo con un ID existente (`test_3_obtener_ensayo_existente`) falló porque la base de datos se inicia vacía y no contiene datos de prueba precargados. **Defecto detectado:** La prueba no es autocontenida.
    -   **ERROR:** La prueba que busca un ensayo con un ID inexistente (`test_4_obtener_ensayo_inexistente`) falló al intentar procesar la respuesta. **Defecto detectado:** La API devuelve un código 404 con un cuerpo vacío en lugar de un mensaje de error en formato JSON, lo que provoca un `JSONDecodeError`.

-   **Evidencia:** La captura de pantalla con los resultados de la ejecución se encuentra en `tests/screenshots.png`.

-   **Tiempo Estimado:** 4 horas.
<img width="1102" height="920" alt="Image" src="https://github.com/user-attachments/assets/e50028f0-0a5e-47ef-9e10-5cf6ceccb990" />
---

### **Resumen de Tiempos**

-   **Implementación HU6:** 4 horas
-   **Diseño e Implementación de Pruebas:** 4 horas
-   **Total Hito 3:** 8 horas