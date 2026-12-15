
# MiSTer_DB15_Cores

Colección de *cores* arcade modificados para **MiSTer FPGA** con soporte nativo para mandos y *sticks* arcade **DB15 / SNAC** a través del puerto *User I/O*.

## ⚠️ Notas e instrucciones de uso

* **Configuración del archivo `.mra`:** Abre el archivo `.mra` con un editor de texto y cambia el nombre dentro de la etiqueta `<rbf>****</rbf>` para que coincida exactamente con el nombre del archivo `.rbf` correspondiente.
* **Rally Bike:** Por ahora, el botón *Start* funciona con el cuarto botón del mando DB15. Se actualizará próximamente para que corresponda con el botón *Start* real.

  ## Twin Eagle and Thundercade  Custom Modifications mode Turbo

### 1. Native Dual DB15 (SNAC / User I/O) Support
* **Zero-Latency 2-Player Controls:** Added `joy_db15` support through the DE10-Nano User I/O port (`USER_IN[5]`, `JOY_CLK`, `JOY_LOAD`), supporting 2-player DB15 SNAC adapters simultaneously alongside standard USB controllers.
* **OSD Configuration:** Selectable via `UserIO Joystick -> DB15` in the MiSTer OSD menu.
* **OSD Shortcut:** Pressing `Start + Button 3` on Player 1 opens the MiSTer OSD menu directly from the arcade control panel.

### 2. Main CPU Turbo Mode (Slowdown Mitigation)
* **Overclocking Options:** Added a clock-enable divider override for the main Motorola 68000 CPU (default 8 MHz on boards like *Twin Eagle*), selectable from the OSD (`CPU Turbo`):
  * **Off:** Original hardware speed (8 MHz).
  * **1.5x (12 MHz):** Moderate boost to reduce heavy sprite slowdowns.
  * **2x (16 MHz):** Full speed boost (matching the 16 MHz specification of higher-clocked boards on the same hardware) to eliminate slowdowns completely.
* **Audio & Video Preservation:** Video pixel clock (60 Hz) and sound sub-systems (X1-010 / 65C02 / YM) remain locked to their original frequencies to prevent sync issues or audio pitch distortion.


# Mystic Warriors (Konami GX128) — MiSTer-DB9 / DB15 Support

Fork of the **Mystic Warriors (1993)** arcade core for MiSTer FPGA with native zero-latency **User I/O joystick support** (DB15 Neo Geo / Arcade, DB9 Mega Drive, and Saturn) powered by the unified **MiSTer-DB9** framework.

## What's Implemented
* **Multi-Protocol User I/O:** Full support for **DB15** (Neo Geo / Arcade splitters), **DB9MD** (Mega Drive 3/6-button), and **Sega Saturn** controllers.
* **OSD Integration:** Added the `Input / DB15` menu (`UserIO Joystick` and `UserIO Players` 1P/2P) using 128-bit `hps_io` (`WIDE=1`), plus full OSD navigation and `Start + C` OSD hotkey.
* **Custom Arcade Button Mapping:** Standard **Shoot** (A), **Jump** (B), and **Coin** (Select), with **Start** mapped to the Neo Geo **Start** button as well as **C** and **D** for convenience on 4/6-button arcade sticks.
* **USB Coexistence:** User I/O controls are OR-merged with standard USB/HPS gamepads so both can be used simultaneously.

## Building
Compile `MysticWarriors.qpf` using **Intel Quartus Prime Lite 17.0.2** targeting Cyclone V (`5CSEBA6U23I7`).
