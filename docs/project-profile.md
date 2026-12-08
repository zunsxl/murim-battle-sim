# Project Profile

Single technical source of truth for *Murim Battle Simulator* across all agent profiles (`agents/product-manager.md`, `agents/software-architect.md`, `agents/designer.md`, `agents/implementer.md`, `agents/technical-artist.md`, `agents/orchestrator.md`, and `agents/art-reviewer.md`). Override machine-local binary install paths and API keys in `.env.local` (copy from `.env.local.example`; never commit `.env.local`).

---

## 1. Engine, Language & Environment

| Setting | Value |
| :--- | :--- |
| **Game Engine** | Unreal Engine 5.x (pin exact release in `MurimBattleSimulator.uproject` `EngineAssociation` and override local install path in `.env.local`) |
| **Primary Languages** | C++20 (Core & Runtime) + UE5 Blueprints / DataAssets (AnimBP, GAS Abilities/Effects, Niagara/VFX data) + Python 3.11+ (UE5 Editor API, Blender `bpy`, Nano Banana / Tripo3D CLI wrappers, linting) |
| **Required UE5 Plugins** | `PythonScriptPlugin`, `EditorScriptingUtilities`, `GameplayAbilities` (GAS), `EnhancedInput`, `ChaosEditor` / `GeometryCollectionPlugin`, `ChaosCloth`, `Niagara`, `IKRig`, `ControlRig`, `AutomationDriver` / `FunctionalTestingEditor` |
| **Dev OS & Shell** | Windows 11 · PowerShell 7 (`pwsh`) + Git Bash (for `tools/verify-all.sh`) |
| **Local Hardware Baseline** | Windows 11 desktop with NVIDIA RTX 5080 (16 GB VRAM) for local rendering, Chaos/Lumen/Nanite verification, and optional local AI tooling |
| **Agent CLI & Parallelism** | Antigravity CLI (`agy`) using isolated Git worktrees (`vX.Y.Z-impl-ARCH-NNN`, folder `../mbs-ARCH-NNN`) |
| **Version Control & LFS** | Git + Git LFS tracking `*.uasset`, `*.umap`, `*.fbx`, `*.glb`, `*.blend`, `*.png`, `*.exr`, `*.tga`, `*.wav` |
| **Project Version Files** | `VERSION` (root semver string) and `Config/DefaultGame.ini` (`ProjectVersion=`) |

### Local Tool Paths & Cloud API Keys (Override via `.env.local` — never commit `.env.local`)
- `UE_ROOT`: Local Unreal Engine 5 install root (e.g., `C:\Program Files\Epic Games\UE_5.6`)
- `UE_EDITOR_CMD`: `%UE_ROOT%\Engine\Binaries\Win64\UnrealEditor-Cmd.exe`
- `UE_UAT`: `%UE_ROOT%\Engine\Build\BatchFiles\RunUAT.bat`
- `BLENDER_BIN`: Local Blender executable (e.g., `C:\Program Files\Blender Foundation\Blender 4.3\blender.exe`)
- `GAEA_SWARM`: *(Optional)* Local Gaea 2 executable if used for distant vista backdrops only
- `PYTHON_VENV`: `.venv\Scripts\python.exe` (project tooling venv for 2D/3D API wrappers, PBR packing, linting, and quality gates)
- `GEMINI_API_KEY`: Gemini API key for headless **Nano Banana** 2D concept/turnaround/mask generation (or Antigravity `image-generator` when run interactively)
- `TRIPO_API_KEY`: **Tripo3D API** key (primary cloud multi-view Image-to-3D & auto-rigging provider)

### Build Targets & Dev Hooks
- **`DevelopmentEditor`:** Local builds, headless Blender/Tripo staging scripts, and headless UE5 Python asset-import / Chaos-fracture / IK-retarget commandlets.
- **`Test`:** Packaged build used exclusively by automated `PT-N` playtests. Enables dev automation hooks (seed forcing, deterministic arena/camera placement, combat state/cooldown/boss-phase overrides, Chaos fracture triggers, telemetry dumps, input injection).
- **`Shipping`:** Production build. All dev controls, cheats, automation consoles, and verbose debug logs **must** compile out via `#if !UE_BUILD_SHIPPING`.

---

## 2. Repository & Module Layout

