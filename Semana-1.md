
# Semana 1

## Pruebas

### 1. Información General del Reporte

| Campo | Detalle |
| :--- | :--- |
| **Proyecto** | MediSupply |
| **Versión del SW** | 1.0.0 |
| **Iteración** | 1: Pruebas de Fundación y Componentes Core |
| **Duración de la Iteración** | 2 semanas (Coincide con Sprint 1) |
| **Objetivo de la Iteración** | Validar la arquitectura base y las funcionalidades críticas, asegurando una cobertura de al menos el 80% de código. |
| **Fecha de Inicio** | 16/08/2025 |

---

### 2.Planificación de Actividades (Semana 1)

El esfuerzo de la primera semana se centró en la creación intensiva de pruebas unitarias y el establecimiento de la base para la automatización de la integración.

| Nivel (TNT) | Tipo (TNT) | Técnica | Actividad Clave |
| :--- | :--- | :--- | :--- |
| **Unidad** | Funcional| API de automatización| Creación de pruebas unitarias para todos los componentes core (Microservicios y BFFs). |
| **Integración** | Funcional | Manual (Colecciones Postman) | Configuración del ambiente de pruebas (URLs) y desarrollo de la Colección de Postman para validar APIs. |
| **Infraestructura** | No Funcional | - | Creación de los **Pipelines** para la ejecución automatizada de pruebas en CI. |

---

### 3. Reporte de Cobertura de Pruebas Unitarias (KPI Principal)

El objetivo de cobertura de la Iteración 1 ha sido **CUMPLIDO** para todos los módulos.

| Módulo/Microservicio | Cobertura Requerida | **Cobertura Alcanzada** | Resultado |
| :--- | :--- | :--- | :--- |
| `mediador-web` | 80% | **98.47%** | 43 passed |
| `proveedores_microservice` | 80% | **96.11%** | 102 passed, 1 warning |
| `auth-usuario` | 80% | **94.41%** | 30 passed |
| `producto-inventario-web` | 80% | **94.31%** | 24 passed |
| `vendedores_microservice` | 80% | **88.26%** | 36 passed, 9 warnings |
| `productos_microservice` | 70% | **70.27%** | 45 passed |

### Conclusiones de Calidad

* **Éxito Global de Cobertura:** Todos los microservicios han alcanzado o superado su umbral de cobertura de código[cite: 1].
* **Margen Mínimo en Productos:** El `productos_microservice` cumple el requisito de forma ajustada con 70.27%[cite: 1], lo que sugiere priorizar la adición de más casos en la próxima semana.
* **Riesgo de Deuda Técnica:** El `vendedores_microservice` presenta **9 advertencias** de tipo `LegacyAPIWarning`[cite: 1]. Esto indica el uso de la función obsoleta `Query.get()` de SQLAlchemy, lo cual debe corregirse migrando a `Session.get()` para evitar problemas de regresión o fallos futuros en la Iteración 2[cite: 1].

---

### 4. Check de Pruebas de Integración (Postman)

La colección de Postman, definida en la Estrategia de Pruebas para validar la integración[cite: 123, 133], está configurada y lista para su ejecución formal.

| Flujo Funcional Cubierto [cite: 1, 2] | Detalle de la Configuración [cite: 1] | Estado |
| :--- | :--- | :--- |
| **Health Checks** | Rutas de salud definidas para `Mediador Web` (5002) y `Producto-Inventario Web` (5003). | **OK** |
| **Autenticación** | `Signup` y `Login` configurados para obtener y guardar automáticamente el `access_token` en una variable de colección. | **OK** |
| **Flujos de Creación Core** | Incluye `Crear Proveedor` (HU KAN-91) y `Crear Producto Individual`, que guardan sus respectivos IDs (`proveedor_id`, `producto_id`) para encadenar las pruebas. | **OK** |
| **Validaciones Negativas** | Se han definido tests automáticos para casos de error críticos, como SKU Duplicado (409) , Proveedor Inexistente (404) , y Datos Incompletos (400). | **OK** |
