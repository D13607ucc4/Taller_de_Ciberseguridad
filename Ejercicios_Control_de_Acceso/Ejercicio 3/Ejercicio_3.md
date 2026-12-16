# Ejercicio 3 – User role controlled by request parameter

## Objetivo
Ver cómo un dato enviado en una solicitud puede influir en los permisos que tiene un usuario.

### 1. Abrir el laboratorio y preparar Burp
Entrá al laboratorio **User role controlled by request parameter** y abrí Burp Suite para poder observar las solicitudes del navegador.

![Captura 1](Captura%201.png)

### 2. Iniciar sesión
En el formulario, usá las credenciales de prueba que muestra la captura: usuario `wiener` y contraseña `peter`. Con Burp activo, enviá el inicio de sesión.

![Captura 2](Captura%202.png)

### 3. Revisar la solicitud
En Burp, buscá la petición de inicio de sesión y revisá sus encabezados y cookies. La captura muestra el dato `Admin=true`, que está relacionado con el rol que reconoce la aplicación.

![Captura 3](Captura%203.png)

### 4. Entrar a Mi cuenta
Después de iniciar sesión, abrí **My account**. En la página se ve la cuenta del usuario y el enlace **Admin panel**.

![Captura 4](Captura%204.png)

### 5. Revisar la solicitud de la cuenta
Con Burp, observá la petición que carga la página de la cuenta. Revisá el valor relacionado con el rol y cómo se envía junto con la solicitud.

![Captura 5](Captura%205.png)

### 6. Abrir el panel de administración
Cuando la aplicación reconoce el rol de administrador, aparece el panel con la lista de usuarios. Ahí se ve que la cuenta puede acceder a esa función.

![Captura 6](Captura%206.png)

### 7. Realizar la acción del laboratorio
En la lista de usuarios, ubicá el usuario indicado por el ejercicio y seleccioná **Delete**.

![Captura 7](Captura%207.png)

### 8. Confirmar el resultado
La página muestra el mensaje **Congratulations, you solved the lab!**. Eso confirma que el ejercicio quedó completado.

![Captura 8](Captura%208.png)
