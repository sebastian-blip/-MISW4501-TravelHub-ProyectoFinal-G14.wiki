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
- i18n: next-intl (Next) y/o i18next) 

### Framework para el componente móvil
- kotlin multiplaforma, test:

### Ambiente cloud para backend y herramientas de test (AWS: EC2, Kubernetes, RDS)
- Infra: contenedores desplegados en Kubernetes (EKS) o EC2 (si no usas EKS); DB: RDS (Postgres/MySQL)  
- Registro/CI-CD: ECR + GitHub Actions (pipelines: lint → tests → build image → push → deploy)  
- Deploy: Helm / kubectl / ArgoCD (GitOps)  
- Testing en CI: ejecutar pytest+httpx




