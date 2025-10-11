# Mediador Web BFF

## Descripción General
El **Mediador Web** es un Backend for Frontend (BFF) desarrollado en Python con Flask. Su función principal es actuar como intermediario entre el frontend y los microservicios del sistema MediSupply, centralizando la lógica de autenticación y la orquestación de solicitudes a los servicios de proveedores y otros módulos.

## Características Principales
- **Health check**: Endpoint `/health` para verificar el estado del servicio.
- **Autenticación JWT**: Endpoints `/auth/signup` y `/auth/login` para registro e inicio de sesión de usuarios, gestionando tokens JWT.
- **BFF para proveedores**: Endpoint `/proveedor` que recibe solicitudes del frontend y las reenvía al microservicio de proveedores, validando el JWT.
- **Arquitectura modular**: Uso de blueprints para separar la lógica de autenticación, proveedores y health check.
- **Configuración flexible**: Soporte para variables de entorno y configuración centralizada.

## Estructura de Carpetas
```
mediador-web/
├── src/
│   ├── __init__.py          # Factory function de la app Flask
│   ├── config/
│   │   └── config.py        # Configuración de la app
│   ├── blueprints/
│   │   ├── auth.py          # Endpoints de autenticación
│   │   ├── proveedores.py   # Endpoints BFF para proveedores
│   │   └── health.py        # Endpoint de health check
│   └── services/
│       ├── auth.py          # Lógica de negocio de autenticación
│       └── proveedores.py   # Lógica de negocio de proveedores
├── app.py                   # Entry point de la app
└── test/                    # Pruebas unitarias
```

## Endpoints Principales


- **POST `/auth/signup`**  
  Registra un nuevo usuario.
  
  **Request:**
  ```json
  {
    "email": "usuario@ejemplo.com",
    "password": "password123",
    "nombre": "Juan",
    "apellido": "Pérez"
  }
  ```
  **Response:**
  ```json
  {
    "access_token": "<jwt_token>",
    "user": {
      "id": 1,
      "email": "usuario@ejemplo.com",
      "nombre": "Juan",
      "apellido": "Pérez"
    }
  }
  ```

- **POST `/auth/login`**  
  Inicia sesión de usuario.
  
  **Request:**
  ```json
  {
    "email": "usuario@ejemplo.com",
    "password": "password123"
  }
  ```
  **Response:**
  ```json
  {
    "access_token": "<jwt_token>",
    "user": {
      "id": 1,
      "email": "usuario@ejemplo.com",
      "nombre": "Juan",
      "apellido": "Pérez"
    }
  }
  ```

- **POST `/proveedor`**  
  Crea un proveedor a través del BFF.
  
  **Headers:**
  ```
  Authorization: Bearer <jwt_token>
  ```
  **Request:**
  ```json
  {
    "nombre": "Proveedor ABC",
    "email": "contacto@proveedor.com",
    "telefono": "+1234567890",
    "nit": "900123456-7"
  }
  ```
  **Response:**
  ```json
  {
    "id": 10,
    "nombre": "Proveedor ABC",
    "email": "contacto@proveedor.com",
    "telefono": "+1234567890",
    "nit": "900123456-7",
    "estado": "activo"
  }
  ```

- **GET `/health`**  
  Verifica el estado del servicio.
  
  **Response:**
  ```json
  {
    "status": "ok"
  }
  ```