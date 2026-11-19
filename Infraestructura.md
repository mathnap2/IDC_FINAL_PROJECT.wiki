# Infraestructura

Todos los recursos se crean con Terraform desde
[IDC_FINAL_PROJECT_TERRAFORM](https://github.com/mathnap2/IDC_FINAL_PROJECT_TERRAFORM).

## Recursos

| Recurso | Nombre | Región | Para qué |
|---|---|---|---|
| Resource Group | `rg-cuentasclaras` | Central US | Agrupa todo |
| App Service Plan Linux **F1** | `asp-cc` | West US 3 | Cómputo compartido por las 4 Web Apps; aquí se ven CPU y memoria |
| Web App for Containers | `app-cc-api-dev-4yzr` | West US 3 | Backend dev (`mathnap2/cuentas-claras:sha-…`) |
| Web App for Containers | `app-cc-api-prod-4yzr` | West US 3 | Backend prod |
| Web App for Containers | `app-cc-web-dev-4yzr` | West US 3 | Frontend dev (`mathnap2/cuentas-claras-front:sha-…`) |
| Web App for Containers | `app-cc-web-prod-4yzr` | West US 3 | Frontend prod |
| PostgreSQL Flexible Server B1ms | `psql-cc-4yzr` | Central US | Bases `db_dev` y `db_prod` |
| Regla de firewall | `permitir-servicios-azure` | — | Solo servicios de Azure pueden conectarse a PostgreSQL |
| App registration + service principal | `sp-cuentasclaras-github` | Entra ID | Identidad de GitHub Actions (OIDC) con rol *Website Contributor* sobre el resource group |

**Por qué dos regiones:** la suscripción de prueba tiene cuota 0 de App Service (B1 y F1) en Central US, y
PostgreSQL B1ms solo está disponible ahí. El App Service vive en West US 3.

**Por qué F1:** es gratuito y la suscripción no tiene cuota de B1. No tiene *Always On*, así que la primera
petición después de un rato sin uso tarda unos segundos en responder.

## Diagrama de infraestructura

```mermaid
flowchart TB
    usuario([Usuario en el navegador])

    subgraph azure["Microsoft Azure — rg-cuentasclaras"]
        subgraph plan["App Service Plan asp-cc (Linux F1, West US 3)"]
            direction LR
            subgraph dev["Ambiente DEV"]
                webdev["Web App<br/>app-cc-web-dev<br/>nginx + HTML/JS"]
                apidev["Web App<br/>app-cc-api-dev<br/>Flask + Gunicorn"]
            end
            subgraph prod["Ambiente PROD"]
                webprod["Web App<br/>app-cc-web-prod<br/>nginx + HTML/JS"]
                apiprod["Web App<br/>app-cc-api-prod<br/>Flask + Gunicorn"]
            end
        end

        subgraph datos["PostgreSQL Flexible Server psql-cc (B1ms, Central US)"]
            dbdev[("db_dev")]
            dbprod[("db_prod")]
        end

        monitor["Azure Monitor<br/>CPU · memoria · requests"]
        sp["Service principal<br/>sp-cuentasclaras-github<br/>(OIDC)"]
    end

    sentry["Sentry<br/>errores · trazas · logs"]
    hub["Docker Hub<br/>cuentas-claras<br/>cuentas-claras-front"]
    gha["GitHub Actions"]

    usuario -->|HTTPS| webdev & webprod
    usuario -->|"HTTPS (fetch desde el navegador)"| apidev & apiprod
    apidev -->|SSL| dbdev
    apiprod -->|SSL| dbprod
    plan -.-> monitor
    apidev & apiprod & webdev & webprod -.->|SDK| sentry
    hub -->|docker pull| plan
    gha -->|"login OIDC + cambio de imagen"| sp
    sp -->|Website Contributor| plan
```

## Variables de entorno (las pone Terraform)

| Web App | Variables |
|---|---|
| Backend | `DATABASE_URL`, `SECRET_KEY` (aleatoria por ambiente), `CORS_ORIGINS` (URL del frontend del mismo ambiente), `FLASK_CONFIG=prod`, `SENTRY_DSN`, `SENTRY_ENVIRONMENT`, `WEBSITES_PORT=8000` |
| Frontend | `API_URL` (URL del backend del mismo ambiente), `SENTRY_DSN`, `SENTRY_ENVIRONMENT`, `WEBSITES_PORT=80` |

No hay credenciales en el código. Las contraseñas las genera Terraform y solo existen en el estado (que no se
sube al repo) y en la configuración de cada Web App.

## Archivos de Terraform

| Archivo | Contenido |
|---|---|
| `providers.tf` | Proveedores `azurerm`, `azuread` y `random` |
| `variables.tf` | Suscripción, regiones, SKU del plan, imágenes, DSN de Sentry, repos con permiso de desplegar |
| `main.tf` | Nombres y URLs calculados, resource group y App Service Plan |
| `webapps.tf` | Las 4 Web Apps; la imagen la cambia el pipeline (`ignore_changes`) |
| `database.tf` | PostgreSQL, firewall, bases y cadenas de conexión |
| `identity.tf` | Identidad OIDC de GitHub Actions y su rol |
| `outputs.tf` | URLs, nombres de las Web Apps y valores para los secrets de GitHub |
