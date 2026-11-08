# RTX Encore test build: Kingdom Come: Deliverance and High on Life frame generation

Download: [RTX-Encore-2.1.0-kcd-hol-test.zip](RTX-Encore-2.1.0-kcd-hol-test.zip)

Test version: **2.1.0+ota-override** (experimental; the log and the Hub show this name).

This build carries two fixes for RTX Encore frame generation in games without frame generation:

- **High on Life (NVIDIA App DLSS override):** with the NVIDIA "Streamline override" on, the driver makes Streamline
  use its own downloaded copies of the Streamline files. RTX Encore 2.1.0 refused them, so frame generation never
  started (log line `refused reason=loaded-copy-mismatch`). They are now accepted when they match the expected
  Streamline files and version.
- **Kingdom Come: Deliverance with KCD_DLSS:** KCD_DLSS creates a small test swap chain at startup, beside the game's
  own. RTX Encore took both for frame generation; they collided on the game window and the game crashed before the main
  menu (`dxgi_device_removed`). Frame generation now takes only the game's own swap chain.

## Install

1. Close the game and keep a copy of the RTX Encore DLL currently in the game folder.
2. The ZIP holds `dxgi.dll` and `version.dll`: install only the one you use now, under the same name.
   - **High on Life** (RTX Encore installed as `dxgi.dll`): replace it with the ZIP's `dxgi.dll`.
   - **Kingdom Come: Deliverance** (RTX Encore installed as `version.dll`): replace it with the ZIP's `version.dll`.
   Do not keep two RTX Encore DLLs in the same folder.
3. Keep your settings, runtimes and other mods as they are (KCD_DLSS included). For Kingdom Come, remove SCSKiller's
   `d3d12.dll` from the game folder: RTX Encore's frame generation does not run beside it.

## Test

1. Start the game with RTX Encore frame generation enabled and play for about a minute.
2. Check whether frame generation runs (RTX Encore menu with the Insert key, or the overlay).
3. Send a new **Prepare diagnostic** from RTX Encore Hub for each game, whatever the result.

Restore the backed-up DLL after testing. Avoid a Hub update or repair during the test: it may replace the test DLL.
This build has local automated validation and a developer check in Kingdom Come: Deliverance with KCD_DLSS; it is
not a release.
