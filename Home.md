# Acuerdos:

- Cada micro está dividido en carpetas independientes. (ej: bff-medidador, productos, vendedores, etc)
- Workflow: Gitflow (main - develop - feature-branch)
- Toda creación de recursos es con POST
- Consultas con GET
- Los APIs deben estar con camel case
- Las BD deben estar con snake case
- La autenticación del front con el backend debe ser con JWT.


### Response

JSON OBJECT

```json
{
"data": {}
}
```

JSON ARRAY

```json
{
"data": []
}
```

### Error

```json
{
"mensaje":"Este es un mensaje de error",
"codigo":"MENSAJE_ERROR"
}
```


# Web BFF

El backend para el canal Web se divide en 2 componentes:

[Mediador Web](Mediador-Web)

[Producto Inventario](Producto-Inventario)


# Microservicios

El backbone del bakend están divido en microservicos:

[Microservicio Proveedores](Micro-Proveedores)

[Microservicio Vendedores](Micro-Vendedores)

[Microservicio Productos](Microservicio-productos)