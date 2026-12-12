# MacBook Air 13-inch (M5) — measured spec sheet

Source geometry: `macbook-air-13in-midnight.usdz` (Apple official download), converted to
`macbook-air-13in-midnight.glb` / `.obj`. All measurements below are taken from the mesh,
not from marketing pages. USDZ/GLB units are **meters** (1 unit = 1 m); values are given in mm.

Coordinate system (as exported): origin at the centre of the base, **X = width**,
**Y = depth** (front edge = −Y, hinge = +Y), **Z = up**. Model is in the *open* pose.

## Envelope

| Quantity | Value |
|---|---|
| Open-pose bounding box | 304.61 × 291.72 × 205.19 mm (W × D × H) |
| Closed footprint (base case) | 304.61 × 215.29 mm |
| Base case thickness (bottom slab) | 7.06 mm |
| Closed height, Apple spec reference | 11.3 mm |
| Closed size, Apple spec reference | 304.1 × 215.0 × 11.3 mm |
| Mass, Apple spec reference | 1.24 kg |
| Display, Apple spec reference | 13.6" Liquid Retina, 2560 × 1664, 16:10 |

## Lid / display stack (4 nested shells, open pose)

| Shell | Size (mm) | Z range |
|---|---|---|
| Outer lid shell | 304.60 × 81.26 × 203.17 | −5.45 … 197.72 |
| Bezel / mid frame | 302.99 × 73.02 × 201.03 | −3.89 … 197.14 |
| Display panel | 301.25 × 68.41 × 187.97 | 8.27 … 196.24 |
| Cover glass | 290.78 × 64.66 × 177.69 | 13.63 … 191.32 |
| Camera notch cluster | ≈2.85 × 1.74 × 2.68 | 188.98 … 191.66 (top centre) |

## Hinge

| Quantity | Value |
|---|---|
| Barrel length | 300.89 mm |
| Barrel section | 4.12 × 10.60 mm |
| Position | Y = 108.30 … 112.42, Z = −1.71 … 8.89 |

## Deck

| Quantity | Value |
|---|---|
| Keyboard well | 275.26 × 185.95 mm, Z = −6.56 … −5.66 |
| Key field | 273.45 × 108.65 mm, Z = 0.49 … 1.95 |
| Keycaps (top surface) | Z = 1.95 |
| Trackpad | 128.53 × 80.30 mm, centred, Z = 1.04 … 1.75 |
| Trackpad click plate | 9.38 × 9.38 mm outline at Y = 79.37 … 88.75 |
| Power / Touch ID key | 16.53 × 16.02 mm at X = 123.52 … 133.40 |

## Ports (left side, X ≈ −152; openings measured at the skin)

| Port | Opening (mm) | Centre Y |
|---|---|---|
| Thunderbolt / USB-C #1 | 8.61 × 2.77 (recess depth 3.51) | +50.65 |
| Thunderbolt / USB-C #2 | 8.61 × 2.77 (recess depth 3.51) | +65.54 |
| MagSafe 3 | 11.06 × 1.20 | +84.06 |
| 3.5 mm jack | right side cluster, X ≈ +151.8, Y = 78.53 … 89.59 | +84.06 |

## Mesh budget

46 mesh objects, 70,610 vertices, 107,848 triangles, PBR textures embedded
(20 PNG/JPG maps inside the USDZ).

## Files in this pack

- `macbook-air-13in-midnight.usdz` — Apple original (source of truth)
- `macbook-air-13in-midnight.glb` — glTF 2.0 binary, textures embedded, metres, Y-up
- `macbook-air-13in-midnight.obj` + `.mtl` — universal fallback
- `renders/view_{front,side,top,iso,back,bottom}.png` — 1600 × 1200 EEVEE stills
- `macbook-air-13in-midnight-turntable.mp4` + `turntable_frames/f0001…f0180.png` — 360° spin, 30 fps
- `model_stats.json` — machine-readable bbox/counts
- `viewer.html` — local orbit viewer (three.js + GLTFLoader)
