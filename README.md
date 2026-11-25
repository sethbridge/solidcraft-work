# One-Inch Box

A simple rectangular solid built with [SolidCraft](https://github.com/tangency-labs/solidcraft)
0.48.1, headless, on a DGX Spark.

## Dimensions

| Dimension | Value |
|---|---|
| Width (Y) | 25.4 mm (1 in) |
| Length (X) | 50.8 mm (2 in) |
| Height (Z) | 25.4 mm (1 in) |
| Volume | 32,774.13 mm³ |

Body: `OneInchBox` (feature 1, `solid.box`), origin corner at `(0, 0, 0)`.

## Renders

| Iso | Front |
|---|---|
| ![iso](renders/oneinchbox-iso.png) | ![front](renders/oneinchbox-front.png) |
| Top | Right |
| ![top](renders/oneinchbox-top.png) | ![right](renders/oneinchbox-right.png) |

All renders: 1280×800, GPU (NVIDIA GB10, Vulkan hardware tier), model view.

## How it was made

The design was modeled through the SolidCraft MCP server running headless on the
Spark (SSH as the stdio transport), not by hand:

```bash
# one command, verified with expect{} in the same call
solidcraft-cli mcp --headless --render-gpu
#   batch → solid.box {length: 50.8, width: 25.4, height: 25.4}
#   screenshot → iso / front / top / right
```

Volume and bounding box were checked in-band (`expect: {volume_mm3: 32774.128,
bodies: 1, bbox: …}` → `ok: true`).

## Open it

```bash
solidcraft-cli run --in oneinchbox.sc --out box.stp   # or open in the app
```
