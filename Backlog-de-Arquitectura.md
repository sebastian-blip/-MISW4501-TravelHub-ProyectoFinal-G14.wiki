# Backlog de Historias de Arquitectura – TravelHub

[Link al tablero](https://github.com/users/sebastian-blip/projects/14/views/1)

## 1. Performance (Rendimiento)

### Historia A1 – Tiempo de respuesta en búsquedas
Como viajero  
Quiero que las búsquedas de hospedaje respondan en menos de 800 ms  
Para poder comparar opciones rápidamente y no abandonar la plataforma  

Criterios de aceptación:
- El 95% de las búsquedas responde en menos de 800 ms
- El percentil 99 de búsquedas críticas es menor a 1 segundo
- Se ejecutan pruebas de carga con picos estacionales

---

## 2. Escalabilidad

### Historia A2 – Escalado automático en temporadas altas
Como responsable de infraestructura  
Quiero que la plataforma escale automáticamente en picos de demanda  
Para soportar eventos como Semana Santa o Navidad sin rechazar transacciones  

Criterios de aceptación:
- Incrementar la capacidad de procesamiento de 150 TPM (transacciones por minuto) a un pico de 800 TPM sin degradación del servicio ni rechazo de peticiones durante temporadas altas
- El autoescalado se activa por uso de CPU y latencia
- Existen pruebas de estrés documentadas

---

## 3. Disponibilidad y Resiliencia

### Historia A3 – Despliegues sin interrupción
Como equipo de operaciones  
Quiero desplegar nuevas versiones sin downtime  
Para evitar afectar reservas activas  

Criterios de aceptación:
- Uso de despliegues blue-green o canary
- Rollback automático en menos de 5 minutos
- Health checks obligatorios antes de exponer tráfico

---

## 4. Seguridad y Compliance

### Historia A4 – Protección de datos de pago
Como responsable de cumplimiento  
Quiero que los datos de tarjeta nunca se almacenen en nuestras bases de datos  
Para cumplir PCI-DSS 3.2.1 y reducir riesgos legales  

Criterios de aceptación:
- Tokenización obligatoria de datos de pago
- Encriptación TLS 1.2 o superior en tránsito
- No se almacenan PAN ni CVV

---

### Historia A5 – Cumplimiento GDPR y LGPD
Como usuario en Europa o Brasil  
Quiero que mis datos personales sean tratados conforme a la ley  
Para tener control sobre mi información  

Criterios de aceptación:
- Implementación del derecho al olvido
- Gestión de consentimientos activa
- Registro auditado de accesos a datos

---

## 5. Consistencia de Datos

### Historia A6 – Inventario en tiempo real
Como hotel asociado  
Quiero que la disponibilidad se actualice en segundos  
Para evitar sobreventa y reclamos  

Criterios de aceptación:
- Sincronización mediante webhooks
- Actualización en menos de 5 segundos
- Estrategia definida de resolución de conflictos

---

### Historia A7 – Prevención de overbooking
Como sistema de reservas  
Quiero bloquear temporalmente una habitación durante el proceso de compra  
Para evitar que dos usuarios reserven la misma habitación  

Criterios de aceptación:
- Bloqueo automático por 15 minutos
- Liberación automática al expirar el tiempo
- Auditoría de eventos de bloqueo

---

## 6. Mantenibilidad y Evolución

### Historia A8 – Integración rápida de proveedores de pago
Como Product Owner  
Quiero integrar un nuevo proveedor de pago en menos de 40 horas  
Para responder rápidamente a cambios del mercado  

Criterios de aceptación:
- APIs documentadas con OpenAPI
- Cambios limitados al servicio de pagos
- Cobertura de pruebas automatizadas mayor al 80%

---


## 7. Observabilidad y Operación

### Historia A9 – Monitoreo integral del sistema
Como equipo de operaciones  
Quiero visibilidad completa de errores, latencia y transacciones  
Para detectar problemas antes de que impacten al usuario  

Criterios de aceptación:
- Logs centralizados
- Métricas y alertas por servicio
- Trazabilidad completa de reservas y pagos

---

## 8. Detección y Fraude

### Historia A10 – QR Check-in para aplicación móvil

**Como** equipo de arquitectura  
**Quiero** diseñar un sistema de check-in mediante código QR que funcione de manera segura y confiable  
**Para** permitir que los huéspedes realicen check-in sin depender de agentes en el lobby y reducir tiempos de espera

### Criterios de aceptación:
* Generación de código QR único y temporal por reserva confirmada
* Validación del QR en el dispositivo del hotel con verificación contra backend
* Expiración automática del código QR después del check-in exitoso
* Capacidad de funcionar con conectividad limitada (validación con cache y sincronización posterior)
* Logs de auditoría completos de cada operación de check-in


### Historia A11 – Detección temprana de fraude
Como responsable de seguridad
Quiero detectar y alertar transacciones sospechosas en tiempo casi real
Para prevenir fraude financiero y proteger a los usuarios

Criterios de aceptación:

- El sistema debe detectar patrones de fraude y generar alertas
- El tiempo de respuesta para la detección de anomalías debe ser menor a 2 segundos
- Las alertas deben ser registradas y auditables
- No se bloquean transacciones legítimas de forma masiva


