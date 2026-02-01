# Entregable Semana 2

# EDT
[EDT - Travelhub.docx](https://docs.google.com/document/d/1aFsL2Po5svG6X0eYjMUy1AwjIZN-K3s5/edit?usp=sharing&ouid=103348732838377989059&rtpof=true&sd=true)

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

# Backlog de Architectura

[Backlog Arquitectura](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Backlog-de-Arquitectura)



# 4 Vision de arquitectura

## 4.1 Definición del problema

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

[Diagrama completo](https://drive.google.com/file/d/1p1YDLqfnVEZawtysfYZCWxdhJQx5eD-m/view?usp=sharing)

## 4.6.3. Modelo de componentes.

## 4.6.4. Modelo de despliegue.

---

# Estrategia de Pruebas

Ver documento completo: [Estrategia de Pruebas #1 - Semana 2](Estrategia-pruebas-1-semana-2)