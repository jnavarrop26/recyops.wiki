# Autenticación y capa API

`src/app/http/clienteApi.ts` es la instancia Axios única que usan todos los módulos de API. Se encarga de:

- Leer la variable de entorno `VITE_API_URL` (por defecto `/api`, con proxy a `localhost:8080` en desarrollo)
- Adjuntar el JWT desde `localStorage.getItem("recyops_token")` en cada request, excepto en `/auth/login`
- Refrescar la sesión automáticamente ante un 401 usando `recyops_refresh` contra `/auth/refresh`, con un guard de deduplicación para evitar múltiples refresh en vuelo a la vez
- Si el refresh también falla: limpia las claves `recyops_*` de `localStorage` y redirige a `/`

Todos los módulos de API de dominio (`authApi.ts`, `ingresosApi.ts`, etc.) importan `clienteApi` y exponen funciones async tipadas.

## Claves de sesión en localStorage

| Clave | Contenido |
|---|---|
| `recyops_token` | JWT de acceso |
| `recyops_refresh` | Token de refresh |
| `recyops_rol` | Rol del usuario (`OPERARIO`, `ADMIN` o `SUPERADMIN`) |
| `recyops_nombre` | Nombre para mostrar |
| `recyops_username` | Username de login |

## Roles

- **OPERARIO**: registra ingresos, ve el inicio, sus tareas y la configuración; redirigido a `/ingreso` si intenta acceder a una ruta de administrador
- **ADMIN**: acceso completo a su empresa, incluidas las rutas protegidas por `RutaAdmin`
- **SUPERADMIN**: alta de empresas en `/plataforma` (`RutaSuperAdmin`)

Las guardas solo ocultan pantallas; la autorización real está en el backend. Detalle en [Roles y permisos](https://github.com/jnavarrop26/recyops-backend/wiki/Roles-y-Permisos).
