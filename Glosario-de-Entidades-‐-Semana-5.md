# Glosario de entidades – TravelHub (modelo de dominio)

Glosario de entidades del diagrama Entidad-Relación de TravelHub, organizado por módulo. Cada sección incluye la definición de las entidades y un diagrama Mermaid que ilustra las relaciones del módulo.

---

## Módulo: Catálogo y geografía

### countries
Catálogo de países donde opera TravelHub. Almacena código de país, nombre y código de moneda local para el manejo multi-moneda en búsquedas, precios y pagos.

```mermaid
erDiagram
    countries {
        int id PK
        varchar code
        varchar name
        varchar currency_code
        timestamp created_at
        timestamp updated_at
    }
    countries ||--o{ users : "tiene"
    countries ||--o{ tour_operators : "tiene"
    countries ||--o{ travel_agencies : "tiene"
    countries ||--o{ hotels : "tiene"
    countries ||--o{ payment_providers : "tiene"
```

---

## Módulo: Gestión de usuarios y autenticación

### users
Entidad principal de usuarios del sistema. Soporta distintos tipos (viajeros, administradores de hotel, agencias de viaje, administradores del sistema). Incluye credenciales, datos personales, país, MFA y estado activo.

### tour_operators
Operadores turísticos asociados a TravelHub. Cada uno está vinculado a un usuario; almacena razón social, NIT, país, licencia y tasa de comisión.

### travel_agencies
Agencias de viaje asociadas. Vinculadas a un usuario; incluyen datos de contacto, comisión y vigencia de contrato (inicio y fin).

### user_sessions
Sesiones activas de usuarios. Gestiona tokens de autenticación, IP y user agent para seguridad y auditoría de acceso.

### audit_logs
Registro de auditoría de acciones relevantes del sistema (acción, tipo de entidad, entidad afectada, detalles en JSON). Soporta cumplimiento normativo (por ejemplo GDPR, LGPD).

### anomaly_alerts
Alertas generadas por el sistema de detección de anomalías. Registra tipo de evento, severidad, detalles, IP, usuario relacionado y estado de resolución.

```mermaid
erDiagram
    users {
        int id PK
        varchar email
        varchar user_type
        int country_id FK
        boolean mfa_enabled
        boolean active
    }
    user_sessions {
        int id PK
        int user_id FK
        varchar token
        timestamp expires_at
    }
    audit_logs {
        int id PK
        int user_id FK
        varchar action
        varchar entity_type
    }
    anomaly_alerts {
        int id PK
        int user_id FK
        varchar event_type
        varchar severity
        boolean resolved
    }
    users ||--o| tour_operators : "es"
    users ||--o| travel_agencies : "es"
    users ||--o{ user_sessions : "tiene"
    users ||--o{ audit_logs : "genera"
    users ||--o{ anomaly_alerts : "relacionado"
```

---

## Módulo: Hoteles y propiedades

### hotels
Hoteles registrados en la plataforma. Incluye datos básicos (nombre, descripción, dirección, ciudad, país), geolocalización (latitud, longitud), contacto (teléfono, email, web), categoría por estrellas, horarios de check-in/check-out, propietario (usuario) e identificación e tipo de PMS para integración.

### hotel_amenities
Amenidades del hotel (por ejemplo wifi, piscina, estacionamiento, desayuno, gimnasio). Cada registro pertenece a un hotel e incluye tipo y descripción.

### hotel_images
Imágenes del hotel. Cada registro asocia una URL, un tipo de imagen y el hotel correspondiente.

### hotel_reviews
Reseñas de huéspedes sobre el hotel. Incluye puntuación global y por dimensiones (limpieza, servicio, relación calidad-precio), texto de la reseña y si la estancia está verificada.

```mermaid
erDiagram
    hotels {
        int id PK
        varchar name
        int country_id FK
        int owner_user_id FK
        varchar pms_property_id
        int star_rating
        boolean active
    }
    hotel_amenities {
        int id PK
        int hotel_id FK
        varchar amenity_type
    }
    hotel_images {
        int id PK
        int hotel_id FK
        varchar image_url
        varchar image_type
    }
    hotel_reviews {
        int id PK
        int hotel_id FK
        int user_id FK
        int rating
        boolean verified_stay
    }
    hotels ||--o{ hotel_amenities : "tiene"
    hotels ||--o{ hotel_images : "tiene"
    hotels ||--o{ hotel_reviews : "recibe"
    users ||--o{ hotels : "posee"
```

---

## Módulo: Habitaciones e inventario

### room_types
Tipos de habitación ofrecidos por cada hotel (no habitaciones físicas individuales). Incluye nombre, descripción, capacidad (ocupancy), precio base, moneda, amenidades (JSON) y estado activo.

### room_images
Imágenes por tipo de habitación. Asocia URL y descripción a cada tipo para que el usuario vea qué está reservando.

### room_amenities
Amenidades específicas del tipo de habitación (por ejemplo TV, minibar, balcón, vista al mar).

