# Crest Dual

Wall-mounted, spring-fed dual contact-lens dispenser for Alcon DAILIES AquaComfort Plus blisters (47 × 30 × 8.5 mm). Two side-by-side chutes, each holding up to 17 blisters, with a concealed French-cleat wall mount.

## Start here

1. Read [`crest-dual-build-guide.md`](crest-dual-build-guide.md). It has the bill of materials, print plan, post-cure protocol, assembly sequence, first-use checks and known risks.
2. From [`crest-dual.3mf`](crest-dual.3mf), print the crown, base, followers and wall dock. Print the short test body from [`crest-dual-fitgauge.3mf`](crest-dual-fitgauge.3mf) and check the fit with those real parts.
3. Print the full body once the test passes.

## Files

| File | What it is |
| --- | --- |
| `crest-dual.sc` | SolidCraft parametric source model (edit this) |
| `crest-dual.3mf` | Print-ready bodies, pre-oriented for Formlabs Form Studio 1 |
| `crest-dual.step` | STEP export for CAD tools |
| `crest-dual-fitgauge.3mf`, `.sc` | Short test body that takes the real crown, base and followers (4 blisters per side) |
| `crest-dual-build-guide.md` | Build, print, assembly and risk guide |
| `renders/` | Product and mechanism renders |

## Printed parts

`Crest_Body`, `Crest_Crown`, `Crest_BaseCap`, `Crest_Follower_L`, `Crest_Follower_R`, `Crest_WallDock`, and optionally `Crest_Spring_Serp` (print two if not using the McMaster 9293K111 strip spring). Material is Formlabs Tough 1500 Resin V2, which needs the Form Studio Resin Tank Pro.

Total printed resin is about 407 cm³ without the printed springs, plus 121 cm³ for the test body and any supports.

## Status

Checked in CAD: closed bodies, watertight print meshes, and clear movement paths for assembly, travel, parking, ejection and wall mounting. Nothing has been printed yet, so fit, snap feel and spring behaviour are unproven. Print the test body first.
