<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Sebastián · El Richy. Construyo apps web y móviles, creo herramientas con IA y automatizo estrategias de trading. Keep It Simple, Stay Chill." src="assets/header-dark.svg" width="100%">
</picture>

<br>

Construyo herramientas pequeñas que resuelven un problema concreto y siguen funcionando sin que nadie las cuide. Trabajo entre tres mundos que se cruzan más de lo que parece:

- **Apps web y móviles.** PWAs, apps Android con Capacitor y sitios estáticos que cargan rápido y no piden cuenta.
- **Herramientas con IA.** Agentes y asistentes que me ayudan a programar, investigar y ordenar el trabajo.
- **Trading algorítmico.** Estrategias y EAs para MetaTrader 5 (MQL5) e indicadores en TradingView, con Python para investigar y validar antes de arriesgar un peso.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-dark.svg" width="100%">
</picture>

## Proyecto destacado

<a href="https://github.com/El-Richy/richys-tracker">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tracker-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/tracker-light.png">
    <img alt="Richy's Tracker: hábitos, tareas y diario sin conexión, sin cuenta y sin servidor. PWA y Android con React, TypeScript y Capacitor." src="assets/tracker-dark.png" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://el-richy.github.io/richys-tracker/"><b>Probar la demo</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://github.com/El-Richy/richys-tracker"><b>Ver el código</b></a>
</p>

<br>

## Para restaurantes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pos-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/pos-light.png">
  <img alt="POS + Menú digital + Lealtad: un solo sistema sobre el mismo pedido. Vendes y cobras en el local, el cliente pide desde su celular y cada compra lo hace volver." src="assets/pos-dark.png" width="100%">
</picture>

- **Punto de venta:** venta de mostrador en pocos toques; cobro en efectivo, Bre-B, datáfono, transferencia o mixto; caja por turno y ticket imprimible.
- **Menú digital:** el cliente pide desde su celular con un QR y el pedido llega en vivo al panel del local.
- **Lealtad:** cada pedido pagado suma sellos y premios, y el sistema te dice a quién conviene volver a escribirle.
- **Se adapta a tu local** (mostrador, mesas o solo menú con WhatsApp) sin desarrollos a la medida.

No es código abierto: lo ofrezco como servicio. Si tienes un restaurante y te interesa, [escríbeme por X](https://x.com/El__Richy).

<br>

## Cómo trabajo

<table>
  <tr>
    <td width="50%" valign="top"><b>El camino más liviano</b><br>Pienso el problema completo y elijo la herramienta justa, aunque toque cambiar de lenguaje. Nada pesado donde cabe algo liviano, y liviano no quiere decir pobre: puede ser fluido, bonito y destacado.</td>
    <td width="50%" valign="top"><b>Privacidad</b><br>Tus datos son tuyos. Mis apps piden lo mínimo: casi ninguna necesita cuenta y no mandan tu información a servidores ajenos.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Validar antes de tocar</b><br>Probar con datos reales antes de borrar, migrar o arriesgar dinero.</td>
    <td width="50%" valign="top"><b>Chill</b><br>Nada de complicarse de más. Pocas piezas que mantener y cero dramas: lo que construyo funciona sin que haya que estar encima.</td>
  </tr>
</table>

<br>

## Ahora mismo

- **Symbolon:** un chat de IA que corre entero en tu navegador, con tu propia clave, y te muestra **qué vio el modelo** en cada respuesta. [Pruébalo](https://symbolon-chat.pages.dev) o [mira el código](https://github.com/El-Richy/symbolon).
- Investigación y validación de estrategias de trading algorítmico.

<br>

## Infraestructura

<details>
<summary><b>Infraestructura y Linux: ecosistemas privados y soberanos</b></summary>

<br>

Además de programar, diseño, monto y mantengo infraestructura propia sobre Linux. Mi propio ecosistema de servidores, estaciones de trabajo y teléfonos es donde aprendí, y sigue en uso todos los días.

**Administración de Linux.** Servidores encendidos 24/7 y estaciones de trabajo con Ubuntu. Servicios y tareas programadas con systemd, scripting en Bash y acceso remoto por SSH. Sé sacarle rendimiento a hardware modesto y con poca memoria.

**Redes privadas y seguridad.** Redes en malla cifradas con Tailscale, con los servicios escuchando solo dentro de la red privada y nada expuesto a internet. Firewall con UFW, mínimo privilegio y secretos siempre fuera del código.

**Respaldos y recuperación.** Respaldos cifrados y deduplicados con restic, con varias copias y una fuera del sitio, cifrada de extremo a extremo. Poda y verificación periódica de los repositorios de respaldo, y monitoreo con healthchecks.io para enterarme si algo falla.

**Sincronización sin nubes de terceros.** Archivos y notas sincronizados entre computadores y teléfonos con Syncthing, sin servidores intermedios.

**Servicios autoalojados.** Git propio con repositorios bare por SSH y comandos restringidos (GitHub queda solo como vitrina de lo público). Notificaciones push propias con ntfy. Bases de datos ligeras con SQLite en modo WAL, y PostgreSQL cuando el proyecto lo pide.

**IA local y agentes.** Modelos de lenguaje locales con llama.cpp que se encienden bajo demanda. Varios agentes de programación (Claude Code, Opencode y otros) trabajan sobre los mismos repositorios con reglas comunes y una memoria compartida autoalojada, conectada por MCP.

</details>

<br>

## Con qué construyo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg">
  <img alt="TypeScript, React, Tailwind, Vite, Node.js, PostgreSQL, SQLite, Supabase, Python, Linux" src="assets/stack-dark.svg" height="44">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-dark.svg" width="100%">
</picture>

<p align="center">
  <sub><b>K</b>eep <b>I</b>t <b>S</b>imple, <b>S</b>tay Chill&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://x.com/El__Richy">@El__Richy en X</a></sub>
</p>
