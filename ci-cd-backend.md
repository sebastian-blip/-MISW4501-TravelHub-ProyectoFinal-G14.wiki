 #Parametrización de integración continua / despliegue continuo

Esta plataforma usa:
- **Manifiestos Kubernetes** por servicio en `k8s//overlays/dev/<service-name>/` (Kustomize)
- **CI/CD** con GitHub Actions
- **Despliegue continuo (GitOps)** con Argo CD *(el cluster se sincroniza automáticamente con lo que está en Git)*

---

## 1. Estructura para ci cd

```

### 1.1 Kubernetes (deploy / GitOps)

Cada microservicio que se despliega tiene un directorio:

```
k8s/overlays/dev/<service-name>/
├── kustomization.yaml  ← obligatorio para GitOps
├── deployment.yaml     ← recomendado
├── service.yaml        ← recomendado
└── ingress.yaml        ← si expone HTTP
```

**Ejemplos:**
```
k8s/overlays/dev/auth/
k8s/overlays/dev/payments/
```

---


## 2. Qué Pasa al Hacer Merge a Main (CI/CD + GitOps)

En `main`:

1. GitHub Actions detecta servicios bajo `services/*`.
2. Por cada servicio afectado, **construye imagen Docker**.
3. En modo real (cuando AWS esté habilitado): publica la imagen en el registry (ECR).
4. Actualiza `k8s/<service>/kustomization.yaml` para **bump** del tag de imagen *(tag = SHA del commit)*.
5. Ese cambio se **commitea** al repo.
6. Se crea una version del microservicio afectado
6. **Argo CD** Se le indica la versiòn que debe desplegar y este automáticamente desplega todo lo necesario y actualiza la versiòn
.

---

## 4. Cómo Agregar un Microservicio Nuevo — Plug & Play

Para agregar un nuevo servicio `hello`:

### 4.1 Crear el servicio

```bash
# 1. Crear carpeta
services/hello/

# 2. Agregar Dockerfile
services/hello/Dockerfile

# 3. Agregar el código del servicio
```

### 4.2 Agregar Kubernetes

```
k8s/hello/
├── kustomization.yaml
├── deployment.yaml
├── service.yaml
└── ingress.yaml        ← si es HTTP
```

> **Nota:** si `k8s/hello/` no existe, la CI puede construir imagen, pero **no podrá bump-ear manifests** para desplegarlo.

---

## 5. Qué es `kustomization.yaml` y Por Qué se Usa

`kustomization.yaml` es el archivo de configuración de **Kustomize**, una herramienta nativa del ecosistema Kubernetes.

En este repo se usa principalmente para:
- Gestionar despliegues por carpeta (`k8s/<service>`)
- Permitir que la CI actualice el tag de la imagen **sin editar a mano múltiples YAMLs**
- Integrarse bien con Argo CD (GitOps)

La CI ejecuta (conceptualmente):
```bash
kustomize edit set image <repo>=<repo>:<sha>
```

Eso actualiza el tag que el cluster debe correr.

---

```