### rate_plans
Planes de tarifa especiales por tipo de habitación: promociones, descuentos por anticipación o por estancia mínima. Incluye tipo y valor de descuento, vigencia (desde/hasta), noches mínimas y días de anticipación.

### inventory_calendar
Disponibilidad y precio por día para cada tipo de habitación. Registra habitaciones disponibles, precio del día, moneda, restricciones de noches mínimas/máximas, bloqueos y si está cerrado a salida. Se actualiza con la última sincronización PMS.

```mermaid
erDiagram
    room_types {
        int id PK
        int hotel_id FK
        varchar name
        int occupancy
        numeric base_price
        boolean active
    }
    room_images {
        int id PK
        int room_type_id FK
        varchar image_url
    }
    room_amenities {
        int id PK
        int room_type_id FK
        varchar amenity_type
    }
    rate_plans {
        int id PK
        int room_type_id FK
        varchar name
        date valid_from
        date valid_to
        boolean active
    }
    inventory_calendar {
        int id PK
        int room_type_id FK
        date date
        int available_rooms
        numeric price
        boolean blocked
    }
    hotels ||--o{ room_types : "tiene"
    room_types ||--o{ room_images : "tiene"
    room_types ||--o{ room_amenities : "tiene"
    room_types ||--o{ rate_plans : "tiene"
    room_types ||--o{ inventory_calendar : "tiene"
```

---

## Módulo: Reservas y carritos

### booking_carts
Carritos de reserva: selección temporal de tipo de habitación, fechas, ocupantes y monto antes de confirmar. Asociados al usuario y con fecha de expiración para liberar inventario.

### reservations
Reserva confirmada. Gestiona el ciclo completo: fechas, tipo de habitación, monto, moneda, estado, número de adultos/niños/habitaciones, descuentos, cupón, política de cancelación y datos del huésped principal. Puede indicar origen (booking source) y, si aplica, agencia y comisión.

### reservation_guests
Huéspedes adicionales de la reserva. Incluye nombre, tipo y número de documento y fecha de nacimiento para check-in y requisitos regulatorios.

### reservation_status_history
Historial de cambios de estado de una reserva. Registra estado anterior, estado nuevo, usuario que realizó el cambio y timestamp.

### check_ins
Registro de check-in (y opcionalmente check-out) de una reserva. Incluye fecha/hora, usuario que registra, código QR para check-in digital y número de habitación asignada.

```mermaid
erDiagram
    booking_carts {
        int id PK
        int user_id FK
        int room_type_id FK
        date check_in_date
        date check_out_date
        numeric total_amount
        timestamp expires_at
    }
    reservations {
        int id PK
        int user_id FK
        int room_type_id FK
        varchar status
        numeric total_amount
        int agency_id FK
    }
    reservation_guests {
        int id PK
        int reservation_id FK
        varchar first_name
        varchar document_type
    }
    reservation_status_history {
        int id PK
        int reservation_id FK
        varchar from_status
        varchar to_status
    }
    check_ins {
        int id PK
        int reservation_id FK
        varchar qr_code
        varchar room_number
    }
    users ||--o{ booking_carts : "mantiene"
    room_types ||--o{ booking_carts : "en_carrito"
    users ||--o{ reservations : "realiza"
    room_types ||--o{ reservations : "reservado_en"
    travel_agencies ||--o{ reservations : "vende"
    reservations ||--o{ reservation_guests : "incluye"
    reservations ||--o{ reservation_status_history : "historial"
    reservations ||--o| check_ins : "check_in"
```

---

## Módulo: Pagos y transacciones

### payment_providers
Proveedores de pago (por ejemplo Stripe, Mercado Pago, PayPal). Almacena nombre, código, país de disponibilidad y configuración de API (JSON).

### payments
Transacciones de pago asociadas a una reserva. Incluye monto, moneda, estado, método de pago, identificador de transacción, token (sin datos completos de tarjeta), últimos cuatro dígitos, marca, titular, 3D Secure, comisión de procesamiento, y en su caso datos de reembolso o fallo.

### currency_exchange_rates
Tasas de cambio entre monedas. Define par origen-destino, tasa y vigencia (valid_from, valid_to) para conversión de precios y pagos.

### payment_reconciliations
Reconciliaciones periódicas por hotel: período, número de reservas, ingresos totales, comisiones, pago neto, moneda, estado, fecha de pago, URL de factura y notas.

```mermaid
erDiagram
    payment_providers {
        int id PK
        varchar name
        varchar code
        int country_id FK
    }
    payments {
        int id PK
        int reservation_id FK
        int payment_provider_id FK
        numeric amount
        varchar status
        varchar payment_method
    }
    currency_exchange_rates {
        int id PK
        varchar from_currency
        varchar to_currency
        numeric exchange_rate
        timestamp valid_from
        timestamp valid_to
    }
    payment_reconciliations {
        int id PK
        int hotel_id FK
        date period_start_date
        date period_end_date
        numeric net_payout
        varchar status
    }
    reservations ||--o{ payments : "pago"
    payment_providers ||--o{ payments : "procesa"
    hotels ||--o{ payment_reconciliations : "tiene"
```

