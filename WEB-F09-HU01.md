## Historia de usuario detallada

| Identificador           | F09-HU003 |
|-------------------------|------------------------------------|
| Nombre                  | Visualizar la lista de reservas realizadas |
| Descripción             | Como usuario registrado, quiero visualizar la lista de mis reservas realizadas para conocer el estado y detalle de cada una. |
| Criterios de aceptación | * El usuario debe haber iniciado sesión para acceder a la pantalla de reservas. |
|                         | * La aplicación debe mostrar un listado de todas las reservas activas del usuario. |
|                         | * Cada reserva debe mostrar la siguiente información: |
|                         |   * Número de reserva. |
|                         |   * Imagen representativa del hospedaje. |
|                         |   * Nombre del hospedaje. |
|                         |   * Calificación promedio y número de reseñas. |
|                         |   * Ubicación del hospedaje. |
|                         | * Cada reserva debe incluir un botón **"Ver detalle"** que permita consultar la información completa de la reserva. |
|                         | * La aplicación debe obtener las reservas desde la API del backend asociadas al usuario autenticado. |
|                         | * La pantalla debe mostrar también una sección de **viajes anteriores** con reservas ya finalizadas. |
|                         | * Si el usuario no tiene reservas activas, debe mostrarse un mensaje indicando que no existen reservas actualmente. |
|                         | * La pantalla debe incluir un botón **"Crear nueva reserva"** que permita iniciar el flujo de búsqueda de hospedajes. |
|                         | * Si ocurre un error de conexión o no hay acceso a internet, debe mostrarse un mensaje de error y permitir reintentar la carga de las reservas. |
|                         | * La interfaz debe ser responsiva y adaptarse correctamente a diferentes tamaños de pantalla. |
| Mockups                 |  <img src="https://github.com/user-attachments/assets/ecdedbfd-a5d9-44ae-8fab-1021513d2135" />|
| Autor                   | Alejandra Pinzón Suárez |