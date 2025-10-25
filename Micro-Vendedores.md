# Microservicio Vendedores - Contratos API



## 📋 Información General## 📋 Información General

- **Servicio**: `vendedores-service`- **Servicio**: `vendedores-service`

- **Base URL**: `http://localhost:5007`- **Base URL**: `http://localhost:8001/v1`

- **Formato**: JSON (requests/responses)- **Formato**: JSON (requests/responses)

- **Autenticación**: No implementada (pendiente)- **Autenticación**: No implementada (pendiente)

- **Dependencias**: PostgreSQL 16- **Dependencias**: PostgreSQL 16

- **Convenciones**:- **Convenciones**:

  - **DB**: `snake_case`  - **DB**: `snake_case`

  - **API/JSON**: `snake_case`  - **API/JSON**: `camelCase`



------



## 📌 Endpoints## 📌 Endpoints



### Health### Health

**Verificar estado del microservicio****Verificar estado del microservicio**

```http```http

GET /healthGET /health

``````

**200 OK****200 OK**

```json```json

{ "ok": true, "service": "vendedores", "version": "v1" }{ "ok": true, "service": "vendedores", "version": "v1" }

``````



------



### Vendedores### Vendedores



#### Crear vendedor#### Crear vendedor

```http```http

POST /vendedoresPOST /vendedores

Content-Type: application/jsonContent-Type: application/json

``````

**Body****Body**

```json```json

{{

  "nombre": "Juan",  "nombre": "pr",

  "apellidos": "Pérez García",  "apellidos": "ueba",

  "correo": "juan.perez@example.com",  "correo": "tttt@example.com",

  "telefono": "+57 300 123 4567",  "telefono": "32165498798",

  "zona": "Colombia",  "zona": "Colombia",

  "estado": "activo",  "telefono": "6012345578"

  "usuario_creacion": "admin"}

}

``````

**201 Created** → `Vendedor`**201 Created** → `Vendedor`

```json

{#### Listar vendedores

  "id": "550e8400-e29b-41d4-a716-446655440000",```http

  "nombre": "Juan",GET /vendedores?zona={zona}&estado={activo|inactivo}&page={1..n}&size={1..100}

  "apellidos": "Pérez García",```

  "correo": "juan.perez@example.com",**200 OK** → `PagedVendedor`

  "telefono": "+57 300 123 4567",

  "zona": "Colombia",#### Obtener vendedor

  "estado": "activo",```http

  "usuario_creacion": "admin",GET /vendedores/{vendedorId}

  "fecha_creacion": "2025-10-25T10:30:00",```

  "fecha_actualizacion": "2025-10-25T10:30:00"**200 OK** → `Vendedor` | **404**

}

```#### Actualizar vendedor (parcial)

```http

#### Listar vendedoresPATCH /vendedores/{vendedorId}

```httpContent-Type: application/json

GET /vendedores?zona={zona}&estado={activo|inactivo}&page={1..n}&size={1..100}```

```**Body (ejemplo)**

**200 OK** → `PagedVendedor````json

```json{ "nombre": "Ana M. Gomez", "zona": "Centro" }

{```

  "items": [**200 OK** → `Vendedor` | **400** | **404** | **409**

    {

      "id": "uuid",---

      "nombre": "Juan",

      "apellidos": "Pérez García",### Planes de Venta

      "correo": "juan.perez@example.com",

      "telefono": "+57 300 123 4567",#### Upsert plan (vendedorId + periodo)

      "zona": "Colombia",```http

      "estado": "activo",POST /planes-venta

      "usuario_creacion": "admin",Content-Type: application/json

      "fecha_creacion": "2025-10-25T10:30:00",```

      "fecha_actualizacion": "2025-10-25T10:30:00"**Body**

    }```json

  ],{

  "total": 1,  "vendedorId": "<uuid>",

  "page": 1,  "periodo": "YYYY-MM",

  "size": 10,  "objetivoMensual": 1500000,

  "pages": 1  "metaUnidades": 25,

}  "estado": "activo"

```}

```

#### Obtener vendedor**201 Created** → `Plan` | **400** | **404** | **409**

