## **Actores relevantes:**

* **Editor:** Es el responsable del proceso de creación de boletines, los cuales, son generados de forma colaborativa.
* **Lector:** Usuario final que lee los boletines a través del sitio web u otro medio.
* **Administrador:** Es el encargado de evaluar la calidad de los boletines generados, revisar su contenido y asegurarse de que cumplan los estándares establecidos. Además, entrega retroalimentación para mejoras futuras.
* **Fuentes/Bases de Datos:** Son publicaciones académicas, bases de datos científicas y/o fuentes confiables de información agrícola obtenida vía red, considerando, además, las tendencias del área agrícola.

* _**Justificación:**_ En base a los cinco requerimientos escogidos, y a lo dicho por el cliente, se identifican cuatro actores relevantes que han cambiado debido a los nuevos requerimientos y funcionamientos.

## **Diagrama de contexto:**
<p align="center">
  <img src= "https://github.com/user-attachments/assets/488167d8-26cc-4df3-bcde-fa2fa3926421" width="700" height="400">
</p>

* _**Justificación:**_ En base a los cinco requerimientos escogidos, se desprende por el total de descripciones que el software utilizará fuentes/bases de datos vía red para proporcionar información relevante al editor para la creación del boletín, y que por medio del mismo software, el administrador podrá gestionar los boletines creados (llámese "gestionar" como "aceptar", "rechazar" o "retroalimentar" un boletín en proceso de creación). Luego, el boletín final creado se publicará por algún medio (principalmente web), de forma que los usuarios finales (lectores) accedan al material.

## **Modelo de dominio:**
<p align="center">
  <img src ="https://github.com/user-attachments/assets/949bb41a-65cc-40ac-a677-0a354a90746b" width="900" height="500">
</p>

* _**Justificación:**_ Basado en el modelo de dominio, se establece la relación del sistema como que la base de datos científica será utilizada por el editor mediante plantillas de boletines, resúmenes de artículos y análisis de datos, y que tal boletín producido, puede ser aceptado por el administrador. Finalmente, el boletín (publicación que contiene noticiones, publicaciones científicas, entre otros) aceptado puede ser exportado a diversos formatos.

* # **Justificación general:**
Principalmente, para las modificaciones existentes se tomó en consideración los puntos: Recopilación de datos, procesamiento de información, generación de boletines, publicación y distribución, y gestión de usuarios (cinco primeros nuevos requerimientos). En base a cada una de las descripciones se realizó un análisis general para realizar una suposición del funcionamiento del software, considerando, además, el funcionamiento del software antiguo con los requerimientos antiguos.

* # **Análisis de impacto:**

Los nuevos requerimientos traen consigo un gran impacto para el proyecto base, por ello, comprendemos que lo que podría mantenerse del antiguo código (según la decisión del equipo) es la página principal (aunque podría sufrir pequeñas modificaciones) y algunas características del especialista, como retroalimentar, aceptar y subir un boletín a la página principal. Analizamos que el resto de funcionalidades podrían desecharse o algunas de ellas podrían utilizarse para añadir un valor agregado al "nuevo proyecto". 


**Las principales razones:** Cambios de actores y en sus atribuciones, cambios en la forma de crear un boletín (forma manual en vez de IA), y el importante cambio del uso de datos (uso, análisis y recopilación de datos) junto a añadir accesibilidad para el lector.