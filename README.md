# Murim Battle Simulator

A third-person, high-speed aerial Murim / Wuxia / Xuanhuan boss-battle and duel action game built in **Unreal Engine 5** with a semi-realistic 3D CG Donghua / PBR visual direction, Chaos Destruction battle arenas, and Niagara Xuanhuan combat VFX.

## Workflow & Repository Guide

This repository uses an agentic, spec-driven pipeline governed by deterministic quality gates:

1. **Source of Truth:**
   - [docs/project-profile.md](docs/project-profile.md) — Engine, module layout, art generation pipelines (Nano Banana + Tripo3D + Blender `bpy` + UE5 Chaos/IKRig/Niagara), naming prefixes, and verification suites.
   - [docs/decisions.md](docs/decisions.md) — Authoritative owner decisions, standing rules (`DEC-000`, `PROC-001`–`PROC-005`), art sourcing rules (`ART-RULE-001`–`004`), and art pipeline decisions (`PIPE-001`–`005`).
   - [docs/vision.md](docs/vision.md), [docs/scope.md](docs/scope.md), [docs/art-direction.md](docs/art-direction.md) — Player-facing vision, roadmap, and visual bible (owned by `Product Manager` and `Designer` with the owner).
2. **Agent Profiles (`agents/`):**
   - `product-manager.md` → `software-architect.md` → `designer.md` → `orchestrator.md` → (`implementer.md`, `technical-artist.md`, `designer.md`) → `art-reviewer.md`
3. **Deterministic Quality Gates (`quality-gates/`):**
   - Run `python quality-gates/run_gates.py --list` to inspect all 7 zero-dependency gates.
   - Run `python -m unittest discover -s quality-gates/tests -v` to verify the gate suite itself.

## Local Setup

1. Copy `.env.local.example` to `.env.local` (gitignored) and configure your local `UE_ROOT`, `BLENDER_BIN`, `GEMINI_API_KEY` (Nano Banana), and `TRIPO_API_KEY` (Tripo3D).
2. Run `git lfs install --local` before committing binary assets.
3. Follow `DEC-000`: finalize and approve `docs/vision.md`, `docs/scope.md`, and `docs/art-direction.md`, then kick off `v0.1.0-proto` (`Tier 1: Greybox`) to validate aerial flight, lock-on combat, and Chaos pillar destruction before full production art generation.
