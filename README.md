# Murim Battle Simulator

A third-person, high-speed aerial Murim / Wuxia / Xuanhuan boss-battle and duel action game built in **Unreal Engine 5** with a semi-realistic 3D CG Donghua / PBR visual direction, Chaos Destruction battle arenas, and Niagara Xuanhuan combat VFX.

## Workflow & Repository Guide

This repository uses the canonical **5-role Hard-Strict Baseline** from `zunsxl/agents` and `zunsxl/agent-workflow-monitor`, configured via root [`project-profile.json`](project-profile.json):

1. **Source of Truth:**
   - [project-profile.json](project-profile.json) — Machine-readable profile consumed by `zunsxl/agents` (`planner`, `implementer`, `technical-artist`, `code-reviewer`, `art-reviewer`) and `agent-workflow-monitor`.
   - [docs/project-profile.md](docs/project-profile.md) — Human-readable technical reference (UE5 module layout, Nano Banana + Tripo3D + Blender `bpy` + Chaos/IKRig/Niagara pipelines, naming prefixes, verification suites).
   - [docs/decisions.md](docs/decisions.md) — Authoritative owner decisions and standing rules.
   - [docs/vision.md](docs/vision.md), [docs/scope.md](docs/scope.md), [docs/art-direction.md](docs/art-direction.md) — Vision, roadmap, and visual bible.
2. **Deterministic Quality Gates (`quality-gates/`):**
   - Run `python3 quality-gates/run_gates.py --list` to inspect all 7 zero-dependency gates.
   - Run `python3 -m unittest discover -s quality-gates/tests -v` to verify the gate suite itself.

## Local Setup

1. Copy `.env.local.example` to `.env.local` (gitignored) and configure your local `UE_ROOT`, `BLENDER_BIN`, `GEMINI_API_KEY` (Nano Banana), and `TRIPO_API_KEY` (Tripo3D).
2. Run `git lfs install --local` before committing binary assets.
3. Follow `DEC-000`: finalize and approve `docs/vision.md`, `docs/scope.md`, and `docs/art-direction.md`, then kick off `v0.1.0-proto` (`Tier 1: Greybox`) to validate aerial flight, lock-on combat, and Chaos pillar destruction before full production art generation.
