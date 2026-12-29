# Why C++ — the engine language and the Glide renderer

[Back to README](../README.md)

**Short answer: unlike *Lands of Lore II*, whose renderer is 1997 software
rasterization, *Lands of Lore III* (1999) renders through hardware 3D — the
3dfx Glide API and the other hardware render paths of the release.  A port of
that has to sit at the level of the renderer's API calls, and C++ is the
language those calls are written in: the port keeps them native instead of
translating every one across a foreign-function bridge.**

## The difference from LOL2

* **LOL2 (1997)** — a software renderer: 640x400 palette arithmetic in the CPU.
  The port layer reimplements that math and blits the finished frame into
  Ebitengine, so the language is free to be Go (see
  [LOL2: Why Go](https://github.com/vaskes/LOL2/blob/main/docs/WHY-GO.md)).
* **LOL3 (1999)** — hardware 3D: the game issues calls into Glide (3dfx) and
  the other hardware rendering interfaces of the release.  Textures, mipmaps,
  alpha and blending, the rasterizer state and direct framebuffer access all
  come through that API — the renderer is not a loop in the game, it is a
  client of the graphics driver.

## The port catches Glide calls and translates them

The port's renderer is a shim: the same entry points, the same calling
convention, the same structs and handle semantics as the original API, with
the bodies mapped onto a modern GPU backend.  This is not "reimplement a
renderer in another language" — it is "forward every call faithfully",
including the awkward ones: LFB regions, texture memory management, blend and
combine state, gamma, buffer swap.

A non-C++ engine makes that a permanent binding layer: `extern "C"` wrappers
or FFI on every call, duplicated struct layouts and calling conventions, manual
pointer lifetimes, and debugging through two languages when a single pixel is
off.  In C++ the shim is the same language as the engine and as the API itself:
include the headers, implement the functions, catch the calls.  One ABI, one
debugger, no bridge.

## The series

LOL1 is C++ as well; LOL3 in C++ keeps the first and the third game on the same
language and toolchain.  LOL2 stays in Go because its software renderer makes
the language irrelevant to the picture — the opposite of the situation here.

## Status

Milestone 1 (the engine) has not started — the repository has no code yet;
this note records the language decision before the work begins.
