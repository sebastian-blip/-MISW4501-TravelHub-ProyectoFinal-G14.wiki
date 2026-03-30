# Guía de Desarrollo — Monorepo Microservicios + GitOps

Esta plataforma usa:
- **Monorepo** con microservicios en `services/<service-name>/`
- **Manifiestos Kubernetes** por servicio en `k8s/<service-name>/` (Kustomize)
- **CI/CD** con GitHub Actions
- **Despliegue continuo (GitOps)** con Argo CD *(el cluster se sincroniza automáticamente con lo que está en Git)*

---

## 1. Estructura del Repositorio

### 1.1 Microservicios (build)

Cada microservicio vive en:

```
services/<service-name>/
├── Dockerfile          ← obligatorio
├── <código fuente y dependencias>
└── README.md           ← recomendado (cómo correrlo local)
```

> **Regla:** un directorio por microservicio directamente bajo `services/`.

**Ejemplos:**
```
services/auth/
services/payments/
```

### 1.2 Kubernetes (deploy / GitOps)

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

## 2. Flujo de Trabajo Recomendado — Trunk-Based Development

Usamos **Trunk-Based Development**:
- `main` debe estar **siempre en estado desplegable**.
- Todo cambio entra por **Pull Request** y ramas cortas.

### 2.1 Pasos típicos

1. **Crear una rama desde `main`:**
   ```
   feat/<service>-<descripcion>
   fix/<service>-<descripcion>
   ```

2. **Realizar cambios:**
   - Código en `services/<service>/...`
   - Manifiestos en `k8s/<service>/...` si aplica

3. **Abrir PR hacia `main`.**

4. **CI corre** (build / test / lint según esté configurado).

5. **Merge a `main`.**

---

## 3. Qué Pasa al Hacer Merge a Main (CI/CD + GitOps)

En `main`:

1. GitHub Actions detecta servicios bajo `services/*`.
2. Por cada servicio afectado, **construye imagen Docker**.
3. En modo real (cuando AWS esté habilitado): publica la imagen en el registry (ECR).
4. Actualiza `k8s/<service>/kustomization.yaml` para **bump** del tag de imagen *(tag = SHA del commit)*.
5. Ese cambio se **commitea** al repo.
6. **Argo CD** detecta el cambio en Git y aplica el despliegue al cluster.

> **Resultado:** cambios mergeados a `main` se despliegan automáticamente *(despliegue continuo)*.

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

## 6. Estándares Recomendados por Servicio

### 6.1 Health checks

Exponer los siguientes endpoints:

| Endpoint | Tipo |
|----------|------|
| `GET /healthz` | Liveness |
| `GET /readyz` | Readiness |

### 6.2 Puerto y Variables

Documentar el **puerto** (ej: `8080`) y **variables de entorno** en `services/<service>/README.md`.

### 6.3 Logs

- Log a **stdout/stderr** (12-factor).
- **Sin escribir a disco.**

---

## 7. Convenciones de PRs y Commits

PRs pequeños y enfocados. Mensajes de commit con el formato:

```
feat(auth): add login endpoint
fix(payments): handle timeout
chore(k8s): bump image for hello
```

---

## 8. Desarrollo Local — Plantilla

Cada servicio debe documentar cómo correrlo localmente. Ejemplo:

```bash
# Desde la raíz del repo
docker build -t local/hello:dev services/hello
docker run --rm -p 8080:8080 local/hello:dev
```

## 9 Evidencias de avance semanal 


<img width="1164" height="714" alt="Screenshot 2026-03-29 at 9 29 23 PM" src="https://github.com/user-attachments/assets/9a48629d-0df3-41d3-9836-dae59c091635" />

<img width="1165" height="589" alt="Screenshot 2026-03-29 at 9 30 22 PM" src="https://github.com/user-attachments/assets/0ef501c7-45ba-4deb-ab30-f37b0437a298" />






