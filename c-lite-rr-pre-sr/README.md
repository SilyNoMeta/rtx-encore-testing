# DLSS-G preset C Lite protection and Pre-SR with Ray Reconstruction

[Download the test build](rtx-encore-2.6.0-witcher3-lite-pre-sr-rr.zip)

Test version `2.6.0+witcher3-lite-pre-sr-rr` · Windows x64 · Use DirectX 12 for the combined test.

## Install

1. Close the game and back up your installed RTX Encore DLL and `rtx-encore.jsonc`.
2. Extract `rtx-encore.dll`, rename it to your current Encore proxy name, and replace only that proxy next to the rendering executable. Keep the existing NVIDIA DLLs. Avoid Hub update or repair during the test.
3. Enable DLSS Super Resolution, Ray Reconstruction and native DLSS Frame Generation in the game. Start at X2 and use the same save, resolution, quality mode and camera path for each run.
4. In Encore, choose **Game** as the frame generation engine, **C (Lite)** as the FG model preset, **Anti-tearing / anti-ghosting** enabled and **Protection tuning → Refined**. Keep **Encore 192** off. Restart the game to apply these settings and check the test version in the Encore menu.
5. In **Image quality → Neural Rendering**, enable NR and choose **Render image (Pre-SR)** under **Processing order**. Start with one pass, Foveated NR off and Avoid NR padding off. Check **Effective mode** after loading into gameplay.

Preset C protection requires a qualified DLSS-G 310.9.16 SDK or OTA build. The combined path was smoke-tested in The Witcher 3 DX12 on an RTX 3070 Ti Laptop GPU. STALKER 2, other GPU families and image-quality or performance improvements still need separate testing.

## Compare and report

- **C Lite protection.** Repeat the same camera movement with **Anti-tearing / anti-ghosting** off and on, restarting each time. Keep C Lite, the FG multiplier and Fast Frame Generation fixed. Check the floor and thin geometry while moving. Report whether the artifacts are on the monitor, in the recording, or both. If you use OBS, include the capture method.
- **Ray Reconstruction with NR.** Compare **RR alone**, **RR + Post-SR** and **RR + Pre-SR** with the same FG settings. Report the **Effective mode** and any change in reflections, trails or color vibrancy. If Pre-SR stays inactive after loading, include the exact refusal or warning.
- **Diagnostics.** In RTX Encore Hub, open the game's **Health** page and choose **Prepare a diagnostic**. Review the archive before sharing. Include the GPU, driver, game, Encore version, FG multiplier, and screenshots of the effective NR mode and FG quality status.

Restore the backed-up DLL and settings after testing.
