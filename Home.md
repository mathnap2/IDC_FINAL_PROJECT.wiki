# Cuentas Claras

**Cuentas Claras** es una aplicación web para registrar gastos compartidos. Los usuarios forman **grupos**
(un viaje, un departamento, una salida), registran **gastos** indicando quién pagó y entre quiénes se divide,
registran **pagos** para saldar deudas, y la aplicación calcula **cuánto debe cada quien** y la forma de
saldar con el **menor número de transferencias**.

Proyecto final de **Infraestructura para el Desarrollo Continuo** (ITESO). El foco del curso es la entrega
continua: la aplicación vive en contenedores Docker publicados en Docker Hub, se despliega automáticamente a
Azure con GitHub Actions en dos ambientes (dev y prod), las pruebas son compuerta de calidad, la
infraestructura está definida con Terraform y la aplicación se monitorea con Sentry.

## Equipo

| Integrante | Componente | Infraestructura |
|---|---|---|
| Angel Ali Cortes Gonzales | Usuarios (base), Grupos y miembros, Frontend | Azure con Terraform, monitoreo con Sentry |
| Mathias Napoles Camarena | Pagos, saldos y deudas simplificadas | CI/CD con GitHub Actions, Docker |
| Reilly Alejandro Parra Barroso | Gastos y división de gastos | Docker Hub |

## Repositorios

| Repo | Contenido |
|---|---|
| [IDC_FINAL_PROJECT](https://github.com/mathnap2/IDC_FINAL_PROJECT) | Backend: API REST en Flask, pruebas unitarias y UAT, pipeline |
| [IDC_FINAL_PROJECT_FRONTEND](https://github.com/mathnap2/IDC_FINAL_PROJECT_FRONTEND) | Frontend: HTML, CSS y JavaScript servidos con nginx, pipeline |
| [IDC_FINAL_PROJECT_TERRAFORM](https://github.com/mathnap2/IDC_FINAL_PROJECT_TERRAFORM) | Infraestructura de Azure como código |

Plan de trabajo: [tablero del proyecto](https://github.com/users/angelcortes1705/projects/3) (épicas → historias → tareas, 3 sprints).

## URLs públicas

| Ambiente | Frontend | Backend |
|---|---|---|
| **Dev** | https://app-cc-web-dev-4yzr.azurewebsites.net | https://app-cc-api-dev-4yzr.azurewebsites.net |
| **Prod** | https://app-cc-web-prod-4yzr.azurewebsites.net | https://app-cc-api-prod-4yzr.azurewebsites.net |

## Contenido

1. [Componentes y diagrama de clases](Componentes-y-diagrama-de-clases)
2. [Stack tecnológico](Stack-tecnologico)
3. [Infraestructura](Infraestructura) — recursos de Azure y diagrama de infraestructura
4. [Despliegue y CI/CD](Despliegue-y-CI-CD) — diagrama de deployment y pipelines
5. [Estrategia de ramas](Estrategia-de-ramas)
6. [Monitoreo](Monitoreo) — APM con Sentry y métricas en Azure
7. [API](API) — endpoints
