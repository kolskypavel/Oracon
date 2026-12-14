# Oracon

Oracon is an orienteering radio-control station built around an ESP32-S3 and an NB-IoT SIM7028 module. It reads SI punching data, keeps unsent punches in persistent storage, and sends status and punch information to an HTTP(S) API.

The project started as a bachelor thesis at FIT CTU.

## System overview

- Custom PCB with an ESP32-S3, SIM7028 NB-IoT module, LiPo battery, RGB status LEDs, and SI interfaces.
- 3D-printed enclosure and lid
- Firmware written in C++ with Arduino and ESP-IDF components under PlatformIO.
- Punched read over RS232 or SRR module serial input.
- Unsent punch records stored in ESP32 flash queues.
- Device status and punch records sent as JSON over HTTPS. Status sending period can be configured in `sw/src/defines.h` if needed.

### SI compatibility

- SI BSF 7 stations over RS232
- SI SRR module over serial

## Repository layout

- `sw/` - ESP32-S3 PlatformIO firmware.
- `hw/oracon/` - KiCad PCB and schematic sources.
- `hw/cover/` - 3D enclosure source and generated production files.

## Firmware quick start

Requirements:

- [PlatformIO](https://platformio.org/) (VS Code extension or CLI).
- An ESP32-S3 board matching the `esp32-s3-usbotg` environment.
- A serial device/station and a SIM card with NB-IoT availability.

Instructions:

1. Open the `sw/` directory as a PlatformIO project.
2. Rename `sw/src/secrets.h.example` to `sw/src/secrets.h`.
3. Set the API address, API key, and server certificate in `secrets.h`.
4. Adjust serial ports and pins in `sw/src/defines.h` if needed.
5. Adjust `upload_port` and `monitor_port` in `sw/platformio.ini` for your machine.
6. Build and upload the firmware.

`secrets.h` is ignored by Git and must contain deployment-specific credentials and certificates. The API endpoint in `SERVER_ADDRESS` must match the JSON API described below.

## JSON protocol

Status payload:

```json
{"type":"STATUS","device_key":"DEVICE_API_KEY","battery":75,"signal":25}
```

Punch payload:

```json
{
  "type": "PUNCH",
  "device_key": "DEVICE_API_KEY",
  "results": [
    {
      "control_code": 111,
      "si_number": 123456,
      "punch_time": "12:22:20"
    }
  ]
}
```

## Documentation

- Hardware design files: [hw/oracon/](hw/oracon/)
- Enclosure sources: [hw/cover/](hw/cover/)
- Firmware setup and configuration: [sw/README.md](sw/README.md)