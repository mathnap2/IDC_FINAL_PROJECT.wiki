# Stack tecnológico

| Capa | Tecnología | Para qué |
|---|---|---|
| Backend | **Python 3.12, Flask, Flask-SQLAlchemy** | API REST con app factory y un blueprint por recurso |
| Servidor | **Gunicorn** (puerto 8000, `--preload`) | Servidor WSGI de producción dentro del contenedor |
| Base de datos | **PostgreSQL 16** (Azure Flexible Server) | Bases `db_dev` y `db_prod`; SQLite en memoria para las pruebas |
| Frontend | **HTML, CSS y JavaScript** (sin frameworks) | Interfaz para usuarios, grupos, gastos, pagos y saldos |
| Servidor web | **nginx** (alpine) | Sirve el frontend; un script genera `config.js` con la URL de la API de cada ambiente |
| Pruebas | **pytest, pytest-cov** | Pruebas unitarias con cobertura mínima de 80 %, y pruebas UAT contra dev |
| Calidad | **flake8** | Lint en cada PR |
| Contenedores | **Docker** (multi-stage), **docker-compose** | Misma imagen en local, dev y prod |
| Registro | **Docker Hub** | `mathnap2/cuentas-claras` y `mathnap2/cuentas-claras-front` |
| CI/CD | **GitHub Actions** | Pruebas, build, push, deploy a dev y deploy a prod con aprobación |
| Nube | **Azure App Service (Linux, contenedores)** | 4 Web Apps: backend y frontend en dev y prod |
| Infraestructura como código | **Terraform** (azurerm, azuread) | Crea todos los recursos de Azure y la identidad de despliegue |
| Autenticación del pipeline | **OIDC** (credenciales federadas) | GitHub Actions entra a Azure sin contraseñas |
| APM | **Sentry** | Errores, trazas y logs del backend y del frontend |
| Métricas | **Azure Monitor** | CPU, memoria y requests del App Service Plan |
| Gestión | **GitHub Projects, Issues, Wiki** | Tablero, backlog y documentación |

## Por qué estas decisiones

- **Flask con capa de servicios:** la lógica de negocio no depende de Flask, así que se prueba directo y rápido
  con SQLite en memoria.
- **Una sola imagen por componente para dev y prod:** lo que se probó en dev es exactamente lo que llega a prod;
  solo cambian las variables de entorno.
- **Etiqueta `:sha-<commit>` en cada despliegue:** se sabe con precisión qué versión corre en cada ambiente y se
  puede regresar a una anterior.
- **OIDC en vez de contraseñas:** no existe un secreto de Azure que se pueda filtrar o que caduque.
- **Frontend sin frameworks:** el curso se enfoca en la infraestructura; una página sencilla basta para el CRUD
  y despliega en segundos.
