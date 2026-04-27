---
description: "取消当前活跃的 PUA Loop。/pua:cancel-pua-loop。"
allowed-tools: ["Bash(test -f .pua/pua-loop.local.md:*)", "Bash(rm .pua/pua-loop.local.md)", "Read(.pua/pua-loop.local.md)"]
---

# Cancel PUA Loop

1. Check if `.pua/pua-loop.local.md` exists:
   ```bash
   test -f .pua/pua-loop.local.md && echo "EXISTS" || echo "NOT_FOUND"
   ```

2. **If NOT_FOUND**: Say "No active PUA loop found."

3. **If EXISTS**:
   - Read `.pua/pua-loop.local.md` to get the current `iteration:` value
   - Remove the file:
     ```bash
     rm .pua/pua-loop.local.md
     ```
   - Report: "PUA Loop cancelled (was at iteration N)"
