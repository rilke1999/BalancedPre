# MUSES72320 - ±18V Operation 2-Channel Electronic Volume

## Overview

The MUSES72320 is a ±18V operation 2-channel electronic volume IC, optimized for high-end audio and professional audio applications with advanced circuitry and layout.

It performs low noise and low distortion characteristics with a resistance ladder circuit. All functions are controlled via a three-wired serial bus. Selectable 8-Chip address is available for using eight chips on the same serial bus line.

## Datasheet Downloads

- **[Mouser Datasheet (PDF)](https://www.mouser.com/datasheet/2/294/MUSES72320_E-218542.pdf)** - Ver. 1.1E (26 pages, 388KB)
- **[AllDatasheet (PDF)](https://www.alldatasheet.com/datasheet-pdf/pdf/808070/NJRC/MUSES72320.html)**
- **[NJR Official Product Page](https://www.njr.com/electronic_device/products/MUSES72320.html)**

## Key Features

- ±18V maximum operating voltage
- 2-channel electronic volume control
- Low noise and low distortion resistance ladder circuit
- 3-wire serial bus control interface
- 8-chip addressing for multi-chip systems
- Zero-cross detection for click-free volume changes
- Soft-step function to reduce zipper noise
- Volume gain: +31.5dB to -∞ in 0.5dB steps

## Absolute Maximum Ratings (Ta=25°C)

| Parameter | Symbol | Rating | Unit |
|-----------|--------|--------|------|
| Power Supply Voltage | V+ | +20 | V |
| Power Supply Voltage | V- | -20 | V |
| Maximum Input Voltage | VIN | V+ to V- | V |
| Power Dissipation | PD | 1000 | mW |
| Operating Temperature | TOPR | -40 to +85 | °C |
| Storage Temperature | TSTG | -40 to +125 | °C |

*Note: Power dissipation on EIA/JEDEC standard test board (76.2×114.3×1.6mm, 2-layer, FR-4)*

## Electrical Characteristics (Ta=25°C, V+/V- = ±15V)

### Power Supply

| Parameter | Symbol | Min | Typ | Max | Unit | Conditions |
|-----------|--------|-----|-----|-----|------|------------|
| Operating Voltage | V+/V- | ±8.5 | ±15.0 | ±18.0 | V | |
| Supply Current 1 | ICC | - | 2.0 | 10.0 | mA | No signal |
| Supply Current 2 | IEE | - | 2.0 | 10.0 | mA | No signal |

### Output Characteristics (with MUSES01 op-amp, RL=47kΩ)

| Parameter | Symbol | Typ | Unit | Conditions |
|-----------|--------|-----|------|------------|
| Maximum Output Voltage | VOM | 9.5 | Vrms | f=1kHz, THD=1%, Vol=-6dB, Gain=+6dB |
| Total Harmonic Distortion 1 | THD1 | 0.0005 | % | f=1kHz, VIN=1Vrms, BW=400Hz-30kHz |
| Total Harmonic Distortion 2 | THD2 | 0.001 | % | f=10kHz, VIN=1Vrms, BW=400Hz-30kHz |

## Control Interface

- **Protocol:** 3-wire serial bus (SPI-compatible)
- **Data Format:** 16-bit control data
- **Chip Addressing:** 8-chip selectable (ADR0, ADR1, ADR2 pins)

### Control Data Format

The MUSES72320 control data is constructed with 16 bits. Chip address is set by the ADR0, ADR1, and ADR2 (chip address setting terminal) status.

## Important Notes

1. This product starts up with MUTE setting in power "ON". Use it after removing MUTE of each setting.
2. The Soft-Step circuit can be turned ON/OFF via control register.
3. Zero-cross function changes gain setting when input signal is near 0V to reduce audible noise.

## Package

- **Package Type:** SSOP-32
- **Part Number:** MUSES72320V-TE2

## Application

Suitable for:
- High-end audio equipment
- Professional audio equipment
- Balanced preamplifiers
- Multi-channel volume control systems

## Recommended External Components

For optimal performance, use with MUSES series operational amplifiers:
- MUSES01 (Premium audio op-amp)
- MUSES02 (High-quality audio op-amp)
- MUSES8820 (Low-noise audio op-amp)
