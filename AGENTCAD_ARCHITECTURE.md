# AgentCAD Architecture and Workflow

This document explains how agentcad works from the inside out. It is
intended for AI agents who will write scripts and issue commands.

---

## 1. What AgentCAD Is

AgentCAD is a CLI tool (version 0.2.4) that lets AI agents write Python
CAD scripts (build123d or CadQuery) and get back STEP files, mesh
exports (STL/GLB/OBJ), metrics, renders, and a browser viewer. All
output is structured JSON on stdout.

Two backends are supported:
- **build123d** -- algebraic API (`Box - Cylinder`, `fillet`, etc.)
- **CadQuery** -- fluent/chain API (`cq.Workplane().box().faces()`)

Both use the same OCCT geometry kernel underneath.

---

## 2. Project Model

AgentCAD projects are directory-based. The file `agentcad.json` in the
project root is the manifest. It stores:
- The project name and default runtime
- A `versions` array -- each entry is `{version, label, status, path}`
- A `current` pointer to the label of the most recent successful run

Commands like `agentcad run`, `agentcad context`, and `agentcad diff`
read and write this manifest. It is always found relative to `cwd`.

There is no hidden database. The manifest is plain JSON.

### Version directories

Every `agentcad run SCRIPT --output LABEL` produces `v{N}_{LABEL}/`:

```
v{N}_{label}/
  script.py         # Copy of the script that was run
  output.step       # Combined STEP (all show_object shapes fused)
  output.stl        # Combined STL (only if --export stl was passed)
  output.glb        # GLB for the browser viewer
  meta.json         # Metrics, per-part breakdown, output file list
  viewer.html       # Self-contained three.js HTML viewer
  preview.png       # 4-view composite render (optional, see Headless)
  parts/            # Per-part isometric preview PNGs
  diff_side.png     # Side-by-side diff with prior version
  diff_overlay.png  # Overlay diff with prior version
```

The `meta.json` contains:
- Overall metrics: bounding box, volume, surface area, face/edge count, validity
- Per-part breakdown: one entry per `show_object()` call with its own metrics
- Output file paths
- Warnings (invalid geometry notes, diff failures, etc.)

---

## 3. The `run` Command -- Execution Flow

This is the central command. Understanding its exact order of operations
is critical.

```
agentcad run my_model.py --output my_label [--export stl] [--no-preview]
```

### Step-by-step

1. **File detection** -- If the argument is a STEP/STP/BREP instead of a
   `.py` script, the command redirects to `agentcad import`. This
   prevents agents from accidentally trying to `run` a CAD file.

2. **Runtime dispatch** -- Reads the script source, checks which CAD
   library it imports (build123d or cadquery). Precedence: `--runtime`
   flag > script imports > project default > build123d default.
   Ambiguous imports (both) raise an error.

3. **Pre-validation** (< 100ms, no version consumed) -- Checks:
   - Syntax valid? (ast.parse)
   - At least one `show_object()` call present?
   - All imports resolvable?

   On failure, returns `validation_error` status without consuming a
   version number.

4. **Param parsing** (optional) -- `--params key=value,key=value`
   overrides top-level literal assignments detected via AST walk.

5. **Script execution** -- The script is `exec()`ed with a rich set of
   injected globals (see Section 4). The runner intercepts every
   `show_object()` call, capturing the shape along with its name and
   color.

6. **Metrics computation** -- Bounding box, volume, surface area,
   face/edge/shell/solid counts, validity check via OCCT.

7. **Version directory creation** -- AFTER the script runs. The version
   number is `len(manifest.versions) + 1`.

8. **STEP export** -- The combined shape (all `show_object` parts fused
   into a single `Compound`) is written to `output.step`.

9. **Mesh export** (optional) -- If `--export stl,glb,obj` was passed,
   exports the combined shape to the requested formats.

10. **Preview composite render** (optional, gated by `--preview`) --
    Produces a 4-view PNG (front/right/top/iso). Requires an X display
    or offscreen GL capability (see Section 7).

11. **GLB + viewer.html** -- Always generated. The GLB is the combined
    shape with per-solid coloring from `show_object` options. The viewer
    is a self-contained HTML file with three.js, orbit controls, and
    side-by-side/overlay diff modes against the previous version.

