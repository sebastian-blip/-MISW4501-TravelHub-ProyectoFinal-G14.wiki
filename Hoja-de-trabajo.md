Fuente de trabajo: [Backlog de arquitectura](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Backlog-de-Arquitectura)

```mermaid
graph TD
    A[Atributos de Calidad<br/>TravelHub] --> B[NIVEL 1 - CRÍTICOS]
    A --> C[NIVEL 2 - IMPORTANTES]
    A --> D[NIVEL 3 - DESEABLES]
    
    B --> B1[Availability<br/>Uptime ≥99.95%<br/>RTO ≤15 min<br/>RPO ≤5 min]
    B --> B2[Security<br/>PCI-DSS 3.2.1<br/>Tokenización 100%<br/>TLS 1.2+ / AES-256]
    
    C --> C1[Performance<br/>Búsqueda ≤800ms<br/>Reserva ≤1.5s<br/>Pago ≤3s]
    C --> C2[Scalability<br/>150→800 TPM<br/>Autoescalado<br/>Horizontal]
    C --> C3[Modifiability<br/>Nuevo pago ≤40h<br/>Microservicios<br/>APIs REST]
    
    D --> D1[Interoperability<br/>Sync PMS real-time<br/>Webhooks<br/>6 monedas]
    D --> D2[Testability<br/>Cobertura ≥80%<br/>CI/CD<br/>Auto-rollback]
    D --> D3[Observability<br/>Health checks 10s<br/>Logs/Métricas<br/>Alertas <2s]
    D --> D4[Usability<br/>Abandono 8-10%<br/>Hold 15min<br/>Web + Mobile]
    
    style B fill:#ffebee,stroke:#c53030,stroke-width:3px
    style B1 fill:#ffebee,stroke:#c53030,stroke-width:2px
    style B2 fill:#ffebee,stroke:#c53030,stroke-width:2px
    
    style C fill:#fff3e0,stroke:#dd6b20,stroke-width:3px
    style C1 fill:#fff3e0,stroke:#dd6b20,stroke-width:2px
    style C2 fill:#fff3e0,stroke:#dd6b20,stroke-width:2px
    style C3 fill:#fff3e0,stroke:#dd6b20,stroke-width:2px
    
    style D fill:#e8f5e9,stroke:#2f855a,stroke-width:3px
    style D1 fill:#e8f5e9,stroke:#2f855a,stroke-width:2px
    style D2 fill:#e8f5e9,stroke:#2f855a,stroke-width:2px
    style D3 fill:#e8f5e9,stroke:#2f855a,stroke-width:2px
    style D4 fill:#e8f5e9,stroke:#2f855a,stroke-width:2px
```

##  Requisito de Calidad 1: Rendimiento (Performance)

El sistema debe responder de forma rápida y consistente bajo condiciones normales y de alta carga, garantizando una experiencia competitiva para el usuario.

---

### Escenario de Calidad 1.1 – Búsqueda de hospedaje bajo carga normal

Fuente del estímulo: Usuario final  
Estímulo: El usuario realiza una búsqueda de hospedaje por ciudad, fechas y capacidad  
Entorno: Operación normal del sistema  
Artefacto afectado: Motor de búsqueda y disponibilidad  
Respuesta: El sistema procesa la consulta y retorna los resultados ordenados  
Medida de respuesta:  
- Tiempo de respuesta menor a 800 ms en el 95% de las solicitudes  
- Resultados consistentes con el inventario actual  

---

### Escenario de Calidad 1.2 – Consulta de disponibilidad en tiempo real durante picos de tráfico

Fuente del estímulo: Usuario final  
Estímulo: El usuario consulta disponibilidad de una propiedad específica  
Entorno: Pico de tráfico estacional (Semana Santa / Navidad)  
Artefacto afectado: Servicio de disponibilidad e inventario  
Respuesta: El sistema valida disponibilidad en tiempo real y responde sin bloqueo  
Medida de respuesta:  
- Tiempo de respuesta menor a 200 ms en el percentil 99  
- No se presentan errores de timeout  
- No se generan inconsistencias de inventario  

---

## Requisito de Calidad 2: Disponibilidad y Resiliencia

El sistema debe mantenerse operativo ante fallos de infraestructura o despliegues, garantizando continuidad del negocio y confianza del usuario.

---

### Escenario de Calidad 2.1 – Falla de una región completa

