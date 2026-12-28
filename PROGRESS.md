# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-28** (the repository was created; the engine has not started).
Everything below is the project's own work; no game data is in this repository.

**Now:** milestone 1 (the own game engine, independent implementation in Rust) is
**not started** — 0%.  There is no code yet: the repository holds the README,
the legal notice, this board, `.recomp.json` and the shared
`AssetsImprovementPipelines/` directory.  The asset pipeline (milestone 2),
the decomposed and converted assets, the Lua logic and the port are ahead as
well: every milestone below is **not started**.

**Who works on it.**  All my computing resources are focused on the two
earlier games of the series — [vaskes/LOL](https://github.com/vaskes/LOL)
(*Lands of Lore: The Throne of Chaos*, 1994) and
[vaskes/LOL2](https://github.com/vaskes/LOL2) (*Lands of Lore: Guardians of
Destiny*, 1997) — so LOL3 is not being worked on right now.  **If you want to
contribute to LOL3, you are very welcome**: open an issue, pick a milestone or
a piece of one, send a pull request.

## The table

| # | Milestone | Status | Done | ETA | Confidence | What is left / basis |
|---|---|---|---|---|---|---|
| 1 | **Own game engine** (independent implementation in Rust) | **not started** | **0%** | — | — | The whole engine: the independent Rust implementation that runs the original data. No code yet |
| 2 | **Assets extraction and decomposition in the original file formats** | not started | 0% | — | — | All containers of the 1999 Windows release unpacked into per-asset files of the original formats |
| 3 | **Engine runs on the decomposed assets** (ours) | not started | 0% | — | — | The engine switched from the original containers to the decomposed tree, byte-identical output |
| 4 | **Assets conversion to modern file formats** | not started | 0% | — | — | PNG / WAV / JSON / Lua tree built from the decomposed assets |
| 4.1 | in-game music | not started | 0% | — | — | WAV, one file per track |
| 4.2 | in-game SFX | not started | 0% | — | — | WAV, one file per sound |
| 4.3 | actors' voice | not started | 0% | — | — | WAV, one file per line |
| 4.4 | graphics (GFX) | not started | 0% | — | — | PNG, indexed + palette |
| 4.5 | in-game animations | not started | 0% | — | — | PNG frame sequences + timing JSON |
| 5 | **Other game assets** — game logic (pseudo-assembler), static data (levels, …), savegames (JSON) | not started | 0% | — | — | Lua logic, JSON levels and savegames |
| 6 | **Engine runs on modern file formats** | not started | 0% | — | — | The engine consumes only the modern tree: not one original byte |
| 6.1 | the extra work for the GFX assets — depalettization | not started | 0% | — | — | Palette-free PNG graphics |
| 7 | **Assets improvement pipelines** | not started | 0% | — | — | Pipelines for the improved assets; the shared `AssetsImprovementPipelines/` directory is already mirrored here |
| 7.1 | improvement of the music, SFX and the original EN voice | not started | 0% | — | — | Restoration / mastering pipeline |
| 7.1.1 | neural voice regeneration for the official translations and the unofficial RUS, from the original voices of the ENG version | not started | 0% | — | — | Voice model, per-language dataset and sync |
| 7.2 | GFX upscale ×4 via SeedVR2 | not started | 0% | — | — | GPU bound; per-texture output and review |
| 8 | **Engine runs with GFX upscaled ×4** | not started | 0% | — | — | The engine consumes the x4 GFX tree |
| 9 | GFX improvement via neural networks (complete redrawing) | not started | 0% | — | — | Redrawn GFX for every texture, human review |
| 10 | in-game animations improvement via neural networks | not started | 0% | — | — | Per-frame GFX improvement, timing preserved |
| 11 | **Port to UE5.9 or other game engines** | not started | 0% | — | — | The engine and the data tree are the blueprint; the port is new work |

**Project overall: 0%** of the estimated workload — no milestone has started.

**Milestones 1–10 are the necessary minimum before the port to another engine
(11).**  That is the ordinary engineering order: skip at least one of them and
starting 11 makes no sense — it will be a failure by construction.

## How the numbers are made

* Nothing here is measured yet: the engine has not started, so there are no
  anchors and no dates.  When the work starts, the method is the same as in
  [vaskes/LOL2](https://github.com/vaskes/LOL2): **Done %** of milestone 1 is
  the weighted sum of the engine blocks, the gate is measured on the reference
  frame, and **Project overall** weights each milestone by its estimated effort
  in days.
