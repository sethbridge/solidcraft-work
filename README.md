# SolidCraft Work

Designs built with [SolidCraft](https://github.com/tangency-labs/solidcraft),
driven through the SolidCraft MCP server. Each design keeps its sources in its
own folder; iso renders live in `renders/`.

| Design | Iso | Sources |
|---|---|---|
| [One-Inch Box](#one-inch-box) | ![one-inch box](renders/oneinchbox-iso.png) | [`oneinchbox.sc`](oneinchbox.sc) |
| [NYC Trading-Firm Skyline](#nyc-trading-firm-skyline) | ![skyline](renders/skyline-iso.png) | [`skyline/sc/skyline.sc`](skyline/sc/skyline.sc) |
| [Maldivian Triple-Frame](#maldivian-triple-frame) | ![triple frame](renders/maldivian-tripleframe-iso.png) | [`maldivian-triple-frame/`](maldivian-triple-frame/) |
| [Birthday Scene](#birthday-scene) | ![birthday scene](renders/birthday-scene-iso.png) | [`birthday-scene/`](birthday-scene/) |

## One-Inch Box

![one-inch box, iso](renders/oneinchbox-iso.png)

A plain box: 25.4 × 50.8 × 25.4 mm (1 × 2 × 1 in), one `solid.box` feature,
volume 32,774.13 mm³. Built headless on a DGX Spark in a single `batch` call
and verified in-band (`expect: {volume_mm3, bodies, bbox}`).

## NYC Trading-Firm Skyline

![skyline, iso](renders/skyline-iso.png)

Three real Manhattan towers at full real scale — Squarepoint (SOM, 183 m),
Jump (Foster + Partners, 308 m) and Hudson River Trading (RSHP, 329 m) —
refined over 10 cumulative review rounds to **15,956 bodies**
(4,150 + 4,519 + 6,847 + 440 site).

- Consolidated design: `skyline/sc/skyline.sc`
- Per-round saved designs, renders and measurement notes:
  [skyline/progression/](skyline/progression/)
- Full method, round-by-round table and final stats:
  [skyline/README.md](skyline/README.md)

## Maldivian Triple-Frame

![maldivian triple frame, iso](renders/maldivian-tripleframe-iso.png)

A parametric triple frame for three 11 13/16" × 15 13/16" ocean paintings:
beveled outer border, mid mullions, and 1/8" glass panels recessed into the
apertures. All key dimensions are user parameters, so painting size and frame
proportions scale the whole design.

- Design: `maldivian-triple-frame/maldivian_tripleframe.sc`
- Parametric foundation (13 linked parameters, no geometry):
  `maldivian-triple-frame/maldivian_parameters_foundation.sc`
- Design notes and parameter reference:
  [maldivian-triple-frame/README.md](maldivian-triple-frame/README.md)

## Birthday Scene

![birthday scene, iso](renders/birthday-scene-iso.png)

A lifelike reconstruction of a photograph at full real-world scale: a
toddler in a white five-point harness, strapped into a high chair with red
quilted cushions, reaching toward a birthday cake on a side table. Ninety-nine
parametric features across 78 bodies (~137 M mm³), each build stage verified
in-band against hand-computed volumes and bounding boxes.

- Design: `birthday-scene/birthday_scene.sc`
- Scene contents, files and build notes:
  [birthday-scene/README.md](birthday-scene/README.md)
- Per-body measurement dump: `birthday-scene/stats.txt`

## Renders

Everything in `renders/` is a SolidCraft GPU model render, 1280 × 800, standard
iso view, grid and axes off.
