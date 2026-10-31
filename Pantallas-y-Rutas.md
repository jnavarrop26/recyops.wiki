# Pantallas y rutas

Todas las rutas se definen en `src/app/routes.tsx`. Las autenticadas son hijas de `DashboardLayout`; si no hay `recyops_token` en `localStorage`, se redirige al login (`/`).

| Pantalla | Ruta | Rol | Módulo |
|---|---|---|---|
| Inicio de sesión | `/` | Público | `auth` |
| Restablecer contraseña | `/restablecer` | Público | `auth` |
| Inicio (tablero) | `/inicio` | Todos | `home` |
| Registrar ingreso | `/ingreso` | Todos | `ingresos` |
| Historial de ingresos | `/ingreso/historial` | Todos (ver nota) | `ingresos` |
| Mis tareas | `/mis-tareas` | Todos | `tareas` |
| Configuración | `/configuracion` | Todos | `configuracion` |
| Tareas | `/tareas` | ADMIN | `tareas` |
| Trabajadores | `/trabajadores` | ADMIN | `trabajadores` |
| Materiales | `/materiales` | ADMIN | `materiales` |
| Bodegas / detalle | `/bodegas`, `/bodegas/:id` | ADMIN | `bodega` |
| Proveedores | `/proveedores` | ADMIN | `proveedores` |
| Inventario / detalle | `/inventario`, `/inventario/:id` | ADMIN | `inventario` |
| Entregas / historial / detalle | `/entregas`, `/entregas/historial`, `/entregas/:id` | ADMIN | `entregas` |
| Convenios | `/convenios` | ADMIN | `convenios` |
| Reportes | `/reportes` | ADMIN | `reportes` |
| Logs | `/logs` | ADMIN | `logs` |
| Servicios externos | `/servicios-externos` | ADMIN | `configuracion` |
| Plataforma (alta de empresas) | `/plataforma` | SUPERADMIN | `platform` |

## Guardas de ruta

- `RutaAdmin` (`shared/layout/ruta-admin.tsx`): si `recyops_rol` no es `ADMIN`, redirige a `/ingreso`.
- `RutaSuperAdmin` (`shared/layout/ruta-super-admin.tsx`): si no es `SUPERADMIN`, redirige a `/inicio`.
- Las guardas solo ocultan pantallas; **la autorización real la hace el backend** (ver [Roles y permisos](https://github.com/jnavarrop26/recyops-backend/wiki/Roles-y-Permisos)).

## Problema conocido

**Historial de ingresos para operarios:** la ruta `/ingreso/historial` y su entrada en el menú son visibles para cualquier rol, pero el backend exige `ADMIN` en `GET /api/ingresos`. Un operario ve la pantalla y recibe 403 al cargar la lista. Hay que decidir si el operario debe ver el historial (cambiar el backend) o no (envolver la ruta en `RutaAdmin` y marcar la subopción del menú como `soloAdmin`).