Fuente del estímulo: Infraestructura (proveedor cloud)  
Estímulo: Caída total de una región de despliegue  
Entorno: Operación en producción  
Artefacto afectado: Plataforma completa de reservas  
Respuesta: El tráfico es redirigido automáticamente a otra región activa  
Medida de respuesta:  
- Tiempo máximo de recuperación (RTO) menor o igual a 15 minutos  
- Pérdida máxima de datos (RPO) menor o igual a 5 minutos  
- El usuario puede continuar realizando reservas  

---

### Escenario de Calidad 2.2 – Despliegue de una nueva versión del sistema

Fuente del estímulo: Equipo de DevOps  
Estímulo: Despliegue de una nueva versión del backend  
Entorno: Producción con usuarios activos  
Artefacto afectado: Servicios de búsqueda, reservas y pagos  
Respuesta: La nueva versión se despliega sin interrumpir el servicio  
Medida de respuesta:  
- No hay downtime percibido por el usuario  
- Las reservas en curso no se ven afectadas  
- En caso de error, rollback automático en menos de 5 minutos  

---


### Escenario de Calidad A3.1 – Despliegue de nueva versión en producción

**Fuente del estímulo:** Equipo de operaciones/DevOps  
**Estímulo:** Se despliega una nueva versión del servicio de reservas en producción  
**Entorno:** Sistema en operación con reservas activas siendo procesadas  
**Artefacto afectado:** Servicio de reservas y carrito de compra  
**Respuesta:** El sistema mantiene ambas versiones activas temporalmente, redirige tráfico gradualmente a la nueva versión y mantiene la versión anterior disponible  
**Medida de respuesta:**
- 0% de downtime durante el despliegue
- Health checks validados exitosamente antes de exponer tráfico
- Reservas activas no son interrumpidas ni perdidas


### Escenario de Calidad A10.1 – Check-in exitoso con QR en condiciones normales

**Fuente del estímulo:** Huésped con reserva confirmada  
**Estímulo:** El huésped escanea el código QR desde su aplicación móvil en el dispositivo del hotel  
**Entorno:** Sistema en operación normal con conectividad estable  
**Artefacto afectado:** Aplicación móvil, servicio de check-in, base de datos de reservas  
**Respuesta:** El sistema valida el QR contra el backend, verifica la reserva, marca el check-in como completado y actualiza el estado de la habitación  
**Medida de respuesta:**
- Validación del QR completada en menos de 2 segundos
- Estado de reserva actualizado en tiempo real
- Código QR invalidado inmediatamente después del check-in exitoso
- Notificación de confirmación enviada al huésped en menos de 3 segundos

---

### Escenario de Calidad A10.2 – Check-in con conectividad intermitente

**Fuente del estímulo:** Huésped con reserva confirmada  
**Estímulo:** El huésped escanea el código QR pero el dispositivo del hotel tiene conectividad intermitente con el backend  
**Entorno:** Conectividad de red inestable o temporalmente no disponible  
**Artefacto afectado:** Dispositivo de check-in del hotel, caché local, cola de sincronización  
**Respuesta:** El sistema valida el QR contra datos en caché local, registra el check-in localmente y encola la operación para sincronización cuando se recupere la conectividad  
**Medida de respuesta:**
- Validación local del QR completada en menos de 1 segundo
- Check-in registrado localmente con timestamp preciso
- Sincronización automática con backend en menos de 30 segundos tras recuperar conectividad
- Conflictos detectados y resueltos automáticamente o escalados si es necesario
- 0 check-ins duplicados para la misma reserva

---

---

### Escenario de Calidad A3.2 – Rollback automático por fallo detectado

**Fuente del estímulo:** Sistema de monitoreo  
**Estímulo:** La nueva versión desplegada presenta tasa de error superior al 5% en health checks  
**Entorno:** Despliegue canary con 10% del tráfico en nueva versión  
**Artefacto afectado:** Servicio de pagos  
**Respuesta:** El sistema detecta la anomalía, detiene el tráfico a la nueva versión y revierte al 100% del tráfico a la versión anterior  
**Medida de respuesta:**
- Rollback completado en menos de 5 minutos
- Menos del 10% de las transacciones afectadas durante la ventana de detección
- Alertas automáticas enviadas al equipo de operaciones

---

## Requisito de Calidad: Seguridad (Security)
El sistema debe proteger los datos sensibles de los usuarios, especialmente información de pago, cumpliendo con estándares internacionales y minimizando la exposición a riesgos de seguridad.

