## Historia de usuario detallada

| Identificador           | F01-HU002 |
|-------------------------|------------------------------------|
| Nombre                  | Aplicación de filtros avanzados |
| Descripción             | Como viajero, quiero aplicar filtros como número de huéspedes y amenidades para refinar los resultados según mis preferencias. |
| Criterios de aceptación | * El usuario debe poder visualizar un panel de filtros en la pantalla de resultados de búsqueda. |
|                         | * El panel de filtros debe permitir seleccionar diferentes criterios para refinar los resultados. |
|                         | * Los filtros disponibles deben incluir al menos: |
|                         |   * Tipo de alojamiento (Hotel, Hostal, Apartamento, Resort, Camping, Eco-Lodge). |
|                         |   * Rango de precios (precio mínimo y máximo por noche). |
|                         |   * Amenidades populares (Piscina, Wi-Fi gratis, Desayuno, Parking, Petfriendly, Gimnasio). |
|                         |   * Categoría o clasificación del alojamiento (5 estrellas, 4 estrellas, 3 estrellas, 2 estrellas). |
|                         | * El usuario debe poder seleccionar uno o varios filtros simultáneamente. |
|                         | * Al hacer clic en el botón **"Aplicar filtros"**, la aplicación debe actualizar el listado de resultados según los criterios seleccionados. |
|                         | * Los resultados mostrados deben cumplir con todos los filtros seleccionados por el usuario. |
|                         | * El sistema debe consultar los resultados filtrados desde la API del backend o aplicar los filtros sobre los resultados obtenidos previamente. |
|                         | * Si ningún hospedaje cumple con los filtros aplicados, debe mostrarse un mensaje indicando que no se encontraron resultados con los criterios seleccionados. |
|                         | * El tiempo de actualización de los resultados después de aplicar filtros debe ser menor a **800 ms en el percentil 95**. |
|                         | * La interfaz debe ser responsiva y adaptarse correctamente a diferentes tamaños de pantalla. |
| Mockups                 | <img src="https://github.com/user-attachments/assets/1ee8f595-7285-4942-8fdc-2ea3d02b6066" />|
|                         | <img src="https://github.com/user-attachments/assets/deb46043-5ba5-45ca-a923-5cfdd72fc451" />|
| Autor                   | Alejandra Pinzón Suárez |