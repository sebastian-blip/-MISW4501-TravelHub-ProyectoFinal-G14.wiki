# Diseño detallado – Servicios Externos (TravelHub)

**Contexto — Diagrama completo de la app (core, apoyo y servicios externos):**

<img width="600" height="400" alt="correcciondiagramadrawio drawio" src="https://github.com/user-attachments/assets/544639a1-1909-46be-b83d-653cf359d86f" />

Este documento se centra en los **servicios externos** (naranja) y su integración con TravelHub.

---

## 1. Explicación de las tácticas aplicadas en el diagrama

*(Solo para los servicios externos con los que trabajamos: Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service, Currency Exchange Service.)*

Los **atributos de calidad** que se abordan aquí son **Disponibilidad** y **Seguridad**. Las **tácticas** son decisiones de diseño que se aplican para **favorecer** esos atributos. Se aplican en la frontera entre TravelHub y estos seis servicios externos (adaptadores y puertos), ya que no podemos garantizar el comportamiento de terceros; sí podemos garantizar cómo nuestro sistema detecta, previene y se recupera ante sus fallos, y cómo protege los datos.

### 1.1 Atributo de calidad: Disponibilidad — Tácticas que lo favorecen

Según la taxonomía de tácticas que favorecen la disponibilidad (Detección de Fallas, Recuperación de Fallas, Prevención de Fallas):

| N.º | Táctica                                                        | Aplicación en el diagrama                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Detección de Fallas**                                  | En cada **adaptador**: health checks y timeouts en las llamadas a los servicios externos (Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service, Currency Exchange Service). Monitoreo de latencia y tasa de error por adaptador para detectar cuándo un externo no responde o responde lento.                                                                                                           |
| 2    | **Recuperación de Fallas – Preparación y Reparación** | **Reintentos con backoff** en los adaptadores ante fallos transitorios. **Circuit breaker** por servicio externo (p. ej. Payment Gateway Service o PMS Integration) para no saturar un proveedor caído y fallar rápido. **Colas y DLQ** para notificaciones (Email/SMS): si el envío falla, el evento queda en nuestra cola y se reintenta sin bloquear la reserva.                                                                                    |
| 3    | **Recuperación de Fallas – Reintroducción**            | Reintroducción gradual cuando el externo vuelve (p. ej. circuit breaker en estado*half-open*). Reproceso de mensajes desde la DLQ una vez corregida la causa del fallo.                                                                                                                                                                                                                                                                                                  |
| 4    | **Prevención de Fallas**                                 | **Desacoplamiento**: las notificaciones (Email/SMS) se envían de forma asíncrona vía eventos, de modo que un fallo del Email/SMS Provider Service no bloquea la confirmación de la reserva (requisito de disponibilidad y problema P6 – Semana 2). **Validaciones** en el núcleo antes de invocar al adaptador (evitar llamadas inútiles). **Timeouts y límites de concurrencia** en cada adaptador para no propagar fallos al resto del sistema. |

Estas tácticas favorecen el atributo de calidad **Disponibilidad** y contribuyen a los criterios de [Semana 2](Semana-2): disponibilidad 99,95% mensual, RTO ≤ 15 minutos y RPO ≤ 5 minutos, conteniendo el impacto de los servicios externos.

### 1.2 Atributo de calidad: Seguridad — Tácticas que lo favorecen

| N.º | Táctica                | Aplicación en el diagrama                                                                                                                                                                                                                                                                                                                                                                                              |
| ---- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Detección**    | **Logs y auditoría** en los adaptadores que manejan datos sensibles (Payment Gateway adapter y otros adaptadores a servicios externos con datos sensibles). Alertas ante patrones anómalos (p. ej. muchos fallos de validación o transacciones inusuales), alineado con el requisito de alertar anomalías de fraude en menos de 2 segundos (Historia A11 – [Backlog de Arquitectura](Backlog-de-Arquitectura)). |
| 2    | **Resistencia**   | **Tokenización** en el payment adapter: los datos de tarjeta no atraviesan el núcleo; solo tokens (PCI-DSS – Historia A4). **TLS** en todas las llamadas salientes desde los adaptadores. **Credenciales y API keys** solo en los adaptadores, no en el dominio, reduciendo la superficie de ataque.                                                                                               |
| 3    | **Reacción**     | Invalidación de sesión o de QR ante indicios de fraude. Limitación de reintentos abusivos en puertos de notificación o de integración PMS.                                                                                                                                                                                                                                                                         |
| 4    | **Recuperación** | Rotación de credenciales (API keys, OAuth) sin cambiar el contrato del puerto; solo se actualiza el adaptador. Registro de auditoría que permita análisis post-incidente.                                                                                                                                                                                                                                            |

