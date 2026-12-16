# Waytronic WT3000T-M01 Arduino Development SDK

## 1. Overview

### 1.1 What is this SDK for

This SDK is designed for the **Waytronic WT3000T-M01 Text To Speech (TTS) Module**, providing instructions, driver libraries, and example code required for the complete workflow of "Wiring → Install Library → Send Text → Audio Output" in the Arduino IDE.

The SDK **includes a standalone WT3000T driver library** (`libraries/WT3000T/`), containing only the code required for the WT3000T module itself (with the dependent `WTSerial` communication core included in the same directory). It does not include drivers for other models and can be imported directly into the Arduino IDE.

The driver is based on the open-source **`WTSerial`** framework from Waytronic, encapsulating WT3000T TTS commands into a simple API. It eliminates the need to handle the underlying serial port frame protocol (`0x7E` start, 2-byte length, checksum verification, `0xEF` end). Sending text will synthesize speech.

### 1.2 Core Features and Characteristics

| Feature | Description |
| :--- | :--- |
| **Online Text To Speech** | Send UTF-8 text directly; the module synthesizes and broadcasts in real time. |
| **6 Speakers** | Aijia (Female), Aicheng (Male), Aida (Male), Aiqi (Female), Tanglaoya (Sound Effect), Aitong (Female Child) |
| **Adjustable Speech Rate** | `[s0]` ~ `[s10]`, the larger the number, the faster the speed. |
| **Adjustable Tone** | `[t0]` ~ `[t10]` |
| **Multiple Text Encodings** | UTF-8 (Recommended) / GBK / ASCII |
| **Supports Long Text** | Maximum length of approximately 2000 bytes (about 1000 Chinese characters) per transmission; the library automatically splits and sends packets internally. |
| **Saves RAM** | Supports `F()` macro to store text in Flash, suitable for low-memory MCUs such as AVR. |
| **Flexible Serial Port** | Hardware serial port `HardwareSerialAdapter`, software serial port `SoftwareSerialAdapter`, or custom `SerialInterface` |

👉 **[Click to view: TTS Voice Synthesis Series (WT3000T) Selection Guide](docs/README.md)** to  quickly determine the optimal solution.

**SDK Directory Structure**

```
wt3000t-m01-arduino-sdk/
├── README.md / README.en.md      # Chinese and English Instructions
├── libraries/WT3000T/            # Built-in standalone WT3000T driver library
│   ├── library.properties        # Arduino library metadata (name=WT3000T, version=1.0.0)
│   ├── keywords.txt              # IDE syntax highlighting
│   ├── src/                      # WT3000T driver + WTSerial communication core
│   └── examples/                 # Basic / Advanced examples
├── docs/
│   ├── README.md                 # TTS Voice Synthesis Series (WT3000T) Selection Guide
│   └── WT3000T_Protocol.md       # Serial port communication protocol (frame format, commands, packets)
├── image.png                     # Official technical support channel
├── wechat-wt.png.jpg             # Technical WeChat
└── .gitee/ISSUE_TEMPLATE.md      # Issue template
```

---

## 2. Quick Start

### 2.1 Hardware Preparation and Wiring

**Required Materials**

- WT3000T-M01 Voice Synthesis Module × 1
- MCU such as Arduino UNO / Nano / ESP32 × 1 (UNO is used as an example)
- Jumper wires, speaker (connect directly to the speaker if the module has a built-in power amplifier)

**Wiring (Software Serial Example, using D3 / D4)**

| WT3000T-M01 | Arduino UNO | Description |
| :--- | :--- | :--- |
| VCC | 5V | Power supply according to module specifications. |
| GND | GND | **Must be connected to common ground.** |
| RXD | **D4** (Arduino TX) | Module receives, connect to MCU transmit. |
| TXD | **D3** (Arduino RX) | Module transmits, connect to MCU receive. |

> ⚠️ **TX/RX must be cross-connected**: Module RXD connects to MCU TX, module TXD connects to MCU RX. The typical symptom of reversed connection is "no response at all" or "no sound after transmission".
> ⚠️ If the MCU operates at 3.3V (such as ESP32), please verify if the module serial port level is compatible, and perform level conversion if necessary.

To modify the pins, simply change the two macros in the example:

