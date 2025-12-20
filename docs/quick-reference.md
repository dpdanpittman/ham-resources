# Quick Reference Guide

## Phonetic Alphabet
```
A - Alpha      N - November
B - Bravo      O - Oscar
C - Charlie    P - Papa
D - Delta      Q - Quebec
E - Echo       R - Romeo
F - Foxtrot    S - Sierra
G - Golf       T - Tango
H - Hotel      U - Uniform
I - India      V - Victor
J - Juliet     W - Whiskey
K - Kilo       X - X-ray
L - Lima       Y - Yankee
M - Mike       Z - Zulu
```

## Q-Codes
```
QRL - Frequency in use
QRM - Interference from other stations
QRN - Static/atmospheric noise
QRO - Increase power
QRP - Decrease power / Low power operation
QRS - Send slower
QRT - Stop transmitting
QRZ - Who is calling me?
QSB - Fading signal
QSL - Confirmation/acknowledgement
QSO - Contact/conversation
QSY - Change frequency
QTH - Location
```

## RST System
**Readability (1-5):**
- 1 - Unreadable
- 3 - Readable with difficulty
- 5 - Perfectly readable

**Signal Strength (1-9):**
- 1 - Barely perceptible
- 5 - Moderate strength
- 9 - Extremely strong

**Tone (CW only, 1-9):**
- 1 - Very rough
- 5 - Moderate quality
- 9 - Perfect tone

Example: "599" = Perfect signal (CW), "59" = Perfect signal (voice)

## Band Plan Quick Reference (US)

### HF Bands
| Band | Frequency | Wavelength | Tech | General | Extra |
|------|-----------|------------|------|---------|-------|
| 160m | 1.8-2.0 MHz | 160m | Limited | Yes | Yes |
| 80m | 3.5-4.0 MHz | 80m | Limited | Yes | Yes |
| 60m | 5.3 MHz | 60m | Limited | Limited | Limited |
| 40m | 7.0-7.3 MHz | 40m | Limited | Yes | Yes |
| 30m | 10.1-10.15 MHz | 30m | No | CW/Data | CW/Data |
| 20m | 14.0-14.35 MHz | 20m | Limited | Yes | Yes |
| 17m | 18.068-18.168 MHz | 17m | No | Yes | Yes |
| 15m | 21.0-21.45 MHz | 15m | Limited | Yes | Yes |
| 12m | 24.89-24.99 MHz | 12m | No | Yes | Yes |
| 10m | 28.0-29.7 MHz | 10m | Yes | Yes | Yes |

### VHF/UHF Bands
| Band | Frequency | Wavelength | All Classes |
|------|-----------|------------|-------------|
| 6m | 50-54 MHz | 6m | Yes |
| 2m | 144-148 MHz | 2m | Yes |
| 1.25m | 222-225 MHz | 1.25m | Yes |
| 70cm | 420-450 MHz | 70cm | Yes |
| 33cm | 902-928 MHz | 33cm | Yes |
| 23cm | 1240-1300 MHz | 23cm | Yes |

## Common Frequencies

### Calling Frequencies
- **HF SSB**: 14.200, 21.300, 28.400 MHz
- **HF CW**: 3.55, 7.055, 14.055, 21.055, 28.055 MHz
- **6m SSB**: 50.125 MHz
- **2m FM**: 146.52 MHz (National Simplex)
- **70cm FM**: 446.00 MHz

### Digital Modes
- **FT8**: 14.074, 7.074, 3.573 MHz
- **PSK31**: 14.070, 7.070 MHz
- **RTTY**: 14.080-14.099 MHz

### Emergency
- **2m**: 146.52 MHz (Simplex calling)
- **HF**: 14.300 MHz (Maritime Mobile Net)
- **60m**: 5.3715 MHz (Emergency)

## Power Levels

### US FCC Limits
- **Technician**: 200W PEP (most privileges), 1500W on 10m
- **General/Extra**: 1500W PEP
- **Exceptions**: Some bands limited to 200W

### QRP Power
- **QRP**: ≤ 5W output
- **QRPp**: ≤ 1W output (sometimes < 100mW)

## Grid Squares

Maidenhead Locator System for precise QTH:
- **Format**: AA##aa (e.g., FN31pr)
- **Field**: 2 letters (20° lon × 10° lat)
- **Square**: 2 numbers (2° × 1°)
- **Subsquare**: 2 letters (5' × 2.5')

**Find yours**: [gridmapper.ai](https://www.gridmapper.ai/)

## Antenna Formulas

### Dipole Length
```
Length (feet) = 468 / frequency (MHz)
Length (meters) = 142.65 / frequency (MHz)
```

### Quarter Wave Vertical
```
Length (feet) = 234 / frequency (MHz)
Length (meters) = 71.325 / frequency (MHz)
```

### Wavelength
```
Wavelength (meters) = 300 / frequency (MHz)
```

## SWR Guide
- **1:1** - Perfect (impossible in practice)
- **1.5:1 or less** - Excellent
- **2:1** - Acceptable for most uses
- **3:1** - Poor, needs tuning
- **>3:1** - Unacceptable, don't transmit

## Ohm's Law
```
V = I × R    (Voltage = Current × Resistance)
P = V × I    (Power = Voltage × Current)
P = I² × R   (Power = Current² × Resistance)
P = V² / R   (Power = Voltage² / Resistance)
```

Where:
- V = Volts
- I = Amperes
- R = Ohms
- P = Watts

## dB Reference
- **+3 dB** = Double the power
- **-3 dB** = Half the power
- **+10 dB** = 10x the power
- **+20 dB** = 100x the power
- **S-Unit** ≈ 6 dB on HF, 3-5 dB on VHF

## UTC Time Conversion
Amateur radio uses UTC (Coordinated Universal Time):
- **EST** = UTC - 5 hours
- **CST** = UTC - 6 hours
- **MST** = UTC - 7 hours
- **PST** = UTC - 8 hours
- Add 1 hour during Daylight Saving Time

## Emergency Communications

### Distress Calls
- **Mayday** - Life-threatening emergency
- **Pan-Pan** - Urgent but not life-threatening
- **Securite** - Safety message

### Procedure
1. Clear frequency: "Break, break, break"
2. Call: "Mayday, Mayday, Mayday"
3. Identify: "This is [callsign]"
4. State emergency
5. Give location
6. Request assistance

[Back to Main README](../README.md)
