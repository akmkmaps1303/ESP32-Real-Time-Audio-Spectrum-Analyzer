# ESP32 Real-Time Audio Spectrum Analyzer

An embedded digital signal processing project using an
ESP32, INMP441 microphone, and SSD1306 OLED display.

The device captures audio through I²S communication,
performs a Fast Fourier Transform (FFT), and displays
a real-time 16-band frequency spectrum.

## Project Documentation

[View the complete project](Project_01_DSP/README.md)

## Technical Highlights

- Embedded C++ programming
- 16 kHz audio sampling
- 512-point FFT
- Real-time OLED visualization
- Frequency validation using test tones
- Noise-gating calibration
