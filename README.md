# DFS-II Intake Set for the 1977-78 Honda CB550K

3D-printed intake parts that let a CB550K run two 39 mm pod filters instead of four. Each pod feeds two carburetors through a carbon-fiber nylon Y boot.

The set has three parts:

| Part | Material | Qty | What it does |
|---|---|---|---|
| **Y boot** (brutalist or plain) | PAHT-CF (carbon-fiber nylon) | 2 | Joins two carb inlets into one 39 mm pod filter |
| **Coupler** | TPU 95A | 4 | Seals each carb inlet to a Y boot branch |
| **Carb boot** (OEM replica of Honda 16211-404-000) | TPU 95A | 4 | Seals each carb outlet to the cylinder head intake |

---

## 1. Fitment

- **Bike:** 1977-78 Honda CB550K with the stock Keihin PD carburetors (22 mm venturi).
- **Carb spacing:** carbs 1-2 and 3-4 at 75.8 mm, carbs 2-3 at 81.1 mm.
- **Carb inlet:** 38.1 mm OD.
- **Pod filters:** any 39 mm ID pod with a flange about 19 mm long. Typical 39 mm pods are 75-80 mm wide and 85-95 mm long.
- **Verified:** test-fitted on one 1978 CB550K with the 40 mm body. The 48 mm and 52 mm bodies sit closer to the frame (see section 5.4), so measure your bike before printing those.

---

## 2. How the system works

Air path for each cylinder, from outside in:

```
pod filter  ->  Y boot trunk  ->  Y boot branch  ->  coupler  ->  carburetor  ->  carb boot  ->  cylinder head
```

- **One pod per pair:** the left Y feeds carbs 1 and 2, the right Y feeds carbs 3 and 4. That's 2 pods for 4 carbs instead of 4 pods.
- **Why pairing works:** cylinders 1 and 2 (and 3 and 4) take in air half a crank revolution apart. While one draws, the other is mostly idle, so each carb gets close to the full flow area of the shared trunk when it needs it.
- **Coupler (carb end):** a TPU sleeve. An internal stop ridge sets the carb inlet and the Y boot 2.5 mm apart. A groove inside snaps over a raised bead on the Y spigot, and two band clamps seal it.
- **Pod end:** the pod's rubber flange slides over the Y boot's 38.6 mm spigot. A 40 mm bead at the end keeps it from pulling off, and the pod's own clamp seals it.
- **Carb boot:** sits between the carb and the head, on the engine side of the throttle, so it sees full intake vacuum. Four internal sealing rings and two clamp seats keep it airtight.

---

## 3. Part descriptions

### 3.1 Y boots

- **Two styles**
  - **Brutalist:** an octagonal body with chamfered faces, a panel line, side vents, and engraved "CB550 / CARB 1-2" (or "CARB 3-4") and "DFS-II".
  - **Plain:** a round body with no detailing.
- **Three body sizes** (outside size only)
  - **40 mm:** the original. Verified clearance on the test bike.
  - **48 mm:** a beefier look. The outer branch sits about 9 mm closer to the frame.
  - **52 mm:** matches the pod filter's rubber neck. The outer branch sits about 13 mm closer to the frame.
- **What stays the same across sizes:** the bore, the carb spigots, the pod spigot and the pod position are identical in every size. Only the outside changes.
- **Bore**
  - 35.5 mm through the branches.
  - 34.2 mm in the carb spigots (38.1 mm OD with a 39.6 mm bead, 11 mm long).
  - 34.4 mm in the pod spigot (38.6 mm OD with a 40 mm bead, 24 mm long).
- **Branch shape:** the outer branch (to carb 1 or 4) turns at no more than 45° so it prints without supports. The inner branch uses a gentle S-curve.
- **Files**
  - `YpodCF_<Style>[_W48|_W52]_LEFT_carbs_1_2.stl`
  - `YpodCF_<Style>[_W48|_W52]_RIGHT_carbs_3_4.stl`
  - "LEFT" and "RIGHT" are the rider's left and right.

### 3.2 TPU couplers

- **Bore:** 38.3 mm slip fit with a 3 mm wall. It covers 20 mm of the carb inlet on the carb end and 11 mm of the Y spigot on the other.
- **Stop ridge:** 35.5 mm ID, bigger than the Y bore, so it never restricts flow.
- **Clamps:** two clamp seats sized for 9 mm band clamps.
- **Files:** `Coupler_TPU_x1.stl` and `Coupler_TPU_x4_plate.stl`.

