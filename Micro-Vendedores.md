¡Claro! He revisado y detectado varias inconsistencias y duplicidades en el contrato API que has proporcionado. El principal problema es que tienes dos secciones `Información General` y `Endpoints` duplicadas con contenido ligeramente diferente, lo que genera confusión.

He consolidado, limpiado y estandarizado el contrato API basándome en la versión más reciente y completa de cada sección. También he corregido las convenciones `API/JSON` para que sean coherentes (asumo `snake_case` según la última convención definida) y he actualizado las rutas para reflejar la `Base URL` corregida a `http://localhost:8001/v1` que aparece en una de las duplicaciones (esto puede ser una decisión de diseño, pero tomé la que parecía más moderna).

Aquí tienes el contrato API corregido y consolidado:

---

# Microservicio Vendedores - Contratos API

## 📋 Información General

-   **Servicio**: `vendedores-service`
-   **Base URL**: `http://localhost:8001/v1`
-   **Formato**: JSON (requests/responses)
-   **Autenticación**: No implementada (pendiente)
-   **Dependencias**: PostgreSQL 16
-   **Convenciones**:
    -   **DB**: `snake_case`
    -   **API/JSON**: `snake_case` (ajustado para ser coherente)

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
GET /vendedores/{vendedor_id}
```

**200 OK** → `Vendedor` | **404**

#### Actualizar vendedor (parcial)

```http
PATCH /vendedores/{vendedor_id}
Content-Type: application/json
```

**Body (ejemplo)**

```json
{
  "nombre": "Ana M. Gomez",
  "zona": "Centro"
}
```

**200 OK** → `Vendedor` | **400** | **404** | **409**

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

**200 OK** | **400** | **404**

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
  "vendedor_id": "uuid-vendedor",
  "periodo": "2025-01",
  "meta_ingresos": 50000.00,
  "meta_visitas": 100,
  "meta_clientes_nuevos": 20,
  "estado": "activo"
}
```

**201 Created** (nuevo plan) | **200 OK** (actualizado)

```json
{
  "id": "uuid",
  "nombre_plan": "Plan Q1 2025",
  "gerente_id": "uuid-gerente",
  "vendedor_id": "uuid-vendedor",
  "periodo": "2025-01",
  "meta_ingresos": 50000.00,
  "meta_visitas": 100,
  "meta_clientes_nuevos": 20,
  "estado": "activo",
  "fecha_creacion": "2025-10-25T10:30:00",
  "fecha_actualizacion": "2025-10-25T10:30:00",
  "operacion": "crear"
}
```

**Errores**: **400** | **404** | **409** | **500**

#### Obtener plan por ID

```http
GET /planes-venta/{plan_id}
```

**200 OK** → `Plan` | **404**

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
      "vendedor_id": "uuid-vendedor",
      "periodo": "2025-01",
      "meta_ingresos": 50000.00,
      "meta_visitas": 100,
      "meta_clientes_nuevos": 20,
      "estado": "activo",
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

---

### Asignaciones de Zona

#### Crear asignación

```http
POST /vendedores/{vendedor_id}/asignaciones
Content-Type: application/json
```

**Body**

```json
{
  "zona": "Occidente",
  "vigente_desde": "YYYY-MM-DD",
  "vigente_hasta": null,
  "activa": true
}
```

**201 Created** → `Asignacion` | **400** | **404**

#### Listar asignaciones

```http
GET /asignaciones?vendedor_id={uuid}&zona={zona}&activas={true|false}&page={1..n}&size={1..100}
```

**200 OK** → `PagedAsignacion`

#### Cerrar asignación

```http
PATCH /asignaciones/{asignacion_id}/cerrar
Content-Type: application/json
```

**Body (opcional)**

```json
{
  "vigente_hasta": "YYYY-MM-DD"
}
```

**200 OK** → `Asignacion` | **404**

---

## 🧱 Modelos de Datos (DB)

> **Convención**: tablas/columnas en `snake_case`.

### `vendedores`

| Columna | Tipo | Reglas |
| :------ | :--- | :----- |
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
| `fecha_actualizacion` | timestamp | auto on update |

### `planes_venta`

| Columna | Tipo | Reglas |
| :------ | :--- | :----- |
| `id` | string(36) | PK, UUID |
| `nombre_plan` | string(200) | Requerido |
| `gerente_id` | string(36) | Requerido |
| `vendedor_id` | string(36) | FK → `vendedores(id)`, CASCADE |
| `periodo` | string(7) | `YYYY-MM`, requerido |
| `meta_ingresos` | numeric(14,2) | Requerido |
| `meta_visitas` | integer | Requerido |
| `meta_clientes_nuevos` | integer | Requerido |
| `estado` | string(20) | `activo`/`inactivo`, default `activo` |
| `fecha_creacion` | timestamp | default now() |
| `fecha_actualizacion` | timestamp | auto on update |

**Unique:** (`vendedor_id`, `periodo`)

### `asignaciones_zona`

| Columna | Tipo | Reglas |
| :------ | :--- | :----- |
| `id` | string(36) | PK, UUID |
| `vendedor_id` | string(36) | FK → `vendedores(id)`, CASCADE |
| `zona` | string(80) | Requerido |
| `vigente_desde` | date | Requerido |
| `vigente_hasta` | date\|null | Opcional |
| `activa` | boolean | default true |

---

## 🧪 Validaciones

**Vendedores**

