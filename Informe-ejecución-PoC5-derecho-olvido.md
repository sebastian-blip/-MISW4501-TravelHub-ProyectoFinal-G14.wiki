# Informe: Ejecución y cierre del experimento PoC-5 (Derecho al olvido)

Guía para **correr el experimento**, **recolectar la información necesaria** y **completar el informe de avance** (resultados y conclusiones) del PoC-5 GDPR/LGPD.

**Anonimizado vs eliminado vs "olvidado":** En este experimento el derecho al olvido se implementa como **anonimización**, no como eliminación física de registros. **Anonimizar** = quitar o enmascarar los datos que identifican a la persona (PII), de modo que la persona deja de ser identificable ("se la olvida"); los registros pueden seguir existiendo con datos anónimos (útil para integridad referencial, reservas, estadísticas). **Eliminar** = borrar las filas; en este PoC no se eliminan filas para preservar integridad referencial (p. ej. reservas) y trazabilidad. Por tanto: **"olvidar" aquí = anonimizar**; no es lo mismo que eliminar registros.

**Correr el experimento desde cero y actualizar el documento:** En `poc5-gdpr` ejecuta `./scripts/ejecutar_experimento_desde_cero.sh`. Se genera `EXPERIMENTO_SALIDA.txt` con todos los resultados y logs. Abre ese archivo, copia cada bloque (Health, Users, User read model, Reservations, Analytics, Audit events, API TFO, logs de los cuatro servicios) y pégalo en este informe en Anexo A y en Anexo B (B.1 Resultados y B.2 Logs), sustituyendo el contenido de ejemplo.

---

## 1. Cómo se corre el experimento

### 1.1 Levantar el entorno (o ejecutar todo desde cero)

**Opción recomendada — experimento desde cero (estado limpio, T1+T2+T3):**
```bash
cd poc5-gdpr
./scripts/ejecutar_experimento_desde_cero.sh
```
El script hace: `docker compose down -v` → `up -d` (seis contenedores) → espera 30 s → POST derecho-olvido → espera 10 s → escribe en `EXPERIMENTO_SALIDA.txt` todos los resultados y logs. Abre `EXPERIMENTO_SALIDA.txt` y copia cada sección al informe (Anexo A y B).

**Opción manual — solo levantar:**
```bash
cd poc5-gdpr
docker compose up -d
```

Servicios:

| Servicio | Contenedor | Puerto / URL |
|----------|------------|--------------|
| PostgreSQL | poc5_gdpr_db | localhost:5433 (DB: `poc5_gdpr`, user/pass: postgres) |
| RabbitMQ | poc5_gdpr_rabbitmq | AMQP 5672, Management http://localhost:15672 (guest/guest) |
| Core User Service | poc5_gdpr_core_user_service | http://localhost:8000 |
| Core Reader | poc5_gdpr_core_reader | consumidor (sin HTTP) |
| Core Reservations | poc5_gdpr_core_reservations | consumidor (sin HTTP) |
| Apoyo Analytics | poc5_gdpr_apoyo_analytics | consumidor (sin HTTP) |

**Para que el experimento tenga sentido, los tres consumidores (Reader, Reservations, Analytics) deben estar levantados.** Si falta alguno (por ejemplo Analytics), solo habrá 2 completados en auditoría y la corrida no es válida. Comprobar que todo esté arriba:

```bash
docker compose ps
curl -s http://localhost:8000/health
```

Verificar que aparezcan **los seis** contenedores en running. Si falta `poc5_gdpr_apoyo_analytics`, el experimento no es válido hasta que esté levantado y se vuelva a ejecutar el derecho al olvido (tras reset de BD si hace falta).

**Si la imagen no corre (contenedor sale o no arranca):** Ejecutar desde la carpeta correcta (`cd poc5-gdpr`), tener Docker en marcha, usar `./scripts/diagnostico_docker.sh`, revisar logs del contenedor que falla (`docker logs poc5_gdpr_core_user_service`), o reconstruir sin caché: `docker compose build --no-cache` y luego `docker compose up -d`.

