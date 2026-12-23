# 02. Canchas y Tarifas

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Canchas</span>

En la pestaña **Canchas** administrás el inventario físico del complejo y los precios que se muestran tanto en el calendario web como en las cotizaciones automáticas del Bot de WhatsApp.

---

## 1. Crear o editar una cancha

1. Abrí la pestaña **Canchas**.
2. Para sumar una nueva, completá el formulario de alta; para modificar una existente, hacé clic en **Editar** en su tarjeta.
3. Definí los campos principales:
   * **Nombre:** ejemplo `Cancha 1`, `Cancha Panorámica`, `Central`.
   * **Tipo:** `Techada` *(cubierta)* o `Descubierta`. Esto le permite al bot responder cuando un jugador pregunta *"¿tenés techada hoy?"*.
   * **Precio Día:** valor base antes de la hora de corte nocturna.
   * **Precio Noche:** valor con iluminación a partir de la hora de corte.      
4. Pulsá **Guardar**.
5. * Botón Pausar, si una cancha entra en mantenimiento y no querés que se ofrezca temporalmente.

![Canchas y tarifas, crear](../imagenes/01_02_canchas.png)

*Imagen del menú de Canchas* 

---

## 2. Tarifas especiales por día y franja horaria

Si tu club maneja precios diferenciados (por ejemplo, tarifa promo al mediodía, tarifa especial de fines de semana o tarifa feriado), podés agregar reglas personalizadas:

1. Dentro de la edición de tarifas, hacé clic en **Agregar franja**.
2. Seleccioná los **días** en los que aplica (incluyendo opción de feriados si corresponde), la **hora desde**, la **hora hasta** y el **importe**.
3. **Prioridad arrastrando:** si tenés varias franjas, usá el ícono de arrastre a la izquierda de cada fila, al lado del chek Lun, para subir o bajar su orden de prioridad.
4. Si dos franjas se pisan en días y horarios, el sistema te marca la fila en rojo con un **aviso de conflicto** antes de guardar para evitar cobros erróneos.

![Cuando de edicion de canchas](../imagenes/01_03_crear_editar_cancha.png)

*imagen de las opciones de Crear/Editar Cancha*

---

## Consejos rápidos

* **Canchas con reservas externas (ATC / Flobi):** si cambiás el nombre de una cancha acá, revisá la pestaña **Reservas Externas** para asegurarte de que siga vinculada al alias correspondiente.
* **Actualización de precios:** las nuevas tarifas se aplican a las reservas creadas a partir del cambio; las reservas ya confirmadas conservan el valor con el que fueron tomadas.
