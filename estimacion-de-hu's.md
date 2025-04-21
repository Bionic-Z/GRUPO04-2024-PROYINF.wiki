# **Estimación de historias de usuario:**

## **HU_01: Edición**
**Como** editor **quiero** utilizar un editor de contenidos **para** crear un boletín de forma fácil y rápida. <br>

**Criterios de aceptación:** <br>
CA1: **Dado** un editor que utiliza un editor de contenido, **cuando** edita y/o formatea contenido, **entonces** puede editar fácilmente un boletín. <br>
CA2: **Dado** un editor que utiliza un editor de contenido, **cuando** agrega contenido o archivos multimedia, **entonces** puede agregarlos fácilmente. <br>

**Método de Planning Poker** (Escala del 1 al 8): <br>
Estimación de tiempo: 5
 
## **HU_02: Plantillas**  
**Como** editor **quiero** utilizar plantillas personalizables **para** crear un boletín de forma fácil y rápida. <br>

**Criterios de aceptación:** <br>
CA1: **Dado** un editor que utiliza plantillas personalizables, **cuando** escoge una plantilla para personalizar, **entonces** puede editar la estructura, colores y logotipos de la plantilla. <br>
CA2: **Dado** un editor que utiliza plantillas personalizables, **cuando** escoge una plantilla, **entonces** puede estructurar fácilmente los contenidos de un boletín. <br>

**Método de Planning Poker** (Escala del 1 al 8): <br>
Estimación de tiempo: 7

## **HU_03: Notificación e información**
**Como** lector **quiero** poder ser notificado sobre nueva información disponible y actualizaciones importantes, **para** poder mantenerme informado. <br>

**Criterios de aceptación:** <br>
CA1: **Dado** un lector que ingresa a la página, **cuando** ha ingresado con su correo, **entonces** puede ser notificado por correo sobre nuevo contenido. <br>
CA2: **Dado** un lector que ingresa a la página, **cuando** ingresa con su cuenta, **entonces** puede recibir notificaciones sobre actualizaciones importantes. <br>

**Método de Planning Poker** (Escala del 1 al 8): <br>
Estimación de tiempo: 4

## **HU_04: Definición de roles de usuario (Mayor prioridad)**
**Como** administrador **quiero** definir roles de usuario **para** establecer tareas específicas. <br>

**Criterios de aceptación:** <br>
CA1: **Dado** un usuario específico, **cuando** existen distintos niveles de acceso, **entonces** tendrá tareas predefinidas para realizar, sin acceso a lo que no le corresponde. <br>
CA2: **Dado** un boletín en creación, **cuando** existen distintos usuarios editores, **entonces** se permite la modificación colaborativa de un boletín.  <br>

**Método de Planning Poker** (Escala del 1 al 8): <br>
Estimación de tiempo: 5 <br>

Se ha elegido esta historia de usuario como la que presenta mayor prioridad, ya que consideramos la definición de roles como algo muy importante, pues es el paso base para realizar el resto de acciones.<br>

**Tareas:** Las tareas que conllevan a la implementación de esta HU son:
1. Crear una base de datos y adecuarla según los usuarios existentes.
* Tabla de usuarios (id, nombre, apellidos, correo, contraseña, fecha creación, rut, rol(FK a tabla_rol)).
* Tabla de roles (id, nombre, descripción).
2. Creación de login y registro (solo se registran como lectores, administradores son creados por nosotros)
* Sin recuperación de contraseña
* Registro como creación de cuenta con nombre, apellidos, correo, contraseña, rut. Rol por defecto en lector
3. Creación de modal o tabla para:
* Convertir un usuario registrado como lector en editor
* Convertir un usuario registrado como editor a administrador

Por el momento no se considera que se pueda solicitar el rol


## **HU_05: Aprobación de boletines**
**Como** administrador **quiero** poder aprobar o desaprobar boletines entregados, **para** evaluación por parte de los editores. <br>

**Criterios de aceptación:** <br>
CA1: **Dado** que un boletín fue aprobado, **cuando** un administrador lo aprueba, **entonces** queda habilitado para ser exportado o publicado. <br>
CA2: **Dado** que un boletín fue desaprobado, **cuando** un administrador entrega un feedback, **entonces** el boletín debe ser modificado y sujeto a evaluación de nuevo. <br>

**Método de Planning Poker** (Escala del 1 al 8): <br>
Estimación de tiempo: 3