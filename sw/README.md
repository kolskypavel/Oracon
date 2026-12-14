# Oracon firmware

This directory contains the ESP32-S3 firmware for Oracon. The firmware reads SI punch
data, stores unsent records in flash, and sends status and punch records to an
HTTP(S) API through an NB-IoT modem.

The main configurable constants are in `src/defines.h`.

## Deployment constants

| Constant | Description |
| --- | --- |
| `DEVICE_API_KEY` | API key identifying the station. Sent with status and punch payloads. |
| `SERVER_ADDRESS` | HTTP(S) API base URL. It should end with the API route used by the server. |
| `SERVER_CERTIFICATE_NAME` | Name under which the server certificate is stored. |
| `SERVER_CERTIFICATE` | PEM-encoded server CA certificate uploaded to the NB-IoT modem. |

## Hardware and protocol constants

### Serial interfaces and pins

| Constants | Description |
| --- | --- |
| `usb_serial`, `nbiot_serial`, `rs232_serial`, `srr_serial` | Arduino serial object mappings used by the firmware. |
| `RX_NBIOT_PIN`, `TX_NBIOT_PIN` | UART pins for the SIM7028 NB-IoT modem. |
| `RX_RS232_PIN`, `TX_RS232_PIN` | UART pins for SI BSF 7 input over RS232. |
| `RX_SRR_PIN`, `TX_SRR_PIN` | UART pins for the SI SRR serial input. |
| `NB_IOT_SERIAL_BAUDRATE` | UART baud rate for communication with the modem. |
| `SI_RS232_SERIAL_BAUDRATE`, `SI_SRR_SERIAL_BAUDRATE` | Baud rates for SI station or SRR input. |

Change the pin assignments together with the PCB or wiring configuration. The
default pin assignments match the custom Oracon hardware.

### LED and battery indicators

| Constants | Description |
| --- | --- |
| `STATUS_LED_R_PIN`, `STATUS_LED_G_PIN`, `STATUS_LED_B_PIN` | RGB pins for the status LED. |
| `SIGNAL_LED_R_PIN`, `SIGNAL_LED_G_PIN`, `SIGNAL_LED_B_PIN` | RGB pins for the signal-strength LED. |
| `BATTERY_LED_R_PIN`, `BATTERY_LED_G_PIN`, `BATTERY_LED_B_PIN` | RGB pins for the battery-level LED. |
| `CHG_PIN`, `STBY_PIN` | Battery charger status inputs. |
| `BATTERY_MEASURE_PORT` | ADC pin used to measure battery voltage. |
| `MIN_BATTERY_LEVEL` | Battery-voltage reference used by the measurement calculation, in volts. |
| `BATTERY_ADC_STEPS` | Maximum ADC count used in battery voltage conversion. |
| `BATTERY_LEVEL_OK`, `BATTERY_LEVEL_MEDIUM` | Battery charge thresholds, in percent. |
| `SIGNAL_LEVEL_OK`, `SIGNAL_LEVEL_MEDIUM` | Signal thresholds used to select the signal LED state. |
| `STATUS_LED_BRIGHTNESS` | Status LED brightness multiplier. |
| `STATUS_LED_ERROR_FREQ` | Flash frequency used for an error indication. |

For signal and battery LEDs, the constants define green/yellow/red threshold
states. Lower or upper signal interpretation should be checked in
`src/main.cpp` before changing the signal thresholds.

### Timing

All timing constants below are in seconds unless stated otherwise.

| Constants | Description |
| --- | --- |
| `MAIN_LOOP_DELAY` | Delay between main-loop iterations. |
| `STATUS_DELAY` | Interval between sending device status. |
| `INIT_NBIOT_DELAY` | Delay after modem initialization begins, allowing it to become ready. |
| `SYSTEM_STATS_MEASURE_DELAY` | Interval between battery and signal measurements. |
| `HTTP_TIMEOUT` | HTTP receive timeout passed to the modem, in seconds. |
| `SOCKET_READ_TIMEOUT` | Timeout used when reading ordinary modem responses, in seconds. |
| `SOCKET_HTTP_TIMEOUT` | Timeout used while waiting for an HTTP response, in seconds. |

For slow cellular networks, increase `SOCKET_READ_TIMEOUT` and
`SOCKET_HTTP_TIMEOUT` rather than only changing the modem command timeout.

### SI data and queues

| Constants | Description |
| --- | --- |
| `MIN_SI_CARD_NUMBER`, `MAX_SI_CARD_NUMBER` | Valid SI-card number range. |
| `MIN_SI_STATION_NUMBER`, `MAX_SI_STATION_NUMBER` | Valid SI station-number range. |
| `MAX_SI_BUFFER_SIZE`, `MAX_SI_RECORD_SIZE`, `SI_RECORD_SIZE` | SI receive and record buffer sizes in bytes. |
| `PUNCH_QUEUE_SIZE` | Maximum number of punch records retained in persistent flash storage. |
| `PUNCH_BUFFER_SIZE` | Maximum number of records collected in one send batch. |
| `QUEUE_DATA_FILE_NAME`, `QUEUE_METADATA_FILE_NAME` | ESP32 flash paths for punch queue data and metadata. |

### Network

| Constant | Description |
| --- | --- |
| `APN` | NB-IoT APN configuration passed to the modem. |

The APN is stored as an AT-command argument and must include the modem's
expected quoting. The Vodafone example is the default deployment configuration.

## Debug and feature switches

These switches are enabled by defining or commenting them out.

| Constant | Description |
| --- | --- |
| `USE_SRR` | Enables SI SRR input instead of the RS232 task input. |
| `TEST_ORACON_SERIAL_VERBOSE` | Prints modem request and response data for debugging. |
| `TEST_SI_SERIAL_VERBOSE` | Prints received raw SI data and parsed records. |
| `TEST_QUEUE_VERBOSE` | Prints persistent punch queue operations. |
| `TEST_NO_SI_TASKS` | When enabled, prevents SI receive tasks from starting. |

Debug switches add serial traffic and may affect timing. Disable verbose logging
and test switches for normal deployments.
