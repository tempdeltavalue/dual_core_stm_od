# Dual-core STM32 Object Detection + Drone Ground Control

Edge AI on a microcontroller and autonomous target tracking in simulation.

`STM32` · `OV7670` · `UE 4.26` · `AirSim` · `MAVLink` · `YOLO` · `OpenCV`

<p align="center">
  <img width="800" alt="Drone Ground Control demo" src="https://github.com/user-attachments/assets/5d4de7c7-cb06-43e9-af7f-cbad6bd5da20" />
</p>

## Drone Ground Control

A drone simulated in UE 4.26 + AirSim and controlled over MAVLink.

- YOLO detection and OpenCV CSRT tracking
- Hunting mode that follows the locked target
- Depth and thermal-style camera views
- Live telemetry: XYZ vibration, FFT waterfall, motor PWM

<p align="center">
  <img width="100%" alt="Ground control station" src="https://github.com/user-attachments/assets/32b61cb8-494f-4bee-a22a-248b4d985e78" />
</p>

**Run:** start the AirSim environment in UE 4.26, then run `python main.py` (Python 3.11, pygame, OpenCV).

## On-board detection: STM32 + OV7670

Person detection running on a dual-core STM32.

- OV7670 camera over DCMI, 160×120 RGB565
- About 151 ms per inference on the MCU
- PC viewer over a COM port: live boxes, confidence threshold, DCMI pin diagnostics, video recording to an SD card

<p align="center">
  <img width="58%" alt="STM32 OV7670 viewer with person detection" src="https://github.com/user-attachments/assets/11fc886d-49ee-4d31-aa1c-6f37982fb34d" />
  <img width="34%" alt="OV7670 camera wired to the STM32 board" src="https://github.com/user-attachments/assets/0eb97094-d18b-465c-8bf6-87f93a8bc121" />
</p>
