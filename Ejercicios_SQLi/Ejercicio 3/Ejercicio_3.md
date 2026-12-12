# Ejercicio 3 - Obtener el contenido de la base de datos (Oracle)

En este laboratorio se busca ir un poco más allá: no alcanza con identificar la base de datos, también hay que descubrir qué tablas y columnas existen para poder consultar la información que pide el ejercicio.

## Paso 1
Abrimos el laboratorio de Oracle y generamos una solicitud desde una categoría de la tienda.

![Captura 1](Captura%201.png)

## Paso 2
Interceptamos la petición con Burp Suite y la mandamos a Repeater para poder trabajar sobre el parámetro.

![Captura 2](Captura%202.png)

## Paso 3
Comprobamos que el parámetro sea vulnerable y analizamos la cantidad de columnas de la consulta original.

![Captura 3](Captura%203.png)

## Paso 4
Probamos cuáles de las columnas aceptan texto, porque las vamos a necesitar para mostrar los resultados.

![Captura 4](Captura%204.png)

## Paso 5
Como la base de datos es Oracle, consultamos las vistas del sistema que permiten listar los nombres de las tablas.

![Captura 5](Captura%205.png)

## Paso 6
Revisamos la respuesta y anotamos las tablas que parecen relacionadas con la información que buscamos.

![Captura 6](Captura%206.png)

## Paso 7
Después consultamos la estructura de la tabla elegida para conocer los nombres de sus columnas.

![Captura 7](Captura%207.png)

## Paso 8
Con los nombres identificados, preparamos una consulta que recupere los datos de esas columnas.

![Captura 8](Captura%208.png)

## Paso 9
Enviamos la consulta y revisamos si la respuesta contiene los registros que necesitamos.

![Captura 9](Captura%209.png)

## Paso 10
Si algún dato no aparece, comprobamos que los nombres y el orden de las columnas sean correctos.

![Captura 10](Captura%2010.png)

## Paso 11
Repetimos la prueba hasta obtener la información esperada en la respuesta.

![Captura 11](Captura%2011.png)

## Paso 12
Finalmente verificamos en el laboratorio que la actividad haya quedado resuelta.

![Captura 12](Captura%2012.png)

## Resultado
En este ejercicio primero tuvimos que conocer la estructura de la base de datos. Después de encontrar las tablas y columnas, fue posible buscar los registros.
