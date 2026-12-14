# Crest Dual — Printable Build, Print & Assembly Guide

**Model:** `crest-dual.sc` / `crest-dual.3mf` / `crest-dual.step` (Dual Alcon DAILIES AquaComfort Plus Contact Lens Dispenser)  
**Test Gauge:** `crest-dual-fitgauge.3mf` (Single-chute 2-blister pull-feel & metering-gate test gauge)  
**Target Printer:** Formlabs Form Studio 1 (`190 × 118 × 195 mm` practical Wash+Cure envelope)  
**Primary Resin:** Formlabs Alpha Grey on Standard Resin Tank (`50 µm` or `100 µm`)  
**Capacity:** 17 pairs (`34` lenses) with constant-force springs; 16–17 pairs (`32–34` lenses) with printed serpentine springs

---

## 1. Bill of Materials (BOM)

### Printed Parts (from `crest-dual.3mf` — all 7 bodies pre-oriented on print faces)

| Qty | Body Name | Oriented Size (`X × Y × Z` mm) | Resin Mass (Alpha Grey, `1.15 g/cm³`) | Notes |
| --- | --- | --- | --- | --- |
| 1 | `Crest_Body` | `86.0 × 61.0 × 173.5` | ~345.8 g | Upright (`+Z`); support-free internal chutes |
| 1 | `Crest_Crown` | `86.0 × 39.7 × 61.0` | ~35.8 g | Rear face down (`-Y` up) |
| 1 | `Crest_BaseCap` | `86.0 × 61.0 × 31.0` | ~28.6 g | Flat base down (`+Z` up) |
| 1 | `Crest_Follower_L` | `35.6 × 57.3 × 30.0` | ~23.6 g | Inverted flat top-deck down (`-Z` up) |
| 1 | `Crest_Follower_R` | `35.6 × 57.3 × 30.0` | ~23.6 g | Inverted flat top-deck down (`-Z` up) |
| 1 | `Crest_WallDock` | `23.4 × 102.0 × 6.05` | ~12.1 g | Flat backplate down (`-Y` up); zero overhangs |
| 0–2 | `Crest_Spring_Serp` *(optional)* | `188.0 × 29.2 × 20.0` | ~16.3 g ea | Print **2 copies** ONLY if not using McMaster springs |
| — | **Fit Gauge (print first!)** | `Gauge_Body` + `Gauge_Crown` | ~67.2 g total | From `crest-dual-fitgauge.3mf`; verify pull-feel first |

### Purchased Hardware (Recommended Production Build)

| Qty | Item | Part Number / Spec | Purpose & Fit Check |
| --- | --- | --- | --- |
| **2** | **301 Stainless Constant-Force Strip Spring** *(Strongly Recommended)* | **McMaster-Carr `9293K111`** (`0.37 lb` / `1.65 N`, `7.62 mm` coil OD, `4.75 mm` W × `0.076 mm` T, `305 mm` L, `Ø 2.44 mm` end hole) | Zero creep, uniform `~0.9–1.3 N` pull from lens #1 to #17; drops straight into `Ø 10.5 mm` follower drum and hooks on `Ø 1.95 mm` top rear anchor pin |
| *Alt.* | *Slightly firmer constant-force spring* | *McMaster-Carr `9293K112`* (`0.49 lb` / `2.18 N`) or Amazon `0.25"` (`6.35 mm`) × `0.004"` shelf-pusher springs | *`7.0 mm` rear ribbon channel accepts both `4.75 mm` and `6.35 mm` ribbons; ensure end hole ≥ `Ø 2.2 mm`* |
| **1–2** | **3M Command Water-Resistant Bathroom Strip** *(No-drill mount)* | **1× Large (`19 × 93 mm`, `5 lb / 2.27 kg` rating)** or **1× Medium (`16 × 70 mm`, `3 lb / 1.36 kg` rating)** | Fits cleanly inside the `23.4 × 102.0 mm` (`2,387 mm²`) `Crest_WallDock` backplate (`4.1×` or `2.5×` load safety factor) |
| **2** | **Stainless Flat-Head Screws** *(Screw mount alternative)* | **`#6 × 3/4"` (`M3.5 × 20 mm`) 82° flat-head 316/18-8 SS** (+ drywall anchors if not hitting a stud) | `Ø 3.8 mm` through-holes, `Ø 7.0 mm × 82°` countersinks (`2.16 mm` bearing web intact) at `48.0 mm` vertical spacing |