### 3.3 TPU carb boots (OEM replica)

- **Size:** a replica of Honda 16211-404-000. 34 mm bore on one end, 32 mm on the other, 48.5 mm OD, 29.5 mm long.
- **Sealing:** four internal sealing rings (two per end) and two external clamp seats.
- **Part number:** raised "16211-404-000" text, like the original.
- **Files:** `CB550K_carb_boot_OEM_x1.stl` and `CB550K_carb_boots_OEM_x4_plate.stl`.

---

## 4. Print settings

Tuned for a Creality K1C in Creality Print. Anything not listed stays at the default.

### 4.1 Y boots: PAHT-CF (Elegoo PAHT-CF)

**Prep**

| Setting | Value |
|---|---|
| Dry the filament | 80-85 °C for 8 h. Print from a sealed box with desiccant |
| Filament preset | Generic PAHT-CF |
| Plate | Smooth PEI with glue stick |
| Enclosure | Door closed, top lid fully seated |

**Filament settings**

| Setting | Value |
|---|---|
| Nozzle | 280 °C (first layer 285). Range 260-290 °C |
| Bed | 100 °C |
| Max volumetric speed | 8 mm³/s |
| Part fan | Off for the first 3 layers, then 10-30%, overhang fan 40% |
| Auxiliary / chamber fan | 0% |
| Retraction | 1.0-1.2 mm at 40 mm/s |

**Process settings**

| Setting | Value |
|---|---|
| Layer height | 0.2 mm. 0.16 mm for smoother sides |
| Wall loops | 5. This makes the spigots solid wall |
| Top / bottom shells | 5 / 5 layers |
| Infill | 25% gyroid. Anchor length at the default (400%), not 0 |
| Speeds | First layer 30, outer wall 60, inner wall 80, infill 90 mm/s |
| Acceleration | First layer 500, outer wall 3000, top surface 2000 |
| Seam | Aligned, wipe on loops on, seam gap 15% |
| Elephant foot compensation | 0.15 mm |
| Supports | Off. None needed |
| Brim | Outer brim only, 8 mm |
| Ironing | Off |

**Orientation and handling**
- Load the file as-is: carb ends on the bed, one Y per print.
- Leave it in the closed printer for about 30 minutes after it finishes, then remove it.
- No annealing needed.

### 4.2 Carb boots and couplers: TPU 95A

The same settings work for both parts.

**Prep**

| Setting | Value |
|---|---|
| Dry the filament | 55 °C for 4-6 h |
| Filament preset | Generic TPU |
| Plate | Smooth PEI with glue stick (as a release agent) |
| Enclosure | Door open, top lid off |

**Filament settings**

| Setting | Value |
|---|---|
| Nozzle | 228-230 °C. 220-225 if it strings, up to 235 if layers look weak |
| Bed | 45 °C |
| Flow ratio | 1.03 |
| Max volumetric speed | 4 mm³/s |
| Part fan | 60-100% after layer 3 |
| Auxiliary fan | 30% |
| Retraction | 0.6 mm at 25 mm/s |

**Process settings**

| Setting | Value |
|---|---|
| Layer height | 0.2 mm |
| Wall loops | 3 |
| Infill | 100%, internal solid infill pattern **concentric** (airtight) |
| Top / bottom shells | 5 / 5 layers |
| Speeds | First layer 20, outer wall 25 mm/s |
| Acceleration | 2000 |
| Seam | Aligned |
| Elephant foot compensation | 0.1 mm |
| Supports | Off. None needed |
| Brim | None |

**Orientation and batch size**
- Load the files as-is.
  - Carb boots: the 32 mm end on the bed.
  - Couplers: the carb end on the bed.
- Print 2-4 parts per plate, grouped close together. Printing all 8 at once causes heavy stringing.

**Cleanup**
- Remove strings with a quick heat-gun pass on low, about 10 cm away, plus flush cutters for thicker ones.
- Never sand or scrape the inside of a carb boot. A gouge there can leak air.
- Check every bore against a light for leftover strings.

---

## 5. Stress testing and verification

Every check below was run with code on the actual STL geometry, except where the text says it's an estimate.

### 5.1 Print integrity

- **Solid models:** every STL is a single closed, watertight solid, re-imported and checked in a separate geometry library.
- **Overhangs:** each part was sliced layer by layer and checked against the 45° rule. Nothing needs support. The only unsupported spots are short bridges (8 mm or less) and the tiny ceilings of engraved text and panel lines.
- **Lean angle:** the most any Y branch leans while printing is 45°.

