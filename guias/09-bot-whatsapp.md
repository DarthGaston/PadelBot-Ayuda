# 09. Bot de WhatsApp

<span class="badge-rol">Dirigido a: Administrador</span>

En **Configuración → 💬 Bot WhatsApp** controlás por completo el asistente automático que atiende a tus jugadores las 24 horas: podés pausarlo en un clic, ajustar sus reglas de reserva y verificar su conexión con Meta.

> **Cambios en caliente:** cada vez que tocás **Guardar configuración WhatsApp**, el bot aplica las nuevas reglas automáticamente en **menos de 15 segundos** sin cortar el servicio.

---

## 1. Botón de pausa de emergencia (lluvia, corte de luz o evento)

Si llueve en canchas descubiertas, se corta la luz o cerrás el club por un evento privado:

1. Entrá a **Configuración → 💬 Bot WhatsApp**.
2. Destildá la casilla **🟢 Bot de WhatsApp activo**.
3. Hacé clic en **💾 Guardar configuración WhatsApp**.

En menos de 15 segundos el bot deja de tomar reservas automáticas. Cuando vuelvas a abrir con normalidad, volvé a tildar la casilla y guardá.

<div class="captura-box">📸 <strong>[CAPTURA OPCIONAL]:</strong> Panel de configuración del Bot de WhatsApp con interruptor activo y botón Probar conexión con Meta.</div>

---

## 2. Reglas de atención del Bot

Ajustá el comportamiento del asistente según la dinámica de tu club:

* **Horizonte máximo de reservas (días):** con cuántos días de anticipación puede reservar un jugador (recomendado: `7` a `14` días). Si pide una fecha lejana, el bot se la rechaza de inmediato.
* **Días de disponibilidad mostrados por defecto:** cuántos días futuros resume el bot cuando alguien pregunta *"¿qué tenés libre?"* (recomendado: `7` días).
* **Máximo de reservas activas por jugador:** evita que una misma persona acapare canchas (recomendado: `1` o `2`).
* **Máximo de clases / torneos activos por jugador:** poné `0` si no querés límite.

---

## 3. Contacto de recepción y derivaciones

* **WhatsApp de recepción:** cargá el número solo con dígitos y código de país (ejemplo: `5491122334455`). Cuando un jugador quiera **cancelar un turno**, pedir un **turno fijo** o hablar con una persona, el bot le entrega automáticamente un botón/enlace directo a este WhatsApp.
* **Teléfono para llamadas y Sitio web:** datos complementarios que el bot informa cuando se los consultan.

---

## 4. Credenciales Meta Cloud API y prueba de conexión

Esta sección se completa durante el alta inicial del club junto con el equipo de soporte (Phone Number ID, WABA ID, Access Token permanente, App Secret y Verify Token).

* Si en algún momento sospechás un inconveniente con WhatsApp, pulsá **🔌 Probar conexión con Meta**:
  * **Respuesta verde (`GREEN`):** tu número oficial está conectado y operativo.
  * **Respuesta roja:** suele indicar token vencido o restricción en Meta Business; contactá a soporte con el texto del error.

> **Importante:** no modifiques el *Phone Number ID*, *WABA ID* ni el *Verify Token* una vez que el club está en producción salvo que estés migrando de línea telefónica.
