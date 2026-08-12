# Decisiones técnicas (ADRs)

Registro de decisiones de arquitectura relevantes para el frontend. Cada entrada referencia el commit donde se implementó.

---

## ADR 002 — Adaptación al endurecimiento del backend

**Commit:** `5b2d999` — *fix: adaptar frontend al endurecimiento del backend (ADR 002)*

El backend endureció varios contratos de API; el frontend se ajustó en consecuencia:

- `GET /api/ingresos` ahora devuelve `Pagina<Ingreso>` (paginado) en vez de un array completo — se agregaron controles de paginación en el historial de ingresos (`src/app/http/paginacion.ts`)
- Se reemplazó el patrón `size>100` (traer "todo" con un límite artificialmente alto) por un `obtenerTodo()` explícito en reportes y selects de bodega/proveedor
- Los reportes ahora muestran un error visible en vez de fallar en silencio
- El mensaje de error 409 en ajuste/merma de inventario se corrigió: es **conflicto de versión** (optimistic locking), no "stock excedido" como se mostraba antes
- Se separó el mensaje de 409 entre crear y editar en `linea-configurar-modal`
- En 400 de ajuste/merma, se muestra el mensaje real que envía el backend en vez de un mensaje genérico

**Por qué importa:** cualquier pantalla que liste datos sin paginar, o que muestre mensajes de error genéricos en vez del mensaje real del backend, probablemente necesita el mismo tratamiento.

---

## Cómo agregar una entrada

Al tomar una decisión de arquitectura no obvia (especialmente si es una reacción a un cambio de contrato del backend), agregar una sección nueva arriba con: título, commit, qué cambió, y por qué importa para futuros cambios similares.
