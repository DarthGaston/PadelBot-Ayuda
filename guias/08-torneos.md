# 08. Torneos

<span class="badge-rol">Dirigido a: Administrador / Encargado con permiso de Torneos</span>

La pestaña **Torneos** te permite organizar y administrar todas las competencias y encuentros de tu club de principio a fin: elegís la modalidad, bloqueás automáticamente las canchas en el **Calendario**, gestionás inscripciones y cobros, armás zonas, llaves y orden de juego, y compartís los resultados en vivo en una **Pantalla TV (`torneo-tv`)** o desde el celular de cada jugador mediante código QR.

---

## 1. Tipos de torneos disponibles

Al crear un evento podés elegir entre **7 modalidades** adaptadas a cualquier dinámica de club:

| Tipo de torneo | Cómo funciona | Ideal para... |
| :--- | :--- | :--- |
| **Convencional (Zonas + Llaves)** | Fase inicial de grupos (todos contra todos dentro de cada zona) seguida de llaves eliminatorias (cuartos, semifinales y final). | Torneos clásicos de fin de semana por categorías (*5ta*, *6ta*, *7ma*, *Suma*, etc.). |
| **Eliminación directa** | Cruces mano a mano desde la primera ronda: la pareja que gana avanza y la que pierde queda eliminada (con *BYE* automáticos si hace falta). | Competencias ágiles con muchas parejas y poco tiempo disponible. |
| **Americano** | Partidos cortos rotativos en una misma jornada donde todos juegan contra distintos rivales sumando puntos en una tabla general. | Llenar tardes, noches o feriados con alta rotación y clima dinámico. |
| **Mexicano** | Similar al Americano, pero los cruces de cada ronda se arman automáticamente según la tabla de posiciones del momento (punteros contra punteros). | Jornadas competitivas donde buscás partidos cada vez más parejos a medida que avanza el evento. |
| **Liga (Todos contra todos)** | Todas las parejas o jugadores inscriptos se enfrentan entre sí, definiendo las posiciones finales por acumulación de puntos. | Circuitos regulares o torneos internos con grupos medianos/chicos. |
| **Sube y Baja (Rey de Cancha)** | Partidos por tiempo o por games donde las parejas ganadoras suben hacia la cancha principal (*Rey*) y las que pierden bajan una cancha. | Eventos sociales/competitivos de 2 a 3 horas con mucho ritmo y sin tiempos muertos. |
| **Cancha Libre (Social)** | Encuentro recreativo abierto con rotación libre de partidos, sin tabla eliminatoria estricta. | Jornadas de integración, bienvenida de nuevos jugadores o eventos sociales del club. |

---

## 2. Cómo crear un torneo paso a paso

1. Ingresá a la pestaña **Torneos** y hacé clic en **+ Nuevo torneo**.
2. Completá los **datos generales**:
   * **Nombre del torneo:** usá un título claro (por ejemplo: *Torneo Apertura Abril*, *Americano Sábado Nocturno* o *Rey de Cancha Viernes*).
   * **Tipo de torneo y modalidad:** elegí una de las 7 modalidades y si se juega **Individual** o **Por parejas**.
   * **Fecha de inicio, fecha de fin y horario:** rango de días y horas en los que se disputa el evento.
   * **Precio por jugador:** valor de la inscripción (el sistema calcula automáticamente el total esperado y lo cobrado).
   * **Canchas bloqueadas:** seleccioná qué canchas quedan afectadas al torneo.
3. Configurá las **Categorías y Cupos**:
   * Agregá cada categoría habilitada (ejemplo: *6ta Caballeros*, *7ma Damas*, *Suma 13*, *Libre Mixto*).
   * Indicá el **cupo máximo** para cada una. Cuando una categoría llega al límite, el sistema cierra automáticamente nuevas inscripciones en esa división.
4. Hacé clic en **Guardar torneo**.

### Impacto automático en el Calendario y en el Bot

