# Fault-Tolerant Firmware with Custom Watchdog and FOTA

ESP32 firmware using FreeRTOS tasks, a software task-watchdog supervisor and an HTTPS-based OTA update flow. The OTA module checks a remote manifest, downloads the firmware to the inactive OTA partition and verifies its size and SHA-256 before selecting it for the next boot.

## Overview

`app_main()` initializes OTA/Wi-Fi and GPIO, registers the application tasks with the watchdog, creates the tasks and connects the watchdog feed and rollback callbacks.

| Module | Purpose |
|---|---|
| `task_ops` | GPIO setup and the countdown and LED blinker tasks. A mutex protects access to the built-in LED. |
| `wdt_ops` | Registers monitored tasks, tracks their check-ins and handles timeout responses. |
| `ota_ops` | Wi-Fi setup, NVS version tracking, manifest retrieval, firmware download, SHA-256 verification and OTA partition handling. |

## Task Watchdog

The software watchdog is separate from the ESP32 hardware watchdog. Tasks register with a timeout and a critical/non-critical flag, then periodically update their last check-in timestamp through `feed_dog()`.

The supervisor checks registered tasks every second:

- **Critical task timeout:** invokes the rollback callback.
- **Non-critical task timeout:** sends a task notification and waits for the configured acknowledgement window. The task can release the GPIO mutex and terminate itself; the supervisor escalates to the rollback callback if it does not receive an acknowledgement.

Current task configuration:

| Task | Timeout | Type | Acknowledgement window |
|---|---:|---|---:|
| `countdown_task` | 500 ms | Critical | — |
| `blinker_1_task` | 100 ms | Non-critical | 10 ms |
| `blinker_2_task` | 1500 ms | Non-critical | 1500 ms |

## OTA Update Flow

The OTA check runs during startup:

1. Initialize NVS and connect to Wi-Fi in station mode.
2. Check the running partition's OTA state and synchronize the stored firmware version from the application descriptor.
3. Fetch `manifest.json` from the configured GitHub raw branch.
4. Compare the manifest version with the version stored in NVS. Updates are skipped if the remote version is not newer or is blacklisted.
5. Download the firmware in 4 KB chunks to the inactive OTA partition while calculating SHA-256.
6. Compare the received byte count and calculated hash with the manifest. Only a verified image is selected as the next boot partition.

The rollback callback stores the running firmware version in NVS under `bad_version` before calling the ESP-IDF rollback API. The blacklist holds one version; a later entry replaces the previous one.

## Partition Layout

The project uses a custom 4 MB flash partition table with two OTA application slots:

| Partition | Type | Offset | Size |
|---|---|---:|---:|
| `nvs` | Data | `0x9000` | `0x5000` |
| `otadata` | Data | `0xE000` | `0x2000` |
| `app0` | OTA app 0 | `0x10000` | `0x1E0000` |
| `app1` | OTA app 1 | `0x1F0000` | `0x1E0000` |
| `spiffs` | Data | `0x3D0000` | `0x3000` |

`esp_ota_get_next_update_partition()` selects the OTA slot that is not currently running.

## Manifest

The manifest is hosted at the root of the configured GitHub raw branch. Its fields are:

```json
{
  "version": "1.1.4",
  "sha256": "<64-character SHA-256 hash>",
  "size": 1010032,
  "url": "firmware.bin"
}
```

`size` is the exact firmware binary size in bytes. `url` is relative to the configured raw branch URL.

## Build and Flash

**Target:** NodeMCU-32S (ESP32), 4 MB flash  
**Framework:** ESP-IDF through PlatformIO

```bash
pio run
pio run -t upload
pio device monitor
```

The serial monitor is configured for 115200 baud. Set the upload port in `platformio.ini` for your setup.

## Publishing an OTA Update

1. Build the firmware and copy the generated `firmware.bin` to the root of the configured GitHub branch.
2. Calculate its SHA-256 hash and exact file size.
3. Update `manifest.json` with the new version, hash, size and binary path.
4. Push both files to the branch configured in `ota_ops.h`.

Example on PowerShell:

```powershell
Get-FileHash .pio/build/nodemcu-32s/firmware.bin -Algorithm SHA256
(Get-Item .pio/build/nodemcu-32s/firmware.bin).Length
```

## Notes

- Configure Wi-Fi credentials in `components/ota_ops/inc/ota_ops.h`. Do not commit real credentials to a public repository.
- SHA-256 checking detects a corrupted or mismatched download; it does not authenticate the firmware publisher. The manifest and binary are not digitally signed.
- The current watchdog settings need timing review: `blinker_1_task` has a 100 ms timeout but its normal check-in interval is 500 ms. The supervisor also polls only once per second, so timeout detection is not real-time.
- `ota_gatekeep()` currently marks a newly booted image valid during startup, before the application tasks have demonstrated that they are healthy. This limits the usefulness of boot-time rollback as an application health check.
- The blacklist stores only the most recently rejected version.
- The archive contains a binary under `tools/firmware.bin`, but the current manifest points to `firmware.bin` at the branch root. Keep the published path and manifest `url` in sync; otherwise the OTA download will not find the binary.
