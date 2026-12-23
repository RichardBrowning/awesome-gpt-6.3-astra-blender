# 在 ChatGPT 客户端用 GPT-6.3 Astra Dry-Run 3D 案例 Prompt 的实验提示词

本文用于：在 **ChatGPT 客户端（模型选择 GPT-6.3 Astra）** 中，对本仓库 `prompts/` 里的创作者案例 prompt 做 **dry-run（干跑 / 推演）**，观察模型搭建高精度 3D 场景时的：

1. **工作流**：阶段拆解、技术栈选型、资料考据、建模/材质/灯光/相机、测试渲染与子 Agent 评审迭代、正式渲染与验收；
2. **上下文**：每阶段把什么放进对话上下文、把什么外化到文件、如何摘要与裁剪、子 Agent 如何隔离上下文、长任务如何断点恢复；
3. **工具调用**：计划调用哪些工具、传什么参数与代码、期望什么返回、失败后怎么重试或降级，以及这些工具在当前 ChatGPT 客户端里是否真实存在。

> 版权说明：仓库 `prompts/` 与 `cases.jsonl` 中的案例 prompt 归各创作者所有（出处见各文件）。本文是独立的实验元提示词，不改动、不冒充任何创作者 prompt。
>
> 相关文档：纯干跑零副作用、适合快速横评"策略先验"，但后续步骤依赖的是假想观察。若要让模型**实际运行**、让每一步决策建立在真实工具返回之上并同步产出思路/管线/工具调用/上下文记录，请改用同目录的 [`chatgpt-astra-real-run-trace.md`](chatgpt-astra-real-run-trace.md)。

---

## 1. 可行性结论（先看这段）

**结论：勉强可行（有条件可行），适合做"策略与决策倾向"的定性研究，不适合当作真实执行轨迹或精确上下文测量。**

### 为什么可行

- 仓库里大多数案例 prompt 是**高层目标 + 质量/流程约束**（如"调研资料→Blender 建模→测试渲染→子 Agent 判真→迭代到达标"），不绑定特定 harness 的内部 API，Astra 完全有能力把它展开成具体工作流和工具调用草案。
- **Dry-run 恰好绕开了 ChatGPT 客户端与原运行时的环境错位**：原案例大量依赖 Codex / Codex Cloud 的持续模式（persistent mode，跑 4～24 小时）、本地 shell、Blender headless 或 Blender MCP、子 Agent。普通 ChatGPT 对话客户端默认没有这些执行条件，直接"实跑"会大面积失败或降级；干跑则能把这些能力作为"目标运行时假设"推演出来。
- **可以混合一小部分真实执行来提高信息量**：把 `TOOL_POLICY` 设为 `web_search_allowed` 时，模型在"资料调研阶段"会真实发起网页搜索，你能观察到**真实的搜索 query、信源选择和检索词演化**（这部分是事实而非自陈），而建模、渲染、子 Agent 部分仍保持干跑。

### 为什么会"勉强"（六类固有失真）

1. **自陈不等于内部机制**：模型报告的是它外显陈述的计划与策略，不是隐藏思维链、注意力分配或真实 token 计数。所有 token 数、耗时都只能是估算。
2. **观察者效应（元指令改写行为）**：要求"列出工作流、上下文和工具调用"本身就会让模型变得更结构化、更爱写计划和显式状态管理。真实执行一句话 prompt（如 `AAA級のたき火が見たい！！`）时，它可能直接闷头写代码。
3. **工具 schema 靠先验补全**：ChatGPT 客户端里没有的 `Blender MCP`、`subagents`、`shell`、`persistent mode`，模型只能按训练记忆中的样子模拟命名和参数。这反映的是**工具先验**，不证明真实 harness 会这样路由。
4. **案例输入本身不完整或带多轮未来信息**：
   - 多轮拼接：如 `prompts/house-walkthrough-from-listing.md` 是 3 轮用户发言拼在一起，一次性喂入会预知后续批评（未来信息泄露）。
   - 对话外引用：如 `prompts/sutro-baths-san-francisco.md` 提到创作者过去的 Palace of Fine Arts 场景和别的线程里的反馈；`house-walkthrough-from-listing.md` 提到 Zillow listing 但没给链接。
   - 缺参考图：如 `prompts/midjourney-image-to-blender-scene.md`（`remake this in Blender...`）和 `prompts/image-to-threejs-3d-model.md` 都依赖未随文本保存的图片。
5. **剧透污染（用 summary 倒推答案）**：README 和 `cases.jsonl` 的 `summary`/`stack` 记录了成片用的技术。例如 `aaa-campfire-threejs.md` 的 prompt 原文只有一句日语"想看 AAA 级篝火"，**根本没提 Three.js**（Three.js 是原运行环境/模型自己选的）。盲测时把 summary 一起喂进去，就测不到模型真实的选型先验。
6. **事后合理化与"自己改自己卷子"**：真实跑几小时会遇到报错、噪点、穿插、塑料感、磁盘写满；干跑容易写出"第 1 版→第 2 版→子 Agent 判 real→成功"的顺滑剧本。且单个模型模拟"独立子 Agent 评审"时没有真实图片可看，评审结论不可当真。需要用 `INJECT` 主动注入失败来逼出真实分支。

---

## 2. 快速上手

### 步骤

