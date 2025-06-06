# 1. Evaluación basada en pruebas (Hito 3)
Durante el Hito 3 se diseñaron pruebas unitarias para validar el comportamiento esperado de dos funcionalidades clave:

**Login**: validación del inicio de sesión.

**Permisos**: control de acceso a la vista de administración de usuarios (_/usuarios/_).

Las pruebas fueron funcionales, pero presentaron fallos o limitaciones al ejecutarse en entornos con datos persistentes o con mensajes de error localizados, lo que motivó ajustes para asegurar su estabilidad.

# 2. Modificaciones de artefactos y código
## a) **test_manage_users.py**
### Cambio realizado:

`cls.admin_group, _ = Group.objects.get_or_create(name="admin")`

en lugar de:

`cls.admin_group = Group.objects.create(name="admin")`


**Rationale:**

Evita el error de clave duplicada al intentar crear un grupo "admin" que ya existe.

Permite ejecutar pruebas de forma segura en bases de datos que conservan datos entre ejecuciones.

Mejora la estabilidad del entorno de testing.

## b) **test_login.py** 

### Cambio realizado:

`self.assertIn("username and password", response.content.decode())`

en lugar de:

`self.assertIn("Por favor introduzca un nombre de usuario y una contraseña correctos", response.content.decode())`

**Rationale:**

El mensaje original estaba en español, pero Django lo renderizaba en inglés en entornos sin localización activa.

La nueva condición hace la prueba más robusta al validar un fragmento común del mensaje, sin depender del idioma completo.

Evita falsos negativos en CI/CD o entornos con configuración LANGUAGE_CODE='en'.

## Nuevo Test:
![image](https://github.com/user-attachments/assets/e2d9c868-0b26-4f06-b838-fa1651d1ade2)
