

## 📋 Información General
- **Servicio**: `vendedores-service`
- **Base URL**: `http://localhost:8001/v1`
- **Formato**: JSON (requests/responses)
- **Autenticación**: No implementada (pendiente)
- **Dependencias**: PostgreSQL 16
- **Convenciones**:
  - **DB**: `snake_case`
  - **API/JSON**: `camelCase`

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
  "nombre": "pr",
  "apellidos": "ueba",
  "correo": "tttt@example.com",
  "telefono": "32165498798",
  "zona": "Colombia",
  "telefono": "6012345578"
}

```
**201 Created** → `Vendedor`

#### Listar vendedores
```http
GET /vendedores?zona={zona}&estado={activo|inactivo}&page={1..n}&size={1..100}
```
**200 OK** → `PagedVendedor`

#### Obtener vendedor
```http
GET /vendedores/{vendedorId}
```
**200 OK** → `Vendedor` | **404**

#### Actualizar vendedor (parcial)
```http
PATCH /vendedores/{vendedorId}
Content-Type: application/json
```
**Body (ejemplo)**
```json
{ "nombre": "Ana M. Gomez", "zona": "Centro" }
```
**200 OK** → `Vendedor` | **400** | **404** | **409**

---

### Planes de Venta

#### Upsert plan (vendedorId + periodo)
```http
POST /planes-venta
Content-Type: application/json
```
**Body**
```json
{
  "vendedorId": "<uuid>",
  "periodo": "YYYY-MM",
  "objetivoMensual": 1500000,
  "metaUnidades": 25,
  "estado": "activo"
}
```
**201 Created** → `Plan` | **400** | **404** | **409**

#### Listar planes
```http
GET /planes-venta?vendedorId={uuid}&periodo={YYYY-MM}&page={1..n}&size={1..100}
```
**200 OK** → `PagedPlan`

---

### Asignaciones de Zona

#### Crear asignación
```http
POST /vendedores/{vendedorId}/asignaciones
Content-Type: application/json
```
**Body**
```json
{ "zona": "Occidente", "vigenteDesde": "YYYY-MM-DD", "vigenteHasta": null, "activa": true }
```
**201 Created** → `Asignacion` | **400** | **404**

#### Listar asignaciones
```http
GET /asignaciones?vendedorId={uuid}&zona={zona}&activas={true|false}&page={1..n}&size={1..100}
```
**200 OK** → `PagedAsignacion`

#### Cerrar asignación
```http
PATCH /asignaciones/{asignacionId}/cerrar
Content-Type: application/json
```
**Body (opcional)**
```json
{ "vigenteHasta": "YYYY-MM-DD" }
```
**200 OK** → `Asignacion` | **404**

---

## 🧱 Modelos de Datos (DB)

> **Convención**: tablas/columnas en `snake_case`.

### `vendedores`
| Columna              | Tipo           | Reglas                         |
|---                   |---             |---                             |
| `id`                 | uuid/string    | PK                             |
| `identificacion`     | string(30)     | **Unique**, requerido          |
| `nombre`             | string(150)    | Requerido                      |
| `zona`               | string(80)     | Opcional                       |
| `estado`             | string(20)     | `activo`/`inactivo`            |
| `fecha_creacion`     | timestamp      | default now()                  |
| `fecha_actualizacion`| timestamp      | auto on update                 |

### `planes_venta`
| Columna             | Tipo            | Reglas                                   |
|---                  |---              |---                                       |
| `id`                | uuid/string     | PK                                       |
| `vendedor_id`       | uuid/string     | FK → `vendedores(id)`                    |
| `periodo`           | char(7)         | `YYYY-MM`, requerido                     |
| `objetivo_mensual`  | numeric(14,2)   | > 0, requerido                           |
| `meta_unidades`     | int             | Opcional                                 |
| `estado`            | string(20)      | `activo`/`inactivo`                      |
| `fecha_creacion`    | timestamp       | default now()                            |
| `fecha_actualizacion`| timestamp      | auto on update                           |
**Unique:** (`vendedor_id`, `periodo`)

### `asignaciones_zona`
| Columna         | Tipo        | Reglas                             |
|---              |---          |---                                 |
| `id`            | uuid/string | PK                                 |
| `vendedor_id`   | uuid/string | FK → `vendedores(id)`              |
| `zona`          | string(80)  | Requerido                          |
| `vigente_desde` | date        | Requerido                          |
| `vigente_hasta` | date|null   | Opcional                           |
| `activa`        | boolean     | default true                       |

---

## 🧪 Validaciones
**Vendedores**
- `identificacion`: requerida, única, máx 30.
- `nombre`: requerido, máx 150.
- `estado`: `activo` | `inactivo`.
- Listado: `page ≥ 1`, `1 ≤ size ≤ 100`.

**Planes**
- `vendedorId`: UUID válido y existente.
- `periodo`: regex `^\d{4}-(0[1-9]|1[0-2])$`.
- `objetivoMensual`: numérico > 0.
- Upsert por `(vendedorId, periodo)`.

**Asignaciones**
- `zona`: requerido.
- `vigenteDesde`: `YYYY-MM-DD`.
- `activas` (query): boolean (`true/false/1/0`).

---

## ❌ Errores
| HTTP | Código (interno opcional) | Mensaje (ejemplos)                              |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Faltan campos, tipos inválidos, `periodo` mal formado |
| 404 | `NOT_FOUND`        | `vendedor no encontrado`, `asignación no encontrada` |
| 409 | `CONFLICT`         | `identificacion ya registrada`, plan duplicado       |
| 500 | `INTERNAL_ERROR`   | `internal_error`                                     |

**Payload de error (recomendado)**
```json
{ "error": "mensaje legible", "codigo": "CODIGO_INTERNO_OPCIONAL" }
```

---

## 🧰 Ejemplos (cURL / Insomnia)
```bash
# Health
curl http://localhost:8001/v1/health

# Crear vendedor
curl -X POST http://localhost:8001/v1/vendedores -H "Content-Type: application/json"   -d '{"identificacion":"CC123","nombre":"Ana Gomez","zona":"Norte","estado":"activo"}'

# Upsert plan
curl -X POST http://localhost:8001/v1/planes-venta -H "Content-Type: application/json"   -d '{"vendedorId":"<uuid>","periodo":"2025-10","objetivoMensual":1500000}'
```

---

## 📊 Métricas & Observabilidad
- **Health**: `GET /health`
- **Trazas/Métricas sugeridas**:
  - Latencia p95 por endpoint
  - Tasa 4xx/5xx
  - Conteo de upserts de plan
- **Logs**: JSON con `vendedorId`, `asignacionId`, `trace_id` (si aplica)

---

## 🚀 Despliegue
- **Contenedor**: expone puerto `8001`
- **Vars**: `DB_URL`, `SERVICE_PORT`, `APP_ENV`
- **Compose**: servicio `postgres` + `vendedores-service`
- **Migraciones**: Alembic/Flask-Migrate (`flask db upgrade` al arrancar)

---

## 🔐 Convenciones
- **DB**: `snake_case` (tablas/columnas)
- **Clases Python**: `CamelCase`
- **API/JSON**: `camelCase`
- **Rutas**: minúsculas y plurales (ej. `/vendedores`, `/planes-venta`)

---

## 🗓️ Changelog
- **v1.0.0** — Primera versión del servicio y contrato (2025-10-10T03:04:58Z).

---

## 👥 Contacto / Ownership
- **Equipo**: _TODO_
- **Canal**: _TODO_
- **Owner técnico**: _TODO_