```http

GET /vendedores/{vendedorId}#### Listar planes

``````http

**200 OK** → `Vendedor` | **404**GET /planes-venta?vendedorId={uuid}&periodo={YYYY-MM}&page={1..n}&size={1..100}

```

#### Actualizar vendedor (parcial)**200 OK** → `PagedPlan`

```http

PATCH /vendedores/{vendedorId}---

Content-Type: application/json

```### Asignaciones de Zona

**Body (ejemplo)**

```json#### Crear asignación

{```http

  "nombre": "Ana M. Gomez",POST /vendedores/{vendedorId}/asignaciones

  "zona": "Centro"Content-Type: application/json

}```

```**Body**

**200 OK** → `Vendedor` | **400** | **404** | **409**```json

{ "zona": "Occidente", "vigenteDesde": "YYYY-MM-DD", "vigenteHasta": null, "activa": true }

#### Asociar cliente a vendedor```

```http**201 Created** → `Asignacion` | **400** | **404**

PATCH /vendedores/clientes

Content-Type: application/json#### Listar asignaciones

``````http

**Body**GET /asignaciones?vendedorId={uuid}&zona={zona}&activas={true|false}&page={1..n}&size={1..100}

```json```

{**200 OK** → `PagedAsignacion`

  "vendedor_email": "juan.perez@example.com",

  "cliente_id": "uuid-cliente"#### Cerrar asignación

}```http

```PATCH /asignaciones/{asignacionId}/cerrar

**200 OK** | **400** | **404**Content-Type: application/json

```

---**Body (opcional)**

```json

### Planes de Venta{ "vigenteHasta": "YYYY-MM-DD" }

```

#### Crear o actualizar plan (UPSERT)**200 OK** → `Asignacion` | **404**

```http

POST /planes-venta---

Content-Type: application/json

```## 🧱 Modelos de Datos (DB)

**Body**

```json> **Convención**: tablas/columnas en `snake_case`.

{

  "nombre_plan": "Plan Q1 2025",### `vendedores`

  "gerente_id": "uuid-gerente",| Columna              | Tipo           | Reglas                         |

  "vendedor_id": "uuid-vendedor",|---                   |---             |---                             |

  "periodo": "2025-01",| `id`                 | uuid/string    | PK                             |

  "meta_ingresos": 50000.00,| `identificacion`     | string(30)     | **Unique**, requerido          |

  "meta_visitas": 100,| `nombre`             | string(150)    | Requerido                      |

  "meta_clientes_nuevos": 20,| `zona`               | string(80)     | Opcional                       |

  "estado": "activo"| `estado`             | string(20)     | `activo`/`inactivo`            |

}| `fecha_creacion`     | timestamp      | default now()                  |

```| `fecha_actualizacion`| timestamp      | auto on update                 |

**201 Created** (nuevo plan) | **200 OK** (actualizado)

```json### `planes_venta`

{| Columna             | Tipo            | Reglas                                   |

  "id": "uuid",|---                  |---              |---                                       |

  "nombre_plan": "Plan Q1 2025",| `id`                | uuid/string     | PK                                       |

  "gerente_id": "uuid-gerente",| `vendedor_id`       | uuid/string     | FK → `vendedores(id)`                    |

  "vendedor_id": "uuid-vendedor",| `periodo`           | char(7)         | `YYYY-MM`, requerido                     |

  "periodo": "2025-01",| `objetivo_mensual`  | numeric(14,2)   | > 0, requerido                           |

  "meta_ingresos": 50000.00,| `meta_unidades`     | int             | Opcional                                 |

  "meta_visitas": 100,| `estado`            | string(20)      | `activo`/`inactivo`                      |

  "meta_clientes_nuevos": 20,| `fecha_creacion`    | timestamp       | default now()                            |

  "estado": "activo",| `fecha_actualizacion`| timestamp      | auto on update                           |

  "fecha_creacion": "2025-10-25T10:30:00",**Unique:** (`vendedor_id`, `periodo`)

  "fecha_actualizacion": "2025-10-25T10:30:00",

  "operacion": "crear"### `asignaciones_zona`

}| Columna         | Tipo        | Reglas                             |

```|---              |---          |---                                 |

