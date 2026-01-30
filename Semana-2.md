Entregable Semana 2

# 4 Vision de arquitectura.

## 4.1. PROBLEMA DE NEGOCIO A RESOLVER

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

* ##  4.2 Objectivos de los stakeholders.

## 4.3. RIESGOS ARQUITECTÓNICOS

### 3.1 Matriz de Riesgos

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

### 3.2 Riesgos Técnicos Detallados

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


* ## 4.4 Restricciones tecnologicas.


       1 .  base de datos relacional postgres 
