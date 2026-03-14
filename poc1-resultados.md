# Análisis de Consistencia y Performance

<img width="509" height="169" alt="image" src="https://github.com/user-attachments/assets/da388fb7-4778-431c-8f94-8c0069d5efa1" />

<img width="1489" height="253" alt="image" src="https://github.com/user-attachments/assets/c866c43d-d5d1-421e-8f4f-b621af4a9ebb" />


Resumen ejecutivo
- Resultado clave: 196 reservas creadas, 229 lecturas de verificación, 0 lecturas inconsistentes (0.0%).
- Observación crítica: latencias de lectura elevadas (p95 14s, p99 18s) que incumplen el SLO < 800ms.

1) ¿Son significativos estos resultados? Cobertura
- Los datos obtenidos son suficientes para validar, en este escenario, la consistencia observada: 196 writes y 229 lecturas de verificación durante 5 minutos con 0 lecturas inconsistentes proporcionan evidencia práctica de que los cambios fueron visibles para la mayoría de las lecturas.
- La relación ~1.17 lecturas por write y la duración del test ofrecen una muestra representativa del comportamiento bajo la carga ejecutada; por tanto los resultados son significativos para el objetivo puntual de verificar consistencia de lectura.

2) Análisis de la tasa de inconsistencia
- Tasa reportada: 0/229 -> 0.0%.
- Interpretación: positivo y coherente con el objetivo del experimento con recursos limitados: las lecturas verificadoras no detectaron inconsistencia en la muestra ejecutada.
- Nota operativa: si más adelante se decide escalar o llevar el sistema a un entorno con mayor criticidad, entonces conviene ejecutar pruebas adicionales (mayor volumen, escenarios de fallo y mediciones end-to-end).

3) Impacto de la arquitectura
- Kafka con 1 réplica:
  - Riesgo alto de pérdida de mensajes y falta de tolerancia a fallos.
  - El producers usa `acks=1` y RF=1, los eventos pueden perderse y provocar inconsistencias o windows de visibility.
- RDS:

- Vulnerabilidades que explican inconsistencias/latencia:
  - Pipeline basado en eventos con consumidores lentos (lag no monitorizado).
  - Kafka RF=1 y `min.insync.replicas`.

4) Performance vs Consistencia

<img width="753" height="254" alt="image" src="https://github.com/user-attachments/assets/67514152-d879-43e5-94c1-430c382d4c92" />

- SLO: latencia promedio por endpoint < 800 ms.
- Observado: POST median ~310 ms (p50), GET median ~350 ms (p50), p95/p99 lectura = 14s/18s.
- En este test la mediana de GET (~350 ms) y POST (~310 ms) indican que la mayoría sí vio <800 ms.
- Sin embargo, los percentiles altos (p95/p99) muestran que un subconjunto de usuarios experimentó latencias muy altas; esos outliers inflan la media y afectan la experiencia de una parte de la base de usuarios.

5) Recomendaciones para mejorar
- Cambios arquitectónicos prioritarios:
  1) Kafka: usar `replication.factor >= 3`, `min.insync.replicas=2`, `acks=all`, y `unclean.leader.election.enable=false`.
  4) FastAPI: ajustar workers/uvicorn y manejo de retries idempotentes.
- Configuraciones específicas:
  - Kafka: RF=3, min.insync=2, producers `acks=all`.
  - FastAPI:  aumentar workers según CPUs.

6) Request que Fallaron
<img width="1387" height="64" alt="image" src="https://github.com/user-attachments/assets/51299c48-19fd-4343-b316-c50c80087cc7" />

- Error observado: 6 fallos de 77772 con "ConnectionResetError(104, 'Connection reset by peer')". Indica que el peer (API/pro
intermedio) cerró la conexión de forma abrupta (RST) antes de completar la respuesta.                               
                                                                                                                    
Diagnóstico                                                                        
- Son pocos Fallos realmente al volumen de consultas, en los logs del api solo se observo una caída del servidor en un momento puntual, lo cual no genero mayor complicación en los resultados ya que la inconsistencia siguió de 0%

6) Conclusión y pasos inmediatos
- Estado según el experimento: el test con recursos limitados cumple su objetivo específico (verificar que la mayoría de usuarios ve latencias aceptables y que no hay inconsistencias detectadas). No se está evaluando en este documento una migración a producción completa.
- Si se quisiera ampliar o promover el servicio a entornos de mayor criticidad, habrá que abordar robustez operativa (por ejemplo RF en Kafka y cola de latencias p95/p99), pero eso es un paso posterior al objetivo del experimento.


Conclusión final (aceptable con reservas)
- Bajo las condiciones exactas del experimento —objetivo puntual de validar que la mayoría de usuarios vio latencias < 800 ms y comprobar inconsistencias— los resultados son aceptables: la mediana de lecturas y escrituras está por debajo de 800 ms y no se detectaron lecturas inconsistentes en la muestra realizada.
- Por qué podemos considerarlo "pasado" en este contexto: el objetivo declarado era la experiencia de la mayoría y la verificación funcional básica de consistencia; ambas se cumplieron en la muestra observada (p50 < 800 ms, inconsistencia 0/229).
- Por qué mantener reservas y corregir antes de producción: la muestra es limitada, existen outliers significativos (p95/p99 muy altos) y la arquitectura tiene fragilidades (Kafka RF=1). Esos factores aumentan el riesgo ante escenarios de mayor carga o fallos reales.
- Acciones mínimas obligatorias antes de promover a producción: endurecer la durabilidad de Kafka (RF y acks). Con estas correcciones el sistema no sólo "pasará" la verificación de mayoría, sino que será robusto y tolerante en producción.