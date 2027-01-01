<p align="center"><a href="#esp-radar">ESP & Radar</a> · <a href="#cooldown-rotation">Cooldown & Rotation</a> · <a href="#auto-loot">Auto Loot</a> · <a href="#config">Config</a> · <a href="#setup">Setup</a> · <a href="#tuning">Tuning</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">OSRS Hacks for PCs</h1>

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="osrs hacks for pcs esp cooldown auto download" height="56">
  </a>
</p>

<p align="center"><b>Sharp defaults, plain text config, and a documented failure list.</b></p>
<p align="center"><sub>External build · 2026 · Windows 10 / 11 · 64-bit</sub></p>

The first question about any OSRS panel is whether it changes the fight. The honest answer is that it changes the information you have and the consistency of your input, and nothing else. Tuned on a 60 Hz panel, where a single dropped frame is a lost duel. This build is documented around that boundary instead of around a promise.

> **What this is:** an external panel for **OSRS** — sharp defaults, plain text config, and a documented failure list. It manages tools for a copy you already own; it does not download or supply the game.

| | |
|---|---|
| Product | OSRS Hacks for PCs |
| Type | External panel |
| Game | OSRS |
| Platform | Windows 10 / 11, 64-bit |
| Config | Plain text, `config/panel.ini` |
| Status | Concept build |

---

<a id="esp-radar"></a>
## ESP & Radar

- Visibility state — visible, occluded, last known
- Per-element toggles for every marker
- Refresh rate limiter so the overlay does not cost frames
- Snap lines from screen centre
- Name labels with team and enemy separation
- Player boxes with health and armour bars
- Off-screen direction arrows for nearby threats

Draw distance is capped by default. An overlay that renders the whole map costs frames and teaches you nothing you could act on.

---

<a id="cooldown-rotation"></a>
## Cooldown & Rotation

- Group buff coverage check before a pull
- Rotation hint that follows the current resource state
- Resource tracker with a threshold alert
- Inventory value summary for the session
- Ability cooldown readout per skill slot
- Enemy cast bar warnings for interrupt windows
- Path marker set with a single key
- Combat log filter that hides everything except misses

Cooldown tracking is a memory aid, nothing more. It reads what the interface already shows and puts it in one place instead of six.

---

<a id="auto-loot"></a>
## Auto Loot

- Refresh path for the closest unclaimed node
- Respawn timer per node type
- Auto-collect radius with a per-item exclusion list
- Node markers filtered by item tier
- Drop pool preview per zone before committing
- Rarity legend that follows your own loot table

Respawn times come from observed pickups in the current session, not from a static table.

---

<a id="config"></a>
## ⚙️ Config reference

`config/panel.ini` holds 12 keys. Everything else derives from them.

| Key | Type | Meaning |
|---|---|---|
| hitbox | head / chest / nearest | Priority when several parts are visible |
| save_on_exit | 0 / 1 | Write the active profile when the panel closes |
| log_level | quiet / normal / debug | How much reaches logs/session.log |
| profile | name | Selects a file from config/profiles/ |
| trigger_delay | 0–250 ms | Delay before the trigger fires |
| overlay_hz | 30–144 | Overlay refresh cap, independent of the game |
| vis_check | 0 / 1 | Refuse engagement on occluded targets |
| fov_px | 10–400 | Engagement radius in pixels |
| smooth_ms | 5–200 | Travel time from trigger to target |
| cooldown_alert | 0 / 1 | Cue when an ability is ready |
| loot_radius | 1–40 | Auto-loot search radius |
| path_key | binding | Drops a path marker at the cursor |

