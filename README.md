# Crest Dual

Wall-mounted, spring-fed dual contact-lens dispenser for Alcon DAILIES AquaComfort Plus blisters (47 × 30 × 8.5 mm). Two side-by-side chutes, each holding up to 17 blisters, with a concealed French-cleat wall mount.

## Start here

1. Read [`crest-dual-build-guide.md`](crest-dual-build-guide.md). It has the bill of materials, print plan, post-cure protocol, assembly sequence, first-use checks and known risks.
2. Print the fit gauge first: [`crest-dual-fitgauge.3mf`](crest-dual-fitgauge.3mf). Confirm blister pull-feel before printing the full set.
3. Print the full set from [`crest-dual.3mf`](crest-dual.3mf) (all seven bodies pre-oriented for print).

## Files

| File | What it is |
| --- | --- |
| `crest-dual.sc` | SolidCraft parametric source model (edit this) |
| `crest-dual.3mf` | Print-ready bodies, pre-oriented for Formlabs Form Studio 1 |
| `crest-dual.step` | STEP export for CAD tools |
| `crest-dual-fitgauge.3mf` | Single-chute pull-feel and metering-gate test gauge |
| `crest-dual-build-guide.md` | Build, print, assembly and risk guide |
| `renders/` | Product and mechanism renders |

## Printed parts

`Crest_Body`, `Crest_Crown`, `Crest_BaseCap`, `Crest_Follower_L`, `Crest_Follower_R`, `Crest_WallDock`, and optionally `Crest_Spring_Serp` (print two if not using the McMaster 9293K111 strip spring). Material is Formlabs Alpha Grey.

Total printed resin is about 408 cm³ without the serpentine springs.

## Status

Geometry is verified in SolidCraft: seven closed bodies, no interferences across the motion states, and no snap or flex above 2% strain. Print fit, snap feel and spring behaviour have not been tested on a printer yet, so check the fit gauge first.
