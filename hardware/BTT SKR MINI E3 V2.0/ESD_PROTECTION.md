# SKR Mini E3 V2.0 · Static discharge protection

Three boards stopped advancing past a startup screen after suspected static events at about 20% RH. Reflashing did not restore operation. **Start with the [diagnostic plan](DIAGNOSTICS_PLAN.md) on an unmodified board.** Keep one board untouched as a reference. A shared cable, display, supply fault or persistent settings problem could produce repeated symptoms. No failure path has been confirmed.

These are proposed retrofits for the **V2.0**. Check actual component markings and continuity against the [schematic](Hardware/BTT%20SKR%20MINI%20E3%20V2.0SCHpdf.PDF), [pinout](Hardware/BTT%20SKR%20MINI%20E3%20V2.0-PIN.pdf), [top](Hardware/BTT%20SKR%20MINI%20E3%20V2.0top.pdf) and [bottom](Hardware/BTT%20SKR%20MINI%20E3%20V2.0bot.pdf) before soldering. Bottom views are mirrored.

**Blue** shows existing circuitry. **Orange with a + label** marks proposed soldered additions. The drawings omit unrelated connections. For the unidirectional TVS diodes shown, K is the cathode on the signal. The anode goes to the adjacent signal ground. Confirm polarity from the package drawing.

