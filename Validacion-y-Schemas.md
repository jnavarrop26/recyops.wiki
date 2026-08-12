# Validación y Schemas

Cada módulo con formularios trae un `<modulo>Schema.ts` (p. ej. `authSchema.ts`, `ingresoSchema.ts`, `materialSchema.ts`) con validaciones **Zod** que replican, a mano, las reglas del backend Spring Boot: anotaciones de Bean Validation como `@NotBlank`, `@Size`, etc. en los DTOs.

## Regla importante

**No hay sincronización automática entre backend y frontend.** Si el equipo de backend cambia una regla de validación en un DTO, el schema Zod correspondiente en este repo debe actualizarse manualmente. No hay tooling que detecte el drift entre ambos.

Los módulos con schema propio hoy son: `auth`, `bodega`, `convenios`, `entregas`, `ingresos`, `inventario` (ajuste, merma, configurar línea), `materiales`, `platform`, `proveedores`, `tareas`, `trabajadores`.

Al tocar un formulario o revisar un bug de validación, conviene revisar el DTO equivalente en `recyops-backend` para confirmar que las reglas siguen alineadas.
