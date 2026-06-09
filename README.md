# agentcad-view

**Fork of [agentcad](https://github.com/jdilla1277/agentcad) with per-part color support in the 3D viewer.**

CAD tool for AI agents. Your agent writes CadQuery or build123d Python scripts.
agentcad handles execution, STEP export, mesh export (STL/GLB/OBJ), geometric
metrics, validation, diffing, and browser preview. All command output is
structured JSON.

### What is different in this fork

The `viewer.html` (three.js browser preview) preserves the per-solid palette
colors from the GLB export in single-A, single-B, and side-by-side modes.
The original version overrides all mesh materials with a uniform silver color,
making multi-part assemblies appear fused.

**Before:** Every model rendered in uniform silver regardless of part count.
**After:** Each solid in the GLB gets a distinct palette color (steel blue,
coral red, forest green, etc.) so multi-part assemblies are visually
distinguishable at a glance. Overlay diff mode continues to use green/red
tinting as before.

Change is in `src/agentcad/commands/view.py` lines 305 and 343-346.

### Additional documentation

- **[AGENTCAD_ARCHITECTURE.md](AGENTCAD_ARCHITECTURE.md)** -- Internal
  architecture, execution flow, injected globals, and operational details
  for AI agents writing scripts.
- **[AI_CAD_COMMUNICATION.md](AI_CAD_COMMUNICATION.md)** -- Techniques for
  communicating CAD intent to an AI agent: parametric dimensioning, topology
  reports, metric deltas, feature tagging, and multimodal workflows.

## Quick start

Install agentcad, then paste this into Claude Code, Cursor, or any coding agent:

```
Create a Python 3.12 virtual environment, then:

pip install agentcad
agentcad skill install
agentcad --help

Read the --help output — it's your operational briefing.

Then design me a phone stand: a simple angled cradle that holds a phone
at 60 degrees. About 80mm wide, 50mm deep, with a 5mm lip at the bottom
to keep the phone from sliding. Show me a preview when you're done.
```

## What it does

- **`agentcad run script.py --output label`** — execute a build123d or CadQuery script, produce versioned STEP file + geometric metrics (volume, dimensions, validity, face/edge counts)
- **`agentcad run ... --preview`** — four-view PNG + turntable GIF for visual verification
- **`agentcad run ... --render iso,front`** — high-quality PNG views
- **`agentcad run ... --export stl,glb`** — mesh export for 3D printing or web viewers
- **`agentcad inspect output.step`** — topology deep-dive (shells, free edges, validity)
- **`agentcad diff 1 2`** — compare versions (metrics, outputs, parameters)
- **`agentcad view output.step`** — open STEP/GLB output in a browser preview viewer
- **`agentcad docs [section]`** — 16 sections of built-in documentation

## No boilerplate

Scripts need zero imports. By default, build123d primitives, `show_object`, and agentcad edit helpers are pre-injected:

```python
box = Box(10, 20, 5)
show_object(box)
```

CadQuery remains supported via `import cadquery as cq`, `agentcad init --runtime cadquery`, or `agentcad run --runtime cadquery`. Run `agentcad docs runtimes` for the dispatch rules.

## MCP integration

For native tool integration with Claude Code, Cursor, or Windsurf:

```bash
pip install agentcad[mcp]
```

Add to `.mcp.json`:

```json
{"agentcad": {"command": "python", "args": ["-m", "agentcad.mcp"]}}
```

## Requirements

- Python 3.10–3.12 (OpenCascade bindings do not support 3.13+)

## License

Apache License 2.0. See [LICENSE](LICENSE).

## Feedback

If your agent struggles, run `agentcad feedback "what happened"` to capture a friction log.
