# Contratos de API - Productos Microservice

## 📋 Información General

- **Base URL**: `http://localhost:5001/api/productos`
- **Formato**: JSON para respuestas / `multipart/form-data` para uploads
- **Autenticación**: No implementada (pendiente)

---

## 📌 Endpoints Disponibles

### 1. Health Check

**Verificar estado del microservicio**

```http
GET /api/productos/health
```

#### Respuesta Exitosa (200)
```json
{
  "estado": "activo",
  "servicio": "Productos Microservice", 
  "timestamp": "2025-10-11 15:30:45"
}
```

---

### 2. Registrar Producto

**Registrar un nuevo producto con certificación sanitaria**

```http
POST /api/productos/
Content-Type: multipart/form-data
```

#### Parámetros de Entrada

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `nombre` | string | ✅ | Nombre del producto |
| `codigo_sku` | string | ✅ | Código único (3-50 caracteres alfanuméricos) |
| `categoria` | string | ✅ | Categoría: medicamento, insumo, reactivo, dispositivo |
| `precio_unitario` | decimal | ✅ | Precio en USD (debe ser > 0) |
| `condiciones_almacenamiento` | text | ✅ | Condiciones de almacenamiento del producto |
| `fecha_vencimiento` | string | ✅ | Fecha de vencimiento del producto (DD/MM/YYYY) |
| `proveedor_id` | integer | ✅ | ID del proveedor asociado |
| `usuario_registro` | string | ✅ | Usuario que registra el producto |
| `tipo_certificacion` | string | ✅ | Tipo: INVIMA, FDA, EMA |
| `fecha_vencimiento_cert` | string | ✅ | Fecha de vencimiento de la certificación (DD/MM/YYYY) |
| `certificacion` | file | ✅ | Archivo PDF/JPG/PNG (max 5MB) |

#### Ejemplo de Request (cURL)

```bash
curl -X POST http://localhost:5001/api/productos/ \
  -F "nombre=Paracetamol 500mg" \
  -F "codigo_sku=MED-PARA-500" \
  -F "categoria=medicamento" \
  -F "precio_unitario=15.50" \
  -F "condiciones_almacenamiento=Almacenar en lugar fresco y seco, temperatura entre 15-25°C. Mantener alejado de la luz solar directa." \
  -F "fecha_vencimiento=15/12/2026" \
  -F "proveedor_id=1" \
  -F "usuario_registro=admin@medisupply.com" \
  -F "tipo_certificacion=INVIMA" \
  -F "fecha_vencimiento_cert=30/06/2027" \
  -F "certificacion=@certificado_invima.pdf"
```

#### Respuestas

##### ✅ Registro Exitoso (201)
```json
{
  "mensaje": "Producto registrado exitosamente",
  "estado": "confirmado",
  "producto": {
    "id": 1,
    "nombre": "Paracetamol 500mg",
    "codigo_sku": "MED-PARA-500",
    "categoria": "medicamento",
    "precio_unitario": 15.50,
    "condiciones_almacenamiento": "Almacenar en lugar fresco y seco, temperatura entre 15-25°C. Mantener alejado de la luz solar directa.",
    "fecha_vencimiento": "15/12/2026",
    "estado": "Activo",
    "proveedor_id": 1,
    "fecha_registro": "2025-10-11T15:30:45.123Z",
    "usuario_registro": "admin@medisupply.com",
    "certificacion": {
      "id": 1,
      "tipo_certificacion": "INVIMA",
      "nombre_archivo": "certificado_invima_1728659823.pdf",
      "tamaño_archivo": 1048576,
      "fecha_subida": "2025-10-11T15:30:45.123Z",
      "fecha_vencimiento_cert": "30/06/2027"
    }
  }
}
```

---

## ❌ Códigos de Error

### 400 - Bad Request

#### Campos Obligatorios Faltantes
```json
{
  "error": "Faltan campos obligatorios: nombre, codigo_sku",
  "codigo": "CAMPOS_FALTANTES",
  "campos_requeridos": [
    "nombre",
    "codigo_sku", 
    "categoria",
    "precio_unitario",
    "condiciones_almacenamiento",
    "fecha_vencimiento",
    "proveedor_id",
    "usuario_registro",
    "tipo_certificacion",
    "fecha_vencimiento_cert"
  ]
}
```