```text
<REPO_ROOT>/
├── MurimBattleSimulator.uproject
├── VERSION
├── .env.local.example           # Template for local tool paths & API keys (never commit .env.local)
├── Config/                      # DefaultEngine.ini, DefaultGame.ini, DefaultInput.ini, DefaultGameplayTags.ini
├── Source/
│   ├── MurimCore/               # Pure headless C++20 combat rules, qi/damage math, cooldowns & boss state machines (Core module ONLY; NO CoreUObject/Engine/UMG/Slate/Audio/UnrealEd)
│   ├── MurimGame/               # UE5 Actors, GAS Abilities/Effects, Enhanced Input, Flight/Movement, Chaos Destruction hooks, Niagara/VFX hooks, UI, Test-build dev hooks
│   └── MurimEditor/             # Editor-only C++ utilities (stripped from Test & Shipping builds)
├── ArtSource/                   # Raw 2D/3D source assets & manifests (never packaged directly)
│   ├── ART_README.md            # Asset inventory, provenance (AI prompt/provider/seed or Fab/Mixamo license) & commercial manifest
│   ├── Concepts_2D/             # Nano Banana concepts, 4-view A-pose turnarounds, Daoist arrays, ink flipbooks, impact-frame masks, HUD icons, fonts
│   ├── Raw3D/                   # Unprocessed Tripo3D (.glb/.fbx) outputs & licensed Fab/Quixel/Mixamo raw packs prior to Blender cleanup
│   └── Animations_Raw/          # Raw Mixamo / licensed Fab / AI-motion source FBX clips prior to canonical UE5 IK retargeting
├── Staging/                     # Deterministic pre-import outputs (.fbx static/skeletal/anim, packed _ORM, cleaned 2D masks) validated by LINT-ART-*
├── Content/                     # Imported UE5 assets (strictly generated/imported via headless pipelines)
│   ├── Core/                    # Master Materials (M_), Material Functions (MF_), Post-Process (PP_), Parameter Collections (MPC_)
│   ├── Data/                    # Versioned JSON/CSV tunables (schemaVersion integer required, <= 64 KiB) + UE DataAssets (DA_)
│   ├── Characters/              # Canonical IKRig/Skeleton (IKR_, RTG_), Cultivator & Boss Skeletal Meshes (SK_), AnimBPs (ABP_), Montages (AM_), Chaos Cloth
│   ├── Weapons/                 # Detached socketed weapons & flying swords (SM_)
│   ├── Arenas/                  # Bounded battle arenas, watertight destructible kits (SM_), Chaos Geometry Collections (GC_), Nanite backdrops
│   ├── VFX/                     # Niagara Systems (NS_), custom VFX meshes (SM_VFX_), Daoist array & impact-frame textures/materials
│   ├── UI/                      # Combat HUD Widgets (WBP_), Boss bars, Reticles, Icons, Fonts
│   ├── Gameplay/                # GAS Blueprints (GA_, GE_), Combat Actors (BP_)
│   └── Maps/                    # Bounded persistent Arena levels + optional isolated lighting/art Sublevels (NO WorldPartition streaming required)
├── tools/
│   ├── verify-all.sh            # SHA-stamped focused & full verification wrapper
│   ├── art/                     # Nano Banana CLI wrapper, Tripo3D multi-view/auto-rig CLI wrapper, PBR _ORM packer, mask cleaner, LINT-ART-* validator
│   ├── dcc/                     # Headless Blender (bpy) scripts: retopo, PBR bake, multi-material slot assignment, socket empties, watertight remesh, UCX collision, VFX meshes
│   └── ue_import/               # Headless UnrealEditor-Cmd Python scripts: FBX/texture import, Material Instance wiring, IK Retargeting, Chaos GC_ fracture generation
├── quality-gates/
│   └── run_gates.py             # Deterministic spec, architecture, security, code, and art gates
├── tests/
│   ├── core/                    # Fast headless Core C++ unit tests (T-CORE-*)
│   ├── engine/                  # UE5 Automation / Functional tests (T-ENG-*)
│   └── playtest/                # Packaged Test-build scripted playtests (PT-*) & baselines/
└── docs/
    ├── project-profile.md       # This file
    ├── decisions.md             # Owner approvals, standing rules, art sourcing & pipeline decisions
    ├── vision.md                # Player-facing game vision
    ├── scope.md                 # Release roadmap
    ├── art-direction.md         # Locked visual bible (Semi-Realistic 3D CG Donghua / PBR)
    ├── references/vX.Y.Z/       # Designer A/B/C look-dev mockups (NEVER shipped)
    └── specs/
        ├── vX.Y.Z.md                # PM product spec, ART-XXX inventory & Designer look lock
        └── vX.Y.Z-technical-spec.md # Software Architect technical, pipeline & execution spec (same vX.Y.Z-spec branch/PR)
```

---

## 3. Art Generation Pipelines & Role Split (`PROC-003`)

All production art follows deterministic, scriptable pipelines from `ArtSource/` → `Staging/` (validated by `LINT-ART-*` / `art-quality`) → `Content/` (headless `UnrealEditor-Cmd` batch import).

