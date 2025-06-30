# ⚙️ Marlin Firmware Configuration

This page summarizes how to configure the Marlin firmware for your 3D printer setup using an **Arduino Mega 2560** and **RAMPS 1.6** board.

---

## 📁 Firmware Location

**## firmware/Marlin_V2/Marlin-2.1.2.4/**


> Open the folder using **VS Code** with the **PlatformIO** extension installed.

---

## 🧾 Key Files



Inside the `Marlin` folder, you’ll find the main configuration files:

- `Configuration.h`
- `Configuration_adv.h`

These two files control almost all printer behavior.

---

## 🔧 Important Settings in `Configuration.h`

### 🛠️ Basic Definitions

```cpp
#define BAUDRATE 115200
#define MOTHERBOARD BOARD_RAMPS_14_EFB
#define TEMP_SENSOR_0 1
#define TEMP_SENSOR_BED 1


### **⚙️ Steps Per Millimeter**

#define DEFAULT_AXIS_STEPS_PER_UNIT { 80, 80, 2560, 500 }

### **📏 Build Volume**


#define X_BED_SIZE 200
#define Y_BED_SIZE 200
#define Z_MAX_POS 200


📺 LCD Display (Optional)

If you’re using a 12864 LCD screen:

#define REPRAP_DISCOUNT_FULL_GRAPHIC_SMART_CONTROLLER

**### 🔼 Uploading the Firmware**

Steps to build and flash Marlin using PlatformIO:

Open the project folder in VS Code.

Make sure platformio.ini is set to:


[env:megaatmega2560]
board = megaatmega2560
