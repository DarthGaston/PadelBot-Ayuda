# 10. Reservas Externas (ATC / Flobi)

<span class="badge-rol">Dirigido a: Administrador</span>

Si tu club también recibe reservas a través de plataformas externas como **Alquilá Tu Cancha (ATC)** o **Flobi**, la pestaña **Reservas Externas** lee automáticamente los correos de confirmación/cancelación y vuelca los turnos directo en tu Calendario para evitar reservas duplicadas con el Bot de WhatsApp.

---

## 1. Cómo funciona

PadelBot revisa periódicamente la casilla de correo donde te llegan los avisos de las plataformas externas, extrae fecha, hora, cancha, jugador y seña abonada, y crea o cancela el turno en la grilla automáticamente.

---

## 2. Configurar la conexión de correo (Gmail u otro)

1. En tu cuenta de Gmail, activá la **Verificación en 2 pasos** y generá una **Contraseña de aplicación (App Password)** de 16 caracteres.
2. *(Recomendado)* Creá un filtro en Gmail para etiquetar los correos de ATC / Flobi en una carpeta dedicada (por ejemplo, `PadelBot`).
3. En el Panel Web abrí **Reservas Externas** y completá:
   * **Proveedor:** `Gmail` (o servidor IMAP personalizado si usás otro correo).
   * **Usuario (email)** y **Contraseña de aplicación** *(se guarda cifrada con máxima seguridad)*.
   * **Carpeta IMAP:** `PadelBot` (o `INBOX` si no creaste etiqueta).
   * **Remitentes permitidos:** por defecto `@alquilatucancha.com, @flobi.app`.
   * **Días hacia atrás / Intervalo de revisión:** dejá los valores sugeridos (`2` días / `60` segundos).
4. Activá **Habilitado**, hacé clic en **Guardar** y ejecutá una **Prueba de conexión**.

<div class="captura-box">📸 <strong>[CAPTURA OPCIONAL]:</strong> Pantalla de Reservas Externas con configuración IMAP y tabla de equivalencias de canchas.</div>

---

## 3. Mapear los nombres de las canchas (Alias)

Es muy común que una cancha se llame `"Cancha 1"` en PadelBot pero figure como `"Cancha Techada 1 (Blindex)"` en ATC o Flobi. Para que caiga en la columna correcta:

1. En el bloque **Equivalencias / Alias de canchas**, elegí la **plataforma** (o *Todas*).
2. Escribí el **nombre exacto** tal como aparece en el correo externo.
3. Seleccioná a qué **cancha local** de tu club corresponde y guardá.

---

## 4. Historial de correos procesados

En la parte inferior de la pantalla ves el registro de cada correo leído (fecha, plataforma, acción y estado). Si un correo aparece con advertencia por cancha no reconocida, copiá ese nombre exacto, cargalo como alias en el paso 3 y los siguientes entrarán de forma automática.