| `id`            | uuid/string | PK                                 |

**Errores**: **400** | **404** | **409** | **500**| `vendedor_id`   | uuid/string | FK → `vendedores(id)`              |

| `zona`          | string(80)  | Requerido                          |

#### Obtener plan por ID| `vigente_desde` | date        | Requerido                          |

```http| `vigente_hasta` | date|null   | Opcional                           |

GET /planes-venta/{planId}| `activa`        | boolean     | default true                       |

```

**200 OK** → `Plan` | **404**---



#### Listar planes## 🧪 Validaciones

```http**Vendedores**

GET /planes-venta?vendedor_id={uuid}&periodo={YYYY-MM}&estado={activo|inactivo}&page={1..n}&size={1..100}- `identificacion`: requerida, única, máx 30.

```- `nombre`: requerido, máx 150.

**200 OK** → `PagedPlan`- `estado`: `activo` | `inactivo`.

```json- Listado: `page ≥ 1`, `1 ≤ size ≤ 100`.

{

  "items": [**Planes**

    {- `vendedorId`: UUID válido y existente.

      "id": "uuid",- `periodo`: regex `^\d{4}-(0[1-9]|1[0-2])$`.

      "nombre_plan": "Plan Q1 2025",- `objetivoMensual`: numérico > 0.

      "gerente_id": "uuid-gerente",- Upsert por `(vendedorId, periodo)`.

      "vendedor_id": "uuid-vendedor",

      "periodo": "2025-01",**Asignaciones**

      "meta_ingresos": 50000.00,- `zona`: requerido.

      "meta_visitas": 100,- `vigenteDesde`: `YYYY-MM-DD`.

      "meta_clientes_nuevos": 20,- `activas` (query): boolean (`true/false/1/0`).

      "estado": "activo",

      "fecha_creacion": "2025-10-25T10:30:00",---

      "fecha_actualizacion": "2025-10-25T10:30:00"

    }## ❌ Errores

  ],| HTTP | Código (interno opcional) | Mensaje (ejemplos)                              |

  "total": 1,|---|---|---|

  "page": 1,| 400 | `VALIDATION_ERROR` | Faltan campos, tipos inválidos, `periodo` mal formado |

  "size": 10,| 404 | `NOT_FOUND`        | `vendedor no encontrado`, `asignación no encontrada` |

  "pages": 1| 409 | `CONFLICT`         | `identificacion ya registrada`, plan duplicado       |

}| 500 | `INTERNAL_ERROR`   | `internal_error`                                     |

```

**Payload de error (recomendado)**

---```json

{ "error": "mensaje legible", "codigo": "CODIGO_INTERNO_OPCIONAL" }

## 🧱 Modelos de Datos (DB)```



> **Convención**: tablas/columnas en `snake_case`.---



### `vendedores`## 🧰 Ejemplos (cURL / Insomnia)

| Columna              | Tipo           | Reglas                         |```bash

|---                   |---             |---                             |# Health

| `id`                 | string(36)     | PK, UUID                       |curl http://localhost:8001/v1/health

| `nombre`             | string(150)    | Requerido                      |

| `apellidos`          | string(150)    | Requerido                      |# Crear vendedor

| `correo`             | string(255)    | **Unique**, requerido, indexed |curl -X POST http://localhost:8001/v1/vendedores -H "Content-Type: application/json"   -d '{"identificacion":"CC123","nombre":"Ana Gomez","zona":"Norte","estado":"activo"}'

| `telefono`           | string(20)     | Opcional                       |

| `zona`               | string(80)     | Opcional                       |# Upsert plan

| `estado`             | string(20)     | `activo`/`inactivo`, default `activo` |curl -X POST http://localhost:8001/v1/planes-venta -H "Content-Type: application/json"   -d '{"vendedorId":"<uuid>","periodo":"2025-10","objetivoMensual":1500000}'

| `usuario_creacion`   | string(100)    | Opcional                       |```

| `fecha_creacion`     | timestamp      | default now()                  |

| `usuario_actualizacion` | string(100) | Opcional                       |---

