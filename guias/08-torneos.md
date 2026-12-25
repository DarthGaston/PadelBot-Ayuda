# 08. Torneos

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Torneos</span>

La pestaña **Torneos** te permite organizar y administrar todas las competencias de tu club en un solo lugar: definís fechas, categorías, cupos máximos y precios, bloqueás automáticamente las canchas en el **Calendario** y dejás que los jugadores se inscriban tanto desde recepción como a través del **Bot de WhatsApp**.

---

## 1. Tipos de torneos que podés organizar

PadelBot es flexible para adaptarse a cualquier formato que maneje tu club. Según cómo configures las fechas, los cupos y los nombres de las categorías, podés gestionar:

| Tipo de torneo | Cómo funciona | Ideal para... |
| :--- | :--- | :--- |
| **Convencional (Zonas + Llaves)** | Fase inicial de grupos (todos contra todos dentro de cada zona) seguida de llaves eliminatorias (cuartos, semifinales y final). | Torneos clásicos de fin de semana por categorías (*5ta*, *6ta*, *7ma*, *Suma*, etc.). |
| **Eliminación directa** | Cruces mano a mano desde la primera ronda: la pareja que gana avanza y la que pierde queda eliminada. | Competencias ágiles con muchas parejas y poco tiempo disponible. |
| **Americano** | Partidos cortos rotativos en una misma jornada donde todos juegan contra distintos rivales sumando puntos en una tabla general. | Llenar tardes, noches o feriados con alta rotación y clima dinámico. |
| **Mexicano** | Similar al Americano, pero los cruces de cada ronda se arman automáticamente según la tabla de posiciones del momento (punteros contra punteros). | Jornadas competitivas donde buscás partidos cada vez más parejos a medida que avanza el evento. |
| **Liga (Todos contra todos)** | Todas las parejas o jugadores inscriptos se enfrentan entre sí, definiendo las posiciones finales por acumulación de puntos. | Circuitos regulares o torneos internos con grupos medianos/chicos. |
| **Sube y Baja (Rey de Cancha)** | Partidos por tiempo o por games donde las parejas ganadoras suben hacia la cancha principal (*Rey*) y las que pierden bajan una cancha. | Eventos sociales/competitivos de 2 a 3 horas con mucho ritmo y sin tiempos muertos. |
| **Cancha Libre (Social)** | Encuentro recreativo abierto con rotación libre de partidos, sin tabla eliminatoria estricta. | Jornadas de integración, bienvenida de nuevos jugadores o eventos sociales del club. |

---

## 2. Cómo crear un torneo paso a paso

1. Ingresá a la pestaña **Torneos** y hacé clic en **Nuevo torneo** (o completá el formulario de alta).
2. Completá los **datos generales**:
   * **Nombre del torneo:** usá un título claro que identifique el evento (por ejemplo: *Torneo Apertura Abril* o *Americano Sábado Nocturno*).
   * **Fecha de inicio y fecha de fin:** rango de días en los que se disputa la competencia.
   * **Precio de inscripción:** valor por jugador o por pareja según la modalidad del club.
   * **Canchas bloqueadas:** seleccioná qué canchas quedan afectadas al torneo.
3. Configurá las **Categorías y Cupos**:
   * Agregá cada categoría habilitada (ejemplo: *6ta Caballeros*, *7ma Damas*, *Suma 13*).
   * Indicá el **cupo máximo de parejas** para cada una. Cuando una categoría llega al límite, el sistema cierra automáticamente nuevas inscripciones en esa división.
4. Hacé clic en **Guardar torneo**.

![Formulario de creación de torneo y categorías](../imagenes/07_01_crear_torneo.png)

*Formulario de creación de torneo con categorías y bloqueo de canchas.*

---

## 3. Impacto automático en el Calendario y en el Bot

Apenas guardás un torneo, el sistema coordina dos áreas de forma automática:

* **Bloqueo en el Calendario:** las canchas seleccionadas pasan a mostrarse en color **violeta** durante los días del torneo, evitando que recepción o un jugador por WhatsApp alquilen por error una cancha afectada a la competencia.
* **Inscripción por Bot de WhatsApp:** los jugadores que escriban al WhatsApp del club pueden consultar los torneos abiertos, ver las categorías con cupo disponible y anotarse indicando su nombre y el de su compañero.
  > **Control de cupos por jugador:** podés definir a cuántos torneos activos puede anotarse una misma persona desde WhatsApp en **[Configuración → Bot de WhatsApp](guias/09-bot-whatsapp.md)** (`0` significa sin límite).

---

## 4. Gestión de parejas inscriptas y pagos

Al abrir la ficha de un torneo ves el listado completo de parejas anotadas (tanto las cargadas en recepción como las recibidas por el Bot de WhatsApp):

### Anotar una pareja manualmente
1. Dentro de la tarjeta del torneo, seleccioná la **categoría** correspondiente.
2. Cargá los datos de los dos jugadores (nombre y teléfono; podés usar el autocompletado de la agenda de **[Jugadores](guias/06-jugadores-y-lista-negra.md)**).
   * Si alguno de los jugadores figura en **Lista Negra**, el panel te muestra una alerta roja antes de confirmar la inscripción.
3. Guardá la inscripción para descontar el cupo automáticamente.

### Controlar estado de pago
Cada pareja cuenta con un indicador de estado para llevar el control administrativo sin planillas externas:
* **Pendiente:** la pareja reservó su lugar pero todavía no abonó la inscripción.
* **Confirmada / Pagada:** inscripción abonada. Recordá registrar el ingreso correspondiente en **[Caja Diaria y Cobros](guias/05-caja-y-cobros.md)** para que figure en el cierre del día.

### Dar de baja una pareja
Si una pareja avisa que no puede participar, hacé clic en **Eliminar / Dar de baja** sobre su fila. El cupo se libera en el acto para que otra pareja pueda inscribirse desde recepción o por WhatsApp.

![Listado de parejas inscriptas y estados de pago](../imagenes/07_02_inscriptos_torneo.png)

*Ficha del torneo con parejas inscriptas, categorías y estado de pago.*

---

## 5. Cómo promocionar tu torneo

Una vez creado el torneo y verificados los cupos:

1. Ingresá a **[Difusiones Masivas](guias/11-difusiones-masivas.md)**.
2. Elegí tu plantilla aprobada de lanzamiento de torneo (por ejemplo, indicando fecha, categorías y valor).
3. Enviá el aviso a tu base de jugadores para que puedan responder directamente al Bot de WhatsApp y anotarse en minutos.

---

## 6. Edición, suspensión y buenas prácticas

* **Modificar datos de un torneo activo:** hacé clic en **Editar** en la tarjeta del torneo para ajustar fechas, precio, cupos o agregar una categoría nueva si hubo mucha demanda.
* **Suspensión por lluvia o reprogramación:** si necesitás suspender un torneo en canchas descubiertas, editá las fechas para reprogramarlo (o eliminalo/desactivalo) y las canchas volverán a quedar libres en verde en el Calendario.
* **Cierre prolijo:** al finalizar el torneo, verificá que todas las inscripciones cobradas estén asentadas en **Caja** y revisá **[Alertas](guias/08-centro-de-alertas.md)** por si quedó alguna novedad pendiente de recepción.