# Reporte de Tests Unitarios y de Carga

**Fecha:** 2026-05-17  
**Servicio:** service-core  
**Total tests unitarios ejecutados:** 147  
**Estado global:** ✅ Todos pasan

---

## 1. Tests de Usuarios

### 1.1 Router de Usuarios
**Archivo:** `tests/unit/test_user_router.py`  
**Framework:** pytest + TestClient (FastAPI)

| Test | Descripción | Estado |
|------|-------------|--------|
| `test_get_user_by_id_success` | GET /users/{id} retorna 200 con datos correctos | ✅ Pass |
| `test_get_user_by_id_not_found` | GET /users/{id} inexistente retorna 404 | ✅ Pass |
| `test_get_user_by_email_success` | GET /users?email=... retorna 200 | ✅ Pass |
| `test_get_user_by_email_not_found` | GET /users?email=... inexistente retorna 404 | ✅ Pass |
| `test_get_user_profile_success` | GET /users/profile con JWT retorna perfil + conteos | ✅ Pass |
| `test_get_user_profile_not_found` | GET /users/profile usuario inexistente retorna 404 | ✅ Pass |
| `test_get_user_invalid_uuid` | GET /users/{uuid_invalido} retorna 422 | ✅ Pass |

**Resultado:** 7/7 passed

### 1.2 Handlers de Usuarios
**Archivo:** `tests/unit/test_get_user_handler.py`

| Test | Descripción | Estado |
|------|-------------|--------|
| `test_get_user_by_id_success` | Handler GetUserById retorna UserResponse | ✅ Pass |
| `test_get_user_by_id_not_found` | Handler GetUserById lanza ValueError | ✅ Pass |
| `test_get_user_by_email_success` | Handler GetUserByEmail retorna UserResponse | ✅ Pass |
| `test_get_user_by_email_not_found` | Handler GetUserByEmail lanza ValueError | ✅ Pass |
| `test_user_response_from_orm` | Conversión User → UserResponse correcta | ✅ Pass |
| `test_user_response_structure` | Estructura de UserResponse validada | ✅ Pass |
| `test_get_user_profile_success` | Handler GetUserProfile retorna conteos de reservas | ✅ Pass |
| `test_get_user_profile_not_found` | Handler GetUserProfile lanza ValueError | ✅ Pass |

**Resultado:** 8/8 passed

### Cobertura de usuario
- ✅ Perfil completo con datos básicos
- ✅ Conteo de reservas pasadas (`past_reservations_count`)
- ✅ Conteo de reservas pendientes (`pending_reservations_count`)
- ✅ Autenticación vía JWT (mock con dependency_override)
- ✅ Manejo de usuarios inexistentes (404)
- ✅ Validación de UUID (422)

---

## 2. Tests de Reservaciones

### 2.1 Handlers de Consulta
**Archivo:** `tests/unit/test_get_reservation_handler.py`

| Test | Descripción | Estado |
|------|-------------|--------|
| `test_get_reservation_by_id_success` | Handler retorna ReservationResponse con user y guests | ✅ Pass |
| `test_get_reservation_by_id_not_found` | Handler lanza ValueError para ID inexistente | ✅ Pass |
| `test_get_reservation_by_code_success` | Handler retorna por confirmation_code | ✅ Pass |
| `test_get_reservation_by_code_not_found` | Handler lanza ValueError para código inexistente | ✅ Pass |
| `test_list_by_user_success` | Lista por usuario retorna items con user/guests | ✅ Pass |
| `test_list_by_user_empty` | Lista vacía retorna total=0 | ✅ Pass |
| `test_list_all_success` | Listado general retorna paginación correcta | ✅ Pass |
| `test_reservation_response_from_orm` | Conversión ORM incluye user y reservation_guests | ✅ Pass |

**Resultado:** 8/8 passed

### 2.2 Router de Reservaciones
**Archivo:** `tests/unit/test_reservation_router.py`

| Test | Descripción | Estado |
|------|-------------|--------|
| `test_create_reservation_success` | POST /reservations crea y retorna 200 | ✅ Pass |
| `test_create_reservation_bad_request` | Payload inválido retorna 400 | ✅ Pass |
| `test_get_reservation_by_id_success` | GET /reservations/{id} retorna 200 | ✅ Pass |
| `test_get_reservation_by_id_not_found` | ID inexistente retorna 404 | ✅ Pass |
| `test_get_reservation_by_code_success` | GET /reservations/code/{code} retorna 200 | ✅ Pass |
| `test_list_reservations_by_user_success` | GET /reservations/user con JWT retorna lista | ✅ Pass |
| `test_list_all_reservations_success` | GET /reservations retorna paginación | ✅ Pass |
| `test_update_reservation_status_success` | PATCH status actualiza y retorna 200 | ✅ Pass |
| `test_update_reservation_status_not_found` | Status en reserva inexistente retorna 400 | ✅ Pass |
| `test_create_reservation_invalid_payload` | Payload malformado retorna 422 | ✅ Pass |

**Resultado:** 10/10 passed

### Cobertura de reservaciones
- ✅ Reserva por ID incluye `user` y `reservation_guests`
- ✅ Reserva por código de confirmación incluye relaciones
- ✅ Listado por usuario autenticado
- ✅ Listado general paginado
- ✅ Creación de reserva
- ✅ Actualización de estado
- ✅ Usuario anónimo: `user` es `null`, `reservation_guests` presente
- ✅ Usuario autenticado: `user` poblado con email, nombre, teléfono

---

## 3. Tests de Búsqueda de Accommodations

