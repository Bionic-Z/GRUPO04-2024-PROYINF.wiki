# Pruebas de Performance

## Prueba 1: Prueba de carga sobre el endpoint /dashboard/
* Petición HTTP: GET
* Cantidad de usuarios simulados: 5000
* Condición esperada: El sistema responde en menos de 1 segundo (1000 ms) para cada usuario.

**Análisis del resultado esperado:**

A pesar de que en general los resultados indican valores aceptables (menores a 1 segundo), no es posible decir que el sistema cumple con la condición esperada, ya que existen respuestas que superan el valor aceptado. Esto nos ayuda a concluir que logramos una prueba válida, con un amplio rango de resultados, es decir, hay que prestar atención a este endpoint, porque nos indica que hay pequeños defectos. 

Algunas razones por las que no se cumple siempre la condición esperada podrían relacionarse con una sobrecarga del servidor, o desincronización del endpoint.

### Ejecución:
<p align="center">
  <img src="https://github.com/user-attachments/assets/a4c3d172-eb82-4499-9427-ce0b2e7ab7b4" width="800" height="350"> <br>
  <img src="https://github.com/user-attachments/assets/1198e51c-6e8d-4dc3-8660-0083795df276" width="300" height="300">
</p>

> [!NOTE]
> Análisis más detallado y presentación de resultados de Prueba 1 en: `" loadtests/"`

## Prueba 2: Prueba de carga y funcionalidad sobre el endpoint /signup/ con registro correcto 
* Petición HTTP: POST
* Cantidad de usuarios simulados: 1000
* Condición esperada: El sistema responde en menos de 1 segundo (1000 ms) para cada usuario.

**Análisis del resultado esperado:**

Se concluye que el sistema no cumple con la condición esperada, esto quiere decir que el sistema responde en tiempos mayores a 1 segundo (1000 ms) para cada usuario. Incluso, el tiempo de respuesta máximo supera 1 minuto, lo que indica que la carga no se está manejando correctamente en el endpoint /signup/.

Esto puede deberse a distintas causas, entre ellas, es posible que la base de datos tenga problemas al registrar a tantos usuarios a la vez, o que haya problemas de sincronización.

Además, es posible confirmar que esta prueba es fallida, lo que significa que es exitosa, ya que pudimos notar un defecto en nuestro sistema.
> [!NOTE]
> Análisis más detallado y presentación de resultados de Prueba 2 en: `" loadtests/"`

## Prueba 3: Prueba de carga y funcionalidad sobre el endpoint /signup/ con registro incorrecto
* Petición HTTP: POST
* Cantidad de usuarios simulados: 1000
* Condición esperada: El sistema responde en menos de 1 segundo (1000 ms) para cada usuario.

**Análisis del resultado esperado:**

Es posible concluir que el sistema cumple con la condición esperada, y que responde a las peticiones erróneas de una forma rápida y estable. En otras palabras, se dice que esta prueba fue exitosa, y no detectó errores al registrarse incorrectamente. 

También, si comparamos con la prueba 2, podemos decir que una de las razones por las que el tiempo de respuesta de esta prueba es tan bajo es porque al registrarse incorrectamente no se debe realizar operaciones costosas, como inserciones en la base de datos. Asimismo, se puede notar que el problema con la prueba 2 no está en la validación de datos, ya que en esta prueba se realiza eficientemente, sino que el problema se encuentra en la parte de procesamiento.
> [!NOTE]
> Análisis más detallado y presentación de resultados de Prueba 3 en: `" loadtests/"`

