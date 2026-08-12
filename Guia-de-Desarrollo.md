# Guía de desarrollo

## Comandos

```bash
bun install       # instalar dependencias
bun run dev        # servidor de desarrollo (proxy /api → localhost:8080)
bun run build      # build de producción
```

No hay test runner configurado. El chequeo de tipos ocurre implícitamente vía Vite/TypeScript durante el build.

## Variables de entorno

- `VITE_API_URL` — URL base de la API. Por defecto `/api`, que en desarrollo se proxea a `localhost:8080`.

## Backend

El backend es un servicio Spring Boot separado (repo `recyops-backend`, no incluido en este repositorio). Toda la integración pasa por `clienteApi.ts` — ver [[Autenticacion y API]].

## Generación de documentos

- **Reportes PDF:** `jspdf` + `jspdf-autotable`
- **Exportes Excel:** `xlsx` (SheetJS)
- **Recibos imprimibles:** `src/app/components/recibo-ingreso.ts` genera HTML que se abre vía `window.print()`

## Estado actual del proyecto

- Sin CI/CD configurado (solo `.github/dependabot.yml` para actualizar dependencias)
- Sin suite de tests
- Sin `docs/` — la documentación técnica vive en `CLAUDE.md` (para Claude Code) y en esta wiki (para lectores humanos)
