# Estrategia de CI para el Frontend de TravelHub

## Resumen

Este documento describe la estrategia de **Integración Continua (CI)** para las aplicaciones cliente de TravelHub. Cada app (`travelhub-web`, `travelhub-mobile`) tiene su propio pipeline, ejecutado en **GitHub Actions**, alineado con la estrategia de versionamiento y la política de ramas del repositorio.

- **Web**: GitHub Actions ejecuta validaciones (lint, test, build). El despliegue se delega a **AWS Amplify Hosting**, que toma el control una vez que el código llega a `main`/`develop`.
- **Mobile**: GitHub Actions ejecuta validaciones y **construye el APK**, publicándolo como artefacto en la ejecución del workflow o adjuntándolo a un **GitHub Release** al crear tags. No hay despliegue a tiendas (Play Store) en esta etapa.

---

## Principios comunes

- Un workflow por app, ubicado en `.github/workflows/`.
- Los pipelines se disparan por **push** y **pull request** sobre `main` y `develop`.
- Cada workflow usa `paths:` para ejecutarse solo cuando cambian archivos de su app (evita builds innecesarios).
- Los secretos (API keys, firmas, tokens) viven en **GitHub Actions Secrets**, nunca en el repo.
- Los runners son `ubuntu-latest` (excepto mobile si requiere cache específico de Gradle).
- Los jobs son **idempotentes**: cualquier desarrollador puede re-ejecutarlos sin efectos secundarios.
- **Umbral mínimo de cobertura de pruebas: 80%** en ambas apps. El pipeline debe **fallar** si la cobertura cae por debajo de ese valor. Esto aplica a `lines` (y también a `branches` cuando la herramienta lo permita) medido sobre el código de la app, excluyendo archivos de configuración, tests, y generados.

---

## CI para `travelhub-web`

### Objetivo

Validar que el código cumple con lint, tests y build antes de mergear. El despliegue lo hace Amplify, no el workflow.

### Disparadores

- `push` a `main` o `develop`.
- `pull_request` dirigido a `main` o `develop`.
- Filtro de rutas: `travelhub-web/**`, `.github/workflows/web-ci.yml`.

### Pasos del pipeline

1. **Checkout** del repositorio.
2. **Setup Node 20** (coincidiendo con `package.json.engines` y `amplify.yml`).
3. **Install** con `npm ci` usando cache de npm.
4. **Lint**: `npm run lint`.
5. **Tests + coverage**: `npm run test:coverage` (vitest + `@vitest/coverage-v8`). El umbral mínimo es **80%** y se hace cumplir desde `vite.config.js` (`test.coverage.thresholds`). Si la cobertura cae por debajo, el job falla.
6. **Build**: `npm run build` para verificar que el bundle compila.
7. **Upload reporte de cobertura** como artefacto del workflow (HTML + `lcov.info`).

### Configuración de umbral (vitest)

En `travelhub-web/vite.config.js` (o `vitest.config.js`) agregar:

```js
test: {
  coverage: {
    provider: "v8",
    reporter: ["text", "html", "lcov"],
    thresholds: {
      lines: 80,
      branches: 80,
      functions: 80,
      statements: 80,
    },
    exclude: ["**/*.config.*", "**/dist/**", "**/node_modules/**", "**/*.test.*"],
  },
},
```

### Archivo esperado: `.github/workflows/web-ci.yml`

```yaml
name: Web CI

on:
  push:
    branches: [main, develop]
    paths:
      - "travelhub-web/**"
      - ".github/workflows/web-ci.yml"
  pull_request:
    branches: [main, develop]
    paths:
      - "travelhub-web/**"
      - ".github/workflows/web-ci.yml"

jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: travelhub-web
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: travelhub-web/package-lock.json
      - run: npm ci
      - run: npm run lint
      - run: npm run test:coverage
      - run: npm run build
      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: travelhub-web-coverage
          path: travelhub-web/coverage
          retention-days: 14
```

### Despliegue

- Amplify detecta el push a `main` y `develop` y ejecuta su propio build (`amplify.yml`).
- No se llama a Amplify desde GitHub Actions — se evita duplicar builds y conflictos de permisos.

---

## CI para `travelhub-mobile`

### Objetivo

Validar el código Kotlin, ejecutar tests unitarios y **generar el APK** de la app. El APK se entrega como artefacto descargable desde GitHub (sin publicar en Play Store).

### Disparadores

- `push` a `main` o `develop`.
- `pull_request` dirigido a `main` o `develop`.
- `push` de tags `travelhub-mobile-v*` → se crea además un **GitHub Release** con el APK adjunto.
- Filtro de rutas: `travelhub-mobile/**`, `.github/workflows/mobile-ci.yml`.

### Pasos del pipeline

1. **Checkout** del repositorio.
2. **Setup JDK 17** (requerido por Android Gradle Plugin moderno).
3. **Setup Android SDK** (`android-actions/setup-android`) con cache.
4. **Cache Gradle** (`~/.gradle/caches` y `~/.gradle/wrapper`).
5. **Lint**: `./gradlew lint`.
6. **Tests unitarios + coverage**: `./gradlew testDebugUnitTest jacocoTestReport` (o `koverXmlReport` si se usa Kover). El pipeline ejecuta un paso adicional `./gradlew jacocoCoverageVerification` (o `koverVerify`) que falla si la cobertura total cae por debajo del **80%**.
7. **Upload reporte de cobertura** como artefacto del workflow (HTML + XML).
8. **Build APK**:
   - PRs y pushes → `./gradlew assembleDebug` (APK debug).
   - Tags `travelhub-mobile-v*` → `./gradlew assembleRelease` (APK release firmado, si hay secretos de firma configurados).
