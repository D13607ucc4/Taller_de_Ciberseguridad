# Ejercicio 5: DOM XSS en jQuery usando `location.search`

## Objetivo
En este ejercicio hay que revisar cómo la página usa los parámetros de la URL. El problema aparece porque un valor de la dirección termina dentro del atributo `href` de un enlace.

## Paso 1. Abrir el laboratorio
Entramos al laboratorio y vemos la página principal del blog. Desde la navegación abrimos **Submit feedback**.

![Captura 1: página principal del laboratorio](Captura%201.png)

## Paso 2. Revisar la página de feedback
Se abre el formulario para enviar comentarios. En esta página también aparece un enlace **Back** para volver a la página anterior.

![Captura 2: página Submit feedback](Captura%202.png)

## Paso 3. Inspeccionar el enlace Back
Abrimos las herramientas de desarrollador del navegador y seleccionamos el enlace **Back**. En el HTML se observa que tiene el identificador `backLink` y que su `href` se arma usando un parámetro de la URL.

En la barra de direcciones se ve el parámetro `returnPath`, que es el valor que vamos a revisar.

![Captura 3: parámetro returnPath y enlace inspeccionado](Captura%203.png)

## Paso 4. Probar el valor en el parámetro
Modificamos el parámetro `returnPath` para que tenga este valor de prueba:

```text
javascript:alert(document.cookie)
```

La dirección queda con el parámetro `returnPath` apuntando a ese valor. Al cargar la página, el enlace **Back** recibe ese contenido en su atributo `href`.

![Captura 4: parámetro modificado y laboratorio resuelto](Captura%204.png)

