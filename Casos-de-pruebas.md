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

## Pruebas `/login/usuarios`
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


## Ejecución
![image](https://github.com/user-attachments/assets/3bae1dc7-a8e3-47b6-9070-7d1973e03ddf)

