# A2 Escalabilidad 
---

### Escalabilidad horizontal de la aplicación (Pods)
**Descripción:** El sistema debe aumentar réplicas automáticamente cuando sube la carga.  
**Criterio de aceptación (ejemplo):**
- Bajo una carga constante, el/los HPA(s) incrementan réplicas hasta estabilizar métricas objetivo.
- No hay degradación severa del servicio mientras escala (p.ej. sin timeouts masivos).

**Evidencia esperada:**
- `kubectl get hpa -w` mostrando aumento de `CURRENT/ TARGET` y `REPLICAS`.
- `kubectl get pods -w` mostrando creación de nuevos pods.

---

### Escalabilidad del clúster (Nodes)
**Descripción:** El clúster debe añadir nodos automáticamente cuando no hay capacidad.  
**Criterio de aceptación (ejemplo):**
- Cuando los pods quedan en `Pending` por falta de CPU/mem, el Cluster Autoscaler agrega nodos.
- Los pods `Pending` pasan a `Running` después del scale-out del clúster.

**Evidencia esperada:**
- `kubectl get nodes` mostrando nuevos nodos.
- Eventos: `kubectl describe pod <pod-pending>` y eventos de autoscaler (si los estás exportando).
- CloudWatch: escalado del Auto Scaling Group / NodeGroup.

---


### Resiliencia durante el escalado
**Descripción:** Escalar no debe provocar caídas amplias del servicio.  
**Criterio de aceptación (ejemplo):**
- Durante el scale-out, el porcentaje de fallos no excede el umbral definido.
- No hay reinicios por OOM/CrashLoopBackOff causados por carga esperada.

**Evidencia esperada:**
- `kubectl get pods` sin `CrashLoopBackOff`.
- Logs sin errores sistemáticos.
- Locust sin picos grandes de fallos sostenidos.

---

### Evidencia de escalado
- Réplicas iniciales:
- Réplicas máximas:
- Nodos iniciales:
- Nodos máximos:
- Tiempo hasta estabilizar (aprox)
---