9. **Upload artefacto**: el APK generado se sube como artefacto del workflow con `actions/upload-artifact`.
10. **Publicar Release** (solo en tags): `softprops/action-gh-release` adjunta el APK al GitHub Release correspondiente al tag.

### Configuración de umbral (Kover)

En `travelhub-mobile/app/build.gradle.kts` agregar el plugin y la verificación:

```kotlin
plugins {
  id("org.jetbrains.kotlinx.kover") version "0.8.3"
}

kover {
  reports {
    verify {
      rule {
        minBound(80) // % de cobertura mínima
      }
    }
    filters {
      excludes {
        classes(
          "*.BuildConfig",
          "*.databinding.*",
          "*_Hilt*",
          "*Hilt_*",
          "*.di.*Module*",
          "*ComposableSingletons*",
        )
      }
    }
  }
}
```

> Si el proyecto usa JaCoCo en lugar de Kover, configurar `jacocoTestCoverageVerification` con `minimum = 0.80` en `violationRules`.

### Archivo esperado: `.github/workflows/mobile-ci.yml`

```yaml
name: Mobile CI

on:
  push:
    branches: [main, develop]
    tags: ["travelhub-mobile-v*"]
    paths:
      - "travelhub-mobile/**"
      - ".github/workflows/mobile-ci.yml"
  pull_request:
    branches: [main, develop]
    paths:
      - "travelhub-mobile/**"
      - ".github/workflows/mobile-ci.yml"

jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: travelhub-mobile
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "17"

      - uses: android-actions/setup-android@v3

      - uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('travelhub-mobile/**/*.gradle*', 'travelhub-mobile/**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      - run: chmod +x ./gradlew
      - run: ./gradlew lint
      - run: ./gradlew testDebugUnitTest
      - name: Coverage + verify 80% threshold
        run: ./gradlew koverXmlReport koverHtmlReport koverVerify

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: travelhub-mobile-coverage
          path: travelhub-mobile/app/build/reports/kover
          retention-days: 14

      - name: Build APK (debug)
        if: ${{ !startsWith(github.ref, 'refs/tags/travelhub-mobile-v') }}
        run: ./gradlew assembleDebug

      - name: Build APK (release)
        if: ${{ startsWith(github.ref, 'refs/tags/travelhub-mobile-v') }}
        env:
          KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
          KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
        run: |
          echo "$KEYSTORE_BASE64" | base64 -d > release.keystore
          ./gradlew assembleRelease

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: travelhub-mobile-apk
          path: travelhub-mobile/app/build/outputs/apk/**/*.apk
          retention-days: 14

      - name: Attach APK to GitHub Release
        if: startsWith(github.ref, 'refs/tags/travelhub-mobile-v')
        uses: softprops/action-gh-release@v2
        with:
          files: travelhub-mobile/app/build/outputs/apk/release/*.apk
```

### Distribución del APK

- **PRs / develop / main**: el APK queda en la pestaña **Actions → run → Artifacts** durante 14 días.
- **Tags `travelhub-mobile-vX.Y.Z`**: el APK se adjunta al **GitHub Release** correspondiente al tag. Esto lo convierte en la forma oficial de compartir una versión liberada con QA, stakeholders o testers.
- No se publica en Google Play en esta etapa — se deja para una fase posterior si se requiere.

### Secretos requeridos para APK release firmado

En `Settings → Secrets and variables → Actions`:

| Secret                         | Descripción                                          |
|--------------------------------|------------------------------------------------------|
| `ANDROID_KEYSTORE_BASE64`      | Keystore `.jks` codificado en base64                 |
| `ANDROID_KEYSTORE_PASSWORD`    | Password del keystore                                |
| `ANDROID_KEY_ALIAS`            | Alias de la clave dentro del keystore                |
| `ANDROID_KEY_PASSWORD`         | Password de la clave                                 |

Mientras no se configuren, el pipeline solo generará APK **debug** (válido para pruebas internas).

---

## Resumen comparativo

| Aspecto            | `travelhub-web`                          | `travelhub-mobile`                              |
|--------------------|------------------------------------------|-------------------------------------------------|
| Runner             | `ubuntu-latest`                          | `ubuntu-latest`                                 |
| Toolchain          | Node 20 + npm                            | JDK 17 + Android SDK + Gradle                   |
| Lint               | `npm run lint`                           | `./gradlew lint`                                |
| Tests              | `npm run test:coverage` (vitest)         | `./gradlew testDebugUnitTest`                   |
| Cobertura mínima   | **80%** (vitest `thresholds`)            | **80%** (`koverVerify` / `jacocoVerification`)  |
| Build              | `npm run build` (Vite)                   | `./gradlew assembleDebug` / `assembleRelease`   |
| Entregable         | Ninguno (Amplify despliega)              | APK como artefacto y en GitHub Release          |
| Despliegue         | AWS Amplify (automático por rama)        | No aplica (distribución manual del APK)         |
| Dispara en tags    | No aplica                                | Sí: `travelhub-mobile-v*` → GitHub Release      |

---

## Branch protection recomendada

Para ambas apps, activar en GitHub `Settings → Branches` sobre `main` y `develop`:

- **Require status checks to pass before merging** → seleccionar los checks de `Web CI` y `Mobile CI`.
- **Require pull request reviews** (al menos 1).
- **Require branches to be up to date**.
- **Restrict pushes**: prohibir commits directos a `main`.

Esto garantiza que nada llega a `main` sin haber pasado el CI correspondiente.

---
