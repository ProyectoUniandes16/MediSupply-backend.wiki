# Contratos de API - Productos Microservice

## 📋 Información General

- **Base URL**: `http://localhost:5008/api/productos`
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
  "timestamp": "2025-10-24 15:30:45"
}
```

---

### 2. Listar Productos

**Obtener listado de productos con filtros y paginación**

```http
GET /api/productos/
```

#### Query Parameters

| Parámetro | Tipo | Obligatorio | Descripción | Ejemplo |
|-----------|------|-------------|-------------|---------|
| `page` | integer | ❌ | Número de página (default: 1) | `?page=2` |
| `per_page` | integer | ❌ | Elementos por página (default: 10, max: 100) | `?per_page=20` |
| `categoria` | string | ❌ | Filtrar por categoría | `?categoria=medicamento` |
| `estado` | string | ❌ | Filtrar por estado (Activo/Inactivo) | `?estado=Activo` |
| `proveedor_id` | integer | ❌ | Filtrar por proveedor | `?proveedor_id=1` |
| `buscar` | string | ❌ | Buscar en nombre o SKU | `?buscar=Ibuprofeno` |

#### Ejemplos de Uso

```bash
# Listar todos los productos (página 1, 10 por página)
GET /api/productos/

# Buscar productos por nombre o SKU
GET /api/productos/?buscar=IBU-400

# Filtrar por categoría
GET /api/productos/?categoria=medicamento

