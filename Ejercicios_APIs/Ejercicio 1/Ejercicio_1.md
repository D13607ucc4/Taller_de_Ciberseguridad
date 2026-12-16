# Ejercicio 1: Explotar un endpoint de API usando su documentación

## Objetivo
En este laboratorio vamos a revisar la documentación de una API y usar uno de los endpoints que aparecen ahí para eliminar al usuario indicado por el ejercicio.

## Paso 1. Entrar a la tienda
Primero abrimos el laboratorio y vemos la página principal de la tienda. Desde ahí vamos a iniciar sesión para poder acceder a las funciones de la API.

![Captura 1: página principal de la tienda](Captura%201.png)

## Paso 2. Iniciar sesión
Entramos en **My account** y completamos el formulario con el usuario `wiener` y la contraseña `peter`. Después presionamos **Log in**.

![Captura 2: formulario de inicio de sesión](Captura%202.png)

## Paso 3. Completar los datos
Escribimos las credenciales en los campos correspondientes y entramos a la cuenta. Esto nos permite seguir revisando las opciones disponibles en el laboratorio.

![Captura 3: credenciales ingresadas](Captura%203.png)

## Paso 4. Abrir la documentación de la API
Accedemos a la ruta `/api/` del sitio. Ahí aparece la documentación REST y podemos ver los métodos que acepta cada endpoint.

![Captura 4: documentación REST de la API](Captura%204.png)

## Paso 5. Revisar el endpoint DELETE
En la documentación vemos que existe el método `DELETE` para `/user/{username}`. También aparece que no necesita parámetros en el cuerpo, porque el nombre del usuario va directamente en la ruta.

En este caso, el objetivo del laboratorio es eliminar al usuario `carlos`.

![Captura 5: formulario DELETE para el usuario](Captura%205.png)

## Paso 6. Interceptar la petición
Cuando se genera la petición DELETE, Burp Suite la captura. Hacemos clic derecho sobre ella y elegimos **Send to Repeater** para poder revisarla y enviarla desde esa herramienta.

![Captura 6: enviar la petición a Repeater](Captura%206.png)

## Paso 7. Revisar la respuesta
En Repeater se ve la petición `DELETE /api/user/carlos`. Al enviarla, el servidor responde con un mensaje que indica que el usuario fue eliminado.

![Captura 7: respuesta de la petición DELETE](Captura%207.png)

## Paso 8. Confirmar el resultado
Volvemos al navegador y comprobamos que el laboratorio aparece como **Solved**. Eso confirma que el endpoint funcionó como esperábamos.

![Captura 8: laboratorio resuelto](Captura%208.png)

