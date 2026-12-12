# Ejercicio 5 - Evadir un filtro mediante codificación XML

Este laboratorio trabaja con una funcionalidad que recibe datos en formato XML. El objetivo es comprobar que un filtro puede no reconocer una entrada peligrosa si se representa usando una codificación diferente.

## Paso 1
Abrimos el laboratorio de PortSwigger que trabaja con un filtro y una entrada XML.

![Captura 1](Captura%201.png)

## Paso 2
Entramos a un producto y generamos una solicitud para poder observar cómo se envían los datos.

![Captura 2](Captura%202.png)

## Paso 3
Interceptamos la petición con Burp Suite y la enviamos a Repeater.

![Captura 3](Captura%203.png)

## Paso 4
Revisamos el cuerpo de la solicitud y ubicamos el dato XML que utiliza la aplicación.

![Captura 4](Captura%204.png)

## Paso 5
Probamos primero con una entrada normal para tener una respuesta de referencia.

![Captura 5](Captura%205.png)

## Paso 6
Después analizamos qué caracteres o palabras parece bloquear el filtro.

![Captura 6](Captura%206.png)

## Paso 7
Estudiamos cómo se representan caracteres especiales usando codificación XML.

![Captura 7](Captura%207.png)

## Paso 8
Preparamos una prueba con la representación codificada y la enviamos desde Repeater.

![Captura 8](Captura%208.png)

## Paso 9
Comparamos la respuesta nueva con la anterior para comprobar si el filtro la procesa de otra manera.

![Captura 9](Captura%209.png)

## Paso 10
Seguimos ajustando la solicitud hasta conseguir el comportamiento que pide el laboratorio.

![Captura 10](Captura%2010.png)

## Paso 11
Usamos el resultado de la prueba para completar el acceso solicitado en el ejercicio.

![Captura 11](Captura%2011.png)

## Paso 12
En el navegador ingresamos con el usuario administrador y revisamos que se abra la página de cuenta.

![Captura 12](Captura%2012.png)

## Paso 13
Finalmente verificamos que PortSwigger indique que el laboratorio fue resuelto.

![Captura 13](Captura%2013.png)

## Resultado
La práctica muestra que un filtro puede fallar si solo busca ciertas palabras. La aplicación debería validar los datos después de interpretarlos y antes de usarlos.
