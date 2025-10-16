
# Documentación de Mediador Web y Producto Inventario Web

## mediador-web

### Endpoints principales

#### Health Check
- **GET /health**
  - **Request:**  Sin parámetros.
  - **Response:**
    ```
    OK
    ```
    Status: `200 OK`

#### Autenticación

- **POST /auth/signup**
  - **Request:**
    ```json
    {
      "username": "usuario1",
      "email": "usuario1@email.com",
      "password": "secreto123"
    }
    ```
  - **Response (201):**
    ```json
    {
      "id": "123",
      "username": "usuario1",
      "email": "usuario1@email.com"
    }
    ```
  - **Errores:**
    ```json
    {
      "error": "El usuario ya existe",
      "codigo": "USUARIO_DUPLICADO"
    }
    ```

- **POST /auth/login**
  - **Request:**
    ```json
    {
      "username": "usuario1",
      "password": "secreto123"
    }
    ```
  - **Response (200):**
    ```json
    {
      "access_token": "<jwt_token>",
      "user": {
        "id": "123",
        "username": "usuario1"
      }
    }
    ```
  - **Errores:**
    ```json
    {
      "error": "Credenciales inválidas",
      "codigo": "CREDENCIALES_INVALIDAS"
    }
    ```

#### Proveedores

- **POST /proveedor**
  - **Request:**
    Formulario `form-data`:
    - `nombre` (str)
    - `nit` (str)
    - `direccion` (str)
    - `telefono` (str)
    - `email` (str)
    - `certificacion` (file)
  - **Response (201):**
    ```json
    {
      "data": {
        "id": "prov-001",
        "nombre": "Proveedor S.A.",
        "nit": "900123456",
        "email": "contacto@proveedor.com"
      }
    }
    ```
  - **Errores:**
    ```json
    {
      "error": "Ya existe un proveedor con ese NIT",
      "codigo": "NIT_DUPLICADO"
    }
    ```

#### Vendedores

- **POST /vendedor**
  - **Request:**
    ```json
    {
      "nombre": "Juan Pérez",
      "cedula": "123456789",
      "email": "juan@empresa.com"
    }
    ```
  - **Response (201):**
    ```json
    {
      "id": "vend-001",
      "nombre": "Juan Pérez",
      "email": "juan@empresa.com"
    }
    ```
  - **Errores:**
    ```json
    {
      "error": "Ya existe un vendedor con esa cédula",
      "codigo": "CEDULA_DUPLICADA"
    }
    ```

---

## producto-inventario-web

### Endpoints principales

#### Health Check
- **GET /health**
  - **Request:**  Sin parámetros.
  - **Response:**
    ```
    OK
    ```
    Status: `200 OK`

#### Productos

- **POST /producto**
  - **Request:**
    Formulario `form-data`:
    - `nombre` (str)
    - `codigo_sku` (str)
    - `categoria` (str)
    - `precio_unitario` (float)
    - `condiciones_almacenamiento` (str)
    - `fecha_vencimiento` (str, YYYY-MM-DD)
    - `proveedor_id` (str)
    - `certificacion` (file)
  - **Response (201):**
    ```json
    {
      "data": {
        "id": "prod-001",
        "nombre": "Paracetamol",
        "codigo_sku": "MED-PARA-500",
        "categoria": "Medicamento",
        "precio_unitario": 500,
        "proveedor_id": "prov-001"
      }
    }
    ```
  - **Errores controlados (400):**
    - Campos faltantes:
      ```json
      {
        "error": "Campos faltantes: nombre, categoria",
        "codigo": "CAMPOS_FALTANTES"
      }
      ```
    - SKU duplicado:
      ```json
      {
        "error": "Ya existe un producto registrado con el SKU MED-PARA-500",
        "codigo": "SKU_DUPLICADO",
        "sku": "MED-PARA-500"
      }
      ```
    - Archivos faltantes:
      ```json
      {
        "error": "No se proporcionaron archivos de certificación",
        "codigo": "ARCHIVOS_FALTANTES"
      }
      ```
  - **Error inesperado (500):**
    ```json
    {
      "error": "Error interno del servidor",
      "codigo": "ERROR_INESPERADO"
    }
    ```

---

## Notas técnicas generales
- Todos los endpoints protegidos requieren JWT.
- Los errores controlados se propagan al cliente con su código y mensaje específico.
- El usuario autenticado se asocia como `usuario_registro` en productos y como creador en proveedores/vendedores.
- La validación de datos y archivos se realiza antes de delegar la lógica al microservicio externo.

---
