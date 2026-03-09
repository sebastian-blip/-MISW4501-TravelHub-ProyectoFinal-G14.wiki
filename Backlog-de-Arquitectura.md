# Backlog de Historias de Arquitectura – TravelHub

[Link al tablero](https://github.com/users/sebastian-blip/projects/14/views/1)

---

# 1. Performance (Rendimiento)

## A1 – Tiempo de respuesta en búsquedas

**Como:** Viajero  
**Quiero:** Que las búsquedas de hospedaje respondan en menos de 800 ms  
**Para:** Comparar opciones rápidamente y no abandonar la plataforma

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Usuario desde cliente web o aplicación móvil |
| Estímulo | El usuario realiza una búsqueda de hospedaje |
| Artefacto | Servicio de búsqueda del backend |
| Entorno | Operación normal o alta carga |
| Respuesta | El sistema devuelve una lista paginada de hospedajes |
| Medida de respuesta | El 95% de las respuestas ocurre en menos de 800 ms |

**Criterios de aceptación:**

- El 95% de las búsquedas responde en menos de 800 ms.
- El percentil 99 de búsquedas críticas es menor a 1 segundo.
- Pruebas de carga con simulación de picos estacionales.

**Detalle arquitectónico:**  

- **Indices y optimización de queries:** En la base de datos PostgreSQL se definen índices adecuados para búsquedas rápidas sobre tablas de Viaje y Lugar.
- **Caché de resultados frecuentes:** Se emplea Redis/Memcached en el backend para cachear respuestas y reducir consultas repetidas.
- **EndPoints REST eficientes:** Los microservicios del backend ofrecen endpoints optimizados y paginados, evitando cargas pesadas.
- **Capas de monitoreo:** Se utiliza un APM conectado al backend para monitorear cada búsqueda y alertar ante degradación.
- **Componentes involucrados:** Cliente web y móvil, backend centralizado, caché intermedio (Redis), base de datos PostgreSQL (ver vista de despliegue).

---

# 2. Escalabilidad

## A2 – Escalado automático en temporadas altas

**Como:** Responsable de infraestructura  
**Quiero:** Que la plataforma escale automáticamente ante picos de demanda  
**Para:** Soportar eventos como Semana Santa o Navidad sin rechazar transacciones

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Incremento repentino de usuarios |
| Estímulo | Aumento del número de solicitudes al sistema |
| Artefacto | Infraestructura backend y balanceador de carga |
| Entorno | Temporada alta con alto tráfico |
| Respuesta | Se agregan instancias adicionales del backend |
| Medida de respuesta | El sistema soporta hasta 800 TPM sin degradación |

**Criterios de aceptación:**

- Procesamiento escala de 150 a 800 TPM sin degradación.
- Escalado automático por uso de CPU y latencia.
- Pruebas de estrés documentadas.

**Detalle arquitectónico:**  

- **Autoescalado horizontal:** El backend se despliega en nodos autoescalables en plataformas como AWS/GCP/Heroku; reglas de escalado por CPU y tiempo de respuesta.
- **Orquestador de contenedores:** Uso de Kubernetes (u otro) para gestionar réplicas y distribuir tráfico desde el balanceador de carga.
- **Balanceo de carga:** Configuración centralizada para soportar balanceo entre instancias del backend.
- **Pruebas de estrés:** Simulación de tráfico masivo con herramientas y ajuste dinámico de configuraciones.
- **Monitoreo y logs:** Las transacciones como Reservas y búsquedas se auditan y monitorean para identificar cuellos de botella.

---

# 3. Disponibilidad y Resiliencia

## A3 – Despliegues sin interrupción

**Como:** Operaciones  
**Quiero:** Desplegar versiones sin downtime  
**Para:** No afectar reservas activas

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Equipo de operaciones |
| Estímulo | Despliegue de una nueva versión del sistema |
| Artefacto | Infraestructura de despliegue |
| Entorno | Producción con usuarios activos |
| Respuesta | El sistema mantiene disponibilidad durante el despliegue |
| Medida de respuesta | El servicio permanece disponible sin interrupciones |

**Criterios:**

- Blue-green/canary deployments.
- Rollback en <5 min.
- Health checks obligatorios.

**Detalle arquitectónico:**  

- **Despliegue blue-green/canary:** Integración continua que permite subir una nueva versión a un entorno aislado, dirigir progresivamente tráfico, y revertir si hay errores.
- **Rollback automático:** Scripts y pipelines para deshacer despliegues en minutos en caso de fallas.
- **Health checks robustos:** Antes de redirigir tráfico, se ejecutan pruebas automáticas sobre endpoints de Reserva, Usuario y Viaje.
- **Logs y monitoreo continuo:** Se auditan hits y métricas clave para detectar errores post-despliegue.

---

# 4. Seguridad y Compliance

## A4 – Protección de datos de pago

**Como:** Responsable cumplimiento  
**Quiero:** No almacenar datos de tarjeta  
**Para:** Cumplir PCI-DSS

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Usuario realizando pago |
| Estímulo | Ingreso de datos de tarjeta |
| Artefacto | Sistema de pagos |
| Entorno | Transacción de reserva |
| Respuesta | Datos de pago tokenizados por proveedor externo |
| Medida de respuesta | Ningún dato sensible se almacena en el sistema |

**Criterios:**

- Tokenización obligatoria.
- Encriptación TLS 1.2+ (HTTPS).
- Sin almacenamiento de PAN/CVV.

**Detalle arquitectónico:**  

- **Delegación de procesamiento a proveedores:** El backend nunca almacena ni procesa directamente datos sensibles, usa tokens generados por gateway de pago externo (integrado por API segura).
- **TLS en todos los canales:** Todo el tráfico relacionado con pagos es por HTTPS, cubriendo desde clientes hasta backend y de backend a proveedor externo.
- **Monitor de cumplimiento:** Escaneo de código/infraestructura para asegurar que nunca se registran o almacenan datos sensibles.

---

## A5 – Cumplimiento GDPR y LGPD

**Como:** Usuario  
**Quiero:** Control ley de mis datos  
**Para:** Garantía legal

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Usuario |
| Estímulo | Solicitud de eliminación o acceso a datos |
| Artefacto | Sistema de gestión de datos personales |
| Entorno | Operación normal |
| Respuesta | El sistema procesa la solicitud y registra la acción |
| Medida de respuesta | Cumplimiento de regulación de privacidad |

**Criterios:**

- Derecho al olvido.
- Gestión de consentimientos.
- Registro de accesos.

**Detalle arquitectónico:**  

- **Módulo de anonimización:** Funcionalidad en el backend para anonimizar y borrar definitivamente datos personales al ser requerido.
- **Gestor de consentimientos:** Base de datos centralizada para almacenar consentimientos activos y su histórico.
- **Auditoría de accesos:** Logs para registrar consultas, modificaciones y eliminaciones sobre datos personales (tablas Usuario y Reserva).

---

# 5. Consistencia de Datos

## A6 – Inventario en tiempo real

**Como:** Hotel asociado  
**Quiero:** Disponibilidad actualizada en segundos  
**Para:** Evitar sobreventa

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Sistema del hotel |
| Estímulo | Cambio en disponibilidad de habitaciones |
| Artefacto | Servicio de inventario |
| Entorno | Operación normal |
| Respuesta | Actualización de disponibilidad en la plataforma |
| Medida de respuesta | Actualización reflejada en menos de 5 segundos |

**Criterios:**

- Webhooks para sincronización.
- <5 segundos de latencia.
- Estrategia manejo conflictos.

**Detalle arquitectónico:**  

- **Sincronización con webhooks:** Los hoteles notifican a la plataforma mediante webhooks cuando hay cambios de disponibilidad (check-in/out).
- **Procesamiento asíncrono:** El backend recibe el evento y actualiza en tiempo real tablas de Lugar/Viaje.
- **Gestión de conflictos:** Estrategia de “último evento válido” y reconciliación automática si se detectan inconsistencias.

---

## A7 – Prevención de overbooking

**Como:** Sistema de reservas  
**Quiero:** Bloquear habitación en compra  
**Para:** Prevenir doble reserva

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Usuario |
| Estímulo | Inicio de proceso de reserva |
| Artefacto | Servicio de reservas |
| Entorno | Múltiples usuarios concurrentes |
| Respuesta | Habitación bloqueada temporalmente |
| Medida de respuesta | Solo un usuario puede reservar la habitación |

**Criterios:**

- Bloqueo automático 15 min.
- Liberación automática.
- Auditoría.

**Detalle arquitectónico:**  

- **Locks a nivel base de datos:** Al iniciar proceso de reserva, se bloquean los cupos disponibles para evitar doble asignación, liberándose si no se finaliza en el tiempo estipulado.
- **Cron y expiraciones:** Proceso automático que libera bloqueos al expirar y genera logs de estos eventos.
- **Auditoría completa:** Registro de todos los intentos, bloqueos y liberaciones para consulta y depuración.

---

# 6. Mantenibilidad y Evolución

## A8 – Integración rápida de proveedores de pago

**Como:** Product Owner  
**Quiero:** Integrar nuevo proveedor rapidamente  
**Para:** Ágil ante cambios

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Equipo de desarrollo |
| Estímulo | Integración de nuevo proveedor de pago |
| Artefacto | Servicio de pagos |
| Entorno | Evolución del sistema |
| Respuesta | Se integra proveedor con cambios limitados |
| Medida de respuesta | Integración completada en menos de 40 horas |

**Criterios:**

- API OpenAPI documentada.
- Cambios solo en servicio de pagos.
- >80% pruebas automatizadas.

**Detalle arquitectónico:**  

- **Diseño modular:** Componente de pagos desacoplado con interfaces estándar y documentación generada automáticamente.
- **Pruebas unitarias y de integración:** CI/CD obliga a testear la integración ante cambios.
- **Versión de contratos:** Mantener versiones previas activas hasta migrar todas las dependencias.

---

# 7. Observabilidad y Operación

## A9 – Monitoreo integral del sistema

**Como:** Operaciones  
**Quiero:** Visibilidad total  
**Para:** Detectar problemas antes del usuario

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Sistema de monitoreo |
| Estímulo | Error o degradación del sistema |
| Artefacto | Plataforma de observabilidad |
| Entorno | Operación en producción |
| Respuesta | Generación de alerta y trazabilidad |
| Medida de respuesta | Alertas emitidas antes de impacto al usuario |

**Criterios:**

- Logs centralizados.
- Métricas/alertas por servicio.
- Trazabilidad reservas y pagos.

**Detalle arquitectónico:**  

- **Sistema de logging centralizado:** Uso de ELK/EFK/Datadog para recolectar logs de todos los nodos backend.
- **Dashboards y alertas:** Métricas en Grafana/Prometheus sobre latencia, errores, reservas y pagos.
- **Trazabilidad end-to-end:** Uso de trazas correlacionadas por ID de reserva o transacción.

---

# 8. Detección y Fraude

## A10 – QR Check-in para app móvil

**Como:** Arquitectura  
**Quiero:** QR check-in seguro  
**Para:** Menor espera y sin agentes

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Huésped |
| Estímulo | Escaneo de código QR en el hotel |
| Artefacto | Sistema de check-in |
| Entorno | Operación normal o conectividad limitada |
| Respuesta | Validación del QR y confirmación de check-in |
| Medida de respuesta | Check-in exitoso y QR invalidado |

**Criterios:**

- QR único/temporal por reserva.
- Validación con backend en hotel.
- Expiración y soporte offline.
- Logs completos.

**Detalle arquitectónico:**  

- **Generación segura de QR:** Cada Reserva (core) genera un código QR único y firmado (JWT o similar) solo válido por un tiempo determinado.
- **Validación dual:** Los dispositivos hoteleros pueden validar contra el backend (en línea) o con caché temporal si hay baja conectividad.
- **Expiración automática:** El backend marca el QR como usado tras el primer check-in válido y sincroniza si hubo uso offline para evitar reuso.
- **Auditoría:** Logging para cada acción de check-in asociada a la Reserva, Usuario y momento de operación.

---

## A11 – Detección temprana de fraude

**Como:** Seguridad  
**Quiero:** Alertar transacciones sospechosas casi en tiempo real  
**Para:** Prevenir fraude

### Escenario de atributo de calidad

| Elemento | Descripción |
|---|---|
| Fuente | Sistema de monitoreo de pagos |
| Estímulo | Transacción con patrón sospechoso |
| Artefacto | Motor de detección de fraude |
| Entorno | Procesamiento de pagos |
| Respuesta | Generación de alerta |
| Medida de respuesta | Detección en menos de 2 segundos |

**Criterios:**

- Alertas automáticas.
- <2 segundos reacción.
- Auditoría.

**Detalle arquitectónico:**  

- **Motor de reglas/análisis ML:** Backend evalúa cada movimiento relevante en Reservas y pagos, usando heurísticas y/o modelos ML entrenados.
- **Alerta y escalamientos automáticos:** Si se detecta anomalía o patrón sospechoso, se crea un alerta que puede escalarse según nivel crítico.
- **Endpoint de administración y consulta:** Los operadores acceden por un dashboard central a los eventos y alertas generadas.
- **Auditoría completa de incidentes:** Cada alerta y acción tomada queda registrada, permitiendo trazabilidad e investigación forense.
- **Prevención de falsos positivos:** El motor refina sus reglas y aprende de feedback operacional para evitar bloqueos injustificados de usuarios legítimos.