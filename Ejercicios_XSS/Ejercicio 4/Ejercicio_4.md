# Ejercicio 4: Stored XSS en un enlace (anchor)

## Objetivo
La idea es aprovechar el campo **Website** de los comentarios para comprobar si el sitio guarda un enlace sin revisar bien su contenido.

## Paso 1. Entrar a una publicación
Abrimos el blog del laboratorio y entramos a una de las publicaciones. Bajamos hasta la parte de los comentarios.

![Captura 1: publicación del blog](Captura%201.png)

## Paso 2. Revisar el formulario
En la parte de abajo aparece el formulario para dejar un comentario. Tiene campos para el comentario, nombre, correo y sitio web.

![Captura 2: formulario de comentarios](Captura%202.png)

## Paso 3. Completar los datos
Escribimos un comentario y completamos el nombre y el correo. En el campo **Website** colocamos esta prueba:

```text
javascript:alert("hacked by zeyad")
```

Después enviamos el comentario con **Post Comment**.

![Captura 3: datos ingresados en el formulario](Captura%203.png)

## Paso 4. Verificar que el comentario quedó guardado
Al volver a la publicación aparece el comentario que enviamos. Esto confirma que el sitio aceptó los datos.

![Captura 4: comentario publicado](Captura%204.png)

## Paso 5. Inspeccionar el nombre del autor
Hacemos clic derecho sobre el nombre del autor y elegimos **Inspect**. En las herramientas del navegador se puede ver que el nombre está dentro de un enlace (`a`) y que su atributo `href` contiene el valor que pusimos en Website.

![Captura 5: opción Inspect sobre el autor](Captura%205.png)

## Paso 6. Comprobar el enlace
En el inspector se ve el atributo `href` con el valor `javascript:alert(...)`. Eso muestra que el sitio guardó el contenido como destino del enlace, en vez de tratarlo como texto común.

![Captura 6: enlace inspeccionado](Captura%206.png)

## Paso 7. Revisar el enlace guardado
La siguiente captura permite ver el mismo elemento del comentario y su atributo `href`. La vulnerabilidad está en que ese valor se puede interpretar como JavaScript al activar el enlace.

![Captura 7: atributo href del comentario](Captura%207.png)


## Paso 8. Confirmar que se resolvió
Finalmente, el laboratorio muestra el mensaje **Congratulations, you solved the lab!**.

![Captura 8: laboratorio resuelto](Captura%209.png)