The config is deliberately small. Every key left out of it is a key that cannot be misconfigured, and the defaults for those are compiled in.

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the orange Download button at the top of this page
2. Extract outside Program Files — the panel writes its own config
3. Right-click Panel.exe -> Run as Administrator
4. Start OSRS and load into a practice, offline or private session
5. Press the menu key, enable one module, save the profile
6. Raise one value per session until it stops feeling wrong
```

**Three notes worth reading before step 1:**

- **Match the display scaling.** A 1440p panel on a 125 % desktop places the FOV ring off centre.
- **Keep a copy of the default profile.** Ten minutes of tuning is easier to undo with a file than with a slider.
- **Not into Program Files.** Windows protects that directory and the panel needs write access beside itself for `config/` and `logs/`.

---

<a id="tuning"></a>
## 🎛️ Tuning order

The order below is not cosmetic. Do them out of sequence and every later value is tuned against a wrong baseline.

| Step | Setting | Why it comes here |
|---|---|---|
| 1 | Display and DPI | Nothing below is measurable until the overlay lands where it should |
| 2 | FOV radius | Wide FOV hides bad smoothing |
| 3 | Smoothing | This is the value people actually feel |
| 4 | Hitbox priority | Only matters after the radius is correct |
| 5 | Overlay elements | Cosmetic, so it comes after the behaviour |
| 6 | Log level | Only useful once the setup is stable |

Most people start at step 5 and wonder why nothing feels consistent.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Overlay offset on one monitor | Display scaling mismatch | Set dpi_scale to the given value |
| Overlay flickers | Two overlays fighting for topmost | Disable one of them |
| Game crashes on launch | Overlay conflict with another tool | Close capture software, retest |
| Nothing applies in game | Version mismatch after a patch | Check the build note, update the panel |
| Two instances share one profile | Same config path | Copy the folder per instance |
| Overlay invisible | Started after the game window | Start the panel first |
| Panel does not open | No elevation | Run as Administrator |
| Panel closes itself | Crash on a missing config key | Restore the default profile |

---

<a id="faq"></a>
## ❓ FAQ

**Is the log safe to share?**
It records timestamps, module states and config values. It does not record your account name or anything from chat.

**How do I remove it completely?**
Close the panel, delete the folder. If you copied a profile elsewhere, delete that too.

**Can I run it on a second account?**
Yes, and you should use a separate profile per account so tuning does not leak between them.

**Does it work in windowed mode?**
Yes. Borderless is recommended; exclusive fullscreen is the case that breaks overlays.

**Can I use a controller?**
Keybinds assume a keyboard and mouse. Binding modules to a controller requires a mapping layer.

**Is there a mobile version?**
No. The panel draws over a desktop window and assumes a mouse for input.

**What does this build actually change?**
Your information and the consistency of your input. It does not change the game, the install or any file inside it.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

**Core terms — the ones people type first**
osrs hacks, osrs hack, osrs cheats, osrs cheat, osrs hacks pc, osrs cheats pc, osrs hacks for pcs, osrs cheats for pcs, osrs hacks for pc, osrs cheats for pc, osrs hack download, osrs cheat download, osrs hacks 2026, osrs cheat 2026, osrs hack tool, osrs cheat tool

**Aimbot — its own search stream**
osrs aimbot, osrs aim assist, osrs silent aim, osrs aimbot download, osrs aimbot settings, osrs aimbot fov, osrs aimbot smooth, osrs aimbot config, osrs aim lock, osrs aimbot pc, osrs aimbot 2026, osrs aimbot hitbox

**ESP and wallhack — second largest**
osrs esp, osrs wallhack, osrs esp download, osrs box esp, osrs skeleton esp, osrs player esp, osrs radar hack, osrs see through walls, osrs esp settings, osrs esp distance, osrs chams, osrs glow esp

**Problem intent — highest conversion**
osrs hacks not working, osrs hack not working after update, osrs hack crash, osrs hack wont inject, osrs hack not loading, osrs hack error, osrs hack antivirus, osrs hack black screen, osrs overlay not showing, osrs hack after patch

**Question intent**
are osrs hacks safe, can you get banned for osrs hacks, do osrs hacks work, is there a osrs aimbot, best osrs hacks, osrs hacks reddit, osrs cheat review, osrs hack legit, is osrs hack worth it

**Long tail — almost no competition**
osrs hacks after update 2026, osrs hacks on new pc, osrs hacks second account, osrs hacks without admin, osrs hack folder location, osrs hacks uninstall, osrs hacks low end pc, osrs hacks 60 fps, osrs hack config file, osrs hacks two monitors

**Download intent**
how to get osrs hacks, how to install osrs hacks, osrs hacks download, osrs hack loader, osrs hack injector, where to download osrs hacks, osrs hacks no key, osrs cheat loader 2026

**Format searches**
osrs trainer, osrs trainer pc, osrs mod menu, osrs cheat menu, osrs external cheat, osrs private cheat, osrs cheat panel, osrs overlay hack, osrs cheat program

**Loot and inventory**
osrs loot filter, osrs auto loot, osrs inventory hack, osrs item highlight, osrs stash search, osrs loot radar, osrs resource hack

**Platform**
osrs hacks windows 10, osrs hacks windows 11, osrs cheats windows 11, osrs hack pc download, osrs cheat pc download, osrs hacks 64 bit, osrs cheat 64 bit, osrs hacks exe, osrs cheat folder

---

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="osrs hacks esp cooldown auto config download" height="56">
  </a>
</p>

<p align="center"><sub>OSRS · 2026 · <code>osrs-hacks-for-pcs</code></sub></p>