Estas tácticas favorecen el atributo de calidad **Seguridad** (protección de datos, PCI-DSS, detección de fraude, auditoría).

### 1.3 Historias de arquitectura y épicas que justifican las tácticas

#### 1.3.1 Atributo Disponibilidad — Justificación por historia

| Táctica                                                        | Historia / Épica que la justifica                                                                                         | Justificación técnica                                                                                                                                                                                                                                            |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Detección de Fallas**                                  | **A3** (Despliegues sin interrupción), **A9** (Monitoreo integral)                                            | A3 exige health checks antes de exponer tráfico; A9 exige métricas y alertas por servicio. En los adaptadores a los seis servicios externos, health checks y timeouts permiten detectar cuándo un externo no responde y actuar (circuit breaker, rollback).     |
| **Recuperación de Fallas – Preparación y Reparación** | **A3** (Rollback &lt;5 min), **A6** (Inventario en tiempo real), requisitos RTO/RPO [Semana 2](Semana-2)          | A6 exige sincronización por webhooks y actualización&lt;5 s con PMS; si el PMS falla, reintentos y circuit breaker en el adaptador evitan saturar y permiten recuperación acotada (RTO ≤15 min). Colas y DLQ para Email/SMS evitan pérdida de eventos (RPO).  |
| **Recuperación de Fallas – Reintroducción**            | **A3**, requisitos disponibilidad 99,95%                                                                             | Reintroducción gradual (half-open, reproceso desde DLQ) permite volver a usar el servicio externo sin degradar de nuevo el sistema.                                                                                                                               |
| **Prevención de Fallas**                                 | **A6**, **A7** (Prevención overbooking), problema **P6** (Comunicación asincrónica) [Semana 2](Semana-2) | Desacoplamiento asíncrono de notificaciones (Email/SMS) evita que un fallo del proveedor bloquee la reserva; validaciones y timeouts en adaptadores evitan propagación de fallos. Contribuye a no sobreventa (A7) y a que la confirmación llegue a tiempo (P6). |

**Beneficio clave (Disponibilidad):** Contener el impacto de fallos de Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service y Currency Exchange Service para contribuir a disponibilidad 99,95% mensual, RTO ≤ 15 min y RPO ≤ 5 min.

#### 1.3.2 Atributo Seguridad — Justificación por historia

| Táctica                | Historia / Épica que la justifica                                                    | Justificación técnica                                                                                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Detección**    | **A9** (Monitoreo, trazabilidad), **A11** (Detección temprana de fraude) | A11 exige detectar y alertar anomalías en&lt;2 s; A9 exige logs y trazabilidad. Logs y auditoría en los adaptadores a servicios externos (p. ej. Payment Gateway adapter) permiten alertas y registro auditado.         |
| **Resistencia**   | **A4** (Protección de datos de pago)                                           | A4 exige tokenización obligatoria, TLS 1.2+ y no almacenar PAN/CVV. El Payment Gateway adapter implementa tokenización y TLS; credenciales solo en adaptadores.                                                         |
| **Reacción**     | **A10** (QR Check-in seguro), **A11**                                     | A10 aplica al Check-in Service (apoyo, interno). A11 exige alertas registradas. En servicios externos, límite de reintentos abusivos y reacción ante anomalías se implementan en el adaptador.                         |
| **Recuperación** | **A5** (GDPR/LGPD), **A10** (Auditoría check-in)                         | A5 exige registro auditado de accesos; A10 aplica al Check-in Service (apoyo). En integraciones externas, rotación de credenciales sin cambiar el puerto y registro de auditoría permiten recuperación y cumplimiento. |

