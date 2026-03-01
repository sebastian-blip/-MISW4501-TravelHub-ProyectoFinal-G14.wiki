# Entregable Semana 6 - Proyecto TravelHub

## Informe de ejecución y cierre del experimento PoC-5 (Derecho al olvido)

En esta semana se documenta la **ejecución y cierre** del experimento PoC-5 (cumplimiento GDPR/LGPD – derecho al olvido en red distribuida): cómo correr el experimento, recolectar evidencias, medir el TFO y completar el informe con resultados y conclusiones.

---

## Contenido

| Documento | Descripción |
|-----------|-------------|
| **[Informe: Ejecución y cierre PoC-5 (Derecho al olvido)](Informe-ejecución-PoC5-derecho-olvido)** | Guía para ejecutar el experimento desde cero, casos Happy/Unhappy, métrica TFO, evidencias antes/después, registro de auditoría, resultados y conclusiones. Incluye checklist de cierre y referencia rápida de comandos. |

---

## Prototipos

- [Mobile](https://www.figma.com/proto/dW0hI7SB01HX9bbKPcLV8k/Prototipo-1.0?page-id=0%3A1&node-id=2-2&viewport=140%2C290%2C0.54&t=Jr5cCIjnDJhD6zKj-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=2%3A2&show-proto-sidebar=1)

```html
<iframe style="border: 1px solid rgba(0, 0, 0, 0.1);" width="800" height="450" src="https://embed.figma.com/proto/dW0hI7SB01HX9bbKPcLV8k/Prototipo-1.0?page-id=0%3A1&node-id=2-2&viewport=140%2C290%2C0.54&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=2%3A2&show-proto-sidebar=1&embed-host=share" allowfullscreen></iframe>
```

- Web

---

## Resumen del experimento PoC-5

- **Objetivo:** Validar que la arquitectura cumple el derecho al olvido (anonimización) en toda la red distribuida (User Service, Reader, Reservations, Analytics) y que el **TFO** (tiempo hasta olvido completo) es medible y acotado (**meta TFO < 3 min**).
- **Implementación:** Anonimización (no eliminación de filas) para preservar integridad referencial en reservas; propagación por eventos (RabbitMQ); auditoría con T0 y completado por cada consumidor.
- **Casos:** Happy path (flujo normal) y Unhappy paths (evento perdido / consumidor caído; Analytics lento). Ver diseño en [Experimento-derecho-olvido](Experimento-derecho-olvido).

---

[← Semana 5](Semana-5) | [Diseño PoC-5](Experimento-derecho-olvido) | [Home](Home)