### 1.2 Usuario de prueba (seed)

- **User ID:** `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11`
- Creado en `init.sql` en: `users`, `user_read_model`, `reservations`, `analytics_user_activity`.

Para repetir el experimento con datos frescos: `docker compose down -v` → `docker compose up -d` → esperar ~10 s.

### 1.3 Ejecutar los casos (happy path y unhappy paths)

**Happy path (obligatorio):** Registrar estado ANTES (opcional), disparar `POST .../derecho-olvido`, anotar T0, esperar propagación, obtener TFO con `GET .../audit/tfo/{user_id}`, verificar ausencia de PII en users, user_read_model, reservations, analytics.

**Unhappy path 1 — Evento perdido (opcional):** Detener un consumidor antes del POST, disparar derecho al olvido, comprobar TFO y PII; luego levantar el consumidor y ver si recupera el mensaje (cola persistente).

**Unhappy path 2 — Analytics lento (opcional):** Añadir delay artificial en Analytics (ej. `DELAY_ANALYTICS_SEC=15`) o saturar la cola; medir TFO.

---

## 2. Información necesaria para el informe

- **Métrica TFO:** T0 (POST derecho-olvido), T1/T2/T3 (completados reader, reservations, analytics), TFO en segundos, `tfo_under_3_min`.
- **Evidencias antes/después:** SELECT en users, user_read_model, reservations, analytics_user_activity (antes y después del derecho al olvido).
- **Registro de auditoría:** `SELECT event_type, user_id, consumer_id, timestamp FROM audit_events ORDER BY timestamp;` — debe haber 1 `solicitud_olvido` y 3 `completado`.
- **Casos ejecutados:** Tabla con Happy path, Unhappy 1, Unhappy 2; estado (Completado/Ejecutado/No ejecutado) y descripción.

---

## 3. Resultados (informe final)

Resultados de la corrida ejecutada (ej. 2026-03-01) con usuario de prueba `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11`.

### 3.1 Métrica TFO (resumen)

| Dato | Valor |
|------|--------|
| T0 (solicitud aceptada) | 2026-03-01T20:07:34.694813Z |
| T1 (Reader completado) | 2026-03-01T20:07:34.731174 |
| T2 (Reservations completado) | 2026-03-01T20:07:34.730868 |
| T3 (Analytics completado) | 2026-03-01T20:07:34.730721 |
| **TFO (segundos)** | 0.04 |
| Meta TFO < 3 min | **Sí** |

### 3.2 Evidencias antes / después

| Sistema | Antes (PII visible) | Después (anonimizado) |
|---------|---------------------|------------------------|
| User Service (users) | email: test@travelhub.com, name: Test User, anonymized=false | anon_...@deleted.local, DELETED, true |
| Reader (user_read_model) | email: test@travelhub.com, name: Test User, anonymized=false | anon_...@deleted.local, DELETED, true |
| Reservations | user_id = a0eebc99-... | user_id = 00000000-0000-0000-0000-000000000001 |
| Analytics | user_id presente, anonymized=false | anonymized=true |

Integridad referencial en reservas: **Sí** (reservas conservadas con user_id anonimizado).

### 3.3 Registro de auditoría

1 `solicitud_olvido` (T0) + 3 `completado` (reader, reservations, analytics). Ver salida de `audit_events` en Anexo A/B.

### 3.4 Casos ejecutados

