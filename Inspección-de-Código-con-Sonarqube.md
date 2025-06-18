# Quality Issues (_asociados a HU 1: Edición_)

## Issue 1 – Security [E - Blocker]

<p align="center">
<img src="https://github.com/user-attachments/assets/0e910dd4-c59d-444a-af53-a3cc37084c2e" width="800" height="250">
</p>

:paperclip: **Archivo:** `contenido_view.py`_, línea 31 afectada, líneas 23 y 29 están relacionadas_

:rotating_light: **Problema** <br/>
Uso de ruta construida con datos controlados por el usuario (image.name) para guardar archivos en el sistema de archivos del contenedor (usuario podría subir un archivo con un nombre malicioso, accediendo a partes no deseadas del sistema)

:cloud: **Recomendación de SonarCloud** <br/>
Validar las rutas creadas a partir de datos no confiables

:muscle: **Acción tomada** <br/> 
Se corrigió utilizando uuid.uuid4() para generar nombres seguros, manteniendo la extensión original

## Issue 2 - Reliability [C - Important]

<p align="center">
<img src="https://github.com/user-attachments/assets/f2e0718f-643f-45c0-b16b-5c9de4333b3c" width="800" height="250">
</p>

:paperclip: **Archivo:** `crear_contenido.html`_, línea 3 y 15 afectadas por problemas independientes_

:rotating_light: **Problemas** <br/> 
No se identifica el idioma predeterminado de un documento (línea 3). Comportamientos inesperados y errores por bucle con asignación dentro de sí (línea 15)

:cloud: **Recomendación de SonarCloud** <br/>
Uso de `lang xml:lang` para indicar idioma para una correcta interpretación del contenido en navegadores, y actualizar el contador del bucle solo en la declaración de actualización del bucle para evitar posibles errores

:muscle: **Acción tomada**
El atributo `lang="es"` fue agregado en el `<html>` y la lógica del bucle fue refactorizada

> [!NOTE]
> Documentación disponible en `"inspections/"`

# Comentarios finales: <br/>
En ambos casos los issues detectados por SonarCloud son relevantes para generar mejoras en el sistema, aún si estos problemas pueden no parecer relevantes, sin embargo, nuestro equipo busca generar la mejor versión del programa para tratar satisfacer de completamente las expectativas del cliente.