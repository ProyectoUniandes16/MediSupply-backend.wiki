# Microservicio: Pedidos

Esta página documenta el microservicio "pedidos" y está pensada para la wiki del proyecto.

## Resumen

El microservicio de Pedidos se encarga de registrar y listar pedidos dentro del ecosistema. Está implementado en Flask y utiliza SQLAlchemy para persistencia. En producción puede ejecutarse detrás de Gunicorn y un proxy (nginx).

Componentes principales:
- `src/blueprints/pedidos.py` — Endpoints HTTP (Blueprint de Flask).
- `src/services/pedidos.py` — Lógica de negocio: registro y listado de pedidos.
- `src/models/pedios.py` — Modelo `Pedido` (tabla `pedidos`).
- `src/models/pedidos_productos.py` — Modelo `PedidoProducto` (tabla `pedido_producto`).

## Contrato / Endpoints

Todos los endpoints devuelven JSON y usan códigos HTTP estándar.

### POST /pedido
Registrar un nuevo pedido.

- URL: `/pedido`
- Método: `POST`
- Body (JSON):
  - `cliente_id` (int, requerido)
  - `total` (float, requerido, > 0)
  - `productos` (lista, requerido, mínimo 1 elemento). Cada elemento:
    - `id` (int)
    - `cantidad` (int)
    - `precio` (float)
  - `vendedor_id` (opcional)

Ejemplo de body:

```json
{
  "cliente_id": 42,
  "total": 25.5,
  "productos": [
    { "id": 7, "cantidad": 2, "precio": 12.75 }
  ],
  "vendedor_id": "v123"
}
```

Respuestas:
- 201 Created: devuelve el pedido creado como JSON (incluye `id`, `cliente_id`, `total`, `vendedor_id`, `fecha_pedido`, etc.).
- 400 Bad Request: cuando faltan campos o violan reglas de negocio (errores con códigos: `TOTAL_MENOR_CERO`, `PRODUCTOS_VACIO`, etc.).
- 500 Internal Server Error: error inesperado al persistir (código `ERROR_GUARDAR_PEDIDO`).

### GET /pedidos
Listar pedidos. Soporta filtros por query params.

- URL: `/pedidos`
- Método: `GET`
- Query params (opcionales):
  - `vendedor_id` (string/int) — filtra por vendedor (almacenado como string en la BD).
  - `cliente_id` (int) — filtra por cliente.

Ejemplos:
- `/pedidos` — devuelve todos los pedidos.
- `/pedidos?vendedor_id=v123` — devuelve solo los pedidos del vendedor `v123`.
- `/pedidos?cliente_id=42` — devuelve solo los pedidos del cliente `42`.

Respuesta:
- 200 OK: lista de pedidos (cada pedido con las mismas claves que `Pedido.to_dict()`).
- 400/500: en caso de errores, se devuelve un JSON con el error y un código de error interno.

Notas sobre el filtrado:
- Si `vendedor_id` se proporciona se compara como `string` porque la columna `vendedor_id` del modelo está definida como `String`.
- Si `cliente_id` es convertible a entero se compara como `int`.

## Modelos (resumen)

### Pedido (`src/models/pedios.py`)
Campos principales:
- `id` (int, PK)
- `cliente_id` (int, not null)
- `vendedor_id` (string, nullable)
- `fecha_pedido` (datetime)
- `estado` (string, default 'pendiente')
- `total` (float)
- `created_at`, `updated_at`

Métodos utiles:
- `to_dict()` — serializa el pedido a JSON.
- `save()` — persiste en la DB.

### PedidoProducto (`src/models/pedidos_productos.py`)
Campos principales:
- `id` (int, PK)
- `pedido_id` (int)
- `producto_id` (int)
- `cantidad` (int)
- `precio` (float)

## Variables de entorno y configuración

Las configuraciones principales se obtienen de la app Flask. Para ejecutar localmente en pruebas se utiliza SQLite en memoria. En producción se espera una `SQLALCHEMY_DATABASE_URI` apuntando a un Postgres u otra BD.

Recomendadas al ejecutar en dev/prod:
- `FLASK_ENV` (opcional)
- `SQLALCHEMY_DATABASE_URI` — URI de la base de datos
- `SECRET_KEY` / JWT config — si se integran controles de acceso

## Cómo ejecutar localmente

1. Crear entorno virtual e instalar dependencias (desde la raíz del microservicio):

```bash
cd pedidos_microservice
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Ejecutar tests:

```bash
pytest -q
```

3. Ejecutar la aplicación en modo desarrollo (ejemplo mínimo):

```bash
export FLASK_APP=app.py
export FLASK_ENV=development
export SQLALCHEMY_DATABASE_URI=sqlite:///dev.db  # o la URI deseada
flask run --port=5000
```

En producción se recomienda usar Gunicorn (ya incluido en requirements):

```bash
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

## Códigos de error útiles

- `TOTAL_MENOR_CERO` — total inválido (<= 0).
- `PRODUCTOS_VACIO` — petición contiene lista vacía de productos.
- `ERROR_GUARDAR_PEDIDO` — error al persistir el pedido o sus productos.
- `ERROR_LISTAR_PEDIDOS` — error al recuperar pedidos (nuevo código de listados).
- `ERROR_INTERNO_SERVIDOR` — usado por el blueprint para errores inesperados.
