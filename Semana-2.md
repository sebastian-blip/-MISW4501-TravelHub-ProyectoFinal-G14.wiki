# Entregable Semana 2

# EDT
[EDT - Travelhub.docx](https://docs.google.com/document/d/1aFsL2Po5svG6X0eYjMUy1AwjIZN-K3s5/edit?usp=sharing&ouid=103348732838377989059&rtpof=true&sd=true)

# Experimentaciòn De Arquitectura

* PoC-1 Búsquedas (latencia y rendimiento)
* PoC-2 Autoescalado para temporadas altas
* PoC-3 Despliegues sin interrupción (blue/green / canary)
* PoC-4 Tokenización / protección de datos de pago
* PoC-5 Cumplimiento GDPR / LGPD (eliminación y auditoría)
* PoC-6 Integración rápida de proveedores de pago (adapter)
* PoC-7 Observabilidad integral (métricas, logs, trazas)
* PoC-8 Persistencia: pruebas de SQL vs NoSQL (consistencia y rendimiento)
* PoC-9 Capa de caché (Redis / CDN)
* PoC-10 Mensajería y broker (throughput y semántica de entrega)

# Objetivos y Restricciones

## Objetivos de Negocio

- Incrementar los ingresos anuales en al menos 25% en los próximos 3 años, mediante mejora en conversión y reducción de abandonos.
- Reducir la tasa de abandono de carrito del 25–30% actual a un máximo del 8–10%, mejorando tiempos de respuesta y experiencia de usuario.

## Restricciones de Negocio 

- Presupuesto limitado, por lo que se deben priorizar tecnologías open-source y una implementación incremental (MVP).
- Demostración funcional obligatoria en 16 semanas para habilitar inversión adicional.

## Restricciones de Tecnologia

- Arquitectura cloud-agnostic, aunque inicialmente desplegada en AWS.
- Migración gradual, el sistema actual debe seguir operativo durante la transformación.

## Requisitos de Calidad

### Rendimiento y Tiempo de Respuesta
El sistema TravelHub debe garantizar tiempos de respuesta que permitan una experiencia de usuario fluida y competitiva frente a plataformas líderes del mercado.

Criterios de calidad:
- El 95% de las búsquedas de hospedaje debe responder en menos de 800 milisegundos.
- Las consultas de disponibilidad en tiempo real deben responder en menos de 200 milisegundos (percentil 99).
- El historial de reservas de un usuario debe cargar en menos de 1 segundo (percentil 95).
- Los tiempos de respuesta deben mantenerse bajo carga estacional y picos de tráfico.

---

### Disponibilidad, Confiabilidad y Resiliencia
El sistema TravelHub debe operar de forma continua y tolerante a fallos para asegurar la continuidad del negocio y la confianza de usuarios y hoteles.

Criterios de calidad:
- Disponibilidad mínima del sistema del 99.95% mensual.
- Capacidad de recuperación ante fallos con un RTO menor o igual a 15 minutos.
- Pérdida máxima de datos (RPO) menor o igual a 5 minutos.
- Despliegues de nuevas versiones sin interrupción del servicio (zero-downtime).

### Seguridad

El sistema TravelHub debe garantizar la protección de datos sensibles, el cumplimiento normativo y la detección temprana de amenazas, de modo que las anomalías se señalen con la rapidez necesaria para una respuesta operativa efectiva.

Criterios de calidad:

- El sistema debe alertar anomalías de detección de fraude en menos de 2 segundos.
- Cumplimiento PCI-DSS para datos de pago (sin almacenamiento de datos de tarjeta en texto plano).
- Encriptación end-to-end en la transmisión de datos de tarjeta.
- Trazabilidad y auditoría de accesos a datos personales para cumplimiento GDPR/LGPD.
# Backlog de Architectura

[Backlog Arquitectura](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Backlog-de-Arquitectura)



# 4 Vision de arquitectura

## 4.1 Definición del problema

### 4.1.1 Contexto del Problema

**TravelHub** es una plataforma de reservas de hospedaje que debe competir en un mercado saturado donde los usuarios demandan:

- *Experiencia rápida y fluida* en búsquedas y reservas
- **Disponibilidad multi-canal** (Web y Móvil)
- **Seguridad en transacciones** financieras
- **Disponibilidad 24/7** sin interrupciones
- **Gestión eficiente** para hoteles

### 4.1.2 Problemas de Negocio Identificados

| #      | Problema                                   | Impacto en el Negocio                                                               | Desafío Arquitectónico                                                                                          |
| ------ | ------------------------------------------ | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **P1** | **Búsquedas lentas con múltiples filtros** | Usuarios abandonan la plataforma (alta tasa de rebote)                              | Necesidad de motor de búsqueda optimizado que soporte filtros complejos (ubicación, fechas, amenidades, precio) |
| **P2** | **Overbooking** (doble reserva)            | Pérdida de confianza del usuario y del hotel, reclamaciones, reembolsos             | Sistema de bloqueo temporal de inventario con manejo de concurrencia                                            |
| **P3** | **Experiencia móvil pobre**                | 60% de usuarios reservan desde móvil, experiencia deficiente = pérdida de ventas    | Arquitectura que soporte capacidades nativas móviles (offline, push, QR)                                        |
| **P4** | **Falta de visibilidad para hoteles**      | Hoteles no pueden gestionar eficientemente sus reservas                             | Portal dedicado con dashboard en tiempo real y reportes                                                         |
| **P5** | **Fraude y accesos no autorizados**        | Pérdida financiera, robo de datos, daño reputacional                                | Sistema de detección de anomalías y monitoreo de seguridad                                                      |
| **P6** | **Comunicación asincrónica deficiente**    | Usuario no recibe confirmaciones a tiempo, hoteles no se enteran de nuevas reservas | Arquitectura de eventos con notificaciones push y email                                                         |
| **P7** | **Escalabilidad en temporadas altas**      | Sistema colapsa en picos de demanda (vacaciones, eventos)                           | Arquitectura escalable horizontalmente con manejo de carga                                                      |

### 4.1.3 Objetivos de Arquitectura

**Desde la perspectiva arquitectónica, el sistema debe:**

*Objetivo 1: Alta Disponibilidad*

- Arquitectura distribuida con redundancia

*Objetivo 2: Rendimiento Óptimo*

- Búsquedas responsivas
- &#x20;Carga de páginas eficiente
- &#x20;Procesamiento de pagos confiable

*Objetivo 3: Escalabilidad*

- Soportar crecimiento de usuarios sin rediseño
- Auto-scaling en picos de demanda

*Objetivo 4: Seguridad*

- Cumplimiento PCI-DSS para pagos
- Encriptación end-to-end
- Detección proactiva de amenazas

*Objetivo 5: Mantenibilidad*

- Arquitectura desacoplada (microservicios o modular)
- CI/CD para despliegues continuos
- Monitoreo y observabilidad

---

## 4.2 Objectivos de los stakeholders

## 4.2.1. STAKEHOLDERS INTERNOS

### María González - Directora General

- Reducir los abandonos de carrito al 8-10% este año (actualmente 25-30%)
- Recuperar aproximadamente USD00,000 anuales perdidos por abandonos
- Incrementar ingresos anuales en 25% durante los próximos 3 años
  - Año actual: 1.6M
  - Año 1: 4.5M
  - Año 2: 0.6M
  - Año 3: 00.7M
- Reducir costos operativos en 15% a través de automatización y eficiencia

---

### Carlos Mendoza - VP de Tecnología y Operaciones

- Reducir pérdidas por fraude de aproximadamente 80,000 USD anuales
- Reducir falsas declinaciones del 12% de transacciones legítimas
- Lograr escalabilidad para soportar 30% de crecimiento anual
- Pasar de procesar 150-200 reservas por minuto en promedio a picos de 400 (el sistema original fue diseñado para 50)
- Reducir tiempo para agregar nuevo proveedor de pago de 6-8 semanas
- Resolver la deuda técnica acumulada en 5 años
- Evitar que en 18 meses el sistema sea completamente insostenible

---

### Laura Fernández - Gerente de Producto y Crecimiento

- Reducir tiempo de búsqueda de 3-5 segundos (competidores Booking y Airbnb lo hacen en menos de 1 segundo)
- Reducir tiempo de carga de histórico de 6-8 segundos
- Reducir abandonos de carrito del 25-30% al 8-10%
- Acelerar implementación de nuevas features (ejemplo: agregar PayPal local para Argentina que actualmente toma 6-8 semanas de desarrollo)
- Poder innovar rápidamente en el mercado

---

### Roberto Díaz - Responsable de Infraestructura y DevOps

- Eliminar rechazos del 35-40% de peticiones durante 2-3 horas en temporadas altas (Semana Santa, Navidad)
- Reducir CPU de base de datos que llega al 85% entre las 7-9 PM
- Escalar el sistema sin invertir millones en infraestructura
- Reducir downtime de mantenimiento de 2-4 horas actuales
- Implementar despliegues sin downtime
- Mejorar RTO (Recovery Time Objective) que actualmente es superior a 4 horas
- Implementar backups geo-distribuidos (actualmente todo en AWS us-east-1)

---

### Miguel Torres - Gerente de Hoteles Partners

- Eliminar sobreventa (overbooking) causada por integraciones que se ejecutan cada 2-3 horas
- Evitar vender habitaciones que ya están ocupadas
- Capturar ofertas especiales que actualmente no se conocen porque no se actualizan a tiempo
- Mejorar relación con 1,200 hoteles asociados que se quejan de que TravelHub sobrevende
- Automatizar integraciones con 15+ proveedores de PMS (actualmente manuales o con scripts)

---

### Sandra López - Servicio al Cliente

**Objetivos mencionados en el documento:**
- Reducir 50-80 tickets diarios sobre inconsistencias
- Reducir tiempos de resolución de 4-8 horas a minutos
- Automatizar trabajo que actualmente requiere llamar al hotel por teléfono
- Reducir el 15% de cancelaciones rechazadas incorrectamente por inconsistencias de datos
- Tener visibilidad del estado real de las reservas

---

### Javier Ríos - Responsable de Cumplimiento y Seguridad

- Lograr cumplimiento PCI-DSS 3.2.1 (actualmente NO cumple en todos los países)
- Eliminar almacenamiento de datos de tarjeta de crédito en texto plano
- Mitigar riesgo de los tres incidentes de seguridad en últimos 18 meses:
  - Robo de credenciales administrativas
  - Ataque man-in-the-middle interceptando datos de tarjeta
- Lograr cumplimiento GDPR (Europa) y LGPD (Brasil)
- Reducir riesgo legal y reputacional
- Implementar encriptación end-to-end en transmisión de datos de tarjeta

---

## 4.2.2. STAKEHOLDERS EXTERNOS

### Hoteles y Hospedajes Asociados (1,200 propiedades)

- Evitar sobreventa que los obliga a rechazar reservas o incumplir con clientes
- Recibir sincronización en tiempo real de sus sistemas PMS con TravelHub
- Reducir tiempo de reconciliación de pagos (actualmente 5-7 días)
- Tener visibilidad de sus reservas en TravelHub
- Poder gestionar tarifas y disponibilidad fácilmente
- Acceder a reportes de ocupación e ingresos

---

### Viajeros Finales (450,000 registrados activos)

**Objetivos inferidos del documento:**
- Encontrar hospedaje rápidamente (sin esperar 3-5 segundos en búsqueda)
- Ver su histórico de reservas rápido (no 6-8 segundos)
- Poder cambiar fechas o cancelar fácilmente
- Pagos sean procesados correctamente (no el 12% de falsas declinaciones actual)
- Tener confirmación rápida por email


**Problemas actuales mencionados:**
- 25-30% abandonan el carrito por lentitud del sistema
- Sistema tarda 3-5 segundos en mostrar resultados de búsqueda
- Histórico tarda 6-8 segundos en cargar

---
## 4.3 Riesgos 

### 4.3.1 Matriz de Riesgos

| ID     | Riesgo                                           | Probabilidad | Impacto | Severidad      |
| ------ | ------------------------------------------------ | ------------ | ------- | -------------- |
| **R1** | **Fallo en integración de pagos**                | Media        | Alto    | 🔴 **Crítico** |
| **R2** | **Pérdida de datos de reservas**                 | Baja         | Crítico | 🔴 **Crítico** |
| **R3** | **Ataques DDoS**                                 | Alta         | Alto    | 🔴 **Crítico** |
| **R4** | **Overbooking por concurrencia**                 | Alta         | Alto    | 🔴 **Crítico** |
| **R5** | **Búsquedas lentas (>5 seg)**                    | Media        | Alto    | 🟠 **Alto**    |
| **R6** | **Fallo de notificaciones push**                 | Media        | Medio   | 🟡 **Medio**   |
| **R7** | **Brecha de seguridad en datos de usuarios**     | Baja         | Crítico | 🔴 **Crítico** |
| **R8** | **Incompatibilidad entre canales (Web/Móvil)**   | Alta         | Medio   | 🟡 **Medio**   |
| **R9** | **Escalabilidad insuficiente en temporada alta** | Media        | Alto    | 🟠 **Alto**    |

### 4.3.2 Riesgos Técnicos Detallados

#### **R1: Fallo en Integración de Pagos**

**Descripción**: La pasarela de pagos puede fallar, estar en mantenimiento o responder lentamente.
**Impacto Arquitectónico**: Usuario no puede completar la reserva, transacciones incompletas, inconsistencia de estados.
**Componentes afectados**: Portal Web, Servicio de pagos, Base de datos de transacciones

#### **R2: Pérdida de Datos de Reservas**

**Descripción**: Corrupción de base de datos, fallo de hardware o error humano.
**Impacto Arquitectónico**: Pérdida de historial, inconsistencia, imposibilidad de recuperar información.
**Componentes afectados**: Base de datos principal, Sistema de respaldo, Logs de auditoría

#### **R3: Ataques DDoS**

**Descripción**: Ataque distribuido de denegación de servicio que satura la infraestructura.
**Impacto Arquitectónico**: Servicio inaccesible, pérdida de ventas, degradación de rendimiento.
**Componentes afectados**: API Gateway, Servidores web, Load balancers, Base de datos

#### **R4: Overbooking por Concurrencia**

**Descripción**: Dos usuarios reservan simultáneamente la última habitación.
**Impacto Arquitectónico**: Inconsistencia en inventario, necesidad de cancelar reservas, pérdida de confianza.
**Componentes afectados**: Servicio de reservas, Base de datos de inventario, Sistema de bloqueo temporal

#### **R5: Búsquedas Lentas (>5 segundos)**

**Descripción**: Consultas complejas con múltiples filtros tardan demasiado.
**Impacto Arquitectónico**: Alta tasa de abandono, sobrecarga de BD, mala experiencia de usuario.
**Componentes afectados**: Motor de búsqueda, Base de datos principal, Cache de resultados

#### **R6: Fallo de Notificaciones Push**

**Descripción**: Servicio de notificaciones push no entrega mensajes.
**Impacto Arquitectónico**: Usuario no recibe actualizaciones, hoteles no son notificados, pérdida de engagement.
**Componentes afectados**: Servicio de notificaciones push, Cola de mensajes, Aplicación móvil

#### **R7: Brecha de Seguridad en Datos de Usuarios**

**Descripción**: Acceso no autorizado a datos sensibles.
**Vectores de ataque**: SQL Injection, XSS, CSRF, Man-in-the-Middle, Credential stuffing, Acceso desde ubicaciones inusuales
**Impacto Arquitectónico**: Compromiso de datos, pérdida de confianza, multas regulatorias, daño reputacional.
**Componentes afectados**: Todos los componentes con acceso a datos, Sistema de autenticación, Base de datos, API Gateway, Sistema de detección de anomalías

#### **R8: Incompatibilidad entre Canales (Web/Móvil)**

**Descripción**: Cambios que rompen compatibilidad entre Web y Móvil.
**Impacto Arquitectónico**: Datos inconsistentes, funcionalidades que no funcionan en un canal.
**Componentes afectados**: API Gateway, Portal Web, Aplicación Móvil

#### **R9: Escalabilidad Insuficiente en Temporada Alta**

**Descripción**: Sistema no maneja picos de tráfico.
**Impacto Arquitectónico**: Tiempos de respuesta degradados, errores 503, pérdida de ventas, sobrecarga de BD.
**Componentes afectados**: Todos los servicios, Infraestructura, Base de datos, Cache


---

## 4.4 Restricciones tecnológicas

1. Base de datos relacional postgres 18.1
2. Construcción de servicios backend lenguaje de programación python version 3 y framework desarrollo web fastapi
3. Construcción de servicios frontend lenguaje de programación javascript - typescript y framework interfaz graficas next.js
4. Sistema de contenerización docker
5. Construcción de servicios móviles android con lenguaje de programación Kotlin t framework jetpack compose
6. Servicios en la nube AWS (amazon web services)


## 4.5 Estimación de esfuerzo y velocidad del equipo

4.5.1 Contexto de la estimación

El proyecto estará dividido en dos fases principales:

Fase 1: Diseño de la arquitectura
Fase 2: Implementación de la solución

La Fase 1 tendrá una duración estimada de 7 semanas, mientras que la Fase 2 tendrá una duración de 8 semanas.
El equipo de trabajo estará conformado por 5 integrantes.

Dado que el proyecto inicia desde cero, no se cuenta con métricas históricas, por lo cual la estimación se realiza a partir de supuestos estándar y buenas prácticas de metodologías ágiles.

4.5.2 Supuestos utilizados

Para la estimación del esfuerzo se tuvieron en cuenta los siguientes supuestos:

* Dedicación promedio por integrante: 14 horas semanales
* Enfoque de trabajo iterativo basado en metodologías ágiles
* Estimación realizada en función de semanas de trabajo.
* Se designa un 20% de la capacidad total para actividades no productivas como:
  - Reuniones
  - Planeación
  - Revisión de entregables
  - Bloqueos técnicos

4.5.3 Capacidad del equipo
Capacidad teórica semanal del equipo: 5 personas × 14 h/semana = 70 horas por semana
Capacidad efectiva semanal (80% de aprovechamiento): 70 h × 80% = 56 horas efectivas por semana

4.5.4 Velocidad del equipo (estimación semanal)

Para la estimación de la velocidad del equipo se utiliza la siguiente equivalencia:

1 punto de historia ≈ 4 horas efectivas

Con base en lo anterior, la velocidad estimada del equipo por semana es: 56 h / 4 h ≈ 14 puntos de historia por semana

4.5.5 Estimación del esfuerzo total

Fase 1 – Diseño de la arquitectura (7 semanas): 14 puntos de historia/semana × 7 semanas = 98 puntos de historia
Fase 2 – Implementación de la solución (8 semanas): 14 puntos de historia/semana × 8 semanas = 112 puntos de historia

4.5.6 Esfuerzo total del proyecto

Fase 1: 98 puntos de historia
Fase 2: 112 puntos de historia

Total del proyecto: 210 puntos de historia


## 4.6  Diagramas de Arquitectura 

## 4.6.1. Modelo de contexto.
<img src="https://github.com/user-attachments/assets/d3eb09ad-a718-43d7-ab45-97cb34e767fc" width="600" height="400" alt="Descripción">

[Diagrama completo](https://drive.google.com/file/d/1S5k2pIghp4NXMg-w3RwW4TNhHnx7jBZI/view?usp=sharing)

## 4.6.2. Modelo de dominio.

<img src="https://github.com/user-attachments/assets/374d378c-edbe-4c00-9bea-f831a1d0b8e6" width="600" height="400" alt="Descripción">

* [Diagrama completo](https://drive.google.com/file/d/1p1YDLqfnVEZawtysfYZCWxdhJQx5eD-m/view?usp=sharing)
* [Glosario de entidades con detalle](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Glosario-entidades.)


## 4.6.3. Modelo de componentes.

<img width="600" height="400" alt="correcciondiagramadrawio drawio" src="https://github.com/user-attachments/assets/544639a1-1909-46be-b83d-653cf359d86f" />



[diagrama completo](https://drive.google.com/file/d/1vDfqV5MX_tn_5WZJCpU51AbA69E0PuJ6/view?usp=sharing)


## 4.6.4. Modelo de despliegue.
```mermaid
graph TB
    subgraph CLIENTE["CAPA DE CLIENTE"]
        WEB["Navegador Web"]
        MOBILE["App Móvil<br/>iOS/Android"]
        PORTAL["Portal Hotelero"]
    end

    LB["Load Balancer Global"]
    
    WEB --> LB
    MOBILE --> LB
    PORTAL --> LB

    subgraph REGION1["═══════════════ REGIÓN 1 ═══════════════"]
        subgraph HANDLER1["HANDLER"]
            subgraph AZ1A["AZ-1A"]
                H1A["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
            
            subgraph AZ1B["AZ-1B"]
                H1B["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
        end

        subgraph APP1["CAPA DE APLICACIÓN"]
            subgraph BUSQUEDA1["Microservicio Búsqueda"]
                subgraph BUSQ_AZ1A["AZ-1A"]
                    BUSQ1A["Instancias<br/>Auto-scaling"]
                end
                subgraph BUSQ_AZ1B["AZ-1B"]
                    BUSQ1B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph RESERVAS1["Microservicio Reservas"]
                subgraph RES_AZ1A["AZ-1A"]
                    RES1A["Instancias<br/>Auto-scaling"]
                end
                subgraph RES_AZ1B["AZ-1B"]
                    RES1B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph PAGOS1["Microservicio Pagos"]
                subgraph PAG_AZ1A["AZ-1A"]
                    PAG1A["Instancias<br/>Auto-scaling"]
                end
                subgraph PAG_AZ1B["AZ-1B"]
                    PAG1B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph OTROS1["Otros Módulos"]
                OTR1["• Hoteles<br/>• Usuarios<br/>• Notificaciones"]
            end
        end

        H1A --> BUSQ1A
        H1A --> RES1A
        H1A --> PAG1A
        H1A --> OTR1
        H1B --> BUSQ1B
        H1B --> RES1B
        H1B --> PAG1B
        H1B --> OTR1

        subgraph EXTERNOS1["SERVICIOS EXTERNOS"]
            EXT1["Pasarela de Pagos<br/>Servicio Push<br/>Servicio Email<br/>Servicio Info Hoteles<br/>Servicio QR Check-in"]
        end

        PAG1A --> EXT1
        PAG1B --> EXT1
        OTR1 --> EXT1

        subgraph PERSISTENCIA1["CAPA DE PERSISTENCIA"]
            subgraph DB_AZ1A["AZ-1A"]
                DB1A["Base de Datos<br/>Primary"]
                CACHE1A["Caché Distribuido"]
                SEARCH1A["Motor de Búsqueda"]
            end
            
            subgraph DB_AZ1B["AZ-1B"]
                DB1B["Base de Datos<br/>Standby"]
                CACHE1B["Caché Distribuido"]
                SEARCH1B["Motor de Búsqueda"]
            end
            
            DB1A -.Replicación.- DB1B
            CACHE1A -.Replicación.- CACHE1B
            SEARCH1A -.Replicación.- SEARCH1B
        end

        BUSQ1A --> SEARCH1A
        BUSQ1B --> SEARCH1B
        BUSQ1A --> CACHE1A
        BUSQ1B --> CACHE1B
        RES1A --> DB1A
        RES1B --> DB1A
        PAG1A --> DB1A
        PAG1B --> DB1A
        OTR1 --> DB1A
        
        STORAGE1["ALMACENAMIENTO<br/>Backups"]
        
        DB1A --> STORAGE1
    end

    subgraph REGION2["═══════════════ REGIÓN 2 ═══════════════"]
        subgraph HANDLER2["HANDLER"]
            subgraph AZ2A["AZ-2A"]
                H2A["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
            
            subgraph AZ2B["AZ-2B"]
                H2B["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
        end

        subgraph APP2["CAPA DE APLICACIÓN"]
            subgraph BUSQUEDA2["Microservicio Búsqueda"]
                subgraph BUSQ_AZ2A["AZ-2A"]
                    BUSQ2A["Instancias<br/>Auto-scaling"]
                end
                subgraph BUSQ_AZ2B["AZ-2B"]
                    BUSQ2B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph RESERVAS2["Microservicio Reservas"]
                subgraph RES_AZ2A["AZ-2A"]
                    RES2A["Instancias<br/>Auto-scaling"]
                end
                subgraph RES_AZ2B["AZ-2B"]
                    RES2B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph PAGOS2["Microservicio Pagos"]
                subgraph PAG_AZ2A["AZ-2A"]
                    PAG2A["Instancias<br/>Auto-scaling"]
                end
                subgraph PAG_AZ2B["AZ-2B"]
                    PAG2B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph OTROS2["Otros Módulos"]
                OTR2["• Hoteles<br/>• Usuarios<br/>• Notificaciones"]
            end
        end

        H2A --> BUSQ2A
        H2A --> RES2A
        H2A --> PAG2A
        H2A --> OTR2
        H2B --> BUSQ2B
        H2B --> RES2B
        H2B --> PAG2B
        H2B --> OTR2

        subgraph EXTERNOS2["SERVICIOS EXTERNOS"]
            EXT2["Pasarela de Pagos<br/>Servicio Push<br/>Servicio Email<br/>Servicio Info Hoteles<br/>Servicio QR Check-in"]
        end

        PAG2A --> EXT2
        PAG2B --> EXT2
        OTR2 --> EXT2

        subgraph PERSISTENCIA2["CAPA DE PERSISTENCIA"]
            subgraph DB_AZ2A["AZ-2A"]
                DB2A["Base de Datos<br/>Primary"]
                CACHE2A["Caché Distribuido"]
                SEARCH2A["Motor de Búsqueda"]
            end
            
            subgraph DB_AZ2B["AZ-2B"]
                DB2B["Base de Datos<br/>Standby"]
                CACHE2B["Caché Distribuido"]
                SEARCH2B["Motor de Búsqueda"]
            end
            
            DB2A -.Replicación.- DB2B
            CACHE2A -.Replicación.- CACHE2B
            SEARCH2A -.Replicación.- SEARCH2B
        end

        BUSQ2A --> SEARCH2A
        BUSQ2B --> SEARCH2B
        BUSQ2A --> CACHE2A
        BUSQ2B --> CACHE2B
        RES2A --> DB2A
        RES2B --> DB2A
        PAG2A --> DB2A
        PAG2B --> DB2A
        OTR2 --> DB2A
        
        STORAGE2["ALMACENAMIENTO<br/>Backups"]
        
        DB2A --> STORAGE2
    end

    LB --> H1A
    LB --> H1B
    LB --> H2A
    LB --> H2B

    STORAGE1 ===|Replicación Cross-Region| STORAGE2
    DB1A -.Replicación Cross-Region.- DB2A

    classDef clienteClass fill:#ffffcc,stroke:#333,stroke-width:2px
    classDef handlerClass fill:#ccffcc,stroke:#333,stroke-width:2px
    classDef appClass fill:#cce5ff,stroke:#333,stroke-width:2px
    classDef externosClass fill:#e6e6e6,stroke:#333,stroke-width:2px
    classDef persistenciaClass fill:#ffcccc,stroke:#333,stroke-width:2px
    classDef storageClass fill:#ffe6cc,stroke:#333,stroke-width:2px
    
    class CLIENTE clienteClass
    class HANDLER1,HANDLER2 handlerClass
    class APP1,APP2,BUSQUEDA1,RESERVAS1,PAGOS1,OTROS1,BUSQUEDA2,RESERVAS2,PAGOS2,OTROS2 appClass
    class EXTERNOS1,EXTERNOS2 externosClass
    class PERSISTENCIA1,PERSISTENCIA2 persistenciaClass
    class STORAGE1,STORAGE2 storageClass
```

---

# Estrategia de Pruebas

Ver documento completo: [Estrategia de Pruebas #1 - Semana 2](Estrategia-pruebas-1-semana-2)