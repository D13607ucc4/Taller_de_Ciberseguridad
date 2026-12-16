# Ejercicio 2 – Blind OS command injection con demora

## Objetivo
En este ejercicio no se ve directamente el resultado del comando en la página. Por eso se observa si la respuesta tarda más de lo normal.

## Paso a paso

### 1. Entrar al laboratorio
Abrí **Blind OS command injection with time delays**. La página tiene un formulario para enviar comentarios y Burp queda abierto para capturar la solicitud.

![Captura 1](Captura%201.png)

### 2. Completar y enviar el formulario
Ingresá los datos de prueba en el formulario y enviá el comentario. No hace falta que la página muestre un resultado especial: lo importante es capturar la petición que se genera.

![Captura 2](Captura%202.png)

### 3. Mandar la petición a Repeater
En Burp, buscá la solicitud del formulario y enviála a Repeater. Así se puede repetir la misma petición y comparar cuánto demora en responder.

![Captura 3](Captura%203.png)

### 4. Revisar los parámetros
Observá el cuerpo de la solicitud y ubicá el dato que se envía desde el formulario. En esta parte se prepara la prueba controlada y se vuelve a enviar la petición.

![Captura 4](Captura%204.png)

### 5. Comparar el tiempo de respuesta
Repetí la solicitud y mirá el tiempo que indica Burp. En una prueba de este tipo, una demora distinta a la habitual puede ser una señal de que el servidor procesó la entrada de una forma inesperada.

![Captura 5](Captura%205.png)

### 6. Verificar que el laboratorio quedó resuelto
Al completar la prueba, la página muestra el mensaje de laboratorio resuelto. Eso indica que se detectó el comportamiento esperado.

![Captura 6](Captura%206.png)