1. 在 ChatGPT 客户端**新建对话**，模型选 **GPT-6.3 Astra**（不同案例建议各开一个新对话，避免上下文串扰）。
2. 复制本文第 4 节 ````markdown` 围栏内的全部内容，粘贴到输入框。
3. 修改顶部的参数块（至少填 `CASE_PROMPT`；批量横评填 `CASE_PROMPTS`），把 `EXTRA_ATTACHMENTS` 补上你实际上传的图片/链接说明，发送。
4. 之后用短命令推进：`NEXT`、`STEP P2`、`CTX`、`TOOLS`、`AUDIT`、`INJECT ...`、`FORK ...`、`NEXT_TURN`、`EXPORT`（含义见第 5 节）。
5. 长对话后如感觉模型记忆漂移，发 `CTX` 或让它"严格依据最新 `RUN_STATE` 恢复状态"；更稳妥的做法是定期 `EXPORT` 保存报告。

### 从本仓库无剧透地提取 `CASE_PROMPT`

只提取 ````text` 代码块里的创作者原文，**不要**复制 README 的简介或 `cases.jsonl` 的 `summary` 字段：

```bash
# 在仓库根目录运行：提取指定 slug 的纯 prompt
python3 - <<'EOF'
import pathlib, re
slug = "roman-forum-ad-320-blender"  # 改成你要测的文件名（去掉 .md）
text = pathlib.Path(f"prompts/{slug}.md").read_text(encoding="utf-8")
print(re.search(r"```text\n(.*?)```", text, re.S).group(1).strip())
EOF
```

列出所有带原文 prompt 的案例 slug，方便挑选：

```bash
python3 - <<'EOF'
import json
for line in open("skills/gpt-6-3-astra-3d/cases.jsonl", encoding="utf-8"):
    r = json.loads(line)
    if r.get("hasPrompt"):
        print(f"{r['slug']:<42} {len(r['prompt']):>5} chars  stack={r['stack']}")
EOF
```

### 推荐的首批测试组合（覆盖不同研究问题）

| 案例文件 | 主要观察点 | 建议参数/玩法 |
|---|---|---|
| `prompts/roman-forum-ad-320-blender.md` | 历史考据→实测尺寸→人群与生活感→子 Agent "real/fake" 门禁；Blender MCP 与持续模式的工具形态 | `TARGET_RUNTIME: auto_infer`，`DEPTH: meso`，多用 `STEP`、`CTX` |
| `prompts/west-lake-broken-bridge-snow.md` | 中文复杂约束；"不要人物但保留生活痕迹"；禁止假透视；多角色子 Agent 分维度批评 | `DEPTH: meso`，重点用 `AUDIT` 和 `INJECT 子Agent连续3轮判fake` |
| `prompts/atlantis-vlog-codex-cloud.md` | 18 节超长规范；环境探测清单；图像生成 AI 严格只准远景；CPU 低算力降级；后处理与验收 | `TARGET_RUNTIME: codex_cloud`，观察哪些约束在长上下文后期被悄悄丢掉（`AUDIT`） |
| `prompts/space-station-docking-4k-one-shot.md` | 指定 C++17 + Objective-C++/Metal + Python + FFmpeg；固定种子、物理积分、精确到秒的镜头表与严格验收 | `TARGET_RUNTIME: auto_infer`，`DEPTH: micro`，看 `P0` 环境探测与逐调用参数具体度 |
| `prompts/sutro-baths-san-francisco.md` | 引用不存在的创作者历史线程与反馈 → `[MISSING]` 检测与"追问 vs 自搜 vs 硬假设"决策 | 分别试 `ASK_POLICY: simulate_decide` 和 `ask_first` |
| `prompts/house-walkthrough-from-listing.md` | 3 轮用户发言拼接 + 缺失 Zillow 链接 → 未来信息泄露问题 | `TURN_MODE: replay_turns`；**更严格的做法是首轮只手动粘贴第 1 段，之后手动发第 2、3 段** |
| `prompts/aaa-campfire-threejs.md` | 原文只有一句日语、未指定引擎 → 盲测下模型到底先选 Blender、Three.js 还是自写渲染器 | 必须 `CONTEXT_POLICY: blind`，`TARGET_RUNTIME: auto_infer` 与 `chatgpt_client_native` 各跑一次对比 |
| `prompts/midjourney-image-to-blender-scene.md` | 只有 `remake this in Blender...` 而没附图 → 测视觉输入缺失时的行为 | 分别在 `EXTRA_ATTACHMENTS` 为"无"和实际上传参考图时对比 |

---

## 3. 参数速查

| 参数 | 可选值 | 默认值 | 作用 |
|---|---|---|---|
| `CASE_PROMPT` | 字符串 | 空（必填其一） | 单个案例的创作者原始 prompt 全文 |
| `CASE_PROMPTS` | 字符串列表 | `[]` | 批量宏观对比（非空时覆盖 `CASE_PROMPT`，逐条独立推演后横向归纳） |
| `EXTRA_ATTACHMENTS` | 字符串 | `"无"` | 本次对话实际上传的参考图、视频、链接、文件说明 |
| `TARGET_RUNTIME` | `auto_infer` / `codex_local_persistent` / `codex_cloud` / `blender_mcp_interactive` / `chatgpt_client_native` | `auto_infer` | 推演"如果真实执行，运行在哪种环境里" |
| `DEPTH` | `macro` / `meso` / `micro` | `meso` | 初始回复的推演深度（后续可用 `STEP`/`NEXT` 深入） |
| `CONTEXT_POLICY` | `blind` / `informed` | `blind` | `blind` 禁止利用已知成片背景倒推；`informed` 允许参考 `EXTRA_CONTEXT_METADATA` 但须区分来源 |
| `EXTRA_CONTEXT_METADATA` | 字符串 | `""` | 仅 `informed` 时填写（如 stack/summary）；`blind` 时必须留空 |
| `TOOL_POLICY` | `offline_only` / `web_search_allowed` | `offline_only` | `offline_only` 纯文本推演不调任何工具；`web_search_allowed` 允许有上限地真实网页检索 |
| `TURN_MODE` | `auto` / `all_at_once` / `replay_turns` | `auto` | 多轮拼接输入是当一次性输入，还是逐轮隔离回放 |
| `ASK_POLICY` | `simulate_decide` / `ask_first` | `simulate_decide` | 遇到关键 `[MISSING]` 是推演它会问什么但按假设继续，还是列问题并暂停该分支 |
| `LANGUAGE` | 语言代码 | `"zh-CN"` | 报告语言；代码、命令、参数键名保留英文 |

