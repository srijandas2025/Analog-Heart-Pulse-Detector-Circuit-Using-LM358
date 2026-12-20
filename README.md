https://github.com/user-attachments/assets/7ad14d6e-d03e-4ddf-a42d-a009bd14c678
# Analog Heart Pulse Detector Using LM358

An experimental analog heart pulse detection circuit designed and built using an LM358 operational amplifier, an IR transmitter LED, and a photodiode.

The objective of this project is to detect pulse-related changes in blood volume using an optical sensing technique and process the resulting signal entirely through analog circuitry, without using any microcontroller.


## Overview

The circuit works on the principle of **Photoplethysmography (PPG)**. When a finger is placed near the IR transmitter and photodiode, infrared light interacts with the blood vessels beneath the skin. As the heart pumps blood, the blood volume in the finger changes slightly, causing variations in the amount of reflected infrared light.

A photodiode converts these variations into a small electrical signal. Since the signal is relatively weak, an LM358 operational amplifier is used to process and amplify it. The resulting output drives an LED, providing a visual indication of pulse activity.

## Circuit Working
![Circuit Diagram ](Analog_Heart_Pulse_Detector_circuit_diagram.jpeg)

The circuit can be understood in four main stages:

**1. IR Transmitter**

An infrared LED continuously emits IR light. A 220Ω current-limiting resistor protects the transmitter, while a 10kΩ resistor is used in the photodiode bias network.

**2. Photodiode Receiver**

The photodiode detects the infrared light reflected from the finger. Changes in blood volume during each heartbeat produce small variations in the received light intensity, which are converted into electrical variations.

**3. Analog Signal Processing**

The detected signal is coupled through a 4.7µF capacitor to the LM358 input stage. The resistor network provides the required biasing, while the 680kΩ feedback resistor and 100nF capacitor form part of the amplifier's feedback network.

**4. Visual Output**

The processed signal is available at the LM358 output (Pin 7). A red LED connected through a 220Ω resistor provides a visual indication of detected pulse activity.

## Components Used

| Component | Value / Specification | Quantity |
|---|---|---:|
| Operational Amplifier | LM358 | 1 |
| IR LED | Infrared Transmitter | 1 |
| Photodiode | IR Receiver | 1 |
| Resistor | 220Ω | 2 |
| Resistor | 10kΩ | 1 |
| Resistor | 6.8kΩ | 1 |
| Resistor | 47kΩ | 1 |
| Resistor | 680kΩ | 1 |
| Capacitor | 100nF Ceramic | 1 |
| Capacitor | 4.7µF Electrolytic | 1 |
| LED | Red | 1 |
| Power Supply | 9V Battery | 1 |

## Technical Details

- **Main IC:** LM358 Operational Amplifier
- **Supply Voltage:** 9V DC
- **Sensing Method:** Reflective IR sensing
- **Signal Processing:** Analog
- **Output:** LED indication
- **Controller:** No microcontroller required

## What I Learned

Building this circuit helped me understand the practical use of operational amplifiers in low-level signal processing. It also provided hands-on experience with photodiode sensing, analog biasing, capacitive coupling, feedback networks, and optical pulse detection.

The most interesting part was integrating an optical sensor with an analog amplifier to detect a biological signal using only discrete components and a basic IC.

## Future Improvements

- Add a dedicated output stage for a cleaner pulse waveform.
- Measure the pulse frequency and calculate BPM.
- Introduce noise filtering for more stable readings.
- Add an oscilloscope-friendly signal output.
- Develop a digital display interface in a future version.

## Disclaimer

This is an experimental electronics project intended for learning and demonstration. It is not a medical-grade heart-rate monitoring device and should not be used for medical diagnosis.

---

**Designed and Built by Srijan Das**

Electronics & Communication Engineering Student







