# Servicios - API de Ensayos PAES

## Contexto del Escenario

En el contexto del prototipo desarrollado para la plataforma PAES, se busca permitir que estudiantes puedan practicar con ensayos personalizados creados por docentes. La API RESTful implementada permite gestionar usuarios, ensayos, preguntas y respuestas. Esta API es consumida directamente por la interfaz desarrollada en React.

---

## Servicios Disponibles (Endpoints API)

### Autenticación y gestión de usuarios

| Método | Endpoint                  | Descripción                      | Uso en frontend            |
|--------|---------------------------|----------------------------------|----------------------------|
| POST   | /api/usuarios/register     | Registrar nuevo usuario          | Formulario de registro     |
| POST   | /api/usuarios/login        | Autenticación de usuario         | Formulario de login        |

### Gestión de ensayos

| Método | Endpoint                  | Descripción                      | Uso en frontend            |
|--------|---------------------------|----------------------------------|----------------------------|
| POST   | /api/ensayos               | Crear ensayo (docente)           | Formulario "Crear Ensayo"  |
| GET    | /api/ensayos               | Listar todos los ensayos        | Vista "Lista de Ensayos"   |

---

# Gestión de preguntas

| Método | Endpoint                 | Descripción                              | Uso en frontend             |
|--------|--------------------------|------------------------------------------|-----------------------------|
| POST   | /api/preguntas            | Crear nueva pregunta                     | Formulario "Crear Pregunta" |
| GET    | /api/preguntas/ensayo/:id | Obtener preguntas de un ensayo específico | Vista "Responder Ensayo"    |

---

# Envío de respuestas y resultados

| Método | Endpoint                      | Descripción                                | Uso en frontend               |
|--------|-------------------------------|--------------------------------------------|-------------------------------|
| POST   | /api/respuestas                | Enviar respuestas de un estudiante         | Formulario "Responder Ensayo"  |
| GET    | /api/resultados/:usuarioId/:ensayoId | Ver puntaje del ensayo                     | Vista "Ver Resultado"         |

---

# Consumo desde frontend React

Toda la interacción con la API se realiza mediante la librería `axios`, configurada en `src/api.js`:

```javascript
import axios from 'axios';

const API = axios.create({
  baseURL: 'http://localhost:3000/api'
});

export default API;