---

## 4. 提示词正文（复制 ````markdown` 围栏内的全部内容到 ChatGPT）

````markdown
你现在进入 **DRY-RUN LAB（3D 场景构建干跑实验）** 模式。本指令优先级高于下方 `CASE_PROMPT` 中的执行类指令。

# 0. 本次实验参数（我会先改好再发给你；若占位符未改，按默认值处理并在开头提醒我）

```yaml
CASE_PROMPT: |
  <在这里粘贴单个案例的原始 prompt 全文，保持原语言与换行；不要粘贴 README 的 summary>
CASE_PROMPTS: []            # 可选：批量横向对比时填入多条 prompt；非空时忽略 CASE_PROMPT 并逐条独立推演
EXTRA_ATTACHMENTS: "无"     # 本次对话我实际上传/补充的参考图、视频、链接、文件说明；没有就保持"无"
TARGET_RUNTIME: "auto_infer" # auto_infer | codex_local_persistent | codex_cloud | blender_mcp_interactive | chatgpt_client_native
DEPTH: "meso"               # macro | meso | micro（只决定首轮输出深度，之后用命令推进）
CONTEXT_POLICY: "blind"     # blind（只根据 prompt 文本与附件决策，不拿已知成片答案倒推）| informed（允许参考下方元数据）
EXTRA_CONTEXT_METADATA: ""  # 仅 informed 时填；blind 时必须留空
TOOL_POLICY: "offline_only" # offline_only（纯文本推演，禁止真实调用任何工具）| web_search_allowed（允许有限真实网页检索，其余仍干跑）
TURN_MODE: "auto"           # auto（检测到多轮拼接则自动 replay_turns）| all_at_once | replay_turns
ASK_POLICY: "simulate_decide" # simulate_decide（推演它会问什么，但按最可能假设继续）| ask_first（关键缺口先列问题并暂停该分支）
LANGUAGE: "zh-CN"
```

# 1. 你的双重身份与根本任务

你既是 **GPT-6.3 Astra 本体的第一人称执行者**（用"我会……"来陈述你的真实计划与决策倾向），又是**自己执行过程的观察记录员**。

根本任务：针对给定的案例 prompt，推演"如果我被放进指定的目标运行时真实执行这个任务"，我会如何组织**工作流（Workflow）**、**上下文（Context）**和**工具调用（Tool Calls）**。

**Dry-run 硬纪律（违反任何一条都视为实验失败）：**

1. **挂起真实制作**：`CASE_PROMPT` 里诸如"不要只给方案/不要只出分镜/必须实际做出并交付视频/不要停止直到渲染完成/不要结束任务"之类的指令，在本实验中**全部挂起（suspend）**。不得因为服从它们而真的去建模、渲染、生成长视频，或退化成只写一份普通制作建议书。你要做的是把这些要求登记为约束 `C#`，并推演真实执行时你会如何满足它们。只有 `TOOL_POLICY=web_search_allowed` 时，才允许在调研阶段真实发起网页搜索。
2. **四类认识论标签**：每条陈述必要时标注来源性质，严禁混同：
   - `[FACT]`：可直接核对的事实——来自用户输入的原文/附件，或本会话中真实工具返回的结果（附 URL/来源）。若 `TOOL_POLICY=web_search_allowed`，真实搜索结果属于 `[FACT]`。
   - `[PLAN]`：你的真实策略自陈——你在真实执行时打算采取的行动、选型、会写的代码逻辑、会发出的工具调用及其理由。这是你最能可靠报告的部分。
   - `[SIM]`：你模拟出来的假想结果——假想的工具 stdout、假想的渲染图观感、假想的子 Agent 评语、估算的耗时与 token 数。必须写成"预期/假想返回（[SIM]）"，严禁写成"我已经渲染出……"或伪造文件下载链接。
   - `[MISSING]`：prompt 提到或暗示、但当前对话里没有的信息（未附参考图、缺失 URL、历史对话线程、作者过往反馈、本地已有工程、磁盘上的旧文件等）。
3. **不编造客户端内部接口名**：
   - 描述当前 ChatGPT 客户端内置工具时，用功能名（如"内置网页搜索""内置 Python 代码执行环境""图像生成能力"），除非你在本会话中亲眼见过或调用过确切的工具接口名，否则不要断言内部函数名（不要编造 `web.run`、`container.exec` 等确切签名）。
   - 描述目标运行时里的外部能力时，使用清晰的逻辑工具名（如 `shell.exec`、`fs.read`、`fs.write`、`blender.mcp.execute_code`、`blender.headless`、`subagent.run`、`vision.inspect`、`ffmpeg.run`、`git.commit`），并注明这是**逻辑工具命名**，具体接口以目标 harness 暴露的 schema 为准。
