# Entregable Semana 3 - Proyecto TravelHub

## 1. Escenarios de calidad

Se define por cada Requisito de calidad al menos dos escenarios [Hoja de trabajo](Hoja-de-trabajo)

## 2. Documento historias de usuario (alto nivel funcional y detalladas arquitectura)

Componente WEB: [Historias de usuario Web](Historias-de-usuario-web)

Componente MOBILE: [Historias de usuario Mobile](Historias-de-usuario-mobile)

2.1. Velocidad del equipo
[Cálculo velocidad del equipo](https://docs.google.com/spreadsheets/d/1uWcuWVEGXjOsC_XFV3nvtGAxTVsmVTRj/edit?usp=sharing&ouid=110940871958111483412&rtpof=true&sd=true)

2.2. Historias de usuario priorizadas (MVP)
[Backlog priorizado](https://github.com/users/sebastian-blip/projects/13/views/1?visibleFields=%5B%22Title%22%2C253502360%2C%22Status%22%2C253502362%2C%22Assignees%22%2C%22Linked+pull+requests%22%2C253502361%2C%22Sub-issues+progress%22%2C253502363%2C253502364%2C253502365%5D)

2.3. Historias de usuario Arquitectura priorizadas (MVP)
[Backlog Arquitectura](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Backlog-de-Arquitectura)

2.4. EDT Actualizado
[EDT Semana 3](https://docs.google.com/document/d/1PDwwSuhd6lkw-RL5pbLOHuhtDl5aLUuf/edit?usp=sharing&ouid=103348732838377989059&rtpof=true&sd=true)

## 3. Estrategia de pruebas

[Documento estrategia](https://drive.google.com/file/d/1E-ZR-114dhUZ3fDIEiN5UkXw7eyJtVIn/view?usp=sharing)

## 4. Definición de frameworks y ambientes.

### Framework para pruebas
- Playwright
- Jmeter 

### Framework para el componente web 
- Backend: fastapi, test: pytest + pytest-asyncio + httpx (unit/integración)  
- Frontend: next.js test : Jest + @testing-library/react (unit)   
- i18n: next-intl (Next) 

### Framework para el componente móvil
- kotlin, test: kotlin.test (common) + kotlinx-coroutines-test; 
- i18n

### Ambiente cloud para backend y herramientas de test (AWS: Kubernetes, RDS)
- Infra: contenedores desplegados en Kubernetes (EKS); DB: RDS (Postgres)  
- Registro/CI-CD: ECR + GitHub Actions (pipelines: lint → tests → build image → push → deploy)  
- Deploy: kubectl  
- Testing en CI: ejecutar pytest+httpx

## 5. Tablero de actividades
[Tablero actualizado semana 3](https://github.com/users/sebastian-blip/projects/10) 




