# Ejercicio 2 – Path traversal: secuencias bloqueadas con ruta absoluta

## Objetivo
En este caso la aplicación intenta bloquear las secuencias de recorrido de carpetas. Vamos a observar cómo responde cuando se prueba una ruta absoluta dentro del laboratorio.

### 1. Entrar al laboratorio
Abrí **File path traversal, sequences blocked with absolute path bypass**. Dejá Burp Suite abierto junto con la página.

![Captura 1](Captura%201.png)

### 2. Encontrar la petición de la imagen
En el historial de Burp, buscá la solicitud que carga una imagen del catálogo. Seleccionala para revisar sus datos.

![Captura 2](Captura%202.png)

### 3. Enviarla a Repeater
Con clic derecho, mandá la solicitud a Repeater. Ahí se puede trabajar sobre una copia de la petición original.

![Captura 3](Captura%203.png)

### 4. Revisar la ruta
Ubicá el parámetro que contiene el nombre o la ruta del archivo. Seguí la prueba del laboratorio usando la ruta absoluta que corresponde al ejercicio y enviá la solicitud.

![Captura 4](Captura%204.png)
