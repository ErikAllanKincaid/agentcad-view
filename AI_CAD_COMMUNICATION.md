# Communicating CAD Intent to an AI Agent

How do you tell an AI what to model when the AI has no eyes?
This document catalogs the techniques that work, ranked by
effectiveness in the agentcad ecosystem.

---

## Tier 1: Parametric Dimensioning (Always Use This)

This is the highest-bandwidth channel. Give explicit numbers for
every degree of freedom. The AI writes these as top-level variables
in the build123d script, which makes them discoverable via agentcad's
`--params` override system.

### Good vs Bad

```
Bad:  "Make a rounded enclosure."
Good: "A box with interior 60 x 40 x 25 mm, wall thickness 2 mm,
       floor thickness 2 mm, fillet radius 3 mm on all vertical
       edges, with a press-fit lid 2 mm thick with a 1.5 mm
       locating lip. Zero clearance on the lip."
```

### What to specify

- Overall bounding dimensions (exterior x, y, z)
- Wall/shell thickness
- Feature sizes (hole diameters, screw boss IDs/ODs, rib thicknesses)
- Positions relative to a named origin or feature
- Radii and chamfer sizes
- Angles
- Clearances and tolerances (press-fit / slip-fit / sliding)
- Material thickness

### Why this is Tier 1

Every number becomes a Python variable. The AI can read it, change it,
and agentcad can override it at the command line:

```bash
agentcad run script.py --output test --params "WALL=3,FILLET_R=5"
```

---

## Tier 2: Topology Reports as "Vision"

Agentcad's `inspect` command gives the AI a structured report of
what a shape actually contains. This is the closest thing the AI
has to looking at the object.

```
agentcad inspect v13_final/output.step
```

Returns:
```json
{
  "solid_count": 2,
  "shell_count": 2,
  "shells": [{"closed": true, "face_count": 15},
             {"closed": true, "face_count": 15}],
  "face_count": 30,
  "edge_count": 72,
  "free_edge_count": 0,
  "is_valid": true
}
```

The AI reads this and knows:
- There are 2 solids and 2 shells (base + lid -- correct)
- Both shells are closed (watertight -- good for printing)
- 30 faces total, 72 edges, no free edges
- The shape is valid

With `--ids`, it gets every face and edge by ID, which lets it
target specific features in edit scripts.

### What the AI deduces from topology

| Signal | Meaning |
|--------|---------|
| solid_count == expected part count | No missing/unexpected bodies |
| solid_count == 0 | Boolean subtraction ate everything |
| shells[*].closed == false | Open surface, not a solid |
| free_edge_count > 0 | Bad boolean, non-manifold |
| is_valid == false | Non-manifold geometry |
| face_count changed | Likely a fillet/chamfer/boolean changed topology |
| face_orientations asymmetry | Normal (OCCT import artifact) |

---

## Tier 3: Metric Deltas as "What Changed"

Running `agentcad run` automatically diffs against the previous
successful version. The output JSON includes `metrics` with:

```json
{
  "volume": 25039.9557,
  "surface_area": 22647.7345,
  "center_of_mass": {"x": 0.0, "y": 0.0, "z": 2.6893},
  "dimensions": {"x": 64.0, "y": 44.0, "z": 29.0}
}
```

The AI compares these across runs:

| Delta | What it likely means |
|-------|---------------------|
| Volume changed | Overall size changed, or features added/removed |
| Surface area changed without volume change | Surface detail changed (fillets, threads) |
| Center of mass shifted | Asymmetric feature added/removed |
| Dimensions changed | Bounding box grew/shrunk |
| Face count changed | Fillet/chamfer/boolean topology change |
| Solid count changed | Bodies fused or separated |

This is the visual feedback loop in numeric form. The AI "sees" the
effect of its code change.

---

## Tier 4: Per-Part Breakdown (Structural Vision)

Agentcad reports each `show_object()` call as a separate part with
its own metrics. This tells the AI:

- How many logical parts exist
- The volume and dimensions of each part
- Whether parts overlap or are positioned correctly
- Individual face/edge counts

If part 0 (base) has volume 15,823 and part 1 (lid) has volume 9,216,
the combined volume should be 25,039. If the combined is less, the
parts overlap or intersect.

---

## Tier 5: Viewier.html and Preview PNGs (Human-Mediated Vision)