### A. 2D Concepts, Turnarounds, VFX Masks & UI (`Designer`)
- **Tooling:** **Nano Banana** (via Antigravity `image-generator` or headless Gemini API wrapper in `tools/art/` using `GEMINI_API_KEY`) + deterministic Python/Pillow post-processing (background removal, clean alpha, linear grayscale mask extraction, power-of-two sizing).
- **Outputs (`ArtSource/Concepts_2D/`):**
  - Look-dev A/B/C mockups (`docs/references/vX.Y.Z/` — never shipped).
  - Consistent **4-view orthographic A-pose character/boss turnarounds** (Front, Back, Left, Right; neutral lighting; **weapons omitted** so swords never fuse into hands).
  - High-contrast 2D **Daoist Bagua / formation arrays**, **ink-brush flipbooks**, **black-and-white impact-frame masks**, and **combat HUD icons** (`T_UI_*`, `T_VFX_*`).

### B. Humanoid Cultivator Characters (`Designer` → `Technical Artist`)
- **Flow:** Nano Banana 4-view A-pose turnaround (`Designer`) → **Tripo3D API** `multiview_to_model` + `animate_rig` (`tools/art/tripo_gen.py`) → `ArtSource/Raw3D/` → headless **Blender `bpy`** cleanup (`tools/dcc/`: decimate/quad-retopo within triangle budget, multi-material slot assignment e.g. Skin/Hair/Cloth/Metal, PBR normal + `_ORM` channel baking from high-poly AI texture, hand/back weapon socket empties, A-pose orientation Z-up X-forward) → `Staging/` (`SK_*.fbx`) → headless **UE5 import** + canonical `IKR_MurimHumanoid` / `RTG_` retargeting + **UE5 Chaos Cloth** / `AnimDynamics` for flowing robe hems, sleeves, and hair.
- **Weapons (`SM_`):** Always generated and staged separately (Nano Banana concept → Tripo3D or Blender `bpy` → `SM_*.fbx`) and attached via skeletal sockets so blades stay crisp and detachable for flying-sword attacks.

### C. Tiered Mythical Bosses & Creatures (`Designer` → `Technical Artist`)
- **Humanoid Bosses & Floating Qi/Stone Constructs:** Follow the Nano Banana → Tripo3D → Blender `bpy` cleanup pipeline (auto-rigged bipeds or rigid-bone hierarchies for floating stone/qi constructs).
- **Complex Winged / Quadruped / Serpentine Mythical Beasts** (e.g., Eastern Dragon, Spirit Beast): Either (1) Nano Banana → Tripo3D + Tripo/Blender Rigify creature rig + UE5 Control Rig procedural spine/wing/tail motion, **or** (2) commercially licensed Fab rigged beast skeletons retextured/reskinned via our PBR pipeline (`ART_README.md` provenance required).

### D. Rigging, Cloth & Aerial Combat Animation (`Technical Artist`)
- **Canonical Skeleton:** All playable cultivators, companions, and humanoid bosses retarget onto a single shared UE5 humanoid skeleton & `IKRig` (`IKR_MurimHumanoid`).
- **Motion Library:** Retarget Mixamo and commercially licensed Fab martial-arts/flight animation packs (plus optional AI text/video-to-motion for bespoke moves) via headless UE5 IK Retargeter scripts into `A_` / `AM_` assets.
- **Procedural Aerial Layer:** UE5 Animation Blueprints (`ABP_`) layer velocity-driven **flight banking/pitch**, **upper-body AimOffsets** (casting arrays/beams while flying in any direction), **AnimMontage** upper-body/full-body slots for GAS abilities, and **Chaos Cloth / AnimDynamics** for flowing robes and hair.

### E. Bounded Destructible Arenas & Environments (`Technical Artist`)
- **Arena Model:** Bounded, high-verticality battle arenas (no WorldPartition streaming required) for predictable 60 FPS budgets during large-scale destruction and repeatable `PT-N` captures.
- **Chaos Destruction Flow:** Destructible pillars, cliffs, arches, and sect structures are authored via Blender `bpy` / Tripo3D / Quixel Megascans as **strictly watertight, closed-manifold** static meshes (`SM_*.fbx`) with interior fracture material slots, then converted via headless UE5 Editor Python scripts into **Chaos Geometry Collections (`GC_`)** with uniform/clustered Voronoi fracturing, strain thresholds, and **debris auto-fade / pooling** to stay inside the frame-time budget. Distant mountain vistas use Nanite static meshes (Gaea 2 optional for distant backdrop heightmaps only).

