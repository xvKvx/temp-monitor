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
### v2.7.0 - 2026-11-30

**Added**

- See how fast your fans spin, with fan icons that turn.
- After each game, a short report: how smoothly it ran and how hot things got.
- Besides FPS, you can now see stutters while you play.
- Keyboard shortcuts you choose, even inside a game, to show, hide or lock the small window that sits on top of your game.
- Point at OVERLAY at the top for quick settings of that small window.
- Laptops: battery level and time left.
- One button copies a summary of your PC, handy when you ask someone for help.
- If the app ever crashes, it offers to send the details so it can be fixed.
- A reminder a week before your key runs out, with a button to ask for a new one. A renewed key arrives by itself.
- New background art to choose from, or your own picture.
- Move the dashboard cards where you like by dragging them, and hide the ones you don't need.
- Game mode: the app keeps still while you play, so your graphics card works only for the game.
- Bigger text, and 8 new colour themes (5 of them light).
- Pick the app's icon from 12 designs.
- If an update ever gives trouble, you can go back to the version before. A bad update can also be taken back for everyone.
- This list shows up after each update. You can turn it off.

**Improved**

- Safer: on first start the app moves into Program Files, where other programs can't tamper with it, and adds itself to the Start menu. You can remove it from Settings.
- Smoother, cleaner look, and the smaller windows now match the main one.

**Fixed**

- The 24-hour and 7-day history is easy to read again.
- Uses about half as much graphics power with all animations on.
- Temperatures no longer stop updating when Windows is slow.

### v2.6.1 - 2026-11-30

**Added**

- A Send button for ideas and problems: they reach the author directly and privately.

### v2.6.0 - 2026-11-30

**Added**

- First release: your PC's temperatures explained in plain words, drive health, checks for plugged-in drives, disk space and history.
- See your game's frame rate (FPS).
- A small window that stays on top of your game, a lighter Lite mode, and English and Spanish.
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
2. **Unzip** it anywhere and double-click `TempMonitor.exe`. The first time, it copies itself into Program Files (where other programs cannot change it) and adds **Temp Monitor** to the Start menu; after that you can delete the unzipped folder.
3. Windows may show a blue **"Windows protected your PC"** box, as it does for any small program. Click **More info**, then **Run anyway**.
4. Say **Yes** when Windows asks for administrator permission (reading temperature sensors needs it).
5. The app shows a **PC code**. Send it to the person who gave you Temp Monitor; they send back a **key**. Paste it and press **Activate**.

The key works on that PC only. The PC code is a scrambled fingerprint of the motherboard and contains nothing personal.

## Updates

The app looks for a new version by itself and shows a banner. Every update is checked against a digital signature before it is installed, so only genuine versions from the author are accepted.

## Privacy

Temp Monitor sends nothing about you or your PC anywhere. It contacts the internet only to look for updates, to download the sensor driver if you press that button, and to deliver your note when you press **Send** in Feedback. A note is sealed so that only the author can read it. A PC report or crash report is only sent when you choose to, and you can see exactly what it holds first.

## Requirements

Windows 10 or 11, 64-bit. Processor and motherboard temperatures need the small PawnIO driver; the app offers to install it.

---

## Español

**Temp Monitor** muestra la temperatura de cada componente de tu PC, te explica por qué algo se calienta y qué hacer, revisa la salud de tus discos, revisa las unidades que conectas, y muestra los FPS y una superposición siempre visible junto a tu juego.

**Se comparte de forma privada:** cualquiera puede descargarlo, pero solo funciona con una clave del autor.

1. **Descarga** `TempMonitor-x.y.z.zip` desde la [última versión](https://github.com/xvKvx/temp-monitor/releases/latest).
2. **Descomprímelo** donde quieras y haz doble clic en `TempMonitor.exe`. La primera vez se copia en Archivos de programa (donde otros programas no pueden cambiarlo) y añade **Temp Monitor** al menú Inicio; después puedes borrar la carpeta descomprimida.
3. Si Windows muestra el cuadro azul **"Windows protegió su PC"**, haz clic en **Más información** y luego en **Ejecutar de todas formas**.
4. Di que **Sí** cuando Windows pida permiso de administrador.
5. La app muestra un **código de PC**. Envíalo a quien te dio Temp Monitor; te devolverá una **clave**. Pégala y pulsa **Activar**.

### ¿Qué cambió?

<!-- changes:es -->
### v2.7.0 - 2026-11-30

**Añadido**

- Mira lo rápido que giran tus ventiladores, con iconos que dan vueltas.
- Después de cada partida, un pequeño informe: lo fluida que fue y cuánto se calentó todo.
- Además de los FPS, ahora ves los tirones mientras juegas.
- Atajos de teclado que eliges tú, incluso dentro de un juego, para mostrar, ocultar o bloquear la ventanita que queda encima de tu juego.
- Pasa el ratón por SUPERPOSICIÓN arriba para ajustar rápido esa ventanita.
- Portátiles: nivel de batería y tiempo que queda.
- Un botón copia un resumen de tu PC, útil cuando pides ayuda a alguien.
- Si la app falla alguna vez, ofrece enviar los detalles para que se pueda arreglar.
- Un aviso una semana antes de que caduque tu clave, con un botón para pedir otra. La clave renovada llega sola.
- Nuevos fondos para elegir, o tu propia imagen.
- Coloca las tarjetas del panel donde quieras arrastrándolas, y oculta las que no necesites.
- Modo juego: la app se queda quieta mientras juegas, para que la tarjeta gráfica trabaje solo para el juego.
- Texto más grande, y 8 temas de color nuevos (5 de ellos claros).
- Elige el icono de la app entre 12 diseños.
- Si una actualización da problemas, puedes volver a la versión anterior. Una actualización mala también se puede retirar para todos.
- Esta lista aparece después de cada actualización. Puedes desactivarla.

**Mejorado**

- Más seguro: la primera vez la app se mueve a Archivos de programa, donde otros programas no pueden manipularla, y se añade al menú Inicio. Puedes quitarla desde Ajustes.
- Aspecto más suave y limpio, y las ventanas pequeñas ahora combinan con la principal.

**Arreglado**

- El historial de 24 horas y 7 días vuelve a leerse fácil.
- Usa más o menos la mitad de potencia gráfica con todas las animaciones activadas.
- Las temperaturas ya no dejan de actualizarse cuando Windows va lento.

### v2.6.1 - 2026-11-30

**Añadido**

- Un botón Enviar para ideas y problemas: llegan directamente y en privado al autor.

### v2.6.0 - 2026-11-30

**Añadido**

- Primera versión: las temperaturas de tu PC explicadas con palabras sencillas, salud de los discos, revisión de discos conectados, espacio en disco e historial.
- Mira los cuadros por segundo (FPS) de tu juego.
- Una ventanita que se queda encima de tu juego, un modo Lite más ligero, e inglés y español.
<!-- /changes:es -->

---

## Licence

Copyright © 2026 xvKvx. All rights reserved.

Temp Monitor may not be used, copied, shared, sold or modified without the author's permission. This repository holds the downloads only; the source code is not published.

It includes open-source components that keep their own licences (listed in `LICENSES.txt` inside the download), among them [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0). The optional sensor driver is [PawnIO](https://github.com/namazso/PawnIO.Setup).
