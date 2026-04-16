# Estrategia de Versionamiento para Microservicios en Monorepo

## Resumen

Este repositorio contiene varios microservicios y recursos compartidos, estructurados en un monorepo. El versionamiento es **independiente por microservicio** y por recursos generales (por ejemplo, manifiestos compartidos de plataforma). Esta estrategia facilita el despliegue desacoplado mediante [ArgoCD](https://argo-cd.readthedocs.io/).

---

## Convenciones de versionado

- **Cada microservicio** tiene su propio ciclo de versiones y utiliza [SemVer](https://semver.org/lang/es/):  
  `<nombre-servicio>-v<major>.<minor>.<patch>`
  - _Ejemplo:_ `service-core-v1.2.0`, `service-external-v0.3.5`

- **Recursos generales** (ej.: RBAC, Namespace, ConfigMaps globales  
  ubicados en carpetas como `platform` o `shared`):  
  `<nombre-plataforma>-v<major>.<minor>.<patch>`
  - _Ejemplo:_ `platform-v1.0.0`

---

## ¿Cómo se crean los tags?

- Cada vez que se realiza un cambio relevante en un microservicio o en los recursos generales,  
  se debe crear un nuevo tag siguiendo las convenciones arriba mencionadas.
- Los cambios y versiones deben reflejarse en el changelog correspondiente de cada componente.

---

## Despliegue con ArgoCD

- Cada microservicio y los recursos generales tienen su propia [Application de ArgoCD](https://argo-cd.readthedocs.io/en/stable/getting_started/) apuntando a:
  - **repoURL:** este repositorio
  - **targetRevision:** al tag correspondiente
  - **path:** la carpeta específica (ej: `k8s/overlays/dev/service-core`)
- Ejemplo de configuración ArgoCD:
    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: service-core
    spec:
      source:
        repoURL: 'https://github.com/<owner>/<repo>.git'
        targetRevision: service-core-v1.2.0
        path: k8s/overlays/dev/service-core
    ```

---

## Ventajas del enfoque

- Permite **despliegues desacoplados** y controlados por componente.
- Garantiza trazabilidad para saber exactamente qué versión de cada microservicio y recursos generales está en cada entorno.
- Facilita rollback y auditoría de cambios.
- Simplifica automatización y gestión en CI/CD.

---

## Tips adicionales

- Los recursos generales NO deben ser replicados en cada carpeta de microservicio.
- Si hay cambios que afectan a todos los microservicios (ejemplo: migración mayor),  
  puede usarse un tag global (opcional) y un archivo de bundle release donde se documente qué incluye ese release.
- Mantener un `CHANGELOG.md` por cada microservicio y por la plataforma general ayuda a la transparencia.

---

## Ejemplo de estructura de tags

| Componente         | Tag                |
|--------------------|--------------------|
| Recursos generales | platform-v1.1.0    |
| service-core       | service-core-v2.0.1|
| service-external   | service-external-v1.5.3|
| service-soport     | service-soport-v0.8.6|

---

## Contacto

Para dudas sobre versionado, contacta al equipo DevOps o revisa la documentación interna del equipo.