12. **Diff** -- Against the most recent successful version's STEP file.
    Side-by-side and overlay PNGs. Fails gracefully if the renderer
    cannot open a display connection.

13. **meta.json + manifest update** -- Everything is recorded to disk.

---

## 4. Build123d Script Environment

When executing a build123d script, agentcad creates a rich global scope
via `exec()`. The script does NOT need any import statements -- all of
the following are pre-injected:

### All public build123d API

Every non-underscore attribute of the `build123d` module is available:
- Primitives: `Box`, `Cylinder`, `Sphere`, `Cone`, `Torus`, `Wedge`
- 2D: `Circle`, `Rectangle`, `Polygon`, `SlotArc`, `SlotCenterPoint`,
       `Text`, `Trapezoid`, `RegularPolygon`, `Ellipse`
- Operations: `extrude`, `revolve`, `sweep`, `loft`, `fillet`,
  `chamfer`, `split`, `slice`, `offset`, `thicken`, `scale`, `mirror`
- Types: `Part`, `Compound`, `Shape`, `ShapeList`, `Face`, `Edge`,
  `Vertex`, `Wire`, `Solid`, `Shell`, `Sketch`
- Positioning: `Positions`, `Location`, `Plane`, `Axis`, `Vector`,
  `Rotation`, `Location`, `Align`
- Builders: `BuildPart`, `BuildSketch`, `BuildLine`, `build_line`,
  `build_sketch`, `build_part`
- Import/Export: `import_step`, `import_brep`, `export_step`,
  `export_stl`, `export_brep`

### Agentcad helpers

These are imported from `agentcad.helpers` and injected:
- `loft_sections`, `tapered_sweep`, `naca_wire`, `mirror_fuse`
- `translate`, `rotate`, `bbox_point`, `place_at`
- `ellipse_wire`, `spline_wire`, `polygon_wire`, `rounded_rect_wire`
- `elliptical_sweep`, `involute_gear_profile`
- `assemble(*shapes) -> Compound`

### Edit pipeline helpers (for modifying existing STEP files)

- `load_step(path) -> Part` -- Load STEP into a build123d Part
- `load_step_shape(path) -> TopoDS_Shape` -- Raw OCCT shape
- `pick_face(shape, id) -> Face` -- Pick face by ID from `inspect --ids`
- `pick_edge(shape, id) -> Edge` -- Pick edge by ID from `inspect --ids`
- `fillet_edges(shape, ids, r)` -- Fillet by edge ID(s)
- `chamfer_edges(shape, ids, d)` -- Chamfer by edge ID(s)
- `shell_faces(shape, ids, thickness)` -- Hollow, open at face ID(s)
- `split_by_plane(shape, plane) -> (below, above)` -- Cut by plane.
  Accepts `Plane` objects or string shorthands `"XY"`, `"XZ"`, `"YZ"`.
- `cut_pocket(shape, face_id, profile, depth)` -- Pocket into face
- `boss(shape, face_id, profile, height)` -- Boss from face

### Custom `show_object`

```python
# The parameter is name=, NOT label=. label= is silently eaten by **kwargs.
show_object(my_shape, name="my_part")

# Color for GLB export:
show_object(my_shape, name="red_part", options={"color": (255, 0, 0)})
```

Each `show_object` call creates a separate part entry in the output.
If multiple shapes are shown, they are fused into a `Compound` for
export but remain individually addressable in `meta.json` parts.

### The `__file__` caveat

`__file__` is set to `"<script>"` (the default passed to `exec`), NOT
the actual filesystem path. If you need to know where your script lives,
use `os.getcwd()` instead (which is the project root).

---

## 5. Per-Part Output and 3D Printing

AgentCAD always exports the **combined** shape. All `show_object` shapes
are collected and fused into a single `Compound` before STEP/STL export.
This means `output.step` and `output.stl` always contain everything in
one file.

### To get separate STL files per part

Call `export_stl()` (from build123d) inside the script body, AFTER your
geometry definitions and `show_object` calls:

```python
show_object(base, name="base")
show_object(lid, name="lid")

# Separate STL exports land in the current working directory (project root)
export_stl(base, "base.stl")
export_stl(lid, "lid.stl")
```

