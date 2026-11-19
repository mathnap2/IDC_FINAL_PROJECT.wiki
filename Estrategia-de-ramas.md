# Estrategia de ramas

Usamos **GitFlow simplificado** en los tres repositorios.

| Rama | Para qué | Protección |
|---|---|---|
| `main` | Producción. Lo que está aquí corre en prod. | Solo por PR con 1 aprobación; sin push directo ni force push |
| `develop` | Integración. Cada merge se despliega a dev. | Solo por PR con 1 aprobación; sin push directo ni force push |
| `feature/<issue>-<nombre>` | Una por historia o tarea, sale de `develop` y regresa por PR. Ej.: `feature/9-grupos` | — |
| `hotfix/<nombre>` | Correcciones urgentes: sale de `main` y se fusiona a `main` y a `develop` | — |

```mermaid
gitGraph
    commit id: "first commit"
    branch develop
    checkout develop
    branch feature/2-estructura-base
    commit id: "app factory"
    commit id: "modelos"
    commit id: "CRUD usuarios"
    checkout develop
    merge feature/2-estructura-base id: "PR #38"
    branch feature/9-grupos
    commit id: "CRUD grupos"
    commit id: "pruebas grupos"
    checkout develop
    merge feature/9-grupos id: "PR #39"
    branch feature/16-pagos-saldos
    commit id: "pagos y saldos"
    checkout develop
    merge feature/16-pagos-saldos id: "PR #46"
    checkout main
    merge develop id: "release a prod"
```

## Flujo de trabajo

1. Tomar un issue del [tablero](https://github.com/users/angelcortes1705/projects/3) y moverlo a *In Progress*.
2. Crear `feature/<issue>-<nombre>` desde `develop`.
3. Hacer commits convencionales que mencionen el issue: `feat: CRUD de grupos (#10)`, `test: ...`, `fix: ...`,
   `ci: ...`, `docs: ...`.
4. Abrir un PR a `develop` con `Closes #<issue>`. El pipeline corre las pruebas en el PR.
5. **Otro integrante** revisa y aprueba; al fusionar se despliega a **dev** y corren las UAT.
6. Para liberar: PR de `develop` a `main`, aprobación, y aprobación del environment `production` en el
   pipeline para desplegar a **prod**.

Cada integrante hace commits y PRs desde su propia cuenta, de modo que el historial y el tablero muestran el
trabajo de cada quien.
