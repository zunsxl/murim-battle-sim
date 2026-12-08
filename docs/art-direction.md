# Murim Battle Simulator — Art Direction

> **Status:** Seed Template (Awaiting Designer pass & Owner approval before `Tier 2: Production` specs per `DEC-000`)
> **Style Target:** Semi-Realistic 3D CG Donghua / PBR (`ART-RULE-001`)
> **Owner:** Designer, with the project owner
> **Decision log:** [docs/decisions.md](decisions.md)

## Seed Constraints (Locked in Initial Workflow Setup)

- **Visual Target (`ART-RULE-001`):** Semi-realistic 3D CG Donghua / PBR — realistic human proportions, detailed Murim robes/armor/metal PBR, realistic UE5 lighting paired with high-intensity Xuanhuan VFX, radial flight speed lines, and black-and-white ink-wash impact frames.
- **Working Camera (`ART-RULE-002`):** Third-person aerial combat camera (over-the-shoulder close framing, high-speed flight/dodge tracking, and wide boss-arena lock-on views). Character silhouettes, faces/hands, flowing robes, boss telegraphs, and VFX must stay crisp and readable at speed.
- **Pipeline Compatibility (`ART-RULE-004`, `PIPE-002`–`PIPE-004`):**
  - 4-view A-pose character turnarounds generated via **Nano Banana** (weapons omitted; swords/staves authored separately).
  - 3D meshes & auto-rigs generated via **Tripo3D API** + Blender `bpy` cleanup/multi-material PBR baking + UE5 `Chaos Cloth`.
  - Destructible arena landmarks authored as watertight `SM_` kits for **UE5 Chaos Destruction (`GC_`)** with interior fracture materials.
  - 2D Daoist arrays, ink flipbooks, impact-frame masks, and HUD icons generated via **Nano Banana** and driven by UE5 Niagara & Post-Process materials.

## To Be Finalized with Owner (`Designer`)

- [ ] **Visual Thesis & Color Script:** Signature palette across cultivator factions, arenas, and cultivation elements (e.g., jade/gold/cinnabar/ink vs. elemental flame/frost/lightning).
- [ ] **Character & Costume Language:** Silhouettes, layered hanfu/martial robe structure, hair ornaments, sword/artifact motifs, and material roughness/wear targets.
- [ ] **Boss & Mythical Creature Language:** Visual hierarchy contrasting agile cultivators against monumental mythical beasts and rival elders.
- [ ] **Arena & Destruction Material Language:** Exterior weathered rock/architecture vs. fractured interior stone/qi-vein surfaces and dust/debris atmosphere.
- [ ] **Xuanhuan VFX, Impact Frames & HUD Language:** Daoist Bagua/seal geometry rules, qi-barrier readability, 1–3 frame ink impact-frame style, radial speedlines, and combat HUD framing.
- [ ] **Look-Dev Option Boards (`A/B/C`):** Generate illustrative mockups in `docs/references/art-direction/` (non-shipping) and lock owner selection in [docs/decisions.md](decisions.md).
