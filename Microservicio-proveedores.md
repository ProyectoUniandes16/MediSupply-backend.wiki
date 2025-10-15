
## 📋 Información General

- **Base URL**: `http://localhost:5000/api/proveedores`
- **Formato**: JSON para respuestas / `multipart/form-data` para uploads
- **Autenticación**: No implementada (pendiente)

---

## 📌 Endpoints Disponibles

### 1. Health Check

**Verificar estado del microservicio**

```http
GET /api/proveedores/health
```

#### Respuesta Exitosa (200)
```json
{
  "estado": "activo",
  "servicio": "Proveedores Microservice", 
  "timestamp": "2024-10-07 15:30:45"
}
```

---

### 2. Registrar Proveedor

**Registrar un nuevo proveedor con certificaciones**

```http
POST /api/proveedores/
Content-Type: multipart/form-data
```

#### Parámetros de Entrada

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `nombre` | string | ✅ | Nombre del proveedor |
| `nit` | string | ✅ | NIT único (9-10 dígitos) |
| `pais` | string | ✅ | País de origen |
| `direccion` | string | ✅ | Dirección completa |
| `nombre_contacto` | string | ✅ | Nombre del contacto |
| `email` | string | ✅ | Email válido |
| `telefono` | string | ✅ | Teléfono (min 7 dígitos) |
| `certificaciones` | file | ✅ | Archivos PDF/JPG/PNG (max 5MB) |

#### Ejemplo de Request (cURL)

```bash
curl -X POST http://localhost:5000/api/proveedores/ \
  -F "nombre=Farmacéutica ABC S.A.S" \
  -F "nit=8001234567" \
  -F "pais=Colombia" \
  -F "direccion=Calle 123 #45-67, Bogotá" \
  -F "nombre_contacto=María González" \
  -F "email=contacto@farmaceuticaabc.com" \
  -F "telefono=+57 1 555 0123" \
  -F "certificaciones=@certificacion_sanitaria.pdf"
```

#### Respuestas

##### ✅ Registro Exitoso (201)
```json
{
  "mensaje": "Proveedor registrado exitosamente",
  "estado": "confirmado",
  "proveedor": {
    "id": 1,
    "nombre": "Farmacéutica ABC S.A.S",
    "nit": "8001234567",
    "pais": "Colombia",
    "direccion": "Calle 123 #45-67, Bogotá",
    "nombre_contacto": "María González",
    "email": "contacto@farmaceuticaabc.com", 
    "telefono": "+57 1 555 0123",
    "estado": "Activo",
    "fecha_registro": "2024-10-07T15:30:45.123Z",
    "certificaciones": [
      {
        "id": 1,
        "nombre_archivo": "certificacion_sanitaria.pdf",
        "tipo_certificacion": "sanitaria",
        "tamaño_archivo": 1048576,
        "fecha_subida": "2024-10-07T15:30:45.123Z"
      }
    ]
  }
}
```

---

## ❌ Códigos de Error

### 400 - Bad Request

#### Campos Obligatorios Faltantes
```json
{
  "error": "Faltan campos obligatorios: nombre, nit",
  "codigo": "CAMPOS_FALTANTES",
  "campos_requeridos": ["nombre", "nit", "pais", "direccion", "nombre_contacto", "email", "telefono"]
}
```

#### Formato de NIT Inválido
```json
{
  "error": "El NIT debe tener entre 9 y 10 dígitos y contener solo números",
  "codigo": "NIT_FORMATO_INVALIDO",
  "valor_recibido": "INVALID123"
}
```

#### Email Inválido
```json
{
  "error": "El formato del email no es válido",
  "codigo": "EMAIL_FORMATO_INVALIDO",
  "valor_recibido": "email-invalido"
}
```

#### Teléfono Inválido
```json
{
  "error": "El formato del teléfono no es válido",
  "codigo": "TELEFONO_FORMATO_INVALIDO",
  "detalle": "Debe contener al menos 7 dígitos"
}
```

#### Certificación Requerida
```json
{
  "error": "Se requiere al menos una certificación sanitaria",
  "codigo": "CERTIFICACION_REQUERIDA"
}
```

