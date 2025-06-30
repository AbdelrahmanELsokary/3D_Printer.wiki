# ⚙️ Hardware Setup – Arduino Mega + RAMPS 1.6

This page explains how to connect and set up the core components of your 3D printer using **Arduino Mega 2560** and **RAMPS 1.6**.

---

## 🔌 1. Required Hardware

- Arduino Mega 2560 (Clone or Original)
- RAMPS 1.6 Shield
- A4988 or TMC2208 Stepper Drivers
- NEMA17 Stepper Motors
- Endstops (Mechanical or Optical)
- Heated Bed & Hotend
- 12V or 24V Power Supply
- LCD Screen (Optional)

---

## 🧩 2. RAMPS to Arduino Mega Connection

- Place the **RAMPS 1.6** shield directly on top of the **Arduino Mega**.
- Be sure the pins align properly (don’t force it).

✅ No jumper wires are needed between them — it’s plug-and-play.

---

## 🪛 3. Stepper Driver Installation

- Insert drivers (e.g., A4988) into the X/Y/Z/E slots.
- Make sure to match **EN**, **DIR**, and **STEP** pin direction.
- Add heatsinks to each driver.
- **Set Vref** using a multimeter based on your motor requirements.

---

## 🎯 4. Endstop Wiring

- Connect endstops to the `X-, Y-, Z-` pins on the RAMPS board.
- Use **Signal + Ground** only.
- Do **not** use VCC unless using optical sensors.

---

## 🔥 5. Hotend & Heated Bed

- Connect the hotend heater to **D10**
- Heated bed to **D8**
- Part cooling fan to **D9**
- Thermistors to **T0 (hotend)** and **T1 (bed)**

---

## 🔋 6. Power Supply Connection

- Connect 12V or 24V power to the **green terminal block**.
- Double-check polarity:
  - `+` goes to `+`
  - `-` goes to `-`
- Use thick gauge wires (minimum 14 AWG recommended)

---

## 🧪 7. First Power-Up Checklist

- Power off the board before connecting anything.
- Double-check stepper driver orientation.
- Plug in power, USB, and open `Pronterface` or `Serial Monitor`.
- You should see a Marlin boot message.

---

✅ Now you're ready to flash firmware and test movement.

---