**Beneficio clave (Seguridad):** Cumplir A4 (PCI-DSS), A5 (auditoría) y A11 (detección de fraude &lt;2 s) en la integración con los seis servicios externos. (A10 aplica al Check-in Service de apoyo, no a un servicio externo.)

#### 1.3.3 Patrón Hexagonal — Justificación por historia

| Decisión                                              | Historia que la justifica                                                                     | Justificación técnica                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Puertos y adaptadores para los seis servicios externos | **A8** (Integración rápida de proveedores de pago), **PoC-6** [Semana 2](Semana-2) | A8 exige integrar un nuevo proveedor de pago en&lt;40 h con cambios limitados al servicio de pagos. El patrón Hexagonal concentra el cambio en el adaptador (nuevo proveedor) sin tocar el núcleo; mismo criterio aplicable a Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service y Currency Exchange Service si se cambia de proveedor. |

**Beneficio clave:** Cambios limitados al adaptador (y pruebas con mocks), alineado con A8 y PoC-6.

---

## 2. Explicación del patrón de diseño aplicado al diagrama

*(Aplicado a la integración con los seis servicios externos con los que trabajamos.)*

Para conectar TravelHub con **Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service y Currency Exchange Service** se usa el **patrón de diseño Hexagonal (Ports & Adapters)**. No es un estilo arquitectónico, sino un patrón que define cómo nos conectamos con estos proveedores externos.

- **Núcleo (hexágono en el diagrama):** Corresponde a la lógica de negocio de TravelHub (implementada en los microservicios) que orquesta reservas, pagos, inventario, notificaciones y check-in. No conoce proveedores concretos (Stripe, FCM, SendGrid, un PMS determinado, etc.); solo usa **interfaces** (puertos).
- **Puertos (hexágono en el diagrama):** Son las interfaces que el núcleo consume para interactuar con el “exterior”. Para los seis servicios externos: `PaymentPort`, `NotificationPort`, `PMSIntegrationPort`, `LocationPort`, `StoragePort`, `CurrencyExchangePort`. Cada puerto define *qué* necesita el núcleo (p. ej. “procesar pago”, “enviar notificación”, “sincronizar inventario”, “generar/validar QR”), no *cómo* se implementa.
- **Adaptadores (rectángulos fuera del hexágono):** Son las implementaciones concretas de los puertos. Cada adaptador traduce las operaciones del puerto a las APIs o protocolos del servicio externo (Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service, Currency Exchange Service). Si se cambia de proveedor (p. ej. another payment gateway or another PMS), solo se sustituye o añade un adaptador; el núcleo y los puertos no cambian.
- **Servicios externos (rectángulos en el diagrama):** Representan los sistemas de terceros. Sus componentes internos (Controllers, Handlers, Engines, etc.) se muestran para nivel de detalle y trazabilidad; la comunicación real es siempre vía el adaptador.

Este **patrón de diseño** permite cumplir la [Historia A8](Backlog-de-Arquitectura) (integrar un nuevo proveedor de pago en menos de 40 horas) y el [PoC-6](Semana-2) (integración rápida de proveedores mediante adapter), al limitar los cambios al servicio de pagos y a los adaptadores.

---

## 3. Explicación del por qué se tomaron esas decisiones de diseño

*(Solo para los servicios externos con los que trabajamos.)*

