# Importación Masiva de Productos (CSV)

Guía completa para la funcionalidad de importación masiva de productos mediante archivos CSV — endpoints, modo síncrono/asíncrono y ejemplos de uso.

---

## 📋 Resumen 

La funcionalidad de importación masiva permite cargar múltiples productos desde un archivo CSV de forma eficiente:

- **CSV pequeños (< 100 filas)**: Procesamiento **síncrono** — respuesta inmediata con resultados completos
- **CSV grandes (≥ 100 filas)**: Procesamiento **asíncrono** — se sube a S3, se envía a cola SQS, y un worker procesa en background

---

## 🚀 Endpoints Disponibles

### 1. Iniciar Importación de CSV

**Endpoint:** `POST /api/productos/importar-csv`

**Content-Type:** `multipart/form-data`


url = "http://localhost:5008/api/productos/importar-csv"
files = {'archivo': open('productos_150.csv', 'rb')}
data = {'usuario_registro': 'tester@demo.com'}

response = requests.post(url, files=files, data=data)
print(response.json())
```

#### Respuesta - Procesamiento Asíncrono (≥100 filas)

```json
{
  "estado": "EN_COLA",
  "job_id": "82333dce-8c54-404d-b061-b7de5fca2126",
  "mensaje": "Importación iniciada. El proceso se ejecutará en segundo plano",
  "nombre_archivo": "productos_150.csv",
  "nota": "El CSV tiene 149 filas. Se procesará de forma asíncrona.",
  "procesamiento": "asincrono",
  "sqs_message_id": "0ec1e2f9-3c94-464e-b4fd-82dc2c2f7c21",
  "total_filas_estimadas": 149,
  "url_status": "/api/productos/importar-csv/status/82333dce-8c54-404d-b061-b7de5fca2126"
}
```

#### Respuesta - Procesamiento Síncrono (<100 filas)

```json
{
  "exitosos": 50,
  "fallidos": 0,
  "detalles_fallidos": [],
  "mensaje": "50 productos importados correctamente",
  "procesamiento": "sincrono",
  "productos_creados": [...]
}
```

---

### 2. Consultar Estado del Job

**Endpoint:** `GET /api/productos/importar-csv/status/{job_id}`

**Parámetros de URL:**
| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `job_id` | UUID | Identificador del job de importación |

**Query Parameters (opcionales):**
| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `include_errors` | boolean | Incluir detalles de errores por fila (default: false) |

**Ejemplo:**
```bash
# Sin errores detallados
curl "http://localhost:5008/api/productos/importar-csv/status/82333dce-8c54-404d-b061-b7de5fca2126"

# Con errores detallados
curl "http://localhost:5008/api/productos/importar-csv/status/82333dce-8c54-404d-b061-b7de5fca2126?include_errors=true"
```

#### Respuesta - Job Completado

```json
{
  "estado": "COMPLETADO",
  "exitosos": 0,
  "fallidos": 149,
  "fecha_creacion": "2025-10-18T01:28:55.808656",
  "fecha_finalizacion": "2025-10-18T01:28:59.192186",
  "fecha_inicio_proceso": "2025-10-18T01:28:57.658055",
  "filas_procesadas": 149,
  "job_id": "82333dce-8c54-404d-b061-b7de5fca2126",
  "mensaje": "Importación completada exitosamente",
  "nombre_archivo": "productos_150.csv",
  "progreso": 100.0,
  "reintentos": 0,
  "tiempo_transcurrido_segundos": 1,
  "total_filas": 149,
  "usuario_registro": "tester@demo.com",
  "validaciones": {
    "nota": "Use ?include_errors=true para ver detalles de errores",
    "productos_con_errores": 149,
    "productos_validados_ok": 0,
    "tasa_exito": 0.0
  }
}
```

#### Respuesta - Con Errores Detallados (`?include_errors=true`)

```json
{
  "estado": "COMPLETADO",
  "exitosos": 100,
  "fallidos": 49,
  "job_id": "82333dce-8c54-404d-b061-b7de5fca2126",
  "progreso": 100.0,
  "detalles_errores": {
    "total_errores": 49,
    "errores_capturados": 49,
    "nota": "Mostrando primeros 100 errores",
    "errores": [
      {
        "fila": 2,
        "sku": "SKU-DIS-002",
        "codigo": "SKU_DUPLICADO",
        "error": "Ya existe un producto con el SKU SKU-DIS-002"
      },
      {
        "fila": 5,
        "sku": "SKU-INV-005",
        "codigo": "PRECIO_INVALIDO",
        "error": "El precio debe ser un número positivo"
      }
    ]
  }
}
```

---

### 3. Listar Todos los Jobs de Importación

**Endpoint:** `GET /api/productos/importaciones`

**Respuesta:**
```json
{
  "importaciones": [
    {
      "job_id": "82333dce-8c54-404d-b061-b7de5fca2126",
      "nombre_archivo": "productos_150.csv",
      "estado": "COMPLETADO",
      "progreso": 100.0,
      "exitosos": 100,
      "fallidos": 50,
      "fecha_creacion": "2025-10-18T01:28:55.808656",
      "usuario_registro": "tester@demo.com"
    }
  ],
  "total": 1
}
```

---

### 4. Listar Productos (verificar resultados)

**Endpoint:** `GET /api/productos`

Endpoint estándar para listar todos los productos. Útil para verificar que los productos se importaron correctamente.

---

## 🔄 Flujo de Procesamiento

### Procesamiento Síncrono (< 100 productos)

```
1. Usuario envía CSV
         ↓
