# Crest Dual: print and assembly guide

Dual wall-mounted dispenser for Alcon DAILIES AquaComfort Plus blisters (47 × 30 × 8.5 mm). Holds 17 blisters per side with steel springs.

**Printer:** Formlabs Form Studio 1 (200 × 125 × 235 mm build volume)
**Resin:** Formlabs Tough 1500 Resin V2 for every part
**Files:** `crest-dual.3mf` (all parts), `crest-dual-fitgauge.3mf` (short test body), `crest-dual.sc` (source), `crest-dual.step`

Nothing here has been physically printed yet. The checks were done on the CAD model, so print the test body before the full body.

---

## 1. Resin

Use **Tough 1500 Resin V2 with the Form Studio Resin Tank Pro**. The standard tank is not compatible with this resin.

| | Tough 1500 V2 | Alpha Grey |
| --- | --- | --- |
| Elongation at break | 155% | 34% |
| Unnotched impact | 910 J/m | 184 J/m |
| Tensile modulus | 1460 MPa | 2150 MPa |
| Tank | Tank Pro | Standard |

- The crown and base snap on with flexing legs (about 1.2% strain), and each follower has a 0.8 mm flexing stem (about 1.5% strain). Tough 1500 V2 yields at 6.1%, and Formlabs recommends it for snap fits and compliant parts.
- One resin means one tank, matching colour, and a test print that behaves like the final part.
- Alpha Grey is a workable second choice for `Crest_Body` and `Crest_WallDock`, which barely flex. Still print the followers, crown and base in Tough 1500 V2. The greys will not match exactly.

**Resin needed:** about 407 cm³ for the dispenser, plus 121 cm³ for the test body, plus supports. One 1 L cartridge covers it.

## 2. Parts

| Qty | Part | Size as printed (mm) | Volume (cm³) | Face on the platform |
| --- | --- | --- | ---: | --- |
| 1 | `Crest_Body` | 86 × 62 × 173.5 | 300.5 | Bottom |
| 1 | `Crest_Crown` | 86 × 61.7 × 38.1 | 30.0 | Top face (legs point up) |
| 1 | `Crest_BaseCap` | 86 × 61 × 31 | 24.9 | Bottom |
| 1 each | `Crest_Follower_L`, `Crest_Follower_R` | 35.6 × 57.3 × 30 | 20.6 each | Flat deck |
| 1 | `Crest_WallDock` | 23.4 × 102 × 6.1 | 10.5 | Flat back |
| 0 or 2 | `Crest_Spring_Serp` (backup spring) | 188 × 29.2 × 20 | 14.2 each | Flat side |

**Buy:**

| Qty | Item | Notes |
| --- | --- | --- |
| 2 | McMaster-Carr **9293K111** constant-force spring | 0.37 lb, 0.30" coil, 3/16" wide, 12" long |
| 2 | #6 × 3/4" flat-head stainless screws, plus anchors if needed | Or one Large water-resistant Command strip |

Do not substitute 9293K112. Its coil can measure up to 11.2 mm and the pocket is 10.5 mm.

The printed spring is only a backup. In Tough 1500 V2 its push on the last lens is estimated at 0.45 N, against about 0.24 N of follower weight, and it will relax over time.

## 3. Print

The 3MF already has each part turned the right way. PreForm must keep that orientation, so do not use auto-orient. Remove `Crest_Spring_Serp` if you bought steel springs.

| Print | Parts | Footprint (mm) |
| --- | --- | --- |
| **1** | Crown and BaseCap side by side, both followers turned sideways in front | 177 × 103 |
| **2** | Test body (`crest-dual-fitgauge.3mf`) and WallDock | 115 × 102 |
| **3** | `Crest_Body`, only after the test body passes | 86 × 62 |

- **Layer height:** 100 µm.
- **Raft:** none. Print directly on the platform. The openings at the bottom of the body and the follower decks are relieved to absorb first-layer squeeze-out.
- **Followers:** add a small support under the sloped face of each thumb pad. It starts in mid-air in this orientation. Keep supports out of the spring pocket.
- **Crown, BaseCap, WallDock:** designed to print without supports. The snap hooks are ledges under 2 mm.
- **Body:** designed to print without supports. Do not allow supports inside the chutes, the rear channels or the side snap pockets.
- If PreForm flags anything else, look at it before accepting automatic supports.

