# Caso completamente ficticio: preparación de pedidos en Librería Aurora
No representa una empresa ni sistema real. El caso sirve para demostrar el método, no para establecer reglas universales.

Objetivo: comprobar que un pedido simulado tiene cantidades disponibles y cerrarlo o derivarlo sin registrar una salida incorrecta. Alumno: persona nueva. Insumos: pedido de ejemplo, libro de movimientos ficticio, inventario y estado de pago simulados. Salida: estado y evidencia.

## SOP
1. Localizar pedido por ID único; si ya está cerrado, leer historial y no repetir el egreso.
2. Confirmar SKU y cantidades positivas. Si faltan datos, marcar pendiente de corrección; no inferir.
3. Confirmar que el estado de pago simulado es confirmado. Si no, dejar pendiente.
4. Comparar cantidades con existencias disponibles. Si alguna no alcanza, derivar faltante; no registrar egreso parcial sin regla explícita.
5. En la simulación, aplicar el egreso con ID del pedido y verificar que saldo no queda negativo y que el ID figura una sola vez.
6. Cerrar pedido y registrar resultado; si verificación falla, detener, conservar evidencia y escalar.

## Casos de práctica
Todas las ejecuciones aisladas comienzan con cuaderno 8 y lápiz 12, sin reservas.
- A001: 2 cuadernos + 3 lápices, pago confirmado, abierto. Resultado: cerrar; stock 6/9.
- A002: 9 cuadernos, pago confirmado, abierto. Resultado: marcar faltante, stock 8/12.
- A003: 2 lápices, pago no confirmado. Resultado: pendiente, stock 8/12.
- A004: pedido ya cerrado con egreso registrado y stock actual 7/12. Resultado: no duplicar, stock 7/12.
- A005: SKU ausente, pago confirmado. Resultado: pendiente corrección, stock 8/12.
- A006: 1 cuaderno, pago confirmado, error simulado al verificar registro. Resultado: detener y escalar, no reintentar hasta conocer estado del egreso.

## Guion de demostración (~60 s, ajustar a narración)
0–5 pregunta: ¿cómo evitar que salga un pedido dos veces?; 5–15 pantalla ficticia, ID/SKU/estado; 15–28 validación de pago y stock; 28–40 comparación con caso sin stock; 40–50 registro único y saldo; 50–60 cierre y escalamiento. No mostrar información real.

## Rúbrica de ejemplo
5 criterios de 0–2: localizar/validar pedido, comprobar pago, comparar existencias, controlar egreso único, cerrar/derivar correctamente. Objetivo piloto: ≥8/10 y ningún error crítico (egreso duplicado, saldo negativo, egreso sin pago ni regla). Requiere revisión humana. Al fallar, practicar el escenario específico y volver a evaluar con un escenario equivalente.

## Comprobación
Valores calculables: A001 8−2=6 y 12−3=9. A002 no egresa 9 de 8. A003/A005 no tienen salida. A004 no aplica decremento repetido. A006 detiene flujo: no presupone si el registro persistió. Todas las pruebas son hipotéticas, no ejecución productiva.
