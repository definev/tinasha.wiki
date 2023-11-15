Welcome to the tinasha wiki!

---
**Tinasha** is a smart speaker designed to redefine the way users interact with their homes. It combines cutting-edge Language Model (LLM) technology with Internet of Things (IoT) integration, providing a seamless and personalized experience for each user. Whether it's controlling smart home devices, answering questions, or even engaging in natural and dynamic conversations, Tinasha aims to be the ultimate companion for your connected lifestyle.

---
## Prerequisite

You can assembly your own tinasha, our code is fully open-source.

### Hardware
- ESP32_S3_DEV_KIT (Dev board)
- INMP441 (Microphone)
- MAX98357A/MAX98357B (Amplifier)
- And any 8om / 3v speaker 

### Firmware
- Preinstall ESP-IDF Framework version 4.4. See [at](https://docs.espressif.com/projects/esp-idf/en/release-v4.4/esp32/index.html).

### Server
- Python 3.11

---

## Installation

### Firmware

Plug the ESP32_S3 and uploading the code to the board. Note that you need to configure your local wifi in `menuconfig`.
```
idf.py menuconfig
```

Go to `Example Configuration` and edit `Wifi SSID` and `Wifi Password`.

After connect your computer to same wifi network, go to terminal and get the IP Address of your devices. 

In `Unix` system, using this command:
```
ipconfig getifaddr en0
```

Get the output and edit `VTS UDP server IP` and `Tinasha multicast IP`.

Save that and upload it to your dev board again.

### Server

Config your `OPENAI_API_KEY` in your environment variable and edit `credentials.json` with `elevenlabs_token`.
Config your IP Address to `config.yaml` in `udp` sections.

Run
```
pip install -r requirements.txt
python server.py
```
