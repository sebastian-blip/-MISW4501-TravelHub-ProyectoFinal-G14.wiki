> 📐 **Diagrama de arquitectura (Lucidchart):**  
> 👉 [Arquitectura Móvil](https://lucid.app/lucidchart/ad4ec75a-2844-4ede-88a2-d467d68b0df2/edit?viewport_loc=-2556%2C-776%2C4492%2C3132%2C0_0&invitationId=inv_77e98e62-4bab-475a-acdd-923c603d04ba)

![Diagrama en blanco (1)](https://github.com/user-attachments/assets/298c69bc-4d15-467b-ad07-538fe0e07011)


---

## Visión general

La arquitectura de la aplicación móvil **TravelHub** fue diseñada siguiendo principios de **arquitectura limpia**, **desacoplamiento** y **orientación a dominios**, apoyándose en **patrones de diseño ampliamente aceptados en Android/Kotlin**.  
El objetivo es garantizar **mantenibilidad, escalabilidad, testabilidad y soporte offline**, cumpliendo los requerimientos funcionales del sistema.

---

## Patrones de diseño principales utilizados

A continuación se describen los **patrones de diseño clave** aplicados en la arquitectura y cómo se reflejan en el diagrama.

---

## 1. Clean Architecture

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

## 2. MVVM (Model–View–ViewModel)

**Propósito:**  
Separar la lógica de presentación de la interfaz de usuario.

**Aplicación en el sistema:**
- **View (Fragments):** Observan el estado y renderizan la UI.
- **ViewModel:** Contiene la lógica de presentación y expone estados mediante `LiveData` o `StateFlow`.
- **Model:** Representado por entidades del dominio y resultados de los Use Cases.

**Beneficio:**  
Facilita el manejo del ciclo de vida y evita lógica compleja en la UI.

---

## 3. Dependency Injection (Inyección de dependencias)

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

## 4. Repository Pattern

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

## 5. Data Source Pattern (Local / Remote)

**Propósito:**  
Separar claramente el acceso a datos locales y remotos.

**Aplicación en el sistema:**
- **Remote Data Sources:** acceso a APIs backend (Retrofit).
- **Local Data Sources:** persistencia local (Room, DataStore).

**Beneficio:**  
Habilita una estrategia **offline-first** y simplifica la sincronización.

---

## 6. Use Case / Interactor Pattern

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

## 7. Observer / Reactive Pattern

**Propósito:**  
Permitir que la UI reaccione automáticamente a cambios de estado.

**Aplicación en el sistema:**
- Fragments observan `LiveData` / `StateFlow` expuestos por los ViewModels.
- Room y DataStore emiten flujos reactivos (`Flow`).

**Beneficio:**  
Elimina sincronización manual y mejora la consistencia del estado de la UI.

---

## 8. Offline-First Pattern

**Propósito:**  
Garantizar que la aplicación funcione incluso sin conexión a internet.

**Aplicación en el sistema:**
- Consultas iniciales desde Room (cache local).
- Operaciones pendientes almacenadas localmente.
- Sincronización automática al recuperar conectividad.

**Beneficio:**  
Mejora la experiencia del usuario y la resiliencia del sistema.

---

## 9. Background Worker Pattern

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

## 10. DTO / Mapper Pattern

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

## Conclusión

La arquitectura de TravelHub combina de manera coherente los siguientes patrones:

- Clean Architecture
- MVVM
- Dependency Injection
- Repository
- Data Source (Local/Remote)
- Use Case
- Observer / Reactive
- Offline-First
- Background Worker
- DTO / Mapper

Esta combinación permite construir una aplicación **robusta, escalable, mantenible y preparada para entornos móviles reales**, alineada con las mejores prácticas de Android moderno y con los requerimientos del proyecto académico.
