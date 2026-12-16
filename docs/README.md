# TTS Voice Synthesis Series — WT3000T Selection Guide

This page helps you quickly select the appropriate model from the TTS Voice Synthesis Series. All models can be driven by the same `WTSerial` communication framework, with a consistent interface style.

| Chip Model | Communication Method | Default Output Method | Related Tool | Function Overview |
| :--- | :--- | :--- | :--- | :--- |
| WT3000T8-32N | UART | DAC | WT3000T-M01 V1.02 | **Chinese and English letters** synthesis playback, built-in 4 fixed sounds, speaker change supported during synthesis playback, provides 6 voices (2 male, 3 female, 1 sound effect), default encoding format GB2312, supports synthesis tags, **built-in Flash playback only, can store 30 seconds of fixed voice** |
| WT3000T3-32N | UART | DAC | WT3000T-M01 V1.03 | **Chinese and English** synthesis playback, built-in 4 fixed sounds, speaker change supported during synthesis playback, provides 6 voices (2 male, 3 female, 1 sound effect), default encoding format GB2312, supports synthesis tags, **built-in Flash playback only, can store 500 seconds of fixed voice** |
| WT3000T8-32N | SPI | DAC | None | **Chinese/English letters** synthesis playback, built-in 4 fixed sounds, speaker change supported during synthesis playback, provides 6 voices (2 male, 3 female, 1 sound effect), default encoding format GB2312, supports synthesis tags, **built-in Flash playback only, can store 30 seconds of fixed voice** |
| WT3000T3-42N | UART | DAC | WT3000T-M02 V1.00 | **Chinese and English** synthesis playback, built-in 9 fixed sounds, speaker change supported during synthesis playback, provides 6 voices (2 male, 3 female, 1 sound effect), default encoding format GB2312, supports synthesis tags, **supports simulated USB disk, drive letter size is 142KB** |

This repository is the dedicated SDK for **WT3000T-M01**.
- Driver library and examples: <https://gitee.com/shenzhenweichuangzhiyindianzi/wt-serial>
- Service WeChat: **WT18988785945** (please note the chip model when adding)

---

> Back to: [WT3000T-M01 Development SDK Home](../README.md)
