# Capa WEB (Arquitectura) - TravelHub

Esta sección describe la arquitectura de la Capa Web del MVP TravelHub, detallando:

* Decisiones arquitectónicas adoptadas
* Patrones de diseño implementados
* Tácticas arquitectónicas aplicadas


## Vista General de la Arquitectura

<img width="892" height="1082" alt="Diagrama_capa_presentación_semana_5 drawio (1)" src="https://github.com/user-attachments/assets/43620ded-c1c4-42b3-8704-1fa1649bf65f" />

[Diagrama completo](https://drive.google.com/file/d/1ATKjYpFq_U_9EMsCoPXJZ-N6D0fMRShk/view?usp=sharing)

## 1. Decisiones de arquitectura

Se revisaron a detalle los ASRs priorizados para el MVP y basado en esta información fueron replanteados algunos aspectos de la arquitectura inicialmente definida. A continuación de detallas los aspectos y decisiones finales relacionados a la arquitectura de la capa WEB. 

1.1 Separación modular por responsabilidades

Se definió una arquitectura modular dentro del contenedor Web Application, separando responsabilidades en los siguientes módulos:

* Routing & Navigation Module
* Session & Security Management Module
* Application Module
* State Management Module
* API Client Layer

Además de dos servicios transversales: Manejo de Errores e Internacionalización

Esta separación reduce el acoplamiento, aumenta la cohesión y permite evolución independiente de cada módulo.

1.2 Separación explícita de la capa API Client

El API Client Layer se definió como una capa independiente encargada de la comunicación con backend, la inyección de credenciales, manejo de errores HTTP y estrategias de resiliencia. Esto permite aislar la lógica de infraestructura de la lógica de negocio y facilita cambios futuros en el backend sin afectar el resto de la aplicación.

1.3 Implementación de servicios transversales

Se definieron como servicios compartidos: Manejo de Errores e Internacionalización

Estos no pertenecen a un módulo específico, sino que son consumidos como dependencias, lo que evita duplicación de lógica y centraliza responsabilidades transversales, favoreciendo la disponibilidad y la escalabilidad. 

1.4 Gestión del idioma como parte del estado global

Dado que la intenacionalización es parte de la visión arquitectónica del nuevo sistema, se considera modelar el idioma activo como parte del State Management Module, el cual provee el locale al servicio de Internacionalización, garantizando consistencia, permitiendo cambios dinámicos y facilitando persistencia de configuración del usuario.

1.5 Centralización de la seguridad

La autenticación y autorización se concentran en el Session & Security Management Module, desacoplado de la UI y de la lógica de negocio, lo que permite control centralizado de credenciales, validación de sesión y renovación de tokens, dando mayor fuerza e impacto al ASR de Seguridad. 

## Patrones de diseño aplicados

|Patrón de Diseño | Aplicación en el Sistema | ASRs asociados
|-- | -- | --|
Front Controller Pattern | Aplicado mediante la división de la aplicación en módulos independientes (Routing, Presentation, Application, Session, State y API Client), donde cada módulo tiene responsabilidades específicas claramente definidas. |  Mantenibilidad, Escalabilidad.
Interceptor Pattern | Aplicado en el API Client mediante interceptores de Axios que agregan automáticamente el token de autenticación (JWT) y gestionan errores de forma centralizada antes de que las solicitudes lleguen al backend. | Seguridad
MVVM (Model-View-ViewModel) | Implementado dentro del contenedor Web Application (Next.js + React + TypeScript) mediante la separación de responsabilidades entre los siguientes componentes: Presentation Module, que implementa la View mediante Pages, Layouts y Components; Application Module, que implementa el ViewModel mediante Custom Hooks, Controllers y lógica de casos de uso; y el uso de Models y DTOs tipados en TypeScript, que representan el Model. El API Client Layer provee los datos consumidos por el ViewModel. |  Mantenibilidad, testabilidad
Client Cache Pattern | Implementado mediante React Query en el State Management Module, permitiendo almacenar en caché los datos obtenidos desde el backend, reducir solicitudes redundantes y mejorar el rendimiento de la aplicación. | Disponibilidad.
API Client Pattern | Implementado en el API Client Layer mediante un wrapper centralizado que gestiona la comunicación con el API Gateway. Este componente centraliza las solicitudes HTTP, manejo de errores, interceptores de tokens y reintentos automáticos. |  Seguridad
Backend for Frontend (BFF) Pattern | La Web Application no se comunica directamente con los microservicios, sino a través del API Gateway, el cual actúa como punto único de entrada. Esto desacopla el frontend del backend y permite adaptar las respuestas a las necesidades específicas del cliente web. | Escalabilidad, seguridad 
Route Guard Pattern | Implementado en el Routing Module mediante validaciones de autenticación y autorización antes de permitir el acceso a ciertas rutas protegidas de la aplicación. | Seguridad

## Tácticas aplicadas en el diseño

| Táctica Arquitectónica | Aplicación en el Sistema | ASRs asociados |
|------------------------|--------------------------|----------------|
Centralización de Autenticación | Implementada en el Session & Security Management Module, concentrando la validación de credenciales, control de sesión y autorización en un único punto, evitando lógica distribuida en la aplicación. | Seguridad |
Inyección de Credenciales mediante Interceptores | Aplicada en el API Client Layer para adjuntar automáticamente tokens de autenticación en cada solicitud HTTP y manejar respuestas 401/403 de forma uniforme. | Seguridad, Disponibilidad |
Control de Acceso Basado en Roles (RBAC) | Implementado en el Session & Security Management y validado desde el Application Module para restringir funcionalidades según el rol del usuario (Usuario Final o Usuario Hotel). | Seguridad |
Manejo Centralizado de Errores | Implementado como servicio transversal, permitiendo capturar, normalizar y gestionar errores provenientes del API Client y de la lógica de aplicación, evitando fallos no controlados en la interfaz. | Disponibilidad |
Cliente Resiliente | Aplicado en el API Client Layer mediante manejo de timeouts, reintentos controlados y degradación funcional ante fallos del backend. | Disponibilidad |
Cache Local de Datos | Implementado en el State Management Module utilizando un patrón de caché cliente para reducir llamadas innecesarias al backend y permitir continuidad parcial ante fallos temporales. | Disponibilidad, Escalabilidad |
Separación de Responsabilidades (Modularización) | Aplicada mediante la división en módulos independientes (Routing, Session, Application, State y API Client), permitiendo evolución y mantenimiento independiente de cada componente. | Escalabilidad |
Gestión Centralizada del Idioma | Implementada mediante la integración entre State Management e Internacionalización, permitiendo cambio dinámico del idioma y consistencia en toda la aplicación. | Escalabilidad, Disponibilidad |


