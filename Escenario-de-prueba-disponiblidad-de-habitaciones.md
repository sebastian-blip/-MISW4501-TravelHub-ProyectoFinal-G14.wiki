
## disponiblidad de habitaciones

> A continuación se realiza una prueba con interfaz gráfica para la creación de reservas, con el fin de validar el funcionamiento del `inventory_calendar` en el bloqueo y descuento de habitaciones.
>
> Para ello se simulan los siguientes escenarios:
>
> 1. El usuario realiza una primera reserva exitosa.
> 2. Mediante un script SQL se descuenta manualmente la cantidad disponible. Al intentar realizar la misma reserva nuevamente, la habitación ya no aparece disponible.
> 3. En una tercera prueba, se habilita una habitación en el rango de fechas correspondiente, pero al momento de intentar crear la reserva se descuenta esa unidad, generando el error controlado de sin disponibilidad.

<img width="900" height="561" alt="Screenshot 2026-04-26 at 5 08 13 PM" src="https://github.com/user-attachments/assets/4b1bf09d-1bdd-4d3f-b548-3b05531c7570" />

----------------------

## script verificacion disponiblidad.

`SELECT * FROM inventory_calendar
WHERE room_type_id = 'c1000000-0000-0000-0000-000000000101'
  AND date BETWEEN '2026-05-01' AND '2026-05-06'
ORDER BY date;`
----------------------

## script habitacion de prueba

`select   rt.id  ,rt.name ,  h .name ,h.description from room_types rt
inner join hotels h  on h.id = rt.hotel_id
where rt.id = 'c1000000-0000-0000-0000-000000000101'`


[video prueba](https://www.youtube.com/watch?v=4C-jHrL9Dd4)