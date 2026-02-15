# PoC-1 Búsquedas (latencia y rendimiento)

**Diseño del experimento de arquitectura (28 puntos)** — Según plantilla: hipótesis de diseño, componentes, patrones, tácticas, conectores, tecnología y distribución por integrante; resultados y conclusiones.

---

## Descripción objetivo

Validar que la arquitectura de búsqueda (p. ej. CQRS, índice Elasticsearch/OpenSearch) cumple el requisito de calidad de Semana 2: **el 95% de las búsquedas de hospedaje debe responder en menos de 800 ms**. El experimento permite verificar la viabilidad técnica antes del desarrollo completo.

---

## Hipótesis

- **H1:** Con un índice de búsqueda (Elasticsearch/OpenSearch) y consultas acotadas (filtros, paginación), el percentil 95 de latencia de búsqueda es ≤ 800 ms bajo carga representativa (N consultas concurrentes).
- **H0:** Sin las decisiones de arquitectura (CQRS, índice dedicado), la latencia supera 800 ms en el P95 bajo la misma carga.

---

## Hipótesis de diseño

| Punto de sensibilidad | Historia de arquitectura asociada | Nivel de incertidumbre |
|------------------------|-----------------------------------|-------------------------|
| Latencia P95 de búsquedas de hospedaje | **A1** (Tiempo de respuesta en búsquedas &lt;800 ms), requisitos Semana 2 | Medio: depende del volumen de datos y carga concurrente |

---

## Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología asociada |
|---------------|--------------------------------------|---------------------|
| Search Service | Expone API de búsqueda; consulta índice dedicado; responde en &lt;800 ms P95 bajo carga definida | Python/FastAPI, Elasticsearch u OpenSearch |
| Repositorio de índice | Almacena hoteles, room types, inventario indexados para consultas rápidas | Elasticsearch / OpenSearch |

---

## Patrones de arquitectura asociados al experimento

| Patrón | Descripción |
|--------|-------------|
| CQRS | Separación lectura/escritura: las búsquedas leen de un índice optimizado (read model) en lugar de consultar directamente el modelo transaccional; permite cumplir latencia &lt;800 ms en lecturas. |

---

## Tácticas de arquitectura asociadas al experimento

*(Las tácticas favorecen los atributos de calidad **Disponibilidad** y **Seguridad**; en este experimento se enfatiza Disponibilidad para que el servicio de búsqueda siga respondiendo bajo carga.)*

| Táctica | Atributo | Descripción |
|---------|----------|-------------|
| Índice dedicado para búsquedas | Disponibilidad | Evita saturación del modelo transaccional; lecturas en índice optimizado mantienen tiempos de respuesta estables y previenen degradación del servicio. |
| Caché de resultados (opcional) | Disponibilidad | Reduce carga en el índice y latencia en consultas repetidas; contribuye a estabilidad y a cumplir &lt;800 ms P95. |
| Timeouts y límites de consulta | Disponibilidad | Evita que consultas pesadas monopolice recursos; favorece detección de fallas y recuperación (no propagar bloqueos). |

---

## Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
|----------|------------------------------------------|---------------------|
| Search Service → Índice | Consultas con timeouts acotados; paginación y límites para no saturar | HTTP/REST, cliente Elasticsearch/OpenSearch |
| Carga → Search Service | Tráfico simulado con mix de consultas (ubicación, fechas, filtros) para medir P95 | k6, Artillery o similar |

---

## Tecnología asociada con el experimento (desarrollo, infraestructura, almacenamiento)

| Tecnología asociada con el experimento | Justificación |
|----------------------------------------|---------------|
| Lenguajes de programación | Python: alineado con el stack de TravelHub (travelhub-core). |
| Plataforma de despliegue | Contenedores (Docker) en entorno aislado; opcionalmente AWS/cloud para el experimento. |
| Bases de datos / almacenamiento | Elasticsearch u OpenSearch: índice de búsqueda para cumplir latencia &lt;800 ms. |
| Herramientas de análisis | k6 o Artillery: pruebas de carga; métricas de latencia P50/P95/P99 y throughput. |
| Librerías | Cliente Elasticsearch/OpenSearch (ej. elasticsearch-py), cliente HTTP para el servicio. |
| Frameworks de desarrollo | FastAPI para el Search Service; permite exponer API REST y medir latencia de extremo a extremo. |

---

## Distribución de actividades por integrante

*(Integrantes según [Equipo de Trabajo](Home#equipo-de-trabajo) en el Home de la wiki.)*

| Integrante | Tareas a realizar | Esfuerzo estimado |
|------------|-------------------|-------------------|
| Sebastian Betancourth Zapata | Preparar entorno (contenedores, índice con datos de prueba) | 6 h |
| Mayra Alejandra Pinzón Suárez | Implementar/ajustar Search Service y consultas al índice | 8 h |
| Miguel Angel Moreno Paez | Definir escenarios de carga (k6/Artillery) y ejecutar pruebas | 6 h |
| Héctor López | Apoyo en implementación y validación de métricas (P50/P95/P99) | 4 h |
| Juan Jose Peña Delgado | Documentar resultados (métricas, gráficas) y conclusiones | 4 h |

---

## Resultados

*(Espacio para documentar los resultados una vez ejecutado el experimento: gráficas de latencia, tablas P50/P95/P99, throughput observado.)*

- Resultados de la ejecución: *pendiente de ejecución*.
- Evidencias: capturas o export de la herramienta de carga y del monitoreo.

---

## Conclusiones

*(Espacio para redactar conclusiones tras el experimento: si se acepta o rechaza la hipótesis, si el diseño (CQRS, índice de búsqueda) es viable para cumplir &lt;800 ms P95, riesgos o ajustes recomendados.)*

- Conclusión: *pendiente de ejecución del experimento*.

---

[← Volver a Semana 4](Semana-4) | [Diseño del experimento de arquitectura](Semana-4#13-diseño-del-experimento-de-arquitectura-28-puntos)
