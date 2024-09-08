# Proyecto 1 – Construcción de Modelos de Analítica de Datos

**Curso**: Inteligencia de Negocios - ISIS 3301  
**Integrantes**:  
- Wilmer Arévalo (202214720)  
- Nicolás Saavedra (202112963)  
- Juan David Castillo (202210669)  
**Universidad de los Andes**  
**Semestre**: 2024-20  

---

## Sección 1: Entendimiento del negocio y enfoque analítico

### Oportunidad/problema de negocio
El Fondo de Poblaciones de las Naciones Unidas (UNFPA) enfrenta el desafío de analizar grandes volúmenes de opiniones textuales de ciudadanos, las cuales son críticas para evaluar y desarrollar soluciones que se alineen con los Objetivos de Desarrollo Sostenible (ODS) 3, 4 y 5. Actualmente, este proceso consume recursos significativos, incluyendo la participación de expertos, lo que limita la capacidad de respuesta y la eficiencia del análisis.

### Objetivos y criterios de éxito desde el punto de vista del negocio
- **Objetivo**: Desarrollar un modelo analítico automatizado que clasifique y relacione opiniones de ciudadanos con los ODS 3 (Salud y bienestar), 4 (Educación de calidad) y 5 (Igualdad de género).
- **Criterio de éxito**: El modelo debe ser capaz de clasificar las opiniones con una precisión superior al 85%, lo que permitirá al UNFPA y a las entidades públicas tomar decisiones informadas con mayor rapidez y menor costo.

### Organización y rol dentro de ella que se beneficia con la oportunidad definida
- **Organización**: Fondo de Poblaciones de las Naciones Unidas (UNFPA).
- **Rol beneficiado**: Equipos de análisis de datos y formuladores de políticas públicas que utilizan los resultados del análisis de opiniones para diseñar intervenciones alineadas con los ODS mencionados. Adicionalmente, los tomadores de decisiones en el UNFPA podrán priorizar recursos hacia áreas críticas identificadas a partir del análisis de datos.

### Impacto que puede tener en Colombia este proyecto
Este proyecto tiene el potencial de mejorar significativamente la capacidad del gobierno y las organizaciones no gubernamentales en Colombia para responder a las necesidades de la población en áreas clave como salud, educación e igualdad de género. Al automatizar el análisis de grandes volúmenes de datos textuales, se espera un impacto positivo en la eficiencia de la implementación de políticas públicas, contribuyendo al avance de los ODS en el país.

### Enfoque analítico
- **Categoría de análisis**: Predictivo
- **Tipo de aprendizaje**: Supervisado
- **Tarea de aprendizaje**: Clasificación de textos
- **Técnicas y algoritmos propuestos**: Se utilizaron modelos de aprendizaje automático, tales como Logistic Regression, K-Nearest Neighbors (KNN) y Random Forest, todos bien conocidos por su efectividad en la clasificación de texto.

---

## Sección 2: Entendimiento y preparación de datos

[Incluir aquí las imágenes de análisis de datos y preparación]

Se realizó un análisis detallado de las palabras más frecuentes en el corpus de texto general y en cada categoría individual para identificar patrones relevantes. Se implementó una serie de filtros y técnicas de procesamiento de datos, como la tokenización, stemming y eliminación de puntuación, para preparar los datos antes de aplicar la vectorización TFIDF. Este proceso aseguró que las entradas de texto fueran adecuadamente interpretadas por los modelos seleccionados.

---

## Sección 3: Modelado y evaluación

[Incluir aquí las imágenes de resultados de los modelos]

Se implementaron tres algoritmos principales: Logistic Regression, K-Nearest Neighbors (KNN), y Random Forest. El modelo de Logistic Regression fue el que mostró el mejor desempeño en términos de precisión y fue seleccionado como el modelo principal. Cada modelo fue evaluado rigurosamente, y se aplicaron técnicas como RandomSearch para optimizar los parámetros en el caso del Random Forest.

---

## Sección 4: Resultados

- [Incluir el enlace al archivo de predicciones CSV]
- [Incluir el enlace al video explicativo en Padlet]

Los resultados obtenidos indicaron que el modelo de Logistic Regression fue el más efectivo para la tarea de clasificación de textos, alineando correctamente las opiniones con los ODS 3, 4 y 5. Se generó un archivo de predicciones y un video explicativo detallando el proceso y los resultados.

---

