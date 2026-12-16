# Ejercicio 2: Encontrar y explotar un endpoint de API que no se usa en la web

## Objetivo
La idea es revisar las peticiones que hace la tienda y encontrar un endpoint de API que no aparece directamente en la página. Después vamos a comprobar qué acciones permite.

## Paso 1. Entrar a la tienda y observar el tráfico
Abrimos el laboratorio y dejamos Burp Suite capturando las peticiones. Navegamos por la tienda para que se registren las solicitudes que hace el sitio.

![Captura 1: tienda abierta con Burp Suite](Captura%201.png)

## Paso 2. Iniciar sesión
Entramos a **My account** e iniciamos sesión con el usuario `wiener` y la contraseña `peter`.

![Captura 2: inicio de sesión](Captura%202.png)

## Paso 3. Abrir un producto
Volvemos a la tienda y entramos en el producto **Lightweight "l33t" Leather Jacket**. Mientras se carga la página, Burp registra las peticiones relacionadas con ese producto.

![Captura 3: producto y tráfico capturado](Captura%203.png)

## Paso 4. Buscar endpoints en el historial
En Burp vamos a **Proxy > HTTP history** y revisamos las solicitudes. Entre ellas encontramos una petición a:

```text
GET /api/products/1/price
```

La respuesta devuelve el precio del producto y un mensaje sobre las compras recientes. Esto nos da una pista de que existe un endpoint que maneja el precio.

![Captura 4: endpoint de precio encontrado](Captura%204.png)

## Paso 5. Mandar la petición a Repeater
Hacemos clic derecho sobre la petición y elegimos **Send to Repeater**. Así podemos probar otros métodos sin tener que repetir toda la navegación.

![Captura 5: enviar la petición a Repeater](Captura%205.png)

## Paso 6. Comprobar qué métodos acepta
En Repeater cambiamos el método a `OPTIONS` y enviamos la petición. La respuesta indica que están permitidos `GET` y `PATCH`, así que sabemos que podemos intentar modificar el recurso con PATCH.

![Captura 6: métodos permitidos por el endpoint](Captura%206.png)

## Paso 7. Probar el método PATCH
Cambiamos el método a `PATCH` y agregamos el encabezado `Content-Type: application/json`. En el cuerpo enviamos:

```json
{
  "price": 0
}
```

La respuesta confirma que el precio quedó en `$0.00`.

![Captura 7: modificación del precio](Captura%207.png)

## Paso 8. Verificar el cambio
La respuesta del servidor muestra el precio actualizado a cero. Esto confirma que el endpoint permite modificar el precio aunque esa opción no esté disponible desde la interfaz normal de la tienda.

![Captura 8: precio actualizado](Captura%208.png)

## Paso 9. Comprar el producto
Volvemos a la tienda, agregamos el producto al carrito y realizamos la compra. Como el precio fue cambiado a cero, el pedido se puede completar.

![Captura 9: producto en el proceso de compra](Captura%209.png)

## Paso 10. Confirmar que se resolvió
Finalmente, el laboratorio muestra el mensaje de éxito y queda marcado como **Solved**.

![Captura 10: laboratorio resuelto](Captura%2010.png)

