# 05. Caja Diaria y Cobros

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Caja</span>

El módulo **Caja** centraliza todos los ingresos por alquileres de canchas, señas, ventas de mostrador (bebidas, tubos de pelotas, alquiler de paletas) y egresos operativos del club, discriminados por medio de pago.

---

## 1. Cobrar una reserva (incluyendo pagos divididos)

1. Desde el **Calendario**, hacé clic sobre la reserva y presioná **Cobrar**.
2. Verificá el saldo pendiente (si la reserva vino de ATC/Flobi con seña externa, el sistema ya muestra esa seña para cobrar solo la diferencia).
3. Elegí el **Medio de pago** (Efectivo, Transferencia, Mercado Pago, Tarjeta, etc.) y el **Monto**.
4. **¿Pagan entre varios jugadores con distintos medios?** Hacé clic en **+ Agregar pago** para dividir el cobro en múltiples filas (por ejemplo: `$16.000` en Efectivo + `$16.000` en Transferencia).
5. Confirmá con **Registrar cobro**. El movimiento impacta al instante en la Caja del día.

<div class="captura-box">📸 <strong>[CAPTURA OPCIONAL]:</strong> Modal de cobro con pago dividido y resumen de KPIs de Caja.</div>

---

## 2. Registrar ingresos o egresos manuales

Para movimientos que no provienen de una reserva (venta de kiosco/cantina, compra de hielo, pago a un profesor, retiro de efectivo):

1. Abrí la pestaña **Caja**.
2. En el formulario de nuevo movimiento elegí el tipo (**Ingreso** o **Egreso**), el **concepto/descripción**, el **medio de pago** y el **importe**.
3. Hacé clic en **Registrar movimiento**.

---

## 3. Anular un movimiento equivocado

Por transparencia y control de caja, los cobros no desaparecen sin dejar rastro:

1. Ubicá el movimiento en el listado del día.
2. Pulsá **Anular** y confirmá la acción.
3. El registro queda visible **tachado** para auditoría, pero deja de sumar en los totales y barras de medios de pago.

---

## 4. Caja del Día vs. Historial de Caja

El módulo tiene dos niveles de permiso independientes:

* **Caja del Día:** permite al encargado del turno cobrar reservas, cargar ventas de cantina y ver el cierre de la jornada actual.
* **Historial de Caja:** permite consultar fechas anteriores, acumulados mensuales y reportes históricos (habitualmente reservado para el Administrador).
