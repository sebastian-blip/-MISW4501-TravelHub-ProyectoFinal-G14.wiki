## Configuración del ambiente de trabajo DevOps


-----

<html><head></head><body><h1>Guía de Desarrollo — Monorepo Microservicios + GitOps</h1>
<p>Esta plataforma usa:</p>
<ul>
<li><strong>Monorepo</strong> con microservicios en <code>services/&lt;service-name&gt;/</code></li>
<li><strong>Manifiestos Kubernetes</strong> por servicio en <code>k8s/&lt;service-name&gt;/</code> (Kustomize)</li>
<li><strong>CI/CD</strong> con GitHub Actions</li>
<li><strong>Despliegue continuo (GitOps)</strong> con Argo CD <em>(el cluster se sincroniza automáticamente con lo que está en Git)</em></li>
</ul>
<hr>
<h2>1. Estructura del Repositorio</h2>
<h3>1.1 Microservicios (build)</h3>
<p>Cada microservicio vive en:</p>
<pre><code>services/&lt;service-name&gt;/
├── Dockerfile          ← obligatorio
├── &lt;código fuente y dependencias&gt;
└── README.md           ← recomendado (cómo correrlo local)
</code></pre>
<blockquote>
<p><strong>Regla:</strong> un directorio por microservicio directamente bajo <code>services/</code>.</p>
</blockquote>
<p><strong>Ejemplos:</strong></p>
<pre><code>services/auth/
services/payments/
</code></pre>
<h3>1.2 Kubernetes (deploy / GitOps)</h3>
<p>Cada microservicio que se despliega tiene un directorio:</p>
<pre><code>k8s/&lt;service-name&gt;/
├── kustomization.yaml  ← obligatorio para GitOps
├── deployment.yaml     ← recomendado
├── service.yaml        ← recomendado
└── ingress.yaml        ← si expone HTTP
</code></pre>
<p><strong>Ejemplos:</strong></p>
<pre><code>k8s/auth/
k8s/payments/
</code></pre>
<hr>
<h2>2. Flujo de Trabajo Recomendado — Trunk-Based Development</h2>
<p>Usamos <strong>Trunk-Based Development</strong>:</p>
<ul>
<li><code>main</code> debe estar <strong>siempre en estado desplegable</strong>.</li>
<li>Todo cambio entra por <strong>Pull Request</strong> y ramas cortas.</li>
</ul>
<h3>2.1 Pasos típicos</h3>
<ol>
<li>
<p><strong>Crear una rama desde <code>main</code>:</strong></p>
<pre><code>feat/&lt;service&gt;-&lt;descripcion&gt;
fix/&lt;service&gt;-&lt;descripcion&gt;
</code></pre>
</li>
<li>
<p><strong>Realizar cambios:</strong></p>
<ul>
<li>Código en <code>services/&lt;service&gt;/...</code></li>
<li>Manifiestos en <code>k8s/&lt;service&gt;/...</code> si aplica</li>
</ul>
</li>
<li>
<p><strong>Abrir PR hacia <code>main</code>.</strong></p>
</li>
<li>
<p><strong>CI corre</strong> (build / test / lint según esté configurado).</p>
</li>
<li>
<p><strong>Merge a <code>main</code>.</strong></p>
</li>
</ol>
<hr>
<h2>3. Qué Pasa al Hacer Merge a Main (CI/CD + GitOps)</h2>
<p>En <code>main</code>:</p>
<ol>
<li>GitHub Actions detecta servicios bajo <code>services/*</code>.</li>
<li>Por cada servicio afectado, <strong>construye imagen Docker</strong>.</li>
<li>En modo real (cuando AWS esté habilitado): publica la imagen en el registry (ECR).</li>
<li>Actualiza <code>k8s/&lt;service&gt;/kustomization.yaml</code> para <strong>bump</strong> del tag de imagen <em>(tag = SHA del commit)</em>.</li>
<li>Ese cambio se <strong>commitea</strong> al repo.</li>
<li><strong>Argo CD</strong> detecta el cambio en Git y aplica el despliegue al cluster.</li>
</ol>
<blockquote>
<p><strong>Resultado:</strong> cambios mergeados a <code>main</code> se despliegan automáticamente <em>(despliegue continuo)</em>.</p>
</blockquote>
<hr>
<h2>4. Cómo Agregar un Microservicio Nuevo — Plug &amp; Play</h2>
<p>Para agregar un nuevo servicio <code>hello</code>:</p>
<h3>4.1 Crear el servicio</h3>
<pre><code class="language-bash"># 1. Crear carpeta
services/hello/

# 2. Agregar Dockerfile
services/hello/Dockerfile

# 3. Agregar el código del servicio
</code></pre>
<h3>4.2 Agregar Kubernetes</h3>
<pre><code>k8s/hello/
├── kustomization.yaml
├── deployment.yaml
├── service.yaml
└── ingress.yaml        ← si es HTTP
</code></pre>
<blockquote>
<p><strong>Nota:</strong> si <code>k8s/hello/</code> no existe, la CI puede construir imagen, pero <strong>no podrá bump-ear manifests</strong> para desplegarlo.</p>
</blockquote>
<hr>
<h2>5. Qué es <code>kustomization.yaml</code> y Por Qué se Usa</h2>
<p><code>kustomization.yaml</code> es el archivo de configuración de <strong>Kustomize</strong>, una herramienta nativa del ecosistema Kubernetes.</p>
<p>En este repo se usa principalmente para:</p>
<ul>
<li>Gestionar despliegues por carpeta (<code>k8s/&lt;service&gt;</code>)</li>
<li>Permitir que la CI actualice el tag de la imagen <strong>sin editar a mano múltiples YAMLs</strong></li>
<li>Integrarse bien con Argo CD (GitOps)</li>
</ul>
<p>La CI ejecuta (conceptualmente):</p>
<pre><code class="language-bash">kustomize edit set image &lt;repo&gt;=&lt;repo&gt;:&lt;sha&gt;
</code></pre>
<p>Eso actualiza el tag que el cluster debe correr.</p>
<hr>
<h2>6. Estándares Recomendados por Servicio</h2>
<h3>6.1 Health checks</h3>
<p>Exponer los siguientes endpoints:</p>

Endpoint | Tipo
-- | --
GET /healthz | Liveness
GET /readyz | Readiness


<h3>6.2 Puerto y Variables</h3>
<p>Documentar el <strong>puerto</strong> (ej: <code>8080</code>) y <strong>variables de entorno</strong> en <code>services/&lt;service&gt;/README.md</code>.</p>
<h3>6.3 Logs</h3>
<ul>
<li>Log a <strong>stdout/stderr</strong> (12-factor).</li>
<li><strong>Sin escribir a disco.</strong></li>
</ul>
<hr>
<h2>7. Convenciones de PRs y Commits</h2>
<p>PRs pequeños y enfocados. Mensajes de commit con el formato:</p>
<pre><code>feat(auth): add login endpoint
fix(payments): handle timeout
chore(k8s): bump image for hello
</code></pre>
<hr>
<h2>8. Desarrollo Local — Plantilla</h2>
<p>Cada servicio debe documentar cómo correrlo localmente. Ejemplo:</p>
<pre><code class="language-bash"># Desde la raíz del repo
docker build -t local/hello:dev services/hello
docker run --rm -p 8080:8080 local/hello:dev
</code></pre></body></html>
-----------