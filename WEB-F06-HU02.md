## Historia de usuario detallada

| Identificador           | F06 HU02 |
|-------------------------|------------------------------------|
| Nombre                  | Procesar pago mediante pasarela de pagos |
| Descripción             | Como sistema, quiero enviar el pago a la pasarela (Stripe o similar) y recibir un token para procesar el cobro sin almacenar datos sensibles de la tarjeta y cumplir con el estándar PCI-DSS. |
| Criterios de aceptación | * El sistema debe enviar los datos de pago a una pasarela de pagos externa (por ejemplo Stripe u otro proveedor compatible). |
|                         | * La pasarela de pagos debe generar un **token de pago** que represente los datos de la tarjeta. |
|                         | * El sistema debe utilizar únicamente el **token generado** para procesar el cobro. |
|                         | * El sistema no debe almacenar en su base de datos el número de tarjeta ni el código CVV del usuario. |
|                         | * El sistema debe enviar el token y el monto total de la reserva a la pasarela de pagos para solicitar el procesamiento del cobro. |
|                         | * La pasarela debe devolver una respuesta indicando si el pago fue **aprobado o rechazado**. |
|                         | * Si el pago es aprobado, el sistema debe continuar con el flujo de confirmación de la reserva. |
|                         | * Si el pago es rechazado, el sistema debe informar al usuario y permitir intentar el pago nuevamente con otro método. |
|                         | * Toda la comunicación con la pasarela de pagos debe realizarse mediante conexión segura **HTTPS/TLS**. |
|                         | * El sistema debe registrar el resultado de la transacción (éxito o fallo) para fines de auditoría. |
|                         | * El tiempo de respuesta de la pasarela para el procesamiento del pago debe ser menor a **3 segundos en el percentil 95**. |
| Mockups                 | N/A (Proceso interno del sistema) |
| Autor                   | Alejandra Pinzón Suárez |