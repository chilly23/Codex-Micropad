CODEX MICRO / ESP32-C3 SUPERMINI / USB POWER

Power from the SuperMini onboard USB-C connector, using a USB supply or power bank.
Keep the SuperMini power circuitry unmodified. No added charger, boost, battery
connector, power switch, bypass/output links or USB VBUS isolation modification.

Retained: keys, MCP23017 expander, joystick, encoder, MPR121 touch, RGB LEDs,
white indicators, RGB level shifter and required resistors/decoupling capacitors.

all_connections.csv -- terminal-to-net wiring; same Net = connected, except NC.
proposed_bom.csv -- active parts and EasyEDA search identifiers.
proposed_control_centers.csv -- unchanged control placement.
connection_details.md -- wiring and USB supply requirements.
Codex_Micro_C3_SuperMini_Visual_Guide.pdf -- restored USB-powered visual guide.

Design guidance only: not a routed or electrically tested C3 PCB. Mechanical
symbol-to-footprint mapping still needs verification. C3 USB is Serial/JTAG,
not native USB HID. Wi-Fi/BLE require firmware implementation.

Historical source files: ../wroom_version/reference_original_source/