- **Por qué el patrón de diseño Hexagonal para estos seis servicios externos**Los seis sistemas externos (Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service, Currency Exchange Service) son terceros que pueden fallar, cambiar de API o ser sustituidos. El núcleo (microservicios) no debe depender de ellos directamente. Aplicando el **patrón de diseño** Hexagonal (Ports & Adapters): (1) se puede **cambiar de proveedor** (p. ej. another payment gateway or another PMS) sin tocar la lógica de reservas o pagos; (2) en **pruebas** se pueden usar adaptadores mock que no llaman a los externos reales; (3) las **tácticas que favorecen los atributos Disponibilidad y Seguridad** (reintentos, circuit breaker, tokenización, auditoría) se implementan en un solo lugar (el adaptador), sin dispersar lógica en el núcleo.
- **Por qué estas tácticas para favorecer el atributo Disponibilidad**Los [requisitos de calidad de Semana 2](Semana-2) exigen disponibilidad 99,95% mensual, RTO ≤ 15 min y RPO ≤ 5 min. Los [riesgos R1 y R6](Semana-2) (fallo en integración de pagos, fallo de notificaciones push) están asociados a servicios externos. Aplicar tácticas que favorecen la disponibilidad (detección, recuperación, prevención) en los adaptadores permite que un fallo o lentitud de un externo no derribe todo el sistema y que la recuperación sea acotada (RTO) y sin pérdida de eventos críticos (RPO).
- **Por qué estas tácticas para favorecer el atributo Seguridad**El [Backlog de Arquitectura](Backlog-de-Arquitectura) incluye la Historia A4 (protección de datos de pago, PCI-DSS), A5 (GDPR/LGPD) y A11 (detección de fraude en menos de 2 segundos). Los adaptadores son el único punto de contacto con proveedores externos que manejan pagos (Payment Gateway Service). Centralizar tokenización, TLS y credenciales en los adaptadores reduce el alcance de PCI-DSS y el riesgo de fugas. La auditoría y las alertas en los adaptadores permiten cumplir A11 y reaccionar ante anomalías.
- **Alcance de las garantías (solo para estos servicios externos)**
  No se garantiza la disponibilidad ni el SLA de Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service ni Currency Exchange Service. Sí se garantiza el **comportamiento de TravelHub** en la frontera con estos seis: contención de fallos, recuperación acotada (RTO), no pérdida de eventos críticos (RPO), cumplimiento de seguridad (tokenización, auditoría) y capacidad de cambiar o añadir proveedores sin rediseñar el núcleo.

---

## 4. Estructura de código (integraciones con servicios externos)

La integración con los seis servicios externos se organiza por **puertos** (interfaces en el dominio) y **adaptadores** (implementaciones por proveedor), alineada con el patrón Hexagonal. A continuación, la estructura de código de referencia para la capa de integración y los servicios que la consumen.

```
travelhub-core/
│
├── requirements.txt
│
├── routes/
│   ├── __init__.py
│   ├── search_routes.py
│   ├── inventory_routes.py
│   ├── reservation_routes.py
│   ├── payment_routes.py
│   ├── user_routes.py
│   └── hotel_routes.py
│
├── ports/
│   ├── __init__.py
│   ├── payment_port.py
│   ├── notification_port.py
│   ├── pms_integration_port.py
│   ├── location_port.py
│   ├── storage_port.py
│   └── currency_exchange_port.py
│
├── adapters/
│   ├── __init__.py
│   ├── payment_gateway/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── gateway_client.py
│   │   ├── gateway_adapter.py
│   │   ├── tokenization_handler.py
│   │   └── schemas.py
│   ├── email_sms/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── notification_client.py
│   │   ├── email_sms_adapter.py
│   │   └── schemas.py
│   ├── pms/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── pms_client.py
│   │   ├── pms_adapter.py
│   │   ├── webhook_handler.py
│   │   └── schemas.py
│   ├── maps_location/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── maps_client.py
│   │   ├── location_adapter.py
│   │   └── schemas.py
│   ├── cdn_storage/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── storage_client.py
│   │   ├── cdn_storage_adapter.py
│   │   └── schemas.py
│   └── currency_exchange/
│       ├── __init__.py
│       ├── config.py
│       ├── exchange_client.py
│       ├── currency_exchange_adapter.py
│       └── schemas.py
│
├── search-service/
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── services/
│       │   ├── search_indexer.py
│       │   ├── filter_engine.py
│       │   └── ranking_algorithm.py
│       └── repositories/
│           └── elasticsearch_repo.py
│
├── inventory-service/
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── services/
│       │   ├── pms_sync_manager.py
│       │   ├── availability_engine.py
│       │   └── pricing_engine.py
│       └── repositories/
│           └── inventory_repository.py
│
├── reservation-service/
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── services/
│       │   ├── cart_manager.py
│       │   ├── booking_engine.py
│       │   └── modification_handler.py
│       └── repositories/
│           └── reservation_repository.py
│
├── payment-service/
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── services/
│       │   ├── gateway_adapter.py
│       │   ├── tokenization_service.py
│       │   └── fraud_detection.py
│       └── repositories/
│           └── payment_repository.py
│
├── user-service/
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── services/
│       │   ├── auth_manager.py
│       │   └── profile_manager.py
│       └── repositories/
│           └── user_repository.py
│
├── hotel-service/
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── services/
│       │   ├── hotel_crud_manager.py
│       │   ├── amenities_manager.py
│       │   ├── location_adapter.py
│       │   └── storage_adapter.py
│       └── repositories/
│           └── hotel_repository.py
│
└── state-machine-service/
    └── app/
        ├── main.py
        ├── config.py
        ├── states/
        │   └── ...
        └── clients/
            ├── inventory_client.py
            ├── payment_client.py
            ├── reservation_client.py
            └── user_client.py
```

