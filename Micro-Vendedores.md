
---

# Microservicio Vendedores - Contrato API

## 📋 Información General

- **Servicio**: `vendedores-service`
- **Base URL**: `http://localhost:5007`
- **Formato**: JSON (requests/responses)
- **Autenticación**: No implementada (pendiente)
- **Dependencias**: PostgreSQL 16
- **Convenciones**:
  - **DB**: `snake_case`
  - **API/JSON**: `snake_case`

---

## 📌 Endpoints

### Health
**Verificar estado del microservicio**
```http
GET /health
```

**200 OK**
```json
{ "ok": true, "service": "vendedores", "version": "v1" }
```

---

### Vendedores

#### Crear vendedor
```http
POST /vendedores
Content-Type: application/json
```

**Body**
```json
{
  "nombre": "Juan",
  "apellidos": "Pérez García",
  "correo": "juan.perez@example.com",
  "telefono": "+57 300 123 4567",
  "zona": "Colombia",
  "estado": "activo",
  "usuario_creacion": "admin"
}
```

**201 Created** → `Vendedor`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "nombre": "Juan",
  "apellidos": "Pérez García",
  "correo": "juan.perez@example.com",
  "telefono": "+57 300 123 4567",
  "zona": "Colombia",
  "estado": "activo",
  "usuario_creacion": "admin",
  "fecha_creacion": "2025-10-25T10:30:00",
  "fecha_actualizacion": "2025-10-25T10:30:00"
}
```

#### Listar vendedores
```http
GET /vendedores?zona={zona}&estado={activo|inactivo}&page={1..n}&size={1..100}
```

**200 OK** → `PagedVendedor`
```json
{
  "items": [
    {
      "id": "uuid",
      "nombre": "Juan",
      "apellidos": "Pérez García",
      "correo": "juan.perez@example.com",
      "telefono": "+57 300 123 4567",
      "zona": "Colombia",
      "estado": "activo",
      "usuario_creacion": "admin",
      "fecha_creacion": "2025-10-25T10:30:00",
      "fecha_actualizacion": "2025-10-25T10:30:00"
    }
  ],
  "total": 1,
  "page": 1,
  "size": 10,
  "pages": 1
}
```

#### Obtener vendedor
```http
GET /vendedores/{vendedorId}
```
**200 OK** → `Vendedor` | **404 Not Found**

#### Actualizar vendedor (parcial)
```http
PATCH /vendedores/{vendedorId}
Content-Type: application/json
```

**Body (ejemplo)**
```json
{
  "nombre": "Ana M. Gomez",
  "zona": "Centro"
}
```
**200 OK** → `Vendedor` | **400 Bad Request** | **404 Not Found** | **409 Conflict**

#### Asociar cliente a vendedor
```http
PATCH /vendedores/clientes
Content-Type: application/json
```

**Body**
```json
{
  "vendedor_email": "juan.perez@example.com",
  "cliente_id": "uuid-cliente"
}
```
**200 OK** | **400 Bad Request** | **404 Not Found**

---

### Planes de Venta

#### Crear o actualizar plan (UPSERT)
```http
POST /planes-venta
Content-Type: application/json
```

**Body**
```json
{
  "nombre_plan": "Plan Q1 2025",
  "gerente_id": "uuid-gerente",
  "vendedores_ids": ["uuid-vendedor-1", "uuid-vendedor-2"],
  "periodo": "2025-01",
  "meta_ingresos": 50000.00,
  "meta_visitas": 100,
  "meta_clientes_nuevos": 20,
  "estado": "activo",
  "plan_id": "uuid-plan-opcional"
}
```

> **Nota**: `plan_id` es opcional. Si se proporciona, actualiza el plan existente (UPSERT). Si no, crea uno nuevo.
> **Relación Many-to-Many**: Un plan puede tener múltiples vendedores asociados mediante `vendedores_ids` (array de UUIDs).

**201 Created** (nuevo plan) | **200 OK** (actualizado) → `Plan`
```json
{
  "id": "uuid",
  "nombre_plan": "Plan Q1 2025",
  "gerente_id": "uuid-gerente",
  "periodo": "2025-01",
  "meta_ingresos": 50000.00,
  "meta_visitas": 100,
  "meta_clientes_nuevos": 20,
  "estado": "activo",
  "fecha_creacion": "2025-10-25T10:30:00",
  "fecha_actualizacion": "2025-10-25T10:30:00",
  "vendedores": [
    {
      "id": "uuid-vendedor-1",
      "nombre": "Juan",
      "apellidos": "Pérez",
      "correo": "juan.perez@example.com",
      "zona": "Colombia"
    },
    {
      "id": "uuid-vendedor-2",
      "nombre": "María",
      "apellidos": "González",
      "correo": "maria.gonzalez@example.com",
      "zona": "Colombia"
    }
  ],
  "operacion": "crear"
}
```

**Errores**: **400 Bad Request** | **404 Not Found** | **409 Conflict** | **500 Internal Server Error**

#### Obtener plan por ID
```http
GET /planes-venta/{planId}
```

**200 OK** → `Plan` | **404 Not Found**
```json
{
  "id": "uuid",
  "nombre_plan": "Plan Q1 2025",
  "gerente_id": "uuid-gerente",
  "periodo": "2025-01",
  "meta_ingresos": 50000.00,
  "meta_visitas": 100,
  "meta_clientes_nuevos": 20,
  "estado": "activo",
  "fecha_creacion": "2025-10-25T10:30:00",
  "fecha_actualizacion": "2025-10-25T10:30:00",
  "vendedores": [
    {
      "id": "uuid-vendedor-1",
      "nombre": "Juan",
      "apellidos": "Pérez",
      "correo": "juan.perez@example.com",
      "zona": "Colombia"
    }
  ]
}
```

#### Listar planes
```http
GET /planes-venta?vendedor_id={uuid}&periodo={YYYY-MM}&estado={activo|inactivo}&page={1..n}&size={1..100}
```

**200 OK** → `PagedPlan`
```json
{
  "items": [
    {
      "id": "uuid",
      "nombre_plan": "Plan Q1 2025",
      "gerente_id": "uuid-gerente",
      "periodo": "2025-01",
      "meta_ingresos": 50000.00,
      "meta_visitas": 100,
      "meta_clientes_nuevos": 20,
      "estado": "activo",
      "fecha_creacion": "2025-10-25T10:30:00",
      "fecha_actualizacion": "2025-10-25T10:30:00",
      "vendedores": [
        {
          "id": "uuid-vendedor",
          "nombre": "Juan",
          "apellidos": "Pérez",
          "correo": "juan.perez@example.com",
          "zona": "Colombia"
        }
      ]
    }
  ],
  "total": 1,
  "page": 1,
  "size": 10,
  "pages": 1
}
```

---

## 🧱 Modelos de Datos (DB)

> **Convención**: tablas y columnas en `snake_case`.

### `vendedores`
| Columna | Tipo | Reglas |
|---|---|---|
| `id` | string(36) | PK, UUID |
| `nombre` | string(150) | Requerido |
| `apellidos` | string(150) | Requerido |
| `correo` | string(255) | **Unique**, requerido, indexed |
| `telefono` | string(20) | Opcional |
| `zona` | string(80) | Opcional |
| `estado` | string(20) | `activo`/`inactivo`, default `activo` |
| `usuario_creacion` | string(100) | Opcional |
| `fecha_creacion` | timestamp | default now() |
| `usuario_actualizacion` | string(100) | Opcional |
| `fecha_actualizacion`| timestamp | auto on update |

### `planes_venta`
| Columna | Tipo | Reglas |
|---|---|---|
| `id` | string(36) | PK, UUID |
| `nombre_plan` | string(200) | Requerido |
| `gerente_id` | string(36) | Requerido |
| `periodo` | string(7) | `YYYY-MM`, requerido |
| `meta_ingresos` | numeric(14,2) | Requerido |
| `meta_visitas` | integer | Requerido |
| `meta_clientes_nuevos` | integer | Requerido |
| `estado` | string(20) | `activo`/`inactivo`, default `activo` |
| `fecha_creacion` | timestamp | default now() |
| `fecha_actualizacion`| timestamp | auto on update |

### `plan_vendedor` (Tabla intermedia Many-to-Many)
| Columna | Tipo | Reglas |
|---|---|---|
| `id` | string(36) | PK, UUID |
| `plan_id` | string(36) | FK → `planes_venta(id)`, ON DELETE CASCADE |
| `vendedor_id` | string(36) | FK → `vendedores(id)`, ON DELETE CASCADE |
| `fecha_asignacion`| timestamp | default now() |

**Constraint:** `UNIQUE (plan_id, vendedor_id)`

---

## 🧪 Validaciones

**Vendedores**
- `nombre`: requerido, máx 150 caracteres
- `apellidos`: requerido, máx 150 caracteres
- `correo`: requerido, único, máx 255 caracteres, formato email válido
- `telefono`: opcional, máx 20 caracteres
- `zona`: opcional, máx 80 caracteres
- `estado`: `activo` | `inactivo`
- Paginación: `page ≥ 1`, `1 ≤ size ≤ 100`

**Planes de Venta**
- `nombre_plan`: requerido, máx 200 caracteres
- `gerente_id`: UUID válido, requerido
- `vendedores_ids`: array de UUIDs válidos y existentes, al menos 1 vendedor requerido
- `periodo`: regex `^\d{4}-(0[1-9]|1[0-2])$` (formato YYYY-MM), año entre 2020-2050
- `meta_ingresos`: decimal ≥ 0
- `meta_visitas`: entero ≥ 0
- `meta_clientes_nuevos`: entero ≥ 0
- `estado`: `activo` | `inactivo`
- `plan_id`: UUID válido (opcional, usado para actualización)

---

## ❌ Errores

| HTTP | Código | Mensaje (ejemplos) |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Campos faltantes, tipos inválidos, formato `periodo` mal formado |
| 400 | `VENDEDORES_REQUERIDOS` | Se requiere al menos un vendedor en `vendedores_ids` |
| 404 | `NOT_FOUND` | `vendedor no encontrado`, `plan no encontrado` |
| 404 | `VENDEDORES_NO_ENCONTRADOS`| Uno o más vendedores en `vendedores_ids` no existen |
| 409 | `CONFLICT` | `correo ya registrado` |
| 409 | `ASOCIACION_DUPLICADA` | Ya existe una asociación entre este plan y uno de los vendedores |
| 500 | `INTERNAL_ERROR` | `Error interno del servidor` |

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

# Crear plan de venta con múltiples vendedores
curl -X POST http://localhost:5007/planes-venta \
  -H "Content-Type: application/json" \
  -d '{
    "nombre_plan": "Plan Q1 2025",
    "gerente_id": "uuid-gerente",
    "vendedores_ids": ["uuid-vendedor-1", "uuid-vendedor-2"],
    "periodo": "2025-01",
    "meta_ingresos": 50000.00,
    "meta_visitas": 100,
    "meta_clientes_nuevos": 20,
    "estado": "activo"
  }'

# Actualizar plan existente
curl -X POST http://localhost:5007/planes-venta \
  -H "Content-Type: application/json" \
  -d '{
    "plan_id": "uuid-plan-existente",
    "nombre_plan": "Plan Q1 2025 Actualizado",
    "gerente_id": "uuid-gerente",
    "vendedores_ids": ["uuid-vendedor-1", "uuid-vendedor-2", "uuid-vendedor-3"],
    "periodo": "2025-01",
    "meta_ingresos": 75000.00,
    "meta_visitas": 150,
    "meta_clientes_nuevos": 30,
    "estado": "activo"
  }'

# Listar planes de venta
curl "http://localhost:5007/planes-venta?vendedor_id=uuid&periodo=2025-01&page=1&size=10"

# Obtener plan específico
curl http://localhost:5007/planes-venta/{planId}
```

