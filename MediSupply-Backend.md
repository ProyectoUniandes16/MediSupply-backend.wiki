Acuerdos:

- Cada micro está dividido en carpetas independientes. (ej: bff-medidador, productos, vendedores, etc)
- Workflow: Gitflow (main - develop - feature-branch)
- Toda creación de recursos es con POST
- Consultas con GET
- Los APIs deben estar con camel case
- Las BD deben estar con snake case
- La autenticación del front con el backend debe ser con JWT.




# Contratos API - Microservicio de Proveedores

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

## 📊 Métricas y Monitoring

### Health Check Response Time
- **Target**: < 100ms
- **SLA**: 99.9% uptime

### File Upload Limits
- **Max file size**: 5MB
- **Concurrent uploads**: 10
- **Supported formats**: PDF, JPG, JPEG, PNG

### Database Performance
- **NIT uniqueness check**: < 50ms
- **Provider registration**: < 2s (including file upload)

---

## 🔄 Versionado

- **Versión actual**: v1.0
- **Compatibilidad**: Backwards compatible
- **Deprecation policy**: 6 months notice

---

## 📞 Soporte

Para reportar issues o solicitar nuevas funcionalidades:
- **GitHub Issues**: [Link al repositorio]
- **Email**: support@medisupply.com
- **Documentación**: [Wiki del proyecto]