**Resumen:** Los **puertos** (`ports/`) definen los contratos (PaymentPort, NotificationPort, PMSIntegrationPort, LocationPort, StoragePort, CurrencyExchangePort). Los **adaptadores** (`adapters/`) implementan uno por cada servicio externo (payment_gateway, email_sms, pms, maps_location, cdn_storage, currency_exchange), con config, cliente HTTP/SDK y mapeo. Los microservicios (payment-service, inventory-service, hotel-service, etc.) consumen estos adaptadores vía los puertos; credenciales y URLs se inyectan por configuración en cada adaptador.

---

## Diagramas individuales por servicio (los 6 del diagrama de referencia)

Cada diagrama sigue la **arquitectura hexagonal**: **Núcleo** (hexágono) → **Puerto** (hexágono) → **Adaptador** → **Servicio externo**. Los servicios son los del diagrama de referencia: **Payment Gateway Service**, **Email/SMS Provider Service**, **PMS Integration**, **Maps/Location Service**, **CDN/Storage Service**, **Currency Exchange Service**. A continuación se detallan los seis.

### 1. Payment Gateway Service – Vista hexagonal

```mermaid
flowchart LR
    subgraph NUCLEO["Núcleo - Hexagonal"]
        PS{{Payment Service}}
    end
    subgraph PUERTO["Puerto - Hexagonal"]
        PP{{PaymentPort}}
    end
    subgraph ADAPTER["Adaptador"]
        PA[Payment Gateway Adapter]
    end
    subgraph EXT["External Service - Payment Gateway Service"]
        A[PaymentGatewayController REST API]
        B[Tokenization Handler]
        C[Webhook Receiver]
        D[Settlement Engine]
        E[Refund Manager]
        F[Gateway Adapter Registry]
    end
    PS --> PP --> PA --> A
    PA --> B
    PA --> C
    PA --> D
    PA --> E
    PA --> F
```

### 2. Email/SMS Provider Service – Vista hexagonal

```mermaid
flowchart LR
    subgraph NUCLEO["Núcleo - Hexagonal"]
        NS{{Notificaciones}}
    end
    subgraph PUERTO["Puerto - Hexagonal"]
        NP{{NotificationPort}}
    end
    subgraph ADAPTER["Adaptador"]
        NA[Email/SMS Adapter]
    end
    subgraph EXT["External Service - Email/SMS Provider Service"]
        A[EmailController REST API]
        B[Templates Manager]
        C[Delivery Engine]
        D[Bounce Handler]
        E[Sender Identity Manager]
        F[Audit Log Service]
    end
    NS --> NP --> NA --> A
    NA --> B
    NA --> C
    NA --> D
    NA --> E
    NA --> F
```

### 3. PMS Integration – Vista hexagonal

