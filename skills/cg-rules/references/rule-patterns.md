# Custom Validation Rule Patterns

## Fixed Filenames by Language
- `python`: `rules.py`
- `javascript`: `rules.js`
- `typescript`: `rules.typescript.js`
- `angular`: `rules.angular.js`
- `go`: `rules.go.py`
- `rust`: `rules.rust.py`
- `java`: `rules.java.py`
- `csharp`: `rules.csharp.py`
- `php`: `rules.php`
- `nim`: `rules.nim`
- `flutter`: `rules.flutter.py`
- `terraform`: `rules.terraform.py`
- `openscad`: `rules.openscad.py`
- `systemverilog`: `rules.sv.py`
- `css`: `rules.css.js`
- `gdscript`: `rules.gdscript.py`
- `lean`: `rules.lean.py`
- `spice`: `rules.spice.py`
- `blender`: `rules.blender.py`
- `kicad`: `rules.kicad.py`

## Layer Locations
- **Project:** `.cartograph/rules/<filename>`
- **Machine / Global:** `<data_dir>/rules/<filename>` (`cartograph rules ... --global`)
- **Enterprise / Org (remote, read-only locally):** `$CARTOGRAPH_ORG_RULES` (colon-separated files or directories)

## Python Rule Template (`.cartograph/rules/rules.py`)

```python
import ast
import json
import os
import sys

widget_dir = sys.argv[1]
blocks = []
warnings = []

src_dir = os.path.join(widget_dir, "src")
for root, _, files in os.walk(src_dir):
    for name in files:
        if not name.endswith(".py"):
            continue
        path = os.path.join(root, name)
        rel = os.path.relpath(path, widget_dir)
        with open(path, "r", encoding="utf-8") as handle:
            tree = ast.parse(handle.read(), filename=rel)
        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                for alias in node.names:
                    if alias.name == "requests" or alias.name.startswith("requests."):
                        blocks.append(f"{rel}:{node.lineno}: use infra-urllib-client-python instead of requests")
            elif isinstance(node, ast.ImportFrom) and node.module:
                if node.module == "requests" or node.module.startswith("requests."):
                    blocks.append(f"{rel}:{node.lineno}: use infra-urllib-client-python instead of requests")

print(json.dumps({"blocks": blocks, "warnings": warnings}))
```
