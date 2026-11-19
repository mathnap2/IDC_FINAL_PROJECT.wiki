# API

Base: `https://app-cc-api-<dev|prod>-4yzr.azurewebsites.net`

- Respuestas en JSON: el recurso como objeto o una lista de objetos.
- Dinero como texto con 2 decimales (`"33.34"`); fechas `AAAA-MM-DD`.
- Errores: `{"error": "mensaje"}` con 400 (datos inválidos o regla de negocio), 401 (login incorrecto),
  404 (no existe) o 409 (duplicado). Creación exitosa → 201.

| Método | Ruta | Operación | Cuerpo |
|---|---|---|---|
| GET | `/health` | Health check | — |
| POST | `/api/usuarios` | Crear usuario | `{nombre, email, password}` |
| GET | `/api/usuarios` | Listar usuarios | — |
| GET / PUT / DELETE | `/api/usuarios/<id>` | Obtener / actualizar / eliminar | `{nombre?, email?, password?}` |
| POST | `/api/auth/login` | Autenticar | `{email, password}` |
| POST | `/api/grupos` | Crear grupo | `{nombre, descripcion?, creado_por}` |
| GET | `/api/grupos` | Listar grupos | — |
| GET / PUT / DELETE | `/api/grupos/<id>` | Obtener / actualizar / eliminar | `{nombre?, descripcion?}` |
| POST / DELETE | `/api/grupos/<id>/miembros/<usuario_id>` | Agregar / quitar miembro | — |
| POST | `/api/grupos/<id>/gastos` | Registrar y dividir gasto | `{descripcion, monto, pagado_por, tipo_division, participantes: [{usuario_id, valor}]}` |
| GET | `/api/grupos/<id>/gastos` | Listar gastos del grupo | — |
| GET / PUT / DELETE | `/api/gastos/<id>` | Obtener / actualizar / eliminar gasto | — |
| POST | `/api/grupos/<id>/pagos` | Registrar pago | `{de_usuario, a_usuario, monto, fecha?}` |
| GET | `/api/grupos/<id>/pagos` | Listar pagos del grupo | — |
| GET / PUT / DELETE | `/api/pagos/<id>` | Obtener / actualizar / eliminar pago | — |
| GET | `/api/grupos/<id>/saldos` | Saldos de los miembros | → `[{usuario_id, nombre, saldo}]` |
| GET | `/api/grupos/<id>/deudas-simplificadas` | Transferencias mínimas | → `[{de_usuario, a_usuario, monto}]` |

En `participantes`, `valor` es el porcentaje (`porcentaje`) o el monto (`montos`) de cada participante; con
`iguales` se ignora.
