# Documentación API MedSupply

---

## Características Principales

- **Gestión de usuarios**: Registro y autenticación de usuarios.
- **Gestión de vendedores y proveedores**: Registro y consulta de vendedores y proveedores.
- **Gestión de productos**: Registro individual y masivo de productos farmacéuticos, incluyendo carga de certificaciones.
- **Autenticación**: Endpoints protegidos mediante tokens Bearer.

---

## Autenticación

La mayoría de los endpoints requieren un token Bearer. Obtén un token mediante el endpoint de login y configúralo como la variable de entorno `auth_token`.

### Endpoint: Login

- **Método:** POST  
- **URL:** `{{url_web}}/auth/login`  
- **Body (JSON):**
  ```json
  {
    "email": "usuario@ejemplo.com",
    "password": "tu_contraseña"
  }
  ```
- **Respuesta exitosa (200 OK):**
    ```json
        {
            "data": {
                "access_token":"token",
                "user": {
                    "apellido": "MediSupply",
                    "created_at": "",
                    "email": "admin@medisupply.com",
                    "id": 1,
                    "is_active": true,
                    "nombre": "Admin",
                    "rol": "gerente",
                    "updated_at": ""
                }
            },
            "message": "Usuario creado exitosamente"
        }
    ```

## Gestión de Usuarios

### Registro de Usuario

- **Método:** POST  
- **URL:** `{{url_web}}/auth/signup`  
- **Body (JSON):**
  ```json
  {
    "email": "usuario@ejemplo.com",
    "password": "tu_contraseña",
    "nombre": "Nombre",
    "apellido": "Apellido",
    "rol": "gerente|vendedor|cliente"
  }
  ```
- **Respuesta exitosa (201 Created):**
  ```json
     {
        "data": {
            "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVzaCI6ZmFsc2UsImlhdCI6MTc2MTM0MTQ5MiwianRpIjoiMGU3MDQxODAtMWFlYi00MTY2LWE3MjAtNDllMzhjYTZmOGRhIiwidHlwZSI6ImFjY2VzcyIsInN1YiI6IjEiLCJuYmYiOjE3NjEzNDE0OTJ9.wXG05UNIeugjERN7MCXZ8WXxbbxINfe07hn8fBvQQoA",
            "user": {
                "apellido": "MediSupply",
                "created_at": "2025-10-24T21:27:42.217376",
                "email": "admin@medisupply.com",
                "id": 1,
                "is_active": true,
                "nombre": "Admin",
                "rol": "gerente",
                "updated_at": "2025-10-24T21:27:42.217378"
            }
        },
        "message": "Login exitoso"
    }
  ```

---

## Gestión de Proveedores

### Registrar Proveedor

