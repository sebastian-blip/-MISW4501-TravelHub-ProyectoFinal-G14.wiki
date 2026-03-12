## Historia de usuario detallada

| Identificador           | F07 HU01 |
|-------------------------|------------------------------------|
| Nombre                  | Cálculo automático del total de la reserva |
| Descripción             | Como usuario, quiero que el sistema calcule automáticamente el total de mi reserva según las fechas, la tarifa y los descuentos aplicables para ver el precio final antes de pagar. |
| Criterios de aceptación | * El sistema debe calcular automáticamente el costo total de la reserva cuando el usuario selecciona una propiedad y las fechas de estadía. |
|                         | * El cálculo debe considerar los siguientes elementos: |
|                         |   * Precio por noche del alojamiento. |
|                         |   * Número total de noches entre la fecha de check-in y check-out. |
|                         |   * Impuestos aplicables según la normativa vigente. |
|                         |   * Tarifas adicionales definidas por la plataforma o el alojamiento. |
|                         |   * Descuentos o promociones disponibles. |
|                         | * El sistema debe mostrar un desglose del precio incluyendo: |
|                         |   * Subtotal del alojamiento. |
|                         |   * Valor de impuestos y tasas. |
|                         |   * Descuentos aplicados (si existen). |
|                         |   * Precio total final de la reserva. |
|                         | * El precio total debe actualizarse automáticamente cuando el usuario cambie las fechas o el número de huéspedes. |
|                         | * El cálculo debe realizarse en tiempo real antes de que el usuario confirme la reserva. |
|                         | * El valor mostrado debe coincidir con el valor final que se cobrará durante el proceso de pago. |
|                         | * Si ocurre un error en el cálculo o en la obtención de tarifas desde el backend, el sistema debe mostrar un mensaje de error y permitir recalcular el valor. |
|                         | * El tiempo de cálculo y actualización del precio debe ser menor a **500 ms en el percentil 95**. |
| Mockups                 | <img src="https://github.com/user-attachments/assets/b73bdfa8-dc60-42c9-880d-c622849ae959" /> |
| Autor                   | Alejandra Pinzón Suárez |