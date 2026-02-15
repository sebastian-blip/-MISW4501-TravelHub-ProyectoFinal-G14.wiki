# PoC-5 Cumplimiento GDPR / LGPD (eliminación y auditoría)

**Diseño del experimento de arquitectura (28 puntos)** — Según plantilla: hipótesis de diseño, componentes, patrones, tácticas, conectores, tecnología y distribución por integrante; resultados y conclusiones.

---

## Descripción objetivo

Validar que la arquitectura permite cumplir el **derecho al olvido** y la **auditoría** requeridos por GDPR/LGPD (Historias A5 y requisitos de Semana 2): eliminación o anonimización de datos personales a petición del usuario y registro auditado de accesos y eliminaciones. El experimento verifica que el diseño de datos, eventos y logs soporta estos requisitos antes del desarrollo completo.

---

## Hipótesis

- **H1:** Con un modelo de datos y flujos definidos (eliminación/anonymización en tablas clave, eventos de auditoría, retención de logs), es posible (1) eliminar o anonimizar los datos personales de un usuario en un tiempo acotado (RTO) y (2) generar un registro de auditoría trazable (quién, qué, cuándo).
- **H0:** Sin decisiones explícitas de diseño (tablas de auditoría, flujos de eliminación, propagación a sistemas downstream), no se cumple el derecho al olvido ni la trazabilidad en el tiempo requerido.

---

## Hipótesis de diseño

| Punto de sensibilidad | Historia de arquitectura asociada | Nivel de incertidumbre |
|------------------------|-----------------------------------|-------------------------|
| Derecho al olvido y trazabilidad de accesos | **A5** (Cumplimiento GDPR y LGPD), requisitos Semana 2 | Medio: alcance de datos y propagación a sistemas downstream |

---

## Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología asociada |
|---------------|--------------------------------------|---------------------|
| User Service | Gestiona usuarios; expone flujo de eliminación/anonymización y registro de auditoría de accesos | Python/FastAPI, BD relacional |
| Módulo de auditoría | Registra eventos de acceso a datos sensibles, eliminaciones y exportaciones (quién, qué, cuándo) | Tabla de auditoría o almacén de eventos; BD o log agregado |

---

## Patrones de arquitectura asociados al experimento

| Patrón | Descripción |
|--------|-------------|
| Auditoría explícita | Todo acceso a datos personales y toda eliminación se registran en un almacén de auditoría inmutable (timestamp, actor, recurso, resultado). |
| Flujo de eliminación en cascada | Procedimiento definido que anonimiza/elimina en tablas clave (usuarios, reservas, pagos, logs) y propaga a copias o servicios downstream. |

---

## Tácticas de arquitectura asociadas al experimento

*(Las tácticas favorecen los atributos de calidad **Disponibilidad** y **Seguridad**; en este experimento se enfatiza **Seguridad** (cumplimiento GDPR/LGPD, trazabilidad).)*

| Táctica | Atributo | Descripción |
|---------|----------|-------------|
| Registro de auditoría | Seguridad | **Detección** y **Recuperación**: tabla o log dedicado para eventos de acceso a datos sensibles y eliminaciones; retención según política GDPR/LGPD; permite análisis post-incidente y cumplimiento A5. |
| Eliminación/anonymización en cascada | Seguridad | **Resistencia**: orden definido de anonimización/borrado en entidades relacionadas (usuario → reservas → pagos → logs) para no dejar PII residual y cumplir derecho al olvido. |
| Credenciales y acceso a datos sensibles solo en capa autorizada | Seguridad | **Resistencia**: reducir superficie de ataque; solo los componentes que necesitan PII acceden bajo registro de auditoría. |
| Proceso de eliminación asíncrono o acotado en tiempo | Disponibilidad | Evitar que una solicitud de derecho al olvido bloquee el sistema; ejecución en background o con timeouts para no degradar disponibilidad. |

---

## Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
|----------|------------------------------------------|---------------------|
| API → User Service | Petición de derecho al olvido; respuesta con confirmación y/o ticket de auditoría | REST/HTTP |
| User Service → BD / eventos | Escritura en tabla de auditoría en cada acceso crítico y en cada eliminación | Driver BD, cliente de mensajería si aplica |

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
| Sebastian Betancourth Zapata | Definir alcance de datos (tablas/entidades) y flujo de eliminación en cascada | 6 h |
| Mayra Alejandra Pinzón Suárez | Diseñar e implementar tabla de auditoría y registro de accesos/eliminaciones | 8 h |
| Miguel Angel Moreno Paez | Implementar endpoint de derecho al olvido y pruebas de eliminación/anonymización | 6 h |
| Héctor López | Validación de ausencia de PII tras eliminación y revisión de trazabilidad | 4 h |
| Juan Jose Peña Delgado | Documentar resultados (evidencias, consultas antes/después) y conclusiones | 4 h |

---

## Resultados

*(Espacio para documentar los resultados una vez ejecutado el experimento: evidencia de eliminación/anonymización, extractos del registro de auditoría, tiempos medidos.)*

- Resultados de la ejecución: *pendiente de ejecución*.
- Evidencias: capturas de registros de auditoría, consultas antes/después de eliminación.

---

## Conclusiones

*(Espacio para redactar conclusiones tras el experimento: si el diseño cumple GDPR/LGPD en el alcance definido, si se requiere ampliar alcance o retención, ajustes recomendados.)*

- Conclusión: *pendiente de ejecución del experimento*.

---

[← Volver a Semana 4](Semana-4) | [Diseño del experimento de arquitectura](Semana-4#13-diseño-del-experimento-de-arquitectura-28-puntos)