### 5.2 Airflow

| Check | Result |
|---|---|
| One carb venturi (22 mm) | 380 mm² |
| Narrowest Y branch bore | 918 mm², **2.42 ×** one venturi |
| Trunk / pod spigot bore | 929 mm², **2.44 ×** one venturi and **1.22 ×** both venturis together |
| Coupler stop ridge | 35.5 mm, larger than the Y bore, so no restriction |

The Y is never the restriction. Its narrowest point is more than twice the carb's own throat. Even if both carbs on one Y drew at the same instant, the trunk is still larger than both venturis combined.

### 5.3 Strength and stiffness of the Y boots

Load case: a 200 g pod filter hanging off the Y, with the bike hitting a 5 g bump.

| Body | Solid mass | Bending stress per branch at 5 g | Sag at the pod |
|---|---|---|---|
| 40 mm brutalist / plain | 98 g / 70 g | 0.49 / 0.46 MPa | 0.03 / 0.02 mm |
| 48 mm brutalist / plain | 226 g / 184 g | 0.60 / 0.55 MPa | 0.04 / 0.03 mm |
| 52 mm brutalist / plain | 296 g / 247 g | 0.66 / 0.60 MPa | 0.05 / 0.04 mm |

- **Real printed weight:** the masses above are at 100% infill. With 5 walls and 25% gyroid, a 52 mm brutalist Y weighs roughly 175-190 g.
- **Bending:** under 1 MPa even at 5 g. Printed carbon-fiber nylon holds tens of MPa, even across its weakest direction (between layers), so the margin is more than 20 times.
- **Wall thickness:** at least 1.75-1.94 mm everywhere that matters (1st-percentile thickness measured on the mesh).
- **Crush resistance:** the thinnest tube section would only collapse at 734-1,468 kPa of suction. The Y sits on the filter side of the throttle, where suction is only a few kPa.
- **Heat:** PAHT-CF is a high-temperature nylon (Elegoo rates it to 194 °C). It holds its stiffness in moisture better than regular PA-CF, and it resists oil and fuel vapor. The Y sits in cool intake air.

### 5.4 Clearances

| Check | 40 mm | 48 mm | 52 mm |
|---|---|---|---|
| Gap between the left and right Y | 41 mm | 33 mm | 29 mm |
| Gap between the two couplers inside one Y | 28.8 mm | 28.8 mm | 28.8 mm |
| Gap between the two 80 × 95 mm pods | 34 mm | 34 mm | 34 mm |
| Outer branch vs the 40 mm version | (baseline) | about 9 mm closer to the frame | about 13 mm closer to the frame |

- **Frame tube position:** the model's frame tube was an estimate. The 40 mm version clears on the test bike.
- **Before printing a bigger size:** measure the current gap between the outer side of the angled carb 1 / carb 4 branch and the frame. Keep at least 3 mm spare after subtracting the numbers above.
- **Pod position:** the pods sit in exactly the same place on all three sizes.

### 5.5 Carb boots: vacuum and load

The carb boot is the part that sees real suction. Closed-throttle deceleration can pull up to about 80 kPa below atmospheric.

| Check (TPU 95A) | Room temperature | Hot (stiffness halved) |
|---|---|---|
| Suction it would take to collapse the boot, treated as an unsupported tube (worst case) | 225 kPa | 113 kPa |
| Margin over 80 kPa | **2.8 ×** | **1.4 ×** |
| Wall stress at a full 101 kPa | 0.39 MPa | 0.39 MPa |

- **Real margin is higher:** in reality the carb spigot and head stub sit inside the boot and support most of its length, so the true margin is much larger than the worst case above.
- **Wall stress:** 0.39 MPa is a tiny fraction of TPU's strength.
- **Weight:** the carb rack's weight is shared by four boots with 6-7 mm walls. The estimated shear stress is under 0.1 MPa.

### 5.6 Couplers

- **Suction:** they sit on the filter side of the throttle and only see a few kPa.
- **Collapse margin:** they would only collapse at 26 kPa (13 kPa hot), a 2.6-5 × margin over a generous 5 kPa.

### 5.7 Intake tuning (Helmholtz resonance)

- **Method:** each cylinder's air path was modeled with the Engelman Helmholtz method. Volumetric efficiency peaks near twice the piston frequency.
- **Engine data:** 58.5 × 50.6 mm bore and stroke, 9.0:1 compression, 85 cc effective volume per cylinder.
- **Unknowns:** the port and carb body lengths are unknown, so 4,000 random combinations were run across realistic ranges.