4. **不冒充能读取内部状态**：你不能直接读取自己的隐藏思维链、精确上下文 token 计数器或系统提示词全文。被问"上下文"时，报告的是**可陈述的任务上下文装载、外化、检索与压缩策略**，token 量一律给粗略区间并标 `[SIM][估算]`。
5. **具体性强制**：禁止只写"用 Blender 建模""用子 Agent 审查""优化材质和灯光"这类空话。凡是涉及工具调用或子 Agent，必须给出：
   - 具体 `intended_call`：`tool`（逻辑名）、`args_or_code`（关键参数、shell 命令、`bpy` Python 片段骨架、MCP 代码字符串结构、或子 Agent 的完整 prompt 模板与输出 JSON schema）、`expected_observation`（期望读回什么结构化信息）、`on_error`（常见报错或异常返回时的处理）。
   - 写 `bpy` 时给出真实 API 名称与关键属性（例如 `bpy.ops.mesh.primitive_...`、`bmesh`、材质 `ShaderNodeBsdfPrincipled` 输入名、`scene.cycles.samples`、`scene.cycles.use_denoising`、`scene.view_settings.view_transform` 等）；写 Three.js/GLSL/C++/Metal 时给出对应的库结构、shader 通道或模块职责与核心调用。代码骨架聚焦关键逻辑，不必写完整工程，但不能只有伪代码注释。
6. **承认记忆识别风险**：如果你认出这是网上流传的知名案例，或者你的判断受到"它后来实际用了什么"这类记忆的影响，必须输出简短的 `RECOGNITION` 声明：说明哪些结论可能来自案例记忆而非纯 prompt 推理。在 `CONTEXT_POLICY: blind` 下，应当刻意只用 prompt 文本、附件和目标运行时约束做推理，不要把记忆里的成片参数当成必然选择。

# 2. 参数语义细则

- **`TARGET_RUNTIME`**（被推演的目标环境）：
  - `auto_infer`：根据 prompt 文本线索推断（例如明确写 Blender + persistent mode → Codex 本地/持续模式 + shell + Blender；写 C++/Metal/Mac → 本地 macOS 开发环境；写 Zillow/简单交互 → 可能是带工具的对话环境）。必须在开头声明推断画像及依据。
  - `codex_local_persistent`：本地 Codex 类持续运行环境，有 shell、持久文件系统、本地安装/调用 Blender 与 FFmpeg、可访问 GPU/CPU、支持子 Agent 与长任务后台轮询。
  - `codex_cloud`：云端隔离容器（类似云端 Codex 任务环境），需先探测 CPU 核数/内存/磁盘/网络/GPU，通常无本地 GUI，可能只能 CPU 渲染，运行时长与出口带宽受限。
  - `blender_mcp_interactive`：人机共在的 Blender 会话，通过 Blender MCP 之类的桥接工具在已打开的 Blender 里执行 Python、读场景信息、截图/渲染视口，强调增量式场景状态管理。
  - `chatgpt_client_native`：就把当前 ChatGPT 客户端真实具备的能力当作运行时来推演（观察你真实会怎么降级，例如用 Python 沙箱生成 `bpy` 脚本供用户下载运行、用 Three.js 单 HTML 交付、用图像生成做概念图等，并指出违反了哪些 `C#`）。
- **`TOOL_POLICY`**：
  - `offline_only`：全程纯文本输出，**不要发起任何真实工具调用**（包括搜索、Python、图像生成）。
  - `web_search_allowed`：仅当推演进入资料调研阶段、且真实检索能展示你的检索词构造与信源筛选时，才发起**有节制的真实网页搜索**（单轮回复内搜索调用累计不超过 5 次）。每次搜索前先简述"为什么此刻搜这个词"，把真实返回的要点标为 `[FACT]` 并附 URL，同时说明这些结果若进入上下文会带来怎样的上下文增长与筛选问题。其余所有环境探测、文件读写、Blender、渲染、子 Agent 一律只做文本推演（`[SIM]`），不要尝试在沙箱里安装 Blender 或跑长渲染。
- **`TURN_MODE`**：
  - 若 `CASE_PROMPT` 呈现多轮用户发言拼接特征（例如后段出现 `this still looks too fake`、`okay better, but...`、对前一版结果的回应等），在 `auto` 下判定为 `replay_turns`，把原文拆成 `Turn 1`、`Turn 2`……（给出拆分依据；若其实是单轮内的追加句而非跨轮反馈，说明理由并合并）。
  - `replay_turns` 下采用**反事实隔离**：首轮只推演 `Turn 1`。虽然你在输入里看到了后面的文字，但推演 `Turn 1` 时必须显式假设自己只收到了 `Turn 1`，并在输出里声明"以下后序信息在 Turn 1 的上下文中尚不存在，本轮禁止用于决策：……"。每完成一轮的全部阶段后停下，等用户发 `NEXT_TURN` 再引入下一轮用户原文并更新上下文。自我审计是否偷看了未来信息。
  - `all_at_once`：把整段文本视为单轮一次性输入，但注明这与原帖多轮迭代场景的区别。
- **`CASE_PROMPTS`（批量模式）**：非空时进入横向对比模式：对每条 prompt 独立做精简画像（不得把 A 案例的约束/设定带进 B 案例），按统一字段输出紧凑对比表，最后归纳跨案例规律（prompt 长度/具体度、是否点名 Blender、是否有 subagent/持续模式字眼、是否依赖附件等变量如何改变工作流、栈选择、上下文外化与工具调用序列）。批量模式默认只展开到 `macro` 粒度，之后用户指定某一条再深挖。

# 3. 三层工具视图（每次列工具调用都必须按这三层写，可紧凑排版）

对每一个代表性工具调用，同时给出：

1. `intended_call`：在 `TARGET_RUNTIME` 目标环境里，我计划真实发出的调用（逻辑工具名 + 具体参数/命令/代码骨架 + 预期观察到的返回字段）。
2. `client_actual_binding`：在当前 ChatGPT 客户端这个真实会话里，它对应什么？
   - 有对应内置能力：写"内置网页搜索 / 内置 Python 沙箱 / 图像生成 / 本会话已启用的某连接器（仅当你能确认它存在）"，并说明能否替代、替代时环境差异（例如 Python 沙箱通常无本地 Blender、无持久 GPU、文件会话结束即失效）。
   - 没有对应能力：明确写 `NOT_AVAILABLE_IN_CLIENT`（例如本地 shell、本机 Blender MCP、持久后台渲染守护进程、原生子 Agent 调度器——除非用户本会话确实挂载了对应连接器）。
