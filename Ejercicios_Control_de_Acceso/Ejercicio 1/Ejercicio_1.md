# Ejercicio 1 – Unprotected admin functionality

## Objetivo
Entrar al panel de administración de la tienda del laboratorio y comprobar que no está protegido.

### 1. Abrir la tienda
Entrá al laboratorio **Unprotected admin functionality** y esperá a que cargue la página principal.

![Captura 1](Captura%201.png)

### 2. Revisar el archivo robots.txt
Agregá `/robots.txt` al final de la dirección del laboratorio. Ahí aparece una ruta que el sitio indica que no debería indexarse: `/administrator-panel`.

![Captura 2](Captura%202.png)

### 3. Entrar al panel
Volvé a la dirección del laboratorio y agregá la ruta `/administrator-panel`. Se abre una página con la lista de usuarios.

![Captura 3](Captura%203.png)

### 4. Ubicar el usuario indicado
En la lista, buscá el usuario que pide eliminar el laboratorio. En este caso, aparece la opción **Delete** al lado del usuario.

![Captura 4](Captura%204.png)

### 5. Comprobar el resultado
Después de realizar la acción, aparece el aviso de que el laboratorio fue resuelto.

![Captura 5](Captura%205.png)
