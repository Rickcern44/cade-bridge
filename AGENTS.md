# AGENTS.md

Universal guidance for AI coding agents working in **CadeBridge** (`cade-bridge`).

---

## 1. Project Overview

**CadeBridge** is an open-source learning repository for building a microcontroller-based **USB translation engine** for multicade cabinets in **Rust**.

- **Core Purpose:** Read physical arcade controls (arcade buttons, microswitch/analog joysticks, optical/quadrature trackballs, spinners) and translate them into standard USB HID reports (keyboard, mouse, gamepad, or composite HID) for a host PC running multicade software.
- **Reference Inspiration:** Conceptually inspired by dedicated arcade interfaces such as the **Ultimarc I-PAC 2** (low-latency switch-to-HID translation, debouncing, programmable mappings, shift/hotkey layers, and trackball/spinner support), implemented openly as a learning project.
- **Approach:** Port well-regarded open-source embedded Rust examples, document how they work, and combine multiple examples into unified firmware.

---

## 2. Target Platform & Current State

- **Initial Deployment Target:** Raspberry Pi Pico H (**Pico 1 H**, RP2040, dual-core ARM Cortex-M0+).
  - Do **not** target Raspberry Pi Pico 2 (RP2350) unless explicitly instructed.
- **Rust Target Triple:** `thumbv6m-none-eabi` (`no_std`).
- **Language:** Rust.
- **Current Repository State:** Bootstrap stage (`README.md` and `AGENTS.md` only; no `Cargo.toml` or source crates exist yet).
  - Never assume a crate layout, dependency version, or HAL framework already exists—inspect the repository first.

---

## 3. Porting & Combining Open-Source Examples

Because this repo explicitly ports and combines open-source examples:

1. **License & Provenance Hygiene:**
   - Only port from permissive open-source licenses compatible with the repo (e.g., MIT, Apache-2.0, BSD-2/3-Clause, Zlib) unless explicitly approved by the user.
   - Preserve required copyright/license notices and document provenance (upstream repository URL, commit/tag or crate version, and license) in a header comment or example `README.md`.
2. **Don't Mix Incompatible Embedded Frameworks:**
   - Keep HAL/runtime choices coherent within a crate (for example, do not mix blocking `rp2040-hal` / RTIC patterns directly with `embassy-rp` async tasks without cleanly porting them).
   - If the repository contains standalone ported examples alongside a combined firmware crate, clearly label which stack each example uses.
3. **Prefer Clean Separation of Concerns:**
   - Keep **platform-independent translation logic** (debouncing state machines, keymap/shift-layer lookup tables, quadrature step accumulation, HID report encoding) separate from **RP2040 hardware/HAL glue** (GPIO pins, PIO state machines, USB peripheral driver).
   - This separation makes examples easier to learn from, test on the host, and combine into a single engine later.

---

## 4. Hardware & Electrical Guardrails

- **3.3V Logic Only:** RP2040 GPIOs are **3.3V** and are **not 5V tolerant**. Whenever documenting or writing drivers for optical trackballs, spinners, or external encoder boards (which are frequently 5V), include explicit warnings/notes about level shifting or voltage division.
- **Active-Low Arcade Switches:** Microswitch buttons and joysticks typically wire between a GPIO pin and `GND` using RP2040 internal pull-ups (`Pull::Up`), meaning pressed = logic `0` (low). Document polarity clearly in code and pin tables.
- **No Silent Pin Assumptions:** Keep GPIO pin assignments centralized in a single board/pinout configuration module (or constants block) and document them clearly. Never silently reassign debug/USB pins or conflicting peripherals.
- **Preserve Recovery Paths:** Avoid firmware configurations that lock out USB `BOOTSEL` recovery or SWD debugging on the Pico H's 3-pin debug connector unless specifically requested.

---

## 5. Engineering & Verification Standards

- **Verify Before Claiming:**
  - Never cite file paths, crate names, Cargo features, pinouts, or command results from memory—verify them in the workspace.
  - Distinguish clearly between **host unit tests**, **cross-compilation checks** (`thumbv6m-none-eabi`), and **on-hardware verification** (USB enumeration, button latency, trackball direction/scaling on an actual Pico 1 H). Never imply hardware testing succeeded if no Pico was flashed and tested.
