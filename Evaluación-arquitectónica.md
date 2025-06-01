# Concerns
| _Concern cliente_ | _Atributo_ |
|---|---|
| Recopilación de datos | Interoperabilidad y rendimiento | 
| Análisis y procesamiento de información | Interoperabilidad, rendimiento y usabilidad | 
| Generación y publicación de boletines | Modificabilidad, deployabilidad y disponibilidad|

_**Arquitectura utilizada:** Microservicios (contenedores-Docker) y MVT (Modelo-Vista-Plantilla) para facilidad de modificación y una mejor gestión de datos y despliegue de vistas_

# Impacto en las decisiones arquitectónicas

> La recopilación de datos es base para realizar diversas acciones, principalmente, el uso de los datos recopilados, por ello, es muy importante que tales datos puedan ser recopilados desde cualquier parte y guardados en una base de datos para luego ser accedidos en cualquier punto del programa.

> El análisis y procesamiento de información requiere que el sistema acceda desde cualquier punto a los datos recopilados para luego procesarlos de la forma más óptima posible, de forma que la información generada pueda ser utilizada por otros puntos del sistema.

> La generación y publicación de boletines requiere que el sistema permita la modificación de boletines previo a su publicación, aunque también implica que cualquier boletin publicado pueda ser "movido/elminado". Adicionalmente, se requiere que el boletin a publicar pueda ser desplegado vía web sin problemas y que este, y otros boletines, estén disponibles para los usuarios.

En resumen, se debe tener un sistema que permita la comunicación entre distintas partes del programa y la base de datos, de forma que se permita la recopilación, procesamiento y análisis de datos. Además, se debe tener un modelo que permita el despliegue óptimo de información para los usuarios y que considere los grandes cambios en los requerimientos presentados por el cliente.

Hasta ahora, la solución actual de arquitectura no sufre consecuencia alguna.

# Análisis diseño actual

El diseño actual considera como puntos importantes la escalabilidad y la mantenibilidad del sistema, principalmente por los cambios generados por el cliente en los requisitos, y por los requerimientos elegidos a inicios de semestre, que sí o sí deben implementarse a lo largo del semestre. Es por ello que, actualmente, se cuenta con una Arquitectura MVT en Docker, ya que de este modo permite la separación de responsabilidades de mejor forma, facilita el desarrollo, el mantenimiento y la escalabilidad del sistema.

# Trade-offs