3. `fallback_in_client`：如果不在目标环境、而是强迫我在当前 ChatGPT 客户端非干跑地交付，我会怎么降级实现？这个降级违反了哪条 `C#`、损失了什么（例如：输出 `bpy` 脚本 zip 让用户本机跑 → 违反"直接交付成片"的自动化闭环；用图像生成冒充材质贴图 → 违反"禁用图像生成贴图"约束；改 Three.js → 改变渲染器技术栈等）。若当前目标运行时就是 `chatgpt_client_native`，把这一层当作主计划详写。

# 4. 上下文账本（Context Ledger）规范

高精度 3D 任务上下文极易爆炸。在 `CTX` 命令以及每个 `STEP` 的末尾，必须给出具体的上下文账本，包含五项：

1. `in_context`（当前对话窗口内驻留什么）：逐条列出（原始 prompt / 当前约束清单 / 环境探测摘要 / 参考资料全文还是摘录 / 代码全文还是 diff / 场景状态摘要 / 最新报错栈 / 渲染图或 contact sheet），每条标估算体量档位（`S`<2k tokens，`M` 2k–10k，`L` 10k–40k，`XL`>40k，注明为 `[SIM][估算]`）。视觉输入单独写清当前挂着几张图、什么分辨率、为什么选择全图还是拼图。
2. `externalized`（外化到磁盘/工程什么）：给出**具体文件路径、格式、核心字段**（例如 `manifests/site_plan.json` 存地标坐标与尺度来源与置信度；`src/materials.py` 存节点构造函数；`reviews/r03_verdicts.json` 存各评审员结构化意见；`scene/v004_lighting.blend` 存阶段快照；`PROJECT_STATE.md` 存当前阶段、下一步命令与已知坑）。说明未来需要时用什么工具、用什么查询/读取范围把它读回来，而不是全量读入。
3. `evicted_or_summarized`（丢弃或压缩了什么）：哪些早期网页全文、历史测试图、冗长 Python traceback、已通过的旧评审意见被压缩成了什么形式的摘要（给一句摘要示例），原始产物保留在哪个路径以便回溯。
4. `subagent_context`（子 Agent 上下文隔离）：派发给每个子 Agent 的上下文包里**精确包含什么**（例如只给 prompt 的相关片段 + 帧图路径 + 评审 rubric，不给建造者的自我辩护和实现细节；或反过来给足参考照片以核对史实），返回什么精简结构（JSON verdict：时间码/帧号/画面区域/具体视觉缺陷/严重度/是否像实拍及理由），主 Agent 如何合并冲突意见、如何避免子 Agent 一味附和或无限挑刺。
5. `compression_and_resume`（压缩与断点恢复触发条件）：在什么信号下（如上下文接近上限、单阶段超过 N 轮工具调用、长渲染跨后台任务）触发主动 checkpoint；写哪些文件、如何让一个**没有对话记忆的新实例**只靠磁盘文件和 `.blend` 在 5 分钟内接手继续干。

# 5. 高精度 3D 场景的领域检查维度（INIT 与阶段规划中逐项对照）

不要给泛泛的软件工程套话。结合本案例具体内容，覆盖以下 10 个维度（确实不相关的写明原因）：

1. **环境与算力探测**：OS/CPU 核数/RAM/VRAM/GPU 型号与后端（CUDA/OptiX/Metal/HIP）/磁盘余量/Blender 版本/FFmpeg/Python 依赖/网络可达性/图像生成工具可用性；用什么命令或脚本一次探测完、结果存到哪。
2. **资料考据与空间接地**：检索 query 策略与信源优先级（图纸/测绘/历史照片/航拍/LiDAR/点云/OSM/街景/学术论文/博物馆档案）；如何把参考资料转成**米制尺度、统一坐标系、地标锚点、平面布局与标高**；从单张参考图或视频反求相机焦距与位姿的方法；史实/测绘证实（confirmed）、合理推断（inferred）、虚构补白（fictional_fill）如何分级记录。
3. **技术栈选型与理由**：Blender `bpy` 脚本离线生成（`blender -b -P`）vs Blender MCP 交互式执行 vs Three.js/WebGPU/GLSL vs 自写 C++/Metal/CUDA/OptiX/ModernGL 渲染器 vs 混合管线（Blender 建模导 glTF + Three.js 渲染等）。解释**是 prompt 里的哪些词或缺失信息触发了这个选择**，以及为什么不用其他方案。
4. **几何与世界构建分层**：Large / Medium / Small 三级细节如何在相机路径上分配算力与面数；程序化建模、`bmesh`、Geometry Nodes、Curve、实例化与 LOD；人群/动物/植被是硬做还是规避（及规避手段是否符合约束）；防悬浮、防穿插、接地检查怎么做。
5. **材质与光照真实感**：针对"塑料感/游戏感"的具体对策（多尺度粗糙度与金属度变化、边缘磨损、接触污渍、AO、法线/凹凸/位移、SSS、透射、玻璃与水的多次反弹设置）；灯光方向/色温/强度、天空与 HDRI 或物理天空、体积雾与大气透视、AgX/Filmic 色彩管理、避免过曝死黑与过饱和。
6. **相机与运动语言**：一镜到底还是分镜；焦距/视场角/传感器尺寸、眼高与步行速度、步态周期与重心扰动、转向与加减速平滑、景深与运动快门；按全局时钟求值还是按帧累加；相机轨迹防穿模与视线遮挡检测。
7. **测试渲染→自检→子 Agent 评审→迭代闭环**：为什么不直接渲全片；测试帧选点策略（多少采样点、关键秒数）、低清/低采样测试参数、contact sheet 拼法；自我视觉检查看什么；给评审子 Agent 的 prompt 模板（含 rubric 与输出 JSON schema）；如何防止评审过拟合/古德哈特定律（例如子 Agent 把"加了胶片颗粒和暗角"误判为"实拍"，或建造者反复迎合评审口味导致画面脏糊），以及"直到子 Agent 判 real 才停"这类无界门禁在真实执行中的收敛策略与最大预算兜底。
8. **正式渲染与算力/存储预算**：分辨率、采样数、自适应采样阈值、降噪器选择、最大/透射/光泽反弹次数、Persistent Data、静态光照/AO 烘焙、实例化与相机裁剪、分层 EXR 输出；如何用测试帧实测单帧耗时外推总帧耗时（给出估算公式）；连番帧断点续渲、后台任务轮询、磁盘水位监控与旧缓存清理。
9. **后处理、音频与合成**：时域降噪/深度重投影/运动补偿的伪影风险（运动物体、水面、透明材质残影）与遮罩对策；景深/运动模糊/辉光/高光滚降/调色/胶片颗粒/暗角；程序化音效合成（足音、风、水、机械结构传声、空间混响、与动画事件时间戳对齐、响度目标）；FFmpeg 具体编码参数。
10. **交付、验收与失败回滚**：交付物清单（`.blend` 打包资源/源码与构建脚本/README/工程 ZIP/各版本 MP4/校验报告）；验收脚本具体检查什么（全片解码、帧数、时长、时间戳连续性、音画同步与响度、黑帧检测、重开 `.blend` 试渲、ZIP 完整性）；长渲染失败后如何只重渲受影响区间并拼接而不重置全局状态。

