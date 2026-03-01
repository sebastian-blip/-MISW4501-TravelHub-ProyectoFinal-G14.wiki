# PoC-5 Cumplimiento GDPR / LGPD (derecho al olvido en red distribuida)

**Diseño del experimento de arquitectura** — Hipótesis de diseño arquitectónico, componentes, patrones, tácticas, conectores, tecnología, métrica de consistencia eventual y distribución por integrante; resultados y conclusiones.

---

## Descripción objetivo

Validar que la arquitectura permite cumplir el **derecho al olvido** y la **auditoría** requeridos por GDPR/LGPD ([Historia A5](Backlog-de-Arquitectura) – Cumplimiento GDPR y LGPD, y [requisitos de Semana 2](Semana-2)): eliminación o anonimización de datos personales a petición del usuario y registro auditado de accesos y eliminaciones. El experimento verifica que el diseño de datos, eventos y logs soporta estos requisitos antes del desarrollo completo.

---

## Hipótesis (arquitectónica)

- **H1:** Con un diseño explícito de **propagación distribuida** (eventos de "usuario olvidado", consumidores en modelo de lectura, analytics y reservas) y una **estrategia de integridad referencial** (anonimizar PII manteniendo reservas históricas), es posible (1) que los datos personales del usuario desaparezcan o se anonicen en **todos** los sistemas involucrados (writer, reader, analytics) en un tiempo acotado y (2) medir ese tiempo de olvido end-to-end como **métrica de consistencia eventual**.
- **H0:** Si solo se implementa borrado/anonymización en el User Service (una sola BD relacional), no se responde al riesgo real del derecho al olvido en una arquitectura distribuida: el dato seguiría visible en lecturas desnormalizadas, reportes y réplicas, y no se valida la consistencia eventual.

---

## Hipótesis de diseño

| Punto de sensibilidad | Historia de arquitectura asociada | Nivel de incertidumbre |
|------------------------|-----------------------------------|-------------------------|
| Consistencia del derecho al olvido en red distribuida (reader, analytics, integridad referencial de reservas) | [Historia A5](Backlog-de-Arquitectura) (Cumplimiento GDPR y LGPD), [Semana 2](Semana-2) | Alto: propagación, tiempo de convergencia y no romper referencias históricas |

---

## Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio / componente | Propósito y comportamiento esperado | Tecnología asociada |
|----------------------------|--------------------------------------|---------------------|
| User Service (writer) | Origen: anonimiza/elimina PII del usuario, emite evento "UsuarioOlvidado" y registra en auditoría. No es solo CRUD en una BD: dispara la propagación. | Python/FastAPI, BD relacional |
| Servicio de reservas | Consumidor: mantiene integridad referencial; anonimiza la referencia al usuario en reservas históricas (ej. user_id → anónimo o pseudónimo) sin borrar la reserva. | BD reservas, eventos |
| Analytics / reportes | Consumidor: elimina o anonimiza datos del usuario en agregados, reportes y copias analíticas para que no quede PII en BI. | Data warehouse, pipelines, cachés de reportes |

---

## Métrica de validación: consistencia eventual ("tiempo hasta olvido completo")

Para validar el diseño se debe **medir y reportar**:

- **Tiempo hasta olvido completo (TFO):** tiempo transcurrido desde la solicitud de derecho al olvido hasta el momento en que **todos** los microservicios involucrados (User Service, Reader, Reservas, Analytics) han aplicado la anonimización/eliminación y ya no exponen PII de ese usuario.
- **Meta TFO (umbral numérico fijado antes de experimentar):** **TFO &lt; 3 minutos.** Si el sistema no cumple este umbral, el diseño se considera no validado para el criterio de consistencia eventual.

### Casos Happy / Unhappy

| Caso | Condición | Interpretación |
|------|-----------|----------------|
| **Happy path** | TFO &lt; 3 min y ausencia de PII verificada en User Service, Reader, Reservas y Analytics. | Hipótesis validada: la propagación distribuida y el diseño permiten cumplir el derecho al olvido en tiempo acotado. |
| **Unhappy path 1** | El evento "UsuarioOlvidado" **se pierde en el Message Broker** (no llega a uno o más consumidores, o se descarta). | Fallo de infraestructura o configuración; TFO no se alcanza o queda PII en algún sistema. Refutar o ajustar: garantías del broker (persistencia, reintentos, dead-letter). |
| **Unhappy path 2** | El **módulo de Analytics falla en borrar la PII** dentro del umbral (ej. no procesa el evento a tiempo, o el pipeline no anonimiza en &lt; 3 min). | Cuello de botella en Analytics; TFO &gt; 3 min o PII residual en reportes. Refutar o ajustar: capacidad del consumidor, timeouts, monitoreo. |

