# Portfolio

A collection of my personal and DigiPen Institute of Technology coursework projects.
Each project below lists the languages used, the libraries/frameworks, my main roles, and a short description.

---

## Personal Projects

### My Listening Dashboard

| | |
|---|---|
| **Folder** | `Personal_Project/Data_analysis_pyt/my-listening-dashboard` |
| **Language** | Python |
| **Libraries** | pandas (data wrangling), Streamlit (UI), Plotly (charts), pytest (testing) |
| **My Role** | Solo project — data pipeline, analysis, and UI |

**About the project**
A small pandas + Streamlit app that answers questions about my own listening habits, built from a Spotify *Extended streaming history* export I already had. Instead of a one-off notebook, the data wrangling lives in a tested `src/` package, the UI is a thin Streamlit layer on top of it, and a `Makefile` sets everything up in one command.

It answers:
- **What time of day do I listen the most?**
- **Which days do I listen the most?**
- **How has my listening shifted month to month?**
- **What do I replay most?** (tracks and artists)

Cleaning is centralised in `src/clean.py` (timezone conversion, dropping junk rows, de-duplication, blank name handling, derived columns), so `analysis.py`, `charts.py`, and `app.py` only ever see a clean, canonical frame. The app opens with a bundled anonymous sample dataset out of the box, and supports any export mapped onto the same `ts, track, artist, album, ms_played` schema.

---

### Probability Lab — "Exact Answer First, Simulation Second"

| | |
|---|---|
| **Folder** | `Personal_Project/Probability/probability-lab` |
| **Language** | Python |
| **Libraries** | NumPy (Monte-Carlo simulation), Streamlit (UI), Matplotlib (plots); SciPy and pytest appear only in the tests, to check my own formulas |
| **My Role** | Solo project — formulas, simulations, test suite, and the Streamlit app |

