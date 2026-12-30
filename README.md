# LUTEC Doblo (6943701125) turns off after 1–2 seconds: 3D-printed light shield

**🇩🇪 [Deutsche Version dieser Anleitung](README_DE.md)**

Does your LUTEC Doblo solar wall light (item no. 6943701125) turn on in the dark and go off again after a second or two? In this case, the light was blinding its own solar panel. This 3D-printed shield fixed it, with no changes to the electronics.

**Print file:** [light-shield-v3.3mf](models/light-shield-v3.3mf) or [light-shield-v3.stl](models/light-shield-v3.stl)

**Also on MakerWorld:** [LUTEC Doblo Solar Light Fix](https://makerworld.com/en/models/3974121-lutec-doblo-solar-light-fix-shield-6943701125)

| | |
|---|---|
| Light | LUTEC Doblo, item no. 6943701125, 12 W LED, IP44, 3.7 V / 1500 mAh battery |
| Tested printer | Bambu Lab X1 Carbon (X1C), with PLA (fit tests) and Bambu ASA (v3) |
| Material | PLA for fit tests, ASA for the final part |
| Status | 27 Dec 2026: v3 printed in Bambu ASA, fits and works perfectly. |

## 1. Problem statement

In the dark, the light turned on and went off again after 1–2 seconds. With a makeshift shield around the solar panel, it worked normally.

**Cause:** optical feedback. The light apparently uses its solar panel to tell day from night. No separate light sensor was visible on the circuit board.

1. It gets dark and the light turns on.
2. Its light reaches the panel directly above the diffuser.
3. The electronics take this for daylight and switch off.

**Constraints:** The panel is fixed in place. The shield should shade it as little as possible during the day, rain must drain off, and the part must fit the X1C. Gluing is acceptable.

## 2. Cardboard prototypes

### Upright collar

![Cardboard collar standing up around the solar panel](images/01-cardboard-upright.jpg)

About 4.5–5 cm tall, at the front and both sides, open towards the wall.

- **Result:** The light stays on, which confirms the cause.
- **Drawback:** The tall walls can cast shadows on the panel during the day.

### Flat brim

![Flat cardboard brim around the top edge of the light](images/02-cardboard-flat.jpg)

The cardboard lies flat around the top edge and blocks light from travelling upwards.

- **Result:** This works too.
- **Advantage:** Nothing rises above the panel. This principle became the basis for the 3D model.

## 3. Getting the edge to fit

The first dimensions came from photos of a folding ruler. Thin test prints checked the fit before the full shield was printed.

### Fit ring v1: too tight

![Green fit ring jamming at the front, with its arms spreading towards the back](images/03-fit-ring-v1.jpg)

The ring jammed at the front of both sides, and its arms spread towards the back. The dimensions were recalculated using the ring as a scale in the photo:

| Dimension | v1 | from v2 |
|---|---|---|
| Lamp head width | 147 mm | **149 mm** |
| Lamp head depth | 87 mm | **91 mm** |
| Clearance per side | 0.5 mm | **0.8 mm** |
| Inner width of the shield | 148 mm | **150.6 mm** |
| Lamp corner radius | 10 mm | 10 mm |

### Full-size template v2: fits

Instead of another narrow ring, the next test was a 1.2 mm thin template with the complete footprint. It hardly bends and can also be used for the light test.

![Template sitting against the lamp edge, with a small step at the back](images/04-template-fit.jpg)

![Mounted light shining in the dark with the green template](images/05-template-light-test.jpg)

- **Fit:** It fits.
- **Light:** The light stays on, so a 46 mm brim is wide enough.
- **Improvement:** The arms should be about 1 mm longer at the back. This is included in v3.

## 4. Final version v3

**Result:** printed on the X1C in Bambu ASA, fits and works perfectly. The light stays on.

![Mounted light with the dark v3 shield, seen from the front and below](images/07-mounted-front.jpg)

| | |
|---|---|
| ![Mounted light with the v3 shield, seen from below left](images/08-mounted-left.jpg) | ![Mounted light with the v3 shield, seen from below right](images/09-mounted-right.jpg) |

*The v3 shield on the wall.*

![Four views of the 3D model of the shield on the light](images/06-model-v3.png)

| Feature | Value |
|---|---|
| Outer dimensions | 242.6 × 135.8 × 8 mm |
| Brim width | 46 mm at the front and sides |
| Gap to the wall | 2 mm (previously 3 mm) |
| Thinnest wall | 1.4 mm |
| Weight | about 58 g of ASA |

**Design**

- **Slope:** The top slopes outwards. The valleys between the 24 rays carry rain away.
- **Drip groove:** A groove on the underside is meant to stop water from creeping back to the light.
- **Wall gap:** Water can run down behind the shield, and it does not hit the rough plaster.
- **Glue pocket:** A 0.6 mm deep pocket for silicone runs around the inside.

### Recommendations for printing in ASA

The 3MF file only contains walls, infill and layer height. **It does not include an ASA profile**, so everything else must be selected in Bambu Studio.

| Setting | Recommendation |
|---|---|
| Printer | Bambu Lab X1 Carbon, 0.4 mm nozzle |
| Filament profile | "Bambu ASA" (tested), or "Generic ASA" for other brands |
| Color | dark and opaque, e.g. anthracite |
| Process profile | "0.20mm Standard" |
| Walls / infill | 3 / 20 % (included in the 3MF) |
| Build plate | e.g. Textured PEI, matching the plate in the printer |
| Supports | none |
| Adhesion | Bambu glue stick on the build plate |
| Print brim | none, not needed with the glue stick |
| Orientation | flat side on the bed, rays facing up, centered on the plate |

**Before printing**

- Dry the filament if it has been open for a while. Damp ASA strings and its layers bond less well. See the spool for temperature and time.
- Degrease the build plate and apply a thin, even layer of Bambu glue stick to the print area. No print brim is needed then, and the inner edge stays clean for a good fit.
- Check after slicing: the filament should be ASA and the bed at about 90–100 °C. At 55–65 °C, PLA is still selected.

**During and after printing**

- Keep the door and lid closed and avoid drafts.
- Ventilate the room well and do not stay next to the printer, as ASA gives off fumes while printing.
- Let the part cool down slowly with the door closed before removing it from the plate.

**If corners lift:** Clean the plate, reapply the glue stick, and preheat the chamber with the heated bed for about 10–15 minutes before starting.

PLA is only suitable for tests because it softens in the sun.

### Installation

1. Wash off any glue stick residue with water, let the shield dry, and test the fit without silicone. ASA shrinks slightly more than PLA.
2. Degrease the surfaces to be glued.
3. Place the light and the shield upside down on a flat surface so that their tops are flush.
4. Glue with neutral-cure silicone. Nothing may stick out at the top, or water will collect there.
5. Let it cure for about 24 hours, then mount the light.

### Still open

- So far, only a simulation shows how the water drains.
- Snow load and the durability of the glue joint have not been checked. If the light hangs above a walkway, have someone qualified look at how it is attached.

## 5. Files

| File | Purpose |
|---|---|
| [light-shield-v3.3mf](models/light-shield-v3.3mf) | **Final version**, with walls, infill and layer height |
| [light-shield-v3.stl](models/light-shield-v3.stl) | Final version without settings |
| [light-shield-v2.3mf](models/light-shield-v2.3mf), [light-shield-v2.stl](models/light-shield-v2.stl) | Previous version with arms 1 mm shorter, leaving a 3 mm gap to the wall. Not printed, v3 is recommended |
| [fit-template-v2.stl](models/fit-template-v2.stl) | Full-size template, 1.2 mm thin, to check the fit first. Its arms are 1 mm shorter than v3 |

## License

© 2026 [ma-world](https://github.com/ma-world). Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), see [LICENSE](LICENSE).

You may print, share and adapt the files if you give credit and publish adapted versions under the same license. **Commercial use, such as selling prints, requires my permission.** Please open an issue to ask.

---

This is a private hobby project and is not affiliated with LUTEC. Build and use it at your own risk.