Definir estos umbrales y casos **antes** de ejecutar el experimento permite interpretar los resultados de forma objetiva (validar o refutar la hipótesis).

### Cómo hacer el TFO medible

Para que el experimento entregue un **valor numérico** (ej. “TFO = 47 s”), se propone:

| Paso | Acción | Origen del dato |
|------|--------|------------------|
| **T0** | Registrar el instante en que se acepta la solicitud de derecho al olvido y se publica el evento (o se persiste en auditoría). | Timestamp en BD de auditoría o en el mensaje "UsuarioOlvidado" (epoch ms o ISO 8601). |
| **Completado por consumidor** | Cada consumidor (Reader, Reservas, Analytics) registra cuándo terminó de anonimizar a ese usuario (ej. escribe en tabla de auditoría o publica evento "UsuarioOlvidadoCompletado" con `consumer_id` + `user_id` + `timestamp`). | Tabla de auditoría o cola de eventos; permite saber T1, T2, T3 por sistema. |
| **TFO** | TFO = *max*(T1, T2, T3, …) − T0 (tiempo hasta que el **último** consumidor termina). | Consulta a auditoría o agregación de eventos de completado. |
| **Verificación** | Opcional: script o prueba que tras TFO consulte cada sistema (reader, reservas, reportes) por ese usuario y verifique ausencia de PII; si algo sigue visible, TFO no es válido y hay que investigar. | Queries de verificación + resultado pass/fail. |

Con esto el experimento puede reportar, por ejemplo: *“TFO medido: 45 s (User Service 0 s, Reader 12 s, Reservas 28 s, Analytics 45 s)”* y comparar contra un objetivo (meta TFO &lt; 3 min; Happy si se cumple, Unhappy si se supera o hay pérdida de evento / fallo de Analytics).

> **Incertidumbre retadora.** Medir el TFO en una red distribuida es difícil; por eso se explicitan T0, eventos de completado y la fórmula TFO = max(completados) − T0. El objetivo de la hipótesis de diseño es reducir esa incertidumbre: que el experimento **produzca una medición** y permita decidir si el diseño es aceptable o hay que ajustarlo.

---

## Patrones de arquitectura asociados al experimento

| Patrón | Descripción |
|--------|-------------|
| Propagación por eventos | El User Service publica un evento "UsuarioOlvidado" (ej. en cola o bus); Reader, Reservas y Analytics lo consumen y aplican anonimización local. Permite consistencia eventual y desacoplamiento. |
| Integridad referencial sin PII | En reservas históricas se mantiene la reserva pero se anonimiza la referencia al usuario (id anónimo o pseudónimo) para no romper claves foráneas ni borrar historial de negocio. |
| Auditoría explícita | Registro inmutable de solicitud de olvido y, si aplica, de confirmación por consumidor; permite medir TFO y cumplimiento de la [Historia A5](Backlog-de-Arquitectura). |

---

## Tácticas de arquitectura asociadas al experimento

*(Las tácticas favorecen los atributos de calidad **Disponibilidad** y **Seguridad**; en este experimento se enfatiza **Seguridad** (cumplimiento GDPR/LGPD, trazabilidad).)*

| Táctica | Atributo | Descripción |
|---------|----------|-------------|
| Registro de auditoría | Seguridad | **Detección** y **Recuperación**: tabla o log dedicado para eventos de acceso a datos sensibles y eliminaciones; retención según política GDPR/LGPD; permite análisis post-incidente y cumplimiento de la [Historia A5](Backlog-de-Arquitectura). |
| Propagación distribuida del olvido | Seguridad | **Resistencia**: evento "UsuarioOlvidado" consumido por Reader, Reservas y Analytics; anonimización en cada uno sin dejar PII residual; integridad referencial en reservas (usuario anonimizado, reserva conservada). |
| Credenciales y acceso a datos sensibles solo en capa autorizada | Seguridad | **Resistencia**: reducir superficie de ataque; solo los componentes que necesitan PII acceden bajo registro de auditoría. |
| Proceso de eliminación asíncrono o acotado en tiempo | Disponibilidad | Evitar que una solicitud de derecho al olvido bloquee el sistema; ejecución en background o con timeouts para no degradar disponibilidad. |

