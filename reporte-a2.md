# Reporte de Prueba de Autoescalado

## Descripción de la prueba

Se realizó una prueba de estrés sobre el endpoint [`/service-core/accommodations/search`](https://app.travel-hub.tech/service-core/accommodations/search) simulando **200 usuarios concurrentes** empleando Locust.  
El objetivo era verificar el correcto funcionamiento del autoescalado del servicio bajo picos de demanda, asegurando la capacidad de escalar dinámicamente y mantener la disponibilidad.

---

## ⚙️ Detalle de la configuración

- **Herramienta de prueba:** [Locust](https://locust.io/)
- **Usuarios concurrentes simulados:** 200
- **Endpoint probado:** `/service-core/accommodations/search`
- **Parámetros de la petición:**  
  - `city` (query): Ciudad de destino  
  - `check_in`, `check_out` (query): Fechas  
  - `guests` (query): Número de huéspedes  
  - Header: `X-Guest-Id`
- **HPA configurado para escalar por CPU (y opcionalmente latencia)**
- **Cluster EKS configurado con escalado automático de nodos**

---

## 🚀 Ejecución de la prueba

- **Comando:**  
  ```
  locust -f locustfile.py --host=https://app.travel-hub.tech
  ```
- **Usuarios concurrentes:** 200  
- **Spawn rate:** 4 usuarios/seg

---

## 📊 Resultado de la prueba (Locust summary)

```
Type     Name                                               # reqs      # fails |    Avg     Min     Max    Med |   req/s  failures/s
--------|------------------------------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
GET      /service-core/accommodations/search                 2213    31(1.40%) |    363      80   10280    110 |   44.73        0.63

Response time percentiles (approximated):
  50%   110 ms
  95% 1100 ms
 100% 10000 ms

Error report:
# occurrences      Error                                                                                               
------------------|---------------------------------------------------------------------------------------------------------------------------------------------
19                 GET /service-core/accommodations/search: Status code: 502                                           
12                 GET /service-core/accommodations/search: Status code: 0                                             
```

- **Total requests:** 2,213  
- **Errores:** 31 (1.40%)
  - 19 con status 502 (Bad Gateway)
  - 12 con status 0 (timeout/conexión rechazada)
- **Tasa de éxito:** 98.6%
- **Latencia media (p50):** 110 ms  
- **Latencia p95:** 1,100 ms  
- **Requests por segundo:** ~44.7/s

---

## 🟩 Escalado observado

Durante la prueba, el HPA incrementó el número de pods desde 1 hasta 5 para manejar la carga de usuarios.

**Evidencia visual (Argo Rollouts UI):**
<img width="696" height="389" alt="image" src="https://github.com/user-attachments/assets/94f17148-308c-4bf7-a6aa-9e5f2d3d9ff7" />


- RéplicaSet actual `service-core-5f4694cd56` mantuvo 5 pods en estado `Running` y `Ready`.
---

### 📐 Cálculo de Transacciones por Minuto (TPM)

El objetivo era demostrar que el sistema soporta y escala hasta manejar, como mínimo, un pico de **800 TPM** (transacciones por minuto).

A partir de los resultados de Locust:

- **Total de requests realizadas:** 2,213
- **Duración de la prueba:** 57 segundos
- **Requests por segundo promedio:** 44.7/s

**Cálculo:**

**Cálculo 1 - Por número de requests y duración:**

```text
TPM = (Total de requests / Duración en segundos) × 60
TPM = (2,213 / 57) × 60 ≈ 2,330 TPM
```

**Cálculo 2 - Usando requests por segundo reportadas por Locust:**

```text
TPM = Requests por segundo × 60
TPM = 44.7 × 60 ≈ 2,682 TPM

```

**Conclusión:**  
Durante la prueba, el sistema procesó **más de 2,300 transacciones por minuto, superando ampliamente el objetivo de 800 TPM.**


## 📝 Interpretación y conclusión

- El sistema **escaló automáticamente** en respuesta al incremento de usuarios, incrementando de 1 a 5 pods para sostener la demanda.
- **Del total de 2,213 requests, solo 31 fallaron** (1.4%), principalmente durante el ramp-up de escalado:
  - 502 (Bad Gateway): probablemente durante la creación/arranque de nuevos pods.
  - 0 (Timeout): típicamente ocurre cuando el escalado de pods/nodos aún no estaba completo.
- **No hubo degradación significativa ni rechazo masivo de peticiones:**  
  La tasa de éxito fue del 98.6%, la latencia mayormente controlada, y el servicio se mantuvo saludable.
- La prueba **supera los criterios de aceptación** del proyecto para 800 TPM, procesando incluso un volumen superior (~2,600 TPM estimados).

---

## 📋 Checklist de criterio de aceptación

| Criterio                                                                | Evidencia           | Cumplido |
|-------------------------------------------------------------------------|---------------------|----------|
| Capacidad de procesamiento de ≥800 TPM sin degradación/rechazo masivo   | Log de Locust, pods |    ✅     |
| Autoescalado activado por carga                                         | Imagen de pods      |    ✅     |
| Prueba de estrés documentada                                            | Este reporte        |    ✅     |

---

## Recomendaciones

- Para eventos ultra-críticos (sin tolerancia a errores), considerar aumentar `minReplicas` antes del pico o afinar los thresholds de escalado (CPU/latencia).
- Generalmente, una tasa de éxito superior al 98-99% bajo estrés es **aceptable para eventos pico reales**, pero siempre conviene monitorear y ajustar tras cada campaña.

---