- **Método:** POST  
- **URL:** `{{url_web}}/proveedor`  
- **Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer <auth_token>`
- **Body (form-data):**

|key|value|
|---|-----|
|nombre|Insumos Médicos Globales S.A.S.|
|nit|900123412|
|pais|Colombia|
|direccion|Carrera 15 # 88 - 35, Oficina 301, Bogotá|
|nombre_contacto|Ana Sofía Rodríguez|
|email|contacto.compras@imglobales.com|
|telefono|573101234567|
|certificacione|archivo|

- **Respuesta exitosa (201 Created):**
  ```json
    {
        "data": {
            "created_by_user_id": "1",
            "data": {
                "certificaciones": [
                    {
                        "fecha_subida": "2025-10-24T22:01:51.353171",
                        "id": 1,
                        "nombre_archivo": "DocumentoPrueba.pdf",
                        "tamaño_archivo": 63696,
                        "tipo_certificacion": "sanitaria"
                    }
                ],
                "direccion": "Carrera 15 # 88 - 35, Oficina 301, Bogotá",
                "email": "contacto.compras@imglobales.com",
                "estado": "Activo",
                "fecha_registro": "2025-10-24T22:01:51.349117",
                "id": 1,
                "nit": "900123412",
                "nombre": "Insumos Médicos Globales S.A.S.",
                "nombre_contacto": "Ana Sofía Rodríguez",
                "pais": "Colombia",
                "telefono": "573101234567"
            },
            "mensaje": "Proveedor registrado exitosamente"
        }
    }
  ```

### Obtener Lista de Proveedores

- **Método:** GET  
- **URL:** `{{url_web}}/proveedor`  
- **Headers:**
  - `Authorization: Bearer <auth_token>`
 - Filtros: se puede filtrar por query params   
- **Respuesta exitosa (200 OK):**
  ```json
      {
        "data": [
            {
                "direccion": "Carrera 15 # 88 - 35, Oficina 301, Bogotá",
                "email": "contacto.compras@imglobales.com",
                "estado": "Activo",
                "estado_certificacion": "vigente",
                "fecha_registro": "2025-10-24T22:01:51.349117",
                "id": 1,
                "nit": "900123412",
                "nombre": "Insumos Médicos Globales S.A.S.",
                "nombre_contacto": "Ana Sofía Rodríguez",
                "pais": "Colombia",
                "telefono": "573101234567",
                "total_certificaciones": 1
            }
        ],
        "mensaje": "Proveedores obtenidos exitosamente",
        "paginacion": {
            "pagina": 1,
            "por_pagina": 20,
            "total": 1,
            "total_paginas": 1
        }
    }
  ```
## Gestión de Vendedores

### Registrar Vendedor

- **Método:** POST  
- **URL:** `{{url_web}}/vendedor`  
- **Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer <auth_token>`
- **Body (JSON):**
    ```json
    {
        "nombre": "Carlos",
        "apellidos":"Ramírez",
        "correo": "carlos.ramirez@medisupply.com",
        "telefono": "+57 320 555 1234",
        "direccion": "Carrera 10 #20-30, Medellín",
        "zona_asignada": "Antioquia",
        "estado": "Activo"
    }
    ```
- **Respuesta exitosa (201 Created):**
```json
  {
    "apellidos": "Ramírez",
    "correo": "carlos.ramirez@medisupply.com",
    "estado": "Activo",
    "fechaActualizacion": "2025-10-24T22:23:03.022576",
    "fechaCreacion": "2025-10-24T22:23:03.022576",
    "id": "9972f196-a300-406d-a2b0-ad39a57e7215",
    "nombre": "Carlos",
    "telefono": "+57 320 555 1234",
    "usuarioActualizacion": null,
    "usuarioCreacion": "sistema",
    "zona": null
    }
 ```
---

## Gestión de Productos

### Registrar Producto Farmacéutico

- **Método:** POST  
- **URL:** `{{url_web_producto}}/producto`  
- **Headers:**
  - `Content-Type: multipart/form-data`
  - `Authorization: Bearer <auth_token>`
- **Body (form-data):**
  - `nombre`: Nombre del producto
  - `codigo_sku`: Código SKU
  - `categoria`: Categoría (ejemplo: medicamento)
  - `precio_unitario`: Precio unitario
  - `condiciones_almacenamiento`: Condiciones de almacenamiento
  - `fecha_vencimiento`: Fecha de vencimiento (DD/MM/AAAA)
  - `proveedor_id`: ID del proveedor
  - `usuario_registro`: Email del usuario que registra
  - `tipo_certificacion`: Tipo de certificación (ejemplo: INVIMA)
  - `fecha_vencimiento_cert`: Fecha de vencimiento de la certificación (DD/MM/AAAA)
  - `certificacion`: Archivo PDF de la certificación
- **Respuesta exitosa (201 Created):**
  ```json
  {
    "id": 1,
    "nombre": "Paracetamol 500mg",
    "codigo_sku": "MED-PARA-500",
    "categoria": "medicamento",
    "precio_unitario": 15.50,
    "condiciones_almacenamiento": "Almacenar en lugar fresco y seco...",
    "fecha_vencimiento": "15/12/2026",
    "proveedor_id": 1,
    "usuario_registro": "admin@medisupply.com",
    "tipo_certificacion": "INVIMA",
    "fecha_vencimiento_cert": "30/06/2027",
  }
  ```

### Registro Masivo de Productos (Batch)

- **Método:** POST  
- **URL:** `{{url_web_producto}}/producto-batch`  
- **Headers:**
  - `Content-Type: multipart/form-data`
  - `Authorization: Bearer <auth_token>`
- **Body:** Similar al registro individual, pero para múltiples productos en un solo request.
- **Respuesta exitosa (201 Created):** Lista de productos registrados.
