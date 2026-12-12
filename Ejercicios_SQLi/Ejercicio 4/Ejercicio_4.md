# Ejercicio 4 - Inyección SQL basada en errores visibles

En este caso el sitio muestra mensajes de error cuando la consulta SQL no se puede ejecutar. Esos errores pueden dar pistas sobre cómo está funcionando la consulta y ayudar a encontrar una forma de aprovechar la vulnerabilidad.

## Paso 1
Abrimos el laboratorio de inyección SQL basada en errores y generamos una solicitud desde el sitio.

![Captura 1](Captura%201.png)

## Paso 2
En Burp Suite buscamos la petición y la enviamos a Repeater para poder cambiar los valores.

![Captura 2](Captura%202.png)

## Paso 3
Probamos una entrada que provoque una respuesta distinta y observamos si el servidor muestra un error relacionado con SQL.

![Captura 3](Captura%203.png)

## Paso 4
Leemos el mensaje de error con atención, porque puede dar información sobre la consulta que ejecuta la aplicación.

![Captura 4](Captura%204.png)

## Paso 5
Modificamos la entrada de a poco y comparamos los mensajes para entender qué está aceptando el servidor.

![Captura 5](Captura%205.png)

## Paso 6
Usamos la información que aparece en los errores para preparar una prueba que permita acceder a la cuenta solicitada.

![Captura 6](Captura%206.png)

## Paso 7
Volvemos a enviar la petición y comprobamos el resultado en el navegador.

![Captura 7](Captura%207.png)

## Paso 8
En la página de inicio de sesión se ve el acceso con el usuario administrador.

![Captura 8](Captura%208.png)

## Paso 9
Entramos a la sección de cuenta y verificamos que se haya iniciado sesión correctamente.

![Captura 9](Captura%209.png)

## Paso 10
Por último comprobamos que PortSwigger muestre el mensaje de laboratorio resuelto.

![Captura 10](Captura%2010.png)

## Resultado
Los errores pueden revelar información que normalmente no debería mostrarse. Por eso la aplicación tendría que manejar los errores sin exponer detalles internos.
