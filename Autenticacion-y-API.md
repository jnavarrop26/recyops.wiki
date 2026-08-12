# Autenticación y capa API

`src/app/servicios/clienteApi.ts` es la instancia Axios única que usan todos los módulos de API. Se encarga de:

- Leer la variable de entorno `VITE_API_URL` (por defecto `/api`, con proxy a `localhost:8080` en desarrollo)
- Adjuntar el JWT desde `localStorage.getItem("sicofar_token")` en cada request, excepto en `/auth/login`
- Refrescar la sesión automáticamente ante un 401 usando `sicofar_refresh`, con un guard de deduplicación para evitar múltiples refresh en vuelo a la vez
- Si el refresh también falla: limpia todas las claves `sicofar_*` de `localStorage` y redirige a `/`

Todos los módulos de API de dominio (`authApi.ts`, `ingresosApi.ts`, etc.) importan `clienteApi` y exponen funciones async tipadas.

## Claves de sesión en localStorage

| Clave | Contenido |
|---|---|
| `sicofar_token` | JWT de acceso |
| `sicofar_refresh` | Token de refresh |
| `sicofar_rol` | Rol del usuario (ADMIN / trabajador) |
| `sicofar_nombre` | Nombre para mostrar |
| `sicofar_username` | Username de login |

## Roles

- **ADMIN**: acceso completo, incluidas las rutas protegidas por `RutaAdmin`
- **Trabajador**: redirigido a `/ingreso` si intenta acceder a una ruta admin