* **Bloqueo en el Calendario:** las canchas seleccionadas pasan a mostrarse en color **violeta** durante los días y horarios del torneo, evitando que recepción o el Bot alquilen por error una cancha ocupada.
* **Inscripción por Bot de WhatsApp:** los jugadores pueden consultar los torneos abiertos y anotarse por WhatsApp. Podés definir el límite de torneos activos por jugador en **[Configuración → Bot de WhatsApp](guias/09-bot-whatsapp.md)** (`0` = sin límite).

---

## 3. Cómo gestionar un torneo desde el panel

En la pestaña **Torneos** cada evento aparece como una tarjeta resumen con sus categorías, cupos y estado de recaudación. Desde ahí tenés dos accesos directos al panel de gestión:

* **👥 Inscriptos (X):** abre directamente la lista de jugadores/parejas y el alta rápida.
* **🏆 Gestionar Torneo:** abre el centro de control completo del torneo con sus pestañas operativas.

Si el torneo tiene varias categorías, en la parte superior del modal podés cambiar de categoría con un clic para gestionar cada cuadro por separado.

![Gestion torneo](../imagenes/08_03_00_panel_torneos.png)

*Imagen de los torneos habilitados*

### 3.1. Pestaña `👥 Inscriptos` (Altas, cobros y bajas)

Desde esta pestaña administrás a todos los participantes de la categoría seleccionada:

* **Inscribir manualmente:** usá el formulario superior para cargar nombre, celular (con autocompletado de **[Jugadores](guias/06-jugadores-y-lista-negra.md)** y alerta automática si está en **Lista Negra**) y sexo.
* **Registrar cobros:** cada fila muestra el estado de pago (*Pendiente*, *Señado* o *Pagado*) y dos botones rápidos:
  * **💰 Seña/Pago:** permite registrar un pago parcial o elegir el medio de pago.
  * **Saldar:** liquida el saldo restante en un clic. Todos los cobros impactan automáticamente en **[Caja Diaria y Cobros](guias/05-caja-y-cobros.md)**.
* **Dar de baja:** presioná **✕** para eliminar una inscripción y liberar el cupo al instante.

![Inscriptos](../imagenes/08_03_01_inscriptos.png)

*Imagen listado de jugadores Incriptos*

### 3.2. Pestaña `📋 Zonas y Tabla` (Fase de grupos / Rondas)

Disponible para *Convencional*, *Liga*, *Americano*, *Mexicano* y *Sube y Baja*:

1. Elegí el **tamaño preferido de zona** (por ejemplo, *Zonas de 3* o *Zonas de 4*) y tildá si querés **Sortear orden al azar**.
2. Hacé clic en **🔀 Regenerar Zonas y Partidos** para armar automáticamente los grupos y todos los cruces.
3. **Mover un jugador/pareja de zona:** si necesitás reacomodar un grupo manualmente, usá el selector de zona junto a su nombre (*Zona A*, *Zona B*, etc.) y el sistema recalcula los cruces de ambas zonas.
4. **Cargar resultados:** en cada partido hacé clic en **📝 Resultado**, ingresá los games/sets (o marcá **W.O.** si una pareja no se presentó) y guardá. La tabla de posiciones (`PJ`, `PG`, `PP`, `Games`, `Dif` y `Pts`) se actualiza al instante.
5. Cuando terminen las zonas (en torneos convencionales), tocá **🏆 Ir a Llaves →**.

![gestion torneo](../imagenes/08_03_02_gestion_torneo.png)

*Imagen Fase de grupos*

### 3.3. Pestaña `📅 Orden de Juego`

Te permite asignar **cancha** y **horario** a cada partido de zonas o llaves,  manteniendo organizada la rotación de canchas durante toda la jornada.

Por defecto la duración de los partidos es 60', con opción a modificar.

 Se puede usar la opción **Autoprogramar Canchas y Horarios** o cargar manualmente la asignación de cancha y horario.

![orden de juego A](../imagenes/08_03_03_orden_juegoA.png)

*Imagen asignar Orden de Juego*

![orden de juego B](../imagenes/08_03_03_orden_juegoB.png)

*Imagen Fase de grupo con orden de juego*

### 3.4. Pestaña `🏆 Llaves` (Cuadro eliminatorio)

Disponible para *Convencional* y *Eliminación directa*:

