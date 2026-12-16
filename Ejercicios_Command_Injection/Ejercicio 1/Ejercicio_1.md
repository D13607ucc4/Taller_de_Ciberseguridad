# Ejercicio 1 – OS command injection (caso simple)

## Objetivo
La idea es revisar cómo una entrada de una página puede terminar llegando a un comando del sistema. Todo se hace dentro del laboratorio de Web Security Academy.

## Paso a paso

### 1. Abrir el laboratorio
Entrá al laboratorio **OS command injection, simple case** y esperá a que cargue la página. En la otra ventana se ve Burp Suite preparado para interceptar las solicitudes.

![Captura 1](Captura%201.png)

### 2. Preparar la solicitud
Con Burp activo, hacé la acción de la página que genera la solicitud y revisá qué datos se están enviando. La idea es ubicar el parámetro que después se va a probar.

![Captura 2](Captura%202.png)

### 3. Revisar y modificar la petición
Mandá la solicitud a la herramienta de repetición de Burp. Ahí podés cambiar el valor del parámetro y volver a enviar la petición para observar qué respuesta devuelve el laboratorio.

![Captura 3](Captura%203.png)

### 4. Confirmar el resultado
Cuando el laboratorio reconoce la prueba, aparece el aviso de que fue resuelto. Eso confirma que la entrada permitía influir en la ejecución del comando.

![Captura 4](Captura%204.png)

