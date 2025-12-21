# MUSES72323 - ±18V Operation High Quality Audio Volume

## Overview

The MUSES72323 is the audio volume flagship product developed based on the MUSES concept. It is a ±18V operation high quality audio volume IC that provides ultra-low output noise and ultra-low distortion characteristics with 0.25dB step volume control.

By employing external op-amps as output signal buffers, it offers designers flexibility in circuit design. When combined with MUSES series amplifiers, a higher quality sound system can be achieved.

## Datasheet Downloads

- **[Mouser Datasheet (PDF)](https://www.mouser.com/datasheet/2/294/MUSES72323_E-1859980.pdf)** - Ver. 3.1
- **[NJR Official Product Page](https://www.njr.com/electronic_device/products/MUSES72323.html)**
- **[Nisshinbo MUSES Series Page](https://www.nisshinbo-microdevices.co.jp/en/MUSES/series/MUSES72323.html)**

## Key Features

- ±18V maximum operating voltage
- **Ultra-low output noise:** -124dBV
- **Ultra-low distortion:** 0.00024% at 1.6Vrms
- Fine volume control: 0.25dB steps from -111.75dB
- Zero-cross plus soft-switch function (no zipper noise)
- 3-wire serial bus control interface
- 2-chip addressing for stereo/multi-channel systems
- Uses external op-amps for output buffering (design flexibility)

## Absolute Maximum Ratings (Ta=25°C)

| Parameter | Symbol | Rating | Unit |
|-----------|--------|--------|------|
| Power Supply Voltage | V+ | +20 | V |
| Power Supply Voltage | V- | -20 | V |
| Maximum Input Voltage | VIN | V+ to V- | V |
| Operating Temperature | TOPR | -40 to +85 | °C |
| Storage Temperature | TSTG | -40 to +125 | °C |

## Electrical Characteristics (Ta=25°C, V+/V- = ±15V)

### Key Performance Specifications

| Parameter | Symbol | Value | Unit | Conditions |
|-----------|--------|-------|------|------------|
| Operating Voltage | V+/V- | ±8.5 to ±18.0 | V | |
| Output Noise | - | -124 | dBV | |
| THD (Total Harmonic Distortion) | THD | 0.00024 | % | 1.6Vrms |
| Volume Step | - | 0.25 | dB | |
| Volume Range | - | -111.75 to 0 | dB | |

## Control Interface

- **Protocol:** 3-wire serial bus (SPI-compatible)
- **Data Format:** 16-bit control data
- **Chip Addressing:** 2-chip selectable (ADR0, ADR1 pins)

### Control Data Format

The MUSES72323 control data is constructed with 16 bits. Chip address is set by the ADR0 and ADR1 (chip address setting terminal) status.

## Special Functions

### Zero-Cross Detection
Changes the gain setting when the input signal is near 0V, reducing audible switching noise.

### Soft-Step Circuit
- Reduces zipper noise during gain adjustment
- Can be turned ON/OFF via control register
- Provides smooth volume transitions

### Soft-Switch Function
Eliminates any zipper or switching noise during volume adjustments.

## Important Notes

1. This product starts up with MUTE setting in power "ON". Use it after removing MUTE of each setting.
2. External op-amps are required as output signal buffers.
3. Because the MUSES72323 is a semiconductor volume, the variation between channels can be reduced compared to mechanical potentiometers.

## Package

- **Package Type:** SSOP (Surface Mount)
- **Part Number:** MUSES72323V-TE1

## Application

Suitable for:
- High-end audio equipment
- Professional audio equipment
- Balanced preamplifiers
- Reference-grade audio systems

## Recommended External Op-Amps

For optimal performance, use with MUSES series operational amplifiers:
- **MUSES03** (Flagship op-amp)
- **MUSES01** (Premium audio op-amp)
- **MUSES02** (High-quality audio op-amp)
- **MUSES8820** (Low-noise audio op-amp)

## Comparison: MUSES72323 vs MUSES72320

| Feature | MUSES72323 | MUSES72320 |
|---------|------------|------------|
| Volume Step | 0.25dB | 0.5dB |
| Output Noise | -124dBV | Lower than typical ICs |
| THD | 0.00024% | 0.0005% |
| Chip Addressing | 2-chip | 8-chip |
| External Op-Amp Required | Yes | Yes |
| Target | Flagship audio | High-end audio |

The MUSES72323 offers slightly better noise and distortion specifications, though both are excellent for high-end audio applications.