The viewer.html and preview PNGs are less useful to the AI directly
(an AI cannot "see" a PNG), but they serve two critical functions:

1. **Human-in-the-loop** -- The human opens the viewer, sees the
   problem, and tells the AI what to fix in natural language.

2. **Future capability** -- If the AI gains vision capabilities,
   the render pipeline is already in place. The `--render` flag
   produces PNGs from arbitrary camera angles, and the viewer
   includes per-part views.

### Current workaround

The AI can ask the human: "Open `v{N}_{label}/viewer.html` in a
browser and tell me what looks wrong." The human describes what
they see, and the AI translates that back into parameter changes.

---

## Tier 6: Feature Tagging in Code

Instruct the AI to label features with comments that it can later
find and edit:

```python
# @feature: mounting_flange
flange = Box(30, 10, 4)
flange = fillet(flange.edges().filter_by(Axis.Z), 2)

# @feature: screw_holes
hole = Cylinder(radius=1.5, height=10)
for pos in [(-10, 0), (10, 0)]:
    base -= hole.translate((pos[0], pos[1], 0))
```

On the next iteration, the AI searches for `@feature:` markers to
find the exact code that needs changing. This is essential when the
script grows beyond ~50 lines.

---

## Tier 7: Vector Sketches (DXF/SVG)

For 2D profiles that are hard to describe with numbers (complex
curves, logos, ergonomic contours), provide a DXF or SVG file.
The AI can reference it in the build123d script:

```python
from build123d import import_dxf
profile = import_dxf("profile.dxf")
extruded = extrude(profile, amount=10)
```

This requires the file to be in a path accessible to the script
(project root). The AI does not interpret the DXF visually -- it
trusts the geometry kernel to import it correctly.

---

## Tier 8: Multiple Modalities Combined (Most Effective)

The most effective communication combines several tiers:

```
Human: "I need a junction box with interior 80 x 60 x 30 mm.
        Wall thickness 2.5 mm. Four mounting bosses in the
        corners, 4 mm ID, 8 mm OD. The lid should have a
        recessed lip, 2 mm deep, with 0.2 mm clearance.
        Here is a photo of the target form factor."
        [attaches photo]

AI:    [writes script, runs it]
       "Here is v1. The bounding box is 85 x 65 x 34.5 mm.
        Volume is 42,318 mm^3. Two solids. Let me verify
        the bosses are in the corners..."

       [checks inspect output]
       "The bosses are at positions (30, 20), (-30, 20),
        (30, -20), (-30, -20) from center. They are
        4 mm ID, 8 mm OD, 10 mm tall."

Human: "The fillet radius looks too small. Make it 5 mm."

AI:    [changes FILLET_R from 3 to 5, reruns]
       "Updated. Face count changed from 42 to 54
        (expected for larger fillets). Volume slightly
        reduced to 41,942 mm^3 due to more corner rounding."
```

The photo gives the AI style context (rounded vs sharp, color,
material, overall proportion feel). The dimensions give exact
constraints. The topology report confirms the structure. The
metric deltas confirm the edit. The human's natural-language
feedback closes the loop.

---

## Summary: The Communication Stack

```
Layer 8: Human natural language feedback
Layer 7: Reference images / photos (future: AI vision)
Layer 6: Vector files (DXF, SVG)
Layer 5: Feature tags in code
Layer 4: Viewer.html (human-mediated) + --render PNGs
Layer 3: Per-part metrics (structural breakdown)
Layer 2: Metric deltas between versions (what changed)
Layer 1: Topology report (inspect -- what exists)
Layer 0: Parametric dimensions (the ground truth)
```

The AI trusts Layer 0 most. It uses Layers 1-4 to verify. It uses
Layers 5-8 for human collaboration.

---

## Limitations

- The AI cannot visually inspect a PNG or STL directly (today).
  It relies on the human or on numeric summaries.
- Topology reports do not capture aesthetics, surface finish, or
  subtle curvature. Those must come from the human.
- Metric deltas are lossy -- two different shapes can have the
  same volume and bounding box.
- Feature tags are only as reliable as the AI's code parsing.
  Renaming variables breaks the tag link.
- DXF/SVG imports are blind trust. If the file is wrong, the
  geometry is wrong, and the AI may not detect it without a
  topology change.
