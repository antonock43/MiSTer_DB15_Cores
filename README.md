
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