---

### Escenario de Calidad A4.1 – Procesamiento de pago con tokenización

**Fuente del estímulo:** Usuario final  
**Estímulo:** El usuario ingresa datos de tarjeta de crédito para completar una reserva  
**Entorno:** Operación normal del sistema, comunicación con pasarela de pago  
**Artefacto afectado:** Servicio de pagos, base de datos de transacciones  
**Respuesta:** Los datos de tarjeta son enviados directamente a la pasarela de pago mediante TLS 1.2+, se recibe un token y solo este token se almacena en la base de datos  
**Medida de respuesta:**
- 0 instancias de PAN o CVV almacenados en base de datos
- 100% de comunicaciones cifradas con TLS 1.2 o superior
- Token recibido y almacenado en menos de 3 segundos
- Cumplimiento verificable de PCI-DSS 3.2.1

---

### Escenario de Calidad A4.2 – Intento de acceso no autorizado a datos de pago

**Fuente del estímulo:** Atacante externo  
**Estímulo:** Un atacante intenta acceder directamente a la base de datos de transacciones mediante inyección SQL  
**Entorno:** Sistema bajo ataque, operación normal para usuarios legítimos  
**Artefacto afectado:** Base de datos de transacciones, servicio de pagos  
**Respuesta:** El sistema bloquea la inyección SQL, registra el intento de intrusión, y al acceder a la base de datos solo encuentra tokens (no datos reales de tarjetas)  
**Medida de respuesta:**
- 0 datos sensibles de pago expuestos (solo tokens sin valor)
- Intento de ataque registrado en logs de auditoría en menos de 2 segundos
- Alerta de seguridad generada automáticamente
- Sistema mantiene operación normal para usuarios legítimos

## Requisito de Calidad: Privacidad y Protección de Datos

El sistema debe garantizar derechos de los titulares (eliminación, portabilidad, control de consentimientos), detección y respuesta ante brechas, y ofrecer auditoría/integridad de accesos conforme a GDPR/LGPD.

### A5.1 — Derecho al olvido (solicitud de eliminación)
- Fuente: Usuario final  
- Estímulo: Solicitud de eliminación definitiva de datos personales.  
- Entorno: Producción con datos distribuidos (BD principal, caches, backups, logs).  
- Artefacto afectado: Datos personales en bases de datos y sistemas secundarios.  
- Respuesta: Iniciar flujo de eliminación/anonimización y registrar el evento.  
- Medidas:
  - Eliminación/anonimización en sistemas activos ≤ 30 días (o plazo legal aplicable).
  - APIs y listados dejan de retornar datos identificables.
  - Registro en audit log inmutable.


### A5.2 — Gestión inmediata de consentimientos
- Fuente: Usuario / UI de ajustes  
- Estímulo: Aceptación o revocación de consentimientos .  
- Entorno: App/web en producción.  
- Artefacto afectado: Módulo de consentimientos.  
- Respuesta: Actualizar estado de consentimiento y respetar la preferencia de forma inmediata.  
- Medidas:
  - Cambio efectivo en el sistema principal.
  - Registro en audit log.


### A5.3— Registro auditado de accesos a datos
- Fuente: Equipo de cumplimiento / auditor  
- Estímulo: Solicitud de revisión de accesos a datos personales.  
- Entorno: Operación normal.  
- Artefacto afectado: Audit logs y registros de acceso.  
- Respuesta: Proveer logs inmutables y buscables que muestren accesos con trazabilidad.  
- Medidas:
  - Respuesta a consulta de auditoría con evidencia completa.


## Requisito de Calidad: Inventario en tiempo real (Consistencia y Disponibilidad de Inventario)


El sistema debe reflejar y mantener el inventario actualizado en tiempo real ante eventos externos, picos de actualizaciones y fallos parciales de partners, garantizando consistencia, idempotencia y reconciliación.

### A6.1 — Recepción y normalización de webhooks 
- Fuente del estímulo: Partner / PMS (webhook)  
- Estímulo: El partner envía un webhook indicando un cambio de disponibilidad/tarifa/estado para un resource_id (habitación/SKU).  
- Entorno: Producción / staging con partners que envían webhooks.  
- Artefacto afectado: Webhook handler (adaptador), pipeline de colas, servicio de disponibilidad.  
- Respuesta: El adaptador valida firma/schema, responde ACK, normaliza payload y encola el evento para procesamiento.  
- Medidas de respuesta:
  - ACK (HTTP 200) al partner en < 2 s para webhooks válidos (medible).  
  - Inicio de procesamiento (T2): 95% de eventos comienzan a procesarse < 5 s desde recepción por el adaptador.  
  - > 98% de webhooks válidos normalizados y encolados sin error.  
  - 100% de webhooks con firma inválida o schema roto rechazados y registrados.