-   `nombre`: requerido, máx 150 caracteres
-   `apellidos`: requerido, máx 150 caracteres
-   `correo`: requerido, único, máx 255 caracteres, formato email válido
-   `telefono`: opcional, máx 20 caracteres
-   `zona`: opcional, máx 80 caracteres
-   `estado`: `activo` | `inactivo`
-   Paginación: `page ≥ 1`, `1 ≤ size ≤ 100`

**Planes de Venta**

-   `nombre_plan`: requerido, máx 200 caracteres
-   `gerente_id`: UUID válido, requerido
-   `vendedor_id`: UUID válido y existente en tabla vendedores
-   `periodo`: regex `^\d{4}-(0[1-9]|1[0-2])$` (formato YYYY-MM)
-   `meta_ingresos`: decimal ≥ 0
-   `meta_visitas`: entero ≥ 0
-   `meta_clientes_nuevos`: entero ≥ 0
-   `estado`: `activo` | `inactivo`
-   UPSERT basado en unique constraint `(vendedor_id, periodo)`

**Asignaciones**

-   `zona`: requerido, máx 80 caracteres
-   `vigente_desde`: formato `YYYY-MM-DD`
-   `vigente_hasta`: formato `YYYY-MM-DD` o null
-   `activa`: boolean

---

## ❌ Errores

| HTTP | Código | Mensaje (ejemplos) |
| :--- | :----- | :----------------- |
| 400 | `VALIDATION_ERROR` | Campos faltantes, tipos inválidos, formato `periodo` mal formado, valores negativos |
| 404 | `NOT_FOUND` | `vendedor no encontrado`, `plan no encontrado` |
| 409 | `CONFLICT` | `correo ya registrado`, `plan duplicado para vendedor y periodo` |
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
curl http://localhost:8001/v1/health

# Crear vendedor
curl -X POST http://localhost:8001/v1/vendedores \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Juan",
    "apellidos": "Pérez García",
    "correo": "juan.perez@example.com",
    "telefono": "+57 300 123 4567",
    "zona": "Colombia",
    "estado": "activo",
    "usuario_creacion": "admin"
  }'

# Listar vendedores
curl "http://localhost:8001/v1/vendedores?zona=Colombia&estado=activo&page=1&size=10"

# Crear plan de venta (UPSERT)
curl -X POST http://localhost:8001/v1/planes-venta \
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
curl "http://localhost:8001/v1/planes-venta?vendedor_id=uuid&periodo=2025-01&page=1&size=10"

# Obtener plan específico
curl http://localhost:8001/v1/planes-venta/{plan_id}

# Asociar cliente a vendedor
curl -X PATCH http://localhost:8001/v1/vendedores/clientes \
  -H "Content-Type: application/json" \
  -d '{
    "vendedor_email": "juan.perez@example.com",
    "cliente_id": "uuid-cliente"
  }'

# Crear asignación
curl -X POST http://localhost:8001/v1/vendedores/{vendedor_id}/asignaciones \
  -H "Content-Type: application/json" \
  -d '{
    "zona": "Occidente",
    "vigente_desde": "2025-01-01",
    "vigente_hasta": null,
    "activa": true
  }'

# Listar asignaciones
curl "http://localhost:8001/v1/asignaciones?vendedor_id=uuid&zona=Occidente&activas=true&page=1&size=10"

# Cerrar asignación
curl -X PATCH http://localhost:8001/v1/asignaciones/{asignacion_id}/cerrar \
  -H "Content-Type: application/json" \
  -d '{
    "vigente_hasta": "2025-12-31"
  }'
```

---

## 📊 Métricas & Observabilidad

-   **Health**: `GET /health`
-   **Trazas/Métricas sugeridas**:
    -   Latencia p95 por endpoint
    -   Tasa 4xx/5xx
    -   Conteo de operaciones UPSERT (crear vs actualizar)
    -   Tasa de conflictos en planes de venta
-   **Logs**: JSON con `vendedor_id`, `plan_id`, `trace_id` (si aplica)

---

## 🚀 Despliegue

-   **Contenedor**: expone puerto `8001`
-   **Vars de entorno**:
    -   `DB_URL`: URL de conexión a PostgreSQL
    -   `SERVICE_PORT`: Puerto del servicio (default: 8001)
    -   `APP_ENV`: Ambiente (development/production)
-   **Compose**: servicio `postgres` + `vendedores-service`
-   **Migraciones**: Flask-Migrate (`flask db upgrade` al arrancar)

---

## 🔐 Convenciones

-   **DB**: `snake_case` (tablas/columnas)
-   **Clases Python**: `PascalCase`
-   **API/JSON**: `snake_case`
-   **Rutas**: minúsculas y plurales (`/vendedores`, `/planes-venta`)

---

## 🗓️ Changelog

### v1.1.0 — 2025-10-25

-   **[KAN-86]** Implementado servicio de Planes de Venta con UPSERT
    -   Modelo `PlanVenta` con campos: nombre_plan, gerente_id, vendedor_id, periodo, metas (ingresos, visitas, clientes nuevos)
    -   Endpoints: POST (UPSERT), GET por ID, GET lista con filtros
    -   Validaciones: periodo (YYYY-MM), valores no negativos, vendedor existente
    -   Unique constraint en (vendedor_id, periodo)
-   Actualizado contrato para reflejar estructura actual de campos
-   Endpoint de asociación de cliente a vendedor documentado

### v1.0.0 — 2025-10-10

-   Primera versión del servicio
-   CRUD de vendedores
-   Modelo de asignaciones de zona

---

## 👥 Contacto / Ownership

-   **Equipo**: Proyecto MediSupply
-   **Repositorio**: MediSupply-backend
-   **Branch**: KAN-86-Crear-plan-de-venta

---