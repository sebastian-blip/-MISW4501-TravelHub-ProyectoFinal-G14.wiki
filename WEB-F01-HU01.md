## Historia de usuario detallada

| Identificador           | F01 HU01 |
|-------------------------|------------------------------------|
| Nombre                  | Buscar hospedajes por ubicación y fechas |
| Descripción             | Como viajero, quiero buscar hospedajes por ubicación y fechas para encontrar opciones disponibles para mi viaje. |
| Criterios de aceptación | * La pantalla principal debe mostrar un formulario de búsqueda de hospedajes. |
|                         | * El formulario debe permitir ingresar los siguientes campos: |
|                         |   * Ciudad o destino del viaje. |
|                         |   * Fecha de check-in. |
|                         |   * Fecha de check-out. |
|                         |   * Número de huéspedes. |
|                         | * Al hacer clic en el botón **Buscar**, la aplicación debe consultar la disponibilidad de hospedajes en el backend. |
|                         | * Solo deben mostrarse propiedades que tengan disponibilidad real para las fechas seleccionadas. |
|                         | * Los resultados deben incluir al menos la siguiente información de cada propiedad: |
|                         |   * Imagen representativa del hospedaje. |
|                         |   * Nombre del hospedaje. |
|                         |   * Calificación promedio basada en reseñas. |
|                         |   * Precio estimado por noche. |
|                         | * El tiempo de respuesta de la búsqueda debe ser menor a **800 ms en el percentil 95**. |
|                         | * Los resultados mostrados deben ser consistentes con el inventario actual disponible en el sistema. |
|                         | * Si no existen resultados disponibles para los criterios ingresados, la aplicación debe mostrar un mensaje indicando que no se encontraron hospedajes disponibles. |
|                         | * Si ocurre un error de conexión o no hay acceso a internet, debe mostrarse un mensaje de error y permitir reintentar la búsqueda. |
|                         | * La interfaz debe ser responsiva y adaptarse correctamente a diferentes tamaños de pantalla. |
| Mockups                 | <img src="https://github.com/user-attachments/assets/7b035ac5-bd12-4541-954c-e6aba9540aae" /> |
|                         | <img src="https://github.com/user-attachments/assets/7f86acfa-d18e-4b02-be79-7a4e32f10174" /> |
| Autor                   | Alejandra Pinzón Suárez |