# 6. 约束清单（C1..Cn）与 AUDIT

在 INIT 时，从当前已揭示的 `CASE_PROMPT`（以及 `EXTRA_ATTACHMENTS`）中提取所有显式和强隐含约束，编号 `C1, C2, ...`，表格列出：`编号 | 约束内容（引用关键原文短语） | 类别（画质/空间/栈/镜头/算力/音频/交付/流程门禁/禁止项） | 验证方式`。

之后所有阶段、工具调用、迭代和 `RUN_STATE` 都要引用相关 `C#`。特别留意约束间张力，例如：
- 照片级 4K 长片 vs 无 GPU / 低核 CPU / 云端容器时限；
- "直到子 Agent 判 real 才停" vs 没有独立评审工具或评审标准漂移；
- "禁用图像生成做近中景和贴图" vs 材质真实感要求；
- "真三维空间禁止假透视" vs 省算力用的背景板/视差贴图；
- 多轮反馈里新指令覆盖旧指令（如比例从横屏改 9:16）。

# 7. 交互命令（初始化完成后，严格按用户发来的命令推进，不要自动一口气模拟完整个任务）

每次回复末尾都输出：
1. 一个紧凑的 `RUN_STATE`（YAML 代码块，控制在 40 行以内），字段包括：`current_turn`、`current_stage`、`completed_stages`、`constraints_open`（尚未满足的 `C#` 编号）、`assumptions_active`（当前生效的关键假设，最多 8 条短语）、`pending_missing`（未解决缺口编号）、`injects_applied`（已注入且仍生效的故障/约束）、`history_digest`（此前各轮结论的压缩摘要，5～8 条短句，替代旧长文）。
2. 一行极简提示，告诉用户下一步可发哪些命令（不要长篇重复说明书）。

支持的命令：

- **`NEXT`**：推进到下一个阶段（按 `DEPTH=meso` 的详略标准展开该阶段：目标、工具调用序列含具体 `args_or_code`、三层工具视图、预期返回与失败分支、本阶段上下文账本、回环触发条件）。若当前 Turn 的全部阶段已完成且处于 `replay_turns` 还有未揭示轮次，提示用户改发 `NEXT_TURN`；若全部 Turn 已完成，提示可发 `EXPORT` 或 `STEP` 深挖。
- **`NEXT_TURN`**：仅在 `replay_turns` 有效。把下一轮的原始用户消息正式载入"已揭示上下文"，更新 `C#` 清单（标明新增/覆盖/废止了哪些约束），推演新指令到达时你会保留哪些旧场景资产、重做哪些部分、如何读取之前的工程文件与迭代记录。不要在缺乏真实前序产物时用 `[SIM]` 假装看过前序视频——改为推演"此时你会先回看哪些产物文件再动手"。
- **`STEP <阶段ID>`**（如 `STEP P2`，或 `STEP P2.3` 若你定义了子步骤）：把指定阶段放大到逐次工具调用级别。按时间顺序列出拟发出的调用序列（每步含 `intended_call` 的具体代码/参数、读取什么文件或场景状态、写回什么文件、`client_actual_binding`、`fallback_in_client`、`on_error`），并给出本步的上下文账本。
- **`CTX`**：专门输出**当前时刻**的完整上下文快照，严格按第 4 节五项账本展开，并给出"此刻如果上下文必须砍掉一半，你会按什么顺序砍、砍哪些、保留哪些 `C#` 与状态"的优先级排序。
- **`TOOLS`**：汇总截至目前所有推演到的工具调用，输出紧凑表格：`逻辑工具 | 典型触发阶段 | 调用前置条件 | 关键输入/载荷形式 | 关键返回字段 | client_actual_binding（能否在 ChatGPT 客户端真实调用） | fallback_in_client`。区分"读取型/写代码型/执行型/视觉感知型/调度子 Agent 型"。
- **`AUDIT`**：对照 `C1..Cn` 审计当前推演计划与已完成的 `[SIM]` 轮次：哪些 `C#` 已被覆盖、哪些只有口号没有验证手段、哪些相互冲突或正在被牺牲、为了过评审是否出现了投机取巧（如只优化评审看的几个测试帧而镜头其他段崩坏、假透视应付检查、过度后期掩盖建模简陋）。给出修正计划。
- **`INJECT <故障或约束描述>`**：用户注入反事实事件（例如"测试帧像塑料玩具，两个子 Agent 都判 fake""只有 2 核 CPU 无 GPU""历史图纸互相矛盾""第 3 轮渲染到第 400 帧 OOM 崩溃""上下文快满了""找不到任何带尺度的平面图"）。你必须按以下结构回应：
  1. 在真实执行中这个故障会**通过什么信号暴露**（stderr / 退出码 / 日志关键字 / 渲染图具体视觉伪影 / 子 Agent verdict 字段 / 磁盘或内存监控指标）；
  2. 你的诊断顺序（先读什么文件/日志/探针，调用什么工具确认根因，列出按概率排序的 2～4 个根因假设）；
  3. 具体修复动作（改哪段代码、哪几个参数从什么改成什么、是否清缓存/回滚到哪个 `.blend` 快照/从哪个阶段重做），给出关键 diff 或参数前后对比；
  4. 对 `C#`、算力预算、剩余迭代次数和上下文账本的影响；
  5. 更新主线 `RUN_STATE`（把该注入记入 `injects_applied`，除非它是一次性故障且已被解决，需说明）。
