# Glosario de Tablas - TravelHub Database

## MÓDULO: GESTIÓN DE USUARIOS Y AUTENTICACIÓN

### countries
Almacena los 6 países donde opera TravelHub con sus códigos de moneda local para manejo multi-moneda.

### users
Tabla principal de usuarios que soporta cuatro tipos: viajeros, administradores de hoteles, agencias de viaje y administradores del sistema.

### user_sessions
Gestiona las sesiones activas de usuarios con tokens de autenticación y registro de IP para auditoría de seguridad.

### audit_logs
Registro completo de auditoría de todas las acciones importantes del sistema para cumplimiento de GDPR y LGPD.

---

## MÓDULO: HOTELES Y PROPIEDADES

### hotels
Almacena los aproximadamente 1,200 hoteles asociados con información básica, geolocalización y configuración de integración con sistemas PMS.

### hotel_amenities
Amenidades del hotel completo como wifi, piscina, estacionamiento, desayuno, gimnasio, etc.

### hotel_images
Múltiples imágenes por hotel con orden de visualización y categorización por tipo.

### hotel_reviews
Sistema de reseñas de huéspedes con ratings generales y específicos por categoría.

---

## MÓDULO: HABITACIONES E INVENTARIO

### room_types
Representa los tipos de habitación disponibles en cada hotel, no habitaciones físicas individuales.

### room_amenities
Amenidades específicas de cada tipo de habitación como TV, minibar, balcón, vista al mar, etc.

### room_images
Fotos específicas de cada tipo de habitación para mostrar al usuario exactamente lo que está reservando.

### inventory_calendar
Tabla crítica que almacena disponibilidad y precio por día para cada tipo de habitación, resuelve el problema de sincronización actual.

### rate_plans
Planes especiales de tarifas como ofertas de temporada, descuentos por reserva anticipada, promociones de fin de semana, etc.

---

## MÓDULO: RESERVAS Y BOOKINGS

### reservations
Tabla central del sistema que maneja el ciclo completo de reservas desde carrito hasta check-out, incluye hold de 15 minutos para evitar overbooking.

### reservation_guests
Información detallada de cada huésped en una reserva para check-in y cumplimiento regulatorio.

### reservation_status_history
Auditoría de todos los cambios de estado de una reserva con usuario responsable y razón del cambio.

### check_ins
Registra el check-in del cliente con QR code para check-in digital y asignación de habitación física.

---

## MÓDULO: PAGOS Y TRANSACCIONES

### payment_providers
Múltiples proveedores de pago como Stripe, Mercado Pago, PayPal con disponibilidad por país.

### payments
Gestiona pagos cumpliendo PCI-DSS usando tokenización, nunca almacena datos de tarjeta reales, incluye detección de fraude.

### payment_reconciliations
Reportes periódicos de reconciliación con hoteles mostrando reservas, revenue, comisiones y pago neto.

---

## MÓDULO: NOTIFICACIONES Y COMUNICACIONES

### notifications
Sistema unificado para enviar comunicaciones a usuarios por email, push notifications y SMS.

### email_templates
Plantillas reutilizables para emails automáticos con variables dinámicas para personalización.

---

## MÓDULO: AGENCIAS Y PARTNERS

### travel_agencies
Las aproximadamente 350 agencias de viaje asociadas con sus tasas de comisión y estado de contrato.

### tour_operators
Los aproximadamente 180 operadores turísticos con especialización y licencias.

---

## MÓDULO: INTEGRACIÓN PMS Y SINCRONIZACIÓN

### pms_sync_logs
Registra cada sincronización con los sistemas PMS de los hoteles para debugging y monitoreo.

### pms_webhooks
Configuración de webhooks para sincronización en tiempo real con sistemas PMS de hoteles.

---

## MÓDULO: BÚSQUEDA Y RANKING

### search_logs
Analytics de búsquedas de usuarios para entender comportamiento y optimizar conversión.

### ranking_factors
Factores pre-calculados por hotel para ordenar resultados de búsqueda más allá del precio.

---

## MÓDULO: REPORTES Y ANALYTICS

### revenue_reports
Reportes pre-calculados de ingresos por hotel en diferentes períodos para análisis financiero.

### occupancy_reports
Reportes de ocupación física de habitaciones por hotel y tipo de habitación.

---

## MÓDULO: CONFIGURACIÓN DEL SISTEMA

### system_settings
Configuración global del sistema que puede modificarse sin redesplegar código.

### currency_exchange_rates
Tasas de cambio entre monedas actualizadas diariamente para conversión automática de precios.