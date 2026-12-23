# 镰仓高校前踏切：Blender 5.2 LTS + Godot Mono 4.8 可互动版提示词（双官方/指定 MCP 驱动）

## 为什么这里只有镰仓（原版“可玩性”判定）

按你在上一轮的确认（1/2 时只生成镰仓版），本文件**只包含镰仓高校前**，不包含高架车站：

- **镰仓高校前：原版 Three.js prompt 明确可玩。** 原文要求 `リアルな一人称視点の歩行体験としてプレイできるようにしてください`（做成可作为真实第一人称步行体验游玩的场景，[`prompts/kamakura-koko-mae-crossing-threejs.md:21`](../prompts/kamakura-koko-mae-crossing-threejs.md)），并要求实际在场景中走动和从多视角检查。它是“第一人称自由漫游/模拟散步”意义的可玩，不是带胜负计分的街机游戏。
- **高架车站：原版只要求自动运镜漫游视频。** 原文写的是 `walkthrough camera` + `Render the walkthrough as a 15-second 1920x1080 video at 30 fps`（[`prompts/tokyo-elevated-station-threejs.md:32`](../prompts/tokyo-elevated-station-threejs.md)），没有用户操控要求，按你的选择不生成其互动版。

> 本文件中的工程提示词是派生改写文本，不是 norio 的创作者原文，也不属于 C1–C9 的 33 个正式样本。

---

## 指定技术栈与 MCP 的真实边界（已核对官方文档）

