<h1 align="center">TEMP // MONITOR</h1>

<p align="center">
  <b>See how hot your PC runs, why, and what to do about it.</b><br>
  Temperatures, drive health, plug-in drive checks, FPS and an always-on-top overlay for Windows.
</p>

<p align="center">
  <a href="https://github.com/xvKvx/temp-monitor/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/xvKvx/temp-monitor?label=latest%20version&color=3EE6D0"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-1F3A3E">
  <img alt="Private release" src="https://img.shields.io/badge/access-key%20required-F2C14E">
</p>

<p align="center">
  <a href="https://github.com/xvKvx/temp-monitor/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

<p align="center">
  <img src="docs/dashboard.png" alt="Temp Monitor dashboard" width="860">
</p>

> **Temp Monitor is shared privately.** Anyone can download it, but it only runs with a key from the author.
> If you were not given one, this page is not much use to you yet.

---

## What changed

<!-- changes:en -->
### v2.8.0 - 2026-12-01

**Added**

- Name your fans with a click, and mark your liquid cooler's pump: you are warned at once if it stops.
- Each fan shows how hard it is driven (its power %), and the Checkup flags a fan at full power that barely turns.
- Processor power use in watts.
- This PC page: motherboard and BIOS, processor, memory per slot, graphics driver, drives and power plan, with a note when something is worth updating.
- The Checkup now tells you when your memory runs slower than it can (XMP), when Windows is on Power saver (with a button to fix it), and about sudden shutdowns, blue screens, hardware errors and programs that keep crashing.
- History chart: hide or show each part, point at a line to see its temperature, the time and the program you were using, zoom with the mouse wheel and drag to go back in time.
- Point at a program in Busiest programs to see what it is and who signed it, scan it with Microsoft Defender or look it up on the web.
- Overall health on the This PC page: one score out of 100 and what to look at first.
- Game and program reports can each be switched off, a program can stop being recorded (and come back from Settings), and reports can be deleted.
- The memory card lists each memory stick: slot, model, size and speed.
- New PlaySpace background and SpaceTwo theme. There may be a surprise for whoever looks closely.

**Improved**

- Game reports are only for games: chat apps and browsers no longer count, and programs such as Blender have their own list. Move any report with one click.
- Closing the window keeps Temp Monitor recording in the tray, so the 7-day history fills up. You can turn this off in Settings.
- Going back to an earlier version is no longer done from the app: if an update causes problems, it is withdrawn and your PC returns to the previous version by itself within minutes.
- Graphics card fans show from the start, marked "stopped while cool" until they spin up.
- New look for the Light burst background: a sunrise of light over a planet's edge, no longer a copy of Full art.
- Temp Monitor recognises itself in the program card: unsigned, but the official app.
- Stronger protection for the app's own files, the drive speed and capacity tests, and Start with Windows.

**Fixed**

- Animations no longer pause because a chat app or browser was the last program in front.
- A damaged settings file no longer stops the app from starting.
- The history chart no longer breaks into blocks when zoomed far out, and the pointer stays a normal arrow over it.

### v2.7.5 - 2026-12-01

**Added**

- Each warning now gives several tips, plus a link to search the web for the problem.

**Improved**

- Clearer, simpler wording throughout the app, in English and Spanish.
- Sudden power losses on a drive only raise a warning when the count goes up.
- In Lite mode, animations and background art are shown greyed out, with a note on how to turn them on.
- The motherboard sensor now shows as "Motherboard".
- Updates and key changes now arrive within minutes.

**Fixed**

- Dates on the Checkup page follow the app's language.
- Extra spaces after some drive names.
- Some error messages appeared in English with the app in Spanish.

### v2.7.1 - 2026-11-30

**Fixed**

- Update notices are now short and clear.
- A progress bar shows while the sensor driver installs.
- Cooling tips are tailored to laptops.
- Fewer unnecessary heat warnings for drives.

### v2.7.0 - 2026-11-30

**Added**

