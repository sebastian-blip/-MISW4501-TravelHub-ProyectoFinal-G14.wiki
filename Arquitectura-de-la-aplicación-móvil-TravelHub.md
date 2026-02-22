> 📐 **Diagrama de arquitectura (Lucidchart):**  
> 👉 [Arquitectura Móvil](https://lucid.app/lucidchart/ad4ec75a-2844-4ede-88a2-d467d68b0df2/edit?viewport_loc=-2556%2C-776%2C4492%2C3132%2C0_0&invitationId=inv_77e98e62-4bab-475a-acdd-923c603d04ba)

![Diagrama en blanco (1)](https://github.com/user-attachments/assets/298c69bc-4d15-467b-ad07-538fe0e07011)

---

## Visión general

La arquitectura de la aplicación móvil **TravelHub** fue diseñada siguiendo principios de **arquitectura limpia**, **desacoplamiento** y **orientación a dominios**, apoyándose en **patrones de diseño ampliamente aceptados en Android/Kotlin**.  

El objetivo es garantizar **mantenibilidad, escalabilidad, testabilidad, resiliencia y soporte offline**, cumpliendo los requerimientos funcionales y no funcionales del sistema.

---

## Patrones de diseño principales utilizados

A continuación se describen los **patrones de diseño clave** aplicados en la arquitectura y cómo se reflejan en el diagrama.

---

### 1. Clean Architecture

**Propósito:**  
Separar el sistema en capas concéntricas, donde las reglas de negocio no dependen de frameworks ni de detalles de infraestructura.

**Aplicación en el sistema:**
- **Capa de presentación:** Fragments y ViewModels
- **Capa de dominio:** Use Cases y Entidades
- **Capa de datos:** Repositories y Data Sources
- **Capa de infraestructura:** Retrofit, Room, DataStore, WorkManager

**Beneficio:**  
Permite modificar tecnologías (por ejemplo, cambiar Retrofit o Room) sin afectar la lógica de negocio.

---

### 2. MVVM (Model–View–ViewModel)

**Propósito:**  
Separar la lógica de presentación de la interfaz de usuario.

**Aplicación en el sistema:**
- **View (Fragments):** Observan el estado y renderizan la UI.
- **ViewModel:** Contiene la lógica de presentación y expone estados mediante `LiveData` o `StateFlow`.
- **Model:** Representado por entidades del dominio y resultados de los Use Cases.

**Beneficio:**  
Facilita el manejo del ciclo de vida y evita lógica compleja en la UI.

---

### 3. Dependency Injection (Inyección de dependencias)

**Patrón:** Dependency Injection  
**Framework:** Dagger Hilt

**Aplicación en el sistema:**
- Provisión centralizada de dependencias como:
  - Retrofit API
  - RoomDB
  - DataStore
  - WorkManager
  - Repositories y DataSources

**Beneficio:**  
Reduce el acoplamiento, mejora la testabilidad y centraliza la configuración de dependencias.

---

### 4. Repository Pattern

**Propósito:**  
Proveer una abstracción única para acceder a los datos, ocultando su origen.

**Aplicación en el sistema:**
- Interfaces como `StayRepository`, `BookingRepository`, `PaymentRepository`
- Implementaciones concretas que coordinan:
  - Data Sources locales
  - Data Sources remotos

**Beneficio:**  
Permite cambiar la estrategia de acceso a datos sin afectar los casos de uso.

---

### 5. Data Source Pattern (Local / Remote)

**Propósito:**  
Separar claramente el acceso a datos locales y remotos.

**Aplicación en el sistema:**
- **Remote Data Sources:** acceso a APIs backend (Retrofit).
- **Local Data Sources:** persistencia local (Room, DataStore).

**Beneficio:**  
Habilita una estrategia **offline-first** y simplifica la sincronización.

---

### 6. Use Case / Interactor Pattern

**Propósito:**  
Encapsular cada acción del negocio en una unidad independiente.

**Aplicación en el sistema:**
- Cada caso de uso ejecuta una única responsabilidad:
  - Buscar estancias
  - Crear reservas
  - Pagar
  - Cancelar
  - Check-in
  - Sincronizar catálogo

**Beneficio:**  
Facilita el testing, la reutilización y la trazabilidad de la lógica de negocio.

---

### 7. Observer / Reactive Pattern

**Propósito:**  
Permitir que la UI reaccione automáticamente a cambios de estado.

**Aplicación en el sistema:**
- Fragments observan `LiveData` / `StateFlow` expuestos por los ViewModels.
- Room y DataStore emiten flujos reactivos (`Flow`).

**Beneficio:**  
Elimina sincronización manual y mejora la consistencia del estado de la UI.

---

### 8. Offline-First Pattern

**Propósito:**  
Garantizar que la aplicación funcione incluso sin conexión a internet.

**Aplicación en el sistema:**
- Consultas iniciales desde Room (cache local).
- Operaciones pendientes almacenadas localmente.
- Sincronización automática al recuperar conectividad.

**Beneficio:**  
Mejora la experiencia del usuario y la resiliencia del sistema.

---

### 9. Background Worker Pattern

**Framework:** WorkManager

**Propósito:**  
Ejecutar tareas confiables en segundo plano.

**Aplicación en el sistema:**
- Sincronización del catálogo
- Reintento de operaciones fallidas
- Procesamiento diferido de pagos o cancelaciones

**Beneficio:**  
Garantiza ejecución incluso si la app se cierra o el dispositivo se reinicia.

---

### 10. DTO / Mapper Pattern

**Propósito:**  
Separar los modelos de red, base de datos y dominio.

**Aplicación en el sistema:**
- DTOs para comunicación remota
- Entities para persistencia local
- Entidades de dominio para la lógica de negocio
- Mappers para convertir entre modelos

**Beneficio:**  
Evita el acoplamiento entre capas y mantiene el dominio limpio.

---

## Relación entre los ASRs del proyecto y los patrones arquitectónicos seleccionados

### ASRs identificados en TravelHub

Los siguientes requerimientos fueron considerados **Architecturally Significant Requirements (ASRs)**:

1. Soporte Offline  
2. Mantenibilidad  
3. Escalabilidad  
4. Testabilidad  
5. Resiliencia  
6. Desempeño  
7. Desacoplamiento  
8. Evolución tecnológica futura  

---

### ASR: Soporte Offline

**Patrones relacionados:**
- Offline-First Pattern  
- Repository Pattern  
- Data Source Pattern  
- Background Worker Pattern  

**Razonamiento:**  
La separación entre fuentes de datos locales y remotas permite funcionamiento sin conectividad.  
El Repository coordina la estrategia de acceso y WorkManager asegura sincronización diferida.

---

### ASR: Mantenibilidad

**Patrones relacionados:**
- Clean Architecture  
- MVVM  
- Use Case Pattern  
- DTO / Mapper Pattern  

**Razonamiento:**  
La separación por capas reduce el impacto de cambios tecnológicos y encapsula reglas de negocio.

---

### ASR: Escalabilidad

**Patrones relacionados:**
- Clean Architecture  
- Use Case Pattern  
- Repository Pattern  
- Dependency Injection  

**Razonamiento:**  
Nuevas funcionalidades se agregan mediante nuevos Use Cases sin afectar el código existente.

---

### ASR: Testabilidad

**Patrones relacionados:**
- Dependency Injection  
- Clean Architecture  
- Repository Interfaces  
- Use Case Pattern  

**Razonamiento:**  
Las dependencias pueden ser reemplazadas por mocks, permitiendo pruebas unitarias aisladas.

---

### ASR: Resiliencia

**Patrones relacionados:**
- Offline-First Pattern  
- Background Worker Pattern  
- Observer Pattern  

**Razonamiento:**  
Las operaciones fallidas se reintentan automáticamente y la UI se mantiene consistente.

---

### ASR: Desempeño

**Patrones relacionados:**
- Data Source Pattern  
- Observer Pattern  
- Background Worker Pattern  

**Razonamiento:**  
El acceso a cache local reduce latencia y el procesamiento en segundo plano evita bloqueos.

---

### ASR: Desacoplamiento

**Patrones relacionados:**
- Clean Architecture  
- Repository Pattern  
- Dependency Injection  
- DTO / Mapper Pattern  

**Razonamiento:**  
El dominio no depende de frameworks ni de implementaciones concretas.

---

### ASR: Evolución Tecnológica

**Patrones relacionados:**
- Clean Architecture  
- Repository Interfaces  
- DTO / Mapper Pattern  

**Razonamiento:**  
Las dependencias apuntan hacia el dominio, permitiendo reemplazo tecnológico sin impacto funcional.

---

## Tabla resumen ASRs vs Patrones

| ASR | Patrones Arquitectónicos |
|-----|--------------------------|
| Soporte Offline | Offline-First, Repository, Data Source, WorkManager |
| Mantenibilidad | Clean Architecture, MVVM, Use Cases |
| Escalabilidad | Clean Architecture, Use Cases, DI |
| Testabilidad | DI, Interfaces, Clean Architecture |
| Resiliencia | Offline-First, WorkManager, Observer |
| Desempeño | Cache local, Observer, Background |
| Desacoplamiento | Clean Architecture, Repository, DI |
| Evolución tecnológica | Interfaces, DTO/Mapper |

---

## Conclusión

La selección de patrones arquitectónicos en TravelHub responde directamente a los **ASRs del proyecto**.  
Cada patrón fue elegido para garantizar mantenibilidad, escalabilidad, resiliencia y soporte offline, alineándose con las mejores prácticas de desarrollo móvil moderno.