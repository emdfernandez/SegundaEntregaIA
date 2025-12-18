# Asistente Inteligente Recomendador de Recursos de Estudio Personalizados

## Introducción
### Nombre del Proyecto
Asistente Inteligente para Recomendación de Recursos de Estudio Personalizados.

### Presentación del Problema
En la actualidad, los estudiantes enfrentan dificultades para encontrar recursos de estudio que se adapten a sus necesidades específicas, estilos de aprendizaje y nivel de conocimiento. Esto genera pérdida de tiempo y frustración al buscar materiales que no siempre son relevantes. Resolver este problema es relevante porque una solución personalizada puede mejorar la eficiencia del aprendizaje y los resultados académicos.

### Propuesta de Solución
La solución propuesta utiliza un modelo de IA basado en técnicas de **Fast Prompting** para recomendar recursos de estudio (videos, artículos, ejercicios) según las preferencias del usuario, el tema de interés y su nivel de conocimiento. Se integrará con la API de OpenAI (o similar) para generar recomendaciones precisas y personalizadas. Los prompts estarán diseñados para minimizar consultas a la API y maximizar la utilidad de las respuestas, enfocándose en la optimización de costos.

### Viabilidad del Proyecto
El proyecto es viable técnicamente porque utiliza herramientas accesibles como Jupyter Notebook y APIs de IA con costos controlados. El tiempo disponible permite desarrollar una POC funcional, y los recursos necesarios (acceso a internet, conocimientos de prompting y Python) están al alcance. La elección de Fast Prompting se justifica por su capacidad para obtener respuestas rápidas y efectivas con prompts bien estructurados.

## Objetivos
- Diseñar un asistente de IA que recomiende recursos de estudio personalizados.
- Implementar técnicas de Fast Prompting para optimizar la interacción con modelos de IA.
- Desarrollar una POC en Jupyter Notebook que demuestre el funcionamiento del asistente.
- Analizar la mejora respecto a la propuesta inicial de la Preentrega 1.

## Metodología
1. Definir los parámetros de entrada del usuario (tema, nivel, estilo de aprendizaje).
2. Diseñar prompts específicos con Fast Prompting para obtener recomendaciones relevantes.
3. Implementar el sistema en Jupyter Notebook usando Python y la API de OpenAI (o alternativa gratuita).
4. Optimizar las consultas a la API para reducir costos y mejorar la eficiencia.
5. Evaluar los resultados generados y ajustar los prompts según sea necesario.

## Herramientas y Tecnologías
- **Jupyter Notebook**: Para la implementación y demostración de la POC.
- **Python**: Lenguaje de programación para interactuar con APIs.
- **API de OpenAI (ChatGPT)**: Para generar recomendaciones (o alternativa gratuita si no hay acceso pago).
- **Fast Prompting**: Técnica para estructurar prompts claros y específicos que reduzcan iteraciones y costos.

## Enlace a la Implementación
Consulta el archivo `Notebook.ipynb` en este repositorio para ver la POC en acción.