# Test build for issues 129, 131 and 133

[Download RTX-Encore-test-129-131-133.zip](RTX-Encore-test-129-131-133.zip)

RTX Encore test build for issues 129, 131 and 133

Version: 2.4.2+issue129-kcd2. This suffix is shared by the combined test build.
This is a test build, not a release. It includes the KCD2 memory admission change,
the Vulkan swapchain compatibility candidate and the DLSS-FG/ReShade changes.

INSTALL
Close the game and back up your installed Encore DLL or ASI. Extract only
rtx-encore.dll, rename it to the Encore filename you already use (for example
version.dll in KCD2, winmm.dll or rtx-encore.asi in RDR2), and replace that file.
Install only one Encore copy. Keep your settings and existing runtime files.
Do not replace ReShade or the ASI loader. No runtime DLLs are included.
For Townfall with ReShade as dxgi.dll, keep Encore as version.dll.
Avoid a Hub repair/update during this test; it can replace the test build.

KCD2 / ISSUE 129
Keep Neural Rendering and Smooth Motion off for the comparison. First test DLSS-FG
with game motion vectors, preset B, fixed 2x, then 3x. Use the same save, area,
resolution and graphics settings. Compare with FG off. Preset C can be tested
separately after that. The memory change stopped repeated FG deactivations in my
local KCD2 test; it is not a confirmed fix for your reported FPS regression.
Then install Intel runtimes through Hub if needed and test XeFG, game motion
vectors, Tensor Cores enabled, fixed 2x then 3x. Restart after changing FG engine.
Allow preparation to finish and check whether Tensor Cores are actually active.
If activation remains unavailable, include that status rather than assuming it worked.
I found XeFG smoother in my local comparison, but the scenes were not identical.

RDR2 / ISSUE 131
Keep Vulkan selected and Smooth Motion off. Test XeFG 2x first, then 3x, and report
whether it starts or stays waiting. Test DLSS-FG separately after a full restart.
Do not combine it with Smooth Motion. Test Smooth Motion separately afterward;
the Wrong API status change is not proof that the driver feature is active.
The Vulkan candidate has automated validation but still needs in-game confirmation.

TOWNFALL / ABZU / ISSUE 133
Keep ReShade as dxgi.dll and Encore as version.dll. First check startup and the
Encore menu with DLSS-FG, then load gameplay. If possible, repeat in ABZU.
These changes target the startup/factory/menu problems. The separately reported
ReShade-as-d3d12.dll SR crash and XeFG/FSR ownership conflict are not claimed fixed.

LOGS
Set logPerformance and logNativeFrameGeneration to true before launching.
Reproduce for 1-2 minutes, exit normally and return the full rtx-encore-logs folder,
your rtx-encore.jsonc and menu report. Keep each engine's logs in a separate folder.
Disable detailed logging afterward. Mention the source FPS, displayed FPS,
active motion source, multiplier and Tensor Cores status for each run.
Restore your backed-up Encore file to return to your previous build.
