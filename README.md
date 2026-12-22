# lfo-catchseafood

Catch Seafood Sim cheat menu — built in the same lfo / WindUI style as `lfo-Roseige`.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-catchseafood/main/catchseafood.lua"))()
```

## Controls

- RightShift — show / hide the panel
- Top-right X — unloads the script
- Settings → Unload Script — unloads from the menu

## What it does

- Catch tab:
  - Auto Catch loop: finds the nearest matching creature in `Workspace.Creatures`, optionally moves you into grab range, equips Tongs, calls `BeginGrab`, and times every `FinishGrab` tap against the client's `SnapTiming` window (Perfect Snap = zero misses, 3 taps per catch).
  - Rarity filter for Common / Uncommon / Rare / Epic / Legendary / Mythic / Secret.
  - Max Target Distance and Catch Delay sliders.
  - Teleport to Target and Auto Equip Tongs toggles.
  - Pauses with a notice when your bag is full (`BoatHoldUsed >= BagCapacity`) and resumes once you store your catch.
  - Three-dot settings drawer under the master toggle.
- ESP tab:
  - Creature radar drawn with `Drawing`: boxes colored by the game's own `CaptureConfig.RarityColors`, names, coin values, mutation labels (WaterFishMutations), distance in studs and tracers.
  - Filters: minimum rarity, max distance, only-mutated, per-element toggles (boxes / names / values / distance / tracers).
  - Box thickness, tracer thickness and label size sliders.
- Settings tab:
  - Config Name input, Saved Configs dropdown, Save / Load / Delete / Refresh, Auto Load Config toggle.
  - Configs stored as JSON under `lfo_catchseafood/configs/`; auto-load target under `lfo_catchseafood/autoload.txt`.
  - Unload Script button, and top-right X unloads.
- Discord footer button (`dc.gg/levihub`) with copy-to-clipboard status.
- Mouse cursor is held free while the WindUI frame is visible and restored when closed.
- Reload-safe: state carries over through `getgenv()`, and a reload tears the previous run down first.

## Publish notes

- Source: `lfo-catchseafood.luau` (kept local, not in this repo)
- Build: Prometheus obfuscated with `--preset Roblox --LuaU` → `catchseafood.lua`
- Only the obfuscated build is published here.
