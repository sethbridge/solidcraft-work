# Birthday Scene

A lifelike 3D reconstruction of a photograph: a toddler strapped into a high
chair reaching toward a birthday cake on a side table. Built in SolidCraft,
driven headless through the SolidCraft MCP server on a DGX Spark, at full
real-world scale (millimetres, Z up).

![birthday scene, front three-quarter](screenshot-front34.png)

## Scene contents

- **High chair** — dark splayed-leg frame with X-cross bracing (front and
  rear stretchers), footrest, seat pan, rear posts with top rail; red
  quilted seat and back cushions (quilt channels are real cut grooves; the
  through-cuts split the back cushion into puffy slabs); cream tray with a
  front lip, carried on two angled posts.
- **Toddler** — rounded torso in a cream sweater, pale-pink legs with feet
  resting on the footrest, head with short brown hair and eyes, white
  five-point harness (chest plate, shoulder straps, crotch strap with
  buckle). Right arm reaches toward the cake, left hand rests on the tray.
- **Cake table** — wooden table holding a white cake with twelve pink piped
  stripes and pink top/bottom borders, two lit candles with cone flames, on
  a clear footed glass plate (35% opacity) over a white doily; light-wood
  floor slab.

## Files

- Design: `birthday_scene.sc`
- Per-body measurement dump (78 bodies, 136.8 M mm³ total): `stats.txt`
- Renders: `screenshot-front34.png` (camera angle from the photo),
  `screenshot-side.png`, `screenshot-toddler.png`, `screenshot-cake.png`;
  the 1280×800 iso lives in [`../renders/`](../renders/birthday-scene-iso.png)

## Build notes

- 99 parametric features across 78 bodies, ~137 M mm³ total volume.
- Every stage was verified in-band: `measure` volume and bounding box
  compared against hand-computed numbers after each batch.
- The footrest initially floated 2 mm off the chair legs (verified by
  bounding-box overlap, not by eye) — widened and re-verified.
- Colours are per-body PBR appearances (hex + metallic/roughness/IOR);
  the glass plate uses opacity 0.35.
