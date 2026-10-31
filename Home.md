# RecyOps

RecyOps es el cliente web (SPA) para la gestión de una operación de reciclaje: ingresos de material, entregas, inventario y stock, convenios con proveedores, bodegas, trabajadores y tareas operativas.

Este repositorio contiene **solo el frontend**. El backend es un servicio Spring Boot independiente en [jnavarrop26/recyops-backend](https://github.com/jnavarrop26/recyops-backend), con su propia [wiki](https://github.com/jnavarrop26/recyops-backend/wiki).

## Información general del proyecto

La información general es común a frontend y backend y vive en la wiki del backend, para mantener una sola versión:

| Si necesitas... | Ve a |
|---|---|
| Saber qué es RecyOps, qué problema resuelve y en qué estado está | [El proyecto](https://github.com/jnavarrop26/recyops-backend/wiki/Proyecto) |
| Ver qué debe hacer el sistema y qué está implementado | [Requerimientos](https://github.com/jnavarrop26/recyops-backend/wiki/Requerimientos) |
| Leer las historias de usuario (HU-001 a HU-007) | [Historias de usuario](https://github.com/jnavarrop26/recyops-backend/wiki/Historias-de-Usuario) |
| Saber qué puede hacer cada rol | [Roles y permisos](https://github.com/jnavarrop26/recyops-backend/wiki/Roles-y-Permisos) |
| Levantar backend, frontend y monitoreo en tu máquina | [Puesta en marcha](https://github.com/jnavarrop26/recyops-backend/wiki/Puesta-en-Marcha) |
| Entender un término del dominio (ingreso, entrega, merma…) | [Glosario](https://github.com/jnavarrop26/recyops-backend/wiki/Glosario) |

## Información del frontend

- **[[Pantallas y Rutas]]** — cada pantalla, su ruta, el rol que la ve y el módulo que la implementa
- **[[Arquitectura]]** — estructura de carpetas, entry point, layout y guardas de ruta
- **[[Modulos]]** — los 15 módulos de negocio y qué hace cada uno
- **[[Autenticacion y API]]** — el cliente Axios, el JWT y el refresco de sesión
- **[[Validacion y Schemas]]** — la convención `<modulo>Schema.ts` y su relación con el backend
- **[[Decisiones Tecnicas]]** — decisiones de arquitectura relevantes para el frontend (ADRs)
- **[[Guia de Desarrollo]]** — comandos, variables de entorno y generación de documentos

## Stack

- React 18 + TypeScript, empaquetado con Vite 6
- Bun como gestor de paquetes y runtime de desarrollo
- React Router 7 para el ruteo
- Tailwind CSS 4 + CSS Modules por vista
- Radix UI / shadcn y Material UI como librerías de componentes
- React Hook Form + Zod para formularios y validación (espejo de las reglas del backend)
- Axios como capa HTTP única, con refresco automático de sesión

Para las instrucciones que sigue Claude Code sobre este repo, ver `CLAUDE.md` en la raíz del proyecto.
