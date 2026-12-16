# Ejercicio 3: Explotar una vulnerabilidad de Mass Assignment

## Objetivo
En este ejercicio vamos a revisar los datos que se envían al hacer una compra. La idea es comprobar si el servidor acepta propiedades adicionales que normalmente no aparecen en el formulario de la tienda.

## Paso 1. Entrar a la tienda
Abrimos el laboratorio y buscamos el producto **Lightweight "l33t" Leather Jacket**.

![Captura 1: tienda del laboratorio](Captura%201.png)

## Paso 2. Iniciar sesión
Entramos a **My account** e iniciamos sesión con el usuario `wiener` y la contraseña `peter`.

![Captura 2: formulario de inicio de sesión](Captura%202.png)

## Paso 3. Abrir el producto
Volvemos a la tienda y entramos en la página de la campera. Desde ahí podemos agregarla al carrito.

![Captura 3: detalle del producto](Captura%203.png)

## Paso 4. Agregar el producto al carrito
Agregamos una unidad y abrimos el carrito. Se ve que el precio total es mayor que el crédito disponible, por lo que la compra normal no se puede completar.

![Captura 4: carrito con el producto](Captura%204.png)

## Paso 5. Revisar la petición de checkout
Con Burp Suite abierto, presionamos **Place order** y buscamos la petición `POST /api/checkout` en el historial. La mandamos a Repeater para poder modificar el contenido.

![Captura 5: petición de checkout en Burp](Captura%205.png)

## Paso 6. Revisar el JSON enviado
En Repeater vemos que el cuerpo de la petición contiene la lista `chosen_products`, con el identificador del producto y la cantidad. En la respuesta también aparece una propiedad llamada `chosen_discount`, que tiene el porcentaje en cero.

![Captura 6: enviar la petición a Repeater](Captura%206.png)

## Paso 7. Modificar la propiedad del descuento
Agregamos al JSON la propiedad `chosen_discount` con un porcentaje de `100`. El cuerpo queda así:

```json
{
  "chosen_discount": {
    "percentage": 100
  },
  "chosen_products": [
    {
      "product_id": "1",
      "quantity": 1
    }
  ]
}
```

![Captura 7: JSON con el descuento agregado](Captura%207.png)

## Paso 8. Enviar la petición modificada
Enviamos la petición desde Repeater. El servidor responde con `201 Created` y una ubicación de confirmación del pedido.

![Captura 8: respuesta del checkout](Captura%208.png)

## Paso 9. Confirmar el resultado
Volvemos a la página del laboratorio y vemos el mensaje **Congratulations, you solved the lab!**. Eso confirma que el descuento fue aceptado y que el ejercicio quedó resuelto.

![Captura 9: laboratorio resuelto](Captura%209.png)