**For hand soldering directly onto installed parts, use the [piggyback guide](#hand-soldered-clamps) first.** The series resistors in the adapter diagrams require an interrupted conductor and are omitted for this retrofit.

## 1. Check the printer before fitting another board

1. Unplug mains, USB and all other power sources. Let the supply discharge. Work on a grounded dissipative mat with appropriate ESD precautions. Never use a deliberate spark as a test.
2. On a Class I machine, check continuity from protective earth to the PSU case and exposed metal intended to be bonded. Check across painted or anodized joints, including the electronics and LCD enclosures. A continuity beep is only a screening test. Have a qualified technician resolve questionable mains insulation or protective bonding.
3. Check the gantry, carriage and heatsink separately. Wheels and belts can leave them floating. Where appropriate, add short flexible bonding braid to the bonded frame with secure terminations and strain relief. Check full travel, hot clearances and any probe that relies on electrical isolation. Keep protective earth separate from heater returns. Do not arbitrarily bond DC negative to earth.
4. With loads disconnected at both ends where possible, check heater leads for unintended continuity to the block, bed plate or frame. Inspect flex points for chafing and verify connector polarity. A multimeter cannot rule out insulation failure under voltage or heat. Investigate leakage before reconnecting electronics.
5. Route each sensor with its return, away from heaters and motors. Twist each motor winding pair separately. Try a clamp-on ferrite around the **whole** suspect cable including its return. Record results with USB absent and present. Higher humidity can reduce charge generation but cannot guarantee immunity. See [ESD Association fundamentals](https://www.esda.org/assets/Documents/Fundamentals-of-ESD-Part-1-An-Introduction-to-ESD.pdf).

## 2. Choose the entry point from the evidence

| Observation | First intervention |
|---|---|
| Touching the display precedes failure or NRST pulses disappear with the display disconnected | Check display bonding, then isolate its RESET branch |
| Fault follows the moving harness | Check insulation and bonding, then protect J5 and the relevant switch inputs |
| Fault follows a USB host | Check the shell, host ground and cable path before changing USB components |
| Board stalls with all harnesses removed | Locate the failed startup stage first. Added clamps cannot repair a damaged MCU or EEPROM |

Fit **one change at a time**. Use a small connector adapter with a ground plane where pads are too far apart. Route the incoming signal to the TVS pad first, then through any series resistor toward the board. Keep the return short and wide with a ground via beside the pad. Long flying leads add inductance. See [TI's ESD layout guide](https://www.ti.com/lit/an/slvaex9b/slvaex9b.pdf).

## Hand-soldered clamps

![Orange unidirectional TVS soldered across the blue capacitor end caps, cathode to signal and anode to ground](diagrams/piggyback.svg)

The V2.0 has five convenient 100 nF capacitors connected between a signal and ground. Leave each capacitor installed. **Solder one unidirectional diode across its metal ends** only where both leads sit on exposed metal without bending or bridging. The RESET clamp protects the shared node locally. A connector clamp can intercept a discharge earlier.

| Circuit | Piggyback site | Find it on the component side, motors at top | Check cathode continuity to |
|---|---|---|---|
| X | C1 | Left of R1 and R2 above X-STOP | J1.1 |
| Y | C4 | Left of R3 and R4 above Y-STOP | J2.1 |
| Z | C10 | Left of R5 and R7 above Z-STOP | J3.1 |
| E0 switch | C13 | Between R8 and C33 above E0-STOP | J4.3 |
| Shared RESET | C30 | Between R25 and the reset button | J11.5 |

1. Disconnect every power source. With cables unplugged and capacitors discharged, identify the grounded end using J11.3. Confirm the other end has direct continuity to the listed signal. Stop if the measurements disagree. Never use a nearby pull-up or series resistor as the mounting site.
2. **Dry-fit before ordering in quantity.** The [top artwork](Hardware/BTT%20SKR%20MINI%20E3%20V2.0top.pdf) suggests about 1.6 mm between pad centers at all five locations, scaled against J11. Actual exposed end-cap spacing and height must be checked on the board. Start with SOD-523 for these sites. SOD-323 is easier to handle but generally better suited to adjacent header solder joints.
3. Under magnification, flux both ends, tack one lead with fine solder and let it cool. Check alignment, then solder the other end. Avoid prolonged heat, pressure on the ceramic and solder bridges to adjacent parts. If the part rocks or needs a solder blob to span a gap, use the connector option instead.
4. Inspect both joints and check for a new short before applying power. Verify the idle voltage and switching or reset function after each addition. A piggyback clamp adds no series impedance.

**Shopping list for the five sites:** five [ESD321DYAR](https://www.ti.com/lit/ds/symlink/esd321.pdf) for RESET and four verified 3.3 V switch inputs. Omit unused inputs. Use only one clamp at C30 even with both displays connected. No extra resistors or capacitors are needed for this version.

### Hand-solderable alternatives

| Application | Part and datasheet | Placement limits |
|---|---|---|
| 3.3 V signal, compact | [TI ESD321DYAR](https://www.ti.com/lit/ds/symlink/esd321.pdf) · SOD-523, 3.6 V standoff | First choice for C1, C4, C10, C13 and C30. Choose DYA, avoid the leadless DPY version. |
| 3.3 V signal, larger leads | [Nexperia PESD3V3U1UA](https://assets.nexperia.com/documents/data-sheet/PESD3V3U1UA.pdf) · SOD-323, 3.3 V standoff | Try across connector signal and GND after checking fit. Use only if maximum normal signal voltage stays within 3.3 V including tolerance. |
| 5 V signal, compact | [TI TPD1E05U06DYAR](https://www.ti.com/lit/ds/symlink/tpd1e05u06.pdf) · SOD-523, 5.5 V standoff | Only where an existing signal-to-ground footprint fits. No such filter capacitor is shown for J5. |
| 5 V signal, larger leads | [Nexperia PESD5V0U1UA](https://assets.nexperia.com/documents/data-sheet/PESD5V0U1UA_UB_UL.pdf) · SOD-323, 5 V standoff | Adjacent header pads only if the signal never exceeds 5 V in normal operation. |
| Two data lines on a separate board | [ST USBLC6-2SC6](https://www.st.com/resource/en/datasheet/usblc6-2.pdf) · SOT-23-6 | Hand-solderable USB alternative with VBUS and GND connections. Requires a dedicated layout. Do not stack on RV3–RV5. |

For a header installation, dry-fit on the **underside** and verify clearance to the enclosure. Use the signal/GND pairs in section 4. At J5 the adjacent pairs are **1/2** and **3/2**. Both share pin 2. Check mechanical clearance for two diodes and avoid pin 4 (power). If either cannot fit, use an adapter. SOD-123 packages generally overhang these capacitor sites. Multi-pin SOT-23 parts cannot substitute directly for a two-terminal clamp.

## 3. Display and RESET

![Existing R25 and C30 in blue with an orange clamp and 330 ohm series resistor on the external reset branch](diagrams/reset.svg)

EXP1 J10 pin 7 and TFT P3 pin 1 both reach U2 NRST. Use J10 pin 2 or P3 pin 4 for the corresponding ground. K1, R25 and C30 stay on the MCU side. Preserve the local button and J11 debugger reset.

- For each connected external RESET branch, fit D1 and a **330 Ω** series resistor in a pass-through adapter. The resistor must interrupt that conductor. Soldering it across an intact trace does nothing.
- Check the display releases reset to 3.3 V. Verify a remote reset pulls NRST reliably low and releases cleanly. If the device drives 5 V onto NRST, resolve the interface mismatch first.
- For other display signals, choose D1 or D2 per measured and specified logic levels. D3 handles four independent lines. Start with clamps alone. If ringing is observed, try **33 Ω** at the driving end on a unidirectional line and verify timing. Leave power and ground continuous.

## 4. Endstops and filament switch

![X endstop with existing pull-up, capacitor and series resistor in blue and a new shunt TVS in orange](diagrams/endstop.svg)

For a passive switch with the board's 3.3 V pull-up, add one D1 across signal and ground on each used input. No trace cut is needed. A tiny SOD-523 package generally needs a carrier across 2.54 mm header pads. Keep the original RC network.

| Header | Signal | GND | Existing pull-up / series / capacitor |
|---|---|---|---|
| J1 X | 1 · PC0 | 2 | R1 / R2 / C1 |
| J2 Y | 1 · PC1 | 2 | R3 / R4 / C4 |
| J3 Z | 1 · PC2 | 2 | R5 / R7 / C10 |
| J4 E0 | 3 · PC15 | 2 | R8 / R9 / C13 |

J4 pin 1 supplies **+5 V**. Check any active sensor's output voltage before choosing a clamp. A 5 V supply alone does not determine the signal voltage. Check DIAG jumper configuration and sensorless homing if used.

## 5. Z probe

![One J5 signal per channel with orange clamp and optional 100 ohm series resistor leading to the existing MCU input or output](diagrams/probe.svg)

Repeat the circuit independently for J5 pin 1 PROBE (PC14) and pin 3 SERVOS (PA1). Use GND pins 2 and 5 respectively. Pin 4 is PWR. Identify conductors by the BTT pinout, since harness colors vary. Do not join the two signals.

Choose D1 for a verified 3.3 V line or D2 for a compatible 5 V line. Confirm the MCU input itself tolerates the sensor's output. **A TVS cannot level-shift a continuous overvoltage.** On an adapter, try 100 Ω per line after the clamp if drive current and timing allow. Check deployed, stowed and triggered states without moving Z before testing homing.

## 6. USB, thermistors and supply

![Existing USB data lines and VBUS have separate varistors to the shell, coupled to board ground through C41](diagrams/usb.svg)

Only junction dots indicate connections. The V2.0 drawing places RV3 on VBUS, RV4 on D− and RV5 on D+. All return to the shell, coupled to logic ground through C41. USB signal ground is separately connected to GND. Check actual shell-to-case continuity and the host return path. Avoid bridging C41 by default. If redesigning USB entry, evaluate chassis contact at the opening and low-capacitance D3 on the data pair with short, symmetric routing. Verify enumeration and sustained transfers.

- **TH0 and THB** already have RV1/RV2, 4.7 kΩ pull-ups and **10 µF** C27/C28 to analog ground. Check for leakage and compare readings with a known resistance. Avoid adding leakage to these safety-critical inputs.
- **12/24 V input** has F1 and a reverse-polarity path. Do not fit a generic 24 V TVS solely by nominal voltage. Measure the maximum supply and transient waveform, then check clamp voltage at actual pulse current against every load, including the [TMC2209](https://www.analog.com/en/products/tmc2209.html), regulator and capacitors. Check fuse coordination and pulse energy. Leave this change out until the measurements support it.
- **MicroSD and motors** need separate investigation if implicated. Keep the card opening shielded from fingers where practicable. Do not fit logic-level clamps to motor, fan or heater outputs.

## Optional adapter parts (separate PCB only)

Each link opens a manufacturer datasheet. Quantities are per protected line unless indicated. Alternatives require a fresh pinout, footprint, leakage, clamping and capacitance check. The component's IEC rating does not establish system immunity.

| ID and use | Preferred part | Alternative |
|---|---|---|
| D1 · 3.3 V logic, one unidirectional channel | [TI ESD321](https://www.ti.com/lit/ds/symlink/esd321.pdf), 3.6 V standoff, SOD-523 option | [TI ESD351](https://www.ti.com/lit/ds/symlink/esd351.pdf), 3.6 V, DFN1006 |
| D2 · 5 V logic, one channel | [TI TPD1E05U06](https://www.ti.com/lit/ds/symlink/tpd1e05u06.pdf), 5.5 V, unidirectional | [TI TPD1E10B06](https://www.ti.com/lit/ds/symlink/tpd1e10b06.pdf), bidirectional, 12 pF, slow lines only after checking negative clamping |
| D3 · four channels on a PCB | [TI TPD4E05U06](https://www.ti.com/lit/ds/symlink/tpd4e05u06.pdf), 5.5 V | Four [TPD1E05U06](https://www.ti.com/lit/ds/symlink/tpd1e05u06.pdf) singles with revised layout |
| Series resistors · 330 Ω RESET, 100 Ω probe, optional 33 Ω display | [Vishay CRCW0805 e3](https://www.vishay.com/docs/20035/dcrcwe3.pdf), 1% | [Vishay CRCW1206 e3](https://www.vishay.com/docs/20035/dcrcwe3.pdf), 1%, larger pads |

For an adapter build, one RESET branch, three passive switches and two verified 3.3 V probe signals require six D1 channels, one 330 Ω and two 100 Ω resistors if both probe resistors are fitted. D3 replaces groups of discrete channels where appropriate. Standoff voltage is the normal operating limit, not the residual voltage during a strike.

## Acceptance checks

With power removed, inspect part orientation, check for bridges and verify each adapter pin end to end. Start current-limited with heaters disconnected. Compare rail voltage, startup logs and current before and after each change. Exercise the display, reset, USB and all switches (Marlin `M119`). Check both temperature readings and probe transitions. Verify motion limits, heat control and thermal protection under supervision before returning to service. Record RH and normal-use results. Formal immunity claims require controlled ESD testing.
