# Belkin n52te Custom Wireless ESB Keypad (ZMK)

ZMK firmware configuration for a custom wireless **Belkin n52te** keypad running over **Nordic Enhanced ShockBurst (ESB)** via a dedicated USB receiver dongle (~1 ms latency).

## Firmware Targets (`build.yaml`)
- **`n52te_peripheral`** (`nice_nano//zmk`): Flashed to the SuperMini nRF52840 inside the n52te keypad. Scans the 14-key matrix, 5 thumb switches, separate Space button, and EC11 scroll wheel.
- **`n52te_dongle`** (`nice_nano//zmk` or `seeeduino_xiao_ble`): Flashed to the USB dongle plugged into the PC. Holds the keymap, runs ZMK Studio, and reports over USB HID.
- **`settings_reset`** (`nice_nano//zmk`): Flash first to wipe old Bluetooth bonds before flashing the ESB firmware.
