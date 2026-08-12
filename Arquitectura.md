# Arquitectura

## Entry point y ruteo

```
src/main.tsx → src/app/App.tsx → src/app/routes.tsx
```

Todas las páginas autenticadas son hijas de `DashboardLayout`, que renderiza `Topbar` + `Sidebar` + `<Outlet>`. `DashboardLayout` verifica la autenticación leyendo `localStorage.getItem("sicofar_token")`; si no existe, redirige a `/`.

Existen dos roles: **ADMIN** y trabajadores regulares. `RutaAdmin` envuelve las rutas exclusivas de administrador y redirige a los no-admin a `/ingreso`.

## Estructura de carpetas

```
src/app/
├── http/                   clienteApi.ts (instancia Axios única)
├── modules/                un folder por dominio de negocio — ver [[Modulos]]
├── shared/
│   ├── layout/              dashboard-layout, sidebar, topbar, ruta-admin
│   └── components/          brand-logo, logo, icons, page, pages, estrellas
└── components/ui/           shadcn/ui — componentes atómicos, tratar como librería
```

Cada módulo con formularios trae un `<modulo>Schema.ts` con validaciones Zod — ver [[Validacion y Schemas]].

## Alias de rutas

`@` mapea a `src/` (configurado en `vite.config.ts`).

## Estilos

Tailwind CSS 4 (vía `@tailwindcss/vite`) más **CSS Modules** para estilos por componente. Cada vista que necesita CSS con scope propio trae un `<nombre>.module.css` junto al componente. Los reseteos globales y estilos del spinner viven en `src/styles/`.

`src/app/components/ui/` contiene los componentes shadcn/ui (wrappers de Radix UI) — se tratan como una librería externa; evitar editarlos salvo al actualizar shadcn.
