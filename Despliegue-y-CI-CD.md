# Despliegue y CI/CD

Cada repo de aplicación tiene su pipeline en `.github/workflows/pipeline.yml`.

## Diagrama de deployment

```mermaid
flowchart LR
    dev([Desarrollador])

    subgraph github["GitHub"]
        feature["feature/issue-nombre"]
        prd["Pull Request<br/>1 aprobación"]
        develop["develop"]
        prm["Pull Request<br/>develop → main"]
        main["main"]
    end

    subgraph actions["GitHub Actions"]
        ci["CI<br/>lint · pruebas unitarias<br/>cobertura ≥ 80 %"]
        build["Build y push<br/>:sha-commit + :dev / :latest"]
        dd["Deploy a DEV"]
        uat["Pruebas UAT<br/>contra dev"]
        aprob{{"Aprobación manual<br/>environment production"}}
        dp["Deploy a PROD"]
    end

    hub[("Docker Hub")]

    subgraph azure["Azure App Service"]
        appdev["Web Apps DEV"]
        appprod["Web Apps PROD"]
    end

    dev --> feature --> prd
    prd -->|ejecuta| ci
    prd -->|merge| develop
    develop --> ci --> build
    build --> hub
    build --> dd --> appdev
    dd --> uat
    develop --> prm -->|merge| main
    main --> ci
    build --> aprob --> dp --> appprod
    hub -.->|docker pull| appdev & appprod
```

## Jobs por evento

| Evento | Backend | Frontend |
|---|---|---|
| PR a `develop` o `main` | `ci` (flake8, pytest con cobertura ≥ 80 %, reportes) y prueba de la imagen | `ci`: sintaxis, build de la imagen y prueba del contenedor |
| Push a `develop` | `ci` → `build` (`:dev`, `:sha-<commit>`) → `deploy-dev` → `uat` | `ci` → `build` → `deploy-dev` |
| Push a `main` | `ci` → `build` (`:latest`, `:sha-<commit>`) → **aprobación** → `deploy-prod` | igual |

- **Compuerta de calidad:** si fallan el lint, las pruebas o la cobertura baja de 80 %, no se construye ni se
  despliega nada.
- **Reportes:** el resumen de cada ejecución muestra cuántas pruebas pasaron y la cobertura; los reportes
  completos (JUnit, cobertura HTML y UAT) quedan como artefactos.
- **Aprobación a producción:** el job `deploy-prod` usa el environment `production`, que tiene *Required
  reviewers*. El pipeline se detiene hasta que un integrante lo aprueba.
- **Login a Azure sin contraseñas:** `azure/login` con OIDC. Azure solo acepta tokens de estos repos cuando el
  job corre en el environment `dev` o `production`.
- **Despliegue:** `azure/webapps-deploy` cambia la imagen de la Web App a `:sha-<commit>`, lo que deja trazable
  qué versión corre en cada ambiente.

## Secrets y environments

| Dónde | Qué |
|---|---|
| Secrets del repo | `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` |
| Environment `dev` | Sin restricciones |
| Environment `production` | Required reviewers: Angel y Mathias |

## Etiquetas de Docker Hub

| Etiqueta | Cuándo | Uso |
|---|---|---|
| `:sha-<commit>` | Cada build | Es la que se despliega; permite volver a una versión anterior |
| `:dev` | Push a `develop` | Última versión de desarrollo |
| `:latest` | Push a `main` | Última versión de producción |
