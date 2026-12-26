<div align="center">

# Braille Learning Device for Visually Impaired Children

### A refreshable eight-cell display that teaches Vietnamese Braille

**Van Hoang Anh Phan** · Duy Kien Phan · Minh Thuan Vo · Phu Khang Tran<br><sub>Ho Chi Minh City University of Technology and Education (HCMUTE)</sub>

<p>
<img src="https://img.shields.io/badge/BLU%20Journal%20of%20Science-2024-00629B?style=flat-square" alt="BLU Journal of Science: 2024">
<img src="https://img.shields.io/badge/Arduino-firmware-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino: firmware">
<img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python: 3">
<img src="https://img.shields.io/badge/Socket.IO-web%20link-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO: web link">
</p>

</div>

---

<p align="center"><img src="assets/braille_device.jpg" width="86%" alt="The finished device: eight Braille cells with four colored keys at each end"></p>

## TL;DR

Refreshable Braille displays are too expensive for many classrooms. This device forms Braille characters with inexpensive servos, connects to a learning website, and follows the Vietnamese primary school textbook.

## System overview

```mermaid
flowchart LR
  W[Learning website] <-- Socket.IO --> P[Python bridge]
  P -- "USB serial" --> A[Arduino]
  A --> S[PCA9685<br/>16 servos]
  S --> B[8 Braille cells]
  K[8-key keypad] --> A
  A -- "key events" --> P
```

## Design

- **Two servos per cell.** Each servo sets one column of three dots, so every column needs eight positions and a cell needs only two actuators instead of six.
- **Vietnamese aware.** Vietnamese Braille writes the tone as a separate sign. The software separates tone and base letter, then orders the cells accordingly.
- **Hands-on navigation.** Eight keys (detect, lessons, back, enter, left, right, again, input) let a child use the website without a screen.
- **Plug and play.** The bridge finds the device's serial port automatically.

### Mechanism

<p align="center">
  <img src="assets/braille_mechanism.jpg" width="48%" alt="Servo linkages driving the Braille cells, with the cover removed">
  <img src="assets/braille_assembly.jpg" width="48%" alt="Braille cells and sliders during assembly">
</p>

Servo linkages move sliders under each cell, which raise and lower the pins. Each cell body is 25 × 25 mm with six 3.5 mm pin holes.

<p align="center"><img src="assets/braille_cell_drawing.png" width="62%" alt="Technical drawing of one Braille cell, dimensions in millimeters"></p>

## Quick start

1. Install the `Keypad` and `Adafruit PWM Servo Driver` Arduino libraries, then upload `Hardwear/FullBraille/FullBraille.ino`.
2. Run the command-line demo and type a word to show it on the device:

```bash
git clone https://github.com/hoanganhidi0822/BrailleDevice.git
cd BrailleDevice/Pyserial
pip install pyserial
python main.py
```

Servo positions differ between builds. Adjust `Servo_pos1` and `Servo_pos2` in the firmware so that the dots line up.

## Repository structure

| Path | Purpose |
|---|---|
| `Hardwear/FullBraille/` | Eight-cell firmware |
| `Hardwear/PCA_Servo/`, `ArduinoBraille/`, `braille_device/` | Earlier firmware and tests |
| `Pyserial/` | Braille encoder and serial link |
| `pyserial_to_arduino-main(testing)/` | Website bridge, installer and builds |

## Citation

```bibtex
@article{phan2024braille,
  title   = {Building set of device and website to support blind children in learning
             Braille words following Vietnamese textbook},
  author  = {Phan, Van Hoang Anh and Phan, Duy Kien and Vo, Minh Thuan and Tran, Phu Khang},
  journal = {BLU Journal of Science},
  volume  = {3},
  year    = {2024}
}
```

---

<div align="center"><sub>Maintained by <a href="https://github.com/hoanganhidi0822">Phan Van Hoang Anh</a> · Questions and bug reports are welcome in Issues.</sub></div>
