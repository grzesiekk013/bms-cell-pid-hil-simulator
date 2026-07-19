# bms-cell-pid-hil-simulator

A Hardware-in-the-Loop (HIL) testing platform simulating BMS cell dynamics. Features a deterministic 100Hz PID control loop running bare-metal C on STM32, a physical RC filter for analog feedback with manual disturbance injection, and a multithreaded Modern C++ PC dashboard for real-time HEX telemetry parsing.
  

> **Status: Under Construction**
> Architecture mapped. Development starting soon.

---  
  
## Key Features  
  
### 1. Bare-Metal STM32 Firmware (C)
* **Deterministic 100Hz Control Loop:** Hardware-driven timer interrupts ('TIMx') ensuring a strict 10 ms execution for the PID algorithm.
* **Low-Level Peripherals:** Configured via raw register manipulation (ADC, Timers, UART, GPIO) bypassing heavy abstraction layers.
* **Impedance-Aware ADC Sampling:** Optimized sampling cycles to ensure high-accuracy readings across high-impedance external RC networks.
* **Anti-Windup Protection:** Clamped integration factor to prevent saturation during severe transient events.  
  
---  
  
### 2. Hardware-in-the-Loop (HIL) Simulation
* **Analog Feedback Loop:** A physical RC network where the **Capacitor directly represents the Battery Cell**, and the **STM32 acts as the Intelligent Charging System**, regulating the cell's voltage via PWM current injection.
* **Manual Disturbance Injection:** A physical push-button acting as a **Sudden Heavy Load / Discharge Event**. Pressing it shorts the capacitor to GND, allowing real-time testing of the PID's responsiveness and disturbance rejection during sudden cell voltage drops.
  
---  
  
### 3. PC Diagnostics Dashboard (Modern C++)
* **Serial Port Communication:** Establishes a stable connection via a standard COM port to read the incoming UART data stream from the STM32.
* **HEX Telemetry Parser:** Decodes the raw hexadecimal data stream in real-time to extract and interpret runtime metrics.
* **Data Integrity & Synchronization:** Validates incoming packets using custom CRC checksums and utilizes strict Start/End bytes to guarantee proper frame alignment.
  
---  
  
## Hardware Setup

* **Microcontroller:** STM32 (F446RE) Nucleo Board (ARM Cortex-M).
* **RC Filter Network:** 
  * **Resistor (R):** Connects the STM32 PWM output pin to the analog node, limiting current and defining the loop's time constant.
  * **Capacitor (C):** Connected between the analog node and GND, serving as the simulated battery cell with scalable capacity/lag.
* **ADC Feedback:** Direct wire connection from the junction point of the Resistor and Capacitor back to the STM32 ADC Input Pin.
* **Disturbance Trigger:** Tactile push-button wired in parallel across the capacitor, acting as a sudden heavy load that shorts the cell node to GND when pressed.

  
--- 
  
## Schematic
![Drawning](/images/bms-cell-hitl-schematic.png)