#### Archivo Inválido
```json
{
  "error": "Archivo 'documento.txt' no tiene una extensión válida",
  "codigo": "ARCHIVO_EXTENSION_INVALIDA",
  "extensiones_permitidas": ["pdf", "jpg", "jpeg", "png"]
}
```

### 409 - Conflict

#### NIT Duplicado
```json
{
  "error": "Ya existe un proveedor registrado con el NIT 8001234567",
  "codigo": "NIT_DUPLICADO",
  "nit": "8001234567"
}
```

### 413 - Payload Too Large

#### Archivo Muy Grande
```json
{
  "error": "El archivo excede el tamaño máximo permitido de 5MB",
  "codigo": "ARCHIVO_MUY_GRANDE",
  "tamaño_maximo": "5MB"
}
```

### 500 - Internal Server Error

#### Error del Servidor
```json
{
  "error": "Error interno del servidor",
  "codigo": "ERROR_INTERNO",
  "mensaje": "Contacte al administrador del sistema"
}
```

---

## 🔍 Validaciones Implementadas

### Validación de NIT
- **Formato**: Solo números
- **Longitud**: Entre 9 y 10 dígitos
- **Unicidad**: No puede existir otro proveedor con el mismo NIT

### Validación de Email
- **Formato**: Expresión regular estándar
- **Ejemplos válidos**: `user@domain.com`, `test+label@example.org`

### Validación de Teléfono
- **Mínimo**: 7 dígitos
- **Formatos válidos**: `3001234567`, `+57 1 555 0123`, `(1) 555-0123`

### Validación de Archivos
- **Extensiones**: `.pdf`, `.jpg`, `.jpeg`, `.png`
- **Tamaño máximo**: 5MB por archivo
- **Seguridad**: Nombres de archivo sanitizados

### Validación de Campos Obligatorios
Todos los campos marcados como obligatorios deben estar presentes y no vacíos.

---

## 📝 Modelos de Datos

### Proveedor
```json
{
  "id": "integer",
  "nombre": "string(120)",
  "nit": "string(20)",
  "pais": "string(60)", 
  "estado": "string(20)", // 'Activo' | 'Inactivo'
  "direccion": "string(200)",
  "nombre_contacto": "string(120)",
  "email": "string(120)",
  "telefono": "string(30)",
  "fecha_registro": "datetime",
  "certificaciones": "Certificacion[]"
}
```

### Certificación
```json
{
  "id": "integer",
  "proveedor_id": "integer",
  "nombre_archivo": "string(255)",
  "ruta_archivo": "string(500)",
  "tipo_certificacion": "string(50)", // 'sanitaria'
  "tamaño_archivo": "integer",
  "fecha_subida": "datetime"
}
```

---

## 🚀 Ejemplos de Uso

### Postman Collection

```json
{
  "info": {
    "name": "Proveedores Microservice",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Health Check",
      "request": {
        "method": "GET",
        "header": [],
        "url": {
          "raw": "{{base_url}}/health",
          "host": ["{{base_url}}"],
          "path": ["health"]
        }
      }
    },
    {
      "name": "Registrar Proveedor",
      "request": {
        "method": "POST",
        "header": [],
        "body": {
          "mode": "formdata",
          "formdata": [
            {
              "key": "nombre",
              "value": "Farmacéutica ABC S.A.S",
              "type": "text"
            },
            {
              "key": "nit", 
              "value": "8001234567",
              "type": "text"
            },
            {
              "key": "certificaciones",
              "type": "file",
              "src": "/path/to/certificacion.pdf"
            }
          ]
        },
        "url": {
          "raw": "{{base_url}}/",
          "host": ["{{base_url}}"],
          "path": [""]
        }
      }
    }
  ],
  "variable": [
    {
      "key": "base_url",
      "value": "http://localhost:5000/api/proveedores"
    }
  ]
}
```

---

### 3. Consultar Proveedor

Endpoints para consultar, buscar y filtrar proveedores según los requerimientos de la Historia de Usuario KAN-92.

**Base URL**: `/api/proveedores`

---

