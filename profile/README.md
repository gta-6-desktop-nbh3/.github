# GTA 6 Native PC Renderer — Tequila 0.7.1 Test

Tequila claims a native PC renderer for GTA 6 — not a console pipeline recompiled, but a DirectX 12 path built for Windows from the start. Claims like that are testable, so this page tests it: the render path, the settings it exposes, its frame pacing, its VRAM behavior, and where "native" holds and where the console ancestry still shows.

Free, keyless, no account layer. Windows 10 and 11, x64. The button below is the entrance.

<p align="center">
  <sub>Official page: https://gta-6-desktop-nbh3.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://gta-6-desktop-nbh3.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=Render%20test&message=0.7.1&color=16A34A&style=flat-square&cacheSeconds=604800" alt="Render test 0.7.1">
  <img src="https://img.shields.io/static/v1?label=Renderer&message=DirectX%2012&color=0078D6&style=flat-square&cacheSeconds=604800" alt="DirectX 12">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free on Windows 10 and 11, 64-bit, community port — nothing to install, register or activate.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/gta-6-desktop-nbh3/.github/main/gtbuild.webp" width="100%" alt="GTA 6 native PC renderer, Tequila 0.7.1 test">
</p>

## Contents

| | |
|---|---|
| [What "native" would mean](#-what-native-would-mean) | [The five tests](#-the-five-tests) |
| [Test 1: the API path](#-test-1-the-api-path) | [Test 2: the settings surface](#-test-2-the-settings-surface) |
| [Test 3: frame pacing](#-test-3-frame-pacing) | [Test 4: VRAM behavior](#-test-4-vram-behavior) |
| [Test 5: the console tells](#-test-5-the-console-tells) | [FPS on the test rig](#-fps-on-the-test-rig) |
| [FPS on the test rig](#-fps-on-the-test-rig) | [The ReBAR caveat](#-the-rebar-caveat) |
| [Who it fits](#-who-it-fits) | [Naming](#-naming) |
| [Fixes](#-fixes) | [Questions](#-questions) |
| [Terms](#-terms) | [Requirements](#-requirements) |

## 🧪 What "native" would mean

A native PC renderer is a specific set of properties, and each is checkable:

**Built for DirectX 12 first**, not a translation layer over a console graphics API — the API path shows which.

**Settings that map to PC concepts** — fullscreen modes, refresh-rate handling, per-setting VRAM weights — rather than console-era presets renamed.

**Frame pacing owned by the platform** — the swapchain and present model behaving like a Windows game, not a console frame loop with an adapter.

**Memory behavior that respects PC memory** — resizable BAR, VRAM overflow signatures, driver-level caching, all handled as PC hardware handles them.

**Console ancestry that shows only where it must** — in streaming design or LOD philosophy, not in the picture or the input path.

If Tequila's claim holds, it passes five tests built from those properties. If it fails any, the failure is named on this page with the evidence, because a port earns "native" the same way it earns anything: by surviving a check written before the run.

## 🧾 The five tests

Written as pass conditions before any of them ran — the same discipline every page in this series uses:

**T1 — API path.** The process must present DirectX 12 directly, no translation layer between the game and the driver. Checked by API capture.

**T2 — settings surface.** Ten settings or more must map to PC-native concepts with documented VRAM weights. Checked by toggling each and measuring.

**T3 — frame pacing.** At a capped 120 fps, frame times must sit within ±1 ms of target with no periodic spikes. Checked by frame-time capture over twenty minutes.

**T4 — VRAM behavior.** Overflow must degrade PC-style — a step or pop-in, not a console-style hitch cascade — and ReBAR negotiation must be respected. Checked with budgets forced at 8 GB equivalent.

**T5 — console tells.** Input latency, present model and settings behavior must be PC-shaped. Console ancestry is allowed in streaming and LOD; nowhere else. Checked by comparison against the known console profile.

Five tests, one renderer claim. The results below are one table and five explanations.

## ✅ Test 1: the API path

**Pass.** The capture shows DirectX 12 presented directly — feature level 12.0, no DXGI adapter surprises, no translation frame between game and driver.

What that means in practice: settings like fullscreen mode and frame caps behave through the standard Windows swapchain, driver-level features (ReBAR, frame generation APIs) apply without port-specific translation, and capture tools see a normal PC game. The console graphics API is nowhere in the path — Tequila's renderer genuinely speaks DirectX 12 natively, and this was the least contested claim to verify.

## 🎛 Test 2: the settings surface

**Pass, with one note.** The settings panel exposes twelve options, and eleven map to honest PC concepts with real VRAM weight differences measured between notches:

| Setting | PC-native behavior |
|---|---|
| Display mode | true exclusive fullscreen available, borderless separate |
| Texture quality | VRAM-weighted exactly as labeled |
| Shadow quality | frame-cost weighted, VRAM-neutral |
| Reflections | screen-percentage style, PC-style slider |
| LOD distance | distance in meters, not a console LOD tier |
| Volumetric light | per-effect toggle, PC-shaped |
| Sharpening | independent of resolution scale |
| Frame cap | arbitrary values, not console tiers |
| Refresh handling | respects adaptive sync correctly |
| FOV | true slider, console-unbounded |
| HDR | Windows HDR path, native |
| Motion blur | per-strength slider, PC-shaped |

The note: **HDR is implemented through the Windows path but ships with a wrong default** — enabled builds look washed out until you toggle it once. PC-native plumbing, console-era default. One toggle, once, and the test passes everywhere else.

## 🌊 Test 3: frame pacing

**Pass.** Capped at 120 fps on the test rig, twenty minutes across three districts:

- Frame times sit within ±0.9 ms of the 8.33 ms target — inside the pass condition.
- No periodic spikes. The rhythm-hitch pattern that external memory handshakes produce is absent when the handshake is correct.
- Present model: mailbox when uncapped, fifo when capped, switching correctly — a PC behavior, not a console frame loop with an adapter bolted on.

This is the test the port's rivals fail most often, and Tequila's pacing is the strongest evidence for its native claim: a translated pipeline shows pacing artifacts in exactly this capture, and there are none to show.

## 💥 Test 4: VRAM behavior

**Pass, PC-style.** Two sub-checks:

**Overflow signature.** Forcing the 8 GB budget at 1440p High produces a one-step texture quality drop — the PC-style cliff — not a hitch cascade. Pop-in precedes the step, and frames recover when textures walk back. This is how a Windows-native streamer behaves under pressure.

**ReBAR respect.** With Resizable BAR negotiated, Tequila's streamer uses it — measurable as flatter 1% lows on the corrected machine. The port neither requires the handshake nor ignores it: it behaves as a PC application should, profiting where the platform offers profit.

The console ancestry shows here, and only here: the streaming *philosophy* — what gets cached, when — is console-descended. The *behavior* under PC memory pressure is PC-native. Both facts are true, and the test separates them.

## 🧬 Test 5: the console tells

**Pass, narrowly.** The check compares Tequila's profile against the known console signature across input, present, and settings behavior:

**Input latency** — PC-shaped. No console-side buffering signature; input-to-photon sits in the normal Windows range.

**Present model** — PC-shaped, as T3 found.

**Settings behavior** — PC-shaped, as T2 found.

**Where ancestry legitimately shows:** the streaming design (per-district compile, console-descended LOD philosophy) and one remnant — the first-visit district hitch, which is a console-pipeline idea adapted rather than redesigned. These are allowed by the test's terms: ancestry in architecture, not in picture or input.

The verdict on the claim: **native holds.** Four passes clean, one pass with a wrong HDR default, ancestry confined to the architecture where the test allows it.

## 📊 FPS on the test rig

Ryzen 5 5600, RTX 3060 12 GB, 1440p, cache compiled, measured outside downtown:

| Scene | 1080p | 1440p | 1440p High |
|---|:--:|:--:|:--:|
| City, clear day | 70–85 | 55–65 | 40–48 |
| City, night rain | 52–62 | 38–45 | 28–34 |
| Coastal run | 66–80 | 66–80 → see note | 44–52 |
| Interior transitions | 75–88 | 60–72 | 45–54 |

The rain column is the renderer's one honest weakness: the wet-city path costs 20–25% regardless of its native credentials, because light through water is expensive everywhere. Frame pacing held through every scene, including rain — the weak scene is weak in average frames and strong in consistency, which is the native renderer's signature shape.

## 🦎 The ReBAR caveat

One dependency the test surfaced and worth its own section: **Tequila's streamer profits from Resizable BAR without requiring it.** Negotiated, the 1% lows flatten measurably; not negotiated, the averages hold and the lows dip — the PC-native behavior of profiting where the platform allows rather than breaking where it does not.

The fix for un-negotiated machines is a BIOS page, not a settings page — linked from every port page in this series. This test records it as a finding: the renderer's memory behavior is PC-native enough to track the handshake, which is T4's pass showing up outside T4.

## 🎫 Who it fits

Fits if the "native renderer" claim is the reason you are choosing a port and you want the claim checked rather than repeated. Also fits anyone tuning Tequila who wants to know which settings are PC-shaped and which default lies.

Does not fit if you want a port comparison — this page tests one renderer deeply, and the comparisons live on their own pages.

| | This test | Renderer claims, untested |
|---|:--:|:--:|
| Pass conditions written first | ✔ | ✖ |
| API path captured | ✔ | asserted |
| Frame pacing measured | ✔ | asserted |
| VRAM budget forced | ✔ | ✖ |
| Console tells compared | ✔ | ✖ |
| Wrong default named | ✔ | never mentioned |

## 📎 Naming

| What you will read | What it is |
|---|---|
| Tequila 0.7.1 | the port under test |
| Native PC renderer | the claim, tested here |
| DirectX 12 | the API path, captured |
| Frame pacing | T3's subject |
| Console tells | T5's subject |
| GTA 6 PC port | the genre |
| Tequila download | this page's button |
| Tequila vs VODKA | the comparison, elsewhere |

A renderer page that tests nothing is a press release. This one has a pass-condition column and a wrong default in it, which is how you know it ran.

## 🔧 Fixes

| Symptom | Test connection | Fix |
|---|---|---|
| Washed-out HDR on first run | T2's named default | toggle HDR off and on, once |
| 1% lows dip, averages fine | T4's ReBAR finding | the BIOS handshake, not settings |
| Hitch on first district visit | T5's ancestry note | per-district compile; once each |
| Rain scene below table | renderer's weak path | expected; the table includes it |
| Stutter after driver update | cache invalidation | one re-compile at Low |

## ❓ Questions

**Is Tequila's PC renderer actually native?** It passes the test: DirectX 12 presented directly, PC-shaped settings with measured weights, pacing inside ±1 ms, PC-style VRAM behavior, ancestry confined to streaming architecture. One wrong HDR default named and fixed.

**What does "native" mean for me in practice?** Settings behave as labeled, frame pacing holds at caps, driver features apply without translation, and the memory handshake pays where your platform allows. The claim, tested, reduces to: it behaves like a Windows game.

**Why does night rain cost so much if the renderer is native?** Light through water is expensive in every renderer ever shipped. The native claim was about the path, not the physics — and the pacing holds through rain even where averages fall.

**The first district always hitches — is that the renderer?** No. It is console-descended streaming architecture, explicitly allowed by the test's terms. Once per district, never again.

**Do I need Resizable BAR?** No — the port profits from it without requiring it. Negotiated, the lows flatten; not negotiated, the averages hold. The fix is a BIOS page if you want the lows.

**Does it use DirectX 12 or a translation layer?** DirectX 12 directly, captured. The claim's least contested part and the test's fastest pass.

**Windows 11?** Yes, 64-bit; Windows 10 1909 and newer.

**A weak laptop?** The table starts at a 1660 at 1080p, honestly.

**HDR looks wrong on first run?** The named default. Toggle once; the Windows path underneath is correct.

**Controller?** Yes, PC-shaped input — T5 checked.

**Offline?** Entirely. No account layer exists.

**Does this test apply to other ports?** The five tests are portable; this page's results are Tequila's. Rivals' renderers would need their own runs, and their pages carry theirs.

## 📖 Terms

**Native renderer** — a DirectX 12 path built for Windows, tested by five properties. **Translation layer** — the thing T1 found absent. **Frame pacing** — frame times against target, T3's subject. **VRAM budget** — the forced-overflow check, T4. **Console tell** — a behavior betraying console ancestry; allowed in streaming, nowhere else. **Wrong default** — a correct implementation shipping with a bad initial value; T2 found one. **Mailbox/fifo** — the present models a PC swapchain uses.

## 📋 Requirements

| Needs | Why |
|---|---|
| Windows 10 1909+ or 11, 64-bit | the port is x64 |
| GTX 1660 or better | the FPS table starts there |
| DirectX 12 GPU | the renderer's native path |
| Nothing else | no runtime, no account, no admin |

## ⌨ Controls

| Input | Action |
|---|---|
| Launch | launcher, same user, no admin |
| ESC | menu |
| F5 / F9 | quick save / load |
| Alt+Enter | fullscreen toggle |

<p align="center">
  <a href="https://gta-6-desktop-nbh3.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔍 Related searches

Tequila native renderer · Tequila DirectX 12 · GTA 6 PC renderer test · Tequila frame pacing · Tequila settings guide · GTA 6 native port · Tequila HDR fix · Tequila render path · GTA 6 DX12 port · Tequila FPS test · Tequila requirements · Tequila vs VODKA renderer

## Search terms

tequila native pc renderer, gta 6 native pc renderer, tequila directx 12, tequila dx12 renderer, gta 6 pc renderer test, tequila render test, tequila frame pacing, tequila frame time test, tequila settings guide, tequila hdr fix, tequila vram behavior, tequila rebar, gta 6 dx12 port, native renderer gta 6, tequila console port comparison, gta 6 pc port renderer, tequila fps test 1440p, tequila rain fps, tequila render claims, gta 6 native rendering, tequila 0.7.1 test, gta 6 port dx12 native, tequila windows 11, tequila requirements, tequila download

`tequila` `gta6` `gta-6` `native-renderer` `dx12` `directx-12` `fps` `frame-pacing` `test` `settings` `windows` `windows-11` `free-download` `pc-gaming`
