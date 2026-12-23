# SKR Mini E3 V2.0 · Diagnosing a board stuck at startup

**Goal** — Determine whether the board boots, resets repeatedly, stalls in firmware or loses only the display. Compare all three boards before attempting a repair. Keep board C as an unmodified reference. See the [ESD guide](ESD_PROTECTION.md) for printer checks before reconnecting anything.

## 1. Preserve the evidence and isolate the board

- Label boards A/B/C. Photograph the last screen, U2 marking, jumper positions and harness orientation. Record firmware image, flash method, any existing firmware.bin → FIRMWARE.CUR rename and whether each symptom follows a particular cable. A rename alone cannot verify the running image.
- Unplug mains, USB and programmer before rewiring. Remove the SD card, display, probe, sensors, fans, motors, bed and hotend. **Never halt the processor with heaters attached.** A halted MCU can leave outputs asserted.
- Check for shorts to ground on VIN, +5 V and 3.3 V unpowered. Compare stabilized resistance in the same polarity across boards. Inspect USB, SD, U6, U12 and connectors under magnification. Stop for a persistent near-short, overheating, unexpected current or rail collapse.
- Use one controlled supply at a time. For full-board testing use correctly polarized, current-limited **12 V DC** at POWER on a bare board, within the [V2.0 input rating](Hardware/BTT%20SKR%20MINI%20E3%20V2.0-PIN.pdf). Start with a conservative limit and record whether it is limiting. A supply in current limit can itself cause a reset loop. Check U6 input ≈5 V, U6 output and J11.1 ≈3.3 V, J11.5 NRST high after reset. Check with a scope for dips and repeated pulses.
- Normal firmware can automatically write settings on startup. If EEPROM content must be preserved exactly, **start with SWD under reset**, keep the CPU halted and arrange an isolated read of U12 before booting. Otherwise collect the following observations without issuing writes.

## 2. USB and passive UART

1. After checking for shorts, try a known-good data cable through a current-protected USB port with VIN disconnected. The [schematic](Hardware/BTT%20SKR%20MINI%20E3%20V2.0SCHpdf.PDF) shows USB 5 V feeding +5 V through a Schottky diode. Check both rails. USB alone leaves motor power absent, so driver errors may be expected. Avoid connecting a suspect printer supply to a host computer.
2. Compare devices before and after connection. On macOS use `system_profiler SPUSBDataType` and `ls /dev/cu.*`. On Linux use `lsusb` and `ls /dev/ttyACM*`. On Windows use Device Manager. Record stable enumeration, repeated disconnects or absence. An ST-Link's own USB entry is independent of the board's USB device.
3. If Marlin exposes a serial port, open it at **115200, 8N1**, no flow control. For example, use `screen /dev/cu.usbmodemXXXX 115200` with the actual port. Send `M115` followed by a newline, then `M105` if responsive. Save all output. Record whether opening the port resets the device. Avoid EEPROM writes, motion and heater commands.
4. For earlier logs disconnect board USB and use bench VIN. With power off, connect a **3.3 V TTL** USB-UART receiver to TFT P3. Leave adapter TX, VCC and reset disconnected. Start capture before powering the board. Do not use RS-232 voltage levels.

```text
Board P3.3   TX2 / PA2  ─────────►  adapter RX
Board P3.4   GND        ──────────  adapter GND
```

The [bundled configuration](../../firmware/V2.0/Marlin-2.0.7.2-SKR-mini-E3-V2.0/Marlin/Configuration.h) selects serial 2 and USB. Other builds can differ. A missing thermistor can produce a temperature error on the bare bench. Record it as evidence of startup progress. A TFT may generate its own splash screen. A stock wired LCD showing a freshly drawn Marlin logo indicates that the MCU reached display code.

## 3. Connect an ST-Link over SWD

Use a probe with NRST and target-voltage sensing. Verify probe labels against its manual. Some clones label a **power output** 3V3. Never connect that output to the powered board. Use short leads. Connect with power removed, GND first, then power the target separately.

