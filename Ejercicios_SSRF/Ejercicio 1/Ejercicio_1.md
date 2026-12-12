# Ejercicio 1: SSRF básico contra el servidor local

## Objetivo
La idea es usar la función que consulta el stock para ver si también puede acceder a una dirección interna del propio servidor.

## Paso 1. Entrar al laboratorio
Abrimos el producto y probamos la opción **Check stock**. Con Burp Suite activado, buscamos la petición que se manda al consultar el stock.

![Captura 1: página del laboratorio](Captura%201.png)

## Paso 2. Ver qué pasa al entrar al panel de administración
Probamos la ruta `/admin` directamente desde el navegador. El sitio muestra que esa parte solo está disponible para usuarios administradores o si se entra desde loopback.

![Captura 2: acceso directo bloqueado](Captura%202.png)

## Paso 3. Revisar la petición del stock
Volvemos al producto y mandamos la petición `POST /product/stock` a Repeater. Ahí vemos el parámetro `stockApi`, que contiene la dirección que consulta el servidor.

![Captura 3: petición de consulta de stock](Captura%203.png)

## Paso 4. Cambiar la dirección que consulta el servidor
Modificamos `stockApi` para que apunte a la ruta local `/admin`, usando `http://localhost/admin`. Después enviamos la petición.

![Captura 4: edición de stockApi](Captura%204.png)

## Paso 5. Revisar la respuesta
La respuesta devuelve el contenido del panel de administración y aparecen las opciones para administrar usuarios. Esto muestra que el servidor hizo la consulta interna por nosotros.

![Captura 5: respuesta del servidor](Captura%205.png)

## Paso 6. Confirmar el resultado
En las capturas siguientes se ve la respuesta con la información del panel y el laboratorio marcado como resuelto.

![Captura 6: contenido del panel](Captura%206.png)

![Captura 7: laboratorio resuelto](Captura%207.png)

