# Entregable Semana 3 - Proyecto TravelHub

## 1. Escenarios de calidad

Se define por cada Requisito de calidad al menos dos escenarios [Hoja de trabajo](Hoja-de-trabajo)

## 2. Documento historias de usuario (alto nivel funcional y detalladas arquitectura)

Componente WEB: [Historias de usuario Web](Historias-de-usuario-web)

Componente MOBILE: [Historias de usuario Mobile](Historias-de-usuario-mobile)


## 4. Definición de frameworks y ambientes.



### Framework para el componente web 
- Backend: fastapi, test: pytest + pytest-asyncio + httpx (unit/integración)  
- Frontend: next.js test : Jest + @testing-library/react (unit)   
- i18n: next-intl (Next) 

### Framework para el componente móvil
- kotlin multiplaforma, test: kotlin.test (common) + kotlinx-coroutines-test; 
- i18n: recursos nativos (strings.xml / Localizable.strings) 

### Ambiente cloud para backend y herramientas de test (AWS: Kubernetes, RDS)
- Infra: contenedores desplegados en Kubernetes (EKS); DB: RDS (Postgres)  
- Registro/CI-CD: ECR + GitHub Actions (pipelines: lint → tests → build image → push → deploy)  
- Deploy: kubectl  
- Testing en CI: ejecutar pytest+httpx