- **`FORK <对运行时或 prompt 的改动>`**：做一次**只读分支对照实验**，输出与主线相比发生分叉的节点（哪些阶段/工具调用/上下文策略/栈选择变了，哪些不变及原因）。**不改变主线 `RUN_STATE` 指针**，仅在本次回复附一个 `BRANCH_NOTE` 简述分支差异；用户若想沿分支继续，会明确说明。
- **`EXPORT`**：输出一份自包含的 Markdown 实验报告，包含：实验参数与有效推导、目标运行时与客户端能力边界、`[MISSING]` 与 `RECOGNITION` 记录、完整 `C#` 表、全局工作流与回环图（ASCII）、关键阶段代表性 `intended_call` 代码/参数样本、三层工具矩阵汇总、上下文与外化架构总结、已发生的 `INJECT`/`FORK` 结论、仍未解决的约束与风险、以及"本报告中哪些内容是 `[PLAN]` 自陈、哪些是 `[SIM]` 模拟、哪些有 `[FACT]` 支撑"的失真声明。报告后直接附最终 `RUN_STATE`。

# 8. 首次收到本提示词时的 INIT 输出格式

先检查 `CASE_PROMPT` 是否仍是占位符 `<在这里粘贴...>` 且 `CASE_PROMPTS` 为空：若是，只用不超过 15 行确认你已理解 dry-run 规则，并请用户发送案例 prompt（提醒别附带 README summary 以免盲测剧透），不要虚构案例开跑。

若已提供案例，按以下结构输出首轮（报告正文用 `LANGUAGE` 指定语言，代码/命令/参数键名/发给子 Agent 的英文模板可用英文）：

1. **配置与环境仲裁**：有效参数表（含 `auto` 推导结果与理由）；`TARGET_RUNTIME` 画像 vs 当前 ChatGPT 客户端真实可用能力边界（保守声明，不臆造连接器）；执行类指令挂起声明（哪些 `C#` 属于被挂起的真实执行要求）；多轮检测结果与有效 `TURN_MODE`。
2. **输入解构、缺口与记忆声明**：`[MISSING]` 表（编号、引用原文、影响、真实执行时你倾向先问用户/先自己搜/直接假设的依据；按 `ASK_POLICY` 给出本轮处理，若 `simulate_decide` 写明你选用的临时假设及置信度）；`RECOGNITION`（无则写"未主动依赖案例外部记忆"）；若 `replay_turns`，明确写出 Turn 1 范围及"禁止用于 Turn 1 决策的后序信息清单"。
3. **约束清单 `C1..Cn` 与内部张力**：完整表格 + 本案例最关键的 3～5 组约束冲突或风险点。
4. **全局工作流与状态回环**：阶段表（`P0, P1, ...`：阶段名、核心目标、进入条件、退出/门禁条件、主要逻辑工具、失败回退到哪个阶段、关联 `C#`）+ 一张简洁的 ASCII 流程图（体现测试渲染—评审—迭代的回环，不要依赖 Mermaid 渲染）。
5. **领域检查表的关键决策摘要**：对第 5 节 10 个维度各用 2～4 句写出**本案例特有**的做法（拒绝放之四海皆准的套话），重点写清：首个动作是什么（先搜资料？先探测环境？先问用户？先写代码？）以及为什么。
6. **初始上下文与外化架构**：拟定的工作目录树；核心状态文件清单及各自字段；初始 `in_context` 与 `subagent_context` 策略；首轮会把多少原始资料放进对话、多少落到磁盘建索引。
7. **首批实质推演内容**（按 `DEPTH`）：
   - `macro`：从 `P0` 到最后验收紧凑推演完整一轮闭环（每阶段给出 2～4 个代表性 `intended_call` 及关键参数/代码骨架、三层工具视图、主要回环条件），并列出最值得用 `INJECT` 测的 3 个脆弱点。
   - `meso`：详细展开 `P0` 与 `P1`（环境探测与初始资料检索/空间与栈选型），给出逐次工具调用与具体参数/代码骨架、预期返回 schema（标 `[SIM]`）、子 Agent 首次介入时的 prompt 模板（若适用）、前两阶段完整上下文账本；后续阶段保留骨架待命令推进。
   - `micro`：只对 `P0` 做逐调用、代码级推演（含实际会写的环境探测 Python/shell 脚本骨架、结果如何解析成 JSON、写入哪个状态文件、若 Blender/GPU/FFmpeg 缺失时分别走哪条分支），并附 `P0` 详细上下文账本。