---

## Módulo: Notificaciones y comunicaciones

### notifications
Notificaciones enviadas a usuarios (email, push, SMS). Incluye tipo, mensaje, estado de lectura, fecha de envío y de lectura.

### email_templates
Plantillas de correo reutilizables. Incluyen código, nombre, asunto, cuerpo en texto y HTML, variables soportadas (JSON) y estado activo.

```mermaid
erDiagram
    notifications {
        int id PK
        int user_id FK
        varchar type
        text message
        boolean is_read
        timestamp sent_at
    }
    email_templates {
        int id PK
        varchar code
        varchar name
        varchar subject
        boolean active
    }
    users ||--o{ notifications : "recibe"
```

---

## Módulo: Configuración del sistema

### system_settings
Parámetros de configuración global del sistema (clave, valor, tipo, descripción). Permite marcar valores sensibles y registrar el usuario que realizó la última actualización.

```mermaid
erDiagram
    system_settings {
        int id PK
        varchar setting_key
        text setting_value
        varchar setting_type
        boolean is_sensitive
        int updated_by_user_id FK
    }
    users ||--o{ system_settings : "actualiza"
```

---

## Módulo: Búsqueda y analytics

### search_logs
Registro de búsquedas realizadas en la plataforma (usuario opcional, hotel opcional, fechas, ocupantes, habitaciones, duración, ubicación y si terminó en reserva). Sirve para análisis de comportamiento y conversión.

### ranking_factors
Factores de ranking precalculados por hotel: puntuación de popularidad, tasa de conversión, puntuación de reseñas, tiempo de respuesta, tasa de cancelación, última reserva y total de reservas. Se usan para ordenar resultados de búsqueda.

### revenue_reports
Reportes de ingresos por hotel y fecha: ingresos totales, número de reservas, noches vendidas, tasa de ocupación y desglose por tipo de habitación (JSON).

### occupancy_reports
Reportes de ocupación por hotel, fecha y tipo de habitación: habitaciones ocupadas, total de habitaciones y porcentaje de ocupación.

```mermaid
erDiagram
    search_logs {
        int id PK
        int user_id FK
        int hotel_id FK
        date check_in_date
        date check_out_date
        int search_duration_ms
        boolean booked
    }
    ranking_factors {
        int id PK
        int hotel_id FK
        numeric popularity_score
        numeric conversion_rate
        numeric review_score
    }
    revenue_reports {
        int id PK
        int hotel_id FK
        date report_date
        numeric total_revenue
        numeric occupancy_rate
    }
    occupancy_reports {
        int id PK
        int hotel_id FK
        date report_date
        int room_type_id FK
        numeric occupancy_percentage
    }
    users ||--o{ search_logs : "realiza"
    hotels ||--o{ search_logs : "referenciado"
    hotels ||--o{ ranking_factors : "tiene"
    hotels ||--o{ revenue_reports : "genera"
    hotels ||--o{ occupancy_reports : "genera"
    room_types ||--o{ occupancy_reports : "reporta"
```

---

## Módulo: Integración PMS y sincronización

### pms_webhooks
Configuración de webhooks por hotel para sincronización en tiempo real con el PMS: URL, tipo de evento, clave secreta y estado activo.

### pms_sync_logs
Registro de cada ejecución de sincronización con el PMS del hotel: tipo de sync, estado, mensaje, detalles de error (JSON) y marcas de inicio y fin.

```mermaid
erDiagram
    pms_webhooks {
        int id PK
        int hotel_id FK
        text webhook_url
        varchar event_type
        boolean active
    }
    pms_sync_logs {
        int id PK
        int hotel_id FK
        varchar sync_type
        varchar status
        text message
        timestamp completed_at
    }
    hotels ||--o{ pms_webhooks : "configura"
    hotels ||--o{ pms_sync_logs : "registra"
```

---

## Vista general del modelo

Diagrama resumido con las entidades principales y sus relaciones:

```mermaid
erDiagram
    countries ||--o{ users : "tiene"
    countries ||--o{ hotels : "tiene"
    users ||--o| tour_operators : "es"
    users ||--o| travel_agencies : "es"
    users ||--o{ reservations : "realiza"
    users ||--o{ booking_carts : "mantiene"
    hotels ||--o{ room_types : "tiene"
    room_types ||--o{ inventory_calendar : "tiene"
    room_types ||--o{ reservations : "reservado_en"
    room_types ||--o{ booking_carts : "en_carrito"
    travel_agencies ||--o{ reservations : "vende"
    reservations ||--o{ reservation_guests : "incluye"
    reservations ||--o{ payments : "pago"
    reservations ||--o| check_ins : "check_in"
    payment_providers ||--o{ payments : "procesa"
    hotels ||--o{ hotel_reviews : "recibe"
```
