# Componentes y diagrama de clases

La aplicación tiene cuatro componentes con CRUD propio (**Usuario, Grupo, Gasto y Pago**) y una clase de
apoyo (**Division**) que guarda la parte de un gasto que le toca a cada participante.

## Diagrama de clases

```mermaid
classDiagram
    direction LR

    class Usuario {
        +int id
        +string nombre
        +string email
        +string password_hash
        +crear()
        +obtener()
        +listar()
        +actualizar()
        +eliminar()
        +autenticar()
    }

    class Grupo {
        +int id
        +string nombre
        +string descripcion
        +int creado_por
        +Usuario[] miembros
        +crear()
        +obtener()
        +listar()
        +actualizar()
        +eliminar()
        +agregar_miembro()
        +quitar_miembro()
    }

    class Gasto {
        +int id
        +int grupo_id
        +int pagado_por
        +string descripcion
        +decimal monto
        +date fecha
        +string tipo_division
        +crear()
        +obtener()
        +listar(grupo_id)
        +actualizar()
        +eliminar()
        +dividir_gasto()
    }

    class Division {
        +int gasto_id
        +int usuario_id
        +decimal monto
    }

    class Pago {
        +int id
        +int grupo_id
        +int de_usuario
        +int a_usuario
        +decimal monto
        +date fecha
        +crear()
        +obtener()
        +listar(grupo_id)
        +actualizar()
        +eliminar()
        +calcular_saldos()
        +simplificar_deudas()
    }

    Usuario "*" -- "*" Grupo : miembros
    Usuario "1" -- "*" Grupo : crea
    Grupo "1" *-- "*" Gasto : tiene
    Grupo "1" *-- "*" Pago : tiene
    Gasto "1" *-- "*" Division : se divide en
    Usuario "1" -- "*" Division : le corresponde
    Usuario "1" -- "*" Gasto : paga
    Usuario "1" -- "*" Pago : hace / recibe
```

`tipo_division` puede ser `iguales`, `porcentaje` o `montos`. Al eliminar un grupo se eliminan en cascada sus
gastos, divisiones y pagos.

## Reglas de negocio

Cada regla tiene al menos una prueba unitaria.

| Componente | Regla |
|---|---|
| Usuario | El email es único (duplicado → 409). Login correcto → 200; contraseña o email incorrectos → 401. La contraseña se guarda con hash. No se puede eliminar a un usuario que pertenece a un grupo. |
| Grupo | El creador queda como miembro automáticamente. No se puede agregar un miembro duplicado (409). No se puede quitar a un miembro con saldo distinto de 0, ni al creador (400). |
| Gasto | Monto > 0. Quien pagó y los participantes son miembros del grupo. `iguales`: los centavos sobrantes se reparten (100 / 3 = 33.34 + 33.33 + 33.33). `porcentaje`: suman 100. `montos`: suman el total. |
| Pago | Monto > 0 con máximo 2 decimales. No se puede pagar a uno mismo. Quien paga y quien recibe son miembros del grupo. |
| Saldos | saldo = lo que pagó en gastos − su parte de los gastos + pagos que hizo − pagos que recibió. Positivo = le deben; negativo = debe. Los saldos de un grupo siempre suman 0. |
| Deudas simplificadas | Algoritmo voraz: quien más debe le paga a quien más le deben. Con *n* personas se generan a lo más *n − 1* transferencias. Ejemplo: A debe 100 a B y B debe 100 a C → A paga 100 a C. |

## Organización del código (backend)

```
app/
├── __init__.py      create_app(): configuración, blueprints, manejo de errores, /health
├── config.py        DevConfig, TestConfig (SQLite en memoria), ProdConfig
├── errores.py       DatosInvalidos 400, NoAutorizado 401, NoEncontrado 404, Duplicado 409
├── monitoreo.py     Inicialización de Sentry
├── models/          Usuario, Grupo (+ grupo_miembros), Gasto + Division, Pago
├── services/        Lógica de negocio sin Flask (fácil de probar)
└── routes/          Un blueprint por recurso: solo leen la entrada y llaman al servicio
tests/               Pruebas unitarias (pytest + cobertura)
uat/                 Pruebas de aceptación contra el ambiente dev
```

Los servicios lanzan errores de `app/errores.py` y la aplicación los convierte en `{"error": "mensaje"}` con
el código HTTP correspondiente. El dinero se maneja con `Decimal` y columnas `Numeric(10, 2)`, nunca `float`.
