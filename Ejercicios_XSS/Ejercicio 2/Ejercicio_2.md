# Ejercicio 2: XSS almacenado en HTML sin codificación

## Objetivo
En este caso probamos si un comentario puede guardar código y ejecutarlo cuando alguien vuelve a ver la publicación.

## Paso 1. Abrir los comentarios
Entramos al blog del laboratorio y bajamos hasta la parte para dejar un comentario. Completamos los datos necesarios para poder enviarlo.

![Captura 1: formulario de comentario](Captura%201.png)

## Paso 2. Interceptar el envío
Con Burp Suite interceptamos la petición que se genera al publicar el comentario. La mandamos a **Repeater** para poder revisar y modificar el contenido antes de enviarlo.

![Captura 2: enviar la petición a Repeater](Captura%202.png)

## Paso 3. Probar el contenido del comentario
En el campo del comentario colocamos esta prueba:

```html
<script>alert(1)</script>
```

Luego enviamos la petición. La idea es comprobar si el sitio guarda el texto tal cual, sin neutralizar las etiquetas.

![Captura 3: comentario modificado en Repeater](Captura%203.png)

## Paso 4. Verificar el resultado
Regresamos al navegador. El laboratorio muestra el mensaje de que se resolvió y confirma que el comentario fue enviado.

![Captura 4: confirmación del laboratorio](Captura%204.png)