2. API recibe y valida formato
         ↓
3. Procesa cada producto (validación + inserción BD)
         ↓
4. Responde con resultados inmediatos
```

**Características:**
- ✅ Respuesta inmediata con resultados completos
- ✅ Ideal para cargas pequeñas y rápidas
- ✅ Sin necesidad de consultar estado
- ⚠️ Puede causar timeout en archivos grandes

---

### Procesamiento Asíncrono (≥ 100 productos)

```
1. Usuario envía CSV
         ↓
2. API valida formato y sube a S3
         ↓
3. API crea ImportJob en BD (estado: EN_COLA)
         ↓
4. API publica mensaje en SQS
         ↓
5. API responde inmediatamente con job_id
         ↓
6. Worker escucha SQS (long polling)
         ↓
7. Worker descarga CSV desde S3
         ↓
8. Worker procesa en lotes (actualiza progreso)
         ↓
9. Worker actualiza ImportJob (estado: COMPLETADO/FALLIDO)
```

**Características:**
- ✅ No bloquea el servidor web
- ✅ Procesa archivos muy grandes sin timeout
- ✅ Progreso actualizado en tiempo real
- ✅ Escalable (múltiples workers)
- ✅ Reintentos automáticos en caso de error

---

## 📊 Estados del ImportJob

| Estado | Descripción |
|--------|-------------|
| `PENDIENTE` | Job creado pero aún no enviado a la cola |
| `EN_COLA` | Mensaje enviado a SQS, esperando procesamiento |
| `PROCESANDO` | Worker está procesando el archivo actualmente |
| `COMPLETADO` | Procesamiento finalizado exitosamente |
| `FALLIDO` | Error crítico durante el procesamiento |

---

## ✅ Validaciones Aplicadas

El sistema valida **automáticamente** cada producto en el CSV:

### Validaciones de Formato
- ✅ **Estructura del CSV**: Columnas obligatorias presentes
- ✅ **Encoding**: UTF-8 con BOM si es necesario
- ✅ **Tamaño**: Límite de 5MB por archivo

### Validaciones de Campos Obligatorios
- ✅ `sku` - No vacío, formato válido
- ✅ `nombre` - No vacío
- ✅ `precio` - Número positivo válido
- ✅ `categoria` - Categoría válida del sistema
- ✅ `proveedor_id` - Proveedor existente en BD

### Validaciones de Unicidad
- ✅ **SKU único**: No debe existir en la base de datos

### Validaciones de Formato de Datos
- ✅ **Precios**: Números válidos con máximo 2 decimales
- ✅ **Fechas**: Formato DD/MM/YYYY y fechas válidas
- ✅ **URLs**: Formato válido para certificaciones (http/https)
- ✅ **Booleanos**: true/false, 1/0, sí/no

### Validaciones de Lógica de Negocio
- ✅ **Certificación automática**: Si se proporciona `url_certificacion`, el campo `tiene_certificacion` se marca como TRUE automáticamente

---

## 🔍 Códigos de Error Comunes

| Código | Descripción | Solución |
|--------|-------------|----------|
| `SKU_DUPLICADO` | El SKU ya existe en la BD | Usar un SKU diferente |
| `CAMPO_REQUERIDO` | Campo obligatorio vacío | Completar el campo |
| `PRECIO_INVALIDO` | Precio no es un número válido | Usar formato numérico (ej: 10.50) |
| `FECHA_INVALIDA` | Fecha con formato incorrecto | Usar formato DD/MM/YYYY |
| `CATEGORIA_INVALIDA` | Categoría no existe | Usar categoría válida del sistema |
| `PROVEEDOR_NO_EXISTE` | ID de proveedor inválido | Verificar que el proveedor exista |
| `URL_INVALIDA` | URL de certificación mal formada | Usar formato http:// o https:// |

---

## 🛠️ Formato del CSV

### Columnas Requeridas

```csv
sku,nombre,descripcion,precio,categoria,proveedor_id,codigo_tipo_producto,fecha_vencimiento,lote,requiere_receta,es_generico,temperatura_almacenamiento,indicaciones,contraindicaciones,efectos_secundarios,dosis_recomendada,url_certificacion_sanitaria,url_ficha_tecnica
```

### Ejemplo de CSV Válido

```csv
sku,nombre,descripcion,precio,categoria,proveedor_id,codigo_tipo_producto,fecha_vencimiento,lote,requiere_receta,es_generico,temperatura_almacenamiento,indicaciones,contraindicaciones,efectos_secundarios,dosis_recomendada,url_certificacion_sanitaria,url_ficha_tecnica
SKU-001,Paracetamol 500mg,Analgésico y antipirético,5.50,Analgésicos,1,MEDICAMENTO,31/12/2025,LOTE-001,false,true,25,Para dolor y fiebre,No usar si alérgico,Náuseas leves,1 tableta cada 8h,https://invima.gov.co/cert/001.pdf,https://docs.com/ficha001.pdf
SKU-002,Ibuprofeno 400mg,Antiinflamatorio,8.00,Antiinflamatorios,1,MEDICAMENTO,30/06/2026,LOTE-002,false,false,25,Dolor e inflamación,Úlcera gástrica,Dolor estomacal,1 tableta cada 12h,,
SKU-003,Vitamina C 1000mg,Suplemento vitamínico,12.50,Vitaminas,2,SUPLEMENTO,31/12/2026,LOTE-003,false,true,25,Reforzar sistema inmune,Ninguna,Ninguno,1 cápsula al día,,
```

### Notas sobre el Formato
- **Separador**: Coma (`,`)
- **Encoding**: UTF-8
- **Campos opcionales**: Pueden estar vacíos (ej: `url_certificacion_sanitaria`)
- **Booleanos**: Aceptan `true/false`, `1/0`, `sí/no`
- **Precios**: Con punto decimal (ej: `5.50`)
- **Fechas**: Formato DD/MM/YYYY

---

## 📈 Monitorización y Troubleshooting

### Ver Logs del Worker

```bash
# Logs en tiempo real
docker-compose logs -f productos-worker

