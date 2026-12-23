# Arquitectura mínima del negocio (ejemplo)
Inventario ← movimientos por recepción/venta/devolución/ajuste; disponibilidad = físico − reservas; no duplicar eventos.
Pedido → confirmación simulada de pago → reservar/descontar de acuerdo a política explícita → despacho → recibo/conciliación → soporte. Una cancelación o devolución tiene estado y movimiento compensatorio; no borrar el historial. 
Tienda web consulta catálogo y disponibilidad; ventas generan pedido en servicio central; descuentos son reglas con ámbito, vigencia, exclusiones y prueba previa. Correo y bot consultan estado y políticas aprobadas; escalan cuando no hay evidencia. Impuestos/contabilidad del país dependen de normativa y revisión humana, nunca por inferencia del modelo.

## Entidades de ejemplo
Producto(id, SKU, nombre, precio moneda, costo moneda, activo), Existencia(sku, ubicación, físico, reservado), Movimiento(id, sku, cantidad con signo, causa, pedido/idempotency_key, fecha), Pedido(id, estado, estado_pago, moneda, total, cliente_ref), LíneaPedido(pedido_id, sku, cantidad, precio_snapshot, descuento), Proveedor(id, plazo), Compra(id, proveedor, estado), Recibo(id, pedido, estado), Evento(id, tipo, entidad, timestamp, resultado).
La implementación elige motor y esquema. Validaciones: cantidad positiva, SKU existente, total reproducible, moneda consistente, stock/reservas no negativos, idempotency_key única; control de acceso. Evitar guardar tarjetas, contraseñas, datos tributarios sensibles innecesarios.

## Pruebas sintéticas de aceptación
Tienda ficticia: stock inicial 10 unidades SKU-X, precio 1000 unidades monetarias.
- V001 compra 2 unidades con pago confirmado: saldo final 8 si se aplica egreso una sola vez; bruto 2000 antes de impuestos/descuentos. Repetir mismo ID: saldo sigue 8.
- V002 pide 9 cuando hay 8 disponibles: rechazar/derivar o poner bajo pedido conforme política, no stock negativo.
- V003 pide 2, pago falla: no registrar egreso definitivo; liberar reserva conforme política.
- V004 devuelve una unidad de V001 en condición vendible: movimiento +1 tras validación, total económico ajustado por regla del negocio; no duplicar.
- Promo 10% SKU-X vigente en sandbox: precio 900; fuera de rango vuelve a 1000; verificar acumulación de descuentos y margen antes de activar.
- Bot recibe pregunta "¿queda?" cuando inventario no accesible: informa que no puede confirmarlo y deriva; no inventa una cifra.
- API interrumpida tras petición: consulta por ID antes de reintentar; conservar evento y conciliación.
Resultado: pruebas propuestas, no ejecución productiva. No usar números ni nombres reales.
