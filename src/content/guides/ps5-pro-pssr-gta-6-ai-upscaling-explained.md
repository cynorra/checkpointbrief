---
title: "GTA 6 on PS5 Pro: What PSSR Does and Why It Still Runs at 30 FPS"
description: "GTA 6 runs at 30 fps on every console, PS5 Pro included. What PSSR upscaling adds on the Pro, and why the CPU, not the GPU, sets the frame rate."
published: 2026-11-15
tool: general
updated: 2026-12-12
---

**GTA 6 runs at 30 frames per second on every console, PS5 Pro included, and Rockstar has said there is no 60 fps or 40 fps mode on launch consoles.** What the PS5 Pro adds is image quality: it renders at about 1440p, like the base PS5, then uses PlayStation Spectral Super Resolution (PSSR) to upscale toward 4K, and it holds its 30 fps more steadily. Those launch findings come from Digital Foundry's testing and Rockstar's statement to Kotaku, both summarized by [Engadget](https://engadget.com/2321134/rockstar-just-settled-a-major-question-about-gta-6s-controversial-fps-decision).

An earlier version of this page predicted that PSSR would let GTA 6 offer a higher-frame-rate mode on PS5 Pro. That prediction was wrong, and the reason is useful if you are deciding whether a Pro is worth it.

## What PSSR is

PSSR is the PS5 Pro's machine-learning upscaler. A game renders each frame at a lower resolution, and PSSR reconstructs a sharper, higher-resolution image from it, using detail from previous frames. It saves GPU work, the same idea as Nvidia's DLSS or AMD's FSR on PC. Sony lists it among the console's headline features on its [PS5 Pro page](https://www.playstation.com/en-us/ps5/ps5-pro/).

## Why it didn't bring 60 fps

Upscaling makes the GPU's job easier. It does nothing for the CPU, which has to run the simulation: traffic, pedestrians, physics and the rest of a dense open world. Rockstar told Kotaku the CPU is what holds GTA 6 at 30 fps, and the PS5 Pro's CPU is only marginally faster than the base PS5's. Lowering resolution or turning off effects would not free up the CPU time a 60 fps mode needs, so the extra GPU power went into image quality instead.

### What CPU-bound means on your screen

Every frame in an open-world game has two budgets running in parallel: the CPU builds the scene state (AI routines, vehicle collisions, crowd schedules, and draw calls), and the GPU shades pixels and ray-traced lighting. On a 60 fps target, both halves must finish inside 16.6 milliseconds. Because the PS5 Pro uses the same Zen 2 CPU architecture as the 2020 base console with only a modest 10% clock-boost option, heavy urban intersections still sit past the 16.6 ms CPU ceiling even when the GPU has headroom to spare. That is why turning down shadows or resolution cannot double the frame rate—and why Rockstar spent the Pro's extra GPU budget on PSSR reconstruction, cleaner foliage edges, and steadier 33.3 ms frame pacing instead.

## PS5 vs PS5 Pro at launch

<div class="table-wrap">
<table>
<thead><tr><th></th><th>PS5</th><th>PS5 Pro</th></tr></thead>
<tbody>
<tr><td>Frame rate target</td><td>30 fps</td><td>30 fps</td></tr>
<tr><td>Internal resolution</td><td>About 1440p</td><td>About 1440p</td></tr>
<tr><td>Upscaling</td><td>Standard</td><td>PSSR, close to a clean 4K image</td></tr>
<tr><td>Stability</td><td>Mostly 30, dips into the mid-20s in long, explosion-heavy scenes</td><td>Locked 30 with even frame pacing</td></tr>
</tbody>
</table>
</div>

Figures are Digital Foundry's launch testing as reported by Engadget; a patch could change them.

## Is a PS5 Pro worth it for GTA 6?

If you play on a large 4K TV and the dips on a base PS5 bother you, the Pro gives a sharper, steadier picture. If you were hoping for 60 fps, it doesn't deliver that, and Rockstar has given no sign that a patch will. Storage matters more than either console's power: Rockstar asked for up to 212 GB free for the pre-load, so check our [PS5 storage guide](/guides/how-to-free-up-ps5-storage-for-gta-6/) before you buy.

## Display settings that actually help on both consoles

Because both consoles run at 30 fps, display setup makes a noticeable difference in how smooth the game feels. Turn on **Game Mode** on your TV to keep input latency low, since high post-processing delay feels much heavier at 30 fps than at 60 fps. On OLED and mini-LED screens, disable aggressive motion-smoothing ("soap opera") interpolation, which introduces halo artifacts around fast-moving cars and HUD text.

Finally, keep in mind that Variable Refresh Rate (VRR) on PlayStation 5 operates inside a 48–120 Hz window by default, so VRR cannot smooth out dips below 30 fps on its own. That makes the PS5 Pro's tighter frame-time lock—staying cleanly at 33.3 ms during heavy firefights and dense traffic—the main practical comfort upgrade over a launch PS5.

## Sources

- [Engadget: Rockstar settles GTA 6's frame-rate question](https://engadget.com/2321134/rockstar-just-settled-a-major-question-about-gta-6s-controversial-fps-decision)
- [Sony: PS5 Pro](https://www.playstation.com/en-us/ps5/ps5-pro/)