# Últimas 100 líneas
docker-compose logs --tail=100 productos-worker
```

### Ver Logs del API

```bash
# Logs en tiempo real
docker-compose logs -f productos-api

# Últimas 100 líneas
docker-compose logs --tail=100 productos-api
```

### Verificar Estado de Contenedores

```bash
docker-compose ps
```

### Verificar Archivos en S3

```bash
# Listar archivos en el bucket
aws s3 ls s3://medisupply-csv-imports-1760739972/

# Ver contenido de un archivo
aws s3 cp s3://medisupply-csv-imports-1760739972/imports/user/file.csv -
```

### Verificar Mensajes en SQS

```bash
# Ver atributos de la cola
aws sqs get-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/123456/productos-importacion-queue.fifo \
  --attribute-names All
```

---

## 🧪 Casos de Prueba

### Prueba 1: Importación Síncrona Exitosa

**Archivo:** `productos_10.csv` (10 productos)

```bash
curl -X POST "http://localhost:5008/api/productos/importar-csv" \
  -F "usuario_registro=tester@demo.com" \
  -F "archivo=@productos_10.csv"
```

**Resultado Esperado:**
- Respuesta inmediata con 10 productos creados
- `procesamiento: "sincrono"`

---

### Prueba 2: Importación Asíncrona Exitosa

**Archivo:** `productos_150.csv` (150 productos)

```bash
# 1. Enviar CSV
curl -X POST "http://localhost:5008/api/productos/importar-csv" \
  -F "usuario_registro=tester@demo.com" \
  -F "archivo=@productos_150.csv"

