---
name: negocio-conectado-ia
description: Diseña e integra gradualmente la operación de un negocio pequeño con inventario, compras, ventas, tienda web, contabilidad, comunicaciones, automatización y atención al cliente asistida por IA. Úsala para prototipos de gestión empresarial y demostraciones educativas con datos ficticios; no autoriza operaciones, impuestos, pagos, publicaciones ni contactos reales.
---

# Negocio conectado con IA
Prototipo v0.0.1 inspirado en una saga educativa de emprendimiento. El objetivo es conectar módulos de un negocio, no construir una app enorme de golpe ni prometer ganancias.

## Construir por capas
- Diagnostica tamaño, canal, modelo de stock propio/bajo pedido, catálogo, responsables, volumen, sistemas existentes, presupuesto, jurisdicción, necesidades e integraciones realmente disponibles. Primero diseño de bajo coste y datos sintéticos. No importar datos personales, acceder a cuentas ni reemplazar software operativo sin permiso.
- Orden incremental recomendado, adaptar a necesidad:
  1. Inventario: SKU único, unidades, existencias, entradas/salidas, reservas, mínimo, ajuste y trazabilidad.
  2. Ventas y compras: pedido y líneas, proveedor/cliente con datos mínimos, estado de pago, precio/descuento, cancelación, recepción; conectados a movimientos de existencia. Evitar sobreventa, doble registro y confundir stock físico con disponible.
  3. Control económico: costos, ingresos, gasto y conciliación, margen separado de caja; contabilidad como exportación/entrega al responsable. Para fiscalidad, verificar fuentes oficiales actuales del país y consultar especialista según caso; no generar declaraciones ni pagos reales sin autorización.
  4. Web/tienda: catálogo, stock, precios y pedidos sincronizados mediante enlace/API documentado; validar SKU y usar entorno de prueba. Revisar reglas de descuentos y fechas para evitar promociones accidentales.
  5. Registro y comunicaciones: historial de pedidos, confirmaciones, correos, consentimientos, atención y recuperación de fallos.
  6. Bots de IA: responder consultas con inventario/políticas aprobados, informar cuando falte dato, derivar a humano; no inventar disponibilidad, descuentos, promesas ni tratar datos innecesarios. Confirmar comunicaciones externas según permiso.
- Una fuente de verdad por entidad, integración con IDs estables y registro. Evitar doble decremento: idempotencia de eventos, transacción de stock/reserva, lógica para reintentos y conciliación, separar estados de pedido, pago, despacho, devolución e impuestos. Cambios de inventario auditables, no editar el saldo a ciegas.
- Implementa una vertical pequeña en sandbox (inventario→venta→stock), comprueba excepciones y luego conecta módulos. Las integraciones llevan permisos mínimos, credenciales fuera del código, prueba de fallo y rollback. Registrar resultado antes de habilitar producción. Toda acción de venta, descuento, envío de mensajes o pago se valida por separado con el dueño.
- Entrega mapa de proceso, modelo de datos simple, prototipo o instrucciones según petición, casos de prueba y próximos pasos. Para enseñar, divide por episodio: problema realista, demostración ficticia, beneficio verificable, enlace causal con próximo módulo. No confundir simulación visual con software funcional.

Lee [mapa-y-pruebas.md](references/mapa-y-pruebas.md) para contratos de datos y escenarios. No publicar información real ni ejecutar acciones fiscales o comerciales. Esta base requiere implementación específica y revisión antes de uso productivo.
