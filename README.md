# Belkin n52te Custom Wireless/Wired Keypad (ZMK)

> **[📖 Open the Full Interactive Hardware & ZMK Manual](https://deerez.github.io/zmk-config-n52te)**

Custom wireless (BLE) and USB-C ZMK firmware configuration for a 3-PCB modded **Belkin Nostromo n52te** powered by a **SuperMini nRF52840** (`nice_nano//zmk`) and a **3.7V 500mAh LiPo** battery, with live key remapping via [ZMK Studio](https://zmk.studio).

---

## Hardware Pinout Summary (SuperMini nRF52840 — Flipped Layout)

### Power & LiPo Battery
* **`B-` (Top-Left Pad):** LiPo Battery `-` (Black wire)
* **`B+` (Top-Right Pad):** SPDT Slide Switch middle pin (`COM`) → Switch `ON` pin connects to LiPo Battery `+` (Red wire); leave `OFF` pin empty
* **`BOOST` Jumper (Backside):** Leave open/unbridged for batteries ≤ 500mAh (charges at 100mA)

### PCB 1: 14-Key Main Matrix (Left Edge — Straight 1-to-1, `row2col`)
*Keeps existing `1N4148` diodes. Leave PCB 1 Pins 9 & 10 (unused LEDs) and bottom pads `104` / `106` empty.*

| SuperMini Pad | ZMK GPIO | PCB 1 (`U$1`) | Matrix Signal |
| :--- | :--- | :--- | :--- |
| **`006`** | `P0.06` | Pin 1 | `ROW1` |
| **`008`** | `P0.08` | Pin 2 | `ROW2` |
| **`017`** | `P0.17` | Pin 3 | `ROW3` |
| **`020`** | `P0.20` | Pin 4 | `COL1` |
| **`022`** | `P0.22` | Pin 5 | `COL2` |
| **`024`** | `P0.24` | Pin 6 | `COL3` |
| **`100`** | `P1.00` | Pin 7 | `COL4` |
| **`011`** | `P0.11` | Pin 8 | `COL5` |

### PCB 2: 5-Button Thumb Cluster (Right Edge — Zero Diodes)
*Each switch connects between its signal pad below and the shared right-side **`GND`** pad.*

| SuperMini Pad | ZMK GPIO | Control | Notes |
| :--- | :--- | :--- | :--- |
| **`GND`** | `GND` | Common Ground | Pin 2 of all 5 thumb switches |
| **`002`** | `P0.02` | D-Pad UP | Layer 0: `Up` / Layer 1: `BT_PRV` |
| **`115`** | `P1.15` | D-Pad LEFT | Layer 0: `Left` / Layer 1: `BT_CLR` |
| **`113`** | `P1.13` | D-Pad DOWN | Layer 0: `Down` / Layer 1: `BT_NXT` |
| **`111`** | `P1.11` | D-Pad RIGHT | Layer 0: `Right` / Layer 1: `Enter` |
| **`010`** | `P0.10` | Extra Thumb (`BTN5`) | Hold for **Layer 1 (`Function`)** |

### PCB 3: Scroll Wheel & Separate Space Button (Right Edge — Zero Diodes)
*Shares the right-side **`GND`** pad with PCB 2.*

| SuperMini Pad | ZMK GPIO | Control | Notes |
| :--- | :--- | :--- | :--- |
| **`GND`** | `GND` | Common Ground | EC11 middle pin `C` & Space switch Pin 2 |
| **`031`** | `P0.31` | EC11 Scroll Wheel `A` | Layer 0: Mouse Scroll / Layer 1: Volume |
| **`029`** | `P0.29` | EC11 Scroll Wheel `B` | Layer 0: Mouse Scroll / Layer 1: Volume |
| **`009`** | `P0.09` | Separate Space Button | Layer 0: `Space` / Layer 1: `&studio_unlock` |

---

## Flashing & ZMK Studio Live Remapping
1. Download the latest `firmware.zip` artifact from the **Actions** tab and extract the `.uf2` file.
2. Connect the SuperMini nRF52840 via USB-C, double-tap **`RST` to `GND`** within 0.5 seconds to open the `NICENANO` bootloader drive, and drag-and-drop the `.uf2` file onto it.
3. To remap keys live, keep the keypad connected via USB-C, open **[ZMK Studio](https://zmk.studio)** in Chrome or Edge, and hold **`BTN5` + `Space`** (`&studio_unlock`) to unlock editing.
