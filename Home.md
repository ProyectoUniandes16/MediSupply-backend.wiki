# Acuerdos:

- Cada micro está dividido en carpetas independientes. (ej: bff-medidador, productos, vendedores, etc)
- Workflow: Gitflow (main - develop - feature-branch), la rama main será la rama de release y cada commit en el será por squash siempre desde develop con versionamiento X.Y.Z X= MAJOR Y= MINOR Z= PATCH
- Toda creación de recursos es con POST
- Consultas con GET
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


## Releación de pruertos

|Nombre | Puerto |
|-------|--------|
|Autenticación| 5001|
|Mediador web| 5002|
|Producto Inventario web| 5003|
|Mediador movil| 5004 |
|Producto Inventario movil| 5005|
|Proveedores | 5006|
|Vendedores | 5007|
|Productos|5008|
|Inventario|5009|
|Clientes|5010|
|Redis|5011|
|Pedidos|5012|
|Logística|5013|

-------------------------------
# Documentación semanal

[Semana 1](Semana-1)
[Semana 2](Semana-2)