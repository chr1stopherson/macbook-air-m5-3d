# MacBook Air 13-inch (M5, Midnight) — reference 3D model pack

Source: Apple's official USDZ download (`macbook-air-13in-midnight.usdz`, file date 2025-01-29),
converted losslessly to open formats with Blender 5.3 (native USD import → glTF/OBJ export).
Pose: **lid open**, tilted back ~70° from the deck plane. Units in the GLB: meters.

## Files

| File | What it is | Use it for |
|---|---|---|
| `macbook-air-13in-midnight.usdz` | Apple original (USDC binary + 20 PNG/JPG textures) | Apple AR / Quick Look / re-conversion |
| `macbook-air-13in-midnight.glb` | Single-file glTF 2.0 binary, textures embedded, 46 mesh objects, 70,610 verts / 107,848 tris | **The working file.** three.js / `<model-viewer>` / Blender / Unity / AI Studio Build apps |
| `macbook-air-13in-midnight.obj` + `.mtl` | Wavefront OBJ with materials | CAD/DCC fallback import |
| `renders/view_{front,side,top,iso,back,bottom}.png` | 1600×1200 EEVEE renders, one per axis | Feed to any vision model (Gemini included) that cannot read meshes |
| `macbook-air-13in-midnight-turntable.mp4` | 360° turntable video | Vision models that take video |
| `model_stats.json` | Machine-readable bbox / counts | Scripts, dimension checks |

## Measured dimensions (mm, from the mesh)

- Overall envelope, open pose: **304.61 W × 291.72 D × 205.19 H**
- Closed footprint (base case): **304.61 × 215.29**, case thickness 7.06 (Apple spec closed height 11.3 incl. deck)
- Trackpad: **128.53 × 80.30**, centered on deck
- Hinge barrel: Ø10.60 × 300.89 long, axis at y ≈ +108…+112, z ≈ −1.7…+8.9
- Lit display area (open pose, foreshortened): 290.78 × 177.69 (13.6" 16:10 panel per Apple spec)
- Left-side ports, opening sizes and centers along Y:
  - Thunderbolt/USB-C #1: 8.61 × 2.77 at y = +50.65
  - Thunderbolt/USB-C #2: 8.61 × 2.77 at y = +65.54
  - MagSafe 3: 11.06 × 1.20 at y = +84.06
  - 3.5 mm jack cluster on right side at x ≈ +151.8, y = +84.06
- Coordinate frame: X = width (left −), Y = depth (front −, hinge +), Z = up; origin at base-case center in X/Y.

## Giving this to Google AI Studio (aistudio.google.com)

Gemini models read **text, images, video, audio, PDF** — not mesh geometry. Three routes, in order of usefulness:

1. **Build / My Apps mode**: drag `macbook-air-13in-midnight.glb` into the workspace as an asset.
   Generated web apps load it with three.js or `<model-viewer>`:
   ```html
   <model-viewer src="macbook-air-13in-midnight.glb" camera-controls auto-rotate
                 style="width:100%;height:480px;background:#111"></model-viewer>
   ```
2. **Chat upload**: attach the six `renders/*.png` (or the turntable mp4) plus this README's
   dimension table as text. Vision then "sees" the exact product from every axis.
3. **Public URL route**: this repo is public, so any file can be referenced directly:
   `https://raw.githubusercontent.com/<user>/macbook-air-13-m5-3d-model/main/macbook-air-13in-midnight.glb`
   (or the GitHub blob page for viewer embeds). Pass that URL in chat or in a Build prompt.

For designing a physical product around the Mac, combine route 1 (visual truth) with the
dimension table above (numeric truth): envelope, trackpad, hinge axis and port centers are the
four things a shell/dock/stand must clear.
