# DrMuck

Modding [Silica](https://store.steampowered.com/app/504900/Silica/) — a real-time strategy game blended with first-person shooter mechanics from Bohemia Interactive. Most of what's here is **server-side MelonLoader mods** for dedicated Silica servers, plus a handful of browser-based config tools.

Active server: **Prime Battalion | 24/7 | Mods** — Discord: <https://discord.gg/jRyrKkwDy7>

---

## Quick start — drop these onto your Silica server

| Package | What you get | Mods |
|--|--|--|
| **[Balance_Package](https://github.com/DrMuck/Si_AddOn_Packages/releases/latest)** | Recommended base layer for any custom server | Si_UnitBalance + Si_MapBalance + Si_StarterUnits |
| **[KoH_Package](https://github.com/DrMuck/Si_AddOn_Packages/releases/latest)** | Capture-the-hill game-mode layer with a player economy | Si_KingOfTheHill + sound library + admin/player manuals |
| **[SuperWeapon_Package](https://github.com/DrMuck/Si_AddOn_Packages/releases/latest)** | Two big-impact tactical tools | Si_CrabCannon + Si_HeavyTeleporter |
| **[Replay_Package](https://github.com/DrMuck/Si_AddOn_Packages/releases/latest)** | Record matches and render them as MP4 videos | Si_ReplayLogging + Silica-MapReplay |

All packages live on the **[Si_AddOn_Packages releases page](https://github.com/DrMuck/Si_AddOn_Packages/releases)**.

---

## Interactive web tools — no install, runs in your browser

| Tool | Use it for |
|--|--|
| **[Map Balance Tool](https://drmuck.github.io/Silica-MapBalanceTool/)** | Click-place HQs / resource patches per map, tag layouts by game mode, export ready-to-deploy spawn JSONs |
| **[Unit Balance Interactive](https://drmuck.github.io/Si_UnitBalance_Interactive/)** | Tune HP, cost, damage, range, speed, etc. side-by-side with vanilla; export a full `Si_UnitBalance_Config.json` |
| **[Starter Units Tool](https://drmuck.github.io/Si_StarterUnits/)** | Build per-faction starter unit lists + 4-way cross-spawn rules visually |

Each tool runs entirely client-side. Nothing uploads anywhere.

---

## Individual mods

### Game-mode layers
- **[Si_KingOfTheHill](https://github.com/DrMuck/Si_KingOfTheHill)** — capture-the-hill game mode (`/buy` economy, headhunter bounties, anti-snowball handicap). Ships with full admin + player chat-command manuals.
- **[Si_4way](https://github.com/DrMuck/Si_4way)** — 2v2 mode: Wildlife + Alien vs Sol + Centauri.

### Balance + spawns
- **[Silica-UnitBalance](https://github.com/DrMuck/Silica-UnitBalance)** — live unit / structure stat overrides (HP, cost, damage, range, FOW…) synced to clients via OverrideManager.
- **[Silica-MapBalance](https://github.com/DrMuck/Silica-MapBalance)** — per-map spawn / resource layouts, game-mode-aware layout picker.
- **[Si_StarterUnits](https://github.com/DrMuck/Si_StarterUnits)** — per-faction starter unit spawns at round start.

### Big-impact tactical
- **[Si_CrabCannon](https://github.com/DrMuck/Si_CrabCannon)** — Alien long-range ballistic super-weapon. Walk a Crab into the Nest area → arcs across the map. Optional Super Weapon mode adds per-team charges + aimable trajectory.
- **[Si_HeavyTeleporter](https://github.com/DrMuck/Si_HeavyTeleporter)** — Sol / Centauri vehicle teleport. `/st` calls a team vehicle parked at the Ultra Heavy Factory to your current position.

### Telemetry / replay
- **[Silica-ReplayLogging](https://github.com/DrMuck/Silica-ReplayLogging)** — server-side recorder of unit / building positions to compact binary `.srpl` files (~1 MB per 30-min round).
- **[Silica-MapReplay](https://github.com/DrMuck/Silica-MapReplay)** — Python rendering pipeline that turns `.srpl` + HL game log into a full-match MP4 video with kills, resources, achievements, chat.
- **[Silica-ModPerfMonitor](https://github.com/DrMuck/Silica-ModPerfMonitor)** — per-mod call timing for diagnosing performance regressions on a dedicated server.

### Misc
- **[Silica-UnitBalance_Client_HealthSync](https://github.com/DrMuck/Silica-UnitBalance_Client_HealthSync)** — client-side healthbar sync companion to Silica-UnitBalance (server overrides + client healthbars stay consistent).

---

## Stack

C# / netstandard2.1 / [MelonLoader](https://github.com/LavaGang/MelonLoader) for the mods, with [Silica Admin Mod](https://github.com/data-bomb/Silica) as the runtime dependency for chat commands. Browser tools are vanilla HTML/JS — no framework, no build step.

## License

GPL-3.0 across the modding repos (matches the wider Silica modding ecosystem).
