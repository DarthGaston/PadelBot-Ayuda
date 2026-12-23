# 06. Agenda de Jugadores y Lista Negra

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Jugadores</span>

La pestaña **Jugadores** guarda automáticamente a cada persona que reserva por WhatsApp o desde recepción, formando la base de clientes del club para agilizar reservas, consultar historial y proteger tus canchas con la **Lista Negra**.

---

## 1. Buscar, crear y editar jugadores

1. Ingresá a **Jugadores** y usá el buscador por nombre o número de teléfono, o los filtros rápidos (todos / activos / bloqueados).
2. Al cargar o editar un teléfono, el panel incluye un **asistente de formato**: debajo del campo te indica en verde si el número está listo para WhatsApp (`549...`) o te ofrece un botón de sugerencia rápida para corregirlo con un clic.
3. Podés agregar notas o etiquetas útiles (categoría, mano hábil, observaciones).

---

## 2. Bloquear a un jugador (Lista Negra)

Si un jugador falta sin avisar reiteradamente o deja una deuda impaga, podés bloquearlo para que el **Bot de WhatsApp** no le permita tomar nuevos turnos y para que recepción reciba una alerta visual:

1. Buscá al jugador en **Jugadores** y hacé clic en **Bloquear / Lista Negra**.
2. Escribí el **motivo del bloqueo** (por ejemplo: *"Faltó 2 veces sin avisar"* o *"Debe saldo del 15/12"*).
3. El sistema revisa y te muestra en pantalla todos los **compromisos futuros activos** del jugador (reservas, turnos fijos, clases o torneos).
4. Elegí qué hacer con esos compromisos:
   * **Mantener** sus reservas ya tomadas y bloquear solo reservas nuevas.
   * **Cancelar automáticamente** sus compromisos futuros para liberar las canchas.
5. Confirmá el bloqueo.

<div class="captura-box">📸 <strong>[CAPTURA OPCIONAL]:</strong> Modal de Lista Negra mostrando motivo y detalle de compromisos futuros.</div>

### Qué sucede mientras está bloqueado

* Su tarjeta en **Jugadores** se resalta en rojo con el motivo.
* Si un encargado intenta cargarle una reserva manual en el calendario, el autocompletado muestra una **alerta roja de Lista Negra** con el motivo registrado.
* Si el jugador escribe al **Bot de WhatsApp** para pedir cancha, el bot rechaza la reserva y lo deriva a recepción.

---

## 3. Quitar de Lista Negra

Cuando el jugador regularice su situación, buscalo en la pestaña **Jugadores** (usando el filtro de bloqueados) y presioná **Desbloquear**. Volverá a operar normalmente de inmediato.