```text
Component side, motor sockets at top, USB at right
J11 is immediately left of U2. Square pad faces motor sockets.

    J11                              ST-Link
  1  ■   3.3 V  ───────────────────  VTref / VAPP sense only
  2  ●   SWDIO  ───────────────────  SWDIO
  3  ●   GND    ───────────────────  GND
  4  ●   SWCLK  ───────────────────  SWCLK
  5  ●   RESET  ───────────────────  NRST
```

Cross-check [numbered pads](Hardware/BTT%20SKR%20MINI%20E3%20V2.0top.pdf) and [pinout](Hardware/BTT%20SKR%20MINI%20E3%20V2.0-PIN.pdf). Confirm J11.3 continuity to ground and measure J11.1 before attaching the probe. Never assume the probe's physical order matches J11.

### Option A — STM32CubeProgrammer

Select ST-LINK, SWD and a low clock (about 100–400 kHz). Try **Hot Plug** first to preserve the running state. Record target voltage, device ID, flash size and whether flash can be read. Use **Under Reset** with hardware reset if normal attach fails. See [ST UM2237](https://www.st.com/resource/en/user_manual/dm00403500-stm32cubeprogrammer-stmicroelectronics.pdf).

If readable, save a binary starting at 0x08000000 for the verified flash length. The [STM32F103RCT6](https://www.st.com/resource/en/datasheet/stm32f103rc.pdf) nominally has 256 KiB (0x40000 bytes). Include the bootloader. This backup excludes external U12. Stop if offered readout unprotection, erase, option-byte changes or programming.

### Option B — OpenOCD and GDB

The following example targets **OpenOCD 0.12.0** with its [HLA ST-Link configuration](https://github.com/openocd-org/openocd/blob/v0.12.0/tcl/interface/stlink.cfg). Close CubeProgrammer first. Use a separate working directory per board. Newer ST-Link scripts may use a different transport, so use the SWD transport name from the installed script if it differs from hla_swd.

```sh
openocd -f interface/stlink.cfg -c "transport select hla_swd" -f target/stm32f1x.cfg \
  -c "adapter speed 400" -c "init"
```

In a second terminal connect with `telnet localhost 4444`. Capture this **before any reset** if possible. Halting affects timing and watchdog behavior.

```text
halt
reg
mdw 0xE0042000 1
mdh 0x1FFFF7E0 1
mdw 0x40021024 1
mdw 0xE000ED28 5
mdw 0x08000000 2
```

| Read | Interpretation |
|---|---|
| reg | Save PC, LR, xPSR and stack pointers. Sample several times using resume, a short wait and halt. |
| DBGMCU_IDCODE / flash size | Record device revision and capacity in KiB. Check against the package. |
| RCC_CSR | Bits 31…26 are low-power, window watchdog, independent watchdog, software, power and pin reset flags. Multiple flags can accumulate. Firmware may have cleared them. |
| CFSR, HFSR, DFSR, MMFAR, BFAR | Check fault bits. Interpret address registers only with their respective valid bits set. Debug events can set DFSR. |
| First two flash words | Bootloader initial stack pointer should point into or just above SRAM and reset vector should be an odd Thumb address in executable memory. This does not verify the application. |

For a confirmed 256 KiB part only, while halted, use `dump_image board-A.bin 0x08000000 0x40000` in OpenOCD. Choose a unique filename each time. Hash the saved file with `shasum -a 256 board-A.bin` in the shell. Compare only equivalent firmware regions with a known build after checking its linker origin. Full flash contains more than the update binary.

**If attach fails**, check VTref, GND, SWDIO, SWCLK and NRST. Confirm the probe on a known-good target. Restart OpenOCD with the following command, which deliberately resets the CPU and loses the previous live state.

```sh
openocd -f interface/stlink.cfg -c "transport select hla_swd" -f target/stm32f1x.cfg \
  -c "adapter speed 100" \
  -c "reset_config srst_only srst_nogate connect_assert_srst" \
  -c "init" -c "reset halt"
```

The [V2.0 pin file](../../firmware/V2.0/Marlin-2.0.7.2-SKR-mini-E3-V2.0/Marlin/src/pins/stm32f1/pins_BTT_SKR_MINI_E3_V2_0.h) requests DISABLE_DEBUG. [Marlin startup](../../firmware/V2.0/Marlin-2.0.7.2-SKR-mini-E3-V2.0/Marlin/src/MarlinCore.cpp#L957) can disable SWD when supported by the HAL. A connection that drops after resume may therefore be firmware-related. Under-reset access alone cannot reveal the original stalled PC.

With the **exact matching** ELF, use `arm-none-eabi-gdb firmware.elf` and enter:

```text
target remote localhost:3333
info registers
x/8i $pc
bt
```

Do not issue `load`. Record repeated PCs and callers. A stable PC may be an idle loop, error handler or polling loop. A fault handler may require decoding the stacked exception frame. After capture, use `detach` only if safe to resume. Disconnect power before removing wires.

References for interpretation and commands include [RM0008](https://www.st.com/resource/en/reference_manual/cd00171190.pdf), [Cortex-M3 PM0056](https://www.st.com/resource/en/programming_manual/cd00228163.pdf), [OpenOCD commands](https://openocd.org/doc/html/General-Commands.html) and [reset configuration](https://openocd.org/doc/html/Reset-Configuration.html).

## 4. Localize the stall before replacing U12

The [bundled startup sequence](../../firmware/V2.0/Marlin-2.0.7.2-SKR-mini-E3-V2.0/Marlin/src/MarlinCore.cpp#L1079) draws the splash, resets UI status, loads settings and later initializes temperatures, endstops and steppers. The display can remain unchanged across multiple stages.

1. With a high-impedance logic analyzer, capture U12 at startup. For the standard eight-pin [AT24C32 family](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-8866-SEEPROM-AT24C32D-Datasheet.pdf), verify the actual suffix and package first. Pin 4 is GND, 8 is 3.3 V, 5 is SDA (PB7, R76) and 6 is SCL (PB6, R75). Both pull-ups are 4.7 kΩ. Expect idle high and seven-bit address **0x50** with A0–A2 grounded.
2. Distinguish no transaction, stuck-low line, repeated NACK and acknowledged reads. Check pull-ups, supply and continuity before blaming the EEPROM. A low line can come from U2, U12 or a short. Do not attach a second active bus master while the MCU is driving the bus.
3. Only after backups, use one board for a diagnostic build. Enable MARLIN_DEV_MODE in [Configuration_adv.h](../../firmware/V2.0/Marlin-2.0.7.2-SKR-mini-E3-V2.0/Marlin/Configuration_adv.h#L3578), retain SWD if supported and disable EEPROM_AUTO_INIT to avoid automatic initialization. Capture P3 output. SETUP_RUN logs **before** the call. Record the last line and confirm with a breakpoint if possible.
4. Compare with an otherwise identical build with EEPROM_SETTINGS and EEPROM_CHITCHAT disabled. Keep EEPROM_AUTO_INIT off. Use the verified board environment and correct bootloader offset. If startup advances, investigate the settings path, stored data and I²C electrically before replacing U12. If it still stalls, locate the next failing call. Never erase the bootloader as a diagnostic shortcut.

## 5. Decide what to repair

| Finding | Next action |
|---|---|
| USB responds to M115, LCD frozen | Inspect display, cable, reset and display firmware. |
| UART works, USB absent | Check USB connector, cable, RV3–RV5, R29/R30, host and firmware USB configuration. |
| Repeating startup banner | Correlate NRST, 3.3 V and watchdog flags with the restart. |
| SWD works only under reset | Check debug remapping and startup code before suspecting silicon. |
| SWD works and I²C stalls | Compare all three captures and isolate the faulty device or trace. |
| No SWD even under reset | Recheck probe, wiring, rails, oscillator-independent reset behavior and MCU marking. Escalate to board-level inspection. |

Record one row per attempt. Reconnect only inspected peripherals, one at a time with power off. Keep heaters disconnected until control and sensing are verified. Stop if a common accessory reproduces the failure.

| Board | Supply / current | 5 V / 3.3 V / NRST | USB / last UART line | SWD / PC / fault | I²C / next action |
|---|---|---|---|---|---|
| A | | | | | |
| B | | | | | |
| C | | | | | |