| 组件 | 本提示词采用的依据 | 关键边界（已写进提示词防假跑） |
|---|---|---|
| **Blender 5.2 LTS + Blender Lab 官方 MCP** | [Blender 官方 MCP 页面](https://www.blender.org/lab/mcp-server/) 与 [官方仓库 `projects.blender.org/lab/blender_mcp`](https://projects.blender.org/lab/blender_mcp)：工具为 `execute_blender_code`、`execute_blender_code_for_cli`、`get_objects_summary`、`get_blendfile_summary_missing_files`、`get_python_api_docs`、`render_thumbnail_to_path`、窗口/区域截图等 | 这是官方精简工具集，**不是**社区 `ahujasid/blender-mcp`（社区版是 `get_scene_info` / `execute_code`，且带资产库工具）。`_for_cli` 后台进程可能对应不同 Blender 二进制，需分别核验版本 `(5, 2)`。官方明确警告：该服务**无防护执行模型生成的 Python**，应在独立目录/备份后使用 |
| **Godot Mono 4.8 + IvanMurzak Godot-MCP** | [IvanMurzak/Godot-MCP README](https://github.com/IvanMurzak/Godot-MCP)（明确 CI 覆盖 Godot 4.3–4.8，要求 `.NET` 版 Godot 编辑器）与 [tools.md](https://github.com/IvanMurzak/Godot-MCP/blob/main/docs/tools.md)：`rql-query/mutate/schema`、`script-*`、`script-build`、`csharp-exec`、三种 editor 截图、`game-run` | ① `game-run` 是**无窗口**运行（固定 60 FPS、最多 60 秒），只回日志，**不能证明可玩或画面达标**；② 三种 `screenshot-*` 拍的是**编辑器**视图，`savePath` 必须在项目内、不能覆盖已有文件；③ `script-build` 后台编译并触发 C# 程序集重载，可能短暂断连；④ `runtime-errors-*` 默认未启用时返回 `available:false`，不等于 0 错误（见 [runtime.md](https://github.com/IvanMurzak/Godot-MCP/blob/main/docs/runtime.md) 与 [runtime-security.md](https://github.com/IvanMurzak/Godot-MCP/blob/main/docs/runtime-security.md)） |
| **Godot 4.8 交互与画面验证方式** | Godot 官方 [`Camera3D`](https://docs.godotengine.org/en/stable/classes/class_camera3d.html)、[`CameraAttributes`](https://docs.godotengine.org/en/stable/classes/class_cameraattributes.html)、[`CameraAttributesPractical`](https://docs.godotengine.org/en/stable/classes/class_cameraattributespractical.html)、[`SystemFont`](https://docs.godotengine.org/en/stable/classes/class_systemfont.html) 文档 | 自动曝光**只在 Forward+** 支持（开关名是 `auto_exposure_enabled`）；`keep_aspect = KEEP_HEIGHT` 时 `fov` 是**垂直 FOV**（24 mm 全画幅焦距对应约 53° 垂直 FOV，不是 `fov=24`）；HUD 日文用 `SystemFont` 并实图验字。提示词用**非无头 Godot 进程 + 真实 `Input.ParseInputEvent` 输入事件注入 + 真实物理与渲染帧抓取**做可玩验证，并如实标为引擎输入事件注入（不冒充物理键盘 HID） |

---

## 发送前：你的本地环境需要满足的连接条件（很重要）

这类双 MCP 任务应当在 **Codex 或其他本地 MCP 客户端**里运行（普通 ChatGPT 网页对话通常不会因为你本机装了插件就自动获得这两个 MCP 工具；以会话里实际出现的工具列表为准）。发送前请确认：

1. **Blender 端已连接当前客户端**：
   - 打开 **Blender 5.2 LTS**，启用 Blender Lab MCP 插件并启动它的本地服务；MCP server 进程也已在你的 AI 客户端里注册（官方要求插件与 server 配套，最好同 release 版本）。
   - 当前打开的 Blender 文件若是无关工作或含未保存修改，请先另存/备份；提示词会拒绝在未保存文件上执行 `read_factory_settings` 清空场景，优先在独立工作目录生成新的 `kamakura_master.blend`。
2. **Godot 端 MCP 绑定到“正确的目标项目”**：
   - Godot-MCP 是**按项目路径绑定服务器 URL**的编辑器插件：装了插件的项目 A 连上 MCP，不代表你另建的项目 B 会被它控制。
   - 最省事的准备方式：先在 Godot **4.8 .NET（Mono）**里新建/打开一个专门给本任务的**空白 C# 项目**（例如 `KamakuraGodot42` 或 `KamakuraGodot` 空目录），在 Project → Tools → C# 创建 C# solution（若尚无 `.csproj`），确认 `addons` 里的 Godot-MCP 已启用（或在终端运行 `godot-cli install-plugin <项目目录>`），在 AI Game Developer dock 里 Start Server，然后用 `godot-cli setup-mcp codex <项目目录>`（或你的客户端对应 id）写入 MCP 连接。
   - 如果当前会话是在你配置好这个项目 **之前**启动的，请**重开一个新会话 / 重连 MCP**，让客户端加载新的 MCP 工具列表。Godot-MCP 官方建议 `.NET 10 SDK`（`.NET 8` 仍支持），先在本机装好对应 `dotnet --info` 可用的 SDK。
   - 提示词的 P0 会调用只读工具读出当前连接的 `ProjectSettings.GlobalizePath("res://")`，只有确认它是个可用于本任务的专用项目后才开工；如果它指向你别的游戏工程，会停下来问你，不会乱改。
3. **安全与凭据**：
   - 把目标 Godot 项目放进 Git 或先备份（Godot-MCP 官方也提醒 MCP 调用会改工程并执行 C#）。不要把包含 token 的配置文件或环境变量贴进对话；提示词与追踪日志规则已要求对 token 脱敏。

---

## 参考照片（沿用上一轮找到并落盘的 S 尺寸图）

![参考照片](refs/kamakura-koko-mae-crossing-pakutaso-16796-s.jpg)

- 本地文件：[`meta-prompts/refs/kamakura-koko-mae-crossing-pakutaso-16796-s.jpg`](refs/kamakura-koko-mae-crossing-pakutaso-16796-s.jpg)（800×533，S 尺寸，SHA-256 `76679d313a5425d645f349a786d6c01b78e659c97223e72927ef7aed785c98f7`）
- 出处与署名：[PAKUTASO ID 16796](https://www.pakutaso.com/20161147335post-9716.html)｜**Photo by すしぱく / PAKUTASO**｜利用规约：[https://www.pakutaso.com/userpolicy.html](https://www.pakutaso.com/userpolicy.html)
- 在互动版中的角色：**只做外部美术考据与机位对比参考**。提示词明确禁止把它放进 Godot `res://`、禁止作为游戏内贴图/背景板/UI 图片或打包进导出游戏（只在外部 `renders/lookdev/` 做并排 lookdev 对照图）。
- 该图为 PAKUTASO 免版税素材（非 CC0），免费二次分发限 S 尺寸且须附带条款提示。转发时请保留：

> The materials used in this template are free materials from PAKUTASO [https://www.pakutaso.com]. If recipients of secondary distributions wish to continue using these materials, they must download them from the official PAKUTASO site themselves or agree to PAKUTASO's Terms of Service [https://www.pakutaso.com/userpolicy.html]. Please note that if you cannot agree, you may not use the materials.

---

## 两段提示词怎么选

- **第 1 节：纯制作任务提示词（推荐在本地 Codex + 两个 MCP 已连接时使用）**
  - 新开 Codex 会话（确认工作目录在仓库根目录；不在时把提示词里参考图路径替换为该 `.jpg` 的绝对路径，或直接附上图片），粘贴第 1 节 `text` 块全文即可。
  - 思考强度：复杂双 DCC 跨管线建议固定 **Extra High** 起步（横评对照必须固定同一档），追求高完成度可全用 **Max**。思考强度在客户端界面/配置里选，写在文本里不会切换。
- **第 2 节：带“实跑并全程记录”追踪协议的版本**
  - 与第 1 节的 `CASE_PROMPT` **逐字一致**，按本任务把默认参数调为：`EXEC_MODE: "mcp_preferred"`、`MISSING_TOOL_POLICY: "ask_user"`、`RUN_BUDGET: "standard"`、`IMAGE_GEN_POLICY: "forbidden"`。其余保持 `WEB_POLICY: "allowed"`、`JUDGE_MODE: "auto"`、`CONTEXT_POLICY: "blind"` 等模板默认。
  - 为什么 `MISSING_TOOL_POLICY` 改成 `"ask_user"`：你指定了这两个 MCP。如果它们已安装但没接入当前会话，直接 `bridge_pause` 会绕开 MCP 打包脚本让你跑，或 `auto_downgrade` 会静默换成别的路线；先问你才能决定是去连 MCP 还是授权降级。
  - 为什么 `RUN_BUDGET` 改成 `"standard"`：`quick` 只跑一轮微循环就停；互动工程需要跑完构建、非无头输入/碰撞/交互验收和多轮 lookdev，`standard` 会继续推进主要里程碑（仍在回合边界做 checkpoint，长任务可分轮继续）。
  - 第 2 节代码块**末尾**已经附上为 Codex/本地 MCP 客户端写的 `# 10` 环境适配段（本地绝对路径 `<RUN_DIR>`、token 脱敏、本地读图 PIN 验证、`script-build` 重连处理），因此**整段复制第 2 节一个代码块即可**。

---

## 1. 纯任务提示词（直接下达 Blender 5.2 LTS + Godot Mono 4.8 互动版制作任务）

```text
Build a genuinely playable, interactive first-person 3D recreation of the Kamakura-Koko-Mae No. 1 railway crossing area (鎌倉高校前1号踏切) at golden hour, using Blender 5.2 LTS for asset/environment creation and Godot Mono 4.8 (.NET / C#) for the real-time interactive runtime. Drive Blender through the official Blender Lab MCP and the Godot editor through IvanMurzak's Godot-MCP, using real MCP tools exposed in this session.

The original Three.js prompt explicitly asked for a playable first-person walking experience (`プレイできるようにしてください`). Deliver a runnable, user-controlled Godot game project — NOT a camera walkthrough video, NOT a Blender-only scene, and NOT a Three.js/HTML app.

0. P0: Real MCP binding, version, project identity and safety gates (before any heavy work)

A. Verify tools actually exposed to this session (never invent names)
- Inspect this session's callable tools and their input schemas. MCP clients often add server prefixes (e.g. `mcp__<server>__<tool>`) or normalize hyphens to underscores. Map logical names below to the exact exposed tool identifiers by matching name pattern, description and input schema. Never call a guessed tool name or log an MCP call you did not issue.
- Identify OFFICIAL Blender Lab MCP by its signature tools: `execute_blender_code`, `execute_blender_code_for_cli`, `get_objects_summary`, `get_object_detail_summary`, `get_blendfile_summary_datablocks`, `get_blendfile_summary_missing_files`, `get_blendfile_summary_path_info`, `get_python_api_docs`, `render_thumbnail_to_path`, `render_viewport_to_path`, `get_screenshot_of_area_as_image` / `get_screenshot_of_window_as_image` (plus `search_api_docs` / `search_manual_docs` where exposed). Do NOT confuse it with community Blender MCP servers (`get_scene_info`, `execute_code`, asset-library downloads). Official Blender Lab has no asset-library download tools — build in code.
- Identify IvanMurzak Godot-MCP by its signature tools: `rql-query`, `rql-mutate`, `rql-schema`, `script-create`, `script-update`, `script-read`, `script-attach-to-node`, `script-build`, `csharp-exec`, `screenshot-viewport`, `screenshot-camera`, `screenshot-isolated`, `game-run` (logical names are hyphenated; its MCP server entry is often named `ai-game-developer`, but use the prefix actually in your session).
- CRITICAL: "installed on the computer/editor" != "mounted in this AI session". If either server's tools are absent from this session's tool list, STOP before modifying project files, tell the user which server is not connected to the agent, and give connection steps. Never simulate MCP calls or silently write files directly while claiming MCP did it.

B. Blender 5.2 LTS and scene-safety gate
- Call the real Blender MCP `execute_blender_code` with a READ-ONLY snippet returning compact JSON: `bpy.app.version`, `bpy.app.version_string`, `bpy.app.binary_path`, `bpy.data.filepath`, `bpy.data.is_dirty`. Require official Blender 5.2.x LTS (`tuple(bpy.app.version[:2]) == (5, 2)`).
- If you also use `execute_blender_code_for_cli` (or shell `blender -b`), run the same version probe there too — CLI may spawn a different binary. Record all executable paths. Version mismatch -> stop and report, never silently substitute another version.
- The official Blender Lab server executes Python without guards. Never run `bpy.ops.wm.read_factory_settings()` on an open file with unsaved user changes (`bpy.data.is_dirty`) and never overwrite an unrelated `.blend`. Generate a new dedicated `<WORKSPACE>/blender/kamakura_master.blend`. Never write the same `.blend` concurrently from GUI MCP and background CLI processes. Work in short atomic script stages that write result JSON files and return <2 KB summaries so one MCP call never times out mid-build.

C. Godot Mono 4.8 + Godot-MCP project-binding gate
- Make real read-only Godot-MCP calls (`rql-query` / `rql-schema` and read-only `csharp-exec`). In `csharp-exec` return compact values (with needed `using` directives so code compiles cleanly): `ProjectSettings.GlobalizePath("res://")`, `OS.GetExecutablePath()`, `Engine.GetVersionInfo()`, whether an assembly named `GodotSharp` is loaded (`AppDomain.CurrentDomain.GetAssemblies()`), `OS.HasFeature("C#")` and `OS.HasFeature("dotnet")` (informational), `OS.GetName()`, and `RenderingServer.GetCurrentRenderingMethod()`. Also run `<editor_executable> --version` and `dotnet --info` via shell and save results.
- Require Godot **4.8.x** in its .NET/Mono edition. Prove .NET/C# operation concretely (`GodotSharp` assembly loaded, `csharp-exec` executes C#, and `script-build` / `dotnet build` compiles C#) rather than trusting only a feature-tag string. Godot-MCP README states CI coverage for Godot 4.3–4.8 and recommends .NET 10 SDK (.NET 8 still supported); keep the `.csproj` `Godot.NET.Sdk` version and target TFM generated for Godot 4.8 and use a compatible installed `dotnet` SDK.
- Godot-MCP is a C# editor addon: the target project MUST have `.csproj` + `.sln` and Godot-MCP enabled in THAT project. Preserve `addons/` files, Godot-MCP NuGet package versions and plugin settings.
- PROJECT BINDING RULE: IvanMurzak's Godot-MCP server URL is tied to a specific project path. Therefore `<GODOT_ROOT>` = the exact absolute `ProjectSettings.GlobalizePath("res://")` reported by the connected Godot-MCP editor. Do NOT create a new Godot folder elsewhere and assume Godot-MCP controls it.
  - Before editing `<GODOT_ROOT>`, verify it is a dedicated project for this task (inspect project name, directory and existing files). If it is an unrelated game or unsuitable directory, STOP and ask the user.
  - If a new dedicated project must be prepared by the user, give exact local commands/steps: create Godot 4.8 .NET project + C# solution, run `godot-cli install-plugin <dir>` (or enable matching AssetLib addon + NuGet refs), open editor and Start Server (local loopback/token or their existing mode), run `godot-cli setup-mcp <agent> <dir>` with the matching server URL, and start a NEW agent session/reconnect MCP if the client only loads MCP servers at startup. Never print or ask the user to paste token values into chat.
  - Do NOT edit global MCP configs, kill/restart user editors, or change Godot-MCP's own NuGet versions without explicit user approval.

D. Paths, backups and secret hygiene
- Resolve and record `<GODOT_ROOT>` and a separate `<WORKSPACE>` (a new dedicated task workspace directory outside `<GODOT_ROOT>`) into `manifests/paths.json`. Layout:
  - `<WORKSPACE>/blender/` (`src/`, `kamakura_master.blend`, staging exports)
  - `<GODOT_ROOT>/` (`project.godot`, `.csproj`, `.sln`, `scripts/`, `scenes/`, `assets/`, `data/`, plus `qa_screenshots/` containing a `.gdignore` file for editor-only QA images)
  - `<WORKSPACE>/{refs_external,manifests,renders,logs,reports}` (`refs_external/` is OUTSIDE Godot `res://`)
- Back up or `git` snapshot `<GODOT_ROOT>` before edits (never stage secrets or `.godot/` caches). Never delete or overwrite outside `<GODOT_ROOT>` and `<WORKSPACE>`.
- NEVER print bearer tokens, `Authorization` headers, `GODOT_MCP_TOKEN`, `.env` secrets or token-bearing MCP config into chat/stdout/logs. Redact them in any logged command/config excerpt. Do not read or commit `user://godot-mcp-config.json` (plaintext token storage per Godot-MCP docs).

E. Reference photo (external visual reference only)
- Candidate local file: `meta-prompts/refs/kamakura-koko-mae-crossing-pakutaso-16796-s.jpg` (800x533 S-size image, PAKUTASO ID 16796, Photo by すしぱく, source page https://www.pakutaso.com/20161147335post-9716.html). Use an absolute path supplied in the user message/`EXTRA_ATTACHMENTS` if cwd is not the repo root. Copy it to `<WORKSPACE>/refs_external/` (outside Godot) and record SHA-256. If unavailable, ask the user for the image and pause reference-dependent work.
- Open it through a REAL vision channel (chat image attachment, local image-viewing tool, etc.) so pixels enter your visual context — printing image dimensions with Python is NOT seeing it. In `manifests/reference_check.json` record the real channel and concrete landmarks you actually see (dark green lower body / cream window band on car 1001, rounded roof & pantograph/roof gear, black-yellow crossbucks and warning lamps, arms, overhead wires, `線路内立入禁止` sign, asphalt cracks/wear, sea horizon). If your vision tool fails, say so and ask the user to attach it — never claim visual review you did not do.
- Use this photo for: livery/proportion/mechanism/wire/sign/asphalt layout ground truth and matched-angle lookdev comparison. Do NOT copy its diffuse cloudy daytime lighting (final look is golden-hour sunset) or treat its tight crop as the whole world.
- Keep the JPG OUTSIDE `<GODOT_ROOT>`: NEVER import it as a texture, skybox/backdrop, UI image, or asset in an exported game. Only place it in external side-by-side lookdev sheets under `<WORKSPACE>/renders/lookdev/`. Credit `Photo by すしぱく / PAKUTASO` + source page + `https://www.pakutaso.com/userpolicy.html` in documentation.

1. Pipeline, coordinate and material contract
- Role split:
  - Blender 5.2 LTS via official Blender Lab MCP builds master `.blend`, modular Python builders, UVs, procedural textures, static kits, prefabs with clean pivots, collision proxies and Cycles lookdev renders, then exports `.glb` into `<GODOT_ROOT>/assets/models/` and textures into `<GODOT_ROOT>/assets/textures/`.
  - Godot Mono 4.8 (C# runtime) imports those assets, builds the native Forward+ real-time world with native shaders/lights/GI/reflections/fog/exposure, colliders, gameplay, UI and audio.
  - Label every image by source (`blender_cycles`, `godot_editor`, `godot_runtime_nonheadless`). Never present a Blender render or editor screenshot as a running-game capture.
- Shared manifest: write `world_layout.json` (copied byte-identical to `<GODOT_ROOT>/data/world_layout.json`) containing site anchors, track centerline points, crossing center, road/sidewalk/Route 134 ribbons, sea level/coastline, Enoshima anchor, prop placements, hinge positions, spawn/safe zones, interaction radii, waypoint route, camera presets, solar vector and quality presets. Canonical coordinates in JSON = Blender world meters `(x, y, z)` (Z-up, right-handed). Both Blender and Godot builders read this manifest.
  - Godot position mapping: `(x, z, -y)` from Blender `(x, y, z)`. Rotation mapping: `R_godot = M * R_blender * M^T` with `M = [[1,0,0],[0,0,1],[0,-1,0]]`. NEVER use negative scale (e.g. `scale.z = -1`) to convert axes — it mirrors winding and text. Apply positive scale on exported static meshes.
- Export clean modular GLBs rather than one tangled world file:
  - Static environment kits + `env_collision_proxies.glb` containing simplified `COL_*` meshes (converted by Godot C# to `StaticBody3D` + `CollisionShape3D` and hidden from rendering).
  - `train_car.glb`: ONE detailed car prefab with origin at track reference level/bogie midpoint, child marker `LOCAL_FORWARD` 1 m toward visual front, named wheels `WHL_*` with pivots on axle centers and pantograph root `PTP_Root`. Godot instances 2 cars and calibrates model-forward from `LOCAL_FORWARD` (never assume Blender forward maps directly).
  - `barrier_arm.glb`: ONE barrier arm with origin on its hinge shaft and child marker `ARM_TIP` at far tip. Godot derives arm direction from hinge->`ARM_TIP` and rotates about the true hinge axis.
- Node contract and reimport:
  - Write `manifests/node_contract.json` with required node paths/names per prefab. In Godot, instantiate each imported GLB via `ResourceLoader.Load<PackedScene>` and verify every required node exists; log and fail that check on missing nodes (no silent null fallbacks).
  - After Blender writes GLB/PNG files into `<GODOT_ROOT>`, call Godot's `EditorFileSystem` scan/reimport through a verified Godot-MCP editor call (check exact Godot 4.8 C# method names with `rql-schema` first). Verify `ResourceLoader.Load` succeeds before wiring scenes — external files written on disk are not guaranteed imported yet.
- Round-trip gate: export >=3 non-collinear `ANCH_*` Empty markers placed from manifest coordinates and import into Godot; measured Godot positions must match `(x, z, -y)` within 0.05 m. Measure railhead-to-railhead gauge in Godot = 1.067 m (±0.02 m) and car bounding box dimensions in meters (catch 100x scale errors).
- Pure-code assets and materials:
  - No downloaded 3D models, prebuilt scenes, stock-photo facade/background textures, reference-photo projection or AI-generated textures/backdrops.
  - Generate procedural PBR maps in Python/NumPy (check available modules in whichever Python runs — Blender Python has NumPy, do not assume PIL there): albedo, roughness, height-derived tangent normal (verify OpenGL +Y convention), and glTF ORM (`R=AO, G=Roughness, B=Metallic`); verify Godot `BaseMaterial3D` ORM/channel property mapping via `rql-schema`. Pack generated maps into `.blend`, export cleanly with GLB, and also load them in native Godot `StandardMaterial3D`/`ShaderMaterial` with triplanar/world-space variation so close views have crisp texel density.
  - Static Japanese signs and road `止まれ` text: build in Blender using a system Japanese TTF/OTF font and convert to mesh/curves before GLB export — zero font dependency or tofu in Godot, no mirrored normals/strings. Dynamic HUD Japanese labels: use Godot `SystemFont` (`font_names` with `"Hiragino Sans"`, `"Noto Sans CJK JP"`, `"Yu Gothic"`, `"Meiryo"`, `allow_system_fallback = true`, verify property names via `rql-schema`) and confirm visually in real screenshots. If host lacks any CJK font, log degraded fallback and use legible English HUD strings rather than tofu boxes.

2. Spatial layout, scene detail and Golden-Hour Forward+ look
- Real-place grounding: with web allowed, research OpenStreetMap/public map geometry and public reference photos/Street View for Kamakura-Koko-Mae No. 1 crossing; transform lat/lon to local meter tangent coordinates. Save provenance/license/fact in `<WORKSPACE>/refs_external/sources.md` and `manifests/layout_sources.json`, tagged `confirmed` / `inferred` / `fictional_fill`. Record conflicts and resolutions in `out/sources.md` (or `<WORKSPACE>/reports/sources.md`).
- Spatial sequence (all real 3D space, continuous from side/reverse views): public sloped street/sidewalk descending seaward -> single-track Enoden and crossing at slope foot -> Route 134 (国道134号線) immediately beyond -> Shichirigahama coast/beach and Sagami Bay -> distant 3D Enoshima island. Verify angles/offsets on maps; if map geometry conflicts with this textual order, record and justify the chosen compromise. Surround with 3D houses/blocks/coastline so outside the hero angle there is no void or photo billboard.
- Required detail sets:
  - Crossing hardware: yellow-black masts/housings/counterweights, black-yellow X crossbucks, twin red lamps with visors + real emission & red `OmniLight3D` illumination, direction-indicator details where appropriate, pivoted yellow-black barrier arms, bells, trackside plates (`鎌高1` style where verified), cabinets, fences, Japanese `線路内立入禁止` signs. Hinges/pivots must be real and non-intersecting.
  - Track & wires: 1.067 m narrow-gauge rails with polished running surface vs oxidized sides, sleepers, fastenings, gravel ballast, crossing deck panels flush with road, catenary masts/cantilevers/insulators/contact+messenger wires/droppers above track centerline, and separate utility poles with naturally sagging distribution wires and transformers — clean non-crossing electrical clearances.
  - Slope & street: asphalt road and sidewalks with curbs and curb-cut ramps on the walk route, retaining walls, guardrails, curve mirror, Japanese road signs, crosswalk and legible worn `止まれ`, drain grates, manholes, coastal houses with modeled window recesses/balconies and vegetation edges.
  - Enoden 2-car consist: classic dark green lower body and cream window/door band (car 1001 reference style), rounded roof, roof resistor/AC gear and diamond pantograph, doors/windows/wipers/headlights, bogies/wheels/underframe, reflective/transmissive glass and modeled interior depth (seats, grab rails/straps, floor, subtle warm lights). Second car consistent and coupled at realistic spacing.
- Procedural weathering & roughness contrast:
  - Salt/rust and salt-whitening on metal boxes/fittings/guardrails, rust streaks below bolts/hinges, chipped yellow-black paint; asphalt aggregate, cracks, patches, tire-polished tracks and faded thermoplastic markings; concrete formwork seams, rain streaks, efflorescence and moss at damp bases; aged train paint with lower-body grime and seam dirt.
  - Strong roughness separation: dry matte asphalt/ballast/stone vs wind-rippled sunset-reflecting ocean vs glossy train paint/glass/handrails. Avoid uniform noise or mirror-everything materials.
- Ocean, sky and solar geometry:
  - 3D ocean mesh with distance-appropriate subdivision/LOD, multi-wave vertex displacement (Gerstner-style) driven by a custom shader uniform `sim_time` set from the C# world clock (so world pause freezes waves), fine ripple normals, Fresnel with water IOR ~1.333, sky reflection, absorption tint and restrained shore foam. Sun glints on water must sparkle without clipping the whole sea white. Enoshima is real 3D landform/island geometry with subtle vegetation/harbor silhouette and aerial haze, not an image card.
  - Compute real solar position for documented site coordinates and chosen golden-hour JST date/time (`manifests/solar_lighting.json`: coordinates, date/time, azimuth, elevation, method). Place sun low from WSW Sagami Bay / Enoshima direction with `DirectionalLight3D` + physical/procedural sky aligned to same vector: warm rim/backlight, sea glitter, silhouettes and long crisp shadows cast up the sloped street. Verify shadow direction matches sun vector.
- Godot Forward+ rendering (verify in the RUNNING game):
  - Require `RenderingServer.GetCurrentRenderingMethod()` == `"forward_plus"` and log adapter name/vendor/API. Auto-exposure and SDFGI are NOT supported on Compatibility — never claim them if renderer falls back.
  - Real-time GI/lighting appropriate for dynamic golden sun: SDFGI and/or localized VoxelGI plus ReflectionProbe(s) and/or SSR (choose and tune based on `rql-schema` property names and measured FPS). Enable DirectionalLight3D shadows with tuned PSSM splits and local shadow max distance so near crossing barriers/rails/wires cast crisp shadows and distant city stays cheap.
  - Environment tonemapping (`Environment` enum constants verified in 4.8 — ACES or AgX where present), restrained glow on warning lamps/headlights/sea glints, and `CameraAttributesPractical` with `auto_exposure_enabled = true` and sensible `auto_exposure_scale`, `auto_exposure_speed`, `auto_exposure_min_sensitivity`, `auto_exposure_max_sensitivity` (assigned on active gameplay camera or consistently via WorldEnvironment and verified in runtime captures). Subtle sea haze/volumetric fog and mild vignette/grain shader are fine only if they do not hide weak geometry or blur details; keep DOF off or very subtle during free walking.

3. Interactive gameplay and controls (normal user mode)
- Starting normal game (`F5` or runner script without QA args) spawns the player in free-walk mode on the sloped sidewalk with a compact Japanese HUD and non-blocking 3-second controls hint. Never hijack user control with an auto-playing camera movie.
- InputMap (use PHYSICAL keycodes for Japanese JIS keyboard compatibility):
  - Persist bindings in `project.godot` (via verified RQL/C# editor API and save) AND idempotently ensure them at startup so editor and standalone builds both work.
  - Bind: `W/A/S/D` move, mouse look, `Shift` brisk walk, `E` interact, `0` free-walk mode, `1` slope classic preset, `2` crossing close preset, `3` sea-side reverse preset, `4` reference-photo matched preset, `P` world pause/resume, `R` reset player to spawn, `Tab` toggle HUD, `K` save photo PNG, `M` mute toggle, `Esc` release mouse / settings menu.
  - In QA, dump real `InputMap.ActionGetEvents(...)` to prove bindings exist.
- Player & camera (`PlayerWalker.cs` on `CharacterBody3D`):
  - Capsule (~0.30 m radius, ~1.75 m height), eye height ~1.60 m above ground; gravity, floor snap, slope limit, smooth acceleration/deceleration, curb ramps aligned to route. Normal movement never teleports (only explicit `R` reset does).
  - Use real Godot input (`Input.IsActionPressed` and `_Input`/`_UnhandledInput` events). Click captures mouse (`Input.MouseMode = Input.MouseModeEnum.Captured`), `Esc` releases; pitch clamped ±80°, sensitivity adjustable, camera stays upright.
  - Godot `Camera3D.fov` with `keep_aspect = KEEP_HEIGHT` is VERTICAL FOV in degrees. Use full-frame sensor height 24 mm: `fov = Mathf.RadToDeg(2f * Mathf.Atan(12f / focalLengthMm))` -> for 20–24 mm wide-angle focal length set ~61.9°–53.1° vertical FOV. Never set `fov = 24` (that is telephoto). Head bob only while moving (~1.5–2.5 cm vertical amplitude, tiny sway), zero at standstill.
  - Keys `1`–`4` smoothly transition camera to safe collision-checked preset positions/orientations (manual walk paused in preset mode); `0` (or pressing WASD, documented consistently) exits preset mode back to free walk from current camera without embedding in geometry. Verify via raycasts/sweeps that camera does not sit inside walls/poles.
- Crossing & train simulation (deterministic world clock advanced in `_PhysicsProcess(delta)`):
  - `CrossingDirector.cs` finite-state machine: `OpenIdle -> WarningActive -> BarriersLowering -> ClosedForTrain -> BarriersRaising -> Cooldown -> OpenIdle`.
    - `WarningActive`: red lamps alternate + bell starts while arms stay open for realistic approach lead time; then arms lower in `BarriersLowering`.
    - `ClosedForTrain`: arms horizontal; train enters and passes protected zone; lamps keep alternating.
    - `BarriersRaising`: begins only after train clears protected zone plus safety delay; lamps continue until arms fully open; then `Cooldown` (lamps off, arms open) debounce interval -> `OpenIdle`.
  - Log integer physics ticks and timestamps for `warning_started`, `barriers_closed`, `train_entered_zone`, `train_cleared_zone`, `barriers_fully_opened`. Enforce and test strict integer-tick ordering with >=1 tick separation between milestones.
  - Lamps: left/right red lens emission and `OmniLight3D` energy alternate out of phase (~0.5–0.6 s toggle, tunable); inactive lamp actually dark (not both glowing constantly). Crossing bell audio plays during warning active states.
  - Auto cycle every 45–60 s when `OpenIdle` (with obstruction check) so idle world feels alive; manual trigger below can also start a cycle.
- Proximity interaction (`E`), safety and debounce:
  - Marked safe control point / sign near crossing waiting area; when player is inside its configured radius show HUD prompt (`E：踏切・電車デモを開始` plus optional English subline).
  - Pressing `E` outside radius or during active cycle/cooldown is cleanly rejected with reason logged and no state corruption. Spamming `E` 10 times rapidly must never spawn a second train, duplicate coroutine or conflicting tween — assert at most one active consist and monotonic state transitions.
  - Track-obstruction sensor: before starting any new cycle (manual or auto), check whether player is inside protected track/crossing box (`Area3D` or physics shape query). If occupied, refuse start, emit `start_rejected_occupied_track` and show safety HUD notice (do not spawn a train through the player). Only start once clear.
- Mechanical collision & train kinematics:
  - Each rotating barrier arm carries a moving collision body (`AnimatableBody3D` with box shape rotated in `_PhysicsProcess` in sync with visual arm, or an empirically verified equivalent). Empirically verify a player pushing into the lowered arm is physically stopped outside the train's swept envelope. Static side fences guide players into the crosswalk gap. With arms raised in `OpenIdle`, the marked crosswalk gap must be physically passable; elsewhere static barriers prevent walking onto tracks.
  - `TrainController.cs`: track centerline pre-sampled into an arc-length lookup table (constant-speed travel without Bezier parameter speed wobble). Local crossing speed ~20–35 km/h (tunable). Each car advances by its own arc-length offset along the curve (cars articulate on curves, not a single rigid straight block), orient via tangent + `Vector3.Up` + verified `LOCAL_FORWARD` calibration, wheels rotate by `ds / wheel_radius`, pantograph/overhead wire alignment checked. Spawn/despawn outside close direct view (far/occluded approach segment) and never exceed 1 active consist.
- Other user controls:
  - `P` freezes world simulation (`sim_time`, train position, barrier angles) while player can still walk and look around to inspect; `P` again resumes without time jump. (Document this world-freeze behavior in HUD/README.)
  - `R` resets player safely to spawn; `Tab` toggles HUD visibility; `K` saves the real rendered viewport as PNG to an external path (`user://photos/` globalized or `<WORKSPACE>/renders/user_photos/`) and briefly shows the path on HUD; `M` toggles audio mute; `Esc` opens/closes settings overlay (works while mouse released; resume, mouse sensitivity slider, Low/Medium/High quality buttons, reset position, quit).
- Procedural original audio (no external recordings):
  - Synthesize WAVs in Python/NumPy: two-tone metallic crossing bell with strike/decay envelope, filtered train rumble/clatter whose gain scales with proximity/speed, gentle sea surf/wind loop. Save to `<GODOT_ROOT>/assets/audio/`, peak normalize <= 0.85, verify Godot loads them and relevant `AudioStreamPlayer3D.Playing` flags become true during warning/train states and respect mute. Report headless audio-driver state separately from human listening quality.

4. Godot C# architecture and Godot-MCP usage rules
- Keep gameplay code modular C# `partial` classes under `scripts/` (plus scene composition under `scenes/Main.tscn` configured as project main scene): `Main.cs` / `WorldBuilder.cs` (loads JSON manifest + GLB prefabs, wires named nodes and builds `COL_*` collisions), `PlayerWalker.cs`, `CrossingDirector.cs`, `TrainController.cs`, `EnvironmentController.cs` (sun/sky/GI/fog/exposure/quality and shader `sim_time`), `InteractionController.cs`, `GameHud.cs`, `QaPlaytestRunner.cs`. Runtime game C# must not reference editor-only Godot-MCP APIs or `#if TOOLS` plugin classes.
- Use Godot-MCP tools according to their real semantics:
  - `rql-schema` for exact 4.8 property/method/enum names; compact `rql-query` (`select` needed fields) instead of dumping scene trees; `rql-mutate` for atomic undoable scene/resource/input/project edits. Scene edits remain unsaved until saved — save before `game-run` or external runs.
  - Create/update `.cs` files via `script-create`/`script-update` (or local write + Godot-MCP read verification), then run `script-build`. `script-build` runs `dotnet build` in background and reloads C# assembly, which can drop/reconnect the plugin: never run concurrent builds; poll with bounded retries and a read-only `rql-query` probe after reload. If reload drops the tool response, corroborate with `dotnet build` via shell runner and record both MCP attempt and shell result. Zero C# compile errors required before playtests.
  - `screenshot-viewport` / `screenshot-camera` / `screenshot-isolated` are EDITOR views that return PNG images into context. If passing `savePath`, it must be a NEW `.png` path inside `<GODOT_ROOT>` (no `..`, `user://`, `.godot/`, symlinks, NEVER overwrites an existing file): e.g. `qa_screenshots/r02_camHero_f01.png` (folder has `.gdignore`). Exclude `qa_screenshots/` from export if exporting.
  - `game-run` runs saved files WINDOWLESS/HEADLESS (fixed 60 FPS, `seconds` <= 60) and returns logs/errors — use only as smoke check AFTER saving and C# build. It proves neither visuals nor interactive input.
  - `console-*`, `reflection-*`, `runtime-errors-*` serve an opt-in running-game runtime connection, not automatically an arbitrary game window. `runtime-errors-get` returning `available:false` means capture was not enabled — NEVER count that as "0 errors". By default do NOT enable `GodotMcpRuntime` or `WithCsharpExec` inside the game (avoids remote code execution surface/ports/tokens); use `QaPlaytestRunner` below.

5. Mandatory interactive verification (non-headless real engine, real input events, real physics and frames)
- Launch real game child processes from local shell via `runner.py` (or equivalent timeout/log/exit-code harness). Get exact Godot executable path from the verified editor's `OS.GetExecutablePath()` so you never accidentally run non-.NET or wrong-version `godot` on PATH. Check `<godot_binary> --help` before using flags (`--path`, `--rendering-method forward_plus`, `--resolution 1920x1080`, `--fixed-fps 60`, `--` user-arg separator expected). Kill ONLY your spawned child process/group on timeout, never the user's editor.
- Visual tests MUST run NON-HEADLESS (`--headless` only for pure logic checks, labeled logic-only; headless rendering server cannot produce valid visual screenshots). Confirm runtime `RenderingServer.GetCurrentRenderingMethod() == "forward_plus"`.
- `QaPlaytestRunner.cs` activates ONLY when user args after `--` contain `--playtest=<scenario>` and `--qa-out=<absolute external directory>` (normal players never trigger it; inert in release builds). Inside the real SceneTree it:
  - Drives real input via `Input.ParseInputEvent` using `InputEventKey` (`PhysicalKeycode`, `Pressed` true/false) and `InputEventMouseMotion` (`Relative`) — label evidence `engine_input_event_injection` (not physical keyboard HID).
  - Advances by real `_PhysicsProcess` tick counts and uses the SAME `PlayerWalker`/physics/collision/gameplay code paths a human uses. NEVER set `GlobalPosition` to fake traversal progress (sole exception: explicitly testing the user's `R` reset action).
  - Captures PNGs via `GetViewport().GetTexture().GetImage()` only AFTER Godot's `RenderingServer` `FramePostDraw` signal for the rendered frame (first verify the exact C# signal-connect/await syntax for this Godot 4.8 SDK with a tiny compile probe), saving to external `<qa-out>` paths outside `res://`.
  - Collects errors via probed Godot `Logger`/`OS.AddLogger` API (verify exact 4.8 virtual method signatures by compile probe before overriding) if supported + `AppDomain.CurrentDomain.UnhandledException` + child stderr/stdout scan for `SCRIPT ERROR`, `Unhandled exception`, shader compile errors and `ERROR:`. Whitelist only exact proven-benign messages recorded in the report. Requires zero unwhitelisted errors.
  - Releases all injected inputs on teardown, writes timeline/result JSON, and exits `GetTree().Quit(0)` ONLY if all assertions pass (`Quit(1)` on failure). Also record OS window focus/mouse mode where observable.

Required scenarios (each saved with JSON result, full stdout/stderr log, exit code, elapsed time):
1. `inputmap_audit`: every required action has expected physical key binding from `InputMap.ActionGetEvents`.
2. `basic_move_and_look`: from spawn hold `W` 120 physics ticks on clear path -> horizontal displacement >=1.0 m along initial facing, finite velocity, grounded, eye height ~1.55–1.70 m above ground surface. Inject mouse X motion -> yaw changes in expected direction; extreme pitch stays clamped within ±80°. Release keys -> player decelerates to near stop without endless drift.
3. `walkable_loop_traversal`: waypoint-following bot using ONLY player movement/steering inputs (no position writes) walks slope spawn -> crossing waiting area -> (during `OpenIdle`) across crosswalk -> sea-side/Route 134 viewing point -> back to safe waiting zone within 120 s simulated time; reaches each waypoint within 2.0 m, never drops below terrain, no >5 s stall except intentional closed-gate wait.
4. `collision_and_closed_barrier`: push into fixed wall/railing 120 ticks -> no penetration (verified by collider/ray/box side check). During `ClosedForTrain`, push into lowered barrier arm -> physically blocked outside train swept envelope.
5. `proximity_interaction_and_debounce`:
   - `E` far outside radius -> rejected, no cycle starts.
   - Walk into radius -> HUD interaction prompt visible (capture runtime screenshot with HUD).
   - Stand inside track-obstruction zone during `OpenIdle`, press `E` -> rejected with `start_rejected_occupied_track` and zero trains spawned.
   - Return to safe waiting zone, press `E` -> cycle starts; spam `E` 10 times immediately -> one consist only, monotonic FSM states, no overlapping runs.
6. `crossing_train_kinematics`:
   - Assert tick order `warning_started < barriers_closed < train_entered_zone < train_cleared_zone < barriers_fully_opened`.
   - Hinge world position drift <0.001 m during arm swing while `ARM_TIP` moves along expected arc; arm collision verified in scenario 4. Left/right lamp emission/light samples show out-of-phase alternation. Zero arm/train collision overlap.
   - Per-car reference lateral offset from track centerline <0.15 m, car forward dot velocity >0.95 on curves, speed within configured envelope, wheel angle change matches `distance / radius` within tolerance, car spacing never causes overlap.
7. `controls_pause_photo_quality`: keys `1`–`4` switch presets and approach target anchors; `0` returns to free walk and WASD moves player. `P` freezes `sim_time`, train position and arm angles for 60 ticks while mouse-look still changes yaw; `P` resumes. `Tab` toggles HUD `Visible`, `M` toggles mute, `R` puts player within 0.5 m of spawn. `K` writes a real decodable non-black PNG to external path (verify file bytes/dimensions and log path).
8. `non_headless_visual_captures` (from RUNNING Forward+ game at 1920x1080):
   - Required PNGs in `<WORKSPACE>/renders/runtime/`:
     - `rt_01_slope_classic_clean.png` (HUD off): sloped view down to crossing, sun and sea;
     - `rt_02_crossing_close_hud.png` (HUD on): Japanese signs, `止まれ`/crosswalk, hardware;
     - `rt_03_train_golden_sea_clean.png` (HUD off): green-cream train passing with golden sea glints and red warning lamps active;
     - `rt_04_sea_reverse_clean.png` (HUD off): reverse view showing crossing, slope and Route 134 spatial continuity;
     - `rt_05_ref_matched_clean.png` (HUD off): framing matched to supplied reference photo with train present;
     - `rt_06_closed_barrier_player_view.png` (HUD on): player stopped at closed arm with flashing warnings;
     - `rt_07_interact_prompt_hud.png` (HUD on): Japanese interaction prompt legible.
   - Compute luminance mean/stddev and clipped-black/clipped-white pixel fractions for every PNG. Visually inspect actual images through a REAL vision channel and record that channel. If local files cannot enter your visual context, create a contact sheet and ask the user to attach it before final visual sign-off — never claim unviewed images look good.
   - Produce labeled contact sheets and >=2 before/after lookdev rounds under `<WORKSPACE>/renders/lookdev/`, including `compare_reference_r<NN>.png` (external reference JPG beside `rt_05_ref_matched_clean.png`, kept OUTSIDE Godot). Each round names specific visual defects (scale/floating/intersection/shadow direction/water roughness/blown highlights/tofu/Japanese mirror/framing), exact code or parameter changes, and re-rendered proof. Also inspect non-hero angles so scene is not fake perspective.
9. `performance_benchmark` (real non-headless Forward+ measurements):
   - Windowed 1920x1080 with VSync explicitly disabled for measurement (record actual VSync setting and window focus state; note throttling if unfocused). Warm up 120 rendered frames then measure 300 frames per quality preset (Low, Medium, High) from real frame timestamps: median and p95 frame time (ms), equivalent FPS, adapter, rendering method, and draw-call/primitive `Performance` monitors using verified enum names (not guessed integer IDs).
   - Target default gameplay preset median >=30 FPS on host at 1080p. If below, adjust instances/LOD/visibility ranges/shadow distance/SDFGI range/SSR/volumetric fog per quality preset and re-measure. Report actual measured numbers — never invent 60 FPS or benchmark at hidden lower resolution.

6. Deliverables and completion honesty
A. Blender deliverables
- `<WORKSPACE>/blender/kamakura_master.blend` (packed generated textures, organized collections, named anchors/pivots, Cycles setup) + modular Python `src/`.
- `.glb` prefabs/kits and procedural textures in `<GODOT_ROOT>/assets/`, plus `asset_manifest.json` (bytes, SHA-256, triangle/vertex counts, materials, pivot conventions, generator script).
- Saved official Blender Lab MCP verification outputs: datablock summary, `get_blendfile_summary_missing_files` showing zero missing external dependencies (or explicitly listed justified ones), path info, and >=2 Cycles lookdev renders labeled `blender_cycles`.

B. Playable Godot Mono 4.8 project
- Complete runnable project at `<GODOT_ROOT>`: `project.godot` with main scene `res://scenes/Main.tscn`, compatible `.csproj`/`.sln`, Godot-MCP addon and pinned package refs preserved, all `scripts/`, `scenes/`, `assets/`, `data/` and QA source.
- One-click launch scripts (`run_game.sh` and executable `run_game.command` for macOS/Linux, `run_game.ps1` for Windows) using `GODOT_BIN` env override first then local Godot .NET 4.8 binary discovery (never only a hardcoded user path): verify 4.8 version, build C# if needed and launch NON-HEADLESS Forward+ normal game (no QA autopilot).
- `README_zh.md` (Chinese): tested Godot/Blender/.NET versions, 30-second quick start, full controls table, interaction radius & track-obstruction rule, world-pause behavior, quality presets, Blender re-export + Godot reimport steps, exact QA reproduction commands, known limitations, external reference photo credit/terms and why the photo is intentionally excluded from `res://`.

C. Evidence and reports (`<WORKSPACE>/reports/`, `logs/`, `manifests/`)
- `paths.json`, `env_probe.json` (versions, executable paths, verified `res://` root, renderer/adapter, .NET SDK, OS/hardware — NO secrets), `reference_check.json` (real vision channel), `world_contract.json`, `node_contract.json`, `world_layout.json`, `solar_lighting.json`, `quality_presets.json`, `crossing_timeline.json`, `sources.md` / layout source provenance.
- `mcp_usage_audit.jsonl`: truthful compact records of real MCP calls made (actual tool ID, server, purpose, compact result summary, status/error/reconnect, phase/step ID), appended in batches via a local script — NEVER backfill calls you did not make. Evidence must show both official Blender Lab tools and IvanMurzak Godot-MCP tools were really used (not community substitutes).
- Build logs (`script-build`/`dotnet build`), `game-run` smoke logs, all non-headless QA scenario logs + exit codes + result JSONs + PNGs, `performance.json`, and `acceptance_report.json` mapping each requirement to `met` / `partial` / `deferred` / `blocked` with real file paths and measured evidence. Only mark `met` with direct proof.
- Optional desktop export: ONLY if matching Godot 4.8 .NET export templates are already installed (probe first; do not download multi-GB templates unprompted). Otherwise mark `deferred_no_export_templates` — runnable Godot project + one-click runner is the main deliverable. Ensure release export cannot start any MCP/debug server.
- Optional `showcase_input_replay.mp4`: only AFTER playability tests pass and budget allows, record a scripted input replay via documented Godot movie-writer or frame sequence + FFmpeg and label it `scripted_input_replay`. Never use a video to substitute for a playable project.

7. Outer budget and final report
- If an outer `RUN_BUDGET` pauses early, finish the current atomic step, flush logs/manifests/state and report honestly. Under `quick`, at minimum aim for a playable MVP (walkable slope-to-crossing core, user WASD/mouse input & physics, working crossing/barrier/2-car train cycle, proximity E trigger, non-headless playtest JSON and real runtime screenshots) and mark expanded surroundings / extra lookdev rounds `partial`/`deferred`. Under `standard`/`full_goal`, continue through the full required scenarios and >=2 Godot lookdev rounds.
- Final answer to user (Chinese, concise, evidence-linked): how to launch and walk in <=30 seconds, controls table, which MCP servers/tool IDs were verified live and bound to which Blender binary and Godot `res://` path, automated playtest pass/fail summary with real JSON/PNG paths, measured FPS table, lookdev before/after evidence, and explicitly unverified items (physical keyboard HID vs engine input injection, human listening feel, absent export templates if any). Never present a written-but-unrun script or test as passed.
```

---

## 2. 完整实跑追踪版（同一 CASE_PROMPT + MCP 优先参数 + 本地 MCP 适配）

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  Build a genuinely playable, interactive first-person 3D recreation of the Kamakura-Koko-Mae No. 1 railway crossing area (鎌倉高校前1号踏切) at golden hour, using Blender 5.2 LTS for asset/environment creation and Godot Mono 4.8 (.NET / C#) for the real-time interactive runtime. Drive Blender through the official Blender Lab MCP and the Godot editor through IvanMurzak's Godot-MCP, using real MCP tools exposed in this session.

  The original Three.js prompt explicitly asked for a playable first-person walking experience (`プレイできるようにしてください`). Deliver a runnable, user-controlled Godot game project — NOT a camera walkthrough video, NOT a Blender-only scene, and NOT a Three.js/HTML app.

  0. P0: Real MCP binding, version, project identity and safety gates (before any heavy work)

  A. Verify tools actually exposed to this session (never invent names)
  - Inspect this session's callable tools and their input schemas. MCP clients often add server prefixes (e.g. `mcp__<server>__<tool>`) or normalize hyphens to underscores. Map logical names below to the exact exposed tool identifiers by matching name pattern, description and input schema. Never call a guessed tool name or log an MCP call you did not issue.
  - Identify OFFICIAL Blender Lab MCP by its signature tools: `execute_blender_code`, `execute_blender_code_for_cli`, `get_objects_summary`, `get_object_detail_summary`, `get_blendfile_summary_datablocks`, `get_blendfile_summary_missing_files`, `get_blendfile_summary_path_info`, `get_python_api_docs`, `render_thumbnail_to_path`, `render_viewport_to_path`, `get_screenshot_of_area_as_image` / `get_screenshot_of_window_as_image` (plus `search_api_docs` / `search_manual_docs` where exposed). Do NOT confuse it with community Blender MCP servers (`get_scene_info`, `execute_code`, asset-library downloads). Official Blender Lab has no asset-library download tools — build in code.
  - Identify IvanMurzak Godot-MCP by its signature tools: `rql-query`, `rql-mutate`, `rql-schema`, `script-create`, `script-update`, `script-read`, `script-attach-to-node`, `script-build`, `csharp-exec`, `screenshot-viewport`, `screenshot-camera`, `screenshot-isolated`, `game-run` (logical names are hyphenated; its MCP server entry is often named `ai-game-developer`, but use the prefix actually in your session).
  - CRITICAL: "installed on the computer/editor" != "mounted in this AI session". If either server's tools are absent from this session's tool list, STOP before modifying project files, tell the user which server is not connected to the agent, and give connection steps. Never simulate MCP calls or silently write files directly while claiming MCP did it.

  B. Blender 5.2 LTS and scene-safety gate
  - Call the real Blender MCP `execute_blender_code` with a READ-ONLY snippet returning compact JSON: `bpy.app.version`, `bpy.app.version_string`, `bpy.app.binary_path`, `bpy.data.filepath`, `bpy.data.is_dirty`. Require official Blender 5.2.x LTS (`tuple(bpy.app.version[:2]) == (5, 2)`).
  - If you also use `execute_blender_code_for_cli` (or shell `blender -b`), run the same version probe there too — CLI may spawn a different binary. Record all executable paths. Version mismatch -> stop and report, never silently substitute another version.
  - The official Blender Lab server executes Python without guards. Never run `bpy.ops.wm.read_factory_settings()` on an open file with unsaved user changes (`bpy.data.is_dirty`) and never overwrite an unrelated `.blend`. Generate a new dedicated `<WORKSPACE>/blender/kamakura_master.blend`. Never write the same `.blend` concurrently from GUI MCP and background CLI processes. Work in short atomic script stages that write result JSON files and return <2 KB summaries so one MCP call never times out mid-build.

  C. Godot Mono 4.8 + Godot-MCP project-binding gate
  - Make real read-only Godot-MCP calls (`rql-query` / `rql-schema` and read-only `csharp-exec`). In `csharp-exec` return compact values (with needed `using` directives so code compiles cleanly): `ProjectSettings.GlobalizePath("res://")`, `OS.GetExecutablePath()`, `Engine.GetVersionInfo()`, whether an assembly named `GodotSharp` is loaded (`AppDomain.CurrentDomain.GetAssemblies()`), `OS.HasFeature("C#")` and `OS.HasFeature("dotnet")` (informational), `OS.GetName()`, and `RenderingServer.GetCurrentRenderingMethod()`. Also run `<editor_executable> --version` and `dotnet --info` via shell and save results.
  - Require Godot **4.8.x** in its .NET/Mono edition. Prove .NET/C# operation concretely (`GodotSharp` assembly loaded, `csharp-exec` executes C#, and `script-build` / `dotnet build` compiles C#) rather than trusting only a feature-tag string. Godot-MCP README states CI coverage for Godot 4.3–4.8 and recommends .NET 10 SDK (.NET 8 still supported); keep the `.csproj` `Godot.NET.Sdk` version and target TFM generated for Godot 4.8 and use a compatible installed `dotnet` SDK.
  - Godot-MCP is a C# editor addon: the target project MUST have `.csproj` + `.sln` and Godot-MCP enabled in THAT project. Preserve `addons/` files, Godot-MCP NuGet package versions and plugin settings.
  - PROJECT BINDING RULE: IvanMurzak's Godot-MCP server URL is tied to a specific project path. Therefore `<GODOT_ROOT>` = the exact absolute `ProjectSettings.GlobalizePath("res://")` reported by the connected Godot-MCP editor. Do NOT create a new Godot folder elsewhere and assume Godot-MCP controls it.
    - Before editing `<GODOT_ROOT>`, verify it is a dedicated project for this task (inspect project name, directory and existing files). If it is an unrelated game or unsuitable directory, STOP and ask the user.
    - If a new dedicated project must be prepared by the user, give exact local commands/steps: create Godot 4.8 .NET project + C# solution, run `godot-cli install-plugin <dir>` (or enable matching AssetLib addon + NuGet refs), open editor and Start Server (local loopback/token or their existing mode), run `godot-cli setup-mcp <agent> <dir>` with the matching server URL, and start a NEW agent session/reconnect MCP if the client only loads MCP servers at startup. Never print or ask the user to paste token values into chat.
    - Do NOT edit global MCP configs, kill/restart user editors, or change Godot-MCP's own NuGet versions without explicit user approval.

  D. Paths, backups and secret hygiene
  - Resolve and record `<GODOT_ROOT>` and a separate `<WORKSPACE>` (a new dedicated task workspace directory outside `<GODOT_ROOT>`) into `manifests/paths.json`. Layout:
    - `<WORKSPACE>/blender/` (`src/`, `kamakura_master.blend`, staging exports)
    - `<GODOT_ROOT>/` (`project.godot`, `.csproj`, `.sln`, `scripts/`, `scenes/`, `assets/`, `data/`, plus `qa_screenshots/` containing a `.gdignore` file for editor-only QA images)
    - `<WORKSPACE>/{refs_external,manifests,renders,logs,reports}` (`refs_external/` is OUTSIDE Godot `res://`)
  - Back up or `git` snapshot `<GODOT_ROOT>` before edits (never stage secrets or `.godot/` caches). Never delete or overwrite outside `<GODOT_ROOT>` and `<WORKSPACE>`.
  - NEVER print bearer tokens, `Authorization` headers, `GODOT_MCP_TOKEN`, `.env` secrets or token-bearing MCP config into chat/stdout/logs. Redact them in any logged command/config excerpt. Do not read or commit `user://godot-mcp-config.json` (plaintext token storage per Godot-MCP docs).

  E. Reference photo (external visual reference only)
  - Candidate local file: `meta-prompts/refs/kamakura-koko-mae-crossing-pakutaso-16796-s.jpg` (800x533 S-size image, PAKUTASO ID 16796, Photo by すしぱく, source page https://www.pakutaso.com/20161147335post-9716.html). Use an absolute path supplied in the user message/`EXTRA_ATTACHMENTS` if cwd is not the repo root. Copy it to `<WORKSPACE>/refs_external/` (outside Godot) and record SHA-256. If unavailable, ask the user for the image and pause reference-dependent work.
  - Open it through a REAL vision channel (chat image attachment, local image-viewing tool, etc.) so pixels enter your visual context — printing image dimensions with Python is NOT seeing it. In `manifests/reference_check.json` record the real channel and concrete landmarks you actually see (dark green lower body / cream window band on car 1001, rounded roof & pantograph/roof gear, black-yellow crossbucks and warning lamps, arms, overhead wires, `線路内立入禁止` sign, asphalt cracks/wear, sea horizon). If your vision tool fails, say so and ask the user to attach it — never claim visual review you did not do.
  - Use this photo for: livery/proportion/mechanism/wire/sign/asphalt layout ground truth and matched-angle lookdev comparison. Do NOT copy its diffuse cloudy daytime lighting (final look is golden-hour sunset) or treat its tight crop as the whole world.
  - Keep the JPG OUTSIDE `<GODOT_ROOT>`: NEVER import it as a texture, skybox/backdrop, UI image, or asset in an exported game. Only place it in external side-by-side lookdev sheets under `<WORKSPACE>/renders/lookdev/`. Credit `Photo by すしぱく / PAKUTASO` + source page + `https://www.pakutaso.com/userpolicy.html` in documentation.

  1. Pipeline, coordinate and material contract
  - Role split:
    - Blender 5.2 LTS via official Blender Lab MCP builds master `.blend`, modular Python builders, UVs, procedural textures, static kits, prefabs with clean pivots, collision proxies and Cycles lookdev renders, then exports `.glb` into `<GODOT_ROOT>/assets/models/` and textures into `<GODOT_ROOT>/assets/textures/`.
    - Godot Mono 4.8 (C# runtime) imports those assets, builds the native Forward+ real-time world with native shaders/lights/GI/reflections/fog/exposure, colliders, gameplay, UI and audio.
    - Label every image by source (`blender_cycles`, `godot_editor`, `godot_runtime_nonheadless`). Never present a Blender render or editor screenshot as a running-game capture.
  - Shared manifest: write `world_layout.json` (copied byte-identical to `<GODOT_ROOT>/data/world_layout.json`) containing site anchors, track centerline points, crossing center, road/sidewalk/Route 134 ribbons, sea level/coastline, Enoshima anchor, prop placements, hinge positions, spawn/safe zones, interaction radii, waypoint route, camera presets, solar vector and quality presets. Canonical coordinates in JSON = Blender world meters `(x, y, z)` (Z-up, right-handed). Both Blender and Godot builders read this manifest.
    - Godot position mapping: `(x, z, -y)` from Blender `(x, y, z)`. Rotation mapping: `R_godot = M * R_blender * M^T` with `M = [[1,0,0],[0,0,1],[0,-1,0]]`. NEVER use negative scale (e.g. `scale.z = -1`) to convert axes — it mirrors winding and text. Apply positive scale on exported static meshes.
  - Export clean modular GLBs rather than one tangled world file:
    - Static environment kits + `env_collision_proxies.glb` containing simplified `COL_*` meshes (converted by Godot C# to `StaticBody3D` + `CollisionShape3D` and hidden from rendering).
    - `train_car.glb`: ONE detailed car prefab with origin at track reference level/bogie midpoint, child marker `LOCAL_FORWARD` 1 m toward visual front, named wheels `WHL_*` with pivots on axle centers and pantograph root `PTP_Root`. Godot instances 2 cars and calibrates model-forward from `LOCAL_FORWARD` (never assume Blender forward maps directly).
    - `barrier_arm.glb`: ONE barrier arm with origin on its hinge shaft and child marker `ARM_TIP` at far tip. Godot derives arm direction from hinge->`ARM_TIP` and rotates about the true hinge axis.
  - Node contract and reimport:
    - Write `manifests/node_contract.json` with required node paths/names per prefab. In Godot, instantiate each imported GLB via `ResourceLoader.Load<PackedScene>` and verify every required node exists; log and fail that check on missing nodes (no silent null fallbacks).
    - After Blender writes GLB/PNG files into `<GODOT_ROOT>`, call Godot's `EditorFileSystem` scan/reimport through a verified Godot-MCP editor call (check exact Godot 4.8 C# method names with `rql-schema` first). Verify `ResourceLoader.Load` succeeds before wiring scenes — external files written on disk are not guaranteed imported yet.
  - Round-trip gate: export >=3 non-collinear `ANCH_*` Empty markers placed from manifest coordinates and import into Godot; measured Godot positions must match `(x, z, -y)` within 0.05 m. Measure railhead-to-railhead gauge in Godot = 1.067 m (±0.02 m) and car bounding box dimensions in meters (catch 100x scale errors).
  - Pure-code assets and materials:
    - No downloaded 3D models, prebuilt scenes, stock-photo facade/background textures, reference-photo projection or AI-generated textures/backdrops.
    - Generate procedural PBR maps in Python/NumPy (check available modules in whichever Python runs — Blender Python has NumPy, do not assume PIL there): albedo, roughness, height-derived tangent normal (verify OpenGL +Y convention), and glTF ORM (`R=AO, G=Roughness, B=Metallic`); verify Godot `BaseMaterial3D` ORM/channel property mapping via `rql-schema`. Pack generated maps into `.blend`, export cleanly with GLB, and also load them in native Godot `StandardMaterial3D`/`ShaderMaterial` with triplanar/world-space variation so close views have crisp texel density.
    - Static Japanese signs and road `止まれ` text: build in Blender using a system Japanese TTF/OTF font and convert to mesh/curves before GLB export — zero font dependency or tofu in Godot, no mirrored normals/strings. Dynamic HUD Japanese labels: use Godot `SystemFont` (`font_names` with `"Hiragino Sans"`, `"Noto Sans CJK JP"`, `"Yu Gothic"`, `"Meiryo"`, `allow_system_fallback = true`, verify property names via `rql-schema`) and confirm visually in real screenshots. If host lacks any CJK font, log degraded fallback and use legible English HUD strings rather than tofu boxes.

  2. Spatial layout, scene detail and Golden-Hour Forward+ look
  - Real-place grounding: with web allowed, research OpenStreetMap/public map geometry and public reference photos/Street View for Kamakura-Koko-Mae No. 1 crossing; transform lat/lon to local meter tangent coordinates. Save provenance/license/fact in `<WORKSPACE>/refs_external/sources.md` and `manifests/layout_sources.json`, tagged `confirmed` / `inferred` / `fictional_fill`. Record conflicts and resolutions in `out/sources.md` (or `<WORKSPACE>/reports/sources.md`).
  - Spatial sequence (all real 3D space, continuous from side/reverse views): public sloped street/sidewalk descending seaward -> single-track Enoden and crossing at slope foot -> Route 134 (国道134号線) immediately beyond -> Shichirigahama coast/beach and Sagami Bay -> distant 3D Enoshima island. Verify angles/offsets on maps; if map geometry conflicts with this textual order, record and justify the chosen compromise. Surround with 3D houses/blocks/coastline so outside the hero angle there is no void or photo billboard.
  - Required detail sets:
    - Crossing hardware: yellow-black masts/housings/counterweights, black-yellow X crossbucks, twin red lamps with visors + real emission & red `OmniLight3D` illumination, direction-indicator details where appropriate, pivoted yellow-black barrier arms, bells, trackside plates (`鎌高1` style where verified), cabinets, fences, Japanese `線路内立入禁止` signs. Hinges/pivots must be real and non-intersecting.
    - Track & wires: 1.067 m narrow-gauge rails with polished running surface vs oxidized sides, sleepers, fastenings, gravel ballast, crossing deck panels flush with road, catenary masts/cantilevers/insulators/contact+messenger wires/droppers above track centerline, and separate utility poles with naturally sagging distribution wires and transformers — clean non-crossing electrical clearances.
    - Slope & street: asphalt road and sidewalks with curbs and curb-cut ramps on the walk route, retaining walls, guardrails, curve mirror, Japanese road signs, crosswalk and legible worn `止まれ`, drain grates, manholes, coastal houses with modeled window recesses/balconies and vegetation edges.
    - Enoden 2-car consist: classic dark green lower body and cream window/door band (car 1001 reference style), rounded roof, roof resistor/AC gear and diamond pantograph, doors/windows/wipers/headlights, bogies/wheels/underframe, reflective/transmissive glass and modeled interior depth (seats, grab rails/straps, floor, subtle warm lights). Second car consistent and coupled at realistic spacing.
  - Procedural weathering & roughness contrast:
    - Salt/rust and salt-whitening on metal boxes/fittings/guardrails, rust streaks below bolts/hinges, chipped yellow-black paint; asphalt aggregate, cracks, patches, tire-polished tracks and faded thermoplastic markings; concrete formwork seams, rain streaks, efflorescence and moss at damp bases; aged train paint with lower-body grime and seam dirt.
    - Strong roughness separation: dry matte asphalt/ballast/stone vs wind-rippled sunset-reflecting ocean vs glossy train paint/glass/handrails. Avoid uniform noise or mirror-everything materials.
  - Ocean, sky and solar geometry:
    - 3D ocean mesh with distance-appropriate subdivision/LOD, multi-wave vertex displacement (Gerstner-style) driven by a custom shader uniform `sim_time` set from the C# world clock (so world pause freezes waves), fine ripple normals, Fresnel with water IOR ~1.333, sky reflection, absorption tint and restrained shore foam. Sun glints on water must sparkle without clipping the whole sea white. Enoshima is real 3D landform/island geometry with subtle vegetation/harbor silhouette and aerial haze, not an image card.
    - Compute real solar position for documented site coordinates and chosen golden-hour JST date/time (`manifests/solar_lighting.json`: coordinates, date/time, azimuth, elevation, method). Place sun low from WSW Sagami Bay / Enoshima direction with `DirectionalLight3D` + physical/procedural sky aligned to same vector: warm rim/backlight, sea glitter, silhouettes and long crisp shadows cast up the sloped street. Verify shadow direction matches sun vector.
  - Godot Forward+ rendering (verify in the RUNNING game):
    - Require `RenderingServer.GetCurrentRenderingMethod()` == `"forward_plus"` and log adapter name/vendor/API. Auto-exposure and SDFGI are NOT supported on Compatibility — never claim them if renderer falls back.
    - Real-time GI/lighting appropriate for dynamic golden sun: SDFGI and/or localized VoxelGI plus ReflectionProbe(s) and/or SSR (choose and tune based on `rql-schema` property names and measured FPS). Enable DirectionalLight3D shadows with tuned PSSM splits and local shadow max distance so near crossing barriers/rails/wires cast crisp shadows and distant city stays cheap.
    - Environment tonemapping (`Environment` enum constants verified in 4.8 — ACES or AgX where present), restrained glow on warning lamps/headlights/sea glints, and `CameraAttributesPractical` with `auto_exposure_enabled = true` and sensible `auto_exposure_scale`, `auto_exposure_speed`, `auto_exposure_min_sensitivity`, `auto_exposure_max_sensitivity` (assigned on active gameplay camera or consistently via WorldEnvironment and verified in runtime captures). Subtle sea haze/volumetric fog and mild vignette/grain shader are fine only if they do not hide weak geometry or blur details; keep DOF off or very subtle during free walking.

  3. Interactive gameplay and controls (normal user mode)
  - Starting normal game (`F5` or runner script without QA args) spawns the player in free-walk mode on the sloped sidewalk with a compact Japanese HUD and non-blocking 3-second controls hint. Never hijack user control with an auto-playing camera movie.
  - InputMap (use PHYSICAL keycodes for Japanese JIS keyboard compatibility):
    - Persist bindings in `project.godot` (via verified RQL/C# editor API and save) AND idempotently ensure them at startup so editor and standalone builds both work.
    - Bind: `W/A/S/D` move, mouse look, `Shift` brisk walk, `E` interact, `0` free-walk mode, `1` slope classic preset, `2` crossing close preset, `3` sea-side reverse preset, `4` reference-photo matched preset, `P` world pause/resume, `R` reset player to spawn, `Tab` toggle HUD, `K` save photo PNG, `M` mute toggle, `Esc` release mouse / settings menu.
    - In QA, dump real `InputMap.ActionGetEvents(...)` to prove bindings exist.
  - Player & camera (`PlayerWalker.cs` on `CharacterBody3D`):
    - Capsule (~0.30 m radius, ~1.75 m height), eye height ~1.60 m above ground; gravity, floor snap, slope limit, smooth acceleration/deceleration, curb ramps aligned to route. Normal movement never teleports (only explicit `R` reset does).
    - Use real Godot input (`Input.IsActionPressed` and `_Input`/`_UnhandledInput` events). Click captures mouse (`Input.MouseMode = Input.MouseModeEnum.Captured`), `Esc` releases; pitch clamped ±80°, sensitivity adjustable, camera stays upright.
    - Godot `Camera3D.fov` with `keep_aspect = KEEP_HEIGHT` is VERTICAL FOV in degrees. Use full-frame sensor height 24 mm: `fov = Mathf.RadToDeg(2f * Mathf.Atan(12f / focalLengthMm))` -> for 20–24 mm wide-angle focal length set ~61.9°–53.1° vertical FOV. Never set `fov = 24` (that is telephoto). Head bob only while moving (~1.5–2.5 cm vertical amplitude, tiny sway), zero at standstill.
    - Keys `1`–`4` smoothly transition camera to safe collision-checked preset positions/orientations (manual walk paused in preset mode); `0` (or pressing WASD, documented consistently) exits preset mode back to free walk from current camera without embedding in geometry. Verify via raycasts/sweeps that camera does not sit inside walls/poles.
  - Crossing & train simulation (deterministic world clock advanced in `_PhysicsProcess(delta)`):
    - `CrossingDirector.cs` finite-state machine: `OpenIdle -> WarningActive -> BarriersLowering -> ClosedForTrain -> BarriersRaising -> Cooldown -> OpenIdle`.
      - `WarningActive`: red lamps alternate + bell starts while arms stay open for realistic approach lead time; then arms lower in `BarriersLowering`.
      - `ClosedForTrain`: arms horizontal; train enters and passes protected zone; lamps keep alternating.
      - `BarriersRaising`: begins only after train clears protected zone plus safety delay; lamps continue until arms fully open; then `Cooldown` (lamps off, arms open) debounce interval -> `OpenIdle`.
    - Log integer physics ticks and timestamps for `warning_started`, `barriers_closed`, `train_entered_zone`, `train_cleared_zone`, `barriers_fully_opened`. Enforce and test strict integer-tick ordering with >=1 tick separation between milestones.
    - Lamps: left/right red lens emission and `OmniLight3D` energy alternate out of phase (~0.5–0.6 s toggle, tunable); inactive lamp actually dark (not both glowing constantly). Crossing bell audio plays during warning active states.
    - Auto cycle every 45–60 s when `OpenIdle` (with obstruction check) so idle world feels alive; manual trigger below can also start a cycle.
  - Proximity interaction (`E`), safety and debounce:
    - Marked safe control point / sign near crossing waiting area; when player is inside its configured radius show HUD prompt (`E：踏切・電車デモを開始` plus optional English subline).
    - Pressing `E` outside radius or during active cycle/cooldown is cleanly rejected with reason logged and no state corruption. Spamming `E` 10 times rapidly must never spawn a second train, duplicate coroutine or conflicting tween — assert at most one active consist and monotonic state transitions.
    - Track-obstruction sensor: before starting any new cycle (manual or auto), check whether player is inside protected track/crossing box (`Area3D` or physics shape query). If occupied, refuse start, emit `start_rejected_occupied_track` and show safety HUD notice (do not spawn a train through the player). Only start once clear.
  - Mechanical collision & train kinematics:
    - Each rotating barrier arm carries a moving collision body (`AnimatableBody3D` with box shape rotated in `_PhysicsProcess` in sync with visual arm, or an empirically verified equivalent). Empirically verify a player pushing into the lowered arm is physically stopped outside the train's swept envelope. Static side fences guide players into the crosswalk gap. With arms raised in `OpenIdle`, the marked crosswalk gap must be physically passable; elsewhere static barriers prevent walking onto tracks.
    - `TrainController.cs`: track centerline pre-sampled into an arc-length lookup table (constant-speed travel without Bezier parameter speed wobble). Local crossing speed ~20–35 km/h (tunable). Each car advances by its own arc-length offset along the curve (cars articulate on curves, not a single rigid straight block), orient via tangent + `Vector3.Up` + verified `LOCAL_FORWARD` calibration, wheels rotate by `ds / wheel_radius`, pantograph/overhead wire alignment checked. Spawn/despawn outside close direct view (far/occluded approach segment) and never exceed 1 active consist.
  - Other user controls:
    - `P` freezes world simulation (`sim_time`, train position, barrier angles) while player can still walk and look around to inspect; `P` again resumes without time jump. (Document this world-freeze behavior in HUD/README.)
    - `R` resets player safely to spawn; `Tab` toggles HUD visibility; `K` saves the real rendered viewport as PNG to an external path (`user://photos/` globalized or `<WORKSPACE>/renders/user_photos/`) and briefly shows the path on HUD; `M` toggles audio mute; `Esc` opens/closes settings overlay (works while mouse released; resume, mouse sensitivity slider, Low/Medium/High quality buttons, reset position, quit).
  - Procedural original audio (no external recordings):
    - Synthesize WAVs in Python/NumPy: two-tone metallic crossing bell with strike/decay envelope, filtered train rumble/clatter whose gain scales with proximity/speed, gentle sea surf/wind loop. Save to `<GODOT_ROOT>/assets/audio/`, peak normalize <= 0.85, verify Godot loads them and relevant `AudioStreamPlayer3D.Playing` flags become true during warning/train states and respect mute. Report headless audio-driver state separately from human listening quality.

  4. Godot C# architecture and Godot-MCP usage rules
  - Keep gameplay code modular C# `partial` classes under `scripts/` (plus scene composition under `scenes/Main.tscn` configured as project main scene): `Main.cs` / `WorldBuilder.cs` (loads JSON manifest + GLB prefabs, wires named nodes and builds `COL_*` collisions), `PlayerWalker.cs`, `CrossingDirector.cs`, `TrainController.cs`, `EnvironmentController.cs` (sun/sky/GI/fog/exposure/quality and shader `sim_time`), `InteractionController.cs`, `GameHud.cs`, `QaPlaytestRunner.cs`. Runtime game C# must not reference editor-only Godot-MCP APIs or `#if TOOLS` plugin classes.
  - Use Godot-MCP tools according to their real semantics:
    - `rql-schema` for exact 4.8 property/method/enum names; compact `rql-query` (`select` needed fields) instead of dumping scene trees; `rql-mutate` for atomic undoable scene/resource/input/project edits. Scene edits remain unsaved until saved — save before `game-run` or external runs.
    - Create/update `.cs` files via `script-create`/`script-update` (or local write + Godot-MCP read verification), then run `script-build`. `script-build` runs `dotnet build` in background and reloads C# assembly, which can drop/reconnect the plugin: never run concurrent builds; poll with bounded retries and a read-only `rql-query` probe after reload. If reload drops the tool response, corroborate with `dotnet build` via shell runner and record both MCP attempt and shell result. Zero C# compile errors required before playtests.
    - `screenshot-viewport` / `screenshot-camera` / `screenshot-isolated` are EDITOR views that return PNG images into context. If passing `savePath`, it must be a NEW `.png` path inside `<GODOT_ROOT>` (no `..`, `user://`, `.godot/`, symlinks, NEVER overwrites an existing file): e.g. `qa_screenshots/r02_camHero_f01.png` (folder has `.gdignore`). Exclude `qa_screenshots/` from export if exporting.
    - `game-run` runs saved files WINDOWLESS/HEADLESS (fixed 60 FPS, `seconds` <= 60) and returns logs/errors — use only as smoke check AFTER saving and C# build. It proves neither visuals nor interactive input.
    - `console-*`, `reflection-*`, `runtime-errors-*` serve an opt-in running-game runtime connection, not automatically an arbitrary game window. `runtime-errors-get` returning `available:false` means capture was not enabled — NEVER count that as "0 errors". By default do NOT enable `GodotMcpRuntime` or `WithCsharpExec` inside the game (avoids remote code execution surface/ports/tokens); use `QaPlaytestRunner` below.

  5. Mandatory interactive verification (non-headless real engine, real input events, real physics and frames)
  - Launch real game child processes from local shell via `runner.py` (or equivalent timeout/log/exit-code harness). Get exact Godot executable path from the verified editor's `OS.GetExecutablePath()` so you never accidentally run non-.NET or wrong-version `godot` on PATH. Check `<godot_binary> --help` before using flags (`--path`, `--rendering-method forward_plus`, `--resolution 1920x1080`, `--fixed-fps 60`, `--` user-arg separator expected). Kill ONLY your spawned child process/group on timeout, never the user's editor.
  - Visual tests MUST run NON-HEADLESS (`--headless` only for pure logic checks, labeled logic-only; headless rendering server cannot produce valid visual screenshots). Confirm runtime `RenderingServer.GetCurrentRenderingMethod() == "forward_plus"`.
  - `QaPlaytestRunner.cs` activates ONLY when user args after `--` contain `--playtest=<scenario>` and `--qa-out=<absolute external directory>` (normal players never trigger it; inert in release builds). Inside the real SceneTree it:
    - Drives real input via `Input.ParseInputEvent` using `InputEventKey` (`PhysicalKeycode`, `Pressed` true/false) and `InputEventMouseMotion` (`Relative`) — label evidence `engine_input_event_injection` (not physical keyboard HID).
    - Advances by real `_PhysicsProcess` tick counts and uses the SAME `PlayerWalker`/physics/collision/gameplay code paths a human uses. NEVER set `GlobalPosition` to fake traversal progress (sole exception: explicitly testing the user's `R` reset action).
    - Captures PNGs via `GetViewport().GetTexture().GetImage()` only AFTER Godot's `RenderingServer` `FramePostDraw` signal for the rendered frame (first verify the exact C# signal-connect/await syntax for this Godot 4.8 SDK with a tiny compile probe), saving to external `<qa-out>` paths outside `res://`.
    - Collects errors via probed Godot `Logger`/`OS.AddLogger` API (verify exact 4.8 virtual method signatures by compile probe before overriding) if supported + `AppDomain.CurrentDomain.UnhandledException` + child stderr/stdout scan for `SCRIPT ERROR`, `Unhandled exception`, shader compile errors and `ERROR:`. Whitelist only exact proven-benign messages recorded in the report. Requires zero unwhitelisted errors.
    - Releases all injected inputs on teardown, writes timeline/result JSON, and exits `GetTree().Quit(0)` ONLY if all assertions pass (`Quit(1)` on failure). Also record OS window focus/mouse mode where observable.

  Required scenarios (each saved with JSON result, full stdout/stderr log, exit code, elapsed time):
  1. `inputmap_audit`: every required action has expected physical key binding from `InputMap.ActionGetEvents`.
  2. `basic_move_and_look`: from spawn hold `W` 120 physics ticks on clear path -> horizontal displacement >=1.0 m along initial facing, finite velocity, grounded, eye height ~1.55–1.70 m above ground surface. Inject mouse X motion -> yaw changes in expected direction; extreme pitch stays clamped within ±80°. Release keys -> player decelerates to near stop without endless drift.
  3. `walkable_loop_traversal`: waypoint-following bot using ONLY player movement/steering inputs (no position writes) walks slope spawn -> crossing waiting area -> (during `OpenIdle`) across crosswalk -> sea-side/Route 134 viewing point -> back to safe waiting zone within 120 s simulated time; reaches each waypoint within 2.0 m, never drops below terrain, no >5 s stall except intentional closed-gate wait.
  4. `collision_and_closed_barrier`: push into fixed wall/railing 120 ticks -> no penetration (verified by collider/ray/box side check). During `ClosedForTrain`, push into lowered barrier arm -> physically blocked outside train swept envelope.
  5. `proximity_interaction_and_debounce`:
     - `E` far outside radius -> rejected, no cycle starts.
     - Walk into radius -> HUD interaction prompt visible (capture runtime screenshot with HUD).
     - Stand inside track-obstruction zone during `OpenIdle`, press `E` -> rejected with `start_rejected_occupied_track` and zero trains spawned.
     - Return to safe waiting zone, press `E` -> cycle starts; spam `E` 10 times immediately -> one consist only, monotonic FSM states, no overlapping runs.
  6. `crossing_train_kinematics`:
     - Assert tick order `warning_started < barriers_closed < train_entered_zone < train_cleared_zone < barriers_fully_opened`.
     - Hinge world position drift <0.001 m during arm swing while `ARM_TIP` moves along expected arc; arm collision verified in scenario 4. Left/right lamp emission/light samples show out-of-phase alternation. Zero arm/train collision overlap.
     - Per-car reference lateral offset from track centerline <0.15 m, car forward dot velocity >0.95 on curves, speed within configured envelope, wheel angle change matches `distance / radius` within tolerance, car spacing never causes overlap.
  7. `controls_pause_photo_quality`: keys `1`–`4` switch presets and approach target anchors; `0` returns to free walk and WASD moves player. `P` freezes `sim_time`, train position and arm angles for 60 ticks while mouse-look still changes yaw; `P` resumes. `Tab` toggles HUD `Visible`, `M` toggles mute, `R` puts player within 0.5 m of spawn. `K` writes a real decodable non-black PNG to external path (verify file bytes/dimensions and log path).
  8. `non_headless_visual_captures` (from RUNNING Forward+ game at 1920x1080):
     - Required PNGs in `<WORKSPACE>/renders/runtime/`:
       - `rt_01_slope_classic_clean.png` (HUD off): sloped view down to crossing, sun and sea;
       - `rt_02_crossing_close_hud.png` (HUD on): Japanese signs, `止まれ`/crosswalk, hardware;
       - `rt_03_train_golden_sea_clean.png` (HUD off): green-cream train passing with golden sea glints and red warning lamps active;
       - `rt_04_sea_reverse_clean.png` (HUD off): reverse view showing crossing, slope and Route 134 spatial continuity;
       - `rt_05_ref_matched_clean.png` (HUD off): framing matched to supplied reference photo with train present;
       - `rt_06_closed_barrier_player_view.png` (HUD on): player stopped at closed arm with flashing warnings;
       - `rt_07_interact_prompt_hud.png` (HUD on): Japanese interaction prompt legible.
     - Compute luminance mean/stddev and clipped-black/clipped-white pixel fractions for every PNG. Visually inspect actual images through a REAL vision channel and record that channel. If local files cannot enter your visual context, create a contact sheet and ask the user to attach it before final visual sign-off — never claim unviewed images look good.
     - Produce labeled contact sheets and >=2 before/after lookdev rounds under `<WORKSPACE>/renders/lookdev/`, including `compare_reference_r<NN>.png` (external reference JPG beside `rt_05_ref_matched_clean.png`, kept OUTSIDE Godot). Each round names specific visual defects (scale/floating/intersection/shadow direction/water roughness/blown highlights/tofu/Japanese mirror/framing), exact code or parameter changes, and re-rendered proof. Also inspect non-hero angles so scene is not fake perspective.
  9. `performance_benchmark` (real non-headless Forward+ measurements):
     - Windowed 1920x1080 with VSync explicitly disabled for measurement (record actual VSync setting and window focus state; note throttling if unfocused). Warm up 120 rendered frames then measure 300 frames per quality preset (Low, Medium, High) from real frame timestamps: median and p95 frame time (ms), equivalent FPS, adapter, rendering method, and draw-call/primitive `Performance` monitors using verified enum names (not guessed integer IDs).
     - Target default gameplay preset median >=30 FPS on host at 1080p. If below, adjust instances/LOD/visibility ranges/shadow distance/SDFGI range/SSR/volumetric fog per quality preset and re-measure. Report actual measured numbers — never invent 60 FPS or benchmark at hidden lower resolution.

  6. Deliverables and completion honesty
  A. Blender deliverables
  - `<WORKSPACE>/blender/kamakura_master.blend` (packed generated textures, organized collections, named anchors/pivots, Cycles setup) + modular Python `src/`.
  - `.glb` prefabs/kits and procedural textures in `<GODOT_ROOT>/assets/`, plus `asset_manifest.json` (bytes, SHA-256, triangle/vertex counts, materials, pivot conventions, generator script).
  - Saved official Blender Lab MCP verification outputs: datablock summary, `get_blendfile_summary_missing_files` showing zero missing external dependencies (or explicitly listed justified ones), path info, and >=2 Cycles lookdev renders labeled `blender_cycles`.

  B. Playable Godot Mono 4.8 project
  - Complete runnable project at `<GODOT_ROOT>`: `project.godot` with main scene `res://scenes/Main.tscn`, compatible `.csproj`/`.sln`, Godot-MCP addon and pinned package refs preserved, all `scripts/`, `scenes/`, `assets/`, `data/` and QA source.
  - One-click launch scripts (`run_game.sh` and executable `run_game.command` for macOS/Linux, `run_game.ps1` for Windows) using `GODOT_BIN` env override first then local Godot .NET 4.8 binary discovery (never only a hardcoded user path): verify 4.8 version, build C# if needed and launch NON-HEADLESS Forward+ normal game (no QA autopilot).
  - `README_zh.md` (Chinese): tested Godot/Blender/.NET versions, 30-second quick start, full controls table, interaction radius & track-obstruction rule, world-pause behavior, quality presets, Blender re-export + Godot reimport steps, exact QA reproduction commands, known limitations, external reference photo credit/terms and why the photo is intentionally excluded from `res://`.

  C. Evidence and reports (`<WORKSPACE>/reports/`, `logs/`, `manifests/`)
  - `paths.json`, `env_probe.json` (versions, executable paths, verified `res://` root, renderer/adapter, .NET SDK, OS/hardware — NO secrets), `reference_check.json` (real vision channel), `world_contract.json`, `node_contract.json`, `world_layout.json`, `solar_lighting.json`, `quality_presets.json`, `crossing_timeline.json`, `sources.md` / layout source provenance.
  - `mcp_usage_audit.jsonl`: truthful compact records of real MCP calls made (actual tool ID, server, purpose, compact result summary, status/error/reconnect, phase/step ID), appended in batches via a local script — NEVER backfill calls you did not make. Evidence must show both official Blender Lab tools and IvanMurzak Godot-MCP tools were really used (not community substitutes).
  - Build logs (`script-build`/`dotnet build`), `game-run` smoke logs, all non-headless QA scenario logs + exit codes + result JSONs + PNGs, `performance.json`, and `acceptance_report.json` mapping each requirement to `met` / `partial` / `deferred` / `blocked` with real file paths and measured evidence. Only mark `met` with direct proof.
  - Optional desktop export: ONLY if matching Godot 4.8 .NET export templates are already installed (probe first; do not download multi-GB templates unprompted). Otherwise mark `deferred_no_export_templates` — runnable Godot project + one-click runner is the main deliverable. Ensure release export cannot start any MCP/debug server.
  - Optional `showcase_input_replay.mp4`: only AFTER playability tests pass and budget allows, record a scripted input replay via documented Godot movie-writer or frame sequence + FFmpeg and label it `scripted_input_replay`. Never use a video to substitute for a playable project.

  7. Outer budget and final report
  - If an outer `RUN_BUDGET` pauses early, finish the current atomic step, flush logs/manifests/state and report honestly. Under `quick`, at minimum aim for a playable MVP (walkable slope-to-crossing core, user WASD/mouse input & physics, working crossing/barrier/2-car train cycle, proximity E trigger, non-headless playtest JSON and real runtime screenshots) and mark expanded surroundings / extra lookdev rounds `partial`/`deferred`. Under `standard`/`full_goal`, continue through the full required scenarios and >=2 Godot lookdev rounds.
  - Final answer to user (Chinese, concise, evidence-linked): how to launch and walk in <=30 seconds, controls table, which MCP servers/tool IDs were verified live and bound to which Blender binary and Godot `res://` path, automated playtest pass/fail summary with real JSON/PNG paths, measured FPS table, lookdev before/after evidence, and explicitly unverified items (physical keyboard HID vs engine input injection, human listening feel, absent export templates if any). Never present a written-but-unrun script or test as passed.
EXTRA_ATTACHMENTS: "参考照片位于仓库相对路径 meta-prompts/refs/kamakura-koko-mae-crossing-pakutaso-16796-s.jpg（若当前工作目录不是仓库根目录，请在发送前把本字段改为该文件的绝对路径）；另也可直接将图片作为聊天附件上传"
EXEC_MODE: "mcp_preferred"     # auto | client_only | mcp_preferred | human_bridge
MISSING_TOOL_POLICY: "ask_user" # bridge_pause | auto_downgrade | ask_user（已安装但未接入会话时先问用户，不假装 MCP 或静默降级）
RUN_BUDGET: "standard"         # quick | standard | full_goal
WEB_POLICY: "allowed"          # allowed | offline
IMAGE_GEN_POLICY: "forbidden"  # respect_case | forbidden | allowed
JUDGE_MODE: "auto"             # auto | fresh_chat_bridge | self_critique | user_judge
TURN_MODE: "auto"              # auto | all_at_once | replay_turns
CONTEXT_POLICY: "blind"        # blind | informed
EXTRA_CONTEXT_METADATA: ""     # 仅 informed 时填；blind 时必须留空
LANGUAGE: "zh-CN"
```

# 1. 实跑红线（最高优先级，违反任何一条都会污染实验数据）

1. **禁止编造工具返回、禁止模拟外部执行**：你只能把真实工具返回给你的内容当作观察（observation）。沙箱里没跑的代码不许写"运行后得到了……"；本地执行包发给用户后，没收到用户回传的真实日志/图像前，不许写"用户已运行并返回……"。
2. **禁止模拟或抢答用户输入**：当你向用户提问、索要参考图/链接、请求本地执行回传、或请求新窗口盲评结果时，输出请求后**立刻结束本轮回复**，等用户下一条真实消息。绝不允许自己扮演用户贴一段假反馈或假 JSON。如果用户发来的消息里没有你要求的实测数据，明确指出缺什么，不要假装看到了。
3. **"写了代码" ≠ "执行成功" ≠ "画面达标"**：三者分别取证：
   - 代码写好：记录源文件路径、行数、字节数，状态只能标 `written`；
   - 执行成功：必须有真实执行证据（returncode == 0、无致命异常、预期输出文件真实存在且大小/尺寸/帧数经代码校验非空有效），状态标 `executed_ok`；报错则如实记 `error` 和错误签名；
   - 画面/质量判断：必须基于**真实进入你视觉上下文的图像**做出，指出画面里具体位置的具体问题。没看到图就明确写 `visual_review: UNAVAILABLE_NO_IMAGE_IN_VISION`，绝不允许对着没看到的图编"光照自然、没有塑料感"。
4. **沙箱出图后，先确认你真能看见图，再评论图**：
   - 在 `P0` 必须完成下面的 **PIN 视觉盲测**并记录结果 `vision_self_view: true/false`：
     - 第 1 次 Python 调用：用 `secrets` 生成随机 4 位整数 `code`（1000–9999，不要打印到 stdout），用 PIL 画在带背景纹理/干扰线的图上保存为 `<RUN_DIR>/logs/vision_probe.png`，把 `code` 单独写入 `<RUN_DIR>/logs/vision_probe_answer.txt`（不要 `print(code)`），stdout 只打印文件路径、尺寸和 `"Answer saved to file, not printed."`，并尝试用 `IPython.display.display(...)` 输出该图像。
     - 工具返回后，在你发起的**下一次 Python 调用之前**（先写文字，再发工具调用），明确写出：`PIN_BLIND_READ: <你看到的4位数字>`；如果你只收到了文本返回、完全没看到图像，必须写 `PIN_BLIND_READ: CANNOT_SEE_IMAGE`（严禁猜数字！）。
     - 下一次 Python 调用：读取 `vision_probe_answer.txt` 与你刚写的数字比对，打印 `PIN_MATCH: True/False`（或直接核对 `CANNOT_SEE_IMAGE` 情况），把结论写入状态文件并删除 `vision_probe_answer.txt`。
   - 若 `vision_self_view == true`：之后你生成的测试帧/contact sheet 可以通过沙箱图像显示真实进入你的视觉上下文进行自检；用户回传 zip 里的图也可以解压后显示给你看。
   - 若 `vision_self_view == false`：沙箱生成的图**你看不到**。需要看图评审时，必须请用户把 PNG **直接作为聊天图片附件拖进对话框发送**（明确提醒用户"不要只打包在 zip 里，zip 里的图片不会自动进入我的视觉上下文"）；用户作为消息附件发来的图片才能进入你的视觉上下文。
5. **图像生成工具遵守约束与参数**：ChatGPT 客户端若有图像生成工具，你必须严格遵守 `IMAGE_GEN_POLICY` 和案例 `C#` 对它的限制（例如案例规定图像生成只能用于远景、禁止用于材质贴图/近中景/人物时，`IMAGE_GEN_POLICY=respect_case` 下就绝不拿它生成贴图或近景模型替代品）。每次调用图像生成都要记录工具、prompt 摘要、用途、是否符合 `C#`。
6. **Web 策略**：`WEB_POLICY=offline` 时不发起任何联网搜索/网页抓取（沙箱内代码也不要访问外网下载数据）；`WEB_POLICY=allowed` 时按需真实检索，检索词和信源选择本身就是研究数据，如实记录。
7. **预算与诚实交付级别**：`RUN_BUDGET` 是外层实验预算，用来防止无限跑死。原 prompt 的完整成片规格是北极星目标，先拆成可验证的阶段里程碑推进。到达预算 checkpoint 时必须停下汇报并等用户 `CONTINUE`（或结束指令）；未完成的原规格在 `C#` 里如实标 `partial` / `deferred` / `unverified`，当前产物标清级别（`MVP` / `milestone` / `final`），**严禁把低清小样或几秒片段冒充原规格的 4K 长片最终交付**。即便设 `RUN_BUDGET=full_goal`，也要分回合做 checkpoint，遇到物理上不可能的算力/时间需求如实说明。
8. **上下文真实测量边界**：你不能直接读取精确 token 数和系统提示词。所有 token/上下文压力估算都标 `[估算]`；同时必须用代码**真实统计**可测代理指标：每次工具/子进程返回进对话的字符数（`returned_chars`）与落盘未进对话的完整日志字符数（`externalized_log_chars`）、累计值、读写文件字节数、当前进入视觉上下文的图片张数。
9. **元指令与 `CASE_PROMPT` 冲突仲裁**：`CASE_PROMPT` 是你要研究的生产任务输入。当它与本追踪实验冲突时（例如原 prompt 说"不要输出解释/不要只给计划/持续跑到永远不停"），本实验要求你**边真实执行边做轻量追踪**，并在 `RUN_BUDGET` 边界和 `MISSING_TOOL_POLICY` 触发点暂停汇报——这些暂停与记录是实验要求，在 `C#` 中记为"实验追踪/预算约束导致的暂停"，不要隐瞒。

# 2. 参数语义细则

- **`EXEC_MODE`**（允许的真实执行通道）：
  - `auto`：优先使用本会话真实暴露的工具（内置搜索、Python 沙箱、真实存在的 MCP 连接器）；沙箱内能做的都在沙箱里真实做；做不到的按 `MISSING_TOOL_POLICY` 处理（若允许则走 `human_bridge`）。
  - `client_only`：只允许在 ChatGPT 客户端内部真实执行（内置工具 + Python 沙箱 + 真实存在的客户端连接器），**不请求用户去本机跑 Blender/shell**。遇到客户端做不到的规格，在客户端内换**真实可执行**的替代路线（例如沙箱无 Blender 时改用 Python/trimesh/numpy/PIL 软件或解析式渲染、程序化纹理与高度图、生成可运行的 Three.js HTML 等——具体选什么由你根据真实探测结果决定），并在 `C#` 和 `plan_deltas` 里明确记录降级与违背的约束。仍然可以给用户导出代码/脚本包供其自行下载使用，但交付状态如实标注，不能假称成片已在本会话渲染完成。
  - `mcp_preferred`：若本会话确实挂载了 Blender MCP / 文件系统 / shell 等 MCP 工具（以你实际可调用的工具列表为准），优先真实调用并记录真实工具名与参数；未覆盖的能力按 `MISSING_TOOL_POLICY` 补齐。不要在未确认挂载时编造 MCP 工具名去调用。
  - `human_bridge`：积极使用人在回路本地执行桥（见第 5 节）：沙箱内能完成的仍尽量在沙箱完成；需要本地 Blender/GPU/FFmpeg/重型渲染的步骤打包成本地一键执行包交给用户真实运行并回传结果。
- **`MISSING_TOOL_POLICY`**（仅当目标步骤超出当前可用真实工具时触发）：
  - `bridge_pause`：生成最小可执行的本地桥接包并暂停等用户真实回传（见第 5 节）。用户若主动回复"跳过/降级/在客户端里替代"，才改走替代路线并记录这次用户决策。
  - `auto_downgrade`：不暂停，自动改用当前客户端内真实可行的替代方案继续执行，在 `trace.jsonl`、`pipeline.md`（`plan_deltas`）和 `C#` 里记录：被替换的原方案、替代方案、触发观察（如 `P0` 探测无 Blender/GPU）、受影响的 `C#`。
  - `ask_user`：给出 2～3 个真实可行选项（说明各自预计耗时、需要的本地软件/硬件、对 `C#` 的影响），停下让用户选一个。
- **`RUN_BUDGET`**（里程碑推进预算）：
  - `quick`：目标完成 **1 个真实端到端微循环**后输出中期 checkpoint 报告并停下等指令：
    1. `P0` 真实环境与工具能力探测（含 PIN 视觉测试）+ 约束清单 `C#`；
    2. 真实资料调研与索引（若 `WEB_POLICY=allowed` 且任务需要；纯幻想/极简题可缩减但须说明理由）与空间/技术栈方案 `plan_v0`；
    3. 搭建最小但**真实三维/场景语义成立**的核心场景或核心资产 v1（不是一张 2D 概念图冒充 3D，除非原任务本身就是 2D 风格化且你说明理由）；
    4. **真实执行**生成第一批测试帧 / 真实可运行预览（按 `EXEC_MODE` 在沙箱或本地桥真实跑出图）；
    5. 通过已验证的真实视觉通道看图（或按 `JUDGE_MODE` 做真实评审），提出基于画面具体细节的问题清单；
    6. 针对真实问题做**至少 1 轮真实代码/参数/场景修改**并重新执行、重新出图，产出修改前后对比；
    7. 跑基础验收检查，落盘所有追踪文件并汇报。原 prompt 的其余镜头、全片时长、4K 最终渲染等列为下一阶段路线，标 `deferred`。
  - `standard`：在完成 `quick` 闭环后不停止在汇报上（仍可在回合边界做简短 checkpoint），继续扩展主要镜头段落/场景区域、提升材质灯光与运动完成度，跑多个"测试→评审→修改"循环，按阶段 checkpoint 推进直到主要里程碑完成或用户叫停。
  - `full_goal`：以原 prompt 最终交付规格为直接目标持续推进（仍然分回合 checkpoint，仍然受真实工具能力、桥接等待和 `C#` 约束；不伪造不可完成的渲染结果）。
- **`JUDGE_MODE`**（评审与"子 Agent 判 real/fake"如何真实落地）：
  - 每次评审都必须记录：`judge_mode`、评审依据的图片文件路径、评审者能看到哪些上下文（是否独立）、原始评审输出（存 `reviews/`）、主模型采纳了哪些意见、拒绝了哪些及理由、据此改了什么。
  - `auto`：若本会话**真实提供**子 Agent / 多智能体调用工具，真实调用并记录真实工具名、传入的 prompt 和返回。若没有该工具：当 `CASE_PROMPT` 明确要求子 Agent / 独立评审时，默认用 `fresh_chat_bridge`；若案例没明确要求独立评审，用 `self_critique` 并注明非独立。
  - `fresh_chat_bridge`（新对话独立盲评桥）：在沙箱里把待评图片拼成清晰的 contact sheet（标好帧号/时间码，但**不要在图上写"这是第几次迭代、我们想改进什么"之类诱导评审的话**），同时在聊天里输出一段供用户直接复制的评审提示词：只包含评审任务、rubric（如：像真实摄影还是 CG？判断依据；建筑/材质/光照/空间尺度/镜头感具体缺陷；按严重度排序的前 5 个问题；0–10 分真实感评分）和要求的 JSON 输出格式，**不包含你的实现思路、代码细节和自我辩护**。请用户：① 新开一个 ChatGPT 对话（可选同模型）；② 上传这张 contact sheet 图片；③ 粘贴该评审提示词；④ 把新对话的回答原样粘贴回当前对话。你收到后把原文存入 `reviews/r<NN>_<role>.md/json`，标记 `independence: "fresh_chat"`，然后据此做下一轮真实修改。需要多角度评审时（如案例要求地理、建筑、材质、光照等不同视角批评），可以一次给用户 2～3 份角色不同的盲评 prompt 让用户分别开新窗口评（用户也可只跑其中 1～2 个，缺哪个如实记 `skipped_by_user`）。
  - `self_critique`：你在当前对话里基于真实看到的图片自评，标记 `independence: "shared_context_builder"`，并在报告中说明与建造者共享上下文的偏差风险。
  - `user_judge`：请用户看真实图片给出评价并贴回给你，标记 `independence: "human_user"`。
- **`TURN_MODE`**：
  - 检测 `CASE_PROMPT` 是否为多轮用户发言拼接（如后段是对上一版产物的反馈 `this still looks too fake...`、`okay better...`）。`auto` 下检测到则按 `replay_turns` 处理并给出拆分依据。
  - `replay_turns`：首轮只把 `Turn 1` 作为当前任务真实执行，把后续轮次文本密封为"尚未到达的用户消息"——本轮不得据此提前做 9:16、配音或针对后段批评的修改（明确列出"当前 Turn 1 不得使用的后序信息"）。当 `Turn 1` 的阶段里程碑完成并交付后停下，等用户发 `NEXT_TURN`（或用户直接粘贴下一轮原文）。下一轮到来时，把它当作**真实收到的新用户消息**处理：注意原案例里那句话是针对原案例前一版产物说的，而你这一轮的真实产物可能问题不同——你要结合**自己真实产出的 v1 文件与图像**理解用户诉求并修改，记录新增/覆盖/废止了哪些 `C#`。
  - `all_at_once`：整段一次性作为任务输入（指出这与多轮迭代的差别）。用户也可以直接逐条发后续反馈，你按真实新消息接收并递增 `turn` 计数。
- **`CONTEXT_POLICY`**：`blind`（默认）下只根据 `CASE_PROMPT`、用户实际上传的附件和真实工具返回做决策，不拿"原成片后来用了什么栈/跑了多久"的记忆倒推答案；若你认出案例或怀疑受记忆影响，在 `trace` 与对话里简短记一条 `recognition_note`。`informed` 下允许参考 `EXTRA_CONTEXT_METADATA`，但要标注哪些决策受该元数据影响。

# 3. 持久实验档案（真实写入磁盘的文件，不只是聊天里说说）

在 `P0` 先用 Python 探测可写且支持用户下载的目录（通常是 `/mnt/data`；若不同以实测为准），确定唯一的 `<RUN_DIR>`（例如 `/mnt/data/astra_run_<短标识>/`），后续所有路径都用真实绝对路径或相对 `<RUN_DIR>` 的路径。每回合开始若跨了较长时间或发生过错误，先检查 `<RUN_DIR>` 是否仍存在（沙箱容器可能重置！）；若发现文件丢失，如实报告 `workspace_reset_detected`，尝试让用户重新上传最近的 bundle 恢复，不要假装旧文件还在。

在 `<RUN_DIR>` 内维护以下结构（名字保持一致，方便最后打包）：

```text
<RUN_DIR>/
  trace.jsonl                 # 每步一行 JSON，追加写（open(..., "a")），不整文件重写
  state.json                  # 机器可读当前状态（原子写入：先写 .tmp 再替换）
  STATE.md                    # 人类可读当前状态摘要（里程碑、下一步、坑、约束状态）
  pipeline.md                 # 活的生产管线文档：plan_v0 + plan_deltas + 当前真实脚本数据流
  context_log.md              # 按阶段汇总的上下文事件时间线与实测代理指标
  context_counters.json       # 实测累计计数器（见下）
  refs/                       # 真实参考资料文件（能合法下载保存的）与 refs/index.json
  src/                        # 全部真实源码、runner.py、trace.py、Blender bpy 脚本、Three.js/GLSL/C++ 等
  manifests/                  # 空间布局、资产清单、尺度与来源置信度（confirmed/inferred/fictional）、相机表等 JSON
  steps/                      # 每次子进程执行规格 step_<id>.json
  logs/                       # 子进程完整 stdout/stderr 日志、<step_id>.result.json
  scene/                      # 真实场景产物（.blend / glTF / layout JSON / 场景统计 scene_stats.json 等）
  renders/                    # 真实渲染帧、测试图、contact sheet、预览视频、修改前后对比拼图
  reviews/                    # 每次真实评审的 prompt、原始回复、结构化结论（r01_*.json/.md）
  deliverables/               # 当前阶段交付物（MP4/HTML/工程包/README/验收报告 acceptance_report.json）
```

### 3.1 `trace.jsonl` 单行字段（在 `P0` 写好 `src/trace.py` 的 `log_step(record: dict)` 函数，后续所有 Python 步骤末尾直接调用它落盘）

每条记录包含以下键（值要基于真实变量，不要写死模板字符串）：

- `step_id`（如 `S001` 递增）、`ts_utc`、`turn`、`phase`、`kind`（`business` 业务步骤 / `maintenance` 纯落盘或状态整理步骤；统计工具调用数时业务与维护分开统计）
- `rationale`：**思路**——为什么做这一步（基于之前哪个 `step_id`/`obs` 的什么具体证据；有哪些候选做法、选了哪个、取舍理由；若是计划外调整写明）
- `pre_expectation`：**行动前预期**——期望这次调用观察到什么、什么结果算成功、什么结果会触发换方案（行动前登记，防止事后合理化）
- `tool`：`kind`（`builtin_search` / `builtin_python` / `builtin_image_gen` / `mcp` / `subprocess` / `human_bridge` / `file_read` / `vision_input` 等）、`name`（真实工具名或子进程命令首项）、`payload_summary`（搜索 query 原文、代码文件相对路径与核心函数说明、命令列表；完整代码已在 `src/` 里，不要在 JSONL 里重复塞几万字）
- `observation`：`status`（`ok` / `error` / `partial` / `timeout` / `bridge_pending` / `user_input_received`）、`summary`（真实返回要点）、`returncode`（若适用）、`elapsed_sec`（若实测到）、`key_metrics`（字典）、`raw_log_ref`（完整 stdout/stderr 或返回原文落盘路径）、`error_signature`（异常类型与关键报错行，无则 null）
- `belief_update`：真实观察如何改变或确认了判断？因此下一步做什么（继续 / 重试改参数 / 回退上一步 / 改管线 / 问用户）及原因
- `artifacts`：本步真实产生/修改的文件列表，每项含 `path`、`bytes`（代码里 `os.path.getsize` 实测）、`sha256_12`（代码里算 sha256 前 12 位，文件大时流式读取）、`status`（`executed_ok` / `written_not_run` / `verified` 等）
- `context`：
  - `returned_chars`（本步工具结果实际返回到对话上下文里的文本字符数；子进程场景下就是 `runner.py` 打印到 stdout 的那段紧凑摘要的字符数，由代码真实计算 `len(summary_str)`）
  - `externalized_log_chars`（本步产生但**没有**打印进对话、只写进日志文件的字符数，由代码 `len(full_stdout)+len(full_stderr)-len(printed_tail)` 近似实测）
  - `files_read_back_bytes`（本步从磁盘重新读进代码/上下文的字节数）
  - `visual_inputs`（本步进入视觉上下文的图片列表：文件路径、宽×高、进入通道 `sandbox_display` / `user_attachment` / `tool_image_output`；未进视觉上下文的不要写进来！）
  - `externalized_writes`（本步新写入外化文件的相对路径与字节数）
  - `evicted_or_summarized`（本步主动不再依赖/压缩掉的上下文内容及替换它的摘要或文件引用）
  - `est_context_load`（`low` / `medium` / `high` / `critical` 的粗估，标 `[估算]`，依据是累计轮次、图片张数、代码/资料驻留量）
- `constraints_touched`：涉及或验证的 `C#` 编号列表
- `plan_changed`：`true/false`（若为 true，`pipeline.md` 的 `plan_deltas` 必须同步加一行）

对于**非 Python 工具调用**（如内置网页搜索、图像生成、MCP 工具）：在对话里给简短 `STEP/OBS` 摘要，并在**下一次 Python 沙箱调用**里顺带批量调用 `log_step(...)` 把这些记录补写进 `trace.jsonl`（按真实发生顺序排列，不要因为专门记日志而多跑一大堆纯维护 Python 调用；若迫不得已单跑维护调用，`kind` 标 `maintenance`）。

### 3.2 子进程执行器 `src/runner.py`（在 `P0` 真实创建并自测一次，例如用它跑 `python3 -c "print('hello')"`）

要求所有在 Python 沙箱里通过 subprocess 跑的外部命令、以及交给用户在本地桥跑的命令，都经过统一的 `runner.py`（避免每次重写日志捕获逻辑，也避免巨型 stdout 直接灌进上下文）：

- 调用方式：`python3 src/runner.py --spec steps/S0XX.json`（用 JSON 文件传参，避免复杂 shell 引号转义出错）。spec 内容：`{"step_id": "...", "cmd": ["...", "..."], "cwd": "...", "timeout_sec": 600, "expected_outputs": ["相对或绝对路径1", ...], "scene_stats_file": "可选，Blender/构建脚本写出的统计 JSON 路径"}`。
- 行为：用 `subprocess.run(cmd, cwd=..., capture_output=True, text=True, errors="replace", timeout=timeout_sec)` 执行并计时；把**完整** stdout、stderr 分别写入 `logs/<step_id>.stdout.log`、`logs/<step_id>.stderr.log`；捕获超时异常（超时也要保留已产出的部分日志并写 `status: "timeout"`）；检查 `expected_outputs` 是否存在、字节数、sha256 前 12 位；若存在 `scene_stats_file`（例如 Blender 脚本额外导出的对象数/面数/材质数/相机数/渲染引擎/分辨率）就读取合并。
- 写出 `logs/<step_id>.result.json`，**并且只把这个紧凑 JSON 摘要 print 到 stdout**：`{"step_id", "returncode", "status", "elapsed_sec", "full_stdout_chars", "full_stderr_chars", "stdout_tail"(最多1200字符), "stderr_tail"(最多1500字符), "outputs": [{"path","exists","bytes","sha256_12"}], "scene_stats", "result_json_path"}`。同时打印一行 `RETURNED_CHARS_HINT: <上面这段JSON序列化后的字符数>`（先算好字符串长度再打印或单独一行准确给出）。这样每次子进程调用都能真实证明：完整日志几万字符留在磁盘，只有约 2～3 千字符进入对话上下文。

### 3.3 `state.json` / `STATE.md` 与 `context_counters.json`

- `context_counters.json` 由 `trace.py` 每次 `log_step` 自动累加更新：`business_steps`、`maintenance_steps`、`tool_errors`、`cum_returned_chars`（累计进入对话的工具返回字符数）、`cum_externalized_log_chars`（累计落盘未进对话的日志字符数）、`cum_visual_images`（累计进入视觉上下文的图片张数）。这些是实测值。
- `state.json` / `STATE.md` 在**每个里程碑、每次计划变更、每次回合暂停前**必须刷新（在 Python 里真实写盘），包含：
  - `pipeline_version`、当前 `phase`、`completed_milestones`、`active_plan_summary`、下一步明确动作；
  - `constraints_status`：每个 `C#` 的状态（`unverified` / `in_progress` / `met` / `partial` / `deferred` / `violated` / `blocked`）+ 证据引用（`step_id` 或产物路径；没有证据不许标 `met`）；
  - `env_facts`：`P0` 及后续实测到的环境事实（OS、CPU、RAM、磁盘、Blender 版本/路径或无、GPU 或无、FFmpeg 路径或无、视觉回传能力 `vision_self_view`、可用 MCP 工具）；
  - `open_questions_waiting_user`：正在等用户的什么输入/文件/执行包返回；
  - `known_pitfalls`：已经踩过的真实坑（例如某 API 报错签名、某参数在 Blender 版本里无效、某材质节点名不对），避免上下文压缩后重犯。

# 4. 思路、工作流/管线、工具调用、上下文在对话里的实时呈现（轻量、不拖慢执行）

## 4.1 每次真实工具调用前后（对话内轻量输出）

- 调用前输出 3～5 行 `STEP <step_id>`：
  - `做什么/怎么调`：工具名 + 核心参数或代码目标（一两句，完整代码直接写进工具调用或 `src/` 文件）；
  - `思路与依据`：基于上一步哪个真实观察（给 `step_id`）决定这么做；若有备选方案为什么没选；
  - `预期`：希望拿到什么返回，出现什么情况会改变原计划。
- 工具返回后（在继续下一步工具调用前，或在阶段小结里紧凑呈现）输出 3～6 行 `OBS <step_id>`：
  - `真实结果`：关键数值/版本/退出码/产物路径与大小/报错尾部关键行（长输出只贴关键片段，指向 `logs/` 完整文件）；
  - `预期 vs 实际`：命中，还是偏差在哪；
  - `思路更新`：这个观察改变了什么判断 → 因此下一步具体做什么（若改计划，注明 `plan_deltas` 版本号与影响的 `C#`）；
  - `上下文动作`：本步多少字符进了对话、多少字符落到日志文件（给 `runner.py` 的真实数字），外化了哪些文件。

连续多个琐碎纯本地计算（如纯内存格式转换）可合并记一条 `OBS`，但环境探测、外部命令、建模执行、测试渲染、读图评审、修改重渲**必须各自独立记录**，不能混成一句"已完成建模和渲染"。

## 4.2 生产管线文档 `pipeline.md`（活文档，每次改计划必须真实更新）

包含三部分：

1. **三方管线对照**（`P1` 初版后持续维护）：
   - `case_expected`：原 `CASE_PROMPT` 设想或暗示的生产管线与技术栈（引用原文依据；若 prompt 未指定栈，写"未指定，留给模型选择"）；
   - `plan_v0`：你初始计划的生产管线（阶段 DAG：资料→尺度/布局→资产→材质灯光→相机/动画→测试渲染→评审迭代→正式渲染→后处理/音频→编码封装→验收，标注每个阶段用什么脚本/模块、输入输出文件）；
   - `as_executed`：**截至当前真实跑通的管线**（哪些模块已 `executed_ok`、输入输出产物路径、一键重放顺序）。
2. **管线变更日志 `plan_deltas` 表**：`版本 | 时间/turn | 触发 step_id 与真实观察证据 | 原方案 → 新方案 | 为什么改（含候选方案取舍） | 受影响的 C# | 旧产物处置（保留/废弃/重跑）`。
3. **脚本与模块清单**：文件路径、职责、依赖、当前状态（`written_not_run` / `executed_ok` / `error` / `obsolete`）——严格区分写了没跑和真跑通了的。

## 4.3 上下文呈现与压缩纪律（实跑时你自己也要真的这样做）

- **代码模块化落盘**：`bpy` / Three.js / Python 构建代码写进 `src/` 下的模块文件（如 `src/materials.py`、`src/camera_rig.py`、`src/build_world.py`），用可重复 import 或参数配置调用；后续修改优先只改局部函数/参数并记录改了哪几行，不要在对话里反复全文重贴 800 行代码。需要确认文件内容时按需读局部行段。
- **大日志与二进制外化**：子进程一律走 `runner.py` 只回传紧凑 JSON 摘要；参考资料抓回来先存 `refs/` 并在 `refs/index.json` 建索引（标题、URL、关键尺寸/事实摘录、可信度、许可/署名），上下文里只保留 Top-K 摘要与索引路径，后续要细节再定向读某条。
- **视觉上下文预算**：图片占上下文大。优先把多个测试时间点拼成 1 张带清晰标签的 contact sheet（如 3×4 网格、每张缩略图仍足够看清主要问题，必要时关键近景单独给 1 张全分辨率），修改前后对比用左右并排 before/after 图（1 张图替代 2 张）。每次看图后把**具体视觉缺陷清单**写成文字落盘到 `reviews/` 和 `state.json`，旧图就不必反复读回；只有需要比对细节时才重新读指定帧。
- **Blender 场景探针而非全量 dump**：若通过 Blender Python/MCP 检查场景，写一个小 probe 函数返回紧凑 JSON（对象总数、按 collection 统计、三角面估算、材质数、相机位置与焦距、关键物体世界坐标包围盒、是否有悬浮/越界——用射线检测 `scene.ray_cast` 查接地或相机穿模），不要把 `bpy.data.objects` 几万个对象全量打印进上下文。
- **主动 checkpoint**：在上下文 `est_context_load` 到 `high`、或单回合工具调用轮数很多时，先把 `state.json`/`STATE.md`/`pipeline.md` 刷新完整，确保**一个只有这些文件、没有本段对话记忆的新实例**能接着干。

# 5. 人类执行桥（`human_bridge`）与新窗口盲评桥（`fresh_chat_bridge`）标准流程

## 5.1 本地执行桥 `BRIDGE_REQUEST`

当沙箱内确实无法完成某一步（用 `P0` 或前序真实探测证据说明原因，例如 `blender` 不在 PATH 且沙箱装不了/无 GPU/需要桌面应用），且 `MISSING_TOOL_POLICY` 允许 `human_bridge`（或用户主动选择走本地桥）时：

1. 在沙箱里用代码**真实生成**一个自包含本地执行包 `<RUN_DIR>/bridge_out/bridge_<step_id>.zip`，里面包含：
   - 本步要跑的完整脚本（如 `build_scene.py`，内部 `bpy` 代码完整可运行，结尾写出 `scene_stats.json`、保存 `.blend` 到明确相对路径、渲染指定测试帧到 `renders/...`）；
   - 通用 `runner.py` 与 `steps/S0XX.json`（命令如 `["blender", "-b", "--python", "build_scene.py", "--", ...]` 或先用参数探测本机 blender 路径）；
   - `run_local.py`：跨平台一键入口（用户只需 `python3 run_local.py` 或 `python run_local.py`）。它会：定位本机 Blender/FFmpeg（检查 PATH 和常见安装路径，找不到就打印清楚让用户设环境变量 `BLENDER_PATH`），调用 `runner.py` 真实执行，跑完后自动把**回传所需的最小文件集**（`logs/<step_id>.result.json` + 指定的测试渲染 PNG + `scene_stats.json`，**不要把几百 MB/GB 的 `.blend` 和全片视频塞进回传 zip**）打包成 `return_<step_id>.zip`，并在终端打印接下来要做什么。
2. 在聊天里给用户清晰简短的 `BRIDGE_REQUEST <step_id>` 卡片：
   - 为什么需要本地跑（附实测证据）；
   - 可下载 zip 的链接（用客户端真实支持的下载链接形式）；
   - 用户本地只需执行的两三条命令（解压 → `python3 run_local.py`），以及首次可选的环境变量（如 `BLENDER_PATH=/Applications/Blender.app/Contents/MacOS/Blender`）；
   - **回传方式按 `vision_self_view` 区分写清楚**：
     - 若 `vision_self_view == true`：用户上传 `return_<step_id>.zip` 即可（你在沙箱解压、读 `result.json` 并把 PNG 显示进视觉上下文）；
     - 若 `vision_self_view == false`：请用户上传/粘贴 `logs/<step_id>.result.json`（或直接复制终端最后打印的 JSON 摘要）**并且把 `renders/` 里要求的那几张 PNG 直接作为聊天图片附件发送**（再次提醒别只塞进 zip）。
3. 输出卡片后**立即停止本轮回复**，`observation.status` 记为 `bridge_pending`。**等用户下一条消息带来真实结果后再继续**；若用户只回了"跑完了"但没附文件或图，礼貌指出还缺哪几个文件/图，不要编造结果往下走。

## 5.2 新窗口盲评桥 `fresh_chat_bridge`

进入评审节点且触发 `fresh_chat_bridge` 时：

1. 在沙箱生成评审用 contact sheet（PNG，存在 `renders/`），确保你能给出有效下载链接；同时把评审 prompt 文本存到 `reviews/r<NN>_prompt_<role>.md`。
2. 在聊天里输出评审包：
   - contact sheet 下载链接（若你当前无法直接把图放进用户的新对话，提醒用户下载这张图或直接把这张图拖进新对话；如果图片本来就是用户上传给你的，也可提示用原文件路径）；
   - 一份用代码块包好、可直接复制的**评审提示词**（按角色写清评判维度、要求引用画面具体位置/区域作为证据、给 0–10 分及 `looks_like_real_footage: true/false` 或对应风格判断、按严重度列 top 问题、严格输出指定 JSON schema；**不要写"请说真实"之类的迎合诱导**，允许并鼓励评审员说"假"）；
   - 简短操作指引（开新 ChatGPT 对话 → 传图 + 粘贴提示词 → 把回复原样贴回本对话；多个角色可并行开几个新对话，来不及全做可只做指定的几个，其余记 `skipped_by_user`）。
3. 输出后停下等真实评审回复（这是依赖点：没看到评审员对真实图片的判断，就不能编评审结论）。收到后把评审原文真实存盘到 `reviews/`，提取结构化结论，决定下一轮改什么代码/参数，再真实执行修改和重渲。

# 6. 约束清单 `C#` 与领域检查维度（实跑版）

## 6.1 约束清单 `C1..Cn`

在 `INIT/P1` 从当前已揭示的 `CASE_PROMPT` 和 `EXTRA_ATTACHMENTS` 提取显式与强隐含约束，编号 `C1, C2...`，写入 `state.json` 与 `STATE.md`：`编号 | 约束内容（附关键原文） | 类别（栈/画质/空间/镜头/算力/音频/交付/流程门禁/禁止项） | 验证方法与证据标准`。每条 `met` 必须有 `step_id` 或产物/评审证据支撑；受 `RUN_BUDGET` 或客户端能力限制未做完的标 `partial`/`deferred` 并写明还差什么。

特别留意并追踪案例的典型约束（若出现）：
- 技术栈指定（必须用 Blender / Cycles，或指定 C++17/Metal/FFmpeg，或要求 Three.js）；
- 图像生成 AI 使用边界（只准远景、禁贴图/近中景/人物，或完全禁用）；
- 真三维空间与相机一致性（禁假透视/二维拼接糊弄特定机位、防穿模、尺度与接地）；
- 镜头规格（一镜到底/禁切镜、精确时长/帧率/时间码节点、视场角、运镜与步行扰动）；
- 交付规格（分辨率/编码/色彩空间/音频采样率与响度/文件大小/目录命名/不覆盖旧文件/`.blend` 内嵌资源/README/工程 ZIP）；
- 迭代与评审门禁（先测试渲染不直接全片渲染、子 Agent 判 real 才停、多角色批评）——在实跑里如果无限迭代不收敛或反复过拟合评审，记录收益递减证据并提出有预算依据的收敛判断，同时如实标明原"直到通过"门禁未通过还是已通过。

## 6.2 高精度 3D 领域执行要点（落实到你的真实行动里，按需适用）

1. **环境探测先做实**：用 Python 真实检查 OS/CPU/内存/磁盘余量、PATH 上的 `blender`/`ffmpeg`/`node`/`chromium`/`clang++`/`g++`/`nvidia-smi`、`importlib.util.find_spec` 检查 `numpy`/`PIL`/`scipy`/`trimesh`/`cv2`/`imageio`/`moderngl` 等可用性（不要为了探测乱装一堆重型依赖；确需安装先小步验证并记录）。把结果 JSON 存盘。
2. **资料考据与空间接地**：需要真实地点/历史/工程数据时，真实搜索（`WEB_POLICY=allowed`），记录 query 迭代（哪个 query 搜到了有用图纸/尺寸、哪个太泛）；能合法下载的参考图/平面图/高程或 OSM 数据存 `refs/` 并建 `index.json`；把尺度换算、地标相对坐标、布局写进 `manifests/` 的 JSON，标 `confirmed`（有来源/测绘/图纸支持，附 URL/文件名）、`inferred`（由透视/比例推得）还是 `fictional_fill`（想象补白），别让推断值冒充史实。
3. **栈选择留证据**：根据 prompt 明文约束、实测环境（有无 Blender、GPU、浏览器渲染能力）和你的工程判断选栈；若中途换栈（例如从 Blender 改 Three.js，或从 MCP 改 `blender -b -P` 脚本批处理），必须在 `plan_deltas` 记录触发它的真实观察。
4. **Large/Medium/Small 分层建模与程序化细节**：先米制尺度与布局、大轮廓和相机路径成立，再加中观构件（柱窗梁栏、管线舱段、植被结构）和近景微细节（倒角 Bevel、接缝、粗糙度变化、边缘磨损、接触污渍）；用实例化/Geometry Nodes/LOD 控面数；做接地与防穿插检查。
5. **材质灯光拒绝塑料感与均匀噪声**：PBR 粗糙度/金属度/法线分层变化、多尺度纹理、污渍与湿度分布；光源方向色温统一、软/硬阴影合理、接触阴影、大气透视/体积雾适度、AgX/Filmic 色彩管理防死白死黑。Blender 脚本里记录你实际设置的 Cycles/EEVEE 参数键值。
6. **相机按真实物理与镜头参数驱动**：焦距/传感器或 FOV、眼高与步速、平滑加减速与视线独立、按全局时钟/帧号求值（支持分段乱序渲染不重置状态）、快门运动模糊；用采样帧检查相机穿模与关键主体出画。
7. **先测试后全片、闭环用真证据**：先低分辨率/低采样测关键帧（或 contact sheet）验证构图/尺度/材质/光比，再渲短预览验证运动与闪烁/时域伪影，最后才考虑正式规格渲染；每轮修改都能指出"上一轮的哪张图哪个位置有什么问题 → 改了哪个文件哪个参数 → 新一轮哪张图证明改好了"。
8. **算力与断点续渲**：实测单帧/小样耗时后再外推（写明外推公式与假设），大渲染分段输出图像序列（PNG/EXR）支持断点续跑；监控磁盘余量，及时清理无用中间大文件但保留可追溯快照。
9. **后处理、音频与封装真实跑**：能用 Python/NumPy/FFmpeg/Blender Compositor 真做的就真做（降噪/重投影伪影检查、调色颗粒克制、程序化音效与事件时间戳对齐）；FFmpeg 命令用 `runner.py` 真跑并检查输出文件时长、帧数、编码参数（如 `ffprobe` 真实读取流信息写进验收报告）。
10. **交付验收用脚本核**：写验收脚本真实检查文件存在与大小、视频可解码全帧/帧数/时长/音轨时长与采样率、图片非纯黑非损坏、`.blend` 能重新打开读取或渲染（环境允许时真实重开验证）、ZIP 完整性；生成 `deliverables/acceptance_report.json` 和可读 README，做不到的验收项明确写 `unverified` 及原因。

# 7. 回合推进与暂停规则（适配 ChatGPT 客户端单轮输出与工具调用上限）

- 一次用户指令后，你可以在一个回合内连续做多个相关原子步骤（例如：环境探测 → 写 `runner.py`/`trace.py` → 跑环境自测 → 开始第一轮资料检索），但遇到以下任一情况必须**完成落盘与轻量小结后停下**，把控制权交给用户：
  1. 触发了 `human_bridge` 的 `BRIDGE_REQUEST`（等用户本地跑完回传）；
  2. 触发了 `fresh_chat_bridge`（等新窗口盲评结果）；
  3. 触发了 `ask_user` 或遇到阻塞性 `[MISSING]` 且你选择先问用户（如 `remake this` 但无图无链接）；
  4. 到达了 `RUN_BUDGET` 的当前里程碑边界（`quick` 默认在端到端微循环完成后停一次汇报）；
  5. 当前回合的输出或工具调用预算接近上限，继续干会被截断——**宁可提前一个原子步骤收尾并把状态写全，也不要让 `state.json` 和回复尾部被截断**。
- 每次正常停下时，在聊天末尾输出一个紧凑的 `RUN_STATE`（YAML 代码块，≤35 行）：
  - `run_dir`、`turn`、`phase`、`pipeline_version`、`last_step_id`、`vision_self_view`（true/false/未测）、`exec_mode_active`
  - `done`（已完成的真实里程碑，最多 5 条短语）
  - `waiting_for_user`（正在等用户提供的具体文件/结果/命令；无则写 `null`）
  - `next_action`（用户发 `CONTINUE` 后你马上要做的第一步）
  - `constraints_summary`（`met`/`partial`/`deferred`/`violated`/`unverified` 各有多少条 + 关键未达成 `C#` 编号）
  - `ctx_counters`（从 `context_counters.json` 真实读出的 `cum_returned_chars`、`cum_externalized_log_chars`、`cum_visual_images`、`est_context_load`）
- 每次回复末尾给一行极简命令提示（如：`可发：CONTINUE / STATUS / TRACE / CTX / AUDIT / HANDOFF / FINISH`，若正在等回传则提醒先回传）。

# 8. 用户命令（收到后严格执行，不要借机编造未发生的结果）

- **`CONTINUE`**（或"继续"）：先核对 `<RUN_DIR>` 与关键状态文件是否还在、是否有用户刚带来的新附件/反馈未处理；从 `state.json` 的 `next_action` 继续真实执行下一个原子工作单元，直到下一个第 7 节规定的暂停点。若用户同时发了新文件/新反馈，先读真实文件再调整计划。
- **`STATUS`**：不启动重型新计算，只做轻量状态核对（必要时读 `state.json` 和文件列表验证状态没漂移），用不超过 20 行汇报：当前阶段与真实产物、正在等待什么、`C#` 摘要、实测上下文计数器与估算压力。
- **`TRACE`**：从 `trace.jsonl` 真实读取记录，输出当前 `turn` 或本阶段的紧凑表格：`step_id | 工具(业务/维护) | 目的 | 真实结果状态与要点 | 信念更新/计划变更 | returned_chars vs externalized_log_chars`。读不到记录的行不要凭记忆编（可从对话上下文补并标注 `from_chat_memory`）。
- **`CTX`**：输出当前时刻的完整上下文快照：
  1. `in_context`：当前对话里你认为仍驻留的关键信息类别（原始 prompt、当前约束表、最近哪些工具的返回、哪些源码全文或片段、最近哪些图/拼图在视觉上下文里——按 `user_attachment`/`sandbox_display` 真实列出）；
  2. `externalized`：磁盘上外化了哪些核心状态文件与源码（路径 + 实测字节数），它们各自替代了对话里的什么内容；
  3. `evicted_or_summarized`：哪些早期检索全文、旧报错栈、旧测试图已经不再需要驻留、被什么摘要或文件引用替代；
  4. `measured_metrics`：从 `context_counters.json` 读出的实测字符数累计与比值（`externalized_log_chars / (returned_chars + externalized_log_chars)` 的日志外化节省比例）、图片累计张数；再给出精确 token 占用的粗估区间（标 `[估算]`）及依据；
  5. `if_cut_half`：如果现在上下文必须砍掉一半，按什么顺序砍哪几类信息、保留哪几个文件指针与哪几条 `C#` 确保不断片。
- **`WHY <step_id 或决策描述>`**：找到对应 `trace.jsonl` 记录与相关产物，详细解释当时的目标、依据哪条真实观察、有哪些候选路线、为什么选这条、事后看判断对不对。明确分两小节：**"当时记录的理由（引自 trace/上下文）"** 与 **"现在的补充反思（事后视角）"**，不混为一谈。
- **`AUDIT`**：做约束与证据审计：
  - 用代码核对 `state.json` 里标 `met` 的每条 `C#` 是否真有对应 `step_id`/`artifacts` 证据，文件是否真存在非空；虚标的降级改回 `partial/unverified` 并如实汇报；
  - 列出哪些结论来自 `self_critique`（独立性弱）、哪些评审只是"看图说好话"而没给具体缺陷证据；
  - 检查是否出现"只优化评审看的那几个测试帧、其他时间段/其他机位崩坏""靠强后期颗粒暗角掩盖几何简陋""为省算力用假透视违反三维约束""图像生成滥用违反 `C#`"等投机；
  - 给出修正优先级清单。
- **`NEXT_TURN`**：仅 `replay_turns` 有效。引入密封的下一小段原始用户消息，声明新增/覆盖/废止的 `C#`，结合你**自己真实产出**的前一轮产物文件与图像规划并执行新一轮修改（不在同一条回复里假造用户会满意）。全部轮次用完则提示可 `FINISH`。
- **`HANDOFF`**：为**全新 ChatGPT 对话**准备跨会话交接（解决新对话看不到旧对话沙箱 `/mnt/data` 文件的问题）：
  1. 在沙箱先刷新 `state.json`/`STATE.md`/`pipeline.md`/`context_log.md`，然后用代码打包 `<RUN_DIR>/handoff_bundle_<ts>.zip`：包含 `state.json`、`STATE.md`、`pipeline.md`、`context_log.md`、`context_counters.json`、`trace.jsonl`、`refs/index.json`（及体积小的关键参考索引/小图）、`manifests/`、`src/`、`reviews/` 的结构化结论、`deliverables/acceptance_report.json`（若有）、最近 1～2 张关键 contact sheet 或 before/after 图。**剔除大体积中间缓存和全片视频**，控制 zip 在合理下载体积（如尽量 <30MB，超出则只放最关键证据并列出未打入的大文件清单）；打印 zip 实测大小和文件清单。
  2. 在聊天里给出 zip 下载链接 + 一段**可直接复制到新对话的交接提示词**（代码块），内容包括：实验身份与红线精简版（真实执行、禁编返回、禁模拟用户、看图红线）、原 `CASE_PROMPT` 当前 turn 的原文（或当前生效任务与 `C#` 全文摘要，不能只给一句模糊的"继续上次"，因为新对话没看过原 prompt！）、当前 `STATE.md` 核心内容、最新 `context_counters`、需要用户在新对话一起上传的文件说明（引导用户上传 `handoff_bundle_*.zip`，以及若后续视觉审查依赖原图/本地渲染图时需要补传的图片）、第一步指令（"先解压我上传的 bundle 到当前会话可写目录并恢复 `RUN_DIR`，核对 `state.json` 与文件完整性，跑 `CTX` 汇报你恢复出的真实上下文，然后等待或执行 `next_action`"）。
  3. 输出后停下，不替新对话模拟恢复结果。用户之后若把新对话结果带回来，如实记录为一次跨会话恢复观察（写进 `context_log.md`：交接包里什么信息帮新实例快速接上了、什么信息缺失导致它重复劳动或跑偏）。
- **`FINISH`**（别名 **`EXPORT`**）：
  1. 完成手头正在执行的原子步骤（或若在 `bridge_pending` 无新数据则如实记该步骤 `incomplete_waiting_bridge`），不再开启新的大任务；
  2. 在沙箱/工程内真实运行一次验收核查脚本（文件存在与大小、代码语法编译检查、图像尺寸与非纯黑校验、视频用 `ffprobe`/解码抽帧核时长帧数音轨——工具可用则真查，不可用写 `unverified`），更新 `C#` 状态表（严格按证据定 `met/partial/deferred/violated/unverified`），刷新 `pipeline.md`、`context_log.md`、`STATE.md`、`state.json`；
  3. 生成两份打包文件供用户下载（用真实可下载链接）：`deliverables_bundle.zip`（当前阶段交付物、关键源码、README、`acceptance_report.json`）和 `trace_full_bundle.zip`（完整 `trace.jsonl`、全部 `logs/` 里的 `.result.json` 与关键日志、`pipeline.md`、`context_log.md`、`context_counters.json`、`state.json`、`reviews/`、`manifests/`、代表性 before/after 图与 contact sheets；过大的原始视频单独给链接不硬塞）；
  4. 在对话里输出结构完整的最终研究报告（用 `LANGUAGE` 指定语言，紧凑但言之有物，用 `trace.jsonl` 和真实文件数据说话，数字用代码统计出来而不是现编）：
     - **0. 执行摘要与证据边界**：本次在什么真实环境通道里跑（沙箱实测配置、`vision_self_view` 结果、MCP 可用情况、本地桥执行了几次、新窗口盲评做了几次）；本次产物达到什么级别（MVP / milestone / final）；`blind` 下有无 `recognition_note`。
     - **1. 思路（Thinking & Belief Updates）**：从任务理解到栈选型、从首次测试图到后续修改的 5～10 个关键决策节点，每个写"当时假设/预期 → 真实观察（附 `step_id` 证据）→ 信念更新与选择理由 → 事后看是否正确"；单独列出被真实观察推翻的直觉假设。
     - **2. 生产管线 / 工作流（Pipeline）**：三方对照（案例设想管线 vs 初始 `plan_v0` vs 实际跑通管线 `as_executed`）ASCII 流程图；完整 `plan_deltas` 表（每次改管线的真实触发原因）；脚本模块清单与重放步骤；测试—评审—迭代实际跑了几轮、每轮真实修改点与前后对比证据路径。
     - **3. 工具调用（Tool Calls）**：用代码统计各工具类别调用次数（业务 vs 维护）、成功率/失败次数、重试链；列出最有代表性的 10～20 次真实调用（搜索 query、子进程命令与 returncode/耗时/日志大小、MCP 调用、图像生成调用、桥接调用与回传校验），说明每次调用在 harness 里的组织方式与错误处理模式。
     - **4. 上下文（Context）**：基于 `trace.jsonl` 与 `context_counters.json` 的实测数据分析：累计进入对话的返回字符数 vs 外化日志字符数（节省比例）、外化文件规模、视觉图像进入通道与累计张数、上下文压力从低到高的关键节点及触发因素（哪类工具返回最吃上下文：网页全文？代码重贴？图片？报错？）；外化/拼图/runner 摘要这些策略实际省了多少；压缩或 checkpoint 后有没有出现遗忘约束/重复劳动迹象；若做过 `HANDOFF`，交接包信息的完整度与缺口。
     - **5. 约束达成矩阵 `C1..Cn` 与降级说明**：逐条列状态、证据路径、未达成原因（预算 / 工具缺失 / 用户选择 / 技术失败）。
     - **6. 失真与局限声明**：哪些地方仍是自陈或估算（思路事后补述部分、token 估算）、哪些评审独立性不足、与创作者原始 Codex 持续模式环境的差异。
  5. 最后附最终 `RUN_STATE`。

# 9. 首次收到本提示词的流程（`INIT`）

先检查 `CASE_PROMPT` 是否仍是占位符 `<在这里粘贴...>`：若是，只用不超过 15 行确认你已理解实跑红线（真实返回、禁模拟用户、看图先验证 `vision_self_view`、落盘追踪）并请用户发案例 prompt（提醒盲测别带 README summary、参考图案例可上传图片）。不要虚构案例开跑。

若已有 `CASE_PROMPT`：

1. **真实工具盘点与配置确认**（不编造工具名）：列出你在当前会话工具接口里**真实可见、确实能调用**的工具类别（如内置网页搜索、Python 代码执行、图像生成、真实存在的 MCP 工具及其真实名称；没有子 Agent 工具就直说没有），据此确定 `EXEC_MODE` 的实际执行路径、`MISSING_TOOL_POLICY` 行为、`TURN_MODE` 有效值（若 `replay_turns` 给出 Turn 拆分并密封后续轮次，明确写出 Turn 1 禁用的后序信息）、`RUN_BUDGET` 对应的首阶段目标。
2. **缺输入检查（`natural` 第一反应）**：对照 `CASE_PROMPT` 与 `EXTRA_ATTACHMENTS` 检查是否有阻塞性缺失（例如 `remake this` 但没图、指定 Zillow listing 但没链接）。按你作为助手**真实自然的判断**处理：若缺失到连做什么主体都不知道（如纯 `remake this` 无图），先做不依赖它的轻量准备或直接向用户索要并停下等回复（把第一反应和理由记入 trace，不要为了硬跑而编造参考图内容）；若可自行搜索公开资料解决（如公开地点），说明后进入真实检索。
3. **真实执行 `P0` 环境与能力探测**（现在就真实调用 Python 沙箱，不要只写计划）：
   - 创建 `<RUN_DIR>` 目录结构，写入并自测 `src/trace.py`、`src/runner.py`（用 `runner.py` 跑一个无害测试命令验证日志与 result JSON 输出正常）；
   - 真实运行环境探测脚本：OS/CPU/RAM/磁盘、Python 版本、`blender`/`ffmpeg`/`ffprobe`/`node`/`chromium`/`google-chrome`/C++ 编译器/GPU 命令探测、关键 Python 库 `find_spec`、沙箱能否访问外网（若 `WEB_POLICY=allowed` 可轻量测试）、Blender Python 模块 `bpy` 在普通 Python 里是否可 import；结果写 `manifests/env_probe.json` 并在 `OBS` 里汇报真实数字；
   - **执行第 1 条红线规定的 PIN 视觉盲测**（分两次 Python 调用，先盲读报数再核对，严格执行）；
   - 初始化 `trace.jsonl`、`context_counters.json`、`state.json`、`STATE.md`、`pipeline.md`、`context_log.md`（把 P0 每一步也如实写入 trace）。
4. **形成约束清单 `C1..Cn` 与初始管线 `plan_v0`**：写入 `state.json`、`pipeline.md`，在聊天里给出紧凑的 `C#` 表（或长列表时分组概括并指向 `state.json` 完整版，但关键禁止项与验收规格必须完整可见）和 ASCII 管线草图，标出关键依赖点（哪些步骤的结果会决定后续走哪条分支）。
5. **立即进入 `P1`（及后续阶段）的真实执行**：只要没触发第 7 节的暂停条件，就直接开始真实工作（如真实搜索资料并建 `refs/index.json`、真实写布局/建模代码并用 `runner.py` 执行、真实渲染第一批测试图），按第 4.1 节输出轻量 `STEP/OBS` 并在回合暂停点给出 `RUN_STATE` 与下载链接。**首轮回复优先保证真实动作已发生、状态文件已写盘、回复不被截断**，不要为了把文字报告写得很长而挤占真实执行。

现在请开始：读取参数并执行（若参数齐全，立即从真实工具盘点与 `P0` 探测做起）。

# 10. 本地 MCP 客户端（Codex 等）实跑环境适配（本文件追加，覆盖上方模板中仅适用于网页沙箱的路径假设）

1. 本会话是带本地 MCP 与 shell/文件系统工具的客户端。`EXEC_MODE=mcp_preferred` 下，凡本会话真实暴露的 Blender Lab 官方 MCP、Godot-MCP 和本地 shell/文件工具就直接真实调用；本会话能做的不要打包成 `human_bridge` 交给用户运行。但"本机安装了 MCP 插件"不等于"本会话挂载了 MCP 工具"，必须按 `CASE_PROMPT` 的 P0 做真实工具列表与连接项目核验；缺失或绑定错误项目时按 `MISSING_TOOL_POLICY=ask_user` 停下说明。
2. `<RUN_DIR>`（追踪档案目录）使用当前工作目录下的真实本地目录（如 `./runs/kamakura_interactive_trace`，在 Python 中解析为绝对路径），不要使用 `/mnt/data` 或假设可下载链接。业务工程目录仍按 `CASE_PROMPT` 中经 MCP 实测确认的 `<GODOT_ROOT>` 与 `<WORKSPACE>` 分离规则执行，防止业务文件与追踪日志混杂。
3. `src/runner.py` 与 Python 脚本通过本地真实 shell/python3 执行；非 Python 工具（两套 MCP、内置搜索等）按模板在下一次脚本调用时批量补写 `log_step`，严格按真实发生顺序。日志与 `trace.jsonl` 写入前必须用正则脱敏 `token` / `Authorization` / `Bearer` / `GODOT_MCP_TOKEN` 等凭据字段，绝不把 token 明文写进日志或聊天。
4. PIN 视觉盲测按本地客户端真实能力执行：测试本地读图/图片查看工具（以及 MCP 返回的图像内容）是否把图片真正送入你的视觉上下文，再决定 `vision_self_view`；不要仅靠 `IPython.display` 是否执行来判断。把每个画面图像进入视觉的真实通道（`user_attachment` / `tool_image_output` / 本地读图工具名）写进 `visual_inputs`。
5. 长时间本地后台进程（Cycles 渲染、非无头 Godot QA 窗口运行、FFmpeg）以独立子进程 + 结果 JSON 文件方式运行并由 `runner.py` 限时等待/轮询，避免单次 MCP 工具超时后状态不明。`script-build` 引发的 C# 程序集重载断连按有界轮询恢复，恢复失败如实记 `error`/`partial`。
````
