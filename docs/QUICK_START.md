# Quick Start — agent-project-landing

Guía corta para trabajar en este repo con Claude Code.

> **Repo:** `getsena/agent-project-landing`
> **Stack:** Next.js / React

## Primera vez

Abre el repo con Claude Code. Los plugins `sena` y `sena-web` se instalan solos; cuando Claude lo avise, ejecuta `/reload-plugins` una vez. Desde ahí se mantienen al día solos.

## Flujo de un cambio típico

```
/sena:empezar  →  /sena:planificar  →  /sena:construir  →  /sena:validar  →  /sena:revisar  →  /sena:cerrar
```

1. **`/sena:empezar`**: estado del repo y trabajo abierto en GitHub.
2. **`/sena:planificar`**: describes el cambio y Claude propone un issue padre con tareas.
3. **`/sena:construir`**: implementa una tarea, con su test y su commit, en una rama de trabajo desde `dev`.
4. **`/sena:validar`**: comprueba con evidencia que se cumplió lo pedido.
5. **`/sena:revisar`**: antes del PR, `yarn tsc`, `yarn lint`, `yarn build` y revisión de código y seguridad.
6. **`/sena:cerrar`**: PR hacia `dev`. Nunca se mergea desde Claude.

No hace falta escribir los comandos: Claude usa cada uno según lo que pidas.

## Si cambia lo que se ve en el sitio

Agrega una línea en `docs/producto/cambios.md` (ver `docs/producto/README.md`).
