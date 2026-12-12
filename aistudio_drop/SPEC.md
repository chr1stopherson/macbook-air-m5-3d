MACBOOK AIR 13-INCH (M5, MIDNIGHT) — MEASURED SPEC SHEET
Source: Apple official USDZ, mesh-measured. Origin = model center. X = width, Y = depth (front = -Y), Z = up. Units: mm.

ENVELOPE
  Closed footprint (base case):        304.61 W x 215.29 D
  Closed height (Apple official):       11.30
  Open envelope (as modeled):          304.61 W x 291.72 D x 205.19 H
  Lid assembly outer shell:            304.60 W x 203.17 H (tilted, as modeled)
  Active display area (lit):           290.78 W x 177.69 H (tilted, as modeled)
  Screen diagonal (Apple official):    345.44 (13.6", 16:10)

BASE
  Bottom case slab:                    304.61 W x 215.29 D x 7.06 T   (z -5.21 .. +1.85)
  Inner tray:                          302.01 W x 213.13 D x 6.23 T
  Rubber feet plane (lowest point):    z = -7.47
  Keyboard deck top surface:           z = +1.85 .. +2.10
  Key well recess:                     275.26 W x 185.95 D
  Keycaps top plane:                   z = +1.95
  Trackpad:                            128.53 W x 80.30 D, centered on X, y -102.63 .. -22.33
  Trackpad surface z:                  +1.04 .. +1.75

HINGE
  Hinge barrel:                        300.89 L x 10.60 D x 10.60 H   (y +108.30 .. +112.42, z -1.71 .. +8.89)
  Hinge axis height above feet plane:  ~11.0
  Lid open angle as modeled:           ~120 deg from deck

PORTS (left side, x = -152.3 face; openings measured on mesh)
  Thunderbolt/USB-C #1:                8.61 W x 2.77 H opening, y +46.35 .. +54.95, recess depth 3.51
  Thunderbolt/USB-C #2:                8.61 W x 2.77 H opening, y +61.24 .. +69.84, recess depth 3.51
  MagSafe 3:                           11.06 W x 1.20 H opening, y +78.53 .. +89.59
  3.5 mm headphone jack:               3.90 dia, right side x +152.3, y +82.10 .. +86.02
  (port cluster recess depth behind face: 5.13 max)

CAMERA
  Notch assembly at lid top center:    x -1.42 .. +1.43, z +188.98 .. +191.66 (as modeled, tilted)

MESH BUDGET
  Mesh objects: 46   Vertices: 70,610   Triangles: 107,848   Textures: 20 PNG/JPG embedded in USDZ

CLEARANCE GUIDANCE (design around the machine)
  Side clearance to port face:         keep >= 6 mm beyond x = +/-152.3 for cable bend radius
  Rear clearance to hinge barrel:      keep >= 12 mm beyond y = +112.42 for lid sweep + heat
  Front lip:                           deck front edge at y = -107.64; do not block trackpad reach (y -102.6 .. -22.3)
  Lid sweep:                           lid travels from z +1.85 (closed) to z +197.72 (open as modeled); reserve a wedge of ~120 deg behind the hinge axis
  Foot plane:                          product base must sit >= 7.47 below deck origin or raise the Mac on it