---

## 2. Step 0 — Print & Test the Pull-Feel Fit Gauge First

Before committing ~470 g of resin to the full body, print `crest-dual-fitgauge.3mf` (`~67 g`, ~45 minutes):

1. Slice `crest-dual-fitgauge.3mf` as laid out (`Gauge_Body` flat base down, `Gauge_Crown` rear face down) in **Alpha Grey at 50 µm or 100 µm**.
2. Wash, dry, and UV-cure per Section 4 below, making sure no uncured resin remains inside the `153.5–162.5` side snap pockets or `Ø 2.6 mm` alignment holes.
3. Snap `Gauge_Crown` onto `Gauge_Body` (press straight down until both side snaps click into the side windows).
4. Load **two real Alcon DAILIES AquaComfort Plus blisters** (foil up, peel-tab pointing out front):
   - **Check 1 (Clearance & Retention):** Top blister (#1) sits behind the `0.80 mm` front detents without falling out when tilted forward 45°; lower blister (#2) sits on the inner shelf with its `30 mm` flange visibly blocked behind the `24.6 mm` front metering wall.
   - **Check 2 (Pull-Feel):** Push lightly upward on the bottom blister through the open `23.6 mm` center floor tunnel with one finger (`~1.5 N` / ~150 g upward pressure) while thumb-and-index pull Blister #1 forward. Blister #1 should release with a crisp tactile pop over the detents while Blister #2 remains positively blocked behind the front brow.
   - **Check 3 (Crown Release):** Squeeze both side snap latches inward (`~1.45 mm` travel) through the side windows and lift `Gauge_Crown` off cleanly.

If Blister #1 drags overly tight or feels loose due to lot-to-lot resin shrinkage, tweak `blister_W` / `blister_L` or `detent` protrusion slightly in `crest-dual.sc` before printing the full body.

---

## 3. Print Plan — Formlabs Form Studio 1 (`190 × 118 × 195 mm` Envelope)

**Critical Resin Rule:**
- Use **Alpha Grey** (Standard Tank) for all structural/enclosure parts and snaps (all snaps/flexures are engineered at **`0.89%–1.60%` max strain**, safely below Alpha Grey's `2.0%` fatigue threshold).
- **Do NOT orient `Crest_Body` flat on its back (`+Y`)!** Printing flat creates `15,661 mm²` of flat horizontal chute ceilings requiring impossible-to-clean internal supports and scarring the `GuideGrooves`. Always print `Crest_Body` **upright (`+Z`)** on its flat `Z = 6.0 mm` base (`86 × 61 × 173.5 mm`, only `~96 mm²` local overhang at slot roofs).

### Recommended Plate Layout

- **Layer Height:** **`50 µm`** recommended for **Plate 2** (`Followers`, `Crown`, `BaseCap` — crisp `0.80 mm` `FlexStem`, `0.35 mm` sliding gaps, `Ø 1.95 mm` pins/nubs, and `0.80 mm` detents) and **`Crest_Spring_Serp`**; **`100 µm` (or `50 µm`)** works cleanly for **Plate 1** (`Crest_Body` + `Crest_WallDock`).
- **Build Platform:** When laying parts flat directly on the build plate (`body.print_face`), enable **1–2 mm raft/mini-raft OR direct-on-plate with light internal support compensation** per Form Studio 1 PreForm workflow:
  - *Best dimensional accuracy for `Z = 6.0` / `Z = 0` seams & `Follower` decks:* Print **`Crest_WallDock`**, **`Crest_BaseCap`**, and **`Crest_Spring_Serp`** **on mini-rafts with light supports (`0.40 mm` touchpoints)** only if your printer shows first-layer elephant's foot (`> 0.15 mm` flange), **OR** print directly on the build plate and lightly deburr the first 0.2 mm bottom edge with 400-grit wet sandpaper. Never put internal supports inside `GuideGrooves`, `Chutes`, `DrumCradle`, or between `Crest_Spring_Serp` coils!

| Plate | Parts Placed | Footprint on `190 × 118 mm` Plate | Max `Z` Height (`≤ 195 mm`) | Supports & Orientation |
| --- | --- | --- | --- | --- |
| **Plate 1** | `Crest_Body` (upright) + `Crest_WallDock` (flat on back `Y=63`) | `86 + 6 gap + 23.4 = 115.4 mm X` × `102.0 mm Y` | `173.5 mm` | `Crest_Body`: flat `Z=6` face down (`+Z` up), **zero chute supports**; only light local touchpoint inside `2.8 mm` bayonet/snap window roofs if slicer flags (`< 97 mm²` total). `Crest_WallDock`: back flat (`Y=63`) down (`0.0 mm²` overhangs, zero supports). |
| **Plate 2** | `Crest_BaseCap` + `Crest_Follower_L` + `Crest_Follower_R` + `Crest_Crown` | Row 1: `BaseCap` (`86 × 61`) + `Follower_L` (`35.6 × 57.3`) + `Follower_R` (`35.6 × 57.3`) = `167.2 × 61.0 mm`; Row 2: `Crown` (`86.0 × 39.7`) → total `167.2 × 106.7 mm` | `61.0 mm` | `BaseCap`: bottom `Z=0` down. `Followers`: **inverted** (`Z=50` flat top deck down) -> zero supports in `DrumCradle` or `ThumbTabPad` (light support ONLY on `DrumBlock` bridge face `Z_local=27..30` if needed). `Crown`: flat rear `Y=61` down -> light support ONLY at front `32.6 × 4.6 mm` arch/rails (`~339 mm²`); keep supports OFF the `Ø 5.0` detent spheres! |
| **Plate 3** *(Optional — skip if buying `9293K111`)* | **2×** `Crest_Spring_Serp` (clone `Crest_Spring_Serp` once in slicer) | Two flat coils side-by-side (`188.0 mm X` × `29.2 + 6 + 29.2 = 64.4 mm Y`) | `20.0 mm` | Flat side (`X=62`) on plate. Align `188.0 mm` length along the **`190 mm` X axis**. **Zero supports between arms** (`18 mm²` overhang is solely on the `Ø 2.9 mm` blind pad holes). If printing springs for long-term use without steel, **Formlabs Tough 1500 Resin V2** (Tank Pro) is strongly recommended over Alpha Grey. |

---

## 4. Wash, Dry & Post-Cure Protocol (Form Wash + Form Cure)

1. **IPA Wash (Fresh 99% Isopropyl Alcohol):**
   - **Standard time (Alpha Grey):** 10 minutes agitated wash in Form Wash.
   - **Flush narrow channels explicitly with a syringe + clean IPA BEFORE curing:**
     - Both `Crest_Body` side snap pockets (`Z = 152–179.5` and `Z = 6–35`), `CrownAlignHoles` (`Ø 2.6 × 5 mm`), `GuideGrooves` (`2 × 6 mm`), `Ribbon` slots (`7 × 4 mm`), and `AnchorPin` pockets.
     - `Crest_Follower` `FlexStem` relief gap (`2.0 mm` front kerf), `DrumSlot`, and `Crest_Spring_Serp` `0.50 mm` inner U-turn slots (inspect visually against a backlight — no shiny liquid resin bridges between coils!).
2. **Air Dry Completely:** Blow out narrow pockets/slots with compressed air or let dry **at least 30–45 minutes** in a ventilated area until matte-dry (`IPA must be 100% evaporated before UV cure to prevent white chalking and brittle surface crazing`).
3. **UV Post-Cure (Form Cure — Critical for Snap & Spring Strength):**
   - **Alpha Grey:** **60 °C for 15–30 minutes** (follow Formlabs resin profile for Alpha Grey on Form Studio 1). **Do NOT over-cure (`> 60 min`)** — over-curing reduces elongation at break and raises snap crack risk.
   - **Tough 1500 V2 *(if used for `Crest_Spring_Serp`)*:** **70 °C for 60 minutes**.
4. **Post-Cure Check:** Support nibs shaved flush with flush cutters + 400-grit wet sand on mating edges (`GuideShoes`, `Crown` underside seams, `WallDock` cleats). Test-slide each `Follower` vertically through its full `128 mm` chute travel by hand **without springs** first; both followers must drop under their own weight (`~24 g`) cleanly without binding! If tight at a guide groove edge, lightly kiss the `GuideShoe` outer edges with 600-grit sandpaper.

---

## 5. Step-by-Step Assembly Sequence

Follow this exact order (parts cannot be inserted once top/bottom caps are locked if done out of order):

1. **Mount `Crest_WallDock` to Wall First (Leave Dispenser Off Wall):**
   - Pick wall spot beside bathroom mirror with at least **`20 mm` clear overhead** above `Z = 194.2` (total height needed for lifting onto cleat + removing crown = ~`245 mm` vertical wall space, `86 mm` wide).
   - **Screw Mount *(permanent, recommended on drywall/tile studs)*:** Level `Crest_WallDock` (`45°` cleat ramps facing **UP-AND-IN toward wall** — wedge thick edge at bottom, `45°` slope facing out-and-up? Double check orientation: wedge face `Y = 56.95..59.0` slopes **upward toward `Y = 56.95` away from wall** so the matching body cleat hooks **down** behind it!). Drive 2× `#6 × 3/4"` (`M3.5`) stainless flat-head screws flush into the `82°` countersinks (`48.0 mm` vertical centers). Verify screw heads sit flush or below `Y = 59.0 mm`.
   - **Command Strip Mount *(no-drill tile/glass/mirror)*:** Clean tile/mirror with IPA and let dry 10 min. Apply **1× Large (`19 × 93 mm`)** or **1× Medium (`16 × 70 mm`)** Water-Resistant Bathroom Strip centered on the `23.4 × 102.0 mm` backplate (`Y = 63.0 mm`). Press firmly 30 seconds against wall, **wait 1 hour** (24 hours preferred in humid bathrooms) before hanging the loaded dispenser.
2. **Pre-Stage `Crest_Crown` OFF (`Crest_Body` Top Open):**
   - Confirm `Crest_Crown` is NOT snapped onto `Crest_Body` yet.
3. **Install Springs & Drop Followers into `Crest_Body` (`Crest_BaseCap` OFF):**
   - **Option A — McMaster `9293K111` Stainless Springs *(Recommended)*:**
     1. Place one `9293K111` coil cleanly into the `Ø 10.5 mm` `DrumCradle` pocket at the rear of `Crest_Follower_L` (strip feeding straight UP along the rear `DrumSlot`). Repeat for `Crest_Follower_R`.
     2. Holding the Follower just below the top of `Crest_Body`, feed ~`20 mm` of stainless strip UP into the `7.0 mm` rear `Ribbon` channel (`Y = 54..58`), slide the `Ø 2.44 mm` anchor hole cleanly over the `18°`-angled `Ø 1.95 mm` `AnchorPin` near the top of `Crest_Body`, then drop the Follower smoothly down its `GuideGrooves`. Pull the `ThumbTab` gently down and click it outward into the lower **Bayonet Park Notch** (`Z = 13.0 mm`, `4.4 mm` outward deflection). Repeat for the Right side.
     3. Snap **`Crest_BaseCap`** straight UP (`+Z`) onto the bottom of `Crest_Body` (`BaseRearTabs` enter the bottom of the `7.0 mm` `Ribbon` channels; squeeze-tabs click into the lower side windows at `Z = 23.4 mm`).
   - **Option B — Printed `Crest_Spring_Serp` Springs *(Day-1 All-Printed)*:**
     1. Press one `Crest_Spring_Serp` pad (`Ø 2.9 mm` holes) onto the two `Ø 2.3 mm` `SerpNub` posts inside Left chute of `Crest_BaseCap`; repeat for Right chute.
     2. Drop `Crest_Follower_L` and `Crest_Follower_R` down from the **TOP** of `Crest_Body` until both `ThumbTabs` rest in their lower `SightSlots` (do **not** install `BaseCap` yet!).
     3. Slide `Crest_BaseCap` (with both serpentine springs standing straight up like twin towers) straight **UP (`+Z`) into the open bottom chutes** of `Crest_Body`, guiding each spring cleanly into the `22.4 × 32.05 mm` hollow bore of `Crest_Follower_L/R`, until `BaseCap`'s side latches click cleanly into the lower side windows (`Z = 23.4 mm`).
     4. Press each `ThumbTab` down slightly and outward `4.4 mm` into its **Bayonet Park Notch** (`Z = 13.0 mm` — `Crest_Spring_Serp` compresses to `~36 mm > 29.2 mm` solid height cleanly!).
4. **Load Blisters & Snap On `Crest_Crown`:**
   - Drop up to **17 separated Alcon DAILIES AquaComfort Plus blisters per side** (foil facing **UP `+Z`**, round bowl **DOWN `-Z`**, flat peel-tab pointing **FORWARD `-Y`**) straight down into the open top chutes onto the parked Followers.
   - Align `Crest_Crown`'s two rear `Ø 2.0 mm` pins into `Crest_Body`'s `Ø 2.6 mm` alignment holes (`Y = 46 mm`) and confirm both `CrownSpringKeepers` pass cleanly ahead of the `AnchorPins` (locking `9293K111` end loops captive!). Press straight down until both side snaps click into the upper side windows (`Z = 162.2 mm`).
   - Flick both `ThumbTabs` gently downward `~1 mm` and inward out of the Bayonet Park Notches — both stacks glide smoothly up until Blister #1 seats cleanly behind the four crown detents!
5. **Hang on `Crest_WallDock`:**
   - Hold the assembled dispenser `~10–12 mm` higher than `Crest_WallDock`, slide the rear pocket over the wall plate, and lower straight down `~8–10 mm` until gravity seats both `45°` French cleats flush.

---

## 6. First-Use & Reload Checks

- **Pull Test:** Pinch Blister #1 (`thumb on top foil`, `index finger in U-scoop beneath peel-tab`) and pull straight forward (`-Y`). Expect a light, crisp `~0.9–1.3 N` (`~90–135 g`) snap past the detents with **Blister #2 remaining cleanly trapped** behind the `179.5–182.0 mm` metering brow.
- **Reload Cycle (`< 10 s`):** Push `L` & `R` `ThumbTabs` down and outward into Bayonet Park -> squeeze `Crest_Crown` side release windows inward and lift `Crest_Crown` straight up -> drop fresh blisters straight in -> snap `Crest_Crown` back down -> release `ThumbTabs`. *(Never force loose blisters backward through the front exit window; always lift `Crest_Crown` to reload.)*
- **Upgrade Later (Serp → `9293K111`):** Park followers, remove `Crest_Crown` (empty stack), squeeze `Crest_BaseCap` lower side windows inward to drop `BaseCap` + pull out `Serp` springs, drop `9293K111` coils into `DrumCradle` + hook onto `AnchorPin`, re-snap `BaseCap` & `Crown` — zero reprinting needed.

---

## 7. Known Risks & First-Wear Points

1. **Alpha Grey Creep on Printed `Crest_Spring_Serp` *(Highest Operational Risk)*:** Even though `Crest_Spring_Serp` stays under `1.89%` bending strain (`< 2.0%`), Alpha Grey (`37–39 MPa` static stress at 16–17 blisters) will gradually relax/creep over 2–4 weeks if stored continuously full in a warm humid bathroom, reducing last-blister upward force. **Fix:** Upgrade to McMaster **`9293K111`** 301 SS springs (`$5/ea`), OR print `Crest_Spring_Serp` in Formlabs **Tough 1500 Resin V2** (`25 MPa` static stress), OR swap/reprint `Serp` springs seasonally.
2. **Tactile Detent Spheres (`0.80 mm` Crown Drops) & Follower Guide Shoes:** Repeated blister foil sliding and polymer-on-polymer friction will gradually polish/wear the 4 hemispherical crown detents (`~0.80 mm` → `0.55 mm` after ~1,000 pulls, softening the pull click) and `GuideShoe` edges. Both are localized on easily replaceable `Crest_Crown` (~36 g) and `Crest_Follower` (~24 g) parts.
3. **Bayonet `FlexStem` (`0.80 mm` thick) Side Over-Travel:** If a user forces a `ThumbTab` aggressively past `4.8 mm` without pushing down into the entry gate (`Z = 7.5–15.0 mm`), the `0.80 mm` `FlexStem` could snap. Keep reloads gentle: push straight down to the bottom slot gate before nudging outward `4.4 mm`.
4. **3M Command Strip Adhesive in Steamy Showers:** Ensure the bathroom mirror/tile surface is grease-free glass/glazed ceramic (never textured paint/wallpaper), clean with IPA first, wait full cure time before loading, and never exceed the `1.36–2.27 kg` strip rating (`dispenser loaded = 0.53–0.55 kg`).
5. **Uncured Resin in Tight `Crest_Body` Pockets:** Incomplete IPA flushing of the `3.4 mm` side snap pockets or `4.4 mm` rear cleat pocket before UV curing can cure residual resin inside, reducing snap clearance (`0.30 mm` nominal) and preventing the crown/base latches from seating. Always syringe-flush and dry completely before UV curing.
