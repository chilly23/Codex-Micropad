# Rev B connection details

## Current placement / sourcing update

Use the existing `proposed_control_centers.csv` for all geometry: 47 rows, including
board/case envelopes, control axes, all LED targets and holes. X increases right,
Y down, in top view; all values are mm. Case = PCB + (2,2). Width/height describe
bounding boxes; outlines use TOP_LEFT_BOUNDING_BOX, other items use CENTER.
The 16 previous control centers remain unchanged. No MCU/IC position is imposed.
The visible arrangement follows the [official reference](https://openai.com/supply/co-lab/work-louder/);
no official measured PCB coordinate file was located. Proposed LED centers are
not library origins: per-key LEDs use a provisional 5 mm rearward offset pending
switch-window verification. Perimeter LEDs require optical testing. Do not use
this planning CSV as a fabrication CPL file; component rotations are intentionally unset.

`proposed_bom.csv` now contains exact search identifiers and listing links. Search
the C-number in EasyEDA's LCSC/JLCPCB library; for the SuperMini use the linked
community component under All/User libraries. Listed models still need footprint
checks. The low-profile switch listing showed zero stock, although its EasyEDA
model is listed. Electronics placement remains the user's choice; this wiring defines the selected circuit.
U3 is a bare MPR121; its REXT and both bypass capacitors are now in the BOM.

Mechanical caps/enclosure and custom touch copper are not electronic BOM purchases.
Kailh Choc V2, ALPS encoder and ALPS tilting joystick are explicit substitutes;
they do not establish factory part identity or identical feel. The two-switch
implementation under the wide cap is inherited, unverified internal construction.

**Correction:** [Microchip limits GPA7 and GPB7 to outputs](https://support.microchip.com/s/article/GPA7---GPB7-Cannot-Be-Used-as-Inputs-In-MCP23017).
SW8/ACT07 moves to C3 GPIO20; IND1 moves to MCP GPB7. GPA7 is unused output-low.

The PDF is the visual overview. These notes define the proposed carrier wiring.
ESP32-C3 **SuperMini USB-C development board**, not a bare ESP32-C3-MINI module.
Physical header positions and regulator specifications depend on the seller.
No new production schematic or PCB has been released.

## USB power through the SuperMini

Use the SuperMini onboard USB-C connector with a regulated 5V USB supply or power bank.
Retain the board's original USB VBUS-to-5V connection and onboard 3.3V regulator.
No USB trace cut, separate VBUS tap, charger, boost converter, battery pads or upgrade links.

- U1 5V -> V5_SYS -> U4 RGB buffer and LED1..LED21.
- U1 3V3 -> V3V3 -> MCP23017, MPR121, joystick and pull-ups.
- All grounds connect together. LED power is parallel; only LED data is chained.
- Keep local bypass capacitors, RGB level shifter and existing signal resistors.
- Start with a 100mA RGB budget; verify total load, Wi-Fi peaks and board regulator temperature.
- A PC USB port has attach/enumeration/suspend limits; a 1A adapter budget is not permission to draw 1A from a host.
- Do not connect a bare Li-ion cell to 5V or 3V3. A USB power bank provides regulated USB power.
- Do not inject another supply into the board 5V pin while USB is connected.

`all_connections.csv`: one terminal per row; identical Net values connect together.
NC rows never connect together. Blank package pin numbers need exact footprint mapping.
The joystick, encoder, touch sensor, keys, expander and lighting remain in the design.

## I2C

GPIO4 = SDA, GPIO5 = SCL. Initialize explicitly: board-library default pins may differ.
Start at 100 kHz with short wiring. Use a single effective 4.7k pull-up per line to **3.3 V**; count resistors already fitted on breakouts and remove redundant ones as needed. No pull-up may go to 5 V.
Expected seven-bit addresses: MCP23017 0x20; MPR121 0x5A.
Poll both devices: no interrupt GPIO is allocated. Keep transactions bounded and recover a stuck bus without generating false key events.

## MCP23017

Compact selection: **MCP23017T-E/ML, QFN-28-EP, 6 x 6 mm, C629439**.
The old DIP pin numbers are removed: use the manufacturer's QFN pinout and exposed-pad land pattern.

| Signal name | Connection |
|---|---|
| VDD / VSS | 3V3 / GND; 100nF adjacent |
| SCL / SDA | GPIO5 / GPIO4 |
| A0 / A1 / A2 | GND (address 0x20) |
| RESET_N | 10k to 3V3 |
| INTB / INTA / NC | Not connected |
| GPA0..GPA6 | SW1..SW7 |
| GPA7 | Output low; not connected |
| GPB0..GPB4 | SW9..SW13 |
| GPB5 | Encoder push |
| GPB6 | Optional joystick push |
| GPB7 | IND1 output through 1k and white LED to GND |

SW8/ACT07 connects directly to C3 GPIO20. All switches are normally open to GND,
with individual 10k pull-ups to 3V3. A joystick without push leaves GPB6 pulled up.
External pull-ups are counted for 15 switch channels (14 MCP + one direct).
Use BANK=0; write OLATA=OLATB=0 before enabling outputs. Set IODIRA=IODIRB=0x7F,
IPOLA=IPOLB=0 and GPPUA=GPPUB=0x7F. Read GPIOA/B at 0x12/0x13, mask bit7 on
both ports, and read GPIO20 separately. GPB7 drives IND1; GPA7 stays output-low.
Active-low inputs; no matrix scanning or diodes. Aim for a 2-5 ms scan interval
and 5-10 ms stable-state debounce, tuned on hardware.
The wide cap now covers SW2/AG01 and SW3/AG02; these remain separate electrical inputs but combine into one logical push-to-talk hold using OR. Do not emit two commands from the wide key.

## Touch

Use bare **MPR121QR2, QFN-20, C91322**. Pin7 REXT -> 75k -> GND;
pin5 VREG -> 100nF -> GND; pin20 VDD=3V3 with 100nF to GND; pin6 VSS=GND.
Pin4 ADDR=GND; pin2 SCL; pin3 SDA; pin8 ELE0 to electrode. Leave IRQ and ELE1..11
unconnected; disable unused electrodes. See all_connections.csv for each terminal.
Use the manufacturer's initialization/filter/baseline sequence. Configure one electrode; calibrate thresholds with final overlay, case, LED activity and USB noise. The C3 has no native capacitive touch block for this electrode.
Keep the IC next to the electrode. Do not route the raw electrode over the old FFC. Avoid grounded copper under the sensing area unless the chosen sensor layout guide calls for it.

## Joystick

Assumes two passive potentiometers. Active Hall-effect or digital joystick replacements need a new interface review.
Pot outer terminals connect to 3V3/GND. For each wiper: 10k series to ADC node, 20k from node to GND, 100nF from node to GND. X=GPIO0 and Y=GPIO1 (ADC1). Do not use GPIO5/ADC2.
With 3.3 V excitation, nominal maximum is 2.20 V, leaving headroom below the documented C3 high-attenuation 2.5 V range. Use 1% divider resistors and highest supported ADC attenuation. Verify supply tolerance and actual endpoints. The pot's source impedance and divider load introduce nonlinearity; use measured calibration, and review buffering if required accuracy is not met.
Sample after settling, filter, calibrate center/extrema and apply a radial dead zone. Store calibration per unit. Preserve the original planar mechanism where possible; the original part number is still unresolved.

## Encoder

A=GPIO6, B=GPIO7; 10k pull-up on each, common contact to GND. Push connects to MCP GPB5. Use a quadrature transition table or short edge ISR plus queued decoder; do not perform I2C or BLE work inside the ISR. Confirm transitions per detent and sign on the real encoder. Fast turns must be tested during RGB and BLE traffic.

## RGB and indicators

**SN74AHCT1G125DCKR, SC-70-5, C350557** replaces the four-channel DIP buffer.
For the DCK package: pin1 OE_N=GND; pin2 A=GPIO10; pin3=GND; pin4 Y through
330 ohms to LED1 DIN; pin5 VCC=5V. Fit 100nF across supply and pull GPIO10
down with 10k. There are no unused channels. An AHCT part is specified for
3.3 V to 5 V translation; do not substitute HC without reviewing thresholds.
LED1 DOUT -> LED2 DIN, continuing to LED21. Each LED uses 5V/GND and a local 100nF capacitor. Confirm the physical LED pad orientation and data timing from the exact purchased LED datasheet.
Logical order: LED1..13 follow SW1..13; LED14..21 are eight perimeter positions numbered left-to-right then top-to-bottom. Perimeter coordinates remain a layout task. This one-chain map supersedes the original two data lines; host lighting indices must be remapped in firmware.
Set GPIO10 low before output initialization; send black on startup. Use RMT for LED timing and a measured current limiter. 21 x 60mA = 1.26 A is a conservative upper planning value for RGB alone; exact LED revisions may consume less. Base build excludes unrestricted full white.
White indicators: GPIO3 / MCP GPB7 / GPIO21 each -> 1k -> LED anode, cathode to GND. Start at approximately 1 mA or less; verify forward voltage and optical visibility. Set low on initialization. No PWM requirement is assumed.

## Mechanics and CAD

The original 16 control centers are retained in the expanded coordinate CSV. All dimensions are still proposals, not factory measurements. Keep key and dial/joystick geometry while laying out a new carrier under them. Measure the actual SuperMini board, USB shell, solder height and antenna region; do not create a fabrication footprint from generic internet dimensions. Socket headers JSM1/JSM2 are removed. Direct board attachment must be engineered for the actual SuperMini; its drilled headers are not automatically reflow-capable castellations.
The old 34-pin FFC assignment, S3 circuit and reference PCB copper are superseded. Prefer one carrier with short sensing routes. If two boards are required, create and review a new connector pinout and current allocation before layout.
Leave the onboard antenna clear of carrier copper and metal enclosure parts per the actual board antenna design. Access to BOOT/RESET and USB must remain possible.
The original EasyEDA/KiCad archives in reference_original are copied unchanged for context, and are not a C3 conversion. New schematic capture, footprint selection, ERC, layout, DRC and fabrication outputs remain pending.

## Firmware and host scope

The copied OpenMicro firmware is reference material; it is not a C3 target. No working firmware port is claimed by this package.
Required port work: C3 board initialization, MCP input polling/debounce, MPR121 initialization, ADC calibration, direct encoder decoding, one-chain RGB mapping, BLE HID and vendor protocol handling. Standard BLE keyboard/mouse support alone does not establish Codex application compatibility.
C3 USB Serial/JTAG is fixed-function and cannot implement native USB HID descriptors. USB serial control is possible with new firmware and a host bridge, but neither is supplied here. Native wired HID requires another USB-capable MCU or another main board.
Use ../wroom_version/reference_original_source/sources/protocol.md as an interoperability reference, not proof that this revision already works. Test command round trips, lighting, profile indicators, reconnects and held-key release behavior on the intended host.

## Validation boundary

Allocation and PDF layout checks are automated in build_guide.py. Hardware has not been built, firmware has not been ported or compiled, and no electrical ERC/DRC or BLE compatibility testing has occurred. Before fabrication, resolve exact board/module SKUs, mechanics, source-current behavior and sensor/LED calibration.

## Placement correction ? 11 Dec 2026

Whole layout rotated 180 degrees about PCB centre (45.5,45.5).
Use the updated proposed_control_centers.csv over earlier PDF/HTML illustrations.
Top view; origin PCB bottom-left; X right; Y up. Switch centre pitch is 19.05mm
in BOTH axes. With proposed 17.2mm caps, nominal edge gap is 1.85mm.
Do not use unequal footprint bounding-box gaps to place switch centres.
Electrical GPIO/net assignments are unchanged; this is a placement correction.

## Corrected physical numbering
SW1..SW13 and matching LED1..LED13 follow key positions left-to-right, then top-to-bottom.
LED14..LED21 use the same reading order within the perimeter group. LED22..24 are white indicators.
The rotated wide cap covers SW2+SW3, so combine these two in firmware; old SW11/SW12 merge is superseded.
Netlist references use the NEW placement identities. If already placed in CAD, reannotate references to match this CSV before routing.
Earlier guide images and old key legends are not current placement authority.

Latest coordinate convention: PCB bottom-left origin; X right; Y UP.
Read keys by descending Y, then ascending X. Row Y values: 74.075, 55.025,
35.975, 16.925mm. Supersedes earlier top-left/Y-down descriptions.

## Updated key outline
User-reported key/switch outline is 14mm wide by 15mm high, replacing the
previous 17.2mm assumed outline for SW1..13 in the CSV. Keep 19.05mm centre
pitch on both axes: horizontal outline gap 5.05mm, vertical gap 4.05mm.
Confirm whether these dimensions describe the switch body or keycap; visible
keycap gaps and wide-cap mechanical clearance must use the actual cap dimensions.
