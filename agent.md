# Project Rules: Custom Momentum Fork (Flipper One Style + Local AI)
- Target: Flipper Zero (STM32WB55, 1MB Flash, 256KB RAM).
- Memory limit: Never allocate >16KB in RAM. Stream AI model weights directly from SD card (`/ext/ai/model.bin`).
- Build command: `./fbt updater_package` (always run this to verify compilation).
- Design style: Sharp 1px borders (no rounded corners), terminal aesthetic inspired by Flipper One.
- Key folders: `applications/services/desktop/` (HUD/UI), `applications/services/dolphin/` (Pet & AI logic).
