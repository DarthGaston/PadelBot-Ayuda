# 06. Jugadores

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Jugadores</span>

La pestaña **Jugadores** guarda automáticamente a cada persona que reserva por WhatsApp o desde recepción, formando la base de clientes del club para agilizar reservas, consultar historial y proteger tus canchas con la **Lista Negra**.

![Menú jugadores](../imagenes/06_00_inicio.png)

*Imagen del menú Jugadores*
---

## 1. Buscar, crear y editar jugadores

1. Usá el buscador por nombre o número de teléfono, o los filtros rápidos (todos / activos / bloqueados).
2. Al cargar o editar un teléfono se incluye un **asistente de formato**: debajo del campo te indica en verde si el número está listo para WhatsApp (`549...`) o te ofrece un botón de sugerencia rápida para corregirlo con un clic.
3. Podés agregar notas o etiquetas útiles (categoría, mano hábil, observaciones).
4. Por defecto se deja marcado la casilla para difusión.

![Buscar editar jugadores](../imagenes/06_01_buscar_crear.png)

*Imagen de Buscar / Editar jugador*
---

## 2. Bloquear a un jugador (Lista Negra)

Si un jugador falta sin avisar reiteradamente o deja una deuda impaga, podés bloquearlo para que el **Bot de WhatsApp** no le permita tomar nuevos turnos y para que recepción reciba una alerta visual (ver [Guía 08. Alertas](guias/08-centro-de-alertas.md))

1. Buscá al jugador en el recuadro, en la ficha del jugador, hacer click en el botón **Lista Negra**.
2. Escribí el **motivo del bloqueo** (por ejemplo: *"Faltó 2 veces sin avisar"* o *"Debe saldo del 15/12"*).
3. El sistema revisa y te muestra en pantalla todos los **compromisos futuros activos** del jugador (reservas, turnos fijos, clases o torneos).
4. Elegí qué hacer con esos compromisos:
   * **Solo bloquear comunicación en WhatsApp** no permite reserva por ese medio, deriva a recepción
   * **Bloquear WhatsApp + dar de baja todas sus reservas** en que caso que posea, cancela todas los compromisos activos. 
5. Click en **Confirmar bloqueo**.

![Bloquear jugador](../imagenes/06_02_listanegra.png)

*Imagen de Lista negra*

### Qué sucede mientras está bloqueado

* Su tarjeta en **Jugadores** se resalta en rojo con el motivo.
* Si un encargado intenta cargarle una reserva manual en el calendario, el autocompletado muestra una **alerta roja de Lista Negra** con el motivo registrado.
* Si el jugador escribe al **Bot de WhatsApp** para pedir cancha, el bot rechaza la reserva y lo deriva a recepción.

---

## 3. Quitar de Lista Negra

Cuando el jugador regularice su situación, buscalo en la pestaña **Jugadores** (usando el filtro de bloqueados) y presioná **Quitar de lista negra**. Volverá a operar normalmente de inmediato.
