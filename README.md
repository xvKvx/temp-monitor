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
### v2.6.1 - 2026-11-30

**Added**

- Send button in Feedback: your idea or problem reaches the author directly, sealed so only the author can read it.

### v2.6.0 - 2026-11-30

**Added**

- First release: temperatures with plain-language advice, drive health, plug-in drive checks, disk space and history.
- FPS of the game in front, on the dashboard and the overlay.
- Overlay you can customise, Lite mode, English and Spanish.
<!-- /changes:en -->

Older versions: [all releases](https://github.com/xvKvx/temp-monitor/releases).

## What it does

| | |
|---|---|
| **Temperatures** | Processor, graphics card, motherboard and every drive, with each part's own warm and hot limits. |
| **Plain-language advice** | When something heats up it says why (which program is working it) and what to do. |
| **FPS** | Frame rate of the game in front. Nothing is added to the game. |
| **Overlay** | A small always-on-top readout beside your game. You pick the lines: FPS, temperatures, memory, clock and more. |
| **Drive health** | Wear, errors, hours of use and free space for each drive, in words rather than raw numbers. |
| **Plug-in drive check** | Checks a USB stick or new drive for autorun tricks, disguised programs and malware (Microsoft Defender) before you open it. |
| **Space** | Shows which folders fill a drive. |
| **History** | Temperature charts for up to 7 days. |
| **Lite mode** | Just temperatures, FPS and the busiest programs, using very little. |
| **Feedback** | A button to send the author an idea or a problem, straight from the app. |
| **English and Spanish** | Switch in Settings. |

<p align="center">
  <img src="docs/overlay.png" alt="Overlay" width="180">
</p>

## How to get started

1. **Download** `TempMonitor-x.y.z.zip` from the [latest release](https://github.com/xvKvx/temp-monitor/releases/latest).
2. **Unzip** it anywhere and double-click `TempMonitor.exe`. Nothing else needs installing.
3. Windows may show a blue **"Windows protected your PC"** box, as it does for any small program. Click **More info**, then **Run anyway**.
4. Say **Yes** when Windows asks for administrator permission (reading temperature sensors needs it).
5. The app shows a **PC code**. Send it to the person who gave you Temp Monitor; they send back a **key**. Paste it and press **Activate**.

The key works on that PC only. The PC code is a scrambled fingerprint of the motherboard and contains nothing personal.

## Updates

The app looks for a new version by itself and shows a banner. Every update is checked against a digital signature before it is installed, so only genuine versions from the author are accepted.

## Privacy

Temp Monitor sends nothing about you or your PC anywhere. It contacts the internet only to look for updates, to download the sensor driver if you press that button, and to deliver your note when you press **Send** in Feedback. A note is sealed so that only the author can read it.

## Requirements

Windows 10 or 11, 64-bit. Processor and motherboard temperatures need the small PawnIO driver; the app offers to install it.

---

## Español

**Temp Monitor** muestra la temperatura de cada componente de tu PC, te explica por qué algo se calienta y qué hacer, revisa la salud de tus discos, revisa las unidades que conectas, y muestra los FPS y una superposición siempre visible junto a tu juego.

**Se comparte de forma privada:** cualquiera puede descargarlo, pero solo funciona con una clave del autor.

1. **Descarga** `TempMonitor-x.y.z.zip` desde la [última versión](https://github.com/xvKvx/temp-monitor/releases/latest).
2. **Descomprímelo** donde quieras y haz doble clic en `TempMonitor.exe`. No hay que instalar nada más.
3. Si Windows muestra el cuadro azul **"Windows protegió su PC"**, haz clic en **Más información** y luego en **Ejecutar de todas formas**.
4. Di que **Sí** cuando Windows pida permiso de administrador.
5. La app muestra un **código de PC**. Envíalo a quien te dio Temp Monitor; te devolverá una **clave**. Pégala y pulsa **Activar**.

### ¿Qué cambió?

<!-- changes:es -->
### v2.6.1 - 2026-11-30

**Añadido**

- Botón Enviar en Sugerencias: tu idea o problema llega directamente al autor, sellado para que solo el autor pueda leerlo.

### v2.6.0 - 2026-11-30

**Añadido**

- Primera versión: temperaturas con consejos claros, salud de discos, revisión de unidades conectadas, espacio en disco e historial.
- FPS del juego que está al frente, en el panel y en la superposición.
- Superposición personalizable, modo Lite, inglés y español.
<!-- /changes:es -->

---

## Licence

Copyright © 2026 xvKvx. All rights reserved.

Temp Monitor may not be used, copied, shared, sold or modified without the author's permission. This repository holds the downloads only; the source code is not published.

It includes open-source components that keep their own licences (listed in `LICENSES.txt` inside the download), among them [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0). The optional sensor driver is [PawnIO](https://github.com/namazso/PawnIO.Setup).