```mermaid
flowchart LR
    subgraph NUCLEO["Núcleo - Hexagonal"]
        IS{{Inventory Service}}
        HS{{Hotel Service}}
    end
    subgraph PUERTO["Puerto - Hexagonal"]
        PMSP{{PMSIntegrationPort}}
    end
    subgraph ADAPTER["Adaptador"]
        PMSA[PMS Adapter]
    end
    subgraph EXT["External Service - PMS Integration"]
        A[PMS ApiController REST API]
        B[Webhook Emitter]
        C[Catalog Sync Engine]
        D[Availability Engine]
        E[Rates e Inventory Manager]
        F[Auth Manager API Key OAuth]
        G[Booking Confirmation Channel]
    end
    IS --> PMSP
    HS --> PMSP
    PMSP --> PMSA --> A
    PMSA --> B
    PMSA --> C
    PMSA --> D
    PMSA --> E
    PMSA --> F
    PMSA --> G
```

### 4. Maps/Location Service – Vista hexagonal

```mermaid
flowchart LR
    subgraph NUCLEO["Núcleo - Hexagonal"]
        BS{{Booking Service}}
        HS{{Hotel Service}}
    end
    subgraph PUERTO["Puerto - Hexagonal"]
        LP{{LocationPort}}
    end
    subgraph ADAPTER["Adaptador"]
        LA[Maps/Location Adapter]
    end
    subgraph EXT["External Service - Maps/Location Service"]
        A[Geocoding API]
        B[Places API]
        C[Directions API]
        D[Distance Matrix]
        E[Static Maps API]
    end
    BS --> LP
    HS --> LP
    LP --> LA --> A
    LA --> B
    LA --> C
    LA --> D
    LA --> E
```

### 5. CDN/Storage Service – Vista hexagonal

```mermaid
flowchart LR
    subgraph NUCLEO["Núcleo - Hexagonal"]
        HS{{Hotel Service}}
        US{{User Service}}
    end
    subgraph PUERTO["Puerto - Hexagonal"]
        SP{{StoragePort}}
    end
    subgraph ADAPTER["Adaptador"]
        SA[CDN/Storage Adapter]
    end
    subgraph EXT["External Service - CDN/Storage Service"]
        A[Upload API]
        B[CDN Delivery]
        C[Image Transform]
        D[Asset Metadata]
        E[Access Control]
    end
    HS --> SP
    US --> SP
    SP --> SA --> A
    SA --> B
    SA --> C
    SA --> D
    SA --> E
```

### 6. Currency Exchange Service – Vista hexagonal

```mermaid
flowchart LR
    subgraph NUCLEO["Núcleo - Hexagonal"]
        PS{{Payment Service}}
        BS{{Booking Service}}
    end
    subgraph PUERTO["Puerto - Hexagonal"]
        CEP{{CurrencyExchangePort}}
    end
    subgraph ADAPTER["Adaptador"]
        CEA[Currency Exchange Adapter]
    end
    subgraph EXT["External Service - Currency Exchange Service"]
        A[Rates API]
        B[Historical Rates]
        C[Conversion Engine]
        D[Cache Layer]
    end
    PS --> CEP
    BS --> CEP
    CEP --> CEA --> A
    CEA --> B
    CEA --> C
    CEA --> D
```

---

## Diagrama 2 – Detalle por servicio externo (componentes)

Componentes de cada uno de los **seis servicios externos con los que trabajamos** (Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service, Currency Exchange Service). Cada caja es un componente dentro del contenedor del servicio externo.

### Payment Gateway Service

| Componente                          | Descripción                                         |
| ----------------------------------- | ---------------------------------------------------- |
| PaymentGatewayController (REST API) | API para checkout, intents y estado de transacciones |
| Tokenization Handler                | Tokens PCI-DSS; no persiste PAN/CVV                  |
| Webhook Receiver                    | Eventos: payment_intent.succeeded, refunded, dispute |
| Settlement Engine                   | Liquidaciones y payouts; reconciliación <12 h       |
| Refund Manager                      | Reembolsos y reversas vía API del proveedor         |
| Gateway Adapter Registry            | Registro por proveedor (Stripe, MercadoPago)         |

### Email/SMS Provider Service

