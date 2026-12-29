# Lands of Lore III — reverse engineering and a port for Linux and Windows

**An independent game engine in C++ for *Lands of Lore III* (Westwood Studios,
1999) and a data pipeline that turns your own copy of the CD into modern
assets — PNG, WAV, JSON and Lua — the same source runs them on Linux and
Windows.  The project is at the very start: the engine has not started yet,
the pipeline, the assets and the port are ahead.**

**A research and preservation project: no game data is in this repository, and
it is not a game distribution — bring your own copy of the game.**

## START HERE

**I want to play.**  There is nothing to run yet: the engine has not started
(milestone 1); the asset pipeline, the decomposed assets and the port are not
started either.  A build will appear as the milestones below land.  Until then
play the original from your own copy of the game.

**I want to develop.**  The repository is at the first milestone — the engine —
and it has not started.  The source tree and the guides — overview, building,
asset pipeline, gates, the graphics — will be added as the work lands.  Why the
engine is in C++, and how the Glide renderer decides it: [Why C++](docs/WHY-CPP.md).

**I want to contribute.**  All my computing resources are focused on
[vaskes/LOL](https://github.com/vaskes/LOL) and
[vaskes/LOL2](https://github.com/vaskes/LOL2) right now, so LOL3 waits for its
engine.  If you want to contribute to LOL3 — you are very welcome: open an
issue, take a milestone or a piece of one, send a pull request.

**The assets improvement pipelines are shared with [vaskes/LOL](https://github.com/vaskes/LOL) and [vaskes/LOL2](https://github.com/vaskes/LOL2).**
[AssetsImprovementPipelines/](AssetsImprovementPipelines/) is the same directory
in all three repositories — a GitHub Actions workflow mirrors a change from any
one of them to the other two.

**Bring your AI agent and a GPU.**  You can do virtually nothing without an
agent, and virtually nothing with the assets without a GPU — all the processes
and the pipelines require both.

## THE MILESTONES

What the project set out to do, what is done, and what is still ahead.

**Status, readiness in per cent and the estimate of when each milestone is ready: [PROGRESS.md](PROGRESS.md).**

| # | the milestone | status | progress |
|---|---|---|---|
| 1 | **Own game engine** (an independent implementation in C++) | not started | — |
| 2 | **Assets extraction and decomposition in the original file formats** | not started | — |
| 3 | **Engine runs on the decomposed assets** (ours) | not started | — |
| 4 | **Assets conversion to modern file formats** | not started | — |
| 4.1 | in-game music | not started | — |
| 4.2 | in-game SFX | not started | — |
| 4.3 | actors' voice | not started | — |
| 4.4 | graphics (GFX) | not started | — |
| 4.5 | in-game animations | not started | — |
| 5 | **Other game assets** — game logic (pseudo-assembler), static data (levels, …) and savegames (JSON) | not started | — |
| 6 | **Engine runs on modern file formats** | not started | — |
| 6.1 | the extra work for the GFX assets — depalettization | not started | — |
| 7 | **Assets improvement pipelines** | not started | — |
| 7.1 | improvement of the music, SFX and the original EN voice | not started | — |
| 7.1.1 | neural voice regeneration for the official translations and the unofficial RUS, from the original voices of the ENG version | not started | — |
| 7.2 | GFX upscale ×4 via SeedVR2 | not started | — |
| 8 | **Engine runs with GFX upscaled ×4** | not started | — |
| 9 | GFX improvement via neural networks (complete redrawing) | not started | — |
| 10 | in-game animations improvement via neural networks | not started | — |
| 11 | **Port to UE5.9 or other game engines** | not started | — |

The status model: **done** — 100%; **in progress** — the percentage where there is
an estimate; **not started**.

**Milestones 1–10 are the necessary minimum before the port to another engine (11).**
That is the ordinary engineering order: skip at least one of them and starting 11
makes no sense — it will be a failure by construction.

## THE GOAL

The primary goal of this project is to translate, recreate or regenerate the
original binary content of *Lands of Lore III* into modern file formats — PNG,
WAV, JSON, Lua and so on.  It is a proof of concept that the game is runnable
with **not one original byte** of the binary content of the game:

* all the graphics are PNG;
* all the sound effects and the music are WAV;
* all the internal logic of the game is translated from the pseudo-assembly of
  1999 into Lua.

**The secondary goal** is to make this repository ready for reimplementation on
other game engines.  The repository is meant for the researchers and the
developers who want to implement an improved version of the game on a modern
game engine.  The engine is to be the same source on **two platforms**:

* **Linux** — the test environment (tested on Ubuntu) and the only home of the
  data pipeline: the pack is made there once;
* **Windows x64** — the player, it consumes the finished data tree the Linux
  pipeline made.

The engine loads the converted assets and runs the game logic; stability is
not a goal — this is a research artifact, released as-is.  The maintainer
ships the releases and fixes build and release issues.

## THE CREDITS

1. **vaskes** — the human behind the project.

Nobody has worked on LOL3 yet: the code of the series so far lives in
[vaskes/LOL](https://github.com/vaskes/LOL) and
[vaskes/LOL2](https://github.com/vaskes/LOL2).  You can be the first.  The
shared pipelines of [AssetsImprovementPipelines/](AssetsImprovementPipelines/)
were made for those two repositories and are mirrored here as well.

## LEGAL NOTICE

No original game file, asset, code or bytecode is in this repository, and it
is not a game distribution: bring your own copy of the game.  The project's
own work is under the MIT License ([LICENSE](LICENSE)); if you reuse anything
from here, keep the copyright notice and link to this repository.  "Lands of
Lore" and "Lands of Lore III" are trademarks of Electronic Arts Inc.; this
project is not affiliated with, endorsed by or sponsored by Westwood Studios
or Electronic Arts.

The full legal notice is in [Legal notice](LEGAL.md).

GitHub stars are always welcome — stars are required for the Windows code
signing certificate application.
