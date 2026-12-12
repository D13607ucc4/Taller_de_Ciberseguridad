# Ejercicio 1: XSS reflejado en HTML sin codificación

## Objetivo
La idea es comprobar si el buscador muestra lo que escribimos sin filtrar código HTML o JavaScript.

## Paso 1. Abrir el laboratorio y probar el buscador
Entramos al laboratorio de Web Security Academy y usamos el buscador del blog. Hacemos una búsqueda normal para generar una petición que podamos revisar.

![Captura 1: buscador y Burp Suite](Captura%201.png)

## Paso 2. Mandar la petición a Repeater
Con Burp Suite, interceptamos la petición del buscador. Hacemos clic derecho sobre ella y elegimos **Send to Repeater**, así podemos modificarla y enviarla de nuevo.

![Captura 2: enviar a Repeater](Captura%202.png)

## Paso 3. Cambiar el valor de búsqueda
En Repeater cambiamos el texto del parámetro `search` por una prueba de JavaScript:

```html
<Script>alert(1)</Script>
```

Después presionamos **Send** y revisamos la respuesta. En este laboratorio el contenido se refleja sin codificarse, por eso se interpreta como código.

![Captura 3: petición modificada](Captura%203.png)

## Paso 4. Comprobar que se resolvió
Volvemos al navegador y verificamos que el laboratorio aparece como **Solved**. Eso confirma que la prueba funcionó.

![Captura 4: laboratorio resuelto](Captura%204.png)
