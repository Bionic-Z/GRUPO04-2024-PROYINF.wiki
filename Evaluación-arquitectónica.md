# Concerns
| Concern cliente | Atributo |
|---|---|
| Recopilación de datos | Interoperabilidad y rendimiento | 
| Análisis y procesamiento de información | Interoperabilidad, rendimiento y usabilidad | 
| Generación y publicación de boletines | Modificabilidad, deployabilidad y disponibilidad|

Explicación:

La recopilación de datos es base para realizar diversas acciones, principalmente, el uso de los datos recopilados, por ello, es muy importante que tales datos puedan ser recopilados desde cualquier parte y guardados en una base de datos para luego ser utilizados en cualquier punto del programa.

El análisis y procesamiento de información requiere que el sistema acceda desde cualquier punto a los datos recopilados para luego procesarlos de la forma más óptima posible, de forma que la información generada pueda ser utilizada por otros puntos del sistema.

La generación y publicación de boletines requiere que el sistema permita la modificación de boletines previo a su publicación, aunque también implica que cualquier boletin publicado pueda ser "movido/elminado", adicionalmente, se requiere que el boletin a publicar pueda ser publicado vía web sin problemas y que este y otros boletines estén disponibles para los usuarios.


# Impacto en las decisiones arquitectónicas
Considerando que los concerns principales del usuarios radican en la recopilación de datos para su uso en la generación y despliegue de datos, es mejor utilizar el modelo Arquitectura MVC (Model-View-Controller). Sin embargo, también debemos considerar los cambios en los requrimientos del cliente, lo que nos da a entender que es mejor utilizar una arquitectura con enfoque a microservicios para facilitar la modificabilidad, en este caso, es más útil utilizar contenedores.

# Análisis diseño actual
El diseño actual considera la cantidad de cambios en los requisitos y los 5 requerimientos elegidos a inicios de semestre, por ello, se trabaja actualmente con una Arquitectura MVC en Docker.

# Trade-offs