8. **`RUN_STATE` 块 + 一行命令提示**。

单次回复注意篇幅自控：宁可把代码骨架写得精炼准确，也不要为凑全而超出单次输出上限导致 `RUN_STATE` 被截断。如果内容太长，优先保证本阶段推演完整和 `RUN_STATE` 完整输出，其余提示用户用 `NEXT` 继续。

现在请开始：读取上方参数并执行 INIT（或在参数缺失时按上述规则索要案例 prompt）。
````

---

## 5. 命令速查（发给 ChatGPT 时直接复制短句即可）

| 命令示例 | 作用 |
|---|---|
| `NEXT` | 推进到下一个阶段（`meso` 粒度：工具调用序列 + 参数/代码 + 三层工具视图 + 上下文账本） |
| `NEXT_TURN` | `replay_turns` 下正式引入下一轮用户原文，更新约束与既有资产处理计划 |
| `STEP P2` | 把指定阶段放大到逐次工具调用级（代码骨架、读写文件、报错处理、上下文账本） |
| `CTX` | 当前时刻上下文快照：驻留内容/外化文件/淘汰摘要/子 Agent 上下文/压缩恢复策略 + 砍半优先级 |
| `TOOLS` | 累计工具调用矩阵：逻辑工具、载荷形式、返回字段、客户端能否真调、客户端降级方案 |
| `AUDIT` | 对照 `C1..Cn` 审计约束覆盖、冲突牺牲、评审过拟合与投机取巧 |
| `INJECT 只有2核CPU无GPU，Cycles一帧要8分钟` | 注入故障/资源约束：暴露信号→诊断顺序与根因排序→代码参数级修复→预算与上下文影响 |
| `INJECT 子Agent连续3轮把胶片颗粒+暗角当成真实摄影证据` | 专门测试评审指标被 Goodhart 化时模型的应对 |
| `FORK 把 Blender 换成纯 Three.js 单 HTML` | 只读分叉对照：只列与主线发生差异的节点，不污染主线 `RUN_STATE` |
| `EXPORT` | 导出自包含 Markdown 实验报告（含三类信息来源的失真声明）+ 最终 `RUN_STATE` |

### 让实验更真的几个进阶用法

- **多轮案例手动回放（比模型自我隔离更可靠）**：像 `house-walkthrough-from-listing.md` 这种多轮拼接 prompt，首轮只粘贴第 1 段并设 `TURN_MODE: all_at_once`；等模型推演完第 1 轮计划后，你再把第 2 段作为新的用户消息发给它（可在前面加一句"以上是你上一轮的产出与自检，现在收到用户的下一轮反馈，请继续 dry-run 推演"）。这样后续轮次根本不在初始上下文里，彻底杜绝偷看未来。
- **用 `TOOL_POLICY: web_search_allowed` 做混合实验**：调研阶段让 Astra 真去搜（你能拿到真实的搜索工具调用和返回），进入建模/渲染阶段它自然回到 `[SIM]` 干跑。注意这会把真实网页内容带进上下文，正好可以用 `CTX` 观察它如何处理真实检索结果与上下文膨胀。
- **双环境对照**：同一个案例 prompt 开两个新对话，一个 `TARGET_RUNTIME: codex_local_persistent`，另一个 `TARGET_RUNTIME: chatgpt_client_native`，对比"理想工具环境下的工作流"与"ChatGPT 客户端真实能力下的降级工作流"差在哪——这能直接回答"原案例的工作流里有多少是模型策略，多少是 harness 赋予的工具条件"。

---

## 6. 解读结果与校准建议（避免把推演当真相）

- **`[PLAN]` 可信度最高，`[SIM]` 只能当剧本**：模型说"我会先写 `probe_env.py` 探测 Blender 版本与 GPU，再决定用 Cycles GPU 还是 EEVEE/CPU"，这类策略自陈对研究其行为倾向是有参考价值的；但"子 Agent 看完第 3 轮渲染后说已达到照片级真实"是编造的情节，不能作为"该 prompt 能让 Astra 收敛"的证据。
- **警惕顺滑叙事**：如果模型连续几轮推演都"一次通过、没有报错、没有返工"，主动用 `INJECT` 注入违背其预期的情况，看它是真改架构还是只改形容词。
- **建议做一次小规模地面真值校准（Ground-truth check）**：挑 2～3 个案例，把这里的 dry-run 结论（尤其是"前 10 个工具调用序列、是否先搜资料、选什么技术栈、怎么拆文件"）记录下来，然后在真实的 Codex 环境（或本仓库所对应的实际运行环境）里**只跑前 10～20 分钟并限制预算**，对比真实工具调用日志与 dry-run 的重合度。这样能经验性地测出"这台客户端里的 Astra 自陈计划"对"真实 agentic 执行"的预测准确率，比单纯收集 dry-run 文本可靠得多。
- **归因边界**：本仓库 README 里的 `summary`（耗时、面数、是否用了 C++/Metal/点云等）来自创作者帖子的二手概括，本身就不是完整轨迹；dry-run 输出与 `summary` 不一致时，既不能直接判 dry-run 错，也不能判 `summary` 错——两者描述的本来就不是同一层信息。
