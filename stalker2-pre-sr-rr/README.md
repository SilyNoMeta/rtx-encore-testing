# S.T.A.L.K.E.R. 2 — Pre-SR with Ray Reconstruction

[Download the test build](rtx-encore-2.6.0-pre-sr-rr.zip)

Test version `2.6.0+pre-sr-rr` · Windows x64 · DirectX 12

## Install

1. Close the game. Back up the installed RTX Encore DLL and the `rtx-encore.jsonc` next to it.
2. If you already use Encore as `version.dll`, use `version.dll` from the archive. For any other supported Encore proxy, rename `rtx-encore.dll` to the name you already use. Replace only the Encore DLL beside the game executable. Keep your existing NVIDIA DLLs and settings. Avoid a Hub update or repair until the test is over.
3. Launch the game and confirm `2.6.0+pre-sr-rr` in the Encore menu or startup log.

## Compare

1. Load a save with your usual Ray Reconstruction setup active. Turn frame generation off for the first comparison. Use the same save, camera path, display settings and NR model throughout.
2. Compare **RR with NR off**, **RR with Post-SR**, then **RR with Pre-SR**. In the Encore menu, use **Image quality → Neural Rendering → Processing order**. Selecting **Pre-SR** is enough. For the first comparison, use one NR pass and turn off Foveated NR and Avoid NR padding.
3. For each run, check **Effective mode** in the NR menu. In Pre-SR, take a screenshot of that line and any reason shown below it. If Pre-SR stays inactive, please report the exact text. Keep the same save and settings for the next run.
4. Check reflections, fine detail, trails in motion and any change in color vibrancy. If Pre-SR becomes active and looks stable, repeat that run with your usual frame generation settings and report the engine, multiplier and FG model preset.

## Send back

Please send the **Effective mode** screenshots and the diagnostic ZIP from the game's **Health → Prepare a diagnostic** page in RTX Encore Hub. If possible, include a short clip of the same camera movement with Post-SR and Pre-SR. Mention how RR is enabled in your setup and which game setting previously caused the color shift. Review the diagnostic archive before sharing it.

Restore the backed-up Encore DLL and configuration after testing. This candidate has local automated checks. The Pre-SR + RR combination still needs in-game validation.