1. Definí cuántos clasifican por zona (*1° y 2° de cada zona* o *Solo el 1°*) y si querés **completar con mejores 3°**.
2. Pulsá **⚡ Generar Llaves** para armar el cuadro automáticamente (el sistema asigna **BYE** cuando la cantidad de clasificados no es potencia de 2). Seleccionar Orden de Juego para programar los horarios.
3. Cargá el resultado de cada cruce con **📝 Resultado**: el ganador avanza automáticamente a la ronda siguiente hasta consagrar al **🏆 Campeón** de la categoría.

![torneo llave](../imagenes/08_03_04_torneo_llave.png)

*Imagen Cuadro Emilinatorio (llaves)*

---

## 4. Visualización en vivo: Pantalla TV (`torneo-tv`), Cartel QR y PDF

En la barra superior del modal de **Gestionar Torneo** contás con cuatro herramientas pensadas para que los jugadores y el público sigan el torneo en tiempo real sin tener que preguntar en recepción:

![herramientas torneo](../imagenes/08_04_00_torneo_compartir.png)

*Imagen de las herramientas*

### 📺 Pantalla TV (`torneo-tv`)

Al hacer clic en **📺 Pantalla TV** se abre una página pública dedicada (`torneo-tv`) optimizada para proyectar en un **televisor o monitor en el club** y también para ver desde cualquier celular:

* **Sin usuario ni contraseña:** es una vista de **solo lectura**, segura para compartir con jugadores y el público.
* **Actualización en tiempo real:** cada vez que cargás un resultado, movés una zona o asignás un horario en el panel, la pantalla TV refleja los cambios automáticamente.
* **Qué muestra:** tablas de posiciones de cada zona, resultados de partidos, cruces de llaves eliminatorias, próximos partidos por cancha/horario y el banner de campeón al finalizar.
* **Campo Buscar:** filtro para resaltar el juegador seleccionado para un mejor seguimiento.

> **Consejo para el día del torneo:** abrí **📺 Pantalla TV** en el navegador de la tele del club y presioná **`F11`** para dejarlo en pantalla completa.

![torneo tv](../imagenes/08_04_01_torneo_tv.png)

*Imagen de Torneo TV*

### 📱 Cartel QR

Hacé clic en **📱 Cartel QR** para generar un cartel listo para imprimir. Cuando un jugador escanea el código con la cámara de su celular, entra directo a la página en vivo (`torneo-tv`).


### 🖨️ Imprimir / PDF y 📋 Copiar Resumen

* **🖨️ Imprimir / PDF:** genera una hoja prolija en formato imprimible (o descargable en PDF) con todas las zonas, tablas, llaves y el código QR en el encabezado, ideal para llevar control en papel en la mesa de control.
* **📋 Copiar Resumen:** copia al portapapeles un resumen en texto listo para pegar y compartir en grupos de WhatsApp del club.

---

## 5. Cómo promocionar tu torneo

Una vez creado el torneo y verificados los cupos:

1. Ingresá a **[Difusiones Masivas](guias/11-difusiones-masivas.md)**.
2. Elegí tu plantilla aprobada de lanzamiento de torneo (indicando modalidad, fecha, categorías y valor).
3. Enviá el aviso a tu base de jugadores para que puedan responder directamente al Bot de WhatsApp y anotarse en minutos.

---

## 6. Edición, suspensión y buenas prácticas

* **Modificar datos de un torneo activo:** hacé clic en **✏️ Editar** en la tarjeta del torneo para ajustar fechas, modalidad, precio, cupos o agregar una categoría nueva.
* **Reiniciar zonas o llaves:** si necesitás volver a sortear después de haber cargado resultados, el sistema te pedirá una confirmación escrita para evitar borrados accidentales.
* **Suspensión por lluvia o reprogramación:** editá las fechas del torneo para reprogramarlo (o eliminalo si se cancela) y las canchas volverán a quedar libres en verde en el Calendario.
* **Cierre prolijo:** al finalizar el torneo, verificá que todas las inscripciones figuren saldadas en **Caja** y revisá **[Alertas](guias/08-centro-de-alertas.md)** por si quedó alguna novedad pendiente.