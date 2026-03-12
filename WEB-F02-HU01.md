## Historia de usuario detallada

| Identificador           | F02-HU01 |
|-------------------------|------------------------------------|
| Nombre                  | Visualizar resultados de búsqueda de hospedajes |
| Descripción             | Como viajero, quiero visualizar los resultados de hospedajes disponibles según mis criterios de búsqueda para comparar opciones y elegir la que mejor se adapte a mi viaje. |
| Criterios de aceptación | * El usuario debe poder visualizar la pantalla de resultados después de realizar una búsqueda de hospedajes. |
|                         | * La pantalla debe mostrar el destino buscado y las fechas seleccionadas. |
|                         | * Los resultados deben obtenerse desde la API del backend considerando disponibilidad real para las fechas seleccionadas. |
|                         | * Cada resultado debe mostrar al menos la siguiente información: |
|                         |   * Imagen representativa del hospedaje. |
|                         |   * Nombre del hospedaje. |
|                         |   * Calificación promedio y número de reseñas. |
|                         |   * Precio base por noche. |
|                         |   * Botón **Ver detalle**. |
|                         |   * Botón **Reservar**. |
|                         | |
|                         | **Resultados con filtros básicos** |
|                         | * Cuando el usuario realiza una búsqueda inicial, el sistema debe mostrar una lista de hospedajes disponibles para el destino y fechas seleccionadas. |
|                         | * Los resultados deben ordenarse por defecto por **Recomendados**. |
|                         | * El usuario debe poder cambiar el orden de los resultados utilizando las opciones: |
|                         |   * Recomendados |
|                         |   * Precio bajo |
|                         |   * Mejor calificación |
|                         | * El sistema debe mostrar múltiples hospedajes disponibles en formato de tarjetas. |
|                         | |
|                         | **Resultados con filtros avanzados** |
|                         | * Cuando el usuario aplica filtros avanzados, el sistema debe actualizar el listado de hospedajes mostrando únicamente aquellos que cumplen con los filtros seleccionados. |
|                         | * Los filtros aplicados pueden incluir criterios como: |
|                         |   * Tipo de alojamiento |
|                         |   * Rango de precios |
|                         |   * Amenidades |
|                         |   * Categoría del hospedaje |
|                         | * El sistema debe reducir o actualizar el número de resultados mostrados de acuerdo con los filtros aplicados. |
|                         | * Si ningún hospedaje cumple con los filtros seleccionados, el sistema debe mostrar un mensaje indicando que no hay resultados disponibles. |
|                         | |
|                         | * El tiempo de respuesta para mostrar los resultados debe ser menor a **800 ms en el percentil 95**. |
|                         | * La interfaz debe ser responsiva y adaptarse correctamente a diferentes tamaños de pantalla. |
| Mockups                 |  Filtros básicos: | 
|                         | <img src="https://github.com/user-attachments/assets/c1ee4a93-a5c1-497c-b09d-d9e4c703c0bf" /> | 
|                         |  Filtros Avanzados: | 
|                         | <img src="https://github.com/user-attachments/assets/cc533455-90ce-45d1-8e58-3be4834cfb27" />| 
| Autor                   | Alejandra Pinzón Suarez|