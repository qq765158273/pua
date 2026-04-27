---
description: "取消当前活跃的 PUA Loop。/pua:cancel-pua-loop。"
---

# Cancel PUA Loop

1. Resolve state file path and check if it exists:
   ```bash
   _PUA_DIR="$(git rev-parse --show-toplevel 2>/dev/null || pwd)/.pua" && test -f "$_PUA_DIR/pua-loop.local.md" && echo "EXISTS" || echo "NOT_FOUND"
   ```

2. **If NOT_FOUND**: Say "No active PUA loop found."

3. **If EXISTS**:
   - Read `$_PUA_DIR/pua-loop.local.md` to get the current `iteration:` value
   - Remove the file:
     ```bash
     _PUA_DIR="$(git rev-parse --show-toplevel 2>/dev/null || pwd)/.pua" && rm "$_PUA_DIR/pua-loop.local.md"
     ```
   - Report: "PUA Loop cancelled (was at iteration N)"
