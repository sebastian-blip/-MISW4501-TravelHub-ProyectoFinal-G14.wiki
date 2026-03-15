## Historia de usuario detallada

| Identificador           | F06 HU01 |
|-------------------------|------------------------------------|
| Nombre                  | Pagar reserva |
| Descripción             | Como usuario quiero pagar la reserva de un hospedaje de forma segura para confirmar mi alojamiento en las fechas seleccionadas. |
| Criterios de aceptación | * El usuario debe poder acceder a un formulario de pago desde el proceso de confirmación de reserva. |
|                         | * El formulario debe permitir ingresar la siguiente información de pago: |
|                         |   * Número de tarjeta. |
|                         |   * Nombre del titular de la tarjeta. |
|                         |   * Fecha de expiración. |
|                         |   * Código de seguridad (CVV). |
|                         | * El formulario debe utilizar un mecanismo de **tokenización** para enviar los datos de la tarjeta al proveedor de pagos sin almacenarlos directamente en la plataforma. |
|                         | * La plataforma no debe guardar en su base de datos el número completo de la tarjeta ni el CVV del usuario. |
|                         | * El sistema debe recibir únicamente un **token de pago** generado por el proveedor de pagos para procesar la transacción. |
|                         | * La comunicación entre el navegador del usuario y el sistema debe realizarse mediante conexión segura **HTTPS**. |
|                         | * El sistema debe validar que los campos del formulario estén completos y tengan el formato correcto antes de enviar la solicitud de pago. |
|                         | * Si ocurre un error en el proceso de pago, el sistema debe mostrar un mensaje informando al usuario y permitir intentar nuevamente. |
|                         | * El proceso de tokenización y envío de los datos al proveedor de pagos debe completarse en menos de **2 segundos en el percentil 95**. |
| Mockups                 | <img src="https://github.com/user-attachments/assets/01d46499-e3e0-45d9-93a6-63802fd9e6c0" />|
| Autor                   | Alejandra Pinzón Suárez |