---

## 📊 Métricas & Observabilidad
- **Health**: `GET /health`
- **Trazas/Métricas sugeridas**:
  - Latencia p95 por endpoint
  - Tasa 4xx/5xx
  - Conteo de operaciones UPSERT (crear vs actualizar)
  - Número promedio de vendedores por plan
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

### v1.2.0 — 2025-10-29
- **[KAN-87]** Implementado relación Many-to-Many entre Planes y Vendedores
  - Nuevo modelo `PlanVendedor` como tabla intermedia.
  - Campo `vendedores_ids` (array) reemplaza `vendedor_id` (string único).
  - Un plan ahora puede tener múltiples vendedores asignados.
  - Se eliminó el `UNIQUE constraint` de `(vendedor_id, periodo)` en `planes_venta`.
  - Las respuestas de planes ahora incluyen un array `vendedores` con información completa.
  - El endpoint `POST /planes-venta` ahora usa un `plan_id` opcional para realizar actualizaciones (UPSERT).
  - Nuevos códigos de error: `VENDEDORES_REQUERIDOS`, `VENDEDORES_NO_ENCONTRADOS`, `ASOCIACION_DUPLICADA`.

### v1.1.0 — 2025-10-25
- **[KAN-86]** Implementado servicio de Planes de Venta con UPSERT
  - Nuevo modelo `PlanVenta` y endpoints relacionados (POST, GET, List).
  - Validaciones para periodo, metas y vendedor existente.
  - Endpoint de asociación de cliente a vendedor documentado.

### v1.0.0 — 2025-10-10
- Primera versión del servicio.
- CRUD básico de Vendedores.
- Modelo inicial de Asignaciones de Zona.

---

## 👥 Contacto / Ownership
- **Equipo**: Proyecto MediSupply
- **Repositorio**: MediSupply-backend
- **Branch**: develop