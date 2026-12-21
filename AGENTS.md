# AGENTS.md

## What this repo is

- Working directory of a live Paper 26.3 Vietnamese Survival SMP server, with tracked server/plugin configs, plugin jars, and custom Skript code. There is no build, lint, test suite, package manager, or CI.
- Main custom code: 25 `.sk` files in `plugins/Skript/scripts/`. Before editing them, read `plugins/Skript/scripts/CLAUDE.md` (module graph, shared function/variable map, conventions). `plugins/Skript/scripts/README.md` is the Vietnamese user manual (event schedule, prices, commands, permissions) and must stay in sync with behavior changes.

## Verification and runtime

- The only real validation is loading scripts on the Paper server with `/sk reload all` (in-game or console), or a restart via `start_the server.bat` (note the space; fixed 6 GB heap; port 25032). RCON is disabled, so there is no shell command to reload.
- Success line in console / `logs/latest.log`: `All scripts loaded without errors.` (currently 25 scripts; the success line also reports the structure count).
- Installed Skript is `plugins/Skript-2.16.2.jar`, although several script headers claim Skript 2.17.2+. All 24 pre-existing scripts loaded on 2.16.2 at last startup, and `hardwither.sk` still needs `/sk reload all` verification; keep syntax compatible with 2.16.2 unless deliberately upgrading the jar.
- Do not claim script changes are verified unless you reloaded/restarted and checked the log; otherwise explicitly say it still needs `/sk reload all`.
- Known startup noise (not caused by your edits): EssentialsX "unsupported server version" warning on Paper 26.3, SkQuery patternless/duplicate event-value messages, and update-available notices.
- Current known runtime issues from the last log: `plugins/TAB/config.yml` fails YAML parsing (`header-footer.default`), so TAB is disabled; the active sidebar is `/sb` from `scoreboard.sk` using SkBee FastBoard. Skript also warns that live `server.properties` has `pause-when-empty-seconds=300`, which can break timer/world scripts while paused — use `-1` for testing.

## Skript editing rules

- All 25 scripts share one global function namespace and are loaded together. `EventManager.sk` is the scheduler/state machine; event modules expose bare global functions (no `call` keyword) called by name. Grep every `*.sk` before renaming/removing a function or option.
- Season/weekly/event cycles key off `{em::day}` and `{@em-world}` (default `world` / `minecraft:overworld`) with an 8-day cycle (`mod(day, 8)`). See `plugins/Skript/scripts/CLAUDE.md` for module dependencies and per-module prefix rules.
- Indentation is syntax: match each file's existing style (event scripts use 4 spaces; the small standalone `Store.sk` / `Tutorial.sk` use tabs). Files are UTF-8 without BOM; preserve Vietnamese text, emoji, and `&` color codes when editing.
- Persistent state lives in global Skript variables (`{em::*}`, `{season::*}`, `{weekly::*}`, etc.), stored at runtime in ignored `plugins/Skript/variables.csv`. Per-player data is keyed by UUID; pending rewards are delivered in `on join`. Keep cleanup/reset logic in `on load`, `on unload`, and module cleanup functions. Do not call global functions from `on unload` (existing exception: `cuocdoi.sk` calls `cuocDoiStorePending` — leave it).
- Preserve `survival_events:*` persistent data tags/text, bossbar ids, custom item model names, GUI title options constants, and slot dispatch patterns. Values such as prices, drop rates, and schedules usually live in each script's `options:` block/functions — change them there and update `README.md` to match.
- Player-facing text is Vietnamese. Keep existing command names, permissions, and option names unchanged unless the task asks. Prefix new helpers by module (`em*`, `season*`, `weekly*`, `mystery*`, `vq*`, `cauca*`/`fish*`, `phamchat*`, `cuocDoi*`, `tiemnang*`, `thantai*`, `hardwither*`, `bounty*`, `quickRepair*`).

## Repo boundaries and config map

- Tracked: configs under `config/` and `plugins/**`, plugin jars `plugins/*.jar` (51), Skript scripts, `server.properties.example`, launch script. Ignored: `world/`, logs, caches, `server.jar`, `libraries/`, `server.properties`, player data, and most plugin databases.
- Intentional exception: `plugins/LuckPerms/luckperms-h2-v2.mv.db` is force-tracked in `.gitignore` as the permissions source of truth. Other `*.db` / `*.mv.db` files are runtime state.
- Live `server.properties` is untracked (`online-mode=false` for AuthMe, port 25032, `resource-pack=` blank); edit the tracked `server.properties.example` for shared settings, never commit live secrets/player data.
- Multiverse worlds in `plugins/Multiverse-Core/worlds.yml`: `world` (overworld used by event scripts), `spawn`, `arena` (VoidGen), `world_nether`, `world_the_end`. Current Paper stores world/dimension data under `world/` (gitignored).
- Main config ownership: EssentialsX/Vault economy, warps, kits, worth; shop prices/items in `plugins/EconomyShopGUI/{sections,shops}/`; crates in `plugins/ExcellentCrates/objects`; menus in `plugins/DeluxeMenus/gui_menus`; skills/jobs in `plugins/AuraSkills` and `plugins/Jobs`; login in `plugins/AuthMe`; protection in WorldGuard/WorldEdit/GriefPrevention/AdvancedPortals.
- `.server-template.json` is template provenance (`survival-26.3-vi`), not an exhaustive live plugin list; `.plugins.json` records Modrinth-installed additions (it can contain duplicates). Plugin jars are committed binaries — do not unpack/edit them.
- Custom resource pack: `resourcepack/` targets `pack_format` 97 (MC 26.3) with namespace `survival_events`; item definitions in `assets/survival_events/items/`, models in `models/item/`, textures in `textures/item/`. Precious metals use `survival_events:{mithril|adamantite|orichalcum}` (set by `phamchat.sk`); `resourcepack/mca.json` documents the item/model/texture mapping. Legacy `kimcuong_*`/`vang_*` assets were removed after the metal rework; old items still carrying those component models are stripped by `phamchatCleanLegacyModels` (`on join` + admin command `/donmodelcu`). `SMP-Textures-26.3.zip` is the packaged mirror of `resourcepack/` — keep both in sync when changing assets.
