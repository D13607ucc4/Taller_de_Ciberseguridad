# Ejercicio 3 – Path traversal: secuencias eliminadas de forma no recursiva

## Objetivo
Este ejercicio muestra qué puede pasar cuando una aplicación elimina una secuencia sospechosa una sola vez, pero no vuelve a revisar el texto que queda.

### 1. Abrir el laboratorio
Entrá a **File path traversal, sequences stripped non-recursively** y mantené Burp Suite abierto.

![Captura 1](Captura%201.png)

### 2. Identificar la solicitud
En el historial de Burp, buscá la petición que se genera al cargar una imagen del catálogo. Seleccionala.

![Captura 2](Captura%202.png)

### 3. Pasarla a Repeater
Mandá la solicitud a Repeater para poder modificarla y repetir la prueba desde el mismo lugar.

![Captura 3](Captura%203.png)

### 4. Hacer la prueba del laboratorio
Buscá el parámetro que contiene la ruta del archivo. Aplicá la variante de recorrido que plantea este laboratorio, teniendo en cuenta que el filtro elimina las secuencias de forma no recursiva, y enviá la petición.

![Captura 4](Captura%204.png)
