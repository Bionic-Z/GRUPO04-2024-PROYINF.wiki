# Requisitos el cliente

- El cliente indica la necesidad de una automatización de cómo se realizan boletines (publicaciones científicas relacionadas al ámbito agrícola), en la que clarifica hasta cierto punto la forma en que se realiza el proceso de forma manual en el Ministerio de Agricultura (Ver [Actores relevantes y diagrama de contexto](actores-relevantes-y-diagrama-de-contexto), [Modelo de dominio](modelo-de-dominio) y [Diagramas de secuencia](diagramas-de-secuencia)
- En suma, indica como necesario crear una página con la capacidad de utilizar IA para generar boletines, dando palabras claves y fuentes para ello. Finalmente, enfatiza la importancia de el **lector** (persona que puede leer boletines), **administrador** (persona que genera el boletin) y el **especialista** (quien revisa y retroalimenta los boletines).


# Suposiciones del grupo 2024-02

- Se realiza la planificación en base a los modelos establecidos y se enfatiza el desarrollo de la IA en la página por sobre lo demás.
- Se acuerda que en caso de no lograrlo, dado a los nulos conocimientos sobre el tema, que se realice un "plan B"
- Finalmente, solo se logra el uso de web-scrapping para recolectar noticias en una base de datos, dadas fuentes. No obstante, no se logra un funcionamiento real y se añaden datos para simular el funcionamiento.


# Problemáticas

- Falta de organización como equipo
- Dificultad por la falta de conocimiento
- Nula comunicación con el cliente (apareció una vez de forma física y solo respondió una vez a todas las dudas de ese momento, luego no volvió a aparecer)


# Guía del proyecto

- Actualmente el proyecto no está ordenado
- admision-parametros: Es la página con el mismo nombre, se utiliza para poner palabras clave y fuentes (funciona para ejemplos dados). Tiene asociado un web-scrapping para recolectar noticias dadas las fuentes (funciona).
- cargarBoletines: Sirve para subir un boletin a la página principal por medio de la validación del especialista (funciona).
- especialista: Página para validar, retroalimentar, etc, para el especialista (utiliza base de datos)
- init: Página de inicio que contiene buscador (funciona), división de usuarios (funciona con datos dados), mostrar boletines. Utiliza script dentro de él para manejar el ingreso de usuarios.
- estado-boletines: Archivo descartado.
- historial: Página que pertime ver el historial del lector (boletines que ha visitado).
- retroalimentar: Página para retroalimentar un boletin desde el usuario especialista (no funciona del todo)
- scrape: Web-scrapping realizado con python
- scripts: Contiene código para mostrar los boletines en init junto con sus imágenes clickeables, también, contiene una forma de registrar el historial para el lector, filtrar los libros para la búsqueda de ellos, cargar libros desde la base de datos y un botón de cierre para el botón de los usuarios. Todo esto es para init.
- media: Contiene logo de fia (gobierno)
- css: Imágenes y código css para adornar página.
- config: Indica el fallo de la base de datos en caso de.

- Existen pdf's dentro de la carpeta que se utilizan para simular la generación del boletín.

Lenguajes utilizados: php, html, python, javaScript, json

# Más detalles: 

* [Video presentación cliente](https://www.youtube.com/watch?v=abJau21SDIk)
* [Video prototipo](https://youtu.be/uakP8lTkoxk)
* [Video presentación final proyecto](https://youtu.be/biPBmX9duXE?si=PDzDYRDL1AYbFLQ4)