## 4. Wash and cure (Form Studio Wash+Cure)

1. **Wash 10 minutes in IPA (99% or better).** Do not use Formlabs Resin Washing Solution with this resin.
2. **Flush the narrow places with a syringe of clean IPA:** side snap pockets, the two small holes in the top of the body, the rear channels, and the spring pocket and slot in each follower.
3. **Dry at least 30 minutes.** No shiny wet resin should remain.
4. **Cure 25 minutes**, standing the body upright. No heat is needed.
5. Trim support marks. If a bottom edge has a lip, sand it with 400 grit.

For Alpha Grey parts, use a 5 minute wash and a 5 minute cure.

## 5. Test before printing the full body

The test body is the real design with the middle removed, so it uses the real crown, base and followers and holds 4 blisters per side. Assemble it using section 6 and check that:

1. Each follower slides the full height under its own weight, without the spring.
2. The spring coil stays in its pocket when you pull the strip.
3. The thumb tab latches in the side notch and releases again.
4. The base and crown click on, and come off when you press both side latches.
5. The top blister pulls out with a light click and the second one stays behind.
6. Tilting it forward does not drop a blister.

If a fit is wrong, change the model before printing the body:

- Follower tight: raise `clr_slide` (0.35 mm) by 0.05 to 0.1.
- Blister tight in the chute: raise `blister_W` or `blister_L`.

## 6. Assembly

**The followers go in from the bottom.** They cannot be inserted from the top.

1. **Start with the crown and base off.**
2. **Fit each spring.** Turn the follower upside down. Slide the coil into the open gap beside the centre block, then sideways into the round pocket. Pull the free end out through the slot at the rear with tweezers or a bent wire. The strip must run straight up the back of the follower.
3. **Tie about 30 cm of thread through the hole in the strip.** Drop the thread down the rear channel from the top of the body and out of the bottom.
4. **Slide the follower up into the bottom of the body,** thumb tab in the front slot, while pulling the thread to lead the strip up the rear channel.
5. **Hook the strip's hole over the small pin** near the top of the channel. Hold the thumb tab down while you do this, because the spring now pulls up. Remove the thread.
6. **Park the follower.** Push the tab to the bottom, move it outward, and let it rise into the notch.
7. Repeat for the other side.
8. **Snap the base on** from below.
9. **Load up to 17 blisters per side** from the top: foil up, bowl down, peel tab to the front.
10. **Snap the crown on.** It also locks the spring ends onto their pins.
11. **Release each tab:** press down about 4 mm, move it inward, and let it rise slowly.

**With the printed springs instead:** put the followers in from the bottom, stand both springs on the pegs in the base, then push the base up so each spring enters its follower. Then continue from step 9, parking the followers before you load.

## 7. Wall mounting

1. Leave at least 40 mm clear above the dispenser so the crown can lift off (it needs about 25 mm). More makes loading easier.
2. Fix `Crest_WallDock` with its flat back against the wall and its two ledges facing out. The **open side of each ledge faces up**, so the hooks on the dispenser drop in behind it.
3. Use two screws, sunk flush, or a Command strip applied according to its instructions.
4. Hold the dispenser about 10 mm high, press it to the wall, and lower it until it seats.

## 8. Reloading

Press both tabs down and outward to park them, press the two upper side latches and lift the crown, drop in blisters, refit the crown, then release the tabs. Do not push blisters back in through the front.

## 9. What to watch

- **Thumb tab stem (0.8 mm):** the most delicate part. Always press down before moving sideways.
- **Spring:** rated for 3,000 cycles.
- **Retention bumps in the crown:** will wear slowly. The crown can be reprinted on its own.
- **Heat:** keep it away from heaters. The resin softens at about 53 to 66 °C under load.

## Sources

- [Form Studio Wash+Cure time settings](https://formlabs.com/support/form-studio-wash-cure-time-settings/)
- [Tough 1500 Resin V2 for Form Studio 1](https://formlabs.com/products/tough-1500-resin-form-studio-1/)
- [Tough 1500 Resin V2 data sheet](https://formlabs-media.formlabs.com/datasheets/1901266-TDS-ENUS-0.pdf)
- [Alpha Grey Resin data sheet](https://formlabs.com/materials/tds/alpha-grey-resin/)
