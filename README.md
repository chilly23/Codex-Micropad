# Codex Micropad

A USB-powered control pad built around the ESP32-C3 SuperMini. Keys, joystick, encoder, touch inputs and LEDs in one board.

- `src/ProPrj_Micropad_2026-12-28.epro2`: editable EasyEDA project.
- `src/Schematics/`: schematic PDF.
- `src/Manufacturing/`: Gerbers, BOM and pick-and-place files.
- `src/Layout/`, `src/Images/`, `src/3D Models/`: board previews and mechanical model.
- `docs/`: wiring, parts and design notes.

![Board top](src/Layout/Top%20layer.png)

Use the onboard USB-C supply. Review the wiring and verify footprints before ordering boards. Fabrication exports are included; their presence does not establish electrical validation. Older design notes may describe an earlier unrouted stage. ESP32-C3 USB is Serial/JTAG, not native USB HID; wireless input requires firmware.

MIT license for original project material; third-party component assets retain their own terms.
