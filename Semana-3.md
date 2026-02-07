# Entregable Semana 3 - Proyecto TravelHub

##  Hoja de trabajo - Escenarios de calidad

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

2. Documento historias de usuario (alto nivel funcional y detalladas arquitectura)

[Historias de usuario](Historias-de-usuario)
