# RTX Encore test build: frame generation with the NVIDIA App DLSS override

Download: [RTX-Encore-2.1.0-streamline-override.zip](RTX-Encore-2.1.0-streamline-override.zip)

Test version: **2.1.0+kcd-d3d11-menu** (experimental; the log and the Hub show this name).

With the NVIDIA App's global DLSS override turned on, the NVIDIA driver makes Streamline use its own downloaded copies
of the Streamline files instead of the ones beside the game. RTX Encore 2.1.0 refused those copies, so frame generation
for games without frame generation never started (log line `refused reason=loaded-copy-mismatch file=sl.common.dll`,
seen in High on Life). This build accepts the driver's copies when they match the expected Streamline files and version.
It is not a confirmed fix until it is tested in a game.

## Install

1. Close the game and keep a copy of the RTX Encore `dxgi.dll` currently in the game folder.
2. Replace it with the `dxgi.dll` from the ZIP. This package is for installations that load RTX Encore as `dxgi.dll`;
   do not add a second RTX Encore proxy beside `version.dll`, `winmm.dll` or another Encore DLL. Keep your settings
   and runtimes as they are.
3. Leave the NVIDIA App's global DLSS override **on** for this test.

## Test

1. Start the game with RTX Encore frame generation enabled and play for about a minute.
2. Check whether frame generation now runs (RTX Encore menu, Insert key, or the overlay).
3. Send a new **Prepare diagnostic** from RTX Encore Hub, whatever the result.

In `rtx-encore-logs\rtx-encore.log`, success looks like
`admitted driver Streamline override copy file=sl.common.dll path=C:\ProgramData\NVIDIA\NGX\models\...`
followed by `backend ready`.

Restore the backed-up `dxgi.dll` after testing. Avoid a Hub update or repair during the test: it may replace the test
DLL. This build has local automated validation only; no in-game result is claimed.
