# Ejercicio 1 – Path traversal: caso simple

## Objetivo
En este ejercicio vamos a ver si una página permite acceder a un archivo que no debería estar disponible desde la web.

### 1. Abrir el laboratorio
Entrá al laboratorio de **File path traversal, simple case** y dejá Burp Suite abierto para poder revisar las solicitudes.

![Captura 1](Captura%201.png)

### 2. Buscar la solicitud
Con la página abierta, revisá el historial de Burp y ubicá la solicitud que carga la imagen de un producto. Esa es la que vamos a analizar.

![Captura 2](Captura%202.png)

### 3. Mandarla a Repeater
Hacé clic derecho sobre la solicitud y elegí enviarla a Repeater. Así podemos probar cambios sin tener que volver a cargar toda la página.

![Captura 3](Captura%203.png)

### 4. Probar el parámetro
Revisá el parámetro que indica qué archivo se tiene que cargar. En el laboratorio, probá el recorrido de directorios indicado para este ejercicio y enviá la solicitud.

![Captura 4](Captura%204.png)

### 5. Comprobar el resultado
Volvé a mirar la página del laboratorio. Si aparece el mensaje de que está resuelto, significa que la prueba funcionó.

![Captura 5](Captura%205.png)