**About the project**
A Streamlit lab for the probability course, with one tab per topic (counting, Bayes' rule, the Binomial/Geometric/Poisson triple, continuous distributions, expectation and variance, and joint distributions). Every topic does the same thing twice: compute the answer from the formula, estimate the same quantity with a seeded NumPy simulation, then compare the two **in units of the simulation's own noise** — an estimate counts as agreeing only if it lands within 2 standard errors of the exact value, so each comparison reports the exact value, the estimate, the tolerance and the z-score rather than a vague "close enough".

The PMFs, PDFs, CDFs and quantiles are written from scratch, so `scipy` stays out of `src/` and only shows up in the tests, where the lab's own implementations are checked against `scipy.stats` to `1e-9`. Randomness enters through a single seeded module, so the app, the README and the tests all quote the same numbers.

Highlights:
- **Week 1, done exactly** — three dice give 216 outcomes you can enumerate, so `P(sum >= 17) = 1/54` is a count, not an estimate. Everything else follows this worksheet.
- **Bayes' rule three ways** — the formula, the lecture's "natural frequencies", and simulating 10,000 people; a rare disease keeps a positive test unimpressive.
- **The Poisson approximation, watched** — fixing `lambda = np` and growing `n` from 5 to 1,000 (the 1,000-component defects example) shows the Binomial law sliding onto the Poisson.
- **The trap** — `Y = X²` with a symmetric `X`: covariance and correlation are exactly zero, yet the two variables are completely dependent.

---

### Assembly Benchmark — "Can I Beat the Compiler?"

| | |
|---|---|
| **Folder** | `Personal_Project/Assembly_benchmark` |
| **Language** | x86-64 Assembly (MASM) + C++17 |
| **Libraries** | None — MSVC toolchain (`ml64.exe` assembler), C++ built with `/O2 /GL /arch:AVX2` |
| **My Role** | Solo project — hand-written x64 assembly, C++ reference implementations, benchmark harness, correctness tests |

**About the project**
After learning the basics of x64 assembly, I hand-wrote five functions in MASM — `strlen`, summing an array, counting set bits (popcount), reversing an array, and converting a 1080p RGBA image to grayscale — and raced them against the optimized C++ versions to work out *why* each one went the way it did.

Results (Release / x64, `/O2 /arch:AVX2`):

| Benchmark | Winner | By how much |
|---|---|---|
| `strlen` | asm | 1.64x |
| `sum` (1M int64) | C++ | 3.30x |
| `popcount` | tie | 1.08x |
| `reverse` | tie | 1.04x |
| `grayscale` (1080p RGBA) | asm | 4.17x |

The takeaway: for a simple loop over memory the compiler already emits the vector code you would write by hand (it auto-vectorized `sum` into AVX2 and won 3.3x), but for awkward data — interleaved bytes, widening multiplies, packing — the auto-vectorizer often gives up, which is where hand-written SSE2 (`pmaddwd`, shuffles, packs) paid off for the grayscale pass. The project also covers the Microsoft x64 calling convention, the C++/assembly boundary, `extern "C"` linkage, and a correctness test suite that checks the assembly output matches C++.

---

## School Projects

### GAM100 — CaveBound

| | |
|---|---|
| **Language** | C |
| **Libraries** | CProcessing (DigiPen's functional game-development library, built on NanoVG for 2D rendering and FMOD for audio) |
| **My Role** | Physics & map generation |

**About the game**
CaveBound is a 2D platformer in which the player explores a mysterious cave and switches between two unique characters on the fly to solve puzzles, defeat enemies, and escape traps. Each character has distinct abilities, making strategic switching the key to progressing through the levels. The game features platforming physics, collectables, enemy and boss encounters, bullets, and a leaderboard.

---

### GAM200 — OceanBound

| | |
|---|---|
| **Language** | C++17 |
| **Libraries** | Alpha Engine (DigiPen's Alpha Engine — provides `AEEngine`, `AEGraphics`, `AEInput`, `AEMath`, `AEAudio` powered by FMOD, and FreeType for font rendering) |
| **My Role** | Physics, map generation & special abilities |

**About the game**
OceanBound is a 2D platformer set in an underwater-themed world. The player navigates 10 hand-crafted levels using movement, jumping, crouching, rope-swinging, and lever mechanics while managing an oxygen meter in water zones. Traps and enemies add challenge, and three special abilities are available as power-ups:

- **Shield** — temporary invulnerability
- **Speed Boost** — increased movement speed
- **Oxygen Replenishment** — restores oxygen for water navigation

The game also includes a health system, respawns, and a leaderboard that logs player times.

---

### GAM250 — Taken (Echoes of Arena)

| | |
|---|---|
| **Language** | C++20 (EngineCore) / C++17 (Game) |
| **Libraries** | Custom `EngineCore` + OpenGL (GLFW, GLAD), GLM (math), ImGui + ImGuizmo (editor UI), FMOD (audio), Lua (scripting), FreeType (fonts), nlohmann JSON (serialization), stb_image (texture loading) |
| **My Role** | Graphics & UI menu page |

**About the game**
Taken is a 2D top-down labyrinth action game built on a custom Entity-Component-System (ECS) engine. The player explores procedurally generated rooms connected by doors, fighting enemies and solving puzzles to unlock new areas.

Core gameplay features:
- **Player abilities** — Burrow (dig through soft walls / go underground), Heal (restore HP), and Projectile (ranged attack). Abilities are also used as keys to open level-locked doors.
- **Enemies** — basic, ranged, burrow, heal, and boss variants, with AI behaviour driven by Lua scripts.
- **World systems** — procedural map generation, door/room transitions, puzzle objects (breakable walls, levers), dynamic lighting, and particle effects.
- **Editor tools** — a full ImGui-based editor with a Room Editor, UI Editor, prefab system, scene save/load to JSON, and undo/redo.

The game runs on a fixed-timestep simulation with separate variable-rate rendering, and ships with an installer build.

---

### GAM300 — Atelier3D (in development)

| | |
|---|---|
| **Folder** | `School_Project/gam300-Atelier3D` |
| **Duration** | Sep 2026 – present |
| **Team** | SayReal, team of 9 |
| **Language** | C++20 |
| **Libraries** | Custom 3D engine on OpenGL 3.3 (GLEW), EnTT (ECS), Dear ImGui (docking) + ImGuizmo, GLM, FMOD Core, Jolt Physics, Lua, nlohmann JSON, stb_image, OpenFBX; CMake and GoogleTest for build and tests |
| **My Role** | Graphics Champion and API Champion: 3D rendering pipeline, editor camera, performance overlay |
| **Download** | [Atelier3D-win64.zip](https://github.com/Woh-Kye-Le/portfolio/releases/download/atelier3d-v1/Atelier3D-win64.zip) (Windows 10/11, 64-bit) |

**About the project**
Atelier3D is a Scratch-inspired 3D programming and game-making environment for secondary school students. Instead of hiding what a program is doing, it makes execution visible: you build a 3D scene, attach visual blocks to objects, press Play, and the blocks that are running are highlighted while the scene reacts. The editor runs on a custom C++20 engine (object and scene system, runtime, editor and project system are our own; established libraries handle supporting work such as physics, audio and model loading).

What works today: creating a game from an empty world or a demo template, building scenes, object grouping and prefabs, importing assets and 3D models, block logic and Lua scripting, execution highlighting, stepping and breakpoints, rigid-body physics, undo/redo, Play mode and standalone game builds. The project is still being developed, so features and the downloadable build will change.

**What I built**
- **Rendering pipeline** — OpenGL 3.3 with built-in shapes and imported models, base colour and diffuse textures, Blinn-Phong lighting (1 directional light and up to 8 point lights), and separate editor and game cameras.
- **Scene viewing** — a fly camera for the editor viewport (right mouse + WASD, scroll to zoom).
- **Performance overlay** — on-screen FPS and entity count from the viewport toolbar.

**Download and run**
1. Download `Atelier3D-win64.zip` from the link above (or from the [Releases page](https://github.com/Woh-Kye-Le/portfolio/releases)).
2. Unzip it and keep the folder together (the editor needs the `assets/` and `templates/` folders and the DLLs next to it).
3. Run `AtelierEditor.exe`, choose **New Game** and pick a template.

**Build from source** (Windows, Visual Studio with the C++ workload and CMake 3.22+; the first configure needs internet for GoogleTest)

```powershell
# in "Developer PowerShell for VS"
cd School_Project\gam300-Atelier3D\apps\desktop
.\run.bat            # build Debug and open the editor
.\run.bat release    # the same with a Release build
```

The full project README, design documents and about 900 unit tests are in the project folder. The team's own repository is [L1nceLin/Atelier3D](https://github.com/L1nceLin/Atelier3D).

---

### CSD3131 — Seam Carving (Assignment 2)

| | |
|---|---|
| **Folder** | `School_Project/CSD3131-assignment2` |
| **Duration** | Oct – Nov 2026 |
| **Team** | Group of 6 |
| **Language** | C++17 |
| **Libraries** | None. Image reading and writing use the bundled single-header `stb_image` / `stb_image_write`; built with Visual Studio or CMake |
| **My Role** | Question 3: greedy seam finder, greedy-vs-DP analysis and compare mode; also the console menu, one-click build/clean scripts and the CMake target |

**About the project**
Content-aware image shrinking: the program finds the lowest-energy vertical (and horizontal) seams in an image and removes them, so a picture gets smaller without squashing what is in it. The seam finders are interchangeable, so the same pipeline runs with dynamic programming, a greedy finder or a graph-cut finder. The assignment was split across the team and I did question 3; the other finders were written by teammates.

![Seam carving comparison sheet: DP seams, greedy seams, seam difference, original, DP result, greedy result](docs/images/seam-carving-comparison.jpg)

**What I built**
- **Greedy seam finder** — takes the cheapest of the 3 reachable pixels in each row, so a seam costs O(width + height) time. Ties are broken straight, then left, then right, so runs repeat exactly.
- **Where greedy fails** — a hand-built grid traps greedy in a local minimum while brute force confirms dynamic programming finds a cheaper seam. This is backed by 12 checks (seams are connected, cost matches, target size reached).
- **Compare mode** — runs both finders on one image, writes a 2x3 sheet (DP seams, greedy seams, seam difference, original, DP result, greedy result) and prints PSNR and best-of-3 timings. Greedy's seam search is over 60x faster, yet a whole run is only about 2x faster, because the energy map is recomputed after every seam.
- **Tooling** — the console menu, one-click `build.bat` / `clean.bat` and a CMake target, so the team ran it in Visual Studio or CMake; the CMake build also passes its tests with g++ on Linux.

**Run it**
Open `SeamCarving.sln` in Visual Studio 2022, choose **Release | x64** and press F5, or double-click `bat\build.bat`. From the command line:

```text
SeamCarving.exe --compare input/astronaut.png 384 512
```

Results are written to `SeamCarving/output/`. The project's own [README](School_Project/CSD3131-assignment2/README.md) lists every option and output file.
