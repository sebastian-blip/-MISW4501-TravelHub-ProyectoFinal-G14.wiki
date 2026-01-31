# Estrategia de Pruebas #1 – Semana 2

## Aplicación Bajo Pruebas

**Nombre aplicación:** TravelHub

**Versiones:** Versión base: 1.0; Versión RC: 2.0.

**Descripción:** TravelHub es la plataforma de reserva hotelera de la compañía, en proceso de transformación digital. La aplicación permite a viajeros buscar y reservar habitaciones en hoteles, gestionar reservas y pagos; a administradores de hoteles gestionar propiedades, habitaciones e inventario; a agencias de viaje operar con comisiones; y al sistema administrar usuarios, sesiones, notificaciones e integración con sistemas PMS. Incluye componentes **WEB** y **MOBILE** definidos en el prototipo de viabilidad de la arquitectura.

### Funcionalidades Core (según Épicas y Features – Semana 1)

Basado en los requisitos funcionales para los componentes WEB y MOBILE ([Componentes WEB y MOBILE](https://github.com/users/sebastian-blip/projects/13/views/1)) y en el glosario de entidades del sistema:

- **Gestión de usuarios y autenticación:** Registro, login, sesiones y auditoría (usuarios, user_sessions, audit_logs, countries).
- **Búsqueda y disponibilidad:** Búsqueda de hoteles por ubicación/fechas, consulta de habitaciones e inventario (hotels, room_types, inventory_calendar, search_logs, ranking_factors).
- **Reservas y bookings:** Crear reserva, carrito, hold 15 min, huéspedes y estados (reservations, reservation_guests, reservation_status_history, check_ins).
- **Pagos:** Pagos tokenizados multi-proveedor por país (payment_providers, payments, payment_reconciliations).
- **Hoteles y propiedades:** Alta de hoteles, amenidades, imágenes y reseñas (hotels, hotel_amenities, hotel_images, hotel_reviews).
- **Habitaciones e inventario:** Tipos de habitación, amenidades, imágenes, calendario de disponibilidad y tarifas (room_types, room_amenities, room_images, inventory_calendar, rate_plans).
- **Notificaciones:** Emails, push y SMS con plantillas (notifications, email_templates).
- **Agencias y partners:** Gestión de agencias y operadores (travel_agencies, tour_operators).
- **Integración PMS:** Sincronización y webhooks con sistemas de hoteles (pms_sync_logs, pms_webhooks).
- **Reportes y analytics:** Ingresos, ocupación y configuración (revenue_reports, occupancy_reports, system_settings, currency_exchange_rates).

(Referencia de entidades: [Glosario de Tablas - TravelHub Database](Glosario-entidades.).)

### Diagramas de referencia

- **Diagrama de arquitectura:** (Incluir figura del prototipo WEB/MOBILE.)
- **Diagrama de contexto:** (Incluir según definición del equipo.)
- **Modelo de datos:** (Referencia al glosario de tablas y modelos del proyecto.)
- **Modelo de GUI:** (Según prototipo WEB y MOBILE.)

---

## Contexto de la estrategia de pruebas

### Objetivos

1. **Pruebas de reconocimiento:** Usar herramientas tipo Monkeys y Rippers para explorar casos no cubiertos en los flujos principales (WEB y MOBILE), ejecutando al menos 2500 eventos aleatorios por funcionalidad priorizada.
2. **Pruebas de regresión visual:** Validar pantallas clave de TravelHub (WEB/MOBILE) con Resemble y Backstop, comparando versión RC vs base; registrar incidencias y generar reporte de evidencias visuales.
3. **Pruebas de extremo a extremo:** Ejecutar flujos completos (búsqueda, reserva, pago, gestión de reservas) con Playwright; al menos 200 pruebas con cobertura del 95% de los casos identificados.
4. **Pruebas exploratorias manuales:** Documentar en inventario de pruebas exploratorias y registrar hallazgos en el sistema de incidencias; verificar al menos el 90% de las funcionalidades críticas del prototipo.
5. **Validación de datos:** Diseñar y ejecutar escenarios a-priori, aleatorios y pseudo-aleatorios (p. ej. con faker-js, Mockaroo/API y fixtures de Playwright) para validaciones de entrada en formularios y APIs; completar al menos el 95% de los casos de prueba.

### Duración de la iteración de pruebas

- **Duración total:** 8 semanas, 4 sprints de 2 semanas.
- **Fechas:** 1 de febrero 2026 – 22 de marzo 2026.

| Sprint | Período |
|--------|---------|
| Sprint 1 | 1 feb – 14 feb 2026 |
| Sprint 2 | 15 feb – 28 feb 2026 |
| Sprint 3 | 1 mar – 14 mar 2026 |
| Sprint 4 | 15 mar – 22 mar 2026 |

### Cronograma de trabajo

A continuación, se presenta el cronograma de trabajo de ocho semanas, basado en Épicas y features – Componentes WEB y MOBILE (Semana 1).

![Diagrama de Gantt](diagramas/cronograma-gantt.png)

*Figura: Diagrama de Gantt – distribución de esfuerzo por épicas/features (WEB y MOBILE).*

### Presupuesto de pruebas

- **Equipo:** 4 ingenieros QA senior (ajustar si el equipo es de 6 como en el documento base).
- **Salario mensual de referencia:** $5.250.000 COP (mercado Colombia).
- **Horas mensuales de referencia:** 160 h → ~$32.812,5 COP/hora.
- **Horas por ingeniero en 8 semanas:** 64 h (8 h/semana).
- **Costo por ingeniero:** 32.812,5 × 64 = **2.100.000 COP**.
- **Costo total equipo (4 ingenieros):** 4 × 2.100.000 = **8.400.000 COP**.
- (Si se usan 6 ingenieros: 6 × 2.100.000 = 12.600.000 COP.)

### Recursos humanos

- **Perfil:** Ingenieros QA senior, ~5 años de experiencia.
- **Conocimientos:** Pruebas exploratorias, inventario de pruebas, E2E, regresión visual (VRT), validación de datos, pirámide de automatización.
- **Herramientas:** Playwright, ResembleJS, Backstop (u otras acordadas para TravelHub).

### Recursos computacionales

Para los recursos computacionales, se implementará la política empresarial BYOD ("Bring Your Own Device"), en la que cada ingeniero utilizará sus propios equipos para ejecutar las tareas asignadas en cada sprint. Los equipos deberán cumplir con las siguientes especificaciones mínimas:

- MacBook Pro M1 o equivalente.
- 16 GB de RAM.

Estas características aseguran que los dispositivos sean adecuados para las pruebas requeridas a lo largo de las 8 semanas, optimizando los costos al no incluir adquisiciones de hardware en el presupuesto.

---

## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel | Tipo | Técnica | Prioridad |
|-------|------|---------|-----------|
| Sistema | Funcional | Pruebas E2E (Playwright) | 3 |
| Sistema | Funcional | Pruebas de reconocimiento – GUI Ripping | 1 |
| Sistema | Funcional | Pruebas de reconocimiento – Monkey Testing | 1 |
| Sistema | Funcional | Pruebas de regresión visual (ResembleJS) | 2 |
| Sistema | Funcional | Pruebas de regresión visual (BackstopJS) | 2 |
| Sistema | Funcional | Pruebas exploratorias manuales | 4 |
| Sistema | Positivo | Validación de datos – Aleatorio (Faker) | 5 |
| Sistema | Positivo | Validación de datos – A-priori (Mockaroo) | 5 |
| Sistema | Positivo | Validación de datos – Pseudo-aleatorio (API Mockaroo) | 5 |
| Sistema | Negativo | Validación de datos – Aleatorio (Faker) | 5 |
| Sistema | Negativo | Validación de datos – A-priori (Mockaroo) | 5 |
| Sistema | Negativo | Validación de datos – Pseudo-aleatorio (API Mockaroo) | 5 |

---

## Distribución de esfuerzo

- **Pirámide de automatización:** 9% pruebas manuales, 91% automatizadas.
- **Desglose del 91% automatizado:**
  - E2E: 40% (Playwright).
  - Reconocimiento: 10% (Rippers 5%, Monkey 5%).
  - Regresión visual: 20% (Resemble 10%, Backstop 10%).
  - Validación de datos positivos: 15% (aleatorio 5%, a-priori 5%, pseudo-aleatorio 5%).
  - Validación de datos negativos: 15% (aleatorio 5%, a-priori 5%, pseudo-aleatorio 5%).

---

## Referencias del proyecto TravelHub

- [Acta de constitución del equipo](https://drive.google.com/file/d/1HEYknz8NxQnHNtzndzv3sPK25voDJpqI/view?usp=drive_link) (Semana 1).
- [Épicas y features – Componentes WEB y MOBILE](https://github.com/users/sebastian-blip/projects/13/views/1) (Semana 1).
- [Glosario de Tablas - TravelHub Database](Glosario-entidades.) (entidades y módulos).
- Entregable Semana 1.

---

## Bibliografías

1. Cooltesters, "Salarios en software testing 2022 Colombia." Disponible en: https://www.cooltesters.com/blog/salarios-en-software-testing-2022-colombia
2. Computrabajo, "Salarios para Tester QA en Colombia." Disponible en: https://co.computrabajo.com/salarios/tester-qa
3. TravelHub Documentation – Architecture Overview.
4. Draw.io, "Diagrama de contexto." Disponible en: https://drive.google.com/file/d/1QofhqIvnn91Cqoopb8ulOw9FOdHGMHI/view?usp=sharing
5. Miro, "Modelo GUI." Disponible en: https://miro.com/app/board/uXjVLT4c5bQ=/?share_link_id=475695657223
6. Comparador Precios instancias EC2. Disponible en: https://instances.vantage.sh/
7. EC2 spot instances. Disponible en: https://aws.amazon.com/ec2/spot/
8. Procesador Intel. Disponible en: https://www.intel.la/content/www/xl/es/products/sku/238777/intel-core-i5-processor-14401e-24m-cache-up-to-4-70-ghz/specifications.html