| `fecha_actualizacion`| timestamp      | auto on update                 |

## 📊 Métricas & Observabilidad

### `planes_venta`- **Health**: `GET /health`

| Columna                | Tipo            | Reglas                                   |- **Trazas/Métricas sugeridas**:

|---                     |---              |---                                       |  - Latencia p95 por endpoint

| `id`                   | string(36)      | PK, UUID                                 |  - Tasa 4xx/5xx

| `nombre_plan`          | string(200)     | Requerido                                |  - Conteo de upserts de plan

| `gerente_id`           | string(36)      | Requerido                                |- **Logs**: JSON con `vendedorId`, `asignacionId`, `trace_id` (si aplica)

| `vendedor_id`          | string(36)      | FK → `vendedores(id)`, CASCADE           |

| `periodo`              | string(7)       | `YYYY-MM`, requerido                     |---

| `meta_ingresos`        | numeric(14,2)   | Requerido                                |

| `meta_visitas`         | integer         | Requerido                                |## 🚀 Despliegue

| `meta_clientes_nuevos` | integer         | Requerido                                |- **Contenedor**: expone puerto `8001`

| `estado`               | string(20)      | `activo`/`inactivo`, default `activo`    |- **Vars**: `DB_URL`, `SERVICE_PORT`, `APP_ENV`

| `fecha_creacion`       | timestamp       | default now()                            |- **Compose**: servicio `postgres` + `vendedores-service`

| `fecha_actualizacion`  | timestamp       | auto on update                           |- **Migraciones**: Alembic/Flask-Migrate (`flask db upgrade` al arrancar)



**Unique:** (`vendedor_id`, `periodo`)---



### `asignaciones_zona`## 🔐 Convenciones

| Columna         | Tipo        | Reglas                             |- **DB**: `snake_case` (tablas/columnas)

|---              |---          |---                                 |- **Clases Python**: `CamelCase`

| `id`            | string(36)  | PK, UUID                           |- **API/JSON**: `camelCase`

| `vendedor_id`   | string(36)  | FK → `vendedores(id)`, CASCADE     |- **Rutas**: minúsculas y plurales (ej. `/vendedores`, `/planes-venta`)

| `zona`          | string(80)  | Requerido                          |

| `vigente_desde` | date        | Requerido                          |---

| `vigente_hasta` | date|null   | Opcional                           |

| `activa`        | boolean     | default true                       |## 🗓️ Changelog

- **v1.0.0** — Primera versión del servicio y contrato (2025-10-10T03:04:58Z).

---

---

## 🧪 Validaciones

## 👥 Contacto / Ownership

**Vendedores**- **Equipo**: _TODO_

- `nombre`: requerido, máx 150 caracteres- **Canal**: _TODO_

- `apellidos`: requerido, máx 150 caracteres- **Owner técnico**: _TODO_
- `correo`: requerido, único, máx 255 caracteres, formato email válido
- `telefono`: opcional, máx 20 caracteres
- `zona`: opcional, máx 80 caracteres
- `estado`: `activo` | `inactivo`
- Paginación: `page ≥ 1`, `1 ≤ size ≤ 100`

**Planes de Venta**
- `nombre_plan`: requerido, máx 200 caracteres
- `gerente_id`: UUID válido, requerido
- `vendedor_id`: UUID válido y existente en tabla vendedores
- `periodo`: regex `^\d{4}-(0[1-9]|1[0-2])$` (formato YYYY-MM)
- `meta_ingresos`: decimal ≥ 0
- `meta_visitas`: entero ≥ 0
- `meta_clientes_nuevos`: entero ≥ 0
- `estado`: `activo` | `inactivo`
- UPSERT basado en unique constraint `(vendedor_id, periodo)`

**Asignaciones**
- `zona`: requerido, máx 80 caracteres
- `vigente_desde`: formato `YYYY-MM-DD`
- `vigente_hasta`: formato `YYYY-MM-DD` o null
- `activa`: boolean

---

## ❌ Errores

