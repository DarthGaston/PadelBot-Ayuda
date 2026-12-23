# 05. Caja 

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Caja</span>

El módulo **Caja** centraliza todos los ingresos por alquileres de canchas, señas, ventas de mostrador (bebidas, tubos de pelotas, alquiler de paletas) y egresos operativos del club, discriminados por medio de pago.

![modulo caja](../imagenes/05_00_menu_caja.png)

*Imagen Menú Caja*

---

## 1.1 Cobrar una reserva (incluyendo pagos divididos)

1. Desde el **Calendario**, hacé clic sobre la reserva y presioná **Cobrar**.
2. Verificá el saldo pendiente (si la reserva vino de ATC/Flobi con seña externa, el sistema ya muestra esa seña para cobrar solo la diferencia).
3. Elegí el **Medio de pago** (Efectivo, Transferencia, Mercado Pago, Tarjeta, etc.) y el **Monto**.
4. **¿Pagan entre varios jugadores con distintos medios?** Hacé clic en **+ Agregar pago** para dividir el cobro en múltiples filas (por ejemplo: `$45.000` en Efectivo + `$10.000` en Transferencia + `$35.000` en Mercado Pago).
5. Confirmá con **Confirmar cobro**. El movimiento impacta al instante en la Caja del día.

![modal cobro](../imagenes/05_01_cobro.png)

*Imagen de la pantalla de Cobrar*

---

## 1.2 ⏳ Pendientes de cobro (hoy y torneos)
* Misma función del botón **Cobrar** que figura en **Calendario**, se visualiza todo aquello que quedó pendiente de cobro, alquiler de canchas, clases y torneos.

![Pendiente de cobro](../imagenes/05_01_02_pendiente.png)

*Imagen sección Pendientes de cobro*

## 2. ➕ Cargar Gasto u Otro Ingreso

Para el ingreso de otros movimientos que no provienen del alquiler de la cancha, clases o torneos, se puede ingresar en esta sección del formulario, como así también los egresos:

1. Abrí la pestaña **Caja**.
2. En el formulario elegí el **tipo** (**Gasto / Contingencia**), **Rubro** (lista desplegable con opciones) , **Descripción**, el **Medio de pago** y el **Monto**.
3. Hacé clic en **Guardar movimiento**.

![Carga gastos](../imagenes/05_02_carga_gasto.png)

*Imagen sección Cargar Gasto u Otro Ingreso*

---

## 3. 📒 Movimientos del período

Por transparencia y control de caja, los cobros no desaparecen sin dejar rastro:

1. Ubicá el movimiento en el listado del día.
2. Por defecto se ve **Todos** los movimientos, pudiendo filtrarlo o buscar por descripción en el recuadro.
3. Pulsá **Anular** y confirmá la acción.
4. El registro queda visible **tachado** para auditoría, pero deja de sumar en los totales y barras de medios de pago.


![!Movimientos del periodo](../imagenes/05_03_movimientos_periodo.png)

*Imagen sección Movimientos del Período*

---

## 4. 📈 Recaudación discriminada por rubro / 🔒 Cierres de caja registrados 

 📈 Ingresos por actividad

 🔒 Cierres del día, estado de la caja en el momento del cierra, pudiendo ver todos los movimientos hasta el momento del cierre.

![Recaudacion, cierre caja](../imagenes/05_04_recaudacion_cierre_caja.png)

*Imagen sección Recaudación y Cierres de caja*

---

## 5. 💰 Caja, Recaudación y Gastos

El módulo tiene dos niveles de permiso independientes:

* **Caja del Día:** permite al encargado del turno cobrar reservas, cargar ventas / gastos y ver el cierre de la jornada actual.
* **Historial de Caja:** permite consultar fechas anteriores, acumulados mensuales y reportes históricos (reservado para el Administrador, se puede delegar permiso).
* **🔒 Cerrar caja del día**, permite un arqueo de caja en el momento de cerrar, caso de uso, si se produce cambio de turno.
* **📥 Exportar CSV**, permite guardar un archivo que puede ser abierto en un Excel o Hoja de Calculo, detallando los movimientos que se produjeron.

![Caja recaudación y gastos](../imagenes/05_05_caja_recaudacion_gastos.png)

*Imagen sección de Caja, Recaudación y gastos*

