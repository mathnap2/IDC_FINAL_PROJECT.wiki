# Monitoreo

## APM con Sentry

Hay un proyecto de Sentry por componente: `cuentas-claras-server` (Flask) y `cuentas-claras-frontend`
(JavaScript). Los eventos se separan por ambiente (`dev` o `prod`) con `SENTRY_ENVIRONMENT`, que pone Terraform.

| Qué se ve en Sentry | Backend | Frontend |
|---|---|---|
| **Issues (errores)** | Excepciones no controladas: la API responde 500 y el error llega con stack trace | Errores de JavaScript, API caída o respuestas 500 |
| **Trazas** | Cada request a la API | Carga de la página y llamadas a la API; el id de la traza viaja al backend, así que se ve el recorrido navegador → API en una sola traza |
| **Logs (mensajes)** | Reglas de negocio rechazadas: `POST /api/grupos/1/miembros/2 rechazado (409): El usuario ya es miembro del grupo` | `API rechazó POST /api/usuarios: ...` |
| **Session Replay** | — | Solo en sesiones donde ocurre un error |

- Sentry solo se activa si existe `SENTRY_DSN`; las pruebas no envían nada.
- No se envían datos personales (`send_default_pii=False`).
- Los errores no se fuerzan: aparecen con el uso normal de la aplicación (datos inválidos, duplicados, etc.).
- El SDK del navegador se carga desde el CDN de Sentry con hash de integridad (SRI).

## Métricas en Azure

En el portal: **App Service Plan `asp-cc` → Supervisión → Métricas**.

| Métrica | Dónde |
|---|---|
| Porcentaje de CPU | `asp-cc` → Métricas → *CPU Percentage* |
| Porcentaje de memoria | `asp-cc` → Métricas → *Memory Percentage* |
| Requests | Cada Web App → Métricas → *Requests* (o *Http 2xx / 4xx / 5xx*) |

`/health` del backend también lo usa Azure como *health check* para reiniciar el contenedor si deja de responder.