### A6.2 — Conversión de tarifas a múltiples monedas
- Fuente del estímulo: Sistema / partner / cambio de tarifa  
- Estímulo: Cambio de tarifa en moneda local del hotel o solicitud de cálculo de tarifa para mostrarse en la moneda del usuario.  
- Entorno: Producción con múltiples monedas (USD, ARS, CLP, PEN, COP, MXN, etc.) y fluctuación de tipo de cambio.  
- Artefacto afectado: Servicio de precios / motor de conversión de moneda (apis de cotizaciòn)
- Respuesta: El sistema convierte tarifas usando cotizaciones válidas usando apis de cotizaciòn
- Medidas de respuesta:
  - Latencia de conversión: 95% de conversiones completadas < 200 ms
  - Consistencia E2E: precio mostrado en búsqueda = precio aplicado en checkout.  

### A6.3 — Estrategia de resolución de conflictos
- Fuente del estímulo: Sistema
- Estímulo: Sistema detecta que una habitación está siendo vendida simultáneamente en dos canales
- Entorno: Producción .
- Artefacto afectado: Servicio de resolución de conflictos / inventario, reconciliador.
- Respuesta: El Sistema debe implementar estrategias de fallback (ofrecer habitación similar, avisar al cliente, etc.).
- Medidas de respuesta:
  - El sistema debe ejecutar la estrategia de fallback en (reasignación, oferta alternativa o bloqueo).
  - El conflicto debe ser detectado en segundos desde que se recibe el segundo intento de venta.

## Requisito de Calidad: Prevención de overbooking 

### Escenario de Calidad A7.1 - Integridad del bloqueo - (Seguridad)  

- Fuente: Usuario autenticado
- Estímulo: Intenta modificar el identificador de habitación bloqueada mediante manipulación del request
- Artefacto: Servicio de bloqueo de habitaciones
- Ambiente: Sistema en operación normal
- Respuesta: El sistema valida que el usuario solo pueda bloquear la habitación seleccionada y no permite manipulación
- Medida de la respuesta: 100% de intentos de manipulación son rechazados

### Escenario de Calidad A7.2 - Liberación automática ante una falla - (Disponibilidad)

- Fuente: Falla del sistema o cierre inesperado del navegador del usuario
- Estímulo: El usuario abandona el proceso de reserva sin completar el pago
- Artefacto: Servicio de bloqueo temporal de habitaciones
- Ambiente: Sistema en operación normal
- Respuesta: El sistema libera automáticamente el bloqueo al expirar el tiempo
- Medida de la respuesta: 100% de bloqueos expirados son liberados sin intervención manual 

## Requisito de Calidad: Monitoreo integral del sistema

### Escenario de Calidad A9.1 - Auditoría y trazabilidad completa de transacciones sensibles - (Seguridad)  

- Fuente: Usuario autenticado o servicio interno autorizado
- Estímulo: Realiza una operación sobre datos sensibles, como una reserva o pago  
- Artefacto: Sistema de reservas
- Ambiente: Operación normal en ambiente de producción con múltiples usuarios concurrentes
- Respuesta: El sistema registra automáticamente el evento en el sistema centralizado de logs incluyendo id del usuario usuario o servicio, timestamp exacto del evento, dirección IP de origen, id de la transacción y servicio involucrado
- Medida de la respuesta: El 100% de las transacciones sensibles deben quedar registradas

### Escenario de Calidad A9.2 - Disponibilidad continua del sistema de monitoreo y trazabilidad - (Disponibilidad)  

- Fuente:  Fallo de un componente del sistema de monitoreo
- Estímulo: Un servicio de monitoreo o auditoria falla o deja de responder 
- Artefacto: Sistema de observabilidad centralizado
- Ambiente: Operación normal en ambiente de producción con múltiples servicios activos
- Respuesta: Detecta automáticamente la falla del componente y continúa registrando logs, métricas y trazas sin pérdida de información.
- Medida de la respuesta: El sistema debe mantener el 99.9% de disponibilidad del servicio de monitoreo o auditoria.