- Fan speeds on the dashboard, with animated fan icons.
- Game reports: how smoothly each game ran and how hot your PC got.
- Stutter detection alongside FPS.
- Custom keyboard shortcuts for the overlay, even in games.
- Quick overlay settings from the title bar.
- Battery level and time remaining on laptops.
- A one-click PC summary to share when asking for help.
- Optional crash reports.
- Key expiry reminders, one-click renewal requests and automatic key renewal.
- Arrange the dashboard by dragging cards, or hide the ones you don't need.
- Game mode: animations pause while you play.
- Personalization: 8 new themes, 12 app icons, new backgrounds and larger text sizes.
- Roll back to the previous version if an update causes problems.
- Release notes after each update, which you can turn off.

**Improved**

- Temp Monitor now installs to Program Files and appears in the Start menu. You can remove it from Settings.
- Smoother visuals and a consistent style across all windows.

**Fixed**

- The 24-hour and 7-day history is easier to read.
- Lower graphics usage with animations on.
- Temperatures keep updating even when Windows is busy.

### v2.6.1 - 2026-11-30

**Added**

- Send ideas and problem reports straight from the app.
<!-- /changes:en -->

Older versions: [all releases](https://github.com/xvKvx/temp-monitor/releases).

## What it does

| | |
|---|---|
| **Temperatures** | Processor, graphics card, motherboard and every drive, with each part's own warm and hot limits. |
| **Plain-language advice** | When something heats up it says why (which program is working it) and what to do. |
| **FPS** | The frame rate of the game you are playing, and its stutters. Nothing is added to the game. |
| **Game reports** | After each game: how smoothly it ran, how hot things got, and whether anything slowed down from heat. |
| **Overlay** | A small always-on-top readout beside your game. You pick what it shows, with optional one-minute graphs. Keyboard shortcuts you choose show, hide or lock it from inside a game; point at OVERLAY at the top for quick options. |
| **Fans** | Every fan's speed, with fan icons that spin as fast as the fan. |
| **Laptops** | Battery charge, health, charge rate and time left. |
| **PC report** | One button copies your PC's parts, temperatures and drive health, ready to send to whoever helps you. |
| **Drive health** | Wear, errors, hours of use and free space for each drive, in words rather than raw numbers. |
| **Plug-in drive check** | Checks a USB stick or new drive for autorun tricks, disguised programs and malware (Microsoft Defender) before you open it. |
| **Space** | Shows which folders fill a drive. |
| **History** | Temperature charts for up to 7 days. |
| **Lite mode** | Just temperatures, FPS and the busiest programs, using very little. |
| **Game mode** | The app keeps still while you play, so your graphics card works only for the game. |
| **Make it yours** | 15 colour themes (6 of them light), 12 app icons, background art to choose from or your own picture, bigger text, and dashboard cards you drag where you like. |
| **Feedback** | A button to send the author an idea or a problem, straight from the app. If the app ever closes because of an error, it offers to send what went wrong. |
| **Safe updates** | Every update is signed. If one ever gives trouble, one click goes back to the version before, and the author can take a bad update back for everyone. A week before your key runs out you get a reminder and a button to ask for a new one, and the new key arrives by itself. |
| **English and Spanish** | Switch in Settings. |

<p align="center">
  <img src="docs/overlay.png" alt="Overlay" width="180">
</p>

## How to get started

1. **Download** `TempMonitor-x.y.z.zip` from the [latest release](https://github.com/xvKvx/temp-monitor/releases/latest).
2. **Unzip** it anywhere and double-click `TempMonitor.exe`. The first time, it installs itself and adds **Temp Monitor** to the Start menu; after that you can delete the unzipped folder.
3. Windows may show a blue **"Windows protected your PC"** box, as it does for any small program. Click **More info**, then **Run anyway**.
4. Say **Yes** when Windows asks for administrator permission (reading temperature sensors needs it).
5. The app shows a **PC code**. Send it to the person who gave you Temp Monitor; they send back a **key**. Paste it and press **Activate**.

The key works on that PC only. The PC code is a scrambled fingerprint of the motherboard and contains nothing personal.

## Updates

The app looks for a new version by itself and shows a banner. Every update is checked against a digital signature before it is installed, so only genuine versions from the author are accepted.

**Always use the latest version.** Older versions no longer get fixes. If you have one, install the update from the banner or download the latest version above.

## Privacy

Temp Monitor sends nothing about you or your PC anywhere. It contacts the internet only to look for updates, to download the sensor driver if you press that button, and to deliver your note when you press **Send** in Feedback. A note is sealed so that only the author can read it. A PC report or crash report is only sent when you choose to, and you can see exactly what it holds first.

## Requirements

Windows 10 or 11, 64-bit. Processor and motherboard temperatures need the small PawnIO driver; the app offers to install it.

---

## Español

**Temp Monitor** muestra la temperatura de cada componente de tu PC, te explica por qué algo se calienta y qué hacer, revisa la salud de tus discos, revisa las unidades que conectas, y muestra los FPS y un overlay siempre visible junto a tu juego.

**Se comparte de forma privada:** cualquiera puede descargarlo, pero solo funciona con una clave del autor.

1. **Descarga** `TempMonitor-x.y.z.zip` desde la [última versión](https://github.com/xvKvx/temp-monitor/releases/latest).
2. **Descomprímelo** donde quieras y haz doble clic en `TempMonitor.exe`. La primera vez se instala y añade **Temp Monitor** al menú Inicio; después puedes borrar la carpeta descomprimida.
3. Si Windows muestra el cuadro azul **"Windows protegió su PC"**, haz clic en **Más información** y luego en **Ejecutar de todas formas**.
4. Di que **Sí** cuando Windows pida permiso de administrador.
5. La app muestra un **código de PC**. Envíalo a quien te dio Temp Monitor; te devolverá una **clave**. Pégala y pulsa **Activar**.

**Usa siempre la última versión.** Las versiones anteriores ya no reciben correcciones. Si tienes una, instala la actualización desde el aviso o descarga la última versión arriba.

### ¿Qué cambió?

<!-- changes:es -->
### v2.8.0 - 2026-12-01

**Añadido**

- Pon nombre a tus ventiladores con un clic y marca la bomba de tu refrigeración líquida: te avisa al instante si se para.
- Cada ventilador muestra a qué potencia va, y la Revisión avisa si uno va al máximo pero apenas gira.
- Consumo del procesador en vatios.
- Página Este PC: placa base y BIOS, procesador, RAM por ranura, driver de la tarjeta gráfica, discos y plan de energía, con un aviso cuando vale la pena actualizar algo.
- La Revisión ahora te dice si tu RAM va más lenta de lo que puede (XMP), si Windows está en Ahorro de energía (con un botón para cambiarlo) y si hubo apagados de golpe, pantallazos azules, errores de hardware o programas que se cierran solos.
- Gráfica del historial: oculta o muestra cada componente, pasa el mouse por una línea para ver su temperatura, la hora y el programa que estabas usando, acerca con la rueda y arrastra para ir hacia atrás.
- Pasa el mouse por un programa en Programas más ocupados para ver qué es y quién lo firma, analizarlo con Microsoft Defender o buscarlo en la web.
- Salud general en la página Este PC: una nota sobre 100 y qué mirar primero.
- Los informes de juegos y de programas se pueden desactivar por separado, un programa puede dejar de registrarse (y volver desde Ajustes) y los informes se pueden borrar.
- La tarjeta de Memoria muestra cada módulo de RAM: ranura, modelo, tamaño y velocidad.
- Nuevo fondo PlaySpace y tema SpaceTwo. Puede que haya una sorpresa para quien mire con atención.

**Mejorado**

- Los informes de partida son solo para juegos: las apps de chat y los navegadores ya no cuentan, y programas como Blender tienen su propia lista. Puedes mover cualquier informe con un clic.
- Al cerrar la ventana, Temp Monitor sigue registrando desde la bandeja para que el historial de 7 días se llene. Puedes desactivarlo en Ajustes.
- Ya no hace falta volver a una versión anterior desde la app: si una actualización da problemas, se retira y tu PC vuelve sola a la versión anterior en pocos minutos.
- Los ventiladores de la tarjeta gráfica se ven desde el principio, como «parado en frío» hasta que empiezan a girar.
- Nuevo aspecto para el fondo Estallido de luz: un amanecer de luz sobre el borde de un planeta, ya no es una copia de Arte completo.
- Temp Monitor se reconoce en la tarjeta de programa: sin firma, pero la app oficial.
- Más protección para los archivos de la app, las pruebas de velocidad y capacidad de los discos e Iniciar con Windows.

**Arreglado**

- Las animaciones ya no se pausan porque una app de chat o un navegador fuera el último programa en primer plano.
- Un archivo de ajustes dañado ya no impide que la app arranque.
- La gráfica del historial ya no se rompe en bloques al alejar mucho el zoom, y el puntero sigue siendo una flecha normal encima de ella.

### v2.7.5 - 2026-12-01

**Añadido**

- Cada aviso trae ahora varios consejos y un enlace para buscar el problema en la web.

**Mejorado**

- Textos más claros y sencillos en toda la app, en inglés y español.
- Los apagados de golpe de un disco solo avisan cuando el número sube.
- En el modo Lite, las animaciones y el arte de fondo se muestran en gris, con una nota para activarlos.
- El sensor de la placa base ahora aparece como «Placa base».
- Las actualizaciones y los cambios de clave llegan ahora en pocos minutos.

**Arreglado**

- Las fechas de la página Revisión siguen el idioma de la app.
- Espacios de más tras el nombre de algunos discos.
- Algunos mensajes de error salían en inglés con la app en español.

### v2.7.1 - 2026-11-30

**Arreglado**

- Los avisos de actualización ahora son breves y claros.
- Una barra de progreso acompaña la instalación del controlador de sensores.
- Los consejos de refrigeración se adaptan a los portátiles.
- Menos avisos de calor innecesarios en los discos.

### v2.7.0 - 2026-11-30

**Añadido**

- Velocidad de los ventiladores en el panel, con iconos animados.
- Informes de partida: la fluidez de cada juego y cuánto se calentó el PC.
- Detección de tirones junto a los FPS.
- Atajos de teclado personalizables para el overlay, incluso en juegos.
- Ajustes rápidos del overlay desde la barra de título.
- Nivel de batería y tiempo restante en portátiles.
- Un resumen del PC en un clic para compartir al pedir ayuda.
- Informes de errores opcionales.
- Aviso antes de que caduque la clave, solicitud de renovación en un clic y renovación automática.
- Organiza el panel arrastrando tarjetas u oculta las que no necesites.
- Modo juego: las animaciones se detienen mientras juegas.
- Personalización: 8 temas nuevos, 12 iconos, nuevos fondos y tamaños de texto más grandes.
- Vuelve a la versión anterior si una actualización da problemas.
- Notas de versión tras cada actualización, que puedes desactivar.

**Mejorado**

- Temp Monitor ahora se instala en Archivos de programa y aparece en el menú Inicio. Puedes quitarlo desde Ajustes.
- Gráficos más suaves y un estilo coherente en todas las ventanas.

**Arreglado**

- El historial de 24 horas y 7 días es más fácil de leer.
- Menor uso de la tarjeta gráfica con las animaciones activadas.
- Las temperaturas siguen actualizándose aunque Windows esté ocupado.

### v2.6.1 - 2026-11-30

**Añadido**

- Envía ideas e informes de problemas directamente desde la app.
<!-- /changes:es -->

---

## Licence

Copyright © 2026 xvKvx. All rights reserved.

Temp Monitor may not be used, copied, shared, sold or modified without the author's permission. This repository holds the downloads only; the source code is not published.

It includes open-source components that keep their own licences (listed in `LICENSES.txt` inside the download), among them [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0). The optional sensor driver is [PawnIO](https://github.com/namazso/PawnIO.Setup).