---

## Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
|----------|------------------------------------------|---------------------|
| API → User Service | Petición de derecho al olvido; respuesta con confirmación y/o ticket; inicio del cronómetro para TFO | REST/HTTP |
| User Service → Bus/Cola de eventos | Publicación de evento "UsuarioOlvidado" (user_id, timestamp) para que Reader, Reservas y Analytics lo consuman | RabbitMQ, Kafka, o cola en BD |
| User Service → Auditoría | Registro de solicitud de olvido (quién, cuándo) y, si se implementa, de confirmación por consumidor | Driver BD, log |
| Bus → Reader / Reservas / Analytics | Consumo del evento; cada consumidor aplica anonimización y puede registrar "completado" para medir TFO | Cliente de mensajería, workers |

---

## Tecnología asociada con el experimento (desarrollo, infraestructura, almacenamiento)

| Tecnología asociada con el experimento | Justificación |
|----------------------------------------|---------------|
| Lenguajes de programación | Python: alineado con el stack TravelHub (travelhub-core). |
| Plataforma de despliegue | Contenedores (Docker) para entorno aislado del experimento. |
| Bases de datos | BD relacional para usuarios y tabla de auditoría; garantía de trazabilidad y eliminación verificable. |
| Herramientas de análisis | Consultas y scripts para verificar ausencia de PII tras eliminación y completitud del registro de auditoría. |
| Librerías | Cliente BD, utilidades de anonymización (ej. hashing, sustitución). |
| Frameworks de desarrollo | FastAPI para exponer endpoint de derecho al olvido y de consulta de auditoría. |

---

## Distribución de actividades por integrante

*(Integrantes según [Equipo de Trabajo](Home#equipo-de-trabajo) en el Home de la wiki.)*

| Integrante | Tareas a realizar | Esfuerzo estimado |
|------------|-------------------|-------------------|
| Sebastian Betancourth Zapata | Definir alcance distribuido (writer, reader, reservas, analytics) y flujo de evento "UsuarioOlvidado" + estrategia de integridad referencial en reservas | 6 h |
| Mayra Alejandra Pinzón Suárez | Diseñar auditoría (solicitud de olvido + confirmaciones por consumidor) y soporte para medir TFO | 8 h |
| Miguel Angel Moreno Paez | Implementar publicación del evento desde User Service y consumidores (Reader y/o Reservas/Analytics) con anonimización | 6 h |
| Héctor López | Validar ausencia de PII en reader y reportes; verificar integridad de reservas históricas; medir y documentar TFO | 4 h |
| Juan Jose Peña Delgado | Documentar resultados (TFO, evidencias por sistema, consultas antes/después) y conclusiones sobre consistencia eventual | 4 h |

---

## Resultados

*(Documentar tras ejecutar el experimento.)*

- **Tiempo hasta olvido completo (TFO):** valor medido desde la solicitud hasta que User Service, Reader, Reservas y Analytics han aplicado la anonimización (en segundos o minutos).
- **Evidencias:** consultas antes/después en cada sistema (writer, reader, reportes, reservas); registro de auditoría; capturas que muestren ausencia de PII en modelo de lectura y en reportes; integridad de reservas históricas con usuario anonimizado.

---

## Conclusiones

*(Redactar tras el experimento.)*

- Si el TFO medido cumple el objetivo acordado y no queda PII en reader ni analytics ni se rompe la integridad referencial de reservas, el diseño valida la hipótesis de consistencia eventual del derecho al olvido en la red distribuida.
- Si no: identificar cuellos de botella (ej. consumidor lento, cola saturada) y proponer ajustes (timeouts, reintentos, monitoreo de TFO).

---

[← Volver a Semana 4](Semana-4) | [Semana 5 – Diseño final experimentos](Semana-5#2-diseño-final-de-los-experimentos-38-puntos)
