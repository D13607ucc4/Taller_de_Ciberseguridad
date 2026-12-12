# Ejercicio 2 - Consultar el tipo y la versión de la base de datos (MySQL)

Este ejercicio es parecido al anterior, pero ahora el laboratorio usa MySQL. Por eso hay que tener en cuenta que algunas funciones y formas de escribir las consultas cambian según la base de datos.

## Paso 1
Abrimos el laboratorio de MySQL y generamos una solicitud desde una categoría de la tienda.

![Captura 1](Captura%201.png)

## Paso 2
Buscamos la petición en el historial de Burp y la enviamos a Repeater para editarla sin tener que volver al navegador.

![Captura 2](Captura%202.png)

## Paso 3
Probamos el parámetro para comprobar que se puede alterar la consulta SQL. Comparamos la respuesta original con la respuesta modificada.

![Captura 3](Captura%203.png)

## Paso 4
Ahora averiguamos cuántas columnas devuelve la consulta. La cantidad tiene que coincidir para poder combinar resultados con UNION.

![Captura 4](Captura%204.png)

## Paso 5
Probamos las posiciones que pueden mostrar texto y revisamos cuál aparece en la respuesta de la página.

![Captura 5](Captura%205.png)

## Paso 6
Con esa posición lista, hacemos la consulta para obtener información del motor MySQL.

![Captura 6](Captura%206.png)

## Paso 7
Revisamos la respuesta y confirmamos que aparece la información de la base de datos.

![Captura 7](Captura%207.png)

## Paso 8
Si la respuesta no muestra lo esperado, volvemos a ajustar la consulta desde Repeater y la enviamos otra vez.

![Captura 8](Captura%208.png)

## Paso 9
Cuando ya tenemos el resultado correcto, dejamos la petición final preparada para repetir la prueba.

![Captura 9](Captura%209.png)

## Paso 10
Volvemos a la página del laboratorio y comprobamos que aparezca el aviso de ejercicio resuelto.

![Captura 10](Captura%2010.png)

## Resultado
El procedimiento es parecido al del ejercicio anterior, pero hay que usar las funciones de MySQL. No todos los motores de base de datos trabajan igual.
