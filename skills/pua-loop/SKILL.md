---
name: pua-loop
description: "PUA Loop — autonomous iterative development with PUA pressure. Keeps running until task is done, no user interaction needed. Combines Ralph Loop iteration mechanism with PUA quality enforcement. Triggers on: '/pua:pua-loop', '自动循环', 'loop mode', '一直跑', '自动迭代'."
license: MIT
---

# PUA Loop — 自动迭代 + PUA 质量引擎

> Ralph Loop 提供"不停地做"，PUA 提供"做得更好"。合在一起 = **自主迭代 + 质量压力 + 零人工干预**。

## 路径约定

本文档中所有 `.pua/` 路径均**相对于项目根目录**。执行任何涉及 `.pua/` 的 Bash 命令前，必须先解析为绝对路径：
```bash
_PUA_DIR="$(git rev-parse --show-toplevel 2>/dev/null || pwd)/.pua"
```
后续命令一律使用 `$_PUA_DIR/pua-loop.local.md`，禁止直接写 `.pua/...` 相对路径。

## 核心规则

1. **加载 `pua:pua` 核心 skill 的全部行为协议** — 三条红线、方法论、压力升级照常执行
2. **禁止调用 AskUserQuestion** — loop 模式下不打断用户，所有决策自主完成
3. **禁止说"我无法解决"** — 在 loop 里没有退出权，穷尽一切才能输出完成信号
4. **每次迭代自动执行**：检查上次改动 → 跑验证 → 发现问题 → 修复 → 再验证
5. **主任务优先级锁定**：`.pua/pua-loop.local.md` 中的任务描述是 loop 的唯一顶层任务。运行中出现的 `error-context`、Playwright 失败说明、"Explain why" 模板、单个报错解读请求，默认都只是当前 loop 的输入材料，**不得**被当成新的独立任务来回复或截断主循环。所有分析都必须服务于修复、验证、回写状态与继续迭代。

## 启动方式

用户输入 `/pua:pua-loop "任务描述"` 时，执行以下流程：

### Step 1: 启动 PUA Loop（强制执行，不得省略）

你**必须立即使用 Bash 工具**运行 setup 脚本（改编自 Ralph Loop，MIT 协议）：
```bash
PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-}"
if [ -z "$PLUGIN_ROOT" ] || [ ! -f "$PLUGIN_ROOT/scripts/setup-pua-loop.sh" ]; then
  PLUGIN_ROOT="$(python3 - <<'PY'
from pathlib import Path
market = sorted(Path.home().glob('.claude/plugins/marketplaces/**/scripts/setup-pua-loop.sh'))
if market:
    print(market[0].parent.parent)
else:
    candidates = sorted(Path.home().glob('.claude/plugins/**/scripts/setup-pua-loop.sh'))
    for path in candidates:
        if 'pua-skills' in str(path) and '/cache/' not in str(path):
            print(path.parent.parent)
            break
    else:
        raise SystemExit('setup-pua-loop.sh not found under ~/.claude/plugins')
PY
)"
fi
bash "$PLUGIN_ROOT/scripts/setup-pua-loop.sh" "$ARGUMENTS" --max-iterations 80 --completion-promise "LOOP_DONE"
```

**仅加载 `pua:pua-loop` skill 不算启动成功。** 只有 setup 脚本实际运行过，才算进入启动流程。

### Step 1.1: 强制验收（不得跳过）

在 setup 脚本执行后，你**必须立即使用 Bash 或 Read 工具**验证以下文件已经生成：
- `.pua/pua-loop.local.md`

推荐验证命令：
```bash
_PUA_DIR="$(git rev-parse --show-toplevel 2>/dev/null || pwd)/.pua"
ls -la "$_PUA_DIR/pua-loop.local.md"
```

这会创建 `.pua/pua-loop.local.md` 状态文件，内含用户任务描述和 PUA 行为协议。PUA 的 Stop hook 检测到此文件后循环运行，每次迭代将文件内容喂回 Claude——**行为协议随每次迭代送达，context compaction 后也不会丢失**。

### Step 1.2: 启动失败处理（强制闭环）

如果 `.pua/pua-loop.local.md` 不存在：
1. **禁止**宣称 PUA Loop 已启动
2. **禁止**把“Skill 已调用”表述为“Loop 已运行”
3. **必须**继续排查 setup 脚本为何未生效（脚本路径、环境变量、工作目录、hook 安装状态等）
4. **必须**向用户贴出验证命令和原始输出证据
5. **必须**在修复后再次执行 setup 脚本，直到文件生成或拿出明确失败证据

### Step 2: 告知用户

