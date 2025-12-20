# Software Defined Radio (SDR)

## What is SDR?

Software Defined Radio uses software to perform signal processing traditionally done by hardware. This allows incredible flexibility - one device can receive (and sometimes transmit) across huge frequency ranges and multiple modes.

## Popular SDR Hardware

### Entry Level

#### RTL-SDR (~$25-40)
- **Website**: [rtl-sdr.com](https://www.rtl-sdr.com/)
- **Frequency**: 24 MHz - 1.7 GHz (with direct sampling mod: 0.5-28 MHz)
- **Mode**: Receive only
- **Bandwidth**: Up to 3.2 MHz
- **Best for**: Learning, monitoring, NOAA satellites, ADS-B
- **Popular model**: RTL-SDR Blog V3

**What you can do:**
- Monitor AM/FM radio, weather satellites
- Decode NOAA weather images
- Track aircraft (ADS-B)
- Monitor marine traffic (AIS)
- Listen to ham bands
- Trunked radio systems
- Decode pagers

### Mid Range

#### HackRF One (~$300)
- **Website**: [greatscottgadgets.com/hackrf](https://greatscottgadgets.com/hackrf/)
- **Frequency**: 1 MHz - 6 GHz
- **Mode**: TX/RX (half-duplex)
- **Bandwidth**: 20 MHz
- **Resolution**: 8-bit
- **Best for**: Research, experimentation, learning RF

**What you can do:**
- Transmit and receive (with ham license!)
- Spectrum analysis
- Signal recording and playback
- GNU Radio experimentation
- Reverse engineering protocols

#### LimeSDR Mini (~$159)
- **Website**: [limemicro.com](https://limemicro.com/)
- **Frequency**: 10 MHz - 3.5 GHz
- **Mode**: TX/RX (full-duplex capable)
- **Bandwidth**: 30.72 MHz
- **Resolution**: 12-bit
- **Best for**: Cellular research, WiFi, better performance than HackRF

#### Airspy (~$169-200)
- **Website**: [airspy.com](https://airspy.com/)
- **Frequency**: Models vary (24 MHz - 1.8 GHz typical)
- **Mode**: Receive only
- **Best for**: Excellent dynamic range, broadcast monitoring
- **Popular models**: Airspy R2, Airspy Mini, Airspy HF+

### Advanced

#### USRP (Ettus Research) ($700+)
- **Website**: [ettus.com](https://www.ettus.com/)
- **Professional-grade** SDR platform
- Research and development
- Cellular base stations
- Scientific applications

#### PlutoSDR (~$150)
- **Website**: [analog.com/pluto](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/adalm-pluto.html)
- **Frequency**: 325 MHz - 3.8 GHz (hackable to 70 MHz - 6 GHz)
- **Mode**: TX/RX (full-duplex)
- **Bandwidth**: 20 MHz (56 MHz with firmware hack)
- **Best for**: Learning GNU Radio, FPGAs

#### SDRplay RSP Series (~$100-300)
- **Website**: [sdrplay.com](https://www.sdrplay.com/)
- **Frequency**: 1 kHz - 2 GHz
- **Mode**: Receive only
- **Resolution**: 14-bit
- **Excellent performance/price ratio**
- **Models**: RSPdx, RSPduo, RSP1A

## SDR Software

### Cross-Platform

#### GNU Radio
- **Website**: [gnuradio.org](https://www.gnuradio.org/)
- **Platform**: Linux, macOS, Windows
- **Type**: Framework for building SDR applications
- **Features**: Visual flowgraph programming, Python-based

**What it does:**
- Create custom receivers/transmitters
- Signal processing pipelines
- Educational tool for DSP
- Research platform

#### GQRX
- **Website**: [gqrx.dk](https://gqrx.dk/)
- **Platform**: Linux, macOS
- **Type**: SDR receiver application
- **Features**: Pan-adapter, waterfall, recording, bookmarks

#### CubicSDR
- **Website**: [cubicsdr.com](https://cubicsdr.com/)
- **Platform**: Windows, macOS, Linux
- **Type**: Multi-channel SDR receiver
- **Features**: Modern UI, demodulator stacking

### Windows

#### SDR# (SDRSharp)
- **Website**: [airspy.com/download](https://airspy.com/download/)
- **Most popular Windows SDR software**
- **Plugin ecosystem** for extended features
- **Features**: Clean interface, recording, scanner

**Popular Plugins:**
- DSD+ (Digital speech decoder)
- Frequency Manager
- Noise Blanker
- Recording Scheduler

#### HDSDR
- **Website**: [hdsdr.de](http://www.hdsdr.de/)
- **Feature-rich** SDR receiver
- **Low resource usage**
- **ExtIO support** for many SDRs

#### SDR-Console (SDR-Radio.com)
- **Website**: [sdr-radio.com](https://www.sdr-radio.com/)
- **Professional-grade** interface
- Supports many SDR devices
- Advanced features

### Linux Specific

#### GNU Radio Companion (GRC)
- Visual programming for GNU Radio
- Drag-and-drop flowgraphs
- Real-time signal processing

#### GQRX
- Native Linux SDR receiver
- Built on GNU Radio
- Simple and effective

### Specialized Software

#### SatDump
- **Website**: [github.com/SatDump](https://github.com/SatDump/SatDump)
- **Purpose**: Weather satellite decoder
- **Satellites**: NOAA, Meteor-M, GOES, FengYun, etc.
- **Features**: Real-time decoding, live images

#### dump1090
- **Purpose**: ADS-B aircraft tracking
- **Features**: Web-based map interface
- **Popular fork**: dump1090-fa (FlightAware)

#### OpenWebRX
- **Website**: [openwebrx.de](https://www.openwebrx.de/)
- **Purpose**: Web-based SDR receiver
- **Features**: Share your SDR online
- **Multi-user** support

#### DSD+
- **Purpose**: Digital speech decoder
- **Modes**: P25, DMR, NXDN, D-STAR
- **Platform**: Windows

## SDR Projects and Applications

### Weather Satellites

**NOAA APT Images**
- Equipment: RTL-SDR + V-dipole antenna
- Software: WXtoImg, SatDump, NOAA-APT
- Receive visible/IR Earth images
- 137 MHz band

**Meteor-M2 LRPT**
- Higher resolution than NOAA
- 137 MHz
- Requires tracking antenna
- Color images

**GOES/GK-2A Satellites**
- Geostationary weather satellites
- 1.7 GHz L-band downlink
- Dish antenna required (~80cm)
- High-resolution full-disk images

### Aircraft Tracking (ADS-B)

**Equipment Needed:**
- RTL-SDR
- 1090 MHz antenna
- dump1090 software

**What you get:**
- Real-time aircraft positions
- Flight numbers, altitude, speed
- Web-based map interface
- Feed data to FlightAware/FlightRadar24

### Marine Traffic (AIS)

**Equipment:**
- RTL-SDR
- VHF antenna
- AIS decoder software

**Information:**
- Ship positions, names, destinations
- Vessel type and size
- Speed and heading

### Trunked Radio Systems

**P25, DMR, NXDN Systems:**
- Police, fire, EMS communications
- Requires digital decoder (DSD+, OP25)
- Trunking software to follow conversations
- **Legal to monitor in most areas** (check local laws)

### Amateur Radio

**Receive Ham Bands:**
- HF (with upconverter or HF-capable SDR)
- VHF/UHF
- Decode digital modes (FT8, WSPR, PSK31)
- Monitor repeaters

**Transmit (with license):**
- HackRF, PlutoSDR, LimeSDR
- GNU Radio for custom modes
- FT8, PSK31, etc.

### Radio Astronomy

**Hydrogen Line (21cm)**
- 1420 MHz
- Detect hydrogen in space
- Map galactic rotation
- RTL-SDR is sufficient

**Meteor Detection**
- Monitor forward scatter off meteor trails
- 24/7 automated monitoring
- Count rates, analyze patterns

### Spectrum Analysis

**RF Environment Analysis:**
- Find interference sources
- Measure signal strength
- Antenna testing
- Cable/connector testing

## Getting Started with SDR

### Your First SDR Setup (RTL-SDR)

**Hardware (~$35):**
1. RTL-SDR Blog V3 dongle
2. Basic antenna (included or cheap V-dipole)
3. USB extension cable (optional but recommended)

**Software (Free):**
- **Windows**: SDR#
- **Linux**: GQRX
- **macOS**: CubicSDR or GQRX

**First Steps:**
1. Install SDR software
2. Install RTL-SDR drivers (Zadig on Windows)
3. Plug in SDR
4. Launch software
5. Set frequency (try FM broadcast: 88-108 MHz)
6. Adjust gain and tuning
7. Listen!

### Beginner Projects

**Week 1: Local Signals**
- FM radio (88-108 MHz)
- Aircraft (118-137 MHz - aviation band)
- Weather radio (162.4-162.55 MHz)
- Ham 2m band (144-148 MHz)

**Week 2: Decode Something**
- NOAA satellite pass
- ADS-B aircraft tracking
- APRS packets from hams

**Week 3: Digital Modes**
- POCSAG pagers
- ACARS (aircraft messages)
- AIS (ships)

**Week 4: Advanced**
- Trunked radio systems
- Build a better antenna
- GNU Radio flowgraph

## Learning Resources

### Websites & Blogs
- **RTL-SDR.com Blog** - [rtl-sdr.com/blog](https://www.rtl-sdr.com/blog/)
  - Tutorials, news, projects
  - Huge archive of SDR content

- **Signal Identification Guide** - [sigidwiki.com](https://www.sigidwiki.com/)
  - Identify unknown signals
  - Audio samples and waterfall images

- **GNU Radio Tutorials** - [wiki.gnuradio.org](https://wiki.gnuradio.org/index.php/Tutorials)
  - Official documentation
  - Step-by-step guides

### YouTube Channels
- **Great Scott Gadgets** - HackRF tutorials
- **RTL-SDR.com** - Project walkthroughs
- **Ham Radio Crash Course** - SDR for hams
- **Tech Minds** - SDR projects and reviews

### Books
- **Software Defined Radio for the Masses** - Free PDF
- **Field Expedient SDR** series
- **The Hobbyist's Guide to the RTL-SDR**

### Communities
- **r/RTLSDR** - [reddit.com/r/RTLSDR](https://www.reddit.com/r/RTLSDR/)
- **r/amateursatellites**
- **RTL-SDR Discord**

## Antenna Recommendations

### For RTL-SDR

**Broadband Receive (25-1700 MHz):**
- Discone antenna
- Wideband monopole
- Log periodic

**VHF (30-300 MHz):**
- V-dipole (simple, cheap)
- Ground plane antenna
- Slim Jim

**Weather Satellites (137 MHz):**
- V-dipole (QFH for better results)
- Turnstile antenna
- Quadrifilar Helicoidal (QFH) - best

**Aircraft (1090 MHz):**
- Commercial ADS-B antenna
- DIY cantenna
- Collinear array

**HF (with upconverter):**
- Random wire
- Magnetic loop
- Active whip antenna

## Advanced Topics

### Upconverters (for HF)
- Convert HF (0-30 MHz) to VHF for RTL-SDR
- Popular: Ham It Up, Nooelec NESDR Smart, Spyverter
- Enables HF ham bands, shortwave listening

### Bias Tee
- Provides power over coax
- Useful for active antennas or LNAs
- Some SDRs have built-in bias tee

### LNA (Low Noise Amplifier)
- Boosts weak signals
- Place close to antenna
- Essential for weak signals (satellites, HF)

### Filters
- Band-pass filters (select desired frequencies)
- Notch filters (remove strong interfering signals)
- Reduces overload and intermodulation

## SDR Comparison Chart

| Device | Price | RX Range | TX | Bandwidth | Bits | Best For |
|--------|-------|----------|----|-----------| -----|----------|
| RTL-SDR | $30 | 24M-1.7G | ❌ | 3.2 MHz | 8 | Learning, monitoring |
| HackRF | $300 | 1M-6G | ✅ | 20 MHz | 8 | TX/RX, research |
| LimeSDR Mini | $159 | 10M-3.5G | ✅ | 30.72 MHz | 12 | Better specs, duplex |
| PlutoSDR | $150 | 325M-3.8G* | ✅ | 20 MHz* | 12 | GNU Radio learning |
| Airspy R2 | $199 | 24M-1.8G | ❌ | 10 MHz | 12 | Best RX performance |
| SDRplay RSPdx | $230 | 1k-2G | ❌ | 10 MHz | 14 | HF to VHF/UHF RX |

*PlutoSDR can be hacked for 70M-6G and 56 MHz bandwidth

[Back to Main README](../README.md)
