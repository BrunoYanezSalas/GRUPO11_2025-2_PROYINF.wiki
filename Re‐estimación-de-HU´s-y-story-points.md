# Justificación de la nueva estimación de Story Points

A continuación se detallan las diferencias entre la estimación anterior y la nueva, junto con la justificación técnica para cada Historia de Usuario.

---

## Nueva escala de Story Points
| Story Point | Descripción |
|------------|-------------|
| **1 SP** | Tarea muy pequeña, sin dependencias, baja incertidumbre. |
| **2 SP** | Simple, lógica puntual, pocas dependencias. |
| **3 SP** | Complejidad media, varias capas (UI + backend + BD). |
| **5 SP** | Complejo, múltiples flujos, validaciones y pruebas. |
| **8 SP** | Muy complejo, integraciones externas o alta incertidumbre. |
| **13 SP** | Extremadamente alta que debe dividirse. |

---

# Re-estimación y justificación

## **HU-PAES-01 — Programar ensayo con ventana y duración**  
**Antes:** `5 SP`  
**Ahora:** `5 SP`

### Justificación
- Lógica clara y completa entre UI, backend y base de datos.  
- Sin dependencias externas ni flujos inciertos.  
- Casos borde predecibles (ventana inválida, cierre automático).  

Se mantiene en `5 SP` porque su complejidad es moderada y estable.

---

## **HU-PAES-02 — Auto-guardado y reanudación de ensayo**  
**Antes:** `5 SP`  
**Ahora:** `8 SP`

### Justificación del incremento
- Requiere autosave recurrente cada intervalos o al cambiar pregunta.  
- Maneja persistencia dual: almacenamiento local + servidor.  
- Lógica compleja de reanudación tras desconexión.  
- Riesgo mayor: colisiones, pérdida de datos o estados inconsistentes.  

Sube a `8 SP` por alta complejidad técnica e incertidumbre.

---

## **HU-PAES-03 — Exportar resultados de ensayo a CSV**  
**Antes:** `3 SP`  
**Ahora:** `3 SP`

### Justificación
- Flujo directo y determinista: consulta → serialización → archivo.  
- Validaciones simples (sin datos, permisos).  
- No involucra integraciones externas ni lógica de estado compleja.  

Se mantiene en `3 SP` porque corresponde a complejidad media-baja.

---

## **HU-PAES-04 — Sincronizar lista de estudiantes desde API Institucional**  
**Antes:** `5 SP`  
**Ahora:** `8 SP`

### Justificación del incremento
- Depende de un sistema externo, aumentando riesgo e incertidumbre.  
- Requiere mapeo de campos, identificación de altas/bajas y consolidación.  
- Manejo de errores y reintentos.  
- Bitácora o logging de sincronización.  

Sube a `8 SP` debido a la integración externa y a la complejidad del proceso de sincronización.

---

## **HU-PAES-05 — Filtros y descarga de gráfica en reportes**  
**Antes:** `3 SP`  
**Ahora:** `5 SP`

### Justificación del incremento
- Combina UI + filtros de datos + renderizado gráfico.  
- Exportación a PNG añade una capa extra de complejidad.  
- Manejo de estados (datos presentes / sin datos).  
- Esfuerzo mayor a una HU de complejidad media.  

Sube a `5 SP` por mayor carga en frontend y componentes visuales.

---

# Resumen general

| HU | Antes | Nuevo | Motivo del cambio |
|----|--------|--------|--------------------|
| **HU-PAES-01** | 5 | 5 | Complejidad estable |
| **HU-PAES-02** | 5 | 8 | Autosave + reanudación = alta complejidad |
| **HU-PAES-03** | 3 | 3 | Flujo simple y determinista |
| **HU-PAES-04** | 5 | 8 | Integración externa + sincronización compleja |
| **HU-PAES-05** | 3 | 5 | Filtros + gráficos + exportación PNG |