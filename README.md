# Bloxware [BETA] v1.1

Blox Fruits script for **LinusWare** on Linux. Runs in LinusWare's external Luau VM — no executor injection, everything goes through the `lw` API.

## Features

### Farming
- **Chest Cycle** — noclips and tweens (fly-through-walls) to the nearest unvisited chest, holds for the dwell window, moves to the next
- **Dwell (ms)** — how long to sit on a chest, default 800ms
- **Chest Range** — max search distance, 50–5000 studs
- **Revisit (s)** — seconds before a visited chest is eligible again, default 90s
- **Fly Speed** — tween speed between chests
- **Chest Filters** — Wooden / Silver / Gold / Diamond toggles (all off = scan everything)
- **Reset Visited** — clear visited + quarantined tables

Bugged chests get quarantined for 25s instead of stalling. Mid-flight disappearance skips straight to the next.

### Combat
- **Kill Nearby NPCs** — hovers above the nearest attackable NPC, faces down, spams M1 via `input`, tweens to the next on kill
- **Lvl filter** — checks `Model.Name`, `Humanoid.DisplayName`, `DisplayName` attribute, overhead text labels, and `Level`/`Lvl` attributes for `lvl` / `lv.` / `level`. Quest NPCs, dummies, talkables skipped
- **NPC Range** — max target distance, default 200 studs
- **Hover Height** — floats above the NPC out of their melee reach, default 10 studs
- **Fallback TakeDamage** — one-shot fallback if M1 hasn't killed after Max Hover
- **Max Hover (ms)** — time before fallback fires, default 3500ms
- **M1 Reach** — expands your limbs + equipped tool `Handle` for melee reach, default 12 studs
- **M1 CPS** — clicks per second, 5–30
- **Reach Transparency** — 0 = solid, 1 = invisible, default 0.9 (keeps reach from blocking view)
- **Reset Target** — re-pick the nearest Lvl NPC

### Utility
- **Infinite Jump** — re-applies upward velocity while airborne
- **Water Walk** — anchored 100×1×100 invisible pad at Y = −0.5, follows your X/Z
- **Manual NoClip** — walk through walls, gravity still applies
- **Anti-AFK** — mouse wiggle every N seconds, default 60s
- **Reset Character** — force respawn if stuck

### Server
- **TP to Sea 1 / 2 / 3** — teleport to Blox Fruits place IDs
- **Server Hop** — fetches public server list, teleports to a random non-full server
- **Auto Server Hop** + **Auto Hop (min)** — hop on an interval

### Info
- **Discord: sudo.pac** — copies to clipboard
- **GitHub: Aligamm** — copies + opens in browser
- **Site: b95e.xyz** — copies + opens in browser

## Install

1. Drop the script in your LinusWare `scripts` folder:

   ```bash
   SCRIPTS="$(dirname "$(readlink -f ~/.local/bin/lw)")/scripts"
   cp Bloxware.luau "$SCRIPTS/"
