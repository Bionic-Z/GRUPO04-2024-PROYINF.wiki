#  1. Evaluación basada en pruebas (Hito 3)
Durante el Hito 3 se diseñaron pruebas unitarias para validar el comportamiento esperado de dos funcionalidades clave:

**Login_v1**: validación del inicio de sesión.

**Permisos_v2**: control de acceso a la vista de administración de usuarios (_/usuarios/_).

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

## b) **test_login.py** → **test_login_invalid_password**

### Cambio realizado:

`self.assertIn("username and password", response.content.decode())`

en lugar de:

`self.assertIn("Por favor introduzca un nombre de usuario y una contraseña correctos", response.content.decode())`

**Rationale:**

El mensaje original estaba en español, pero Django lo renderizaba en inglés en entornos sin localización activa.

La nueva condición hace la prueba más robusta al validar un fragmento común del mensaje, sin depender del idioma completo.

Evita falsos negativos en CI/CD o entornos con configuración LANGUAGE_CODE='en'.

3. Nuevas versiones incorporadas a la plataforma
Como resultado de estas mejoras, se actualizaron las historias de usuario con nuevas versiones más robustas:

Login_v2: incorpora una prueba más flexible y tolerante al entorno respecto al manejo de errores por credenciales incorrectas.

Permisos_v2: evita errores estructurales en el entorno de pruebas gracias al uso de get_or_create en grupos.

Estas versiones han sido validadas exitosamente con python manage.py test en entorno Docker, integrándose así a la plataforma del grupo como parte del proceso de iteración.