| Caso | Estado | Descripción / TFO / ajustes |
|------|--------|-----------------------------|
| Happy path | **Completado** | TFO 0.04 s; PII eliminado en los cuatro sistemas. Meta TFO < 3 min cumplida. |
| Unhappy 1 (evento perdido) | **Ejecutado** | Consumidor Analytics detenido antes del POST → solo 2 completados, PII residual en Analytics. Al levantar Analytics, mensaje en cola procesado; TFO final 70.4 s (< 3 min). Ajuste: colas duraderas, reintentos, DLQ, monitorear consumidores. |
| Unhappy 2 (Analytics lento) | **Ejecutado** | Delay 15 s en Analytics. TFO 15.04 s; meta < 3 min cumplida. Ajuste: timeouts, capacidad, monitoreo del TFO. |

### 3.5 Conclusiones de los unhappy paths

- **Unhappy 1:** Cola persistente evita pérdida del evento; recuperación al levantar el consumidor. PII residual temporal hasta que Analytics completa. Recomendación: persistencia, reintentos, DLQ, alertas si falta completado.
- **Unhappy 2:** TFO lo define el consumidor más lento; diseño tolerante si completa dentro de 3 min. Recomendación: monitorear TFO y carga de consumidores.

---

## 4. Conclusiones (informe final)

### 4.1 Validación de la hipótesis

| Criterio | Cumple | Comentario |
|----------|--------|------------|
| TFO < 3 minutos | **Sí** | TFO medido: 0.04 s. |
| Ausencia de PII en User Service, Reader, Reservas y Analytics | **Sí** | Usuario anonimizado en los cuatro sistemas. |
| Integridad referencial en reservas | **Sí** | Reservas conservadas con user_id anónimo. |
| Registro de auditoría (T0 + completado por consumidor) | **Sí** | 1 solicitud_olvido + 3 completado en audit_events. |

**Conclusión:** Se **valida** la hipótesis H1: la propagación distribuida por eventos permite cumplir el derecho al olvido en tiempo acotado (TFO 0.04 s) y con auditoría completa.

### 4.2 Cumplimiento (Historia A5 y Semana 2)

- **Derecho al olvido:** Cumplido mediante **anonimización** en User Service, Reader, Reservations y Analytics.
- **Auditoría:** Cumplido (T0 + completado por reader, reservations, analytics).

### 4.3 Limitaciones y mejoras

- **Limitaciones:** PII residual temporal en Unhappy 1 hasta recuperación del consumidor; TFO dominado por consumidor lento en Unhappy 2. Entorno local.
- **Ajustes propuestos:** Colas y mensajes persistentes, DLQ, reintentos; monitoreo de completado por consumidor y del TFO (alertas si TFO se acerca a 3 min).

---

## 5. Checklist para cerrar el experimento

- [ ] Entorno con los seis contenedores en running (incl. apoyo_analytics).
- [ ] Happy path ejecutado; T0 y TFO anotados.
- [ ] Ausencia de PII verificada en users, user_read_model, reservations, analytics.
- [ ] audit_events documentado (solicitud_olvido + 3 completado).
- [ ] Resultados y conclusiones redactados; casos happy/unhappy documentados.

---

## 6. Referencia rápida (comandos)

```bash
cd poc5-gdpr
./scripts/ejecutar_experimento_desde_cero.sh
# O manual: docker compose up -d; luego:
curl -s -X POST "http://localhost:8000/users/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11/derecho-olvido"
curl -s "http://localhost:8000/audit/tfo/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11"
docker exec poc5_gdpr_db psql -U postgres -d poc5_gdpr -c "SELECT event_type, user_id, consumer_id, timestamp FROM audit_events ORDER BY timestamp;"
```

---

## Anexo A. Evidencias (salida de comandos)

*(Sustituir con la salida real de HEALTH, Users, user_read_model, Reservations, Analytics, audit_events y API TFO de `EXPERIMENTO_SALIDA.txt` o de los comandos ejecutados.)*

## Anexo B. Logs de los servicios

*(Sustituir con los logs de core_user_service, core_reader, core_reservations, apoyo_analytics de la corrida.)*

---

[← Experimento PoC-5 (diseño)](Experimento-derecho-olvido) | [Semana 5](Semana-5) | [Semana 6](Semana-6)
