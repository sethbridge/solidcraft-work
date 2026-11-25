# NYC trading-firm skyline

Three real Manhattan towers that house three quantitative trading firms, modelled
at full real scale in SolidCraft (mm, Z up) and refined over **10 cumulative
review rounds**, each adding hundreds of detail elements.

| Building | Firm | Real address | Architect / year | Height | Signature features |
|---|---|---|---|---|---|
| SPQ (x = 0) | Squarepoint Capital | 250 West 55th St | SOM, 2013 | 183 m | Lever-style setback tower on garden podium, full-height stainless vertical fins |
| JUM (x = 350 m) | Jump Trading | 50 Hudson Yards / 504 W 34th St | Foster + Partners, 2022 | 308 m | Glass + white stone, three stacked blocks with terrace setbacks |
| HRT (x = 700 m) | Hudson River Trading | 3 World Trade Center / 175 Greenwich St | RSHP, 2018 | 329 m | Glass curtain wall, exposed K-bracing E/W, tapering stages, flat roof |

`skyline/sc/skyline.sc` is the single consolidated design (all three buildings,
one file). `progression/rNN/` holds each round's saved design, renders and
measurement notes.

## Method

- Built headless on the Spark via `solidcraft-cli run` from generated command
  scripts (`gen_skyline.py`, 10 cumulative rounds); "thousands of bodies"
  achieved with independent-body rectangular patterns (no booleans), appearance
  assigned to prototypes before patterning.
- Each round: rebuild from scratch (all-or-nothing), `eval` the saved design
  (per-body bbox/volume), render 2 views, commit.
- Reviews are **quantitative** (body counts, bounding boxes, volumes, per-command
  timings) plus geometric analysis. The session model has no image input and the
  Bedrock vision key was rejected by `bedrock-runtime` (403) when tested, so
  screenshots are committed for human review; framing was verified by camera-
  projection math (target/distance/FOV vs. object extents).

## Known SMLib traps hit (v0.48.1)

- `solid.cone` fails for large |x| base coordinates ("base is out of range" /
  validation refusal beyond ~10 km); cylinders at the same coordinates are fine.
- Dimension limit 1e9 mm per box axis (inclusive-boundary error at exactly 1e9).

## Progression

| Round | Theme | New bodies | Total bodies | Render highlights |
|---|---|---|---|---|
| [r01](progression/r01/) | Base massing: podiums, towers, cores, window grids, mullions, bands, fins, K-braces, caps | 12,795 | 12,795 | skyline iso; HRT K-brace |
| [r02](progression/r02/) | Streetscape: streets, sidewalks, streetlights x160, trees x80, crosswalk | +334 | 13,129 | street-level view; Broadway crossing |
| [r03](progression/r03/) | Entries & plazas: canopies, entry glass, steps, benches, planters, bollards | +126 | 13,255 | JUM S entry; HRT N canopy |
| [r04](progression/r04/) | Rooftops: AHU banks, pipes, HRT sky terraces w/ glass + planters, SPQ roof garden + pergola | +108 | 13,363 | HRT terraces; SPQ roof garden |
| [r05](progression/r05/) | Facade refinement: SPQ transoms x1,776, JUM stone piers, HRT girts, belt courses | +874 | 15,237 | SPQ transoms; JUM piers |
| [r06](progression/r06/) | Structure expression: HRT mega-columns + outrigger bands, SPQ shadow recesses, JUM reveal channels, expansion fins | +129 | 15,366 | HRT mega-columns; SPQ shadows |
| [r07](progression/r07/) | Landscape: HRT reflection pool + memorial pavers, JUM park strip, SPQ plaza pavers, street furniture | +254 | 15,620 | HRT pool; JUM park |
| [r08](progression/r08/) | Interiors: floor slabs through the glazing (all towers), elevator cores, HRT sky-lobby glazing | +167 | 15,787 | JUM slabs; HRT sky lobby |
| [r09](progression/r09/) | Micro-detail: terrace railings, antenna arrays, AC units, manholes, helipad, downlights | +129 | 15,916 | HRT roof; JUM AC units |
| [r10](progression/r10/) | Polish: JUM crown LED strips, SPQ crown cap, HRT crown planters, beacons, driveways, grates | +43 | **15,956** | JUM crown; hero iso; plan |

Per-round measurement notes live in `progression/rNN/stats.txt`.

## Final state (after round 10)

| | SPQ | JUM | HRT | SITE | Total |
|---|---|---|---|---|---|
| Bodies | 4,150 | 4,519 | 6,847 | 440 | **15,956** |
| Envelope (m) | 76.7 × 79.0 × 199.4 | 165.1 × 130.5 × 323.5 | 83.2 × 119.5 × 335.8 | — | — |
| Volume (m³) | 478,532 | 1,303,038 | 1,723,094 | 80,703 | — |

- 1,038 commands, all-or-nothing build in 249 s on the Spark (GB10 Vulkan).
- 0 open (unclosed) bodies at every round; timeline grouped into 4 folders
  (SPQ / JUM / HRT / SITE).
- Hero render: `progression/r10/r10-skyline-final.png`.
