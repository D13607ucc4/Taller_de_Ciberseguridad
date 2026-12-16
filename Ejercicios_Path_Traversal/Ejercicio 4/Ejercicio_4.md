# Ejercicio 4 – Path traversal: secuencias eliminadas con doble decodificación URL

## Objetivo
En este laboratorio se prueba un filtro que elimina secuencias de recorrido, pero que puede comportarse distinto cuando la entrada está codificada en URL.

### 1. Abrir el laboratorio
Entrá a **File path traversal, sequences stripped with superfluous URL-decode**. También vamos a usar Burp Suite para revisar la petición.

![Captura 1](Captura%201.png)

### 2. Ubicar la solicitud
En el historial de Burp, seleccioná la petición que carga una imagen del sitio. Revisá el parámetro que indica el archivo.

![Captura 2](Captura%202.png)

### 3. Enviar a Repeater
Mandá esa petición a Repeater. De esa forma podemos modificar el valor del parámetro y comparar las respuestas.

![Captura 3](Captura%203.png)

### 4. Revisar la codificación
En esta práctica hay que prestar atención a cómo se codifica y se decodifica la ruta. Usá la variante de codificación indicada por el laboratorio y enviá la solicitud para observar qué devuelve.

![Captura 4](Captura%204.png)

### 5. Confirmar que se resolvió
Cuando la aplicación acepta la prueba, el laboratorio muestra el aviso de que fue resuelto.

![Captura 5](Captura%205.png)