## 🔍 1. Listar y Buscar Proveedores

### `GET /api/proveedores/`

Lista todos los proveedores con capacidad de búsqueda, filtros y paginación.

### Parámetros de Query (Todos Opcionales)

| Parámetro | Tipo | Descripción | Ejemplo |
|-----------|------|-------------|---------|
| `nombre` | string | Búsqueda parcial por nombre (case-insensitive) | `nombre=Farmacorp` |
| `pais` | string | Filtro exacto por país (case-insensitive) | `pais=Colombia` |
| `estado` | string | Estado del proveedor: `Activo` o `Inactivo` | `estado=Activo` |
| `estado_certificacion` | string | Estado de certificaciones: `vigente`, `sin_certificaciones`, `vencida`, `en_revision` | `estado_certificacion=vigente` |
| `pagina` | integer | Número de página (default: 1) | `pagina=2` |
| `por_pagina` | integer | Items por página (default: 20, max: 100) | `por_pagina=50` |

### Ejemplo de Solicitud

```bash
# Listar todos los proveedores (primera página)
curl -X GET "http://localhost:5000/api/proveedores/"

# Buscar por nombre
curl -X GET "http://localhost:5000/api/proveedores/?nombre=Farmacorp"

# Filtrar por país
curl -X GET "http://localhost:5000/api/proveedores/?pais=Colombia"

# Filtrar por estado de certificación
curl -X GET "http://localhost:5000/api/proveedores/?estado_certificacion=vigente"

# Filtros combinados con paginación
curl -X GET "http://localhost:5000/api/proveedores/?pais=Colombia&estado_certificacion=vigente&pagina=1&por_pagina=20"

# Proveedores activos de México
curl -X GET "http://localhost:5000/api/proveedores/?pais=México&estado=Activo"
```

### Respuesta Exitosa (200 OK)

```json
{
  "mensaje": "Proveedores obtenidos exitosamente",
  "data": [
    {
      "id": 1,
      "nombre": "Farmacorp S.A.S.",
      "nit": "900123456",
      "pais": "Colombia",
      "estado": "Activo",
      "email": "contacto@farmacorp.com",
      "telefono": "+57 1 234 5678",
      "nombre_contacto": "María González",
      "direccion": "Calle 100 #15-20, Bogotá",
      "estado_certificacion": "vigente",
      "total_certificaciones": 2,
      "fecha_registro": "2024-01-15T10:30:00"
    },
    {
      "id": 3,
      "nombre": "Laboratorios Andinos",
      "nit": "700456789",
      "pais": "Colombia",
      "estado": "Activo",
      "email": "info@labandinos.co",
      "telefono": "+57 4 444 5555",
      "nombre_contacto": "Ana Mendoza",
      "direccion": "Carrera 50 #30-15, Medellín",
      "estado_certificacion": "sin_certificaciones",
      "total_certificaciones": 0,
      "fecha_registro": "2024-02-20T14:15:00"
    }
  ],
  "paginacion": {
    "total": 2,
    "pagina": 1,
    "por_pagina": 20,
    "total_paginas": 1
  }
}
```

### Respuesta Sin Resultados (200 OK)

```json
{
  "mensaje": "Proveedores obtenidos exitosamente",
  "data": [],
  "paginacion": {
    "total": 0,
    "pagina": 1,
    "por_pagina": 20,
    "total_paginas": 0
  }
}
```

### Respuesta de Error - Parámetros Inválidos (400)

```json
{
  "error": "Los parámetros 'pagina' y 'por_pagina' deben ser números enteros válidos",
  "codigo": "PARAMETROS_INVALIDOS"
}
```

### Respuesta de Error - Error Interno (500)

```json
{
  "error": "Error al obtener proveedores: [mensaje de error]",
  "codigo": "ERROR_INTERNO"
}
```

---

## 📄 2. Obtener Detalle de Proveedor

### `GET /api/proveedores/{proveedor_id}`

Obtiene la información completa de un proveedor específico, incluyendo información fiscal, contacto, certificaciones e historial.

### Parámetros de Ruta

