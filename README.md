<div align="center">

# Rust Hid Mouse Recoil Script Nodarin — Game Enhancer for Windows

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://PalaniVenkadesan.github.io/rust-hid-mouse-recoil-script-nodarin/)

[![ps](https://img.shields.io/badge/PS-SCRIPT-2f81f7?style=flat-square&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.6%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![system](https://img.shields.io/badge/SYSTEM-WIN_11-54aeff?style=flat-square&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-1897-0969da?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>TRON</strong>:&nbsp;<code>TCpkjgAPdrLZxjfQrvvsz9Fk9P2Jvk6tz7</code></p>
</div>

</div>

---

Rust Hid Mouse Recoil Script Nodarin delivers hardware-level recoil compensation for players who want tighter, more consistent spray control without touching core game files. Built around HID mouse input, it smooths out weapon kick in real time so your crosshair stays where you put it. On-screen information overlays surface live recoil and input data, keeping you informed mid-fight without cluttering your view. No unrelated gameplay overhauls, no bloat—just focused assistance that keeps your aim honest and your setup clean.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **HID-Level Input Path** — Sends mouse movement through the hardware interface layer rather than synthetic OS events, so recoil compensation tracks cleanly with the aim input the game actually receives.
- **Per-Weapon Recoil Profiles** — Dedicated compensation curves for each weapon, tuned to its real spray pattern instead of a one-size-fits-all downward pull. Swap weapons and the response swaps with you.
- **Pattern-Accurate Compensation** — Recoil tables mirror the actual vertical and horizontal kick of each gun, keeping your crosshair on target through full magazines, not just the first few rounds.
- **On-Screen Status Overlay** — Lightweight HUD readout showing active profile, toggle state, and current compensation strength so you always know what the script is doing without alt-tabbing.
- **Hotkey Toggle** — Arm and disarm compensation instantly mid-fight with a single bind. No menus, no downtime.
- **Sensitivity-Aware Scaling** — Compensation scales to your in-game sensitivity and DPI, so the same profile behaves consistently across different setups.
- **Profile Presets and Custom Tuning** — Ships with ready-to-use presets and exposes the multipliers for players who want to dial in their own feel.
- **Low-Overhead Runtime** — Runs lean in the background with negligible CPU impact; no frame pacing interference, no input latency added to your aim.

## How it works

Nodarin runs as a lightweight layer between your input and the game, reading the active weapon's recoil pattern and applying precise, humanized compensation through HID-level mouse movement. No driver customization, no memory writes — just clean input adjustment that keeps your crosshair where you put it.

Each weapon profile ships with a mapped spray pattern. When you hold fire, Nodarin tracks the shot index in real time and pulls the mouse down and across by the exact delta needed to counter the kick — scaled to your in-game sensitivity so the compensation matches your setup, not a default. Pattern timing stays synced to fire rate, so tap-firing, bursts, and full sprays each get the right correction.

The information overlay gives you the read on what's happening without cluttering your screen: current weapon profile, active compensation state, and shot counter in a compact HUD you can toggle. Everything renders as an overlay, so it never touches the game client or its files.

Tuning is deterministic. Adjust sensitivity, compensation strength, and per-weapon multipliers in the config, and the script recalculates on the fly — no restart loop, no guesswork. Humanization smoothing spreads the correction across frames so movement reads naturally instead of snapping.

Under the hood it's a tight loop: capture input state, look up the pattern step, compute the delta, emit the HID report. Low overhead, no background bloat, and it idles quiet when you're not firing.

## Modules and Settings

### Recoil Profile Manager
This module organizes recoil patterns by weapon so each loadout slot maps to its own compensation curve instead of one shared pull.
- Weapon slots let you assign a distinct recoil pattern to each gun you use, keeping every assignment independent of the others.
- Profile duplication creates an editable copy of an existing pattern, useful as a starting point for a new weapon.
- Profile linking groups a weapon with the game it belongs to, so switching titles loads the relevant set of patterns.
- Profile reset restores a pattern to its stored baseline if tuning drifts too far from a usable feel.

### Pattern Tuning Controls
This module shapes how the selected pattern behaves during a burst, controlling correction strength and pacing.
- Vertical strength and horizontal strength adjust how much the script counters movement in each axis independently.
- Compensation pacing shifts where in the spray the pull is applied, letting correction build earlier or later over a burst.
- Curve smoothing softens the transition between correction stages so the pull feels gradual rather than stepped.
- Per-axis balance lets you favor vertical stabilization while leaving horizontal drift closer to manual control.

### HID Input Layer
This module produces the compensation as HID-level mouse movement, which is what separates the tool from conventional macro utilities.
- Emulated device characteristics define how the host system presents the virtual mouse to the receiving application.
- Movement delivery keeps the compensation on the same input path as ordinary mouse motion rather than a game-facing injection layer.
- Input path consistency is intended to hold across the games the tool is configured for, so behavior does not change per title.
- Layer status reports whether the HID emulation is active before you begin firing.

### Activation and Safety Controls
This module governs when compensation runs, so the user keeps deliberate control over engagement.
- Activation mode selects between a toggle that latches compensation on and a hold-style mode where correction applies only while firing.
- Instant suspend stops the script immediately without closing it, useful when stepping away from a burst.
- Engagement indicator shows whether compensation is currently contributing movement, so there is no ambiguity about state.
- Manual override lets the user suppress correction temporarily while keeping the configured profile loaded.

### Calibration and Scaling
This module aligns the applied movement with the user's actual look speed by relating in-game sensitivity to mouse DPI.
- Sensitivity field records the current in-game setting so applied correction scales to the user's real turn rate.
- DPI field records the mouse's resolution, keeping output consistent when hardware changes.
- Recalibration prompts after settings change in-game, preventing stale values from skewing the pattern.
- Scaling preview shows the adjusted movement magnitude so users can sanity-check values before a live burst.

### Game Library
This module keeps recoil configurations organized by title so switching games does not mean rebuilding settings.
- Game entries group associated profiles under a named title for quick selection.
- Per-game defaults set which profile loads first when a title is chosen.
- Profile import and export move configurations between game entries without retyping values.
- Library overview lists all stored games and weapons in one view so duplicated or orphaned profiles are easy to spot.

### Additional Settings
- Live adjustment feedback reports the active profile and applied movement during a burst so changes can be judged on the next burst without restarting.
- Aim pass-through ensures the user's own flicks and tracking reach the game, with only the configured correction layered on top.
- Change log records recent profile edits so a tuning change can be traced and reverted.
- Session notes attach short reminders to a profile, useful for recording which sensitivity a pattern was tuned under.
- Interface scaling adjusts the control panel size for different display setups without altering stored configuration values.

## Usage Scenarios

### Tuning a Single Weapon for a New Loadout
**Goal:** A player has just unlocked a new rifle and wants recoil compensation tailored to it without disturbing the patterns already tuned for their other weapons.

**Steps:**
1. Open the Recoil Profile Manager and create a weapon slot for the new rifle, assigning it as its own independent entry.
2. Duplicate the closest existing rifle pattern as an editable starting point, so the new slot inherits a sane baseline rather than starting from nothing.
3. In Pattern Tuning Controls, raise vertical strength slightly and adjust compensation pacing so the pull builds later in the burst, matching the weapon's slower initial kick.
4. Enter the current in-game sensitivity and mouse DPI in the Calibration and Scaling module, then check the scaling preview to confirm the movement magnitude looks reasonable.
5. Trigger a burst with the engagement indicator visible and read the live adjustment feedback to judge whether the correction suits the weapon.

**Expected result:** The new rifle has its own profile that stays closer to the aim point during sustained fire, and the previously tuned weapons remain unchanged. Session notes record the sensitivity the pattern was tuned under for later reference.

### Switching Between Games Without Rebuilding Settings
**Goal:** A player rotates between two supported titles in the same session and wants each game to load its own recoil configurations automatically.

**Steps:**
1. In the Game Library, create a named entry for each title and group the relevant weapon profiles under each one.
2. Set per-game defaults so the preferred weapon profile loads first when each title is selected.
3. Use profile import and export to copy a shared pattern between the two game entries, then edit each copy independently.
4. Open the library overview to confirm no duplicated or orphaned profiles remain after the reorganization.
5. Before firing in either title, verify the HID layer status shows the emulated device as active.

**Expected result:** Selecting a game entry loads that title's set of patterns, and profile changes made for one title do not leak into the other. The library overview shows a clean, organized list of games and weapons.

### Dialing In Activation and Sensitivity for a Range Session
**Goal:** A player practicing spray control on a training range wants compensation to apply only while deliberately firing, with quick recovery of full manual aim between bursts.

**Steps:**
1. In Activation and Safety Controls, select hold-style activation so correction applies only while firing, and confirm the engagement indicator reflects the state.
2. Set the sensitivity field to the range's in-game setting and recalibrate the DPI field after swapping to a different mouse.
3. Adjust curve smoothing and per-axis balance in Pattern Tuning Controls, favoring vertical stabilization while leaving horizontal drift closer to manual control.
4. Fire a burst, read the live adjustment feedback, change one tuning value, and judge the effect on the next burst without restarting.
5. Use instant suspend and manual override between drills to confirm full manual aim is restored whenever compensation is disengaged.

**Expected result:** Compensation contributes only during deliberate bursts, deliberate flicks and tracking still pass through to the game, and the player can compare tuning changes burst by burst. The change log keeps a trace of recent edits so any adjustment that feels worse can be identified and reverted.

## Configuration

Tune everything from one plain config file — no rebuilds, no guesswork. Drop in your sensitivity, pick your weapon profile, and the script handles the rest in real time.

**Core settings**
- **Sensitivity / DPI** — match your in-game values exactly so compensation stays accurate.
- **Weapon profiles** — separate recoil patterns per gun; swap loadouts and the active profile follows.
- **Per-axis multipliers** — dial horizontal and vertical pull independently to match your grip and mouse.
- **Smoothing** — from snappy to buttery; higher values feel more human, lower values stay tight.
- **Strength scaling** — global intensity knob when you want full assist or a lighter touch.

**Toggles and hotkeys**
- **Master enable** — one key to arm or disarm assistance mid-match.
- **Profile cycling** — bind next/previous weapon profile for fast switches.
- **Overlay toggle** — show or hide the info HUD on demand.
- **Panic key** — instantly zeroes all output; nothing lingers.

**Information overlays**
- **Active profile readout** — always know which pattern is live.
- **Recoil compensation meter** — live visual of current pull strength.
- **Input state indicator** — confirms the script is reading your mouse and applying compensation.
- **Overlay placement and opacity** — position the HUD where it won't block your sightline.

**Behavior**
- **Activation mode** — hold-to-assist or always-on while armed.
- **Per-profile persistence** — settings save automatically and reload on launch.
- **Safe defaults** — conservative values out of the box; scale up as you dial in your feel.

Everything lives in the Nodarin config — edit, save, and the changes apply live. No restarts, no friction.

## FAQ

**Is this a gameplay utility?**
No. It does not read or modify game memory, inject code, or interact with the game process. It's a HID-level mouse companion: it moves your cursor based on your own input and the profile you select. Think of it as a configurable hand on your mouse, not a hook into the game.

**Will this get me banned?**
It operates outside the game client and doesn't touch game files or memory, so anti-gameplay utility has nothing of its own to detect. That said, no one can promise anything about how a given game or anti-gameplay utility vendor treats external input tools. You accept that risk when you use it. Use it responsibly.

**Does it work with any mouse?**
Yes. Because it drives input at the HID layer, it doesn't care about your mouse brand, its software, or whether you have macros enabled. If your OS sees your mouse, this can work alongside it.

**Do I need to configure every weapon?**
Not from scratch. Start from the included profiles, tune sensitivity and recoil compensation per weapon, and save your own presets. Calibration takes a few minutes per gun, then you're set.

**What do the overlays actually show?**
A lightweight on-screen readout of your active profile, current compensation values, and input state, so you always know what the script is doing without alt-tabbing. Toggle it off when you don't need it — it's information only, nothing is drawn over the game itself.

**Will it change how my mouse feels normally?**
No. Outside your configured profile and activation key, your mouse behaves exactly as it always has. Nothing runs in the background unless you turn it on.

**Does it replace my aim?**
Absolutely not. It assists with recoil compensation based on your settings and inputs. Your tracking, flicking, and decision-making are still entirely yours. It's a tool, not a crutch — and it won't turn a bad aim into a good one.

**How heavy is it on my system?**
Negligible. The script is lightweight by design: no rendering, no game hooks, no background polling loops eating CPU. If you can run the game, you won't notice this running beside it.

**Can I turn it off instantly?**
Yes. A single activation key toggles assistance on and off mid-match, and the overlay reflects state immediately. No menus, no delays.

**Does it work in every game?**
Any game that accepts standard mouse input on your OS will see the output. Recoil patterns and tuning differ per title, so expect to build profiles per game — the configuration system is built for exactly that.

**Is my config portable?**
Yes. Profiles are plain files you can back up, share, or move between machines. Your tuning stays yours.

**What if something feels off?**
Check your profile values first — most "it's not working" reports trace back to compensation set too high or low for that weapon, or the wrong profile active. The overlay tells you exactly which profile is live, so start there.

## Disclaimer

This build is a gameplay assistance tool for Rust — nothing more, nothing less. It's designed for players who want recoil compensation and information overlays without touching the underlying game. The script reads HID mouse input and applies recoil adjustment patterns to keep your shots on target, while on-screen overlays surface useful data during play. It does not modify game files, inject into game memory, or alter core gameplay systems. Expect tight, consistent recoil control and clean visual feedback — not a gameplay overhaul. Use it at your own risk and in line with the rules of whatever environment you play in; you are responsible for how and where you run it. The project is provided as-is, with no guarantees of fitness for any particular server or use case.