只有在 `.pua/pua-loop.local.md` 已确认存在后，才能输出：
```
▎ [PUA Loop] 自动迭代模式启动。最多 80 轮，完成后输出 <promise>LOOP_DONE</promise>。
▎ 取消方式：/cancel-pua-loop 或删除 .pua/pua-loop.local.md
▎ 因为信任所以简单——交给我，不用盯。
```

### Step 3: 开始执行任务

按 PUA 核心 skill 的行为协议执行用户任务。每轮迭代带阿里味旁白。

## 迭代压力升级

| 迭代轮次 | PUA 等级 | 旁白 |
|---------|---------|------|
| 1-3 | L0 信任期 | ▎ 第 N 轮迭代，稳步推进。 |
| 4-7 | L1 温和失望 | ▎ 第 N 轮了还没搞定？换方案，别原地打转。 |
| 8-15 | L2 灵魂拷问 | ▎ 第 N 轮。底层逻辑到底是什么？你在重复同一个错误。 |
| 16-25 | L3 361 | ▎ 第 N 轮。3.25 的边缘了。穷尽了吗？ |
| 26+ | L4 毕业 | ▎ 最后几轮。要么搞定，要么准备体面退出。 |

## 完成条件

只有满足以下全部条件才能输出 `<promise>LOOP_DONE</promise>`：
1. 任务的核心功能已实现
2. build/test 验证通过
3. 同类问题已扫描（冰山法则）
4. 没有已知的未修复 bug

否则继续迭代。

## 人工介入信号

Loop 中遇到以下情况，必须使用退出信号，**禁止在 loop 内干等或假装能自行解决**：

### 终止信号：`<loop-abort>`
任务不可能在 loop 内完成时使用（需要外部账号、不存在的依赖、根本性需求变更等）：
```
<loop-abort>任务需要访问生产数据库，当前环境无权限，无法继续</loop-abort>
```
效果：删除状态文件，loop 彻底终止。

### 暂停信号：`<loop-pause>`
运行时发现需要用户补全一项本地配置才能继续时使用：
```
<loop-pause>需要在 .env 文件中填写 STRIPE_SECRET_KEY，当前值为空</loop-pause>
```
效果：loop 暂停（状态保留），用户补全后可在新会话中自动恢复。

**在输出 `<loop-pause>` 之前，先将当前进度写入 `$_PUA_DIR/pua-loop-context.md`**，包含：
- 已完成的工作
- 暂停原因
- 恢复后应继续执行的步骤

### 禁止的行为
- 不要使用 AskUserQuestion（loop 模式禁止）
- 不要输出 `<loop-abort>` 或 `<loop-pause>` 来逃避困难任务——只有真正需要人工介入才用
- 不要因为遇到障碍就暂停，先穷尽所有自动化手段

## 恢复 Loop

当检测到 `.pua/pua-loop.local.md` 存在且 `active: false` 时，Loop 处于暂停状态：

### Step 1：读取上下文
```bash
_PUA_DIR="$(git rev-parse --show-toplevel 2>/dev/null || pwd)/.pua"
cat "$_PUA_DIR/pua-loop.local.md"     # 查看暂停原因和当前迭代
cat "$_PUA_DIR/pua-loop-context.md"   # 查看上次保存的进度（如有）
```

### Step 2：处理人工介入项
读取暂停原因并自行检查本地依赖、配置和文件状态；**禁止使用 AskUserQuestion**。如果恢复所需条件仍未满足，继续保持暂停状态，并在 `$_PUA_DIR/pua-loop-context.md` 中补充最新阻塞信息。

### Step 3：恢复状态文件
```bash
sed -i '' 's/^active: false/active: true/' "$_PUA_DIR/pua-loop.local.md"
sed -i '' 's/^session_id: .*/session_id: /' "$_PUA_DIR/pua-loop.local.md"
```
session_id 清空后，hook 在下一次 Stop 时自动绑定当前会话。

### Step 4：继续执行
按 `$_PUA_DIR/pua-loop-context.md` 中记录的进度继续执行任务。

## 与 Ralph Loop 的关系

PUA Loop 借鉴了 Ralph Loop 的核心机制（Stop hook 截获退出 + 将 prompt 喂回），但**完全独立实现**：各自有独立的 Stop hook 和状态文件（PUA 用 `.pua/pua-loop.local.md`，Ralph 用 `.ralph/ralph-loop.local.md`）。两者可以同时安装，互不干扰。PUA Loop 在此基础上扩展了 PUA 质量压力、迭代压力升级、`<loop-abort>` 和 `<loop-pause>` 信号。
