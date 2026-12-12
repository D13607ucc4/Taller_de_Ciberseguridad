# Ejercicio 1 - Consultar el tipo y la versión de la base de datos (Oracle)

En este ejercicio la idea es aprovechar una inyección SQL para averiguar qué tipo de base de datos usa la página y qué versión tiene. Todo se hace dentro del laboratorio de práctica de PortSwigger.

## Paso 1
Entramos al laboratorio de PortSwigger y abrimos la tienda. Elegimos una categoría para generar una solicitud que podamos analizar.

![Captura 1](Captura%201.png)

## Paso 2
En Burp Suite vamos a Proxy > HTTP history, buscamos la solicitud del filtro y la mandamos a Repeater.

![Captura 2](Captura%202.png)

## Paso 3
En Repeater revisamos el parámetro de categoría. Hacemos una primera prueba para ver si podemos modificar la consulta que recibe el servidor.

![Captura 3](Captura%203.png)

## Paso 4
Probamos la estructura de la consulta y averiguamos cuántas columnas devuelve. Esto nos sirve para que una consulta UNION sea compatible.

![Captura 4](Captura%204.png)

## Paso 5
Después probamos qué columna permite mostrar texto en la página. Miramos la respuesta para saber si la prueba funcionó.

![Captura 5](Captura%205.png)

## Paso 6
Con la columna identificada, usamos una consulta propia de Oracle para pedir el tipo y la versión de la base de datos. La confirmación aparece en el laboratorio.

![Captura 6](Captura%206.png)

## Resultado
La clave fue probar cada parte por separado: primero la vulnerabilidad, después las columnas y al final la consulta de Oracle. Así se puede entender de dónde sale el resultado.