## Requisito de Calidad: Seguridad (Latencia)

El sistema debe incluir la métrica de tiempo de respuesta para detección de fraude, de modo que las anomalías se señalen con la rapidez necesaria para una respuesta operativa efectiva.

---

### Escenario de Calidad A4.3 – Alerta de anomalías de detección de fraude

**Fuente del estímulo:** Sistema de detección de fraude / transacción sospechosa**Estímulo:** El sistema identifica un evento o patrón anómalo asociado a posible fraude (p. ej. transacción inusual, uso de tarjeta en múltiples países en corto tiempo)**Entorno:** Operación normal en producción, con transacciones en curso**Artefacto afectado:** Servicio de detección de anomalías, sistema de alertas, logs de auditoría**Respuesta:** El sistema genera y envía la alerta de anomalía a los canales configurados (equipo de seguridad, dashboard, etc.)**Medida de respuesta:**

- La alerta de anomalía de detección de fraude se emite en menos de 2 segundos desde la identificación del evento
- El evento queda registrado en logs de auditoría con timestamp
- Los operadores pueden consultar el detalle de la alerta sin degradar el servicio para usuarios legítimos

---

## Requisito de Calidad: Mantenibilidad (Modifiability)

El sistema debe permitir realizar modificaciones acotadas en tiempo (menos de x horas/hombre) sin impactar el resto de la plataforma, mediante arquitectura desacoplada, APIs documentadas y cambios localizados, de modo que se puedan validar los ASR de mantenibilidad del proyecto (p. ej. [Historia A8](Backlog-de-Arquitectura)).

---

### Escenario de Calidad A8.1 – Integración de un nuevo proveedor de pago en menos de 40 H/H

**Fuente del estímulo:** Product Owner / equipo de producto  
**Estímulo:** Se requiere integrar un nuevo proveedor de pago (p. ej. PayPal para un país nuevo o pasarela local) para responder a demanda del mercado.  
**Entorno:** Sistema en producción con al menos un proveedor de pago ya integrado; APIs del nuevo proveedor disponibles y documentadas.  
**Artefacto afectado:** Servicio de pagos, adaptadores (puertos y adaptadores), configuración; no se modifica el núcleo de reservas ni otros microservicios.  
**Respuesta:** Un desarrollador con conocimiento del dominio de pagos implementa el nuevo adaptador, lo registra en configuración, ejecuta pruebas automatizadas y despliega el cambio; el resto del sistema permanece sin cambios.  
**Medida de respuesta:**
- Tiempo total de implementación (diseño del adaptador, código, pruebas unitarias/integración, documentación OpenAPI y despliegue) menor o igual a 40 horas/hombre.
- Cambios limitados al servicio de pagos y al nuevo adaptador (sin modificar servicios de búsqueda, reservas ni otros módulos).
- Cobertura de pruebas automatizadas del nuevo adaptador mayor o igual al 80%.
- Cumplimiento verificable con los criterios de aceptación de la [Historia A8](Backlog-de-Arquitectura).

---

### Escenario de Calidad A8.2 – Modificación de regla de negocio o política en un módulo acotado en menos de 24 H/H

**Fuente del estímulo:** Product Owner / negocio  
**Estímulo:** Se requiere cambiar una regla de negocio localizada (p. ej. política de cancelación, umbral de comisión, o plantilla de notificación) que está encapsulada en un solo servicio o módulo.  
**Entorno:** Operación normal; la regla está documentada y el cambio no afecta contratos de API públicos entre servicios.  
**Artefacto afectado:** Un único microservicio o módulo (reservas, notificaciones o configuración); no se modifican otros servicios.  
**Respuesta:** Un desarrollador localiza la regla, realiza el cambio, actualiza pruebas y despliega; el resto de la plataforma no requiere cambios.  
**Medida de respuesta:**
- Tiempo total de implementación (análisis, cambio de código, pruebas y despliegue) menor o igual a 24 horas/hombre para cambios que no alteran contratos entre servicios.
- Cambios limitados a un único servicio o módulo; sin cambios en otros microservicios.
- Regresión detectada por suite de pruebas automatizadas existente; cero incidentes en producción atribuibles al cambio en la ventana de validación definida.
- Permite validar el ASR de mantenibilidad: modificaciones localizadas realizables en menos de x H/H según tipo de cambio (en este escenario, ≤ 24 H/H para reglas acotadas).
---