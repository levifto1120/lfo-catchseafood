# lfo-catchseafood

Catch Seafood Sim utility - auto catch, perfect snap, creature ESP radar, and movement.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-catchseafood/main/catchseafood.lua"))()
```

## Features

- Catch tab: Auto Catch loop (nearest matching creature in `Workspace.Creatures`, optional Teleport to Target, Auto Equip Tongs, `BeginGrab` + timed `FinishGrab` taps against the client's `SnapTiming` window for Perfect Snap with 3 taps per catch), rarity filter for Common / Uncommon / Rare / Epic / Legendary / Mythic / Secret, Min Value input (plain numbers and `K` / `M` / `B`, using the game's 3x display value), Stay In Current Zone toggle (`Workspace.World.CreatureZones`), Max Target Distance and Catch Delay sliders, bag tracking through `GetBag` (`used` / `capacity`, pauses when full, resumes after storing), three-dot settings drawer
- ESP tab: Creature radar drawn with `Drawing` - boxes colored by `CaptureConfig.RarityColors`, names, coin values (3x), mutation labels (`WaterFishMutations`), distance in studs, tracers; filters for Min Rarity, Min Value, Max Distance, Only Mutated; per-element toggles (Boxes / Names / Values / Distance / Tracers); Box Thickness, Tracer Thickness and Label Size sliders
- Movement tab: Speed Boost + Speed slider (walk / swim speed override), Higher Jump + Jump Power slider, Fly + Fly Speed slider (WASD camera-relative, Space up, LeftControl down), Noclip, Infinite Jump - every toggle restores WalkSpeed, JumpPower, PlatformStand, anchoring and collisions on disable / unload
- Settings tab: Config Name, Saved Configs dropdown, Auto Load Config, Save / Load / Delete / Refresh, Unload Script
- Discord footer button (`dc.gg/levihub`) with copy-to-clipboard status
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: state carries over through `getgenv()`, a reload tears the previous run down first

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Settings -> Unload Script - unloads from the menu