- **Testing Strategy:**
  - Write host-runnable unit tests (`#[cfg(test)]` / pure Rust crates without RP2040 dependencies) for translation logic: debouncing, shift/hotkey combos, button-to-HID mapping, and quadrature decoding math.
  - Verify embedded crates compile cleanly for `thumbv6m-none-eabi` (`cargo check` / `cargo build` / `cargo clippy`) whenever a Cargo project is present.
- **Code & Documentation Quality:**
  - Keep functions focused, small, and idiomatic to `no_std` Rust (avoid unnecessary heap allocation unless an allocator is intentionally configured and justified).
  - Prioritize clarity over cleverness: this is a **learning repository**, so non-obvious hardware details (PIO instructions, USB HID report descriptors, interrupt/DMA timing, pull-up polarity) deserve concise *why* comments.
  - Keep `README.md` and `AGENTS.md` updated whenever new crates, HAL dependencies, build commands, or hardware targets are introduced.

---

## 6. Git Workflow, Conventional Commits & PR Titles

All commits and Pull Request titles must follow **[Conventional Commits v1.0.0](https://www.conventionalcommits.org/)** so git history remains clean and **GitHub squash merges** produce valid Conventional Commit messages on `main`.

### Format

```text
<type>(<optional-scope>): <short imperative summary>
```

- **Allowed `<type>` values:**
  - `feat`: New feature or capability (e.g., new input driver, HID interface, or combined example)
  - `fix`: Bug fix (hardware timing, debounce edge case, HID descriptor fix)
  - `docs`: Documentation changes (`README.md`, `AGENTS.md`, wiring/pinout guides, provenance notes)
  - `refactor`: Code restructuring without behavior change (e.g., extracting pure translation logic from HAL code)
  - `test`: Adding or updating host unit tests or test fixtures
  - `build`: Build system, Cargo workspace, linker script, or target config changes
  - `ci`: CI workflow or linter configuration changes
  - `perf`: Latency, polling rate, or memory/flash size improvements
  - `chore`: Maintenance tasks (dependency bumps, `.gitignore`, formatting)
- **Suggested `<scope>` values:** `pico`, `hid`, `buttons`, `joystick`, `trackball`, `pio`, `keymap`, `examples`, `deps`, `docs`
- **Summary rules:**
  - Use lowercase `<type>` and `<scope>`.
  - Write the summary in the imperative mood (*"add"*, *"fix"*, *"port"*, not *"added"* or *"fixes"*).
  - Do not end the subject line with a period, and keep it concise (ideally `<= 72` characters).
  - Append `!` before `:` (e.g., `feat(keymap)!: ...`) for breaking changes, and include a `BREAKING CHANGE:` footer in the commit/PR body when appropriate.

### Squash-Merge Rule for PR Titles

When merging via **Squash and merge**, GitHub uses the **PR title** as the final commit subject on `main`.

- Every PR title **must** be a valid Conventional Commit header, even if individual branch commits are work-in-progress.
- Never use generic PR titles like `"Update firmware"`, `"Pico fixes"`, or `"WIP trackball"`.

### Examples (Commits & Squash-Merge PR Titles)

```text
docs: initialize README and universal AGENTS instructions
build(pico): scaffold RP2040 no_std Cargo project for thumbv6m-none-eabi
feat(examples): port USB HID keyboard smoke test for Pico 1 H
feat(buttons): add active-low GPIO scanner with per-pin debouncing
feat(keymap): add I-PAC style shift layer for coin and exit hotkeys
feat(trackball): decode 2-axis quadrature encoder signals using RP2040 PIO
feat(hid): combine keyboard and mouse into composite USB HID report
fix(hid): correct mouse wheel signed byte range in report descriptor
refactor(keymap): extract platform-independent mapping table for host tests
test(buttons): add unit tests for switch bounce rejection windows
docs(trackball): document 5V-to-3.3V level shifting requirements
feat(keymap)!: replace flat pin array with named arcade control map
```
