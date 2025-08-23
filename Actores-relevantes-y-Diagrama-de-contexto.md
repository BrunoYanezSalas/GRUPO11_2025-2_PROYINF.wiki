# Actores Relevantes y Diagrama de Contexto

## Actores

- **Estudiante**: Rinde ensayos, accede a resultados y retroalimentación.
- **Docente**: Supervisa, crea ensayos y visualiza resultados por estudiante.
- **Visualizador de Reportes**: Accede a informes globales o institucionales.
- **Administrador del sistema**: Gestiona usuarios y contenido.
- **API Institucional**: Provee información de usuarios y datos institucionales.
- **APIs de extracción**: Se encargan de extraer datos para reportes externos.

## Diagrama de Contexto

![Diagrama de Contexto](<img width="719" height="519" alt="{FA8FBA5B-D1DC-4EEE-B0DF-ED45E80DF10E}" src="https://github.com/user-attachments/assets/a0868624-8d25-4b96-ac3f-1583ea3fae61" />)

- **El Estudiante** interactúa con la **Plataforma PAES** para rendir ensayos y revisar resultados.
- **El Docente** accede a la plataforma para crear ensayos, ver avances y generar informes.
- **El Visualizador de Reportes** accede a la plataforma para obtener datos agregados.
- La **Plataforma PAES** se conecta con la **API Institucional** para validar información de usuarios.
- La **Plataforma PAES** expone **APIs de extracción** para la extracción de resultados y datos para reportes externos.
