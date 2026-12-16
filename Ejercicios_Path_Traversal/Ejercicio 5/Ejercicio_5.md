# Ejercicio 5 – Path traversal: validación del comienzo de la ruta

## Objetivo
En este caso la aplicación comprueba que la ruta empiece con una carpeta determinada. Vamos a revisar si esa validación alcanza para impedir que se salga de la ubicación permitida.

### 1. Entrar al laboratorio
Abrí **File path traversal, validation of start of path** y dejá Burp Suite abierto.

![Captura 1](Captura%201.png)

### 2. Encontrar la solicitud
En el historial de Burp, ubicá la petición que carga una imagen del catálogo. Seleccionala para ver el contenido.

![Captura 2](Captura%202.png)

### 3. Mandarla a Repeater
Hacé clic derecho y enviá la solicitud a Repeater. Ahí vamos a poder cambiar el valor del parámetro sin repetir todos los pasos de la página.

![Captura 3](Captura%203.png)

### 4. Revisar la validación
Identificá la parte de la ruta que la aplicación espera encontrar al principio. Después, realizá la prueba prevista para este laboratorio y enviá la petición para comprobar cómo responde.

![Captura 4](Captura%204.png)