### 3.1 Handlers de Búsqueda
**Archivo:** `tests/unit/test_search_accommodations_handler.py`

| Test | Descripción | Estado |
|------|-------------|--------|
| `test_search_success` | Búsqueda válida retorna resultados paginados | ✅ Pass |
| `test_search_invalid_dates` | check_out <= check_in lanza ValueError | ✅ Pass |
| `test_search_invalid_guests` | guests < 1 lanza ValueError | ✅ Pass |
| `test_search_query_structure` | Estructura de SearchAccommodationsQuery validada | ✅ Pass |
| `test_accommodation_search_result_structure` | Estructura de resultado validada | ✅ Pass |

**Resultado:** 5/5 passed

### 3.2 Router de Accommodations
**Archivo:** `tests/unit/test_accommodation_router.py`

| Test | Descripción | Estado |
|------|-------------|--------|
| `test_search_accommodations_success` | GET /accommodations/search retorna 200 | ✅ Pass |
| `test_search_accommodations_bad_request` | Parámetros inválidos retornan 400 | ✅ Pass |
| `test_search_accommodations_missing_params` | Faltan parámetros requeridos → 422 | ✅ Pass |
| `test_list_hotels_success` | GET /accommodations/hotels retorna lista | ✅ Pass |
| `test_list_hotels_with_filters` | Filtros aplicados correctamente | ✅ Pass |
| `test_get_hotel_availability_success` | Disponibilidad por hotel retorna 200 | ✅ Pass |
| `test_get_hotel_availability_not_found` | Hotel inexistente retorna 404 | ✅ Pass |
| `test_list_cities_success` | Listado de ciudades retorna 200 | ✅ Pass |
| `test_list_cities_by_country` | Filtrado por país funciona | ✅ Pass |

**Resultado:** 9/9 passed

---

## 4. Pruebas de Carga (Load Testing)

### 4.1 Herramienta
**Locust 2.44.0** — Script: `tests/load/locustfile.py`

### 4.2 Escenarios simulados
| Escenario | Peso | Descripción |
|-----------|------|-------------|
| `search_bogota` | 60% | Búsqueda básica por ciudad y fechas |
| `search_bogota_filtered` | 30% | Búsqueda + filtros de precio |
| `search_medellin` | 10% | Búsqueda en ciudad alternativa |

### 4.3 Configuración de prueba
```
Usuarios concurrentes: 30
Ramp-up: 10 usuarios/segundo
Duración: 30 segundos
Host: http://localhost:8000
```

### 4.4 Métricas de rendimiento

#### Con caché caliente (P95 objetivo: < 800 ms)
| Métrica | search_bogota | search_bogota_filtered | search_medellin | Aggregated |
|---------|---------------|------------------------|-----------------|------------|
| P50 | 3 ms | 3 ms | 3 ms | 3 ms |
| **P95** | **8 ms** ✅ | **6 ms** ✅ | **5 ms** ✅ | **7 ms** ✅ |
| P99 | 580 ms | 10 ms | 9 ms | 550 ms |
| Fallas | 0% | 0% | 0% | 0% |

#### Cache miss (primera consulta, caché frío)
| Escenario | Tiempo de respuesta |
|-----------|---------------------|
| Sin filtros de precio | ~533 ms |
| Con filtros de precio | ~725 ms |

### 4.5 Resultado de carga
✅ **P95 = 7 ms** — Cumple ampliamente el requisito de < 800 ms  
✅ **0% errores** en 436 requests ejecutados  
✅ Cache hit promedio: ~1.5 ms  
✅ Cache miss máximo: ~725 ms (dentro del umbral)

---

## 5. Resumen Global

### Tests unitarios por módulo
| Módulo | Cantidad | Estado |
|--------|----------|--------|
| Accommodations | 14 | ✅ 14/14 |
| Auth | 5 | ✅ 5/5 |
| Device Token | 7 | ✅ 7/7 |
| Hotel Admin | 29 | ✅ 29/29 |
| Hotel Listing | 10 | ✅ 10/10 |
| Hotel Setup | 6 | ✅ 6/6 |
| Login | 5 | ✅ 5/5 |
| Register | 6 | ✅ 6/6 |
| Reservations | 18 | ✅ 18/18 |
| Reservation Flow | 8 | ✅ 8/8 |
| Search Accommodations | 5 | ✅ 5/5 |
| Test Router | 4 | ✅ 4/4 |
| Update Status | 5 | ✅ 5/5 |
| Users | 15 | ✅ 15/15 |
| Health | 1 | ✅ 1/1 |
| **Total** | **147** | **✅ 147/147** |

### Cobertura funcional validada
- ✅ Autenticación JWT (login, registro, token)
- ✅ CRUD de usuarios y perfiles
- ✅ Creación y consulta de reservaciones
- ✅ Estados de reservación
- ✅ Búsqueda de hospedajes con filtros
- ✅ Administración de hoteles (inventario, habitaciones)
- ✅ Manejo de errores (400, 404, 422)
- ✅ Performance bajo carga concurrente (Locust)

### Comando para reproducir
```bash
# Todos los tests unitarios
cd services/service-core
python -m pytest tests/unit/ -v

# Tests de usuario
cd services/service-core
python -m pytest tests/unit/test_user_router.py tests/unit/test_get_user_handler.py -v

# Tests de reservaciones
cd services/service-core
python -m pytest tests/unit/test_get_reservation_handler.py tests/unit/test_reservation_router.py -v

# Pruebas de carga
cd tests/load
locust -f locustfile.py --host=http://localhost:8000 -u 50 -r 10 -t 60s --headless
```