| Parámetro | Tipo | Descripción | Ejemplo |
|-----------|------|-------------|---------|
| `proveedor_id` | integer | ID del proveedor | `1` |

### Ejemplo de Solicitud

```bash
# Obtener detalle del proveedor con ID 1
curl -X GET "http://localhost:5000/api/proveedores/1"

# Con autenticación (futuro)
curl -X GET "http://localhost:5000/api/proveedores/1" \
  -H "Authorization: Bearer {token}"
```

### Respuesta Exitosa (200 OK)

```json
{
  "mensaje": "Proveedor obtenido exitosamente",
  "data": {
    "id": 1,
    "nombre": "Farmacorp S.A.S.",
    "estado": "Activo",
    "fecha_registro": "2024-01-15T10:30:00",
    "informacion_fiscal": {
      "nit": "900123456",
      "pais": "Colombia",
      "regimen": "Común"
    },
    "contacto": {
      "nombre_contacto": "María González",
      "email": "contacto@farmacorp.com",
      "telefono": "+57 1 234 5678",
      "direccion": "Calle 100 #15-20, Bogotá"
    },
    "estado_certificacion": "vigente",
    "certificaciones": [
      {
        "id": 1,
        "nombre_archivo": "certificacion_sanitaria.pdf",
        "tipo_certificacion": "sanitaria",
        "tamaño_archivo": 524288,
        "tamaño_mb": 0.5,
        "fecha_subida": "2024-01-15T11:00:00"
      },
      {
        "id": 2,
        "nombre_archivo": "certificacion_calidad.pdf",
        "tipo_certificacion": "calidad",
        "tamaño_archivo": 327680,
        "tamaño_mb": 0.31,
        "fecha_subida": "2024-01-15T11:05:00"
      }
    ],
    "historial_compras": {
      "total_ordenes": 0,
      "monto_total": 0.0,
      "ultima_compra": null
    }
  }
}
```

### Respuesta de Error - No Encontrado (404)

```json
{
  "error": "Proveedor no encontrado",
  "codigo": "PROVEEDOR_NO_ENCONTRADO"
}
```

### Respuesta de Error - Error Interno (500)

```json
{
  "error": "Error al obtener proveedor: [mensaje de error]",
  "codigo": "ERROR_INTERNO"
}
```

---

## 🎯 Casos de Uso Según HU KAN-92

### Caso 1: Búsqueda por Nombre

**Escenario**: Como Gestor de Compras, quiero buscar un proveedor por su nombre.

```bash
# Búsqueda exacta
curl -X GET "http://localhost:5000/api/proveedores/?nombre=Farmacorp"

# Búsqueda parcial (encuentra "Farmacorp S.A.S.", "Farmacorp Internacional", etc.)
curl -X GET "http://localhost:5000/api/proveedores/?nombre=Farma"
```

### Caso 2: Filtro por País

**Escenario**: Como Gestor de Compras, quiero ver solo proveedores de Colombia.

```bash
curl -X GET "http://localhost:5000/api/proveedores/?pais=Colombia"
```

### Caso 3: Filtro por Estado de Certificación

**Escenario**: Como Gestor de Compras, quiero ver solo proveedores con certificaciones vigentes.

```bash
curl -X GET "http://localhost:5000/api/proveedores/?estado_certificacion=vigente"
```

### Caso 4: Filtros Combinados

**Escenario**: Como Gestor de Compras, quiero ver proveedores activos de México con certificaciones vigentes.

```bash
curl -X GET "http://localhost:5000/api/proveedores/?pais=México&estado=Activo&estado_certificacion=vigente"
```

### Caso 5: Consulta de Detalle

**Escenario**: Como Gestor de Compras, quiero ver toda la información de un proveedor para tomar una decisión de compra.

```bash
curl -X GET "http://localhost:5000/api/proveedores/1"
```

---


---

## 📊 Métricas y Monitoring

### Health Check Response Time
- **Target**: < 100ms
- **SLA**: 99.9% uptime

### File Upload Limits
- **Max file size**: 5MB
- **Concurrent uploads**: 10
- **Supported formats**: PDF, JPG, JPEG, PNG

---


