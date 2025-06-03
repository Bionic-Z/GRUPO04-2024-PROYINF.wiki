# **Historias de usuario:**

## **HU_01: Edición**
"_**Como**_ editor _**quiero**_ utilizar un editor de contenidos _**para**_ crear un boletín de forma fácil y rápida" <br>

**Criterios de aceptación:** <br>
> CA1: _**Dado**_ un editor que utiliza un editor de contenido, _**cuando**_ edita y/o formatea contenido, _**entonces**_ puede editar fácilmente un boletín. <br>
> CA2: _**Dado**_ un editor que utiliza un editor de contenido, _**cuando**_ agrega contenido o archivos multimedia, _**entonces**_ puede agregarlos fácilmente. <br>

**Valor de la HU**: Edición de contenido de fácil uso para el editor

**Método de Planning Poker** (Escala del 1 al 8): Estimación de tiempo = 5 <br>
 
## **HU_02: Plantillas**  
"_**Como**_ editor _**quiero**_ utilizar plantillas personalizables _**para**_ crear un boletín de forma fácil y rápida" <br>

**Criterios de aceptación:** <br>
> CA1: _**Dado**_ un editor que utiliza plantillas personalizables, _**cuando**_ escoge una plantilla para personalizar, _**entonces**_ puede editar la estructura, colores y logotipos de la plantilla. <br>
> CA2: _**Dado**_ un editor que utiliza plantillas personalizables, _**cuando**_ escoge una plantilla, _**entonces**_ puede estructurar fácilmente los contenidos de un boletín. <br>

**Valor de la HU**: Facilitación de estructuración del contenido (para el editor)

**Método de Planning Poker** (Escala del 1 al 8): Estimación de tiempo = 7 <br>

## **HU_03: Notificación e información**
"_**Como**_ lector _**quiero**_ poder ser notificado sobre nueva información disponible y actualizaciones importantes _**para**_ poder mantenerme informado. <br>

**Criterios de aceptación:** <br>
> CA1: _**Dado**_ un lector que ingresa a la página, _**cuando**_ ha ingresado con su correo, _**entonces**_ puede ser notificado por correo sobre nuevo contenido. <br>
> CA2: _**Dado**_ un lector que ingresa a la página, _**cuando**_ ingresa con su cuenta, _**entonces**_ puede recibir notificaciones sobre actualizaciones importantes. <br>

**Valor de la HU**: Facilidad y accesibilidad de novedades para el lector

**Método de Planning Poker** (Escala del 1 al 8): Estimación de tiempo = 4 <br>

## **HU_04: Definición de roles de usuario (Mayor prioridad)**
"_**Como**_ administrador _**quiero**_ definir roles de usuario _**para**_ establecer tareas específicas" <br>

**Criterios de aceptación:** <br>
> CA1: _**Dado**_ un usuario específico, _**cuando**_ existen distintos niveles de acceso, _**entonces**_ tendrá tareas predefinidas para realizar, sin acceso a lo que no le corresponde. <br>
> CA2: _**Dado**_ un boletín en creación, _**cuando**_ existen distintos usuarios editores, _**entonces**_ se permite la modificación colaborativa de un boletín.  <br>

**Valor de la HU**: División y control de accesos de usuarios (lector, administrador y editor)

**Método de Planning Poker** (Escala del 1 al 8): Estimación de tiempo = 5 <br>

## **HU_05: Aprobación de boletines**
"_**Como**_ administrador _**quiero**_ poder aprobar o desaprobar boletines entregados, _**para**_ evaluación por parte de los editores" <br>

**Criterios de aceptación:** <br>
> CA1: _**Dado**_ que un boletín fue aprobado, _**cuando**_ un administrador lo aprueba, _**entonces**_ queda habilitado para ser exportado o publicado. <br>
> CA2: _**Dado**_ que un boletín fue desaprobado, _**cuando**_ un administrador entrega un feedback, _**entonces**_ el boletín debe ser modificado y sujeto a evaluación de nuevo. <br>

**Valor de la HU**: Accesibilidad para gestionar boletines

**Método de Planning Poker** (Escala del 1 al 8): Estimación de tiempo = 3 <br>

# **HU de mayor prioridad:**

Se ha elegido esta historia de usuario número 4 como la que presenta mayor prioridad, ya que consideramos la definición de roles como algo muy importante, pues es el paso base para realizar el resto de acciones.<br>

**Tareas:** Las tareas que conllevan a la implementación de esta HU son:

1. Crear una base de datos y adecuarla según los usuarios existentes.
> * Tabla de usuarios (id, nombre, apellidos, correo, contraseña, fecha creación, rut, rol(FK a tabla_rol)).
> * Tabla de roles (id, nombre, descripción).
2. Creación de login y registro (solo se registran como lectores, administradores son creados por nosotros)
> * Sin recuperación de contraseña
> * Registro como creación de cuenta con nombre, apellidos, correo, contraseña, rut. Rol por defecto en lector
3. Creación de modal o tabla para:
> * Convertir un usuario registrado como lector en editor
> * Convertir un usuario registrado como editor a administrador

Por el momento no se considera que se pueda realizar una solicitud para ser asignado a un rol.

# Actualización

# **Nueva HU de mayor prioridad:**

Se ha elegido la historia de usuario número 1 como prioritaria, ya que por orden lógico, es necesaria para desarrollar los demás hitos.<br>

**Tareas:** Las tareas que conllevan a la implementación de esta HU son:

1. Elegir un editor visual según requisitos (permite edición de plantillas, inserción de imágenes, entre otras funcionalidades)
2. Integrar a backend
> * Crear endpoint en el archivo view
> * Crear archivo urls para agregar URL
> * Crear models.py para guardar contenido
> * Añadir cambios a settings

3. Integrar a frontend
> * Crear plantilla html para crear contenido y otro para listar contenido creado