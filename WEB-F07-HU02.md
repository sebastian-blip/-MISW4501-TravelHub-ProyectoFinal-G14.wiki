## Historia de usuario detallada

| Identificador           | F07 HU02 |
|-------------------------|------------------------------------|
| Nombre                  | Creación de reserva en plataforma web |
| Descripción             | Como sistema quiero crear el registro de la reserva en base de datos con estado confirmado una vez el pago sea exitoso para dejar la reserva formalizada y actualizar la disponibilidad. |
| Criterios de aceptación | * El sistema debe recibir la confirmación de pago exitoso desde el servicio de pagos. |
|                         | * Una vez confirmado el pago, el sistema debe crear un nuevo registro de reserva en la base de datos. |
|                         | * El registro de reserva debe contener al menos la siguiente información: |
|                         |   * Identificador único de la reserva. |
|                         |   * Identificador del usuario que realiza la reserva. |
|                         |   * Identificador de la propiedad o habitación reservada. |
|                         |   * Fechas de check-in y check-out. |
|                         |   * Número de huéspedes. |
|                         |   * Precio total pagado. |
|                         |   * Fecha y hora de creación de la reserva. |
|                         |   * Estado de la reserva (Confirmada). |
|                         | * El sistema debe actualizar la disponibilidad del alojamiento en el inventario para evitar sobreventa. |
|                         | * El sistema debe garantizar que la reserva solo se registre si el pago fue exitoso. |
|                         | * Si ocurre un error al registrar la reserva, el sistema debe registrar el evento en los logs y permitir reintentar la operación. |
|                         | * El sistema debe garantizar la consistencia de los datos entre el servicio de pagos, el servicio de reservas y el inventario. |
|                         | * El tiempo de registro de la reserva en la base de datos debe ser menor a **1 segundo en el percentil 95**. |
| Mockups                 | <img src="https://github.com/user-attachments/assets/91657ed4-cc36-4328-a7ed-5fe2e0937ea9" />|
| Autor                   | Alejandra Pinzón Suárez |