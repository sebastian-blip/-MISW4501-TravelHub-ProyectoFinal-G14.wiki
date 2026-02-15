# Capa WEB (Arquitectura) - TravelHub

Esta sección describe la arquitectura de la Capa Web del MVP TravelHub, detallando:

* Decisiones arquitectónicas adoptadas
* Patrones de diseño implementados
* Tácticas arquitectónicas aplicadas


## Vista General de la Arquitectura

<img width="812" height="752" alt="Diagrama_capa_presentación drawio" src="https://github.com/user-attachments/assets/c11e3bd4-fa36-46e8-ba1e-fe1e45264f94">

[Diagrama completo](https://drive.google.com/file/d/1uMRrBT37juliRvrI6w1yiFUHGcYRSTGX/view?usp=sharing)

La Capa Web está desplegada en una plataforma Edge (Vercel/Cloudfront) y construida con:

* Next.js
* React
* TypeScript

Se adopta una arquitectura por capas con separación clara de responsabilidades:

**Capas definidas**

* Routing Module
* Presentation Module
* Application Module
* State Management Module
* API Client Layer


## Patrones de diseño aplicados

|Patrón de Diseño | Aplicación en el Sistema | ASRs asociados
|-- | -- | --|
MVVM (Model-View-ViewModel) | Implementado dentro del contenedor Web Application (Next.js + React + TypeScript) mediante la separación de responsabilidades entre los siguientes componentes: Presentation Module, que implementa la View mediante Pages, Layouts y Components; Application Module, que implementa el ViewModel mediante Custom Hooks, Controllers y lógica de casos de uso; y el uso de Models y DTOs tipados en TypeScript, que representan el Model. El API Client Layer provee los datos consumidos por el ViewModel. |  Mantenibilidad, testabilidad
Component-Based Architecture | Aplicado en el Módulo de presentación mediante la construcción de la interfaz usando componentes reutilizables de React (Pages, Layouts, Components y Forms). Cada componente encapsula su propia responsabilidad, facilitando la reutilización y evolución del sistema. | Escalabilidad, mantenibilidad
API Client Pattern | Implementado en el API Client Layer mediante un wrapper centralizado de Axios que gestiona la comunicación con el API Gateway. Este componente centraliza las solicitudes HTTP, manejo de errores, interceptores de tokens y reintentos automáticos. |  Seguridad
Backend for Frontend (BFF) Pattern | La Web Application no se comunica directamente con los microservicios, sino a través del API Gateway, el cual actúa como punto único de entrada. Esto desacopla el frontend del backend y permite adaptar las respuestas a las necesidades específicas del cliente web. | Escalabilidad, seguridad 
Client Cache Pattern | Implementado mediante React Query en el State Management Module, permitiendo almacenar en caché los datos obtenidos desde el backend, reducir solicitudes redundantes y mejorar el rendimiento de la aplicación. | Perfoormance, escalabilidad
Interceptor Pattern | Aplicado en el API Client mediante interceptores de Axios que agregan automáticamente el token de autenticación (JWT) y gestionan errores de forma centralizada antes de que las solicitudes lleguen al backend. | Seguridad
Route Guard Pattern | Implementado en el Routing Module mediante validaciones de autenticación y autorización antes de permitir el acceso a ciertas rutas protegidas de la aplicación. | Seguridad
Front Controller Pattern | Aplicado mediante la división de la aplicación en módulos independientes (Routing, Presentation, Application, State y API Client), donde cada módulo tiene responsabilidades específicas claramente definidas. |  Mantenibilidad, Escalabilidad. 

## Tácticas aplicadas en el diseño

|Táctica Arquitectónica | Aplicación en el Sistema | ASRs asociados|
|-- | -- | --|
Lazy Loading | Aplicado en la carga diferida de páginas y componentes mediante la carga dinámica de módulos, permitiendo reducir el tiempo de carga inicial y optimizar el uso de recursos del navegador. | Performance
Client-Side Caching | Implementado mediante React Query en el State Management Module, permitiendo almacenar en caché las respuestas del backend y reducir la cantidad de solicitudes repetidas. | Rendimiento, escalabilidad
Centralización de la Comunicación (API Gateway) | Toda comunicación con el backend se realiza a través de un único punto de entrada (API Gateway), evitando dependencias directas entre frontend y microservicios. | Modificabilidad, seguridad
Interceptación de Solicitudes | Implementado mediante interceptores en el API Client para agregar automáticamente tokens JWT, manejar errores globales y asegurar consistencia en las comunicaciones. | Seguridad, mantenibilidad
Manejo Centralizado de Errores | Implementado en el API Client Layer y Application Module para capturar, procesar y mostrar errores de forma uniforme en toda la aplicación. | Disponibilidad, mantenibilidad
Abstracción de API | La capa API Client desacopla la lógica de comunicación del resto de la aplicación, permitiendo modificar el backend sin afectar la capa de presentación. | Modificabilidad, mantenibilidad