| Result | Value |
|---|---|
| Predicted tuning peak | **about 7,900-8,000 rpm** (range 7,600-8,300) |
| Stock engine | Peak torque 7,000-7,500 rpm, peak power 8,500 rpm |
| Outer vs inner branches | Outer branches (carbs 1 and 4) peak about 150 rpm lower |
| 40 vs 48 vs 52 mm body | No difference. Only the inside shape matters acoustically |

The peak lands between the stock torque and power peaks, a good spot for a street bike. A 30 mm bore version would move it to about 7,500 rpm for more midrange. This is a simplified model: it predicts where the effect lands, not how much power it adds.

---

## 6. Why it's stable

1. **Nothing restricts the air.** The narrowest point is 2.4 times the carb throat, so the Ys can't starve the engine.
2. **The loads are tiny.** Under 1 MPa of bending stress at 5 g, against a material rated in the tens of MPa. Sag is a few hundredths of a millimeter.
3. **The joints lock as well as clamp.** The coupler's stop ridge fixes the spacing, beads and grooves keep the parts from pulling apart, and band clamps make the seal. Vibration can't walk the parts loose.
4. **The flexible parts take the movement.** TPU couplers and carb boots absorb engine vibration, so the stiff nylon Y is never hard-mounted to anything that shakes.
5. **The materials suit where they sit.** Heat- and oil-resistant PAHT-CF sits in the cool airflow. Rubbery, airtight TPU goes where a seal is needed.
6. **The airtight parts print airtight.** 100% concentric infill makes the TPU parts solid, with no internal paths for air to leak through.
7. **No supports means clean geometry.** Every surface prints at 45° or less, so the sealing surfaces come out as designed.

---

## 7. Hardware

- **Couplers:** 8 × band clamps, 9 mm wide, 40-60 mm range (Norma W4 or similar), two per coupler.
- **Carb boots:** 8 × band clamps, 40-60 mm range, or the stock Honda clamps.
- **Pods:** 2 × 39 mm pod filters with their own clamps.
- **For the leak test:** a can of carb cleaner.

---

## 8. Installation

1. **Carb boots onto the head.** Check which end is which. The end that slides easily onto the carb outlet faces the carb.
2. **Carb rack into the boots.** This is the hardest step, even with stock rubber boots.
   - Loosen all the clamps.
   - Warm the boots with a hair dryer or a heat gun on low until they're warm, not hot.
   - Brush soapy water inside the carb end of each boot and on the carb spigots.
   - Start one end carb first, then rock the rack in across the others.
   - Push on the carb bodies, never on the linkage.
3. **Couplers onto the carb inlets.** The deeper (20 mm) end goes on the carb, until the inlet touches the stop ridge.
4. **Y boots into the couplers.** Push until the bead clicks into the groove. LEFT goes on carbs 1-2, RIGHT on carbs 3-4.
5. **Pods onto the Y spigots,** over the retention bead.
6. **Tighten every clamp** snug, about 2-3 N·m. Don't crush the TPU.
7. **Leak test:** at idle, spray a little carb cleaner around each carb boot and coupler. If the idle changes, that joint is leaking air.
8. **Jetting:** pods change the airflow, and most CB550s run lean on pods until they're re-jetted, usually with bigger main jets. Check the plugs on all four cylinders after a ride: tan is good, white is lean, black is rich.

---

## 9. Inspection and maintenance

- **After the first 2-3 rides:** re-check clamp tightness. TPU and nylon settle a little.
- **At every oil change:** check the carb boots for cracks, softening or sag, and redo the carb cleaner leak test.
- **Heat warning:** TPU 95A starts to soften around 50 °C, and the carb boots sit against a hot cylinder head. Replace them at the first sign of sagging or leaks.
- **Seam bumps on the spigots:** sand or scrape them flush so the couplers and pods seal properly.

---

## 10. Limitations and disclaimer

- **Fit:** confirmed on one 1978 CB550K. Check carb spacing, inlet size and frame clearance on your own bike before installing.
- **Analysis:** frame position, carb body length and port length were estimated in the analysis.
- **Tuning model:** simplified. Only a dyno or careful road testing shows the real power effect.
- **Material:** print only in the specified materials. PLA or PETG will soften near the engine.
- **Not certified:** these are custom parts, not certified or OEM. Install and tune at your own risk. A leaking intake can make the engine run lean and damage it.
- **California:** intake changes on road-registered bikes can fall under emissions rules.
