POST /visitas-vendedor

{
  "cliente_id": 101,
  "vendedor_id": "b3d2fb56-9e2f-4f8b-8caf-1234567890ab",
  "fecha_visita": "2025-12-10",
  "estado": "pendiente", // Valores permitidos: pendiente, en progreso, finalizado",
  "nombre_contacto": "Laura Díaz", // opcional
  "latitud": 4.6482837, // opcional
  "longitud": -74.247894, // opcional
  "fecha_fin_visita": "2025-12-10T15:45:00Z", // opcional
  "comentarios": "Visita para revisar inventario inicial" // opcional
}

PATCH /visitas-vendedor/<id>

{
  "estado": "finalizado",
  "comentarios": "Visita completada, se entregó material."
}