| Componente                 | Descripción                                        |
| -------------------------- | --------------------------------------------------- |
| EmailController (REST API) | Correos transaccionales                             |
| SMS / Notifications API    | SMS y notificaciones push si el proveedor lo ofrece |
| Templates Manager          | Plantillas por tipo (email, SMS)                    |
| Delivery Engine            | Encolado, envío, reintentos                        |
| Bounce Handler             | Rebotes y exclusión (email)                        |
| Sender Identity Manager    | Dominios verificados, DKIM/SPF (email)              |
| Audit Log Service          | Registro para auditoría (GDPR/LGPD)                |

### PMS Integration

| Componente                     | Descripción                       |
| ------------------------------ | ---------------------------------- |
| PMS ApiController (REST API)   | Catálogo, disponibilidad, tarifas |
| Webhook Emitter                | Cambios inventario/precios (<5 s)  |
| Catalog Sync Engine            | Propiedades y room types           |
| Availability Engine            | Disponibilidad en tiempo real      |
| Rates & Inventory Manager      | Tarifas e inventario por día      |
| Auth Manager (API Key / OAuth) | Autenticación 15+ PMS             |
| Booking Confirmation Channel   | Envío/recepción confirmaciones   |

### Maps/Location Service

| Componente      | Descripción                                            |
| --------------- | ------------------------------------------------------- |
| Geocoding API   | Dirección ↔ coordenadas; validación de direcciones   |
| Places API      | Búsqueda de lugares, hoteles cercanos                  |
| Directions API  | Rutas y navegación                                     |
| Distance Matrix | Tiempos y distancias para múltiples orígenes/destinos |
| Static Maps API | Imágenes de mapas para listados y correos              |

### CDN/Storage Service

| Componente      | Descripción                                     |
| --------------- | ------------------------------------------------ |
| Upload API      | Subida de imágenes (fotos de hoteles, avatares) |
| CDN Delivery    | Entrega de assets con cache y baja latencia      |
| Image Transform | Redimensionado, formatos (WebP), optimización   |
| Asset Metadata  | Metadatos, etiquetas y búsqueda de assets       |
| Access Control  | URLs firmadas, permisos y políticas de acceso   |

### Currency Exchange Service

| Componente        | Descripción                                 |
| ----------------- | -------------------------------------------- |
| Rates API         | Tipos de cambio actuales por par de monedas  |
| Historical Rates  | Histórico para reportes y reconciliación   |
| Conversion Engine | Cálculo de montos en moneda local o de pago |
| Cache Layer       | Cache de tasas para reducir llamadas y coste |

---

## Conclusión

La integración con los **seis servicios externos** (Payment Gateway Service, Email/SMS Provider Service, PMS Integration, Maps/Location Service, CDN/Storage Service, Currency Exchange Service) se apoya en un diseño coherente que responde a los requisitos de TravelHub:

- **Desacoplamiento y mantenibilidad:** Patrón Hexagonal (Ports & Adapters) = cambio o sustitución de proveedores sin tocar el núcleo; integración de un nuevo proveedor (p. ej. pagos) acotada al adaptador (A8, PoC-6).
- **Disponibilidad:** Tácticas de detección (health checks, timeouts), recuperación (reintentos, circuit breaker, DLQ) y prevención (notificaciones asíncronas, validaciones) = contención de fallos externos y contribución a 99,95% mensual, RTO ≤ 15 min y RPO ≤ 5 min.
- **Seguridad:** Tácticas de detección (logs, auditoría), resistencia (tokenización, TLS, credenciales en adaptadores), reacción y recuperación = cumplimiento de PCI-DSS (A4), auditoría (A5) y detección de fraude (A11) en la frontera con terceros.
- **Estructura de código:** Puertos en el dominio, adaptadores por servicio externo y configuración inyectada = pruebas con mocks y cambios localizados por integración.

Cada decisión (patrón, tácticas y organización del código) está justificada por requisitos de calidad y por historias del Backlog de Arquitectura, con beneficios medibles y acotados al comportamiento de TravelHub en la frontera con estos seis servicios externos.
