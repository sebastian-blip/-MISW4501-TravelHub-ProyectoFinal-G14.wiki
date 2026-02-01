# Estrategia de Pruebas #1 – Semana 2

### Documento de Estrategia
[Estrategia de Pruebas (PDF)](https://drive.google.com/file/d/1PDH2ugDGSVY-CwBB6RfOEheTL13CHuYA/view?usp=sharing)

---

## Listado de Escenarios de Prueba

### Módulo: Gestión de Usuarios y Autenticación

1. EP001 - Debería permitir crear un usuario viajero con datos válidos (Aleatorio)
2. EP002 - Debería permitir crear un usuario viajero con datos válidos (A-priori)
3. EP003 - Debería permitir crear un usuario viajero con datos válidos (Pseudo-aleatorio)
4. EP004 - Debería permitir crear un usuario con rol de administrador de hotel (Aleatorio)
5. EP005 - Debería permitir crear un usuario con rol de administrador de hotel (A-priori)
6. EP006 - Debería permitir crear un usuario con rol de administrador de hotel (Pseudo-aleatorio)
7. EP007 - Debería permitir al usuario editar su perfil con email válido (Aleatorio)
8. EP008 - Debería permitir al usuario editar su perfil con email válido (A-priori)
9. EP009 - Debería permitir al usuario editar su perfil con email válido (Pseudo-aleatorio)
10. EP010 - Debería permitir al usuario iniciar sesión y registrar en audit_logs (Aleatorio)
11. EP011 - Debería permitir al usuario iniciar sesión y registrar en audit_logs (A-priori)
12. EP012 - Debería permitir al usuario iniciar sesión y registrar en audit_logs (Pseudo-aleatorio)

### Módulo: Búsqueda y Disponibilidad

13. EP013 - Debería permitir buscar hoteles por destino y fechas (Aleatorio)
14. EP014 - Debería permitir buscar hoteles por destino y fechas (A-priori)
15. EP015 - Debería permitir buscar hoteles por destino y fechas (Pseudo-aleatorio)
16. EP016 - Debería permitir filtrar hoteles por rango de precio (Aleatorio)
17. EP017 - Debería permitir filtrar hoteles por rango de precio (A-priori)
18. EP018 - Debería permitir filtrar hoteles por rango de precio (Pseudo-aleatorio)

### Módulo: Reservas y Bookings

19. EP019 - Debería permitir crear una reserva con datos de huésped válidos (Aleatorio)
20. EP020 - Debería permitir crear una reserva con datos de huésped válidos (A-priori)
21. EP021 - Debería permitir crear una reserva con datos de huésped válidos (Pseudo-aleatorio)
22. EP022 - Debería mantener hold de 15 minutos para evitar overbooking (Aleatorio)
23. EP023 - Debería mantener hold de 15 minutos para evitar overbooking (A-priori)
24. EP024 - Debería mantener hold de 15 minutos para evitar overbooking (Pseudo-aleatorio)
25. EP025 - Debería permitir modificar fechas de reserva existente (Pseudo-aleatorio)
26. EP026 - Debería permitir modificar fechas de reserva existente (Aleatorio)
27. EP027 - Debería permitir modificar fechas de reserva existente (A-priori)
28. EP028 - Debería generar QR code para check-in digital (A-priori)
29. EP029 - Debería generar QR code para check-in digital (Pseudo-aleatorio)
30. EP030 - Debería generar QR code para check-in digital (Aleatorio)

### Módulo: Pagos y Transacciones

31. EP031 - Debería mostrar error al intentar procesar pago con tarjeta inválida (A-priori)
32. EP032 - Debería mostrar error al intentar procesar pago con tarjeta inválida (Pseudo-aleatorio)
33. EP033 - Debería mostrar error al intentar procesar pago con tarjeta inválida (Aleatorio)
34. EP034 - Debería permitir procesar pago tokenizado correctamente (Pseudo-aleatorio)
35. EP035 - Debería permitir procesar pago tokenizado correctamente (Aleatorio)
36. EP036 - Debería mostrar error al intentar pagar con CVV vacío (A-priori)
37. EP037 - Debería mostrar error al intentar pagar con CVV vacío (Pseudo-aleatorio)
38. EP038 - Debería mostrar error al intentar pagar con CVV vacío (Aleatorio)

### Módulo: Hoteles y Propiedades

39. EP039 - Debería permitir crear un hotel con datos válidos (Aleatorio)
40. EP040 - Debería permitir crear un hotel con datos válidos (A-priori)
41. EP041 - Debería permitir crear un hotel con datos válidos (Pseudo-aleatorio)
42. EP042 - Debería permitir agregar amenidades a un hotel existente (Aleatorio)
43. EP043 - Debería permitir agregar amenidades a un hotel existente (A-priori)
44. EP044 - Debería permitir agregar amenidades a un hotel existente (Pseudo-aleatorio)
45. EP045 - Debería permitir subir imágenes del hotel (A-priori)
46. EP046 - Debería permitir subir imágenes del hotel (Pseudo-aleatorio)
47. EP047 - Debería permitir subir imágenes del hotel (Aleatorio)
48. EP048 - Debería permitir crear una reseña de hotel con calificación válida (Aleatorio)
49. EP049 - Debería permitir crear una reseña de hotel con calificación válida (A-priori)
50. EP050 - Debería permitir crear una reseña de hotel con calificación válida (Pseudo-aleatorio)

### Módulo: Habitaciones e Inventario

51. EP051 - Debería permitir crear un tipo de habitación con datos válidos (Aleatorio)
52. EP052 - Debería permitir crear un tipo de habitación con datos válidos (A-priori)
53. EP053 - Debería permitir crear un tipo de habitación con datos válidos (Pseudo-aleatorio)
54. EP054 - Debería permitir actualizar el inventario diario de habitaciones (Aleatorio)
55. EP055 - Debería permitir actualizar el inventario diario de habitaciones (A-priori)
56. EP056 - Debería permitir actualizar el inventario diario de habitaciones (Pseudo-aleatorio)
57. EP057 - Debería permitir crear un plan de tarifas para habitación (A-priori)
58. EP058 - Debería permitir crear un plan de tarifas para habitación (Pseudo-aleatorio)
59. EP059 - Debería permitir crear un plan de tarifas para habitación (Aleatorio)
60. EP060 - Debería mostrar error al crear habitación con capacidad inválida (Aleatorio)
61. EP061 - Debería mostrar error al crear habitación con capacidad inválida (A-priori)
62. EP062 - Debería mostrar error al crear habitación con capacidad inválida (Pseudo-aleatorio)

### Módulo: Notificaciones

63. EP063 - Debería enviar notificación de confirmación de reserva por email (Aleatorio)
64. EP064 - Debería enviar notificación de confirmación de reserva por email (A-priori)
65. EP065 - Debería enviar notificación de confirmación de reserva por email (Pseudo-aleatorio)
66. EP066 - Debería enviar notificación push de recordatorio de check-in (Aleatorio)
67. EP067 - Debería enviar notificación push de recordatorio de check-in (A-priori)
68. EP068 - Debería enviar notificación push de recordatorio de check-in (Pseudo-aleatorio)
69. EP069 - Debería permitir crear plantilla de email personalizada (A-priori)
70. EP070 - Debería permitir crear plantilla de email personalizada (Pseudo-aleatorio)
71. EP071 - Debería permitir crear plantilla de email personalizada (Aleatorio)

### Módulo: Agencias y Partners

72. EP072 - Debería permitir registrar una agencia de viajes con datos válidos (Aleatorio)
73. EP073 - Debería permitir registrar una agencia de viajes con datos válidos (A-priori)
74. EP074 - Debería permitir registrar una agencia de viajes con datos válidos (Pseudo-aleatorio)
75. EP075 - Debería permitir configurar comisión de agencia (Aleatorio)
76. EP076 - Debería permitir configurar comisión de agencia (A-priori)
77. EP077 - Debería permitir configurar comisión de agencia (Pseudo-aleatorio)
78. EP078 - Debería permitir registrar un tour operador (A-priori)
79. EP079 - Debería permitir registrar un tour operador (Pseudo-aleatorio)
80. EP080 - Debería permitir registrar un tour operador (Aleatorio)

### Módulo: Integración PMS

81. EP081 - Debería sincronizar disponibilidad con sistema PMS externo (Aleatorio)
82. EP082 - Debería sincronizar disponibilidad con sistema PMS externo (A-priori)
83. EP083 - Debería sincronizar disponibilidad con sistema PMS externo (Pseudo-aleatorio)
84. EP084 - Debería registrar webhook de actualización de PMS (Aleatorio)
85. EP085 - Debería registrar webhook de actualización de PMS (A-priori)
86. EP086 - Debería registrar webhook de actualización de PMS (Pseudo-aleatorio)
87. EP087 - Debería mostrar error cuando falla sincronización PMS (A-priori)
88. EP088 - Debería mostrar error cuando falla sincronización PMS (Pseudo-aleatorio)
89. EP089 - Debería mostrar error cuando falla sincronización PMS (Aleatorio)

### Módulo: Reportes y Analytics

90. EP090 - Debería generar reporte de ingresos por período (Aleatorio)
91. EP091 - Debería generar reporte de ingresos por período (A-priori)
92. EP092 - Debería generar reporte de ingresos por período (Pseudo-aleatorio)
93. EP093 - Debería generar reporte de ocupación por hotel (Aleatorio)
94. EP094 - Debería generar reporte de ocupación por hotel (A-priori)
95. EP095 - Debería generar reporte de ocupación por hotel (Pseudo-aleatorio)
96. EP096 - Debería permitir actualizar tasas de cambio de moneda (A-priori)
97. EP097 - Debería permitir actualizar tasas de cambio de moneda (Pseudo-aleatorio)
98. EP098 - Debería permitir actualizar tasas de cambio de moneda (Aleatorio)

---

## Análisis de los pros/contras de las herramientas usadas

**Playwright** es útil para pruebas E2E gracias a su soporte multi-navegador (Chromium, Firefox, WebKit) y capacidad de pruebas paralelas, aunque tiene una curva de aprendizaje inicial. **Kraken** destaca por su soporte multiplataforma y facilidad para manejar escenarios BDD con archivos CSV, aunque tiene menos comunidad frente a otras alternativas.

Para **validaciones visuales**, Pixelmatch es rápido y ligero, ideal para cambios puntuales en UI, pero sensible a pequeños cambios. **ResembleJS** ofrece más flexibilidad y tolerancia a diferencias menores, siendo mejor para interfaces dinámicas como la búsqueda de hoteles, aunque requiere más configuración.

En la **generación de datos**, **Faker.js** es rápido para crear datos dinámicos de usuarios, reservas y pagos, mientras que **Mockaroo** permite generar datasets estructurados de hoteles y habitaciones en varios formatos, ideal para escenarios a-priori. Sin embargo, Mockaroo depende de una API externa.

En resumen: Playwright para pruebas E2E web, ResembleJS para validaciones visuales complejas, Faker para datos simples y dinámicos, Mockaroo para estructuras específicas de hoteles/reservas, y Kraken para pruebas BDD o multiplataforma mobile. Cada herramienta aporta según el contexto y objetivo.

---

## Limitaciones, costos adicionales, ventajas y desventajas

### Limitaciones

- **Cobertura parcial:** Algunas funcionalidades menos críticas pueden quedar fuera del alcance del plan de pruebas debido a la prioridad otorgada a las funcionalidades core (reservas, pagos, búsqueda).
- **Complejidad de versiones:** Probar dos versiones (2.0 RC y 1.0 base) incrementa el esfuerzo necesario para garantizar estabilidad en ambas.
- **Dependencia de herramientas:** La estrategia depende de herramientas externas como ResembleJS, Backstop y Mockaroo, lo que aumenta el riesgo en caso de fallos o incompatibilidades.
- **Tiempo limitado:** El período de 8 semanas y la asignación de 64 horas por ingeniero pueden ser insuficientes para cubrir completamente los escenarios identificados.
- **Capacitación del equipo:** Si algún ingeniero no está familiarizado con las herramientas, se perderá tiempo valioso en capacitación.
- **Política BYOD:** Depender de equipos personales podría generar problemas de compatibilidad, desempeño o seguridad.
- **Ausencia de pruebas no funcionales:** La estrategia no incluye pruebas exhaustivas de rendimiento, seguridad o escalabilidad, que son críticas para reducir el tiempo de búsqueda de 3-5s a <1s.

### Costos Adicionales al Presupuesto

- **Infraestructura en la nube:** Si los entornos locales no son suficientes, se requerirán instancias EC2 u otros servicios AWS que podrían generar gastos no previstos.
- **Licencias de herramientas:** Aunque se utilizan herramientas gratuitas, funcionalidades avanzadas de ResembleJS, Backstop o Playwright pueden requerir suscripciones.
- **Solución de problemas críticos:** La detección de defectos importantes en el flujo de pagos podría demandar tiempo y recursos adicionales para solucionarlos.
- **Datos adicionales:** La necesidad de más datos pseudo-aleatorios de hoteles y reservas mediante Mockaroo podría requerir licencias o cuotas de uso adicionales.
- **Soporte técnico:** Problemas técnicos con integración PMS pueden implicar la contratación de soporte especializado.
- **Capacitación y tiempo de aprendizaje:** Si el equipo necesita formación adicional en herramientas como Playwright o Faker, se generarán costos indirectos por pérdida de tiempo productivo.

### Ventajas

- **Automatización robusta:** El 91% de las pruebas automatizadas reduce el tiempo de ejecución y aumenta la repetibilidad y fiabilidad de los resultados.
- **Enfoque en calidad visual:** La validación de regresión visual asegura consistencia en la experiencia del usuario entre versiones, crítico para el flujo de reserva.
- **Cobertura integral de casos funcionales:** La estrategia cubre al menos el 95% de los casos identificados, reduciendo el riesgo de errores funcionales críticos en búsqueda, reservas y pagos.
- **Equipo experimentado:** Los ingenieros QA senior tienen experiencia suficiente para gestionar escenarios complejos de integración PMS y multi-país.
- **Optimización de recursos:** La política BYOD elimina la necesidad de inversiones en hardware adicional.
- **Documentación completa:** El registro detallado de pruebas exploratorias y defectos detectados facilita la trazabilidad y priorización de problemas.
- **Adaptabilidad:** Las pruebas con datos aleatorios y pseudo-aleatorios aseguran que el sistema maneje entradas diversas y extremas de usuarios y reservas.

### Desventajas

- **Sobrecarga del equipo:** La alta carga de trabajo en un periodo relativamente corto puede comprometer la calidad del análisis y resolución de problemas.
- **Dependencia tecnológica:** El éxito del plan depende en gran medida del correcto funcionamiento de las herramientas seleccionadas.
- **Falta de enfoque en pruebas no funcionales:** No se aborda completamente el rendimiento, seguridad y escalabilidad, lo que puede generar problemas en producción con los 450,000 usuarios activos.
- **Riesgo de retrasos:** La detección de defectos críticos en pagos o reservas puede retrasar las pruebas subsiguientes y afectar el cronograma.
- **Costo de defectos no detectados:** Problemas menores o secundarios que no sean detectados podrían aumentar los costos de mantenimiento post-producción.
- **Complejidad multi-país:** Validar 6 monedas y proveedores de pago por país aumenta significativamente la matriz de pruebas.
