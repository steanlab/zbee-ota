# ZBee Unified Zigbee2MQTT OTA Index

Centralized Zigbee2MQTT OTA index aggregating the latest firmware releases across the entire **ZBee** open-source firmware family for Hanshow e-ink price tags (`ZBee154`, `ZBee213`, `ZBee350`, `ZBee420`, `ZBee437`).

<img src="docs/images/zbee_family.jpg" alt="ZBee Zigbee 3.0 firmware family running on Hanshow 1.54&quot; to 4.37&quot; e-ink price tags" width="100%">

Live OTA endpoint (GitHub Pages):

    https://steanlab.github.io/zbee-ota/index.json

## Why This Repo Exists

Zigbee2MQTT only accepts a single `zigbee_ota_override_index_location` entry in `configuration.yaml`. If you run multiple ZBee tag sizes in the same home, pointing Z2M to this unified feed enables OTA updates for all of them at once.

## Zigbee2MQTT Setup

Add this to your Zigbee2MQTT `configuration.yaml` and restart Zigbee2MQTT:

    ota:
      zigbee_ota_override_index_location: https://steanlab.github.io/zbee-ota/index.json

Every entry is strictly scoped by `"manufacturerName": ["steanlab"]`, `"modelId"`, and unique `"imageType"` IDs so updates only match ZBee-flashed tags.

## Included Firmware Families

| Model | Firmware Repo | Included `imageType` IDs |
| :--- | :--- | :--- |
| **ZBee154** | [steanlab/ZBee154](https://github.com/steanlab/ZBee154) | `0x8154`, `0x8155` |
| **ZBee213** | [steanlab/ZBee213](https://github.com/steanlab/ZBee213) | `0x8213`, `0x8214`, `0x8215`, `0x8216`, `0x8217` |
| **ZBee350** | [steanlab/ZBee350](https://github.com/steanlab/ZBee350) | `0x8350` |
| **ZBee420** | [steanlab/ZBee420](https://github.com/steanlab/ZBee420) | `0x8420`, `0x8421` |
| **ZBee437** | [steanlab/ZBee437](https://github.com/steanlab/ZBee437) | `0x8437` |

## How It Updates

A scheduled GitHub Actions workflow (`.github/workflows/update.yml`) checks the latest public GitHub Releases of all five repositories every 6 hours (and on manual dispatch), verifies the ZCL OTA binary headers (`0x0BEEF11E`), computes `sha512` checksums, and regenerates `index.json`.

## License

MIT License.