Because version directory creation (step 7 in the flow) happens AFTER
script execution (step 5), the `export_stl` files go to the project root.
Move them into the version directory after the run:

```bash
agentcad run script.py --output my_label --no-preview --no-daemon
mv base.stl v{N}_my_label/
mv lid.stl v{N}_my_label/
```

Then update `meta.json` manually to add the separate STL references
under `outputs` and on each part entry.

---

## 6. Parameter Overrides

AgentCAD discovers top-level scalar parameters in build123d scripts via
AST analysis. Any `NAME = LITERAL` assignment at module level is a
discoverable parameter. Supported literal types: strings, numbers,
booleans.

Override them at runtime:

```bash
agentcad run script.py --output test --params "width=80,height=30,thickness=3"
```

Unknown parameter names produce a clear error listing available params.

---

## 7. Headless / No-Display Environments

The OCP OpenGL renderer requires an X display or equivalent. On a
headless server:

```bash
# Always use these flags:
agentcad run script.py --output label --no-preview --no-daemon
```

- `--no-preview`: skips the 4-view composite PNG render
- `--no-daemon`: skips daemon routing (the daemon process also attempts
  GL operations and will crash)

Without these flags, the run will fail partway through with:
`Aspect_DisplayConnectionDefinitionError: Can not connect to the server ""`

The diff render step will also fail, but it produces only a warning in
`meta.json` rather than aborting the run.

---

## 8. Daemon Architecture

The daemon is a POSIX-only preforked process that keeps OCCT loaded in
memory. On the first `agentcad run`, a daemon is forked after the runner
module imports OCP. Subsequent runs route through it via a Unix socket,
avoiding the 3-5 second cold-start import time.

Key behaviors:
- The daemon is forked AFTER runner import but BEFORE script execution
  (to avoid forking mid-TBB-initialization, which deadlocks).
- The daemon is socket-based, per-venv isolated, version-staleness
  checked.
- `--no-daemon` bypasses it entirely.
- On headless machines the daemon tries to fork a process that can also
  render, so it inherits the same display limitation.

---

## 9. Response Schema

Every command returns a JSON object with at minimum:

```json
{"command": "run", "status": "success", ...}
```

Status values:
- `success` -- completed, version directory created (or dry-run metrics)
- `failed` -- script raised, version consumed, `_failed` directory
- `error` -- CLI error (bad args, file not found), no version consumed
- `validation_error` -- pre-execution check failed, no version consumed
- `malformed` -- file recognized but unreadable
- `empty` / `unknown_format` / `display_format` / `recognized_deferred`
  -- various file inspection outcomes

Heartbeats (`[agentcad] running script...`, etc.) go to stderr and do
not interfere with the JSON contract.

---

## 10. Tips for Writing AgentCAD Scripts

### Use the algebraic API (not builders)

The simplest and most reliable pattern for build123d:

```python
# Good: algebraic
outer = Box(64, 44, 27)
inner = Box(60, 40, 25).translate((0, 0, 1))
result = outer - inner
show_object(result, name="hollow_box")

# Also fine: builder API
with BuildPart() as bp:
    Box(64, 44, 27)
    with BuildSketch(Plane.XY.offset(1)):
        Rectangle(60, 40)
    extrude(amount=25, mode=Mode.SUBTRACT)
show_object(bp.part, name="hollow_box")
```

### Name your parts

```python
show_object(base, name="base")
show_object(lid, name="lid")
```

This makes `meta.json` readable and per-part preview files use the name.

### Check geometry with --dry-run

```bash
agentcad run script.py --output test --dry-run --no-preview --no-daemon
```

Returns metrics without creating a version directory. Useful for
iterating on geometry without consuming version numbers.

### Use inspect to debug

```bash
agentcad inspect v{N}_{label}/output.step --ids
```

Gives solid count, shell count, face/edge counts, and with `--ids`,
per-face and per-edge IDs for use with `pick_face`/`pick_edge` in edit
scripts.

### STL validation

Valid binary STL files have exactly `80 + 4 + N*50` bytes where `N` is
the triangle count. You can verify this with:

```python
import struct
with open("file.stl", "rb") as f:
    f.read(80)  # header
    n = struct.unpack("<I", f.read(4))[0]
    # file should be 80 + 4 + n*50 bytes
```
