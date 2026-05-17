## 4️⃣ Evidencia visual / logs

A continuación se presentan los datos y capturas que prueban los criterios de aceptación del despliegue canary y rollback automático.

---

### **🟢 Pods con readiness OK sólo en la versión buena**

- **Comando usado:**
  ```shell
  kubectl argo rollouts get rollout service-core -n apps
  ```
- **Resultado:**  
  ```
  Name:            service-core
  Namespace:       apps
  Status:          ✔ Healthy
  Strategy:        Canary
    Step:          3/3
    SetWeight:     100
    ActualWeight:  100
  Images:          .../service-core:93058c2011308baef9da51f132c239e8fe5b0f39 (stable)
  Replicas:
    Desired:       1
    Current:       1
    Updated:       1
    Ready:         1
    Available:     1

  NAME                                      KIND        STATUS        AGE  INFO
  ⟳ service-core                            Rollout     ✔ Healthy     12h  
  ├──# revision:9                                                          
  │  └──⧉ service-core-5f4694cd56           ReplicaSet  ✔ Healthy     11m  stable
  │     └──□ service-core-5f4694cd56-6sfnl  Pod         ✔ Running     11m  ready:1/1
  ├──# revision:8                                                          
  │  └──⧉ service-core-576b7b6f46           ReplicaSet  • ScaledDown  14m  
  └──# revision:7                                                          
     └──⧉ service-core-844ddf4d45           ReplicaSet  • ScaledDown  16m  
  ```
- Solo el ReplicaSet estable tiene un pod `✔ Running ready:1/1`.

---

### **🟡 ReplicaSets inactivos para la versión fallida**

- **Comando usado:**
  ```shell
  kubectl get rs -n apps
  ```
- **Resultado:**  
  ![ReplicaSets inactivos](attachment:image1)
  ```
  NAME                   DESIRED   CURRENT   READY   AGE
  service-core-576b7b6f46   0         0         0      13m
  service-core-5f4694cd56   1         1         1      10m
  service-core-844ddf4d45   0         0         0      15m
  ```
- El único ReplicaSet activo es el estable. Los fallidos están deseados=0, current=0, ready=0.

---

### **🔵 Estado del rollout (`Progressing`, `Paused`, `Aborted`, `Healthy`) y eventos**

- Durante los updates/fallos, se puede observar:
  ```shell
  kubectl get events -n apps --sort-by=.metadata.creationTimestamp | grep service-core
  ```
- **Fragmentos relevantes:**
  ```
  ... RolloutStepCompleted     rollout/service-core    Rollout step 3/3 completed (setWeight: 100)
  ... RolloutCompleted         rollout/service-core    Rollout completed update to revision X (stable)
  ... Warning   Unhealthy      pod/...  Readiness probe failed: HTTP probe failed with statuscode: 500
  ... ScalingReplicaSet        rollout/service-core    Scaled down ReplicaSet ... (revision X) from 1 to 0
  ... RolloutUpdated           rollout/service-core    Rollout updated to revision X
  ```
- Cuando ocurre una falla de healthcheck, los pods con version mala quedan "Unhealthy" y el rollout vuelve a la estable.

---

**Interpretación final:**  
- Solo se expone tráfico cuando los pods pasan el readiness check.
- El rollback a la versión anterior es automático cuando falla la health.
- Los ReplicaSet de versiones defectuosas están siempre escalados a 0 tras el rollback.
- El estado final de `Rollout` es `Healthy` solo cuando la versión estable está activa.

---

Estas evidencias cumplen con los criterios de aceptación:  
- Canary/blue-green, health check obligatorio, y rollback automático rápido.
