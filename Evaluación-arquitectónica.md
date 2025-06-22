# Concerns
| _Concern cliente_ | _Atributo_ |
|---|---|
| Recopilación de datos | Interoperabilidad y rendimiento | 
| Análisis y procesamiento de información | Interoperabilidad, rendimiento y usabilidad | 
| Generación y publicación de boletines | Modificabilidad, deployabilidad y disponibilidad|

_**Arquitectura utilizada:** Microservicios (contenedores-Docker) y MVT (Modelo-Vista-Template) para facilidad de modificación y una mejor gestión de datos, vistas y plantillas_

# Impacto en las decisiones arquitectónicas

> La recopilación de datos es base para realizar diversas acciones, principalmente, el uso de los datos recopilados, por ello, es muy importante que tales datos puedan ser recopilados desde cualquier parte y guardados en una base de datos para luego ser accedidos en cualquier punto del programa de forma óptima.

> El análisis y procesamiento de información requiere que el sistema acceda desde cualquier punto a los datos recopilados para luego procesarlos de la forma más óptima posible, de forma que la información generada pueda ser utilizada por otros puntos del sistema.

> La generación y publicación de boletines requiere que el sistema permita la modificación de boletines previo a su publicación, aunque también implica que cualquier boletin publicado pueda ser "movido/elminado". Adicionalmente, se requiere que el boletin a publicar pueda ser desplegado vía web sin problemas y que este, y otros boletines, estén disponibles para los usuarios.

En resumen, se debe tener un sistema que permita la comunicación entre distintas partes del programa y la base de datos, de forma que se permita la recopilación, procesamiento y análisis de datos. Además, se debe tener un modelo que permita el despliegue óptimo de información para los usuarios y que considere los grandes cambios en los requerimientos presentados por el cliente.

Hasta ahora, la solución actual de arquitectura no sufre consecuencia alguna.

# Análisis diseño actual

El diseño actual cuenta con una Arquitectura MVT con Django y Docker, y considera como puntos importantes la escalabilidad y mantenibilidad del sistema, sin embargo, de igual manera logra cumplir con los concerns del cliente; para la recopilación de datos se hace uso de una base de datos junto con diversa lógica interna en python y html para su obtención óptima, de forma que se cubre el punto de interoperabilidad y rendimiento. Para el caso de análisis y procesamiento de información, parecido al caso anterior, se cuenta con la base de datos, código python y html de forma que se puedan procesar los datos y puedan ser enviados a otros puntos del sistema, por lo que, en este punto, se cubre además la usabilidad de los datos. Por último, la generación y publicación de boletines se realiza mediante diversos archivos en Docker para frontend y backend de forma que cada página pueda desplegar información según el usuario, por lo que se cubren los puntos modificabilidad, deployabilidad y disponibilidad, pues el código permite realizar cambios de forma que cualquier punto se adapte fácilmente a cada cambio. En conclusión, el diseño actual es adecuado a los requimientos del cliente y sus problemáticas, más aún, permite que el sistema sea escalable y/o adaptable según lo pida el cliente.

# Trade-offs

* **Trade-off: Adaptabilidad / Complejidad**

Implementar el patrón MVT junto con la arquitectura basada en microservicios es muy útil en este tipo de proyectos, ya que se puede modificar componentes de forma individual, es decir, sin comprometer a los demás. Sin embargo, esto genera mayor complicación a la hora de desarrollar el proyecto, ya que, se requiere de conocimientos y herramientas adicionales, como Docker. Además, la falla de un microservicio puede afectar todo el funcionamiento, lo cual puede representar un riesgo significativo si no hay una correcta gestión, o no se remedia a tiempo.

* **Trade-off: Entorno de desarrollo sencillo / Acceso remoto**

Elegir el framework Django para el desarrollo de una aplicación web es una decisión de arquitectura que simplifica su utilización en la etapa de desarrollo, ya que es sencillo de instalar, ejecutar, y estructurar gracias al patrón MVT y Docker. También, su organización junto con sus herramientas incorporadas, ayudan a la mantenibilidad del proyecto. Pero, a su vez, Django se especializa en el desarrollo para el entorno local, por lo que, para poder acceder a un proyecto de forma remota, es decir, desplegar el proyecto públicamente, es necesario implementar configuraciones adicionales, como integración de servidores web y mejoras en la seguridad, lo que podría ser un riesgo al complejizar el sistema más de lo previsto inicialmente.

* **Trade-off: Modularidad / Rendimiento**

Utilizar la arquitectura basada en microservicios (en este caso: Docker) ayuda a modularizar el proyecto, es decir, que cada microservicio se desarrolle independientemente. Además, ayuda a la escalabilidad y mantenibilidad de la aplicación web. Esto sirve para separar responsabilidades en proyectos grandes. No obstante, esta arquitectura presenta un riesgo para el rendimiento eficiente, dado que la comunicación entre los microservicios puede añadir tiempos de espera adicionales. Asimismo, si se incorporan y ejecutan muchos contenedores, se consume más recursos (por ejemplo: memoria) que en una arquitectura monolítica.
