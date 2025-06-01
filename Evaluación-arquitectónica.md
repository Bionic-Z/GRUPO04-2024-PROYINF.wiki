# Concerns
| Concern cliente | Atributo |
|---|---|
| Recopilación de datos | Interoperabilidad y rendimiento | 
| Análisis y procesamiento de información | Interoperabilidad, rendimiento y usabilidad | 
| Generación y publiación de boletines | Modificabilidad, deployabilidad y disponibilidad|

# Impacto en las decisiones arquitectónicas
Considerando que los concerns principales del usuarios radican en la recopilación de datos para su uso en la generación y despliegue de datos, es mejor utilizar el modelo Arquitectura MVC (Model-View-Controller). Sin embargo, también debemos considerar los cambios en los requrimientos del cliente, lo que nos da a entender que es mejor utilizar una arquitectura con enfoque a microservicios para facilitar la modificabilidad, en este caso, es más útil utilizar contenedores.

# Análisis diseño actual
El diseño actual considera la cantidad de cambios en los requisitos y los 5 requerimientos elegidos a inicios de semestre, por ello, se trabaja actualmente con una Arquitectura MVC en Docker.

# Trade-offs