# Ejercicio 3: SSRF con una lista de bloqueo

## Objetivo
En este laboratorio el sitio intenta bloquear direcciones internas. La idea es revisar cómo valida la URL y comprobar si una representación alternativa de la dirección puede evitar ese filtro.

## Paso 1. Capturar la petición
Abrimos un producto y usamos **Check stock**. Interceptamos la petición `POST /product/stock` con Burp y la mandamos a Repeater.

![Captura 1: producto y petición inicial](Captura%201.png)

## Paso 2. Revisar el parámetro
En Repeater ubicamos `stockApi`, que es el valor que indica a qué dirección se conecta el servidor. Probamos la petición para entender cómo responde el filtro.

![Captura 2: petición en Repeater](Captura%202.png)

## Paso 3. Preparar una representación alternativa
Usamos Decoder para observar cómo se pueden representar los caracteres de la ruta de otra manera. En la captura se ven las distintas capas de codificación que se prueban.

![Captura 3: pruebas en Decoder](Captura%203.png)

## Paso 4. Modificar la URL de destino
En el laboratorio se utiliza `127.1` como representación alternativa de loopback y se codifica la palabra `admin` en el parámetro. La petición queda con este valor:

```text
stockApi=http://127.1/%25%36%31%25%36%34%25%36%39%25%36%65
```

La enviamos desde Repeater y revisamos la respuesta.

![Captura 4: petición modificada y respuesta](Captura%204.png)

## Paso 5. Verificar el acceso
La respuesta contiene el panel interno y la lista de usuarios, lo que indica que se pudo llegar a la ruta de administración.

![Captura 5: comprobación de la respuesta](Captura%205.png)

## Paso 6. Confirmar que se resolvió
Volvemos a la página del laboratorio y comprobamos que aparece el mensaje de ejercicio resuelto.

![Captura 6: laboratorio resuelto](Captura%206.png)

## Resultado
El filtro no contemplaba todas las formas posibles de escribir la dirección local ni la ruta. Por eso la validación pudo evitarse en este laboratorio. La prueba se hizo solamente en el entorno de práctica.
