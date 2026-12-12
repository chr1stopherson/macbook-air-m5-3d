# AI Studio drop bundle — MacBook Air 13-inch (M5, midnight)

Source: Apple official `macbook-air-13in-midnight.usdz` (USDZ = USDC geometry + PNG/JPG textures).
Converted with Blender 5.3 (USD import → glTF/STL export). All numbers measured from the mesh, origin at model center, X = width, Y = depth (front = -Y), Z = up, units mm unless noted.

## What to drop, in order of usefulness

### Tier 1 — guaranteed to be understood (chat + Build mode)
- `renders/view_front.png`, `view_side.png`, `view_left.png`, `view_back.png`, `view_top.png`, `view_bottom.png`, `view_iso.png`
  1600x1200 EEVEE renders, one per axis + iso. Gemini vision reads these directly. Drag all seven into the chat or the Build sidebar.
- `turntable.mp4` — 360° turntable, 180 frames. Gemini watches video; use it when you want motion/hinge context.
- `SPEC.txt` — every measured dimension in plain text. Paste it into the prompt or attach as a file; this is the number sheet for designing around the machine.
- `model_stats.json` — same data machine-readable (bbox, vertex/triangle counts, part list source).

### Tier 2 — drop as project asset, app loads it at runtime
- `macbook-air-13in-midnight.glb` (8.1 MB, glTF 2.0 binary, PBR textures embedded)
  This is THE 3D format for AI Studio Build / My Apps: the generated web app loads it with three.js or `<model-viewer>` and renders the real geometry in the browser. Drag it into the Build sidebar as an asset and tell the model "load /macbook-air-13in-midnight.glb in the viewer".
  It is also the best single file to hand any 3D tool (Blender, Unity, Unreal, web).

### Tier 3 — try it, expect rejection
- `macbook-air-13in-midnight.stl` (5.4 MB, triangulated, no materials)
  Only useful if the uploader accepts arbitrary binaries and you want print-ready geometry. Naive geometry, no textures.
- The original `.usdz` (in the parent folder) — Apple/AR only; nothing in AI Studio parses USDZ.

## Why not just drop the .usdz
Gemini's multimodal input is text, images, audio, video and PDF. There is no 3D-mesh input channel, so USDZ/GLB/OBJ are never "seen" by the model — they are only useful as assets an app the model writes can load, or as the source of the renders/numbers above.

## Suggested prompt to paste with the drops
"Attached: seven orthographic+iso renders, a 360 turntable video, and SPEC.txt with measured dimensions of my MacBook Air 13-inch M5 (midnight), plus the GLB asset for the viewer. Design <YOUR PRODUCT> to fit around this exact machine: use SPEC.txt numbers for clearances, the renders for surface language, and load the GLB in the app preview so I can check fit in 3D."