#### Campo Vacío
```json
{
  "error": "El campo 'nombre' no puede estar vacío",
  "codigo": "CAMPO_VACIO"
}
```

#### Formato de SKU Inválido
```json
{
  "error": "El código SKU debe tener entre 3 y 50 caracteres alfanuméricos (guiones y guiones bajos permitidos)",
  "codigo": "SKU_FORMATO_INVALIDO",
  "patron_valido": "[A-Za-z0-9\\-_]{3,50}"
}
```

#### Categoría Inválida
```json
{
  "error": "Categoría inválida. Categorías permitidas: medicamento, insumo, reactivo, dispositivo",
  "codigo": "CATEGORIA_INVALIDA",
  "categorias_validas": ["medicamento", "insumo", "reactivo", "dispositivo"]
}
```

#### Precio Inválido
```json
{
  "error": "El precio debe ser un número mayor a 0",
  "codigo": "PRECIO_INVALIDO"
}
```

#### Formato de Fecha Inválido
```json
{
  "error": "El formato de la fecha debe ser DD/MM/YYYY",
  "codigo": "FECHA_FORMATO_INVALIDO",
  "ejemplo": "15/12/2026"
}
```

#### Tipo de Certificación Inválido
```json
{
  "error": "El tipo de certificación 'ISO' no es válido",
  "codigo": "CERTIFICACION_INVALIDA",
  "tipos_validos": ["INVIMA", "FDA", "EMA"]
}
```

