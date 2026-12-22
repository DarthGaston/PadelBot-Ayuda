# 04. Turnos Fijos Semanales

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Turnos Fijos</span>

La pestaña **Turnos Fijos** te visualizar grupos que juegan todas las semanas en el mismo día, horario y cancha, evitando cargarlos a mano cada siete días y bloqueando automáticamente ese espacio para que el Bot de WhatsApp no lo venda por error.

---

## 1. Crear un turno fijo

1. Ingresá al calendario seleccionando la cancha y el horario a reservar.
2. Completá los datos que correspondan:   
   * Primer bloque muestra los datos de la cancha, horario reservado y valor del turno.
   * Duración y tarifa, por defecto se toma 90', si hay más opciones desplagar haciendo click en el recuadro.
   * Nombre y apellido del Jugador, si existe, se completa automaticamente sugiriendo el jugador.
   * Telefono Whatsapp, en caso que no existe como jugador activo, completar el dato cod.area+número (1121213232)
3. Hacé click en la check de **🔁Reserva Fija**.
4. Hacé click en **Confirmar Reserva**

A partir de ese momento, el bloque aparece pintado en **turquesa** en el Calendario todas las semanas correspondientes.

![Turnos fijos](../imagenes/04_01_turnos_fijos.png)

*Imagen del recuadro de reservas*

---

## 2. Menú Turnos Fijos (muestra cantidad)

* **Cambiar horario o cancha:** abrí la tarjeta del turno fijo, pulsá **Editar** (se resalta el formulario en modo edición), ajustá los datos y guardá.
* Se ven ordenado de formato ascendente, por día y horario.
* **Liberar solo una fecha puntual (sin borrar el abono):** si un grupo avisa que *este martes* no juega, hacé clic en el desplegable con opciones **Elegir Martes a Liberar** y seleccionar el martes a liberar, a continuación hacer click en **Liberar fecha** cancelá únicamente esa ocurrencia; las semanas siguientes se mantienen reservadas.
* En el recuadro superior se ve en detalle cual es la fecha liberado, con posibilidad de restaurar, en caso de que la cancha se encuentra disponible.
* **Dar de baja fijo:** libera todas las reservas fijas del día acordado, sin posilidad de restaurar.
* **Activar abono mensual** En el caso que se desee, se puede pactar un abono mensual, si no existe un abono ingresado en la gestión de **Canchas** se contempla el valor de la cancha por 4 fechas, contemplando un contador. En caso de posser el permiso habilitado por ADMIN, se puede ingresar un valor distinto en abono.

![Turnos fijos abono](../imagenes/04_02_turnos_fijos_abono.png)

*Imagen de gestión de Turnos Fijos.*

---

## ¿Qué pasa si alguien pide un turno fijo por WhatsApp?

El Bot de WhatsApp está configurado para no comprometer abonos semanales por su cuenta: cuando un jugador consulta por un turno fijo, el bot lo deriva automáticamente con un enlace directo al **WhatsApp de recepción** para que vos acuerdes condiciones y lo ingreses en **Calendario**.
