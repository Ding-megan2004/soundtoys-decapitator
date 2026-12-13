<h1 align="center">Soundtoys Decapitator - Analog Saturation Plugin on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7c3aed?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Soundtoys Decapitator - analog saturation, distortion plugin, tone shaping, VST3 Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Decapitator on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Get Started on Windows</h2>

<p align="center">
  <a href="https://ding-megan2004.github.io/soundtoys-decapitator/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Decapitator

Soundtoys Decapitator is an analog saturation modeler from Soundtoys, distributed as a VST3, VST2, and AAX plugin for Windows DAWs. It offers five distortion characters (A through E) plus a Tone control and mix blend for shaping driven signals.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU / Network | Any DirectX-capable display; internet for activation | Discrete GPU; stable broadband |
| Storage | 200 MB free for plugin files | 500 MB free on system drive |
| Plugin format | VST3 or VST2 host (64-bit) | AAX host (Pro Tools) with iLok account |

## Recipes

### Recipe 1: Dial in subtle vocal saturation

Add harmonic warmth to a lead vocal without audible distortion.

1. Insert Decapitator on the vocal track and set Style to A.
2. Pull Drive down to about 2, keep the Mix knob near 30 percent.
3. Lower Output to match bypass level, then sweep Tone between 12 and 2 o'clock.
4. Enable Auto Gain to keep levels steady while you audition.

**Gotcha:** Style A is the most colored model; on quiet passages the grit can vanish when Mix sits below 20 percent.
​
### Recipe 2: Crush a drum bus with Style E

Use the heaviest model to add density to a full drum group.

1. Place Decapitator on the drum bus and switch Style to E.
2. Raise Drive to 6 or higher and set Output so peaks stay below -3 dBFS.
3. Engage the low-cut switch to stop low-end build-up from the drive stage.
4. Ride the Mix knob between 40 and 60 percent to retain transients.

**Gotcha:** Style E stacks harmonics fast, so the drum bus can clip your master even when the plugin meter looks clean.

### Recipe 3: Automate Drive for a build-up

Create a rising intensity effect across a section transition.

1. Insert Decapitator on a synth or full mix bus and open the automation lane for Drive.
2. Draw a ramp from 1 at bar start to 8 over four bars.
3. Automate Output on the inverse curve to hold perceived loudness.
4. Set Mix to 100 percent for the ramp, then snap it back after the drop.

**Gotcha:** Automation in some DAWs is written on the plugin parameter index, so reordering inserts can orphan your Drive automation.

### Recipe 4: Match bypass level with Auto Gain

Keep A/B comparisons honest when auditioning heavy settings.

1. Set your preferred Drive, Style, and Tone values.
2. Click Auto Gain and wait for the level analysis to settle.
3. Toggle the plugin bypass and listen for a level jump.
4. Fine-tune with the Output trim if Auto Gain undershoots on percussive material.

**Gotcha:** Auto Gain reads input level over time, so hit play for several seconds before trusting the match on sparse tracks.

### Recipe 5: Save and recall a custom preset

Store a saturation setting for reuse across sessions.

1. Configure Style, Drive, Tone, and Mix to taste.
2. Open the preset menu at the top of the plugin window.
3. Choose Save Preset and name the file after the source material.
4. Reload it from the same menu, or browse to the .tfp file in the preset folder.

**Gotcha:** Presets saved in the VST3 build may not appear in the VST2 version of the same host; keep formats consistent per project.

### Recipe 6: Run Decapitator inside Pro Tools

Load the AAX build and route audio through it on an insert.

1. Confirm the AAX installer ran and your iLok license is active.
2. Open a Pro Tools session and choose an insert slot on the target track.
3. Select Soundtoys from the multichannel plugin menu and pick Decapitator.
4. Set Style and Drive, then use the plugin's Mix knob rather than a parallel bus when CPU is tight.

**Gotcha:** AAX requires the iLok machine or dongle authorization; the VST license does not cover the Pro Tools build.

## FAQ

### Does Decapitator support VST3 on Windows?

Yes. The installer places 64-bit VST3 and VST2 builds in the standard Windows plugin folders, and the VST3 version is what most current DAWs will load by default.

### What do the five Style models on Decapitator sound like?
​
Style A is the most colored and tube-like, Styles B and C sit closer to console and tape texture, Style D is brighter, and Style E is the most aggressive distortion character for drums and effects.

### Can I use Decapitator without an iLok USB dongle?

The VST3 and VST2 builds authorize to the iLok machine license without a physical dongle, while AAX in Pro Tools can use the same machine authorization if your iLok account is linked.

### Does Decapitator add latency that needs compensation?

Decapitator reports its latency to the host and modern DAWs compensate automatically; check the plugin delay field if you are summing parallel copies manually.

## Notes

Decapitator and Soundtoys are trademarks of Soundtoys, Inc. This page is an independent usage guide and is not affiliated with or endorsed by Soundtoys. Plugin formats, installer names, and preset behavior may change between releases; check the official Soundtoys documentation for your version.

<!-- m:f968fb893b -->

