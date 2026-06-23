# STM32AI NanoEdge AI Vibration Monitoring Demo

An on-device machine learning demonstration utilizing **NanoEdge AI Studio** on the **STM32L562E-DK Discovery Kit**. This project monitors vibrations using the onboard **LSM6DSO** 6-axis inertial measurement unit (IMU) accelerometer, learns nominal behavior directly on the microcontroller, and performs real-time anomaly detection.

![STM32L562E-DK Kit](./img/STM32L562E-DK.png)

---

## 📁 Project Structure

* **`Core/Src/main.c`**: The main application program logic. It configures peripherals, implements the continuous measurement/detection loop, displays results on the LCD, and handles button interrupts.
* **`Core/Src/lsm6dso.c`**: The sensor driver for the LSM6DSO accelerometer.
* **`Core/Inc/NanoEdgeAI.h`**: The API definitions for the NanoEdge AI library.
* **`Core/lib/libneai.a`**: Precompiled static library containing the NanoEdge AI anomaly detection model.
* **`Drivers/`**: Standard CMSIS and STM32L5xx HAL driver packages.
* **`STM32L562E-DK_VIBRATIONS.ioc`**: STM32CubeMX configuration file for peripheral pinout mapping and initialization.
* **`STM32L562QEIXQ_FLASH.ld` & `STM32L562QEIXQ_RAM.ld`**: Flash and RAM linker scripts for compilation.

---

## 🛠️ Hardware Requirements

* **STM32L562E-DK Discovery Kit**: Featuring the ultra-low-power STM32L562QE microcontroller, an onboard TFT color LCD, and the LSM6DSO IMU.
* **Micro-USB Cable**: For power, programming, and UART debug logging.

---

## 💻 Software & Toolchain Requirements

To build and run this project, you will need:
1. **STM32CubeIDE**: The official integrated development environment (IDE) for STM32 microcontrollers.
2. **ST-LINK Drivers**: Typically bundled with STM32CubeIDE, for flashing and debugging.
3. **Serial Terminal (optional)**: e.g., PuTTY, Tera Term, or the built-in Eclipse Serial Console to view UART telemetry (Baud rate: `115200`).

---

## 🧠 Software Logic & Operation

The firmware coordinates on-device machine learning in real-time through two phases:

### 1. Learning Phase
* Starts automatically when the system boots up.
* Captures acceleration data buffer-by-buffer (default `50` iterations, configurable via `LEARNING_ITERATIONS`).
* Calls `neai_anomalydetection_learn(acc_buffer_mg)` to train the model dynamically using live, nominal mechanical vibrations.
* Shows a yellow progress bar on the LCD screen.

![Learning](./img/STM32L562E-DK_Learning_09.06.2022.jpg)

### 2. Detection Phase
* Once learning completes, the system transitions into anomaly detection.
* The sensor continuously reads acceleration values and passes them to `neai_anomalydetection_detect(acc_buffer_mg, &similarity)`.
* **Nominal State (Green Screen)**: If similarity is **$\ge 95\%$** (set by `NEAI_THRESHOLD`), the system considers the machine state as nominal.
* **Anomaly State (Red Screen)**: If similarity drops **$< 95\%$**, the screen turns red, indicating a potential malfunction, loose coupling, or abnormal vibration pattern.

![Detection nominal](./img/STM32L562E-DK_Detection_09.06.2022.jpg)

---

## 🎮 Interactive Features

### 🔵 LCD Display Modes (Blue User Button)
Press the **Blue User Button** (GPIO Pin `PC13`) to toggle between two informational screens:

1. **Detection & Graph Screen (`DETECTION_CPU` mode)**:
   * Displays the current status (`NOMINAL` or `ANOMALY`).
   * Displays the numeric similarity percentage (e.g. `Similarity = 98%`).
   * Draws a live scrolling similarity timeline graph.
2. **NanoEdge AI Statistics Screen (`NEAI_STATS` mode)**:
   * Displays benchmarking statistics for the current model.
   * **RAM**: `2.8 kB` code usage + `3.1 kB` data buffer.
   * **Flash**: `3.6 kB`.
   * **CPU Clock Cycles**: Displays cycle benchmarks for both Learning (`619865` cycles, ~`1.13%` CPU load) and Detection (`616990` cycles, ~`0.56%` CPU load).

---

## ⚡ Setup & Launching the Project

1. Open **STM32CubeIDE**.
2. Go to `File` -> `Import...` -> `General` -> `Existing Projects into Workspace`.
3. Select this folder as the root directory and click **Finish**.
4. Right-click the project and select **Build Project**.
5. Connect your STM32L562E-DK Discovery Kit to your PC using a Micro-USB cable.
6. Click **Run** or **Debug** to flash the firmware onto the board.
7. Open a serial terminal configured to `115200` baud rate, `8-N-1` to view raw output telemetry.
