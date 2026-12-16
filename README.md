# MACHINA CORDIS

A fictional mechanical heart built in Blender. Watch the front flywheel turn once per beat as four pistons move, the titanium ventricles expand, and the iris valves snap open.

[Watch the 11.2-second edit with sound](output/machina-cordis-final.mp4) · [View the still render](output/machina-cordis-preview.png) · [Download the Blender scene](MACHINA-CORDIS.blend)

![Animated mechanical heart reactor with exposed flywheel and illuminated glass arteries](output/machina-cordis-final.gif)

The film cuts from the Blender viewport to a moving close-up, timed to a custom heartbeat rhythm. The editable scene loops **four beats in six seconds**. All motion is keyframed, so you can scrub through a beat without baking a simulation or downloading external textures.

## Open and play

1. Open [`MACHINA-CORDIS.blend`](MACHINA-CORDIS.blend) in Blender 5.2 LTS or newer.
2. Keep the timeline on frames `1–144`.
3. Press <kbd>Space</kbd> to play the heart and piston animation.
4. Switch to Material Preview or Rendered mode to see the finished materials and illuminated fluid lines.

### Inspect the first beat

In the Outliner, expand **02 — Heart core** and **04 — Pulse mechanisms**. Step through these frames to see how the parts move together:

| Frame | What to look for |
| --- | --- |
| 1 | The chambers and pistons are at rest. |
| 9 | The left ventricle expands more than the right. The pistons move inward and the iris vanes open 13°. |
| 15 | Both chambers contract slightly past their resting size as the pistons reverse. |
| 25 | The chambers, pistons and vanes return to their starting positions while the flywheel keeps turning. |

## Scene contents

The scene has 557 objects across seven collections, with 102 objects animated independently. The Eevee materials use procedural oxidation and anisotropic brushing to catch the light along worn metal edges.

<details>
<summary>Explore the mechanisms, instrumentation and materials</summary>

- Two independently animated titanium ventricles
- Four synchronized linear pulse actuators
- Eighteen animated iris vanes and a rotating 20-tooth timing wheel
- A second 16-tooth flywheel with six spokes, twin eccentric cam pins, and articulated connecting rods
- Dual hydraulic manifolds with eight pressure lines and independently lagging gauge needles
- Four manual atrial trim valves with modeled handwheels, stems, spokes, and feed lines
- A rotating 12-probe telemetry crown with copper winding, optical track, and fiber leads
- Dual avionics bays with processor packages, copper traces, phased indicators, and data channels
- An optical crank encoder and animated live-hemodynamics display with moving scan head
- Glass arteries with animated arterial and venous illumination
- Coiled pressure accumulators with calibration scales, cooling fins, and service harnesses
- Rear electrical bus rails, ceramic isolation stacks, solenoid leads, and restraint arms
- Inspection windows, diaphragms, fasteners, seals, and vessel couplings
- Layered servo armor, bolted access plates, a ribbed sternum rail, and machined actuator caps
- Instrument gauge, status lamp, warning markings, and serial plate
- Physically restrained titanium, oxidized bronze, gunmetal, rubber, glass, and fluid palette
- Procedural metal wear, Eevee lighting, practical luminaires, and a detailed laboratory backdrop

</details>

## Render a close-up

Run these commands from the repository root with Blender 5.2 LTS or newer. The examples use the default macOS executable path. If Blender is on your `PATH`, substitute `blender` for that path.

Try a single still first. This renders frame 48 with the [close-up camera](scripts/render_closeup_animation.py):

```bash
/Applications/Blender.app/Contents/MacOS/Blender \
  --background MACHINA-CORDIS.blend \
  --python scripts/render_closeup_animation.py -- \
  --preview output/closeup-frame-48.png
```

For video, install FFmpeg with `libx264` support and make sure `ffmpeg` is on your `PATH`:

```bash
/Applications/Blender.app/Contents/MacOS/Blender \
  --background MACHINA-CORDIS.blend \
  --python scripts/render_closeup_animation.py
```

This writes a silent **4.5-second** camera move to `output/machina-cordis-closeup.mp4` (frames 1–108 at 24 fps, 720 × 720, 32 samples). The script encodes temporary PNG frames as H.264 and removes them automatically. The viewport footage and heartbeat audio are part of the separate [final edit](output/machina-cordis-final.mp4).

## Rebuild the scene from Python

The [scene generator](scripts/build_machina_cordis.py) creates the geometry, materials, lighting and animation from scratch. Skip this step if you only want to play or render the included scene.

> [!WARNING]
> Rebuilding overwrites `MACHINA-CORDIS.blend` and `output/machina-cordis-preview.png`. Save any hand edits under a different name first.

```bash
/Applications/Blender.app/Contents/MacOS/Blender \
  --background \
  --factory-startup \
  --python scripts/build_machina_cordis.py
```
