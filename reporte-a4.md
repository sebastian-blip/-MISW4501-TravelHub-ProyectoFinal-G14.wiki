# Reporte de Cumplimiento: Protección de Datos y Privacidad (GDPR/LGPD)

## 1. Implementación del Derecho al Olvido
Se ha desarrollado un proceso de **anonimización irreversible** que permite cumplir con el derecho de supresión de datos. El sistema no elimina la fila físicamente para mantener la integridad referencial de transacciones históricas, pero elimina toda **Información de Identificación Personal (PII)**.

### Evidencia Técnica (Antes vs Después)
A continuación se muestra el impacto en la tabla `public.users` tras ejecutar el comando de desactivación:

| Campo | Estado Inicial (Identificable) | Estado Final (Anonimizado) |
| :--- | :--- | :--- |
| **Email** | `betancourth.ingenieria@gmail.com` | `deleted_7b028400...@example.com` |
| **First Name** | `sebastian` | `anonimo` |
| **Last Name** | `betancourth` | `anonimo` |
| **Phone** | `12345` | `000000000` |
| **Status** | `active: true` | `active: false` |

> **Prueba Visual:**

> - **Registro Original:** <img width="1631" height="168" alt="Captura desde 2026-05-17 15-46-42" src="https://github.com/user-attachments/assets/1c9a9698-9831-4877-a0a9-a6900169459a
 - Se observa el usuario con datos reales.
> - **Registro Anonimizado:** <img width="696" height="389" alt="Captura desde 2026-05-17 11-30-41" src="https://github.com/user-attachments/assets/ead4d664-425a-44d5-9fa6-02a20dbc4105" />
" /> - Se observa el mismo ID (`7b028400...`) con los datos personales sobrescritos por valores genéricos.

---

## 2. Gestión de Consentimientos Activa
El sistema garantiza que el tratamiento de datos se ajusta a la voluntad del usuario:
- **Bloqueo por Obligación Legal:** No se permite la desactivación si el usuario tiene reservas activas (confirmadas), asegurando que los datos necesarios para la prestación del servicio se mantengan mientras dure el contrato.
- **Revocación de Acceso:** Al cambiar el estado a `active: false`, el usuario pierde acceso inmediato a la plataforma y se revocan todos los permisos de procesamiento de datos otorgados anteriormente.

---

## 3. Registro Auditado de Accesos a Datos
Se ha implementado una arquitectura de trazabilidad que registra el flujo de información:
- **Validación de Identidad:** El acceso a la función de desactivación requiere un `Bearer Token` válido, vinculando cada acción de privacidad a un `user_id` específico.
- **Auditoría de Errores:** Se capturan y registran los intentos de desactivación fallidos (ej. cuando existen reservas activas), devolviendo un código de error **409 Conflict** detallado.

```json
// Ejemplo de registro de auditoría en caso de conflicto
{
  "error": "conflict",
  "message": "No se puede desactivar el usuario porque tiene reservas confirmadas activas.",
  "code": "USER_HAS_ACTIVE_RESERVATIONS"
}
```

---

## Cumplimiento de Criterios de Aceptación (Checklist)

- [x] **Derecho al Olvido:** Implementado mediante anonimización de Email, Nombre, Apellido y Teléfono.
- [x] **Gestión de Consentimientos:** Implementada mediante el flujo de desactivación y revocación de estado.
- [x] **Registro Auditado:** Verificado mediante el manejo de excepciones y validación de tokens en el Router de Autenticación.

---
**Resultado:** Criterios cumplidos satisfactoriamente según requerimientos de GDPR (Europa) y LGPD (Brasil).