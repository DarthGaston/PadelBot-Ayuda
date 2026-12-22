# 03. Calendario y Reservas

<span class="badge-rol">Dirigido a: Administrador y Encargados</span>

El **Calendario** es la pantalla principal de trabajo diario en recepción. Centraliza en una sola grilla las reservas hechas por el Bot de WhatsApp, las cargadas en recepción, los turnos fijos, las reservas externas (ATC/Flobi), las clases y los torneos.

---

## 1. Indicadores y barra de fechas

En la parte superior ves cuatro tarjetas de resumen del día seleccionado:

* **Turnos Alquilados:** cantidad de reservas confirmadas.
* **Horas Libres:** bloques todavía disponibles para vender.
* **Bloques Clase / Torneo:** ocupación por eventos del club.
* **Recaudación del Día:** total estimado/registrado discriminado entre alquileres y clases.

Debajo contás con:
* Controles **◀ Día anterior**, selector de fecha, **Día siguiente ▶** y **Hoy**.
* Tira rápida de los próximos días para saltar de una fecha a otra con un solo clic.
* Casilla **Día feriado:** marcá esta opción cuando corresponda para aplicar reglas/tarifas de feriado ese día.
* Accesos rápidos a **Mensajes** y **Canceladas** del día.

---

## 2. Código de colores de la grilla

| Color | Significado |
| :--- | :--- |
| 🟢 **Verde (punteado)** | **Libre:** hacé clic para cargar una reserva manual. |
| 🩵 **Turquesa** | **Turno Fijo Semanal:** abono recurrente del club. |
| 🔵 **Azul** | **Alquiler Bot WhatsApp:** turno reservado automáticamente por un jugador vía WhatsApp. |
| 🔷 **Celeste** | **Alquiler Recepción Web:** reserva cargada manualmente desde el panel. |
| 🟡 **Amarillo / Ámbar** | **Clase Grupal:** horario ocupado por profesor/alumnos. |
| 🟣 **Violeta** | **Torneo:** cancha bloqueada por competencia. |

<div class="captura-box">📸 <strong>[CAPTURA OPCIONAL]:</strong> Grilla del calendario mostrando la leyenda de colores y turnos cargados.</div>

---

## 3. Cargar una reserva manual

1. Elegí el día y hacé clic sobre cualquier casillero **Libre** en la cancha y hora deseadas.
2. En el modal de reserva, empezá a escribir el **nombre o teléfono del jugador**: el autocompletado te sugiere jugadores ya registrados en tu agenda.
   * Si el jugador figura en **Lista Negra**, el panel te muestra una alerta roja inmediata antes de confirmar.
3. Verificá la duración, el importe y observaciones opcionales (por ejemplo, *pide paletas* o *seña transferida*).
4. Hacé clic en **Confirmar reserva**.

---

## 4. Ver detalle, cobrar o cancelar una reserva

Hacé clic sobre cualquier reserva existente en la grilla para abrir su ficha:

* **Cobrar:** abre el modal de cobro conectado directamente con **Caja** (ver [Guía 05. Caja Diaria y Cobros](guias/05-caja-y-cobros.md)).
* **Editar / Reprogramar:** permite ajustar datos del turno si tenés permisos.
* **Cancelar reserva:** libera el horario inmediatamente en la grilla y lo vuelve a ofrecer como disponible en el Bot de WhatsApp.

### Horarios pasados (`Pasado • Cargar`)

Los bloques anteriores a la hora actual aparecen atenuados para evitar errores de carga. Si necesitás registrar un turno jugado a último momento que no se cargó a tiempo, hacé clic en **Pasado • Cargar** (habilitado según permisos) para asentarlo correctamente en la agenda y en Caja.
