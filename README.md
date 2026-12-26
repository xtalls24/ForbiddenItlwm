# ForbiddenItlwm — ThinkPad T480s Tahoe experiment

**Experimental.** This branch targets macOS Tahoe 26.7.3 (25G342) on a ThinkPad T480s with Intel Wireless-AC 8265 (`8086:24fd`) and Bluetooth 4.2 (`8087:0a2b`). Hardware validation on this laptop is pending.

The goal is to verify large AirDrop transfers in both directions while Wi-Fi stays connected, then repeat the tests after sleep and wake.

Based on [isaacmateosv's `iwm-8265-awdl` v57](https://github.com/isaacmateosv/ForbiddenItlwm/commit/018185c393312fc89e687e77273e29eba173d442), built on [retropineaple's ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm). See the [8265 notes](docs/iwm-8265/README.md) and [upstream README](README-upstream.md).

Licenses: [Wi-Fi driver — GPL-2.0](LICENSE) · [BTLEAdvFixup — GPL-3.0-only](BTLEAdvFixup/LICENSE). Third-party components retain their respective licenses.