### F. Combat VFX, Shaders & Impact Frames (`Designer` 2D → `Technical Artist` UE5)
- **VFX Pipeline:** `Designer` supplies clean 2D Daoist arrays, ink strokes, flipbooks, and impact-frame masks; `Technical Artist` builds custom Blender VFX meshes (`SM_VFX_*` ribbons, barrier domes, shockwave rings), **UE5 Niagara Systems (`NS_`)** exposing exact `Part 2: Code ↔ Tech-Art` user parameters (beam origin/target, charge ratio, qi color, debris/dust burst), qi-barrier fresnel/hex/lotus materials, and **UE5 Post-Process Materials (`PP_`)** for radial flight speed lines and 1–3 frame black-and-white ink-wash impact frames.

---

## 4. Asset Naming & Staging Invariants

- **Unreal Naming Prefixes:**
  - Textures & Materials: `T_` (textures), `M_` (Master Materials), `MI_` (Material Instances), `MF_` (Material Functions), `MPC_` (Material Parameter Collections), `PP_` (Post-Process Materials).
  - Meshes & Destruction: `SM_` (Static Meshes), `SK_` (Skeletal Meshes), `GC_` (Chaos Geometry Collections), `UCX_` / `UBX_` / `UCP_` / `USP_` (UE5 collision hulls bundled in static mesh FBX exports).
  - Animation & Rigging: `A_` (Animation Sequences), `AM_` (Anim Montages), `ABP_` (Animation Blueprints), `IKR_` (IK Rigs), `RTG_` (IK Retargeters), `CR_` (Control Rigs).
  - Gameplay, VFX & UI: `NS_` (Niagara Systems), `GA_` (GAS Gameplay Abilities), `GE_` (GAS Gameplay Effects), `BP_` (Blueprints), `DA_` (Data Assets), `WBP_` (UMG Widget Blueprints).
- **Texture Suffixes:** `_D` (albedo/diffuse, sRGB), `_N` (tangent-space normal map, `Normalmap` compression, sRGB off), `_ORM` (AO / Roughness / Metallic, `Masks` compression, sRGB off), `_E` (emissive mask, sRGB), `_M` (linear grayscale VFX/array/impact mask, `Grayscale`/`Masks`, sRGB off).
- **FBX & Texture Invariants:** Z-up, X-forward, centimeters (`UnitScaleFactor = 1.0`), binary FBX 7.4+, triangulated, UV0 inside `[0, 1]`, bottom-center pivot unless contracted otherwise; `SK_` characters may use multiple contracted material slots (e.g. Skin, Hair, Cloth, Metal) when declared in the technical spec; Chaos-destructible `SM_` meshes must be closed/watertight manifold geometry; power-of-two PNGs for mipmapped World/Character/Effects textures (UI/no-mip sprites may be non-POT), max size `<= 8192`.

---

## 5. Reference Hardware & Performance Baseline

- **Reference Target (`PROC-005`):** Windows 11 desktop at **1920×1080 (1080p) @ 60 FPS** (16.6 ms total frame budget), even during active Chaos pillar fracturing, simultaneous Niagara beam barrages, and Chaos Cloth simulation.
- **Automated Playtest Execution (`PROC-002`):** `PT-N` (`Assert`, `Measure`, `Capture`) tests execute strictly against a packaged `Test` Win64 build using dev automation hooks (compiled out of `Shipping` via `#if !UE_BUILD_SHIPPING`). The owner may optionally launch builds for qualitative combat-feel feedback, which enters the workflow as new spec/tuning decisions.
- **Exclusive Hardware Verification:** Headless `core` and `art` checks run concurrently across worktrees; GPU-bound `engine` and `playtest` (`Measure` / `Capture`) suites must serialize one worktree at a time per the spec's Execution Plan.

---

## 6. Verification Suites & Quality Gates

- **Focused & Full Suites:** `bash tools/verify-all.sh --suite <name> [--filter <expr>]`
  - `core`: Fast headless `MurimCore` C++ tests (`T-CORE-*`).
  - `engine`: Unreal Automation / Functional tests (`T-ENG-*`).
  - `art`: Staging lint (`LINT-ART-*`, including Tripo/Blender cleanup, watertight Chaos check, and UE import validation).
  - `playtest`: Packaged `Test` build `PT-N` (`Assert` / `Measure` / `Capture`).
  - `all`: Full sequential verification across all suites.
- **Deterministic Quality Gates (`quality-gates/run_gates.py`):**
  - Product Spec & Art Inventory: `python quality-gates/run_gates.py product-spec art-inventory --spec docs/specs/vX.Y.Z.md`
  - Technical Spec & Security: `python quality-gates/run_gates.py requirements-architecture security-privacy --spec docs/specs/vX.Y.Z-technical-spec.md`
  - Source/Staging Art: `python quality-gates/run_gates.py art-quality --spec docs/specs/vX.Y.Z-technical-spec.md [--require-imported]`
  - Implementation Diff: `python quality-gates/run_gates.py code-quality correctness-maintainability --base <base-sha> --head <head-sha> --spec docs/specs/vX.Y.Z-technical-spec.md`
