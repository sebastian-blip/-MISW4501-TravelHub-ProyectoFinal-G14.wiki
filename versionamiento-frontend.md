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