# Ejercicio 3 – Blind OS command injection con redirección de salida

## Objetivo
En este laboratorio la salida del comando no se muestra en la página. La práctica consiste en observar la solicitud y el comportamiento de la respuesta usando Burp Suite.

## Paso a paso

### 1. Abrir el laboratorio
Entrá a **Blind OS command injection with output redirection**. Se ve una tienda de prueba y el acceso al formulario para enviar comentarios.

![Captura 1](Captura%201.png)

### 2. Preparar el formulario
Abrí **Submit feedback**, completá los campos de prueba y enviá el formulario. Burp permite capturar la petición que se genera.

![Captura 2](Captura%202.png)

### 3. Interceptar la solicitud
Buscá en Burp la petición correspondiente al envío del formulario. Revisá sus datos para reconocer qué parámetros se mandaron.

![Captura 3](Captura%203.png)

### 4. Enviar la petición a Repeater
Mandá esa solicitud a Repeater. Desde ahí se puede modificar y reenviar sin tener que completar el formulario cada vez.

![Captura 4](Captura%204.png)

### 5. Revisar la respuesta
Volvé a enviar la petición y observá la respuesta que devuelve el servidor. En este ejercicio la salida no se muestra directamente en la página, así que hay que prestar atención a cómo se procesa la solicitud.

![Captura 5](Captura%205.png)

### 6. Observar el comportamiento de la página
Volvé a la tienda y revisá cómo queda cargada después de la petición. Las capturas muestran cambios en el contenido y las solicitudes que genera la página.

![Captura 6](Captura%206.png)

### 7. Revisar la solicitud en detalle
En Burp, inspeccioná la petición y sus parámetros. Esta revisión ayuda a entender qué dato se está usando en la prueba.

![Captura 7](Captura%207.png)

### 8. Volver a comprobar el resultado
Repetí la solicitud y compará la respuesta con la anterior. La idea es verificar que el comportamiento observado se mantiene.

![Captura 8](Captura%208.png)

### 9. Confirmar el cambio en el laboratorio
La página muestra el aviso de que el laboratorio fue resuelto. Esto confirma que se completó la práctica.

![Captura 9](Captura%209.png)

### 10. Captura final
Esta última imagen deja registrado el estado final del laboratorio junto con la solicitud revisada en Burp.

![Captura 10](Captura%2010.png)