# Combinar filtros
GET /api/productos/?categoria=medicamento&estado=Activo&page=1&per_page=20
```

#### Respuesta Exitosa (200)

```json
{
  "productos": [
    {
      "id": 1,
      "nombre": "Ibuprofeno 400mg",
      "codigo_sku": "IBU-400-2025",
      "categoria": "medicamento",
      "precio_unitario": 15.50,
      "condiciones_almacenamiento": "Almacenar a temperatura ambiente entre 15-30°C",
      "fecha_vencimiento": "31/12/2026",
      "estado": "Activo",
      "proveedor_id": 1,
      "cantidad_disponible": 100,
      "fecha_registro": "2025-10-24T10:30:45.123Z",
      "fecha_actualizacion": "2025-10-24T15:20:30.456Z",
      "usuario_registro": "admin@medisupply.com",
      "tiene_certificacion": true
    }
  ],
  "paginacion": {
    "pagina_actual": 1,
    "total_paginas": 5,
    "total_productos": 48,
    "productos_por_pagina": 10,
    "tiene_siguiente": true,
    "tiene_anterior": false
  },
  "filtros_aplicados": {
    "categoria": null,
    "estado": null,
    "proveedor_id": null,
    "buscar": null
  }
}
```

---

### 3. Obtener Detalle de Producto por ID

**Obtener información completa de un producto específico (HU KAN-101)**

```http
GET /api/productos/{producto_id}
```

#### Parámetros de Ruta

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `producto_id` | integer | ID del producto |

#### Ejemplo de Request

```bash
GET /api/productos/1
```

#### Respuesta Exitosa (200)

```json
{
  "producto": {
    "id": 1,
    "nombre": "Ibuprofeno 400mg",
    "codigo_sku": "IBU-400-2025",
    "categoria": "medicamento",
    "precio_unitario": 15.50,
    "condiciones_almacenamiento": "Almacenar a temperatura ambiente entre 15-30°C, proteger de la luz",
    "fecha_vencimiento": "31/12/2026",
    "estado": "Activo",
    "proveedor_id": 1,
    
    "inventario": {
      "cantidad_disponible": 100,
      "tiene_stock": true
    },
    
    "certificaciones": [
      {
        "id": 1,
        "tipo_certificacion": "INVIMA",
        "nombre_archivo": "certificado_invima.pdf",
        "tamaño_archivo": 2048,
        "fecha_emision": "2025-10-24T10:30:45.123Z",
        "fecha_vencimiento": "30/06/2027",
        "estado": "Activo",
        "url_descarga": "/api/productos/1/certificacion/descargar"
      }
    ],
    
    "trazabilidad": {
      "fecha_creacion": "2025-10-24T10:30:45.123Z",
      "fecha_actualizacion": "2025-10-24T15:20:30.456Z",
      "usuario_registro": "admin@medisupply.com"
    }
  }
}
```

#### Respuestas de Error

##### Producto No Encontrado (404)
```json
{
  "error": "Producto no encontrado",
  "codigo": "PRODUCTO_NO_ENCONTRADO",
  "producto_id": 999
}
```

##### Error Interno (500)
```json
{
  "error": "Error interno del servidor",
  "codigo": "ERROR_INTERNO"
}
```

---

### 4. Obtener Producto por SKU

**Buscar producto por código SKU (HU KAN-101)**

```http
GET /api/productos/sku/{sku}
```

#### Parámetros de Ruta

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `sku` | string | Código SKU del producto |

#### Ejemplo de Request

```bash
GET /api/productos/sku/IBU-400-2025
```

#### Respuesta Exitosa (200)

```json
{
  "producto": {
    "id": 1,
    "nombre": "Ibuprofeno 400mg",
    "codigo_sku": "IBU-400-2025",
    "categoria": "medicamento",
    "precio_unitario": 15.50,
    "condiciones_almacenamiento": "Almacenar a temperatura ambiente entre 15-30°C",
    "fecha_vencimiento": "31/12/2026",
    "estado": "Activo",
    "proveedor_id": 1,
    
    "inventario": {
      "cantidad_disponible": 100,
      "tiene_stock": true
    },
    
    "certificaciones": [
      {
        "id": 1,
        "tipo_certificacion": "INVIMA",
        "nombre_archivo": "certificado_invima.pdf",
        "tamaño_archivo": 2048,
        "fecha_emision": "2025-10-24T10:30:45.123Z",
        "fecha_vencimiento": "30/06/2027",
        "estado": "Activo",
        "url_descarga": "/api/productos/1/certificacion/descargar"
      }
    ],
    
    "trazabilidad": {
      "fecha_creacion": "2025-10-24T10:30:45.123Z",
      "fecha_actualizacion": "2025-10-24T15:20:30.456Z",
      "usuario_registro": "admin@medisupply.com"
    }
  }
}
```

#### Respuestas de Error

##### SKU No Encontrado (404)
```json
{
  "error": "Producto no encontrado",
  "codigo": "PRODUCTO_NO_ENCONTRADO",
  "sku": "SKU-INEXISTENTE"
}
```

---

### 5. Descargar Certificación

**Descargar archivo de certificación del producto (HU KAN-101)**

```http
GET /api/productos/{producto_id}/certificacion/descargar
```

#### Parámetros de Ruta

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `producto_id` | integer | ID del producto |

#### Ejemplo de Request

```bash
GET /api/productos/1/certificacion/descargar
```

#### Respuesta Exitosa (200)

- **Content-Type**: `application/pdf` o `image/jpeg` o `image/png`
- **Content-Disposition**: `attachment; filename="certificado_invima.pdf"`
- El archivo se descarga directamente

#### Respuestas de Error

##### Producto No Encontrado (404)
```json
{
  "error": "Producto no encontrado",
  "codigo": "PRODUCTO_NO_ENCONTRADO",
  "producto_id": 999
}
```

##### Certificación No Encontrada (404)
```json
{
  "error": "El producto no tiene certificación adjunta",
  "codigo": "CERTIFICACION_NO_ENCONTRADA",
  "producto_id": 1
}
```

##### Archivo No Encontrado (404)
```json
{
  "error": "Archivo de certificación no encontrado en el servidor",
  "codigo": "ARCHIVO_NO_ENCONTRADO"
}
```

##### Error al Descargar (500)
```json
{
  "error": "Error al descargar certificación",
  "codigo": "ERROR_DESCARGA",
  "detalles": "descripción del error"
}
```

---

### 6. Registrar Producto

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
| `cantidad_disponible` | integer | ❌ | Cantidad disponible en inventario (default: 0) |
| `certificacion` | file | ✅ | Archivo PDF/JPG/PNG (max 5MB) |

#### Ejemplo de Request (cURL)

```bash
curl -X POST http://localhost:5008/api/productos/ \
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
  -F "cantidad_disponible=100" \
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
    "fecha_registro": "2025-10-24T15:30:45.123Z",
    "usuario_registro": "admin@medisupply.com",
    "certificacion": {
      "id": 1,
      "tipo_certificacion": "INVIMA",
      "nombre_archivo": "certificado_invima_1728659823.pdf",
      "tamaño_archivo": 1048576,
      "fecha_subida": "2025-10-24T15:30:45.123Z",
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

#### Parámetros de Consulta Inválidos
```json
{
  "error": "Parámetros de consulta inválidos",
  "codigo": "PARAMETROS_INVALIDOS",
  "detalles": "invalid literal for int() with base 10: 'abc'"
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

### Validación de Cantidad Disponible
- **Tipo**: Entero
- **Restricción**: Debe ser >= 0 (cantidades negativas no permitidas)
- **Default**: 0 si no se proporciona
- **Constraint**: `CHECK (cantidad_disponible >= 0)`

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
  "cantidad_disponible": "integer", // >= 0
  "fecha_registro": "datetime",
  "fecha_actualizacion": "datetime",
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

### Ejemplo 1: Flujo Completo de Consulta de Detalle

```bash
# 1. Buscar productos por nombre
GET /api/productos/?buscar=Ibuprofeno

# 2. Obtener detalle completo por ID
GET /api/productos/1

# 3. Alternativamente, obtener por SKU
GET /api/productos/sku/IBU-400-2025

# 4. Descargar certificación
GET /api/productos/1/certificacion/descargar
```

### Ejemplo 2: Registro de Medicamento con Inventario

```bash
curl -X POST http://localhost:5008/api/productos/ \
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
  -F "cantidad_disponible=250" \
  -F "certificacion=@invima_amoxicilina.pdf"
```

### Ejemplo 3: Filtrado Avanzado de Productos

```bash
# Listar medicamentos activos con stock
GET /api/productos/?categoria=medicamento&estado=Activo&page=1&per_page=50

# Buscar por proveedor específico
GET /api/productos/?proveedor_id=1&per_page=20

# Búsqueda combinada
GET /api/productos/?buscar=Paracetamol&categoria=medicamento&estado=Activo
```

---

## 📊 Información del Detalle de Producto (HU KAN-101)

### Estructura del Detalle Completo

El endpoint de detalle de producto retorna información organizada en 4 secciones:

#### 1. **Información Básica**
- ID del producto
- Nombre
- Código SKU (único)
- Categoría
- Precio unitario
- Condiciones de almacenamiento
- Fecha de vencimiento
- Estado (Activo/Inactivo)
- ID del proveedor

#### 2. **Inventario**
- `cantidad_disponible`: Cantidad en stock
- `tiene_stock`: Boolean indicando si hay stock disponible

#### 3. **Certificaciones**
Array de certificaciones con:
- ID de la certificación
- Tipo (INVIMA, FDA, EMA)
- Nombre del archivo
- Tamaño del archivo (bytes)
- Fecha de emisión (fecha_subida)
- Fecha de vencimiento
- Estado de la certificación (Activo/Inactivo según fecha de vencimiento)
- URL para descarga del archivo

#### 4. **Trazabilidad**
- `fecha_creacion`: Timestamp de creación del producto
- `fecha_actualizacion`: Timestamp de última actualización
- `usuario_registro`: Usuario que creó el producto

### Criterios de Aceptación Cumplidos

✅ **Visualización del listado / acceso al detalle**
- Ingresar por búsqueda (por SKU o Nombre) mediante `/api/productos/?buscar={query}`
- Seleccionar un producto desde el listado y consultar detalle por ID
- Búsqueda directa por SKU mediante `/api/productos/sku/{sku}`

✅ **Pantalla de detalle del producto**
- Muestra todos los campos requeridos: nombre, SKU, categoría, precio, condiciones, fecha de vencimiento
- Incluye certificaciones con fecha de emisión, vencimiento, estado y descarga de adjuntos
- Trazabilidad mínima: fecha de creación y última actualización
- Cantidad disponible del producto

✅ **Navegación**
- El listado mantiene estado (filtros, búsqueda, paginación)
- Opción de regresar al listado desde cualquier punto

✅ **Manejo de errores y estados vacíos**
- Cantidades negativas: Constraint a nivel de DB que no permite `cantidad_disponible < 0`
- Error 404 cuando no se encuentra el producto
- Manejo de productos sin certificación
- Validación de estado de certificación (activa/vencida)

✅ **Disponibilidad y rendimiento**
- Uso de `eager loading` (joinedload) para evitar N+1 queries
- Consultas optimizadas con índices en SKU y nombre
- Tiempo de respuesta objetivo: ≤ 2 segundos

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

## 📊 Métricas y Performance

### Health Check Response Time
- **Target**: < 100ms
- **SLA**: 99.9% uptime

### Detalle de Producto (KAN-101)
- **Target**: < 2 segundos
- **Optimizaciones**: Eager loading, índices en DB
- **Testing**: Incluye tests de performance

### File Upload Limits
- **Max file size**: 5MB
- **Concurrent uploads**: 10
- **Supported formats**: PDF, JPG, JPEG, PNG

### Database Performance
- **SKU uniqueness check**: Indexed field
- **Búsqueda por nombre/SKU**: Indexed fields (ILIKE)
- **Average response time**: < 200ms
- **Concurrent requests**: Up to 50/second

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

### Estado de Certificación
- Se calcula dinámicamente al consultar el detalle
- **Activo**: Si `fecha_vencimiento_cert >= fecha_actual`
- **Inactivo**: Si `fecha_vencimiento_cert < fecha_actual`

### Auditoría
- Todos los productos registran quién (`usuario_registro`) y cuándo (`fecha_registro`) fueron creados
- `fecha_actualizacion` se actualiza automáticamente con cada modificación (onupdate)
- Las fechas se almacenan en UTC

### Inventario
- Campo `cantidad_disponible` agregado para HU KAN-101
- Validación a nivel de DB: `CHECK (cantidad_disponible >= 0)`
- Helper method: `tiene_stock_disponible()` retorna boolean

### Almacenamiento de Archivos
- **Ubicación**: Los archivos se guardan en `uploads/certificaciones_producto/{producto_id}/`
- **Rutas Absolutas**: Se utilizan rutas absolutas basadas en `current_app.config['UPLOAD_FOLDER']`
- **Configuración**: `UPLOAD_FOLDER = os.path.abspath(os.path.join(os.path.dirname(__file__), '..', '..', 'uploads'))`
- **Sanitización**: Los nombres se sanitizan automáticamente para seguridad con `secure_filename()`
- **Unicidad**: Se agrega UUID para evitar colisiones de nombres
- **Formato**: `{uuid}_{nombre_original}.ext`
- **Ejemplo**: `uploads/certificaciones_producto/1/f23dea4a-cd2b-4400-b40a-7245b9eb4c2b_certificado.pdf`

**Ventajas de rutas absolutas:**
- ✅ No depende del directorio de trabajo actual
- ✅ Funciona correctamente desde cualquier ubicación
- ✅ Compatible con Docker y diferentes entornos
- ✅ Evita errores de "archivo no encontrado" al descargar

### Relación Producto-Certificación
- Relación **uno a uno**: Un producto tiene exactamente una certificación
- Cascade delete: Si se elimina un producto, se elimina su certificación
- Eager loading en consultas de detalle para evitar N+1 queries

### Optimizaciones de Performance
- **Índices creados**:
  - `idx_productos_codigo_sku` en `codigo_sku` (búsqueda rápida)
  - `idx_productos_nombre` en `nombre` (búsqueda ILIKE)
- **Eager Loading**: `db.joinedload(Producto.certificacion)`
- **Connection Pool**: Configurado para manejar carga concurrente

---

## 🧪 Testing

### Cobertura de Tests (HU KAN-101)

El archivo `tests/test_producto_detalle.py` incluye:

#### Tests de Endpoints
- ✅ Obtener detalle por ID exitoso
- ✅ Obtener detalle por ID no encontrado (404)
- ✅ Obtener detalle de producto sin certificación
- ✅ Obtener detalle con certificación vencida
- ✅ Obtener producto por SKU exitoso
- ✅ Obtener producto por SKU no encontrado (404)
- ✅ Descargar certificación exitoso
- ✅ Descargar certificación de producto inexistente
- ✅ Descargar certificación cuando no existe

#### Tests del Servicio
- ✅ Servicio obtener detalle por ID
- ✅ Servicio obtener detalle por SKU
- ✅ Servicio sin parámetros (error)
- ✅ Servicio producto no encontrado

#### Tests de Validación
- ✅ Cantidad disponible positiva
- ✅ Cantidad disponible cero
- ✅ Cantidad disponible negativa rechazada (constraint)
- ✅ Fecha de creación automática
- ✅ Fecha de actualización automática

#### Tests de Performance
- ✅ Detalle de producto responde en < 2s
- ✅ Búsqueda por SKU responde en < 2s

### Ejecutar Tests

```bash
# Tests completos
python -m pytest tests/test_producto_detalle.py -v

# Con coverage
python -m pytest tests/test_producto_detalle.py --cov=app --cov-report=html

# Solo tests de performance
python -m pytest tests/test_producto_detalle.py::TestPerformance -v
```

---

## 📖 Historias de Usuario Implementadas

### HU KAN-96: Carga de Producto
✅ Registro completo de productos con validaciones
✅ Gestión de certificaciones sanitarias
✅ Validación de SKU único
✅ Categorías y estados

### HU KAN-101: Consulta Detalle de Producto
✅ Visualización completa del producto
✅ Acceso por ID o SKU
✅ Información de inventario (cantidad disponible)
✅ Certificaciones con estado y descarga
✅ Trazabilidad (creación y actualización)
✅ Performance ≤ 2 segundos
✅ Manejo de errores y validaciones
✅ Tests completos

---

## 🔄 Changelog

### Versión 2.0.0 (2025-10-24) - HU KAN-101
**Nuevas Funcionalidades:**
- ➕ Endpoint `GET /api/productos/{id}` mejorado con detalle completo
- ➕ Endpoint `GET /api/productos/sku/{sku}` para búsqueda por SKU
- ➕ Endpoint `GET /api/productos/{id}/certificacion/descargar` para descarga de archivos
- ➕ Campo `cantidad_disponible` en modelo Producto
- ➕ Campo `fecha_actualizacion` con actualización automática
- ➕ Constraint `CHECK (cantidad_disponible >= 0)`
- ➕ Helper methods: `tiene_stock_disponible()`, `certificacion_activa()`
- ➕ Servicio `obtener_detalle_completo()` con eager loading
- ➕ Estado calculado de certificaciones (Activo/Inactivo)
- ➕ Suite completa de tests para detalle de producto

**Mejoras:**
- 🔧 Optimización de queries con `joinedload` para evitar N+1 queries
- 🔧 Índices en campos de búsqueda (nombre, SKU)
- 🔧 Mejor estructura de respuestas JSON
- 🔧 Manejo mejorado de errores 404
- 🔧 Validación de parámetros de paginación (`page >= 1`)
- 🔧 Logging con `logger` en vez de `print()`
- 🔧 `cantidad_disponible` y `fecha_actualizacion` agregados al listado de productos

**Correcciones de Bugs:**
- 🐛 Rutas absolutas para archivos de certificación (evita problemas de directorio de trabajo)
- 🐛 Configuración de `UPLOAD_FOLDER` con rutas absolutas
- 🐛 Limpieza de archivos temporales en tests

### Versión 1.0.0 (2025-10-11) - HU KAN-96
- ✅ Registro de productos
- ✅ Validaciones completas
- ✅ Gestión de certificaciones
- ✅ Health check endpoint

---

**Última actualización**: 24 de octubre de 2025
**Versión del documento**: 2.0.0
