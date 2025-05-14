## Pruebas `/login/`
**Caso 1: Login exitoso con credenciales válidas**

| Elemento         | Valor                                                        |
|------------------|--------------------------------------------------------------|
| Inputs           | `username=admin`<br>`password=admin123`                      |
| Salida esperada  | Redirección a `next` o `/dashboard/`<br>Código HTTP: `302`   |
| Contexto         | El usuario existe, la contraseña es correcta, está activo    |

**Caso 2: Login fallido con contraseña incorrecta**

| Elemento         | Valor                                                        |
|------------------|--------------------------------------------------------------|
| Inputs           | `username=admin`<br>`password=wrongpass`                     |
| Salida esperada  | Página de login se recarga con mensaje de error<br>Código HTTP: `200` |
| Contexto         | El usuario existe, pero la contraseña no coincide            |

**Caso 3: Login fallido por campo `username` vacío**

| Elemento         | Valor                                                        |
|------------------|--------------------------------------------------------------|
| Inputs           | `username=` (vacío)<br>`password=admin123`                   |
| Salida esperada  | Error de formulario: "Este campo es obligatorio."<br>Código HTTP: `200` |
| Contexto         | El campo obligatorio `username` no fue completado            |


## Pruebas `/login/`
**Caso 1: Acceso permitido a /usuarios/ como admin**

| Elemento         | Valor                                                        |
|------------------|--------------------------------------------------------------|
| Inputs           | Usuario autenticado con grupo `admin`                        |
| Salida esperada  | Renderiza template `manage_users.html`<br>Código HTTP: `200` |
| Contexto         | Usuario tiene permisos y está autenticado                    |

**Caso 2: Acceso denegado a /usuarios/ como no-admin**

| Elemento         | Valor                                                        |
|------------------|--------------------------------------------------------------|
| Inputs           | Usuario autenticado sin grupo `admin`                        |
| Salida esperada  | Redirección a `/dashboard/`<br>Código HTTP: `302`           |
| Contexto         | Usuario autenticado pero sin permisos suficientes            |

**Caso 3: Acceso denegado a /usuarios/ sin login**

| Elemento         | Valor                                                        |
|------------------|--------------------------------------------------------------|
| Inputs           | Petición no autenticada (no login)                           |
| Salida esperada  | Redirección a `/login/?next=/usuarios/`<br>Código HTTP: `302` |
| Contexto         | Usuario anónimo, no ha iniciado sesión                       |