```cpp
#define SOFT_SERIAL_RX 3   // MCU RX ← Module TXD
#define SOFT_SERIAL_TX 4   // MCU TX → Module RXD
```

### 2.2 Environment Setup (Arduino IDE)

1. Install [Arduino IDE](https://www.arduino.cc/en/software) (version 1.8.x or 2.x). Install the corresponding board support package for your MCU in the `Board Manager`.
2. **Install Driver Library** (Choose one of three options):
   - **Method A (Recommended, use the library included in this SDK)**: Copy the entire `libraries/WT3000T` folder to the Arduino `libraries` directory (Windows: `Documents\Arduino\libraries\`); or compress the folder into a `.zip` file, and then use **Sketch → Include Library → Add .ZIP Library…** to import.
   - **Method B**: Download the complete library package from Gitee <https://gitee.com/shenzhenweichuangzhiyindianzi/wt-serial>, and import it using "Add .ZIP Library".
   - **Method C**: Search and install directly in the Arduino IDE Library Manager (if published). If not available, use Method A or B.
3. After installation, you can find `WT3000T` related examples in **File → Examples**, indicating successful installation.
4. Open the example under `libraries/WT3000T/examples/` in this SDK, select the board and port, and click upload.

> If the IDE prompts "Multiple libraries were found for WTSerial.h", it indicates that multiple libraries containing `WTSerial.h` are installed. Keep only one.

### 2.3 Basic Usage Example

Minimal runnable code (software serial, D3/D4):

```cpp
#include <Arduino.h>
#include <WTSerial.h>
#include <WT3000T.h>

#define SOFT_SERIAL_RX 3   // MCU RX ← Module TXD
#define SOFT_SERIAL_TX 4   // MCU TX → Module RXD

SoftwareSerialAdapter adapter(SOFT_SERIAL_RX, SOFT_SERIAL_TX);
WT3000T tts(adapter);

void setup() {
    Serial.begin(115200);        // For debugging, unrelated to the module

    tts.begin(115200);           // Module serial port baud rate, modify according to actual module configuration
    tts.WT3000T_TTS_SetCoder(WT3000T_TTS_UTF8);   // Text encoding, UTF-8 recommended
    tts.WT3000T_TTS_SetVolume(20);                // Volume 0~30

    delay(500);                  // Wait for module power-on stabilization
}

void loop() {
    tts.WT3000T_TTS_Trans("Hello, welcome to use the Waytronic WT3000T Text To Speech Module");
    delay(5000);                 // Send the next sentence after broadcasting is complete
}
```

**What to modify**

- Change pins → Modify `SOFT_SERIAL_RX` / `SOFT_SERIAL_TX`
- Change baud rate → Modify `tts.begin(...)`
- Change voice/speech rate/tone → Prepend tags to the text, see "Advanced Configuration" below
- Change content → Modify the string in `WT3000T_TTS_Trans("...")`

Complete examples are available in the library:

- `libraries/WT3000T/examples/WT3000T_Basic/WT3000T_Basic.ino` —— Minimal synthesis
- `libraries/WT3000T/examples/WT3000T_Advanced/WT3000T_Advanced.ino` —— Speaker / Speech Rate / Tone / Volume / Flash text

### 2.4 Advanced Configuration Description

**① Adjust Baud Rate**

```cpp
tts.begin(115200);   // Common values: 9600 / 115200
```

> The default value in this SDK protocol document and official host computer tool is **115200 8N1**. If the module in your hand is factory-set to 9600, change the parameter to 9600. Typical symptoms of baud rate mismatch are "no sound at all" or "occasional garbled text".

**② Speaker / Speech Rate / Tone Tags**

```cpp
// Tags can be directly concatenated in front of the text; the library provides macros with the same name.
tts.WT3000T_TTS_Trans(_STREAMER_AIDA_ + _SPEED_5_ + _TONE_5_ + String("Hello"));
```

| Category | Macro | Actual Tag |
| :--- | :--- | :--- |
| Speaker | `_STREAMER_AIJIA_` / `_STREAMER_AICHEN_` / `_STREAMER_AIDA_` / `_STREAMER_AIQI_` / `_STREAMER_TANGLAOYA_` / `_STREAMER_AITONG_` | `[m3]` / `[m51]` / `[m52]` / `[m53]` / `[m54]` / `[m55]` |
| Speech Rate | `_SPEED_0_` ~ `_SPEED_10_` | `[s0]` ~ `[s10]` |
| Tone | `_TONE_0_` ~ `_TONE_10_` | `[t0]` ~ `[t10]` |

**③ Use Flash Strings to Save RAM**

```cpp
tts.WT3000T_TTS_Trans(F("This is a text stored in Flash"));
```

**④ Custom Frame Format**

WT3000T uses "2-byte length + checksum verification" by default, and generally no modification is required. If you need to interface with other frame formats:

```cpp
tts.setFrameFormat(WT_SERIAL_LEN_2BYTE, WT_SERIAL_VERIFY_SUM);
tts.setFrameFormat(WT_SERIAL_LEN_1BYTE, WT_SERIAL_VERIFY_CRC32);  // Another optional configuration
```

**⑤ Send with Acknowledgment / Retransmission**

When it is necessary to ensure the command is received by the module, the reliable transmission provided by the base class can be used:

```cpp
uint8_t expectedAck[] = {0x01, 0x00};
tts.sendWithRetry(data, len, expectedAck, sizeof(expectedAck), /*retries=*/3, /*interval=*/500);
tts.sendWithAck(data, len, expectedAck, sizeof(expectedAck), /*timeout=*/1000);
```

**⑥ Long Text**

Maximum transmission length is approximately 2000 bytes (about 1000 Chinese characters) per transmission; the library automatically splits packets at 255 bytes each. If the limit is exceeded, split into multiple transmissions.

**⑦ Switch to Hardware Serial Port**

```cpp
HardwareSerialAdapter adapter(Serial1);   // UNO has no Serial1; Mega/ESP32 etc. can be used
WT3000T tts(adapter);
```

---

## 3. FAQ and Solutions

### 3.1 FAQ Troubleshooting

| Symptom | Possible Cause | Troubleshooting Method |
| :--- | :--- | :--- |
| **No sound at all** | TX/RX reversed; no common ground; module not powered; baud rate mismatch | Swap TX/RX and try again; confirm VCC/GND with a multimeter; verify `tts.begin()` baud rate |
| **Garbled / Intermittent broadcasting** | Text encoding inconsistent with `SetCoder`; baud rate deviation; software serial port rate too high | Use UTF-8 uniformly; lower baud rate to 9600 for verification; software serial port recommended ≤ 38400 |
| **Only broadcasts the first sentence then no response** | Sending too fast; sending the next sentence before the previous one finishes | Add `delay(3000)` or more between sentences; or judge by the module BUSY pin |
| **Compilation error `WTSerial.h: No such file`** | Library not installed or installed in the wrong directory | Reinstall using "Add .ZIP Library"; confirm the `WT3000T` folder exists in `Documents\Arduino\libraries` |
| **`Multiple libraries were found`** | Multiple libraries containing `WTSerial.h` are installed | Keep only one library (delete the redundant one) |
| **Volume macro is invalid** | Volume range is 0~30; values outside are ignored | Change to `WT3000T_TTS_SetVolume(0~30)` |
| **Conflict with `Serial` on UNO** | Pin/timing conflict between software serial port and debug serial port | Use other pins; or print debug information in a time-sharing manner |

> For detailed protocol layer troubleshooting (frame structure, checksum, example packets), see [docs/WT3000T_Protocol.md](docs/WT3000T_Protocol.md).

### 3.2 Seek Official Assistance

If your problem is not in the above list, please go to `Issues` to submit the issue. To facilitate quick answers from FAE engineers, **please submit according to the following format**:
- **Module Model**:
- **MCU Environment**:
- **Wiring Photos**:
- **Problem Description / Code Screenshots**:

> This repository has an Issue template configured (`.gitee/ISSUE_TEMPLATE.md`). The above fields will be automatically brought out when creating a new Issue. Just fill in as prompted.

---

## 4. Support and Contact Us

### 4.1 Official Technical Support and Procurement
For one-on-one technical guidance, sample applications, or business procurement, please find us through the following methods:

| Channel | Account | Status |
| :--- | :--- | :--- |
| WeChat | WT18988785945 | ✅ In normal use |





---

## 5. Revision History

| Version | Date | Description |
| :--- | :--- | :--- |
| 1.0.0 | 2026-11 | First release: Built-in standalone WT3000T driver library, completed documentation, selection guide, protocol document, and two compilable examples. |