# 2. Obtener job_id de la respuesta

# 3. Consultar estado
curl "http://localhost:5008/api/productos/importar-csv/status/{job_id}"
```

**Resultado Esperado:**
- Respuesta inmediata con `job_id`
- Estado inicial: `EN_COLA`
- Estado después de procesar: `COMPLETADO`
- 150 productos creados

---

### Prueba 3: Validación de SKU Duplicado

**Archivo:** `productos_duplicados.csv`

```csv
sku,nombre,precio,categoria,proveedor_id
SKU-001,Producto 1,10.00,Medicamentos,1
SKU-001,Producto 2,15.00,Medicamentos,1
```

**Resultado Esperado:**
- 1 producto exitoso
- 1 producto fallido con error `SKU_DUPLICADO`

---

### Prueba 4: Forzar Procesamiento Asíncrono

**Archivo:** `productos_5.csv` (5 productos)

```bash
curl -X POST "http://localhost:5008/api/productos/importar-csv" \
  -F "usuario_registro=tester@demo.com" \
  -F "archivo=@productos_5.csv" \
  -F "forzar_asincrono=true"
```

**Resultado Esperado:**
- Respuesta con `job_id` aunque el archivo sea pequeño
- `procesamiento: "asincrono"`

---

## 🏗️ Arquitectura Técnica

### Componentes

| Componente | Tecnología | Función |
|------------|------------|---------|
| **API** | Flask 2.3.3 | Recibe requests, valida, coordina |
| **Worker** | Python 3.10 | Procesa CSVs en background |
| **Database** | PostgreSQL 15 | Almacena productos e ImportJobs |
| **S3** | AWS S3 | Almacenamiento temporal de CSVs |
| **SQS** | AWS SQS FIFO | Cola de mensajes ordenada |
| **Docker** | Docker Compose | Orquestación de servicios |

### Configuración Híbrida

- **AWS en la Nube**: S3 + SQS (reales)
- **Servicios Locales**: API + Worker + Postgres (Docker)

Esta arquitectura permite escalar horizontalmente añadiendo más workers sin modificar la infraestructura.

---

## ⚙️ Variables de Entorno

```bash
# Base de datos
DATABASE_URL=postgresql://productos_user:productos_pass@postgres:5432/productos_db

# AWS
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
AWS_S3_BUCKET_NAME=medisupply-csv-imports-1760739972
AWS_SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/123456/productos-importacion-queue.fifo
USE_AWS=true

# Umbrales
CSV_ASYNC_THRESHOLD=100
```

---

## 🚨 Troubleshooting Común

### Problema: Worker no procesa mensajes

**Síntomas:** Jobs quedan en estado `EN_COLA` indefinidamente

**Soluciones:**
1. Verificar que el worker esté corriendo: `docker-compose ps`
2. Revisar logs del worker: `docker-compose logs productos-worker`
3. Verificar credenciales de AWS en `.env`
4. Verificar conectividad a SQS

---

### Problema: Error "AWS no configurado"

**Síntomas:** Respuesta `AWS_NO_DISPONIBLE`

**Soluciones:**
1. Verificar que `USE_AWS=true` en `.env`
2. Verificar credenciales de AWS válidas
3. Reiniciar contenedores: `docker-compose restart`

---

### Problema: Todos los productos fallan

**Síntomas:** `exitosos: 0`, `fallidos: N`

**Soluciones:**
1. Consultar errores con `?include_errors=true`
2. Verificar formato del CSV (encoding, separadores)
3. Verificar que proveedores existan en BD
4. Verificar categorías válidas

---

## 📚 Referencias

- [Documentación de AWS S3](https://docs.aws.amazon.com/s3/)
- [Documentación de AWS SQS](https://docs.aws.amazon.com/sqs/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Flask](https://flask.palletsprojects.com/)

---

