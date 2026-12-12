# Ejercicio 3: XSS reflejado en un atributo HTML

## Objetivo
La idea es ver qué pasa cuando los símbolos de ángulo están codificados, pero el valor ingresado igual termina dentro de un atributo HTML.

## Paso 1. Revisar el buscador y el campo
Abrimos el laboratorio y usamos el buscador. En este ejercicio no alcanza con intentar insertar una etiqueta completa, porque los signos `<` y `>` se convierten en texto.

![Captura 1: laboratorio resuelto y campo inspeccionado](Captura%201.png)

## Paso 2. Probar el contexto del atributo
Al inspeccionar el elemento se ve que el valor de búsqueda queda dentro del atributo `value` de un campo `input`. Por eso la prueba busca salir de ese atributo usando comillas y agregar un evento:

```text
" onmouseover=alert(1) x="
```

La parte importante es cerrar el valor actual con comillas y agregar el atributo `onmouseover`. El texto `x=` sirve para que el resto quede bien formado.