#### Certificación Requerida
```json
{
  "error": "Se requiere adjuntar una certificación sanitaria",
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

#### SKU Duplicado
```json
{
  "error": "Ya existe un producto registrado con el código SKU 'MED-PARA-500'",
  "codigo": "SKU_DUPLICADO",
  "codigo_sku": "MED-PARA-500"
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
  "codigo": "ERROR_INTERNO"
}
```

---

## 🔍 Validaciones Implementadas

### Validación de SKU
- **Formato**: Caracteres alfanuméricos, guiones y guiones bajos
- **Longitud**: Entre 3 y 50 caracteres
- **Unicidad**: No puede existir otro producto con el mismo SKU
- **Patrón**: `^[A-Za-z0-9\-_]{3,50}$`

### Validación de Categoría
- **Valores permitidos**: `medicamento`, `insumo`, `reactivo`, `dispositivo`
- **Case-sensitive**: Debe coincidir exactamente (minúsculas)

### Validación de Precio
- **Tipo**: Numérico decimal
- **Restricción**: Debe ser mayor a 0
- **Formato**: Se almacena con 2 decimales (USD)

### Validación de Fechas
- **Formato requerido**: `DD/MM/YYYY`
- **Ejemplos válidos**: `15/12/2026`, `01/01/2025`
- **Validación**: Se convierte a objeto Date válido

### Validación de Tipo de Certificación
- **Valores permitidos**: `INVIMA`, `FDA`, `EMA`
- **INVIMA**: Instituto Nacional de Vigilancia de Medicamentos y Alimentos (Colombia)
- **FDA**: Food and Drug Administration (USA)
- **EMA**: European Medicines Agency (Europa)

### Validación de Archivos
- **Extensiones**: `.pdf`, `.jpg`, `.jpeg`, `.png`
- **Tamaño máximo**: 5MB por archivo
- **Seguridad**: Nombres de archivo sanitizados
- **Obligatorio**: Al menos un archivo de certificación requerido

### Validación de Campos Obligatorios
Todos los campos marcados como obligatorios deben estar presentes y no vacíos (sin solo espacios en blanco).

---

## 📝 Modelos de Datos

### Producto
```json
{
  "id": "integer",
  "nombre": "string(200)",
  "codigo_sku": "string(50)", // Único
  "categoria": "string(50)", // medicamento | insumo | reactivo | dispositivo
  "precio_unitario": "decimal(10,2)", // USD
  "condiciones_almacenamiento": "text",
  "fecha_vencimiento": "date",
  "estado": "string(20)", // 'Activo' | 'Inactivo'
  "fecha_registro": "datetime",
  "usuario_registro": "string(120)",
  "proveedor_id": "integer", // FK a microservicio de proveedores
  "certificacion": "CertificacionProducto"
}
```

### CertificacionProducto
```json
{
  "id": "integer",
  "producto_id": "integer",
  "tipo_certificacion": "string(50)", // INVIMA | FDA | EMA
  "nombre_archivo": "string(255)",
  "ruta_archivo": "string(500)",
  "tamaño_archivo": "integer", // bytes
  "fecha_subida": "datetime",
  "fecha_vencimiento_cert": "date"
}
```

---

## 🚀 Ejemplos de Uso

### Postman Collection

```json
{
  "info": {
    "name": "Productos Microservice",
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
      "name": "Registrar Producto - Medicamento",
      "request": {
        "method": "POST",
        "header": [],
        "body": {
          "mode": "formdata",
          "formdata": [
            {
              "key": "nombre",
              "value": "Paracetamol 500mg",
              "type": "text"
            },
            {
              "key": "codigo_sku",
              "value": "MED-PARA-500",
              "type": "text"
            },
            {
              "key": "categoria",
              "value": "medicamento",
              "type": "text"
            },
            {
              "key": "precio_unitario",
              "value": "15.50",
              "type": "text"
            },
            {
              "key": "condiciones_almacenamiento",
              "value": "Almacenar en lugar fresco y seco, temperatura entre 15-25°C.",
              "type": "text"
            },
            {
              "key": "fecha_vencimiento",
              "value": "15/12/2026",
              "type": "text"
            },
            {
              "key": "proveedor_id",
              "value": "1",
              "type": "text"
            },
            {
              "key": "usuario_registro",
              "value": "admin@medisupply.com",
              "type": "text"
            },
            {
              "key": "tipo_certificacion",
              "value": "INVIMA",
              "type": "text"
            },
            {
              "key": "fecha_vencimiento_cert",
              "value": "30/06/2027",
              "type": "text"
            },
            {
              "key": "certificacion",
              "type": "file",
              "src": "/path/to/certificado.pdf"
            }
          ]
        },
        "url": {
          "raw": "{{base_url}}/",
          "host": ["{{base_url}}"],
          "path": [""]
        }
      }
    },
    {
      "name": "Registrar Producto - Insumo",
      "request": {
        "method": "POST",
        "header": [],
        "body": {
          "mode": "formdata",
          "formdata": [
            {
              "key": "nombre",
              "value": "Jeringa Desechable 10ml",
              "type": "text"
            },
            {
              "key": "codigo_sku",
              "value": "INS-JER-10ML-001",
              "type": "text"
            },
            {
              "key": "categoria",
              "value": "insumo",
              "type": "text"
            },
            {
              "key": "precio_unitario",
              "value": "0.75",
              "type": "text"
            },
            {
              "key": "tipo_certificacion",
              "value": "FDA",
              "type": "text"
            },
            {
              "key": "certificacion",
              "type": "file",
              "src": "/path/to/certificado_fda.pdf"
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
      "value": "http://localhost:5001/api/productos"
    }
  ]
}
```

---

## 📊 Categorías de Productos

### Medicamento
Productos farmacéuticos destinados al tratamiento, prevención o diagnóstico de enfermedades.

**Ejemplos**:
- Paracetamol 500mg
- Ibuprofeno 400mg
- Amoxicilina 500mg

### Insumo
Materiales desechables utilizados en procedimientos médicos.

**Ejemplos**:
- Jeringas desechables
- Guantes quirúrgicos
- Gasas estériles

### Reactivo
Sustancias químicas utilizadas en análisis y diagnósticos de laboratorio.

**Ejemplos**:
- Reactivo de glucosa oxidasa
- Solución buffer PBS
- Colorantes histológicos

### Dispositivo
Equipos e instrumentos médicos utilizados en diagnóstico y tratamiento.

**Ejemplos**:
- Tensiómetro digital
- Termómetro infrarrojo
- Estetoscopio

---

## 🔐 Certificaciones Sanitarias

### INVIMA (Colombia)
**Instituto Nacional de Vigilancia de Medicamentos y Alimentos**
- Autoridad sanitaria colombiana
- Requerida para comercialización en Colombia
- Válida para medicamentos, dispositivos e insumos médicos

### FDA (Estados Unidos)
**Food and Drug Administration**
- Agencia reguladora de EE.UU.
- Estándar internacional de calidad
- Requerida para exportación a EE.UU.

### EMA (Europa)
**European Medicines Agency**
- Agencia de la Unión Europea
- Requerida para comercialización en países de la UE
- Estándar europeo de calidad farmacéutica

---

## 🎯 Casos de Uso

### Caso 1: Registro de Medicamento

```bash
curl -X POST http://localhost:5001/api/productos/ \
  -F "nombre=Amoxicilina 500mg" \
  -F "codigo_sku=MED-AMOX-500" \
  -F "categoria=medicamento" \
  -F "precio_unitario=8.75" \
  -F "condiciones_almacenamiento=Mantener a temperatura ambiente (15-30°C). Proteger de la humedad." \
  -F "fecha_vencimiento=20/08/2027" \
  -F "proveedor_id=3" \
  -F "usuario_registro=farmacia@medisupply.com" \
  -F "tipo_certificacion=INVIMA" \
  -F "fecha_vencimiento_cert=15/12/2028" \
  -F "certificacion=@invima_amoxicilina.pdf"
```

### Caso 2: Registro de Reactivo de Laboratorio

```bash
curl -X POST http://localhost:5001/api/productos/ \
  -F "nombre=Reactivo Glucosa Oxidasa" \
  -F "codigo_sku=REA-GLU-OXI-001" \
  -F "categoria=reactivo" \
  -F "precio_unitario=85.00" \
  -F "condiciones_almacenamiento=Refrigerar entre 2-8°C. No congelar. Proteger de la luz." \
  -F "fecha_vencimiento=20/08/2026" \
  -F "proveedor_id=2" \
  -F "usuario_registro=lab@medisupply.com" \
  -F "tipo_certificacion=FDA" \
  -F "fecha_vencimiento_cert=15/12/2027" \
  -F "certificacion=@fda_reactivo.pdf"
```

### Caso 3: Registro de Dispositivo Médico

```bash
curl -X POST http://localhost:5001/api/productos/ \
  -F "nombre=Tensiómetro Digital Automático" \
  -F "codigo_sku=DIS-TENS-DIG-001" \
  -F "categoria=dispositivo" \
  -F "precio_unitario=125.00" \
  -F "condiciones_almacenamiento=Almacenar en lugar seco, temperatura 10-40°C. Evitar humedad excesiva." \
  -F "fecha_vencimiento=15/10/2030" \
  -F "proveedor_id=1" \
  -F "usuario_registro=admin@medisupply.com" \
  -F "tipo_certificacion=EMA" \
  -F "fecha_vencimiento_cert=31/12/2029" \
  -F "certificacion=@ema_tensiometro.pdf"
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
- **SKU uniqueness check**: Indexed field
- **Average response time**: < 200ms
- **Concurrent registrations**: Up to 50/second

---

## 🔄 Relaciones con Otros Microservicios

### Proveedores Microservice
- **Puerto**: 5000
- **Relación**: `proveedor_id` referencia al ID del proveedor
- **Validación**: El `proveedor_id` debe existir en el microservicio de proveedores
- **Nota**: Actualmente no se valida la existencia (implementación futura)

---

## 📚 Notas Técnicas

### Estado del Producto
- Por defecto, todos los productos se crean con estado **"Activo"**
- El estado puede ser cambiado a "Inactivo" (funcionalidad futura)

### Auditoría
- Todos los productos registran quién (`usuario_registro`) y cuándo (`fecha_registro`) fueron creados
- Las fechas se almacenan en UTC

### Almacenamiento de Archivos
- Los archivos se guardan en `uploads/certificaciones_producto/{producto_id}/`
- Los nombres se sanitizan automáticamente para seguridad
- Se agrega timestamp para evitar colisiones de nombres

### Relación Producto-Certificación
- Relación **uno a uno**: Un producto tiene exactamente una certificación
- Cascade delete: Si se elimina un producto, se elimina su certificación

---
