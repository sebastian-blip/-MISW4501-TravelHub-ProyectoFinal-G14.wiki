Se ha incorporado el endpoint `/version` a los microservicio **TravelHub**. Este endpoint permite consultar programáticamente la versión actual del servicio desde el frontend o cualquier otro consumidor.

---

## Detalles técnicos

- **Ruta expuesta:** `/service-soport/version`
- **Método:** `GET`
- **Respuesta de ejemplo:**

  ```json
  {
    "version": "0.1.1"
  }
  ```

---

## Uso esperado

El frontend puede consultar esta URL para verificar la versión del microservicio en tiempo real. Esto es útil para:

- Diagnósticos
- Monitoreo
- Control de versiones entre frontend y backend

---

## Notas

- El valor `"version"` corresponde al atributo de versión definido en la instancia FastAPI y se actualizará según los despliegues futuros.
- El endpoint `/version` ya está visible en la documentación Swagger (`/docs`).

---

# Estrategia de Versionamiento Global para el Producto

El versionamiento es clave para asegurar la compatibilidad, trazabilidad y mantenimiento entre los distintos componentes del producto, especialmente cuando se utilizan arquitecturas de microservicios y frontend desacoplado.

## 1. Versionamiento del Microservicio (Backend/API)

- **Cada microservicio debe mantener su propio número de versión** siguiendo el esquema [SemVer](https://semver.org/lang/es/) (mayor.menor.parche, por ejemplo, `1.2.3`).
- El endpoint `/version` debe reflejar la versión actualmente desplegada.

## 2. Versionamiento del Frontend

- El código del frontend, al estar desacoplado, también debe mantener su propio control de versiones
- El frontend puede consultar los endpoints `/version` de cada microservicio para:
  - Desplegar la versión backend junto a la versión frontend
  - Diagnosticar problemas de incompatibilidad entre versiones frontend-backend.
  - Validar automáticamente que la versión mínima requerida de backend está disponible.

## 3. Versionamiento Global del Producto

Cuando el producto está compuesto por varios microservicios y frontend, es recomendable definir un **esquema de versionamiento global** además del individual:

- El frontend debe mostrar una “versión global” basada en la combinación de sus propios datos y la consulta a `/version` de los servicios backend.

## 4. Coordinación y Comunicación

- Cualquier versión nueva de un backend que traiga breaking changes debe ser comunicada al equipo frontend antes del despliegue (y viceversa).
- Definir políticas de backward compatibility y descripciones claras de cambios en los changelogs.
- Se recomienda reuniones de Release Planning/Cambio donde se acuerde cómo y cuándo actualizar versiones coordinadas.

---

## Ejemplo práctico

Supón que tienes:

- **Frontend versión:** `2.3.0`
- **MS Usuarios versión:** `1.4.2`
- **MS Pagos versión:** `1.1.0`

El frontend puede mostrar:
```
Product: 0.1.0 | Frontend: 2.3.0 | Usuarios: 1.4.2 | Pagos: 1.1.0
```
Y comprobar, antes de ciertas operaciones, que las versiones mínimas requeridas están disponibles.

---

**En resumen**: El versionamiento debe ser gestionado de forma global y coordinada. Cada componente versiona independiente pero comunica y documenta los cambios para evitar incompatibilidades y facilitar la trazabilidad y el mantenimiento del producto.