| HTTP | Código              | Mensaje (ejemplos)                                        |
|------|---------------------|-----------------------------------------------------------|
| 400  | `VALIDATION_ERROR`  | Campos faltantes, tipos inválidos, formato `periodo` mal formado, valores negativos |
| 404  | `NOT_FOUND`         | `vendedor no encontrado`, `plan no encontrado`            |
| 409  | `CONFLICT`          | `correo ya registrado`, `plan duplicado para vendedor y periodo` |
| 500  | `INTERNAL_ERROR`    | `Error interno del servidor`                              |

**Payload de error**
```json
{
  "error": "mensaje legible",
  "codigo": "CODIGO_INTERNO"
}
```

---

## 🧰 Ejemplos (cURL)

```bash
# Health check
curl http://localhost:5007/health

# Crear vendedor
curl -X POST http://localhost:5007/vendedores \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Juan",
    "apellidos": "Pérez García",
    "correo": "juan.perez@example.com",
    "telefono": "+57 300 123 4567",
    "zona": "Colombia",
    "estado": "activo"
  }'

# Listar vendedores
curl "http://localhost:5007/vendedores?zona=Colombia&estado=activo&page=1&size=10"

# Crear plan de venta (UPSERT)
curl -X POST http://localhost:5007/planes-venta \
  -H "Content-Type: application/json" \
  -d '{
    "nombre_plan": "Plan Q1 2025",
    "gerente_id": "uuid-gerente",
    "vendedor_id": "uuid-vendedor",
    "periodo": "2025-01",
    "meta_ingresos": 50000.00,
    "meta_visitas": 100,
    "meta_clientes_nuevos": 20,
    "estado": "activo"
  }'

# Listar planes de venta
curl "http://localhost:5007/planes-venta?vendedor_id=uuid&periodo=2025-01&page=1&size=10"

# Obtener plan específico
curl http://localhost:5007/planes-venta/{planId}

# Asociar cliente a vendedor
curl -X PATCH http://localhost:5007/vendedores/clientes \
  -H "Content-Type: application/json" \
  -d '{
    "vendedor_email": "juan.perez@example.com",
    "cliente_id": "uuid-cliente"
  }'
```

---

## 📊 Métricas & Observabilidad
- **Health**: `GET /health`
- **Trazas/Métricas sugeridas**:
  - Latencia p95 por endpoint
  - Tasa 4xx/5xx
  - Conteo de operaciones UPSERT (crear vs actualizar)
  - Tasa de conflictos en planes de venta
- **Logs**: JSON con `vendedor_id`, `plan_id`, `trace_id` (si aplica)

---

## 🚀 Despliegue
- **Contenedor**: expone puerto `5007`
- **Vars de entorno**: 
  - `DB_URL`: URL de conexión a PostgreSQL
  - `SERVICE_PORT`: Puerto del servicio (default: 5007)
  - `APP_ENV`: Ambiente (development/production)
- **Compose**: servicio `postgres` + `vendedores-service`
- **Migraciones**: Flask-Migrate (`flask db upgrade` al arrancar)

---

## 🔐 Convenciones
- **DB**: `snake_case` (tablas/columnas)
- **Clases Python**: `PascalCase`
- **API/JSON**: `snake_case`
- **Rutas**: minúsculas y plurales (`/vendedores`, `/planes-venta`)

---

## 🗓️ Changelog

### v1.1.0 — 2025-10-25
- **[KAN-86]** Implementado servicio de Planes de Venta con UPSERT
  - Modelo `PlanVenta` con campos: nombre_plan, gerente_id, vendedor_id, periodo, metas (ingresos, visitas, clientes nuevos)
  - Endpoints: POST (UPSERT), GET por ID, GET lista con filtros
  - Validaciones: periodo (YYYY-MM), valores no negativos, vendedor existente
  - Unique constraint en (vendedor_id, periodo)
- Actualizado contrato para reflejar estructura actual de campos
- Endpoint de asociación de cliente a vendedor documentado

### v2.0.0 — 2025-10-10
- Primera versión del servicio
- CRUD de vendedores
- Modelo de asignaciones de zona

---

## 👥 Contacto / Ownership
- **Equipo**: Proyecto MediSupply
- **Repositorio**: MediSupply-backend
