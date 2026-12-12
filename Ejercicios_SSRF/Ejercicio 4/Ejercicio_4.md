# Ejercicio 4: SSRF mediante una redirección abierta

## Objetivo
La idea es encontrar una redirección dentro del sitio y comprobar si se puede aprovechar para que el servidor termine consultando una dirección interna.

## Paso 1. Capturar una petición del producto
Abrimos el producto del laboratorio y activamos "Check stock". Con Burp localizamos la petición `POST /product/stock` y la mandamos a Repeater.

![Captura 1: producto y petición inicial](Captura%201.png)

## Paso 2. Revisar el funcionamiento normal
Observamos la petición y la respuesta para identificar cómo se envía el valor `stockApi` y qué ruta utiliza la aplicación.

![Captura 2: revisión de la petición](Captura%202.png)

## Paso 3. Identificar la redirección
En las pruebas se identifica la ruta `/product/nextProduct`, que recibe un parámetro `path`. Ese parámetro permite indicar a qué dirección redirige.

![Captura 3: petición de prueba](Captura%203.png)

## Paso 4. Usar la redirección como destino
En Repeater se prepara una petición a `/product/nextProduct` con el destino interno del laboratorio:

```text
/product/nextProduct?currentProductId=2&path=http://192.168.0.12:8080/admin
```

La respuesta muestra un `302 Found` y una cabecera `Location` con esa dirección. Así confirmamos que la redirección funciona.

![Captura 4: respuesta 302 y Location](Captura%204.png)

## Paso 5. Encadenar la redirección con la consulta de stock
Volvemos a la petición `POST /product/stock` y colocamos la ruta de redirección dentro de `stockApi`. En este caso también se agrega la ruta para eliminar al usuario `carlos` en el panel del laboratorio.

```text
stockApi=/product/nextProduct?currentProductId=1%26path=http://192.168.0.12:8080/admin/delete?username=carlos
```

Enviamos la petición y revisamos la respuesta.

![Captura 5: petición encadenada y respuesta](Captura%205.png)

## Paso 6. Comprobar el resultado
La respuesta indica que el usuario fue eliminado y el laboratorio aparece como resuelto.

![Captura 6: laboratorio resuelto](Captura%206.png)

