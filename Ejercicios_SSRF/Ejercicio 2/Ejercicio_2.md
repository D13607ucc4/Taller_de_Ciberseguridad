# Ejercicio 2: SSRF contra otro sistema del entorno interno

## Objetivo
En este ejercicio hay que encontrar qué dirección interna utiliza el servicio de stock y después comprobar si desde ahí se puede llegar al panel de administración.

## Paso 1. Capturar la consulta de stock
Abrimos un producto, pulsamos **Check stock** y buscamos en Burp la petición `POST /product/stock`. La mandamos a Repeater para poder modificar el parámetro `stockApi`.

![Captura 1: petición inicial](Captura%201.png)

## Paso 2. Probar una dirección interna
Empezamos probando una dirección privada de la red, como `192.168.0.1:8080`. La respuesta indica que falta un parámetro, así que todavía no encontramos el servicio correcto.

![Captura 2: primera prueba](Captura%202.png)

## Paso 3. Ajustar el formato de la dirección
Probamos la dirección con el formato que espera el parámetro `stockApi`. Si la conexión no funciona, la respuesta permite distinguir que esa dirección no corresponde al servicio buscado.

![Captura 3: otra prueba de dirección](Captura%203.png)

## Paso 4. Preparar una búsqueda con Intruder
Como no sabemos cuál es la IP exacta, usamos Intruder para probar distintos valores del último número de la dirección. Marcamos esa parte como posición de payload.

![Captura 4: preparar la petición](Captura%204.png)

## Paso 5. Configurar los valores
Elegimos el tipo de payload **Numbers** y configuramos una secuencia del 1 al 255, avanzando de uno en uno.

![Captura 5: configuración del payload](Captura%205.png)

## Paso 6. Lanzar la búsqueda
Ejecutamos el ataque dentro del laboratorio y comparamos los códigos y tamaños de las respuestas para detectar cuál se comporta diferente.

![Captura 6: petición lista para Intruder](Captura%206.png)

![Captura 7: posiciones de Intruder](Captura%207.png)

![Captura 8: configuración de posiciones](Captura%208.png)

![Captura 9: rango numérico](Captura%209.png)

![Captura 10: resultados de Intruder](Captura%2010.png)

## Paso 7. Probar el servidor encontrado
Con el resultado que se distingue en la búsqueda, usamos la dirección interna `192.168.0.146:6060` y consultamos su ruta `/admin`.

![Captura 11: nueva petición](Captura%2011.png)

![Captura 12: petición al servidor interno](Captura%2012.png)

![Captura 13: dirección interna y ruta de administración](Captura%2013.png)

## Paso 8. Comprobar la respuesta final
La respuesta muestra el panel de administración y el laboratorio queda resuelto.

![Captura 14: respuesta del panel](Captura%2014.png)

![Captura 15: laboratorio resuelto](Captura%2015.png)