## Sección 5: Mapa de actores relacionado con el producto de datos creado

| **Rol dentro de la organización**              | **Tipo de actor**   | **Beneficio**                                                                                                                                             | **Riesgo**                                                                                                               |
|------------------------------------------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| **Tomadores de decisiones en políticas públicas** | Usuario-cliente     | Apoyo en la formulación de políticas basadas en datos precisos y actualizados sobre las preocupaciones ciudadanas alineadas con los ODS.                    | Si el modelo no se ajusta bien a nuevos datos, podría conducir a decisiones basadas en información incorrecta.             |
| **Analistas de datos del UNFPA**               | Usuario interno     | Herramienta que automatiza el análisis de textos, liberando recursos y tiempo que pueden ser redirigidos a tareas más estratégicas.                         | Dependencia excesiva del modelo, lo que podría limitar la intervención manual en casos complejos o excepcionales.         |
| **Entidades gubernamentales asociadas**        | Cliente-colaborador | Recepción de informes detallados y basados en datos sobre las áreas de intervención prioritarias según las opiniones ciudadanas, mejorando la eficiencia gubernamental. | Posible resistencia al cambio si los resultados del modelo contradicen políticas o enfoques previos.                      |
| **Ciudadanos participantes en la consulta**    | Beneficiado          | Mayor posibilidad de que sus opiniones sean tenidas en cuenta en la formulación de políticas, lo que podría llevar a un aumento en la confianza en las instituciones. | Riesgo de desconfianza si se percibe que el modelo no refleja adecuadamente las opiniones emitidas o es parcial en sus resultados. |

---

## Sección 6: Trabajo en equipo

### Nicolás Saavedra
- **Rol**: Líder de analítica y desarrollo.
- **Tareas realizadas**: Nicolás asumió la responsabilidad principal en la implementación y programación de los modelos analíticos. Se encargó de la preparación de datos, la elección de los algoritmos y la ejecución del modelado utilizando Logistic Regression, K-Nearest Neighbors (KNN) y Random Forest. Además, se aseguró de que los modelos fueran evaluados de manera rigurosa para seleccionar el más efectivo, que resultó ser Logistic Regression.
- **Horas dedicadas**: Aproximadamente 30 horas.
- **Retos enfrentados**: Garantizar que los modelos manejaran adecuadamente las variaciones en los datos textuales y evitar el sobreajuste.
- **Soluciones planteadas**: Validación cruzada cuidadosa y selección de los mejores hiperparámetros para mejorar la robustez del modelo.

### Wilmer Arévalo
- **Rol**: Líder de documentación y presentación.
- **Tareas realizadas**: Wilmer se enfocó en la documentación del proyecto, asegurando que cada fase del proceso estuviera claramente explicada y alineada con los objetivos del negocio. Además, lideró la preparación de la presentación final, diseñando la estructura y el contenido del video explicativo.
- **Horas dedicadas**: Aproximadamente 20 horas.
- **Retos enfrentados**: Condensar la complejidad técnica del proyecto en un formato comprensible y atractivo para la presentación.
- **Soluciones planteadas**: Uso de herramientas visuales y ejemplos concretos para facilitar la comprensión de los conceptos más complejos.

### Juan Castillo
- **Rol**: Apoyo en documentación técnica y presentación a nivel de código.
- **Tareas realizadas**: Juan complementó el trabajo de Wilmer al documentar aspectos técnicos específicos relacionados con el código y las implementaciones realizadas por Nicolás. Además, revisó y validó la coherencia del código y su alineación con la documentación y la presentación final.
- **Horas dedicadas**: Aproximadamente 18 horas.
- **Retos enfrentados**: Garantizar que el código estuviera bien comentado y organizado para facilitar su comprensión y presentación.
- **Soluciones planteadas**: Implementación de comentarios detallados en el código y uso de ejemplos prácticos para mostrar cómo las diferentes partes del código contribuían al resultado final.

### Reflexión sobre la distribución de puntos y puntos a mejorar
En función del trabajo realizado, se ha decidido repartir los 100 puntos de la siguiente manera: 40 puntos para Nicolás Saavedra, 30 puntos para Wilmer Arévalo y 30 puntos para Juan Castillo. Aunque el equipo funcionó de manera eficiente, se identificó que en futuras entregas sería beneficioso aumentar la cantidad de reuniones de seguimiento para asegurar una mejor distribución del trabajo y evitar la concentración de tareas en un solo integrante.
