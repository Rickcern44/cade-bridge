# CadeBridge

An open-source learning repository for building a Rust-based microcontroller USB translation engine for multicade cabinets.

CadeBridge turns physical arcade controls—buttons, joysticks, trackballs, and spinners—into standard USB HID devices (keyboard, mouse, gamepad, or composite HID) for a multicade PC. Conceptually, it aims for the kind of unified, low-latency input translation popularized by boards like the **Ultimarc I-PAC 2**, implemented transparently in embedded Rust.

> **Status:** Early repository setup (`README.md` and `AGENTS.md`). Firmware crates and ported examples have not been added yet.

---

## Project Goals

- **Learn by building:** Understand embedded Rust, USB HID descriptors, input debouncing, and hardware quadrature decoding from the ground up.
- **Port and combine open-source examples:** Rather than starting everything from scratch in a vacuum, study existing open-source RP2040 / embedded Rust examples, port them cleanly, and combine multiple capabilities into a single unified translation engine.
- **Modular architecture:** Keep input acquisition (switches, encoders), translation/mapping logic (including shift/hotkey layers), and USB HID reporting decoupled so each piece is easy to understand, test, and reuse.

## Target Hardware & Stack

- **Initial Deployment Target:** Raspberry Pi Pico H (Pico 1 H — RP2040, dual-core ARM Cortex-M0+, pre-soldered headers + 3-pin SWD debug connector)
- **Rust Compilation Target:** `thumbv6m-none-eabi` (`no_std` embedded Rust)
- **Language:** Rust
- **Host Target:** Any PC running a multicade setup (MAME, RetroArch, LaunchBox, Batocera, etc.) via standard driverless USB HID

### Hardware Safety Note (3.3V Logic)

The RP2040 on the Raspberry Pi Pico 1 H uses **3.3V GPIO logic and is not 5V tolerant**:
- Standard microswitch arcade buttons and microswitch joysticks are passive switches and can safely connect between GPIO pins and `GND` (using internal pull-ups, active-low).
- Many arcade **trackballs and optical spinners** run on **5V** and output 5V quadrature signals—always verify voltage levels and use level shifters or voltage dividers before wiring them to Pico GPIO pins.

---

## Learning Roadmap

1. **Board Bring-Up:** Minimal `no_std` blink / debug logging on the Raspberry Pi Pico 1 H.
2. **USB HID Basics:** Enumerate as a USB HID keyboard and send test keystrokes to a host PC.
3. **Arcade Switches & Joysticks:** Scan and debounce active-low GPIO inputs for buttons and microswitch joysticks.
4. **I-PAC-Style Mapping & Shift Layer:** Configurable key/gamepad bindings plus a dedicated shift/hotkey button for secondary functions (e.g., Coin, Pause, Exit).
5. **Trackball & Spinner Support:** Quadrature encoder decoding (e.g., via RP2040 PIO or interrupts) mapped to USB HID mouse movement.
6. **Composite USB Translation Engine:** Combine keyboard, gamepad, and mouse HID interfaces into a single unified firmware.

---

## Local Tooling Prerequisites

When you are ready to build and flash Rust firmware for the Raspberry Pi Pico 1 H:

```sh
# Install the Cortex-M0+ target for RP2040
rustup target add thumbv6m-none-eabi
```

For flashing and debugging on a Pico 1 H:
- **SWD Debug Probe (recommended for Pico H):** [`probe-rs`](https://probe.rs/) using the Pico H's 3-pin debug connector.
- **USB UF2 Bootloader:** `picotool` or `elf2uf2-rs` while holding `BOOTSEL`.

---

## Working With AI Agents

This repository includes an [`AGENTS.md`](./AGENTS.md) file designed to work universally across AI coding agents. Please keep it up to date as the crate structure, HAL choices, and pinouts evolve.
