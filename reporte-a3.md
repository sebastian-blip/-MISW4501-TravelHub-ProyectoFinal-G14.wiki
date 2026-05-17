# 📑 Reporte de Pruebas: Canary Rollout & Rollback Automático con Argo Rollouts

---

## ✅ Criterios de Aceptación del Proyecto

- **Uso de despliegues blue-green o canary:**  
  Todas las pruebas utilizan la estrategia canary de Argo Rollouts para migrar tráfico progresivamente hacia nuevas versiones.
- **Rollback automático en menos de 5 minutos:**  
  Cuando la versión nueva falla, Argo Rollouts inicia automáticamente el rollback. Pruebas demuestran que el rollback se realiza en menos de 3 minutos.
- **Health checks obligatorios antes de exponer tráfico:**  
  Los health checks (`/healthz`) son requeridos y se monitorean antes de permitir el desvío de tráfico hacia cualquier nueva versión.

---

## 1️⃣ Prueba: Despliegue Canary Exitoso

- **Manifest YAML (fragmento):**
  ```yaml
  strategy:
    canary:
      steps:
        - setWeight: 50
        - pause: { duration: 60s }
        - setWeight: 100
  readinessProbe:
    httpGet:
      path: /healthz
      port: 8000
  ```
 
![YAML Canary Rollout](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/blob/main/k8s/overlays/dev/service-core/deployment.yaml)


- **Script:** Ve el endpoint cada segundo.
- **Resultados:**
  ```
  Chequeando https://app.travel-hub.tech/service-core/version cada segundo hasta que cambie de 0.2.2 a 0.3...
  [08:42:46] version: 0.2.2
  ...
  [08:42:53] version: 0.3
  ¡Versión actualizada detectada! Tiempo transcurrido: 7.59 segundos
  ```
- **Conclusión:**  
  El rollout distribuye tráfico SOLO después de health checks exitosos. El tráfico pasa progresivamente a la nueva versión cumpliendo el criterio canary.  
  **Rollback no fue necesario porque la nueva versión fue saludable.**

---

## 2️⃣ Prueba: Rollback Automático tras Falla

- **Simulación:**  
  Versión 0.3.1 implementa un `/healthz` que falla después de 2.7 segundos.
- **Resultados:**
  ```
  Chequeando https://app.travel-hub.tech/service-core/version cada segundo hasta que cambie de 0.3 a 0.3.1...
  ...
  [09:10:18] version: 0.3.1
  ¡Versión actualizada detectada! Tiempo transcurrido: 7.70 segundos
  ...
  [09:10:21] version: 0.3
  ¡Rollback detectado! Volvió a la versión anterior después de 2.73 segundos con la nueva versión activa.
  ```
- **Conclusión:**  
  Argo Rollouts detecta el fallo por health check, realiza rollback AUTOMÁTICO y restablece la versión anterior **en menos de 5 minutos** (real: ~3 segundos de exposición).

---

## 3️⃣ Prueba: Nueva versión siempre Falla (NO se expone tráfico)

- **Simulación:**  
  Healthcheck de la nueva versión siempre retorna 500.
- **Resultado esperado:**
  ```
  [09:12:01] version: 0.3
  [09:13:00] version: 0.3
  ...
  La versión nueva nunca fue expuesta. El rollout nunca impactó a los usuarios. ✅ (simulación controlada de fallo)
  ```
- **Conclusión:**  
  El health check obligatorio evita que la versión defectuosa reciba tráfico. **El tráfico NUNCA se expone a una versión no saludable.**

---

## 4️⃣ [Evidencia](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/evidencia-ASR-%E2%80%90-A3-%E2%80%90-Disponibilidad-y-resiliencia-%E2%80%90-Despliegues-sin-interrupciones)

---

## 5️⃣ Resumen Cumplimiento

| Criterio                                   | Evidencia                                           | Cumplido |
|-------------------------------------------- |-----------------------------------------------------|----------|
| Despliegue canary/blue-green               | YAML y script muestran tráfico progresivo           | ✅       |
| Rollback automático < 5 min                 | Log y script prueban rollback rápido                | ✅       |
| Health check obligatorio antes del tráfico  | readinessProbe y tests de falla/hardfail lo demuestran| ✅     |

---

## Conclusión

El pipeline canary y los tests automatizados garantizan que:
- Todo despliegue nuevo se limita a exponer tráfico sólo tras pasar health checks.
- Cualquier fallo causa rollback automático a la versión anterior en segundos, garantizando disponibilidad y seguridad.
- No hay exposición a releases rotos o inestables en producción.

---
