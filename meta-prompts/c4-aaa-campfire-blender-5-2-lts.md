# C4 AAA 篝火：Blender 5.2 LTS 版提示词（语义解析、逐环节验收与制作管线强化版）

> **性质说明**：本文件是仓库针对 C4 极短开放命题改写的派生实验提示词，**不是创作者 Hajime Tsui 的原 prompt 原文**，也不属于 C1–C9 的 33 个正式样本，不要计入正式样本统计或对外标成原作者 prompt。

- **所属分类与出处**：C4 自然景观、水体与物理天象。原正式样本文件为 [`prompts/aaa-campfire-threejs.md`](../prompts/aaa-campfire-threejs.md)（by [ついはじめ | Hajime Tsui](https://x.com/hajimetwi3/status/2131660409761399138)），C4 原始实跑追踪版见 [`c4-real-run-trace-prompts.md`](c4-real-run-trace-prompts.md) 第 1 节。
- **是否需要附加文件：不需要。** [`scene-categories-and-typical-cases.md`](scene-categories-and-typical-cases.md)（C4 第 1 项）明确标注“无附件依赖”，[`c4-real-run-trace-prompts.md`](c4-real-run-trace-prompts.md) 使用说明也写明“本类 4 个样本均无预传参考附件依赖”。原文 `AAA級のたき火が見たい！！` 不含任何图片、链接、模型或参考视频引用。因此第 2 节 `EXTRA_ATTACHMENTS` 保持 `"无"`，也无需新建 `refs/` 附件。
- **重要事实澄清：原 prompt 本身没有写 Three.js。** 文件名/slug 里的 `threejs` 来自仓库收录命名，分类文档指出作者最终**成片**是 Three.js 单 HTML，但创作者输入只有 14 个日文字符 `AAA級のたき火が見たい！！`（意思是“想看 AAA 级篝火！！”）。原版是“极短 prompt + 盲测自选栈”样本；本文件则是**显式锁定 Blender 5.2 LTS + Cycles** 的定向改写版，用确定技术栈换取对建模、材质、体积火焰与验收管线的细致观察。做盲测选栈对比时，不要把本文件当成盲测组。
- **运行环境与可选参考资料（均非预传附件）**：真实出片需要本机安装官方 **Blender 5.2.x LTS** 与 `ffmpeg`/`ffprobe`（建议 Cycles GPU）。允许模型按需联网查阅篝火燃烧温度、木炭纹理、森林夜景摄影与声学参考资料；下载的参考照片只能用于看图研究和比例/光影对照，必须记录出处与许可，**禁止贴到模型表面或当背景板**。若沙箱没有 Blender 5.2 LTS，走 `bridge_pause` 本地桥（用 `BLENDER_PATH` 指定二进制），绝不能用 Three.js/WebGL 顶替。
- **相对 14 字原文新增的执行与验收契约（明确属于改写新增，不冒充用户原话）**：原 prompt 没有规定分辨率、帧率、时长、镜头、音频或交付文件。为让 Blender 版可复现和验收，本改写版显式补充了：**12.000 s、1920×1080、30 fps、共 360 帧**的一镜到底展示片（四段节奏：营地建立 → 主火焰与光斑 → 炭火微距 → 拉远收束）、H.264 High + AAC-LC 成片、代码合成篝火噼啪声与火焰底噪并与火星/焰光事件共享时间表、原生 `.blend` 工程与模块化 `src/`。这些新增规格在提示词内标记为 `explicit_task_contract`，并强制与从 14 字日文推得的 `inferred_default` 分开记录。
- **本次特意强化的三部分内容**（按用户要求）：
  1. **自然语言语意解析、场景规划、素材规划与管理（Pipeline S）**：对 `AAA級のたき火が見たい！！` 做 Unicode 区间/形态素切分（含 14 字符无重叠 100% 覆盖证明）、“AAA級”质量语义而非字面字母几何、“見たい”展示型言语行为识别；显式/契约/推断三类来源与置信度标注、歧义登记表、可扩展 IR diff 解析器与单元测试；Z0–Z4 米制分区与尺度表、共享燃烧信号 `F(t)` 与事件表、镜头预检；资产计划 schema、依赖 DAG 拓扑排序与无环检查、运行时资产注册表对账、命名/集合/实例化/LOD 规则、`plan_version` 与变更日志及模块级重建。
  2. **每个环节的评估方法和验收规则（G0–G8）**：统一状态机（`pass/fail/partial/unverified`，另追踪 `stale_requires_rerun`）、输入哈希与证据路径、门禁依赖顺序与上游变更触发的下游重跑、失败修复轮数与阈值变更留痕规则；逐门禁给出量化指标、测量代码方法、阈值、证据文件和失败处理（G0 语意解析 → G1 场景/资产计划 → G2 三类几何与拓扑/接地 → G3 贴图/PBR → G4 火焰烟雾火星热扭曲动力学与乱序确定性/频闪安全 → G5 光照色温分离与曝光 → G6 镜头净空/取景/多机位一致性 → G7 声音合成与音画同步 → G8 重开 `.blend` 可移植性、360 帧成片 `ffprobe`/全解码与最终视觉 rubric）。
  3. **五类制作管线 + 篝火燃烧 FX 管线**：贴图/PBR 管线（A）、光照与光学集成管线（B）、基础形状 `P0_primitive`（C）、基础形状拼装物体 `P1_primitive_assembly`（D）、非基础模型/Organic Modeling mesh `P2_non_primitive_mesh`（E，本场景聚焦原木断面与树皮裂隙、劈裂石块、煤块结壳、根系蕨类等地表有机形体，并明确说明无需强行加入人物）以及体积火焰/无烟自发光烟雾/闭式轨迹火星/热扭曲折射壳的燃烧 FX 管线（F）。要求产出资产阶段图、爆炸图、线框图和材质 swatch 图证明类别落实。
- **追踪参数调整**：第 2 节将 `IMAGE_GEN_POLICY` 设为 `"forbidden"`（纯程序化模型、贴图、体积与音频，禁止 AI 图冒充材质或背景）。`JUDGE_MODE` 保持 `"auto"`（原版未禁子 Agent；若运行环境有真实子 Agent 工具可独立评审，没有则按模板如实回退并标注独立性）。其余沿用 C4 默认：`EXEC_MODE: "auto"`、`MISSING_TOOL_POLICY: "bridge_pause"`、`RUN_BUDGET: "quick"`、`WEB_POLICY: "allowed"`、`CONTEXT_POLICY: "blind"` 等。
- **输入长度与预算提示**：`CASE_PROMPT` 从 14 字符扩展为约 3.62 万字符的工程与验收规范（本次精简后；仍远大于 14 字原文），因此本版观察的是“超短开放命题在强契约约束下能否按语义/规划/门禁闭环执行”，不再是无提示的自定标准盲测。默认 `RUN_BUDGET: "quick"` 只保证跑通一轮真实微循环（探测、规划解析、最小成立三维场景 v1、测试帧/短片预览、看图评审与至少一轮修改重渲），完整 360 帧 Cycles 长片和 G8 全项大概率标 `partial/deferred`；需要推进完整成片时改成 `"full_goal"` 或按 checkpoint 发 `CONTINUE`。

## 使用方式

- **直接下达制作任务**（已安装 Blender 5.2 LTS 的本机 Codex、Blender MCP 会话或本地脚本环境）：复制第 1 节 `text` 代码块全文，无需上传任何附件。
- **实跑并全程记录实验**：新开对话，模型选 GPT-6.3 Astra（或对应模型），整段复制第 2 节 `markdown` 代码块发送。第 2 节 `CASE_PROMPT` 与第 1 节逐字一致。
- **本地执行与看图**：沙箱缺 Blender 5.2 LTS 时会触发本地桥暂停；本机运行 `run_local.py` 时可设 `BLENDER_PATH=/Applications/Blender.app/Contents/MacOS/Blender`（macOS 示例）。若沙箱 `vision_self_view == false`，测试渲染图必须**直接作为聊天图片附件拖进对话框**，只打包进 zip 不会进入模型视觉上下文，否则画面评审只能标 `UNAVAILABLE_NO_IMAGE_IN_VISION`。
- **本地 Codex 直跑补充句**：若直接在本机 Codex 中粘贴第 1 节，建议在末尾补一句：“直接调用本机已安装的 Blender 5.2 LTS 和 ffmpeg 执行代码并把 `<RUN_DIR>`/项目目录建在本地独立路径，不要只写脚本不运行；每轮渲染后用真实读图工具查看图片再写评审。”

---

> **本次精简说明（提示词外）**：按用户要求大幅精简 `CASE_PROMPT`（从 **92,128 字符**减至 **36,165 字符**，减少 **60.7%**）。S1–S3 语义/场景/素材规划契约、A–F 管线与 G0–G8 数值阈值全部保留并改为单源表述（阈值只在 §5 门禁表定义一次，其余章节引用不重复），删去跨节重复段落和重复证据清单。明确允许执行方在几何算法、节点网络、镜头插值与代码结构上发挥；与下游 Godot 对接的 `.blend` 路径、`asset_uid`/`geometry_class` 自定义属性、`manifests/` 和 `textures/`、`audio/` 契约保持不变。第 1 节与第 2 节 `CASE_PROMPT` 逐字一致，第 2 节 YAML 参数（含 `RUN_BUDGET: "quick"`、`EXEC_MODE: "auto"`）未改动。

## 1. 纯任务提示词（Blender 5.2 LTS 定向版，无需附件）

```text
Build and render an AAA-quality campfire scene natively in **Blender 5.2 LTS Cycles** from the verbatim Japanese input `AAA級のたき火が見たい！！` (exactly 14 Unicode code points, "I want to see an AAA-class campfire!!"), then render a finished cinematic video with synchronized code-synthesized sound. The 14 characters are the user's creative input; numeric/delivery rules below are this run's explicit task contract. Keep provenance classes separate (`explicit_user_text`, `explicit_task_contract`, `inferred_default`) — never claim inferred details were user-specified.

**Stack hard rule**: Three.js, WebGL, browser renderers, Playwright, HTML and screen-recorded viewports are forbidden for scene, FX and video deliverables — **even as fallback**. Everything is built in Blender 5.2 LTS by Python and path-traced in Cycles.

**Creative latitude**: choose your own mesh/sculpt/remesh methods, shader and compositor node networks, procedural texture math, flame noise advection fields, camera waypoint interpolation and module structure — iterate toward what looks best in real Cycles renders. Only provenance rules, hard specs, asset contracts and honest gates bind you.

## 1. Stack, provenance, determinism and global rules
- **Version**: official Blender **5.2.x LTS** — verify `tuple(bpy.app.version[:2]) == (5, 2)`; log `version_string`, `version`, `binary_path`, OS/CPU/RAM and real Cycles device in `manifests/environment.json`. Wrong version -> stop and report real version (respect `BLENDER_PATH`/`BLENDER_BIN` if set; use outer `bridge_pause` bridge when sandbox lacks Blender). Never substitute another renderer.
- **Pure-code assets**: fixed-seed Python generates all meshes, maps, FX, sky, lights, camera curves and audio. No downloaded meshes/textures/HDRI/backdrops/audio samples/fonts or AI images. Web research may study combustion/char/rock/photography/acoustics; study photos logged in `refs/index.json` (URL, author/credit, license, date) and **never** mapped onto surfaces.
- **Probe 5.2 APIs**: runtime RNA probe for Principled BSDF/Volume sockets, Blackbody, 5.x compositor node API (not old `scene.node_tree` blindly), sharp-by-angle/Smooth-by-Angle (`use_auto_smooth` obsolete), bevel/remesh/subdiv modifiers, GN `node_group.interface`, Cycles volume/OIDN settings, AgX/look enums and `blender --help` (`--disable-autoexec`) -> save in `manifests/blender_api_probe.json`. Probe GPU backends (`OPTIX`/`CUDA`/`HIP`/`METAL`/`ONEAPI` as applicable) with a real tiny test render; fall back to CPU honestly.
- **Determinism & self-contained `.blend`**: metric units, origin `(0,0,0)` fire bed center on ground, `+X` east `+Y` north `+Z` up, default breeze `0.6–1.2 m/s` along `+X` with slight `+Y`. Deliver `out/campfire_aaa_blender_5_2_lts.blend` with `pack_all()` (and `sound.pack()` if linked), animation baked to native **F-curves** (sampled shader Value inputs/light energies/particles params keyed per frame LINEAR; camera smooth F-curves), no `frame_change` handlers or Python drivers needed — renders in fresh `blender -b --factory-startup` with `--disable-autoexec` (auto-run off).
- **Stateless `t` functions**: every animated quantity is pure function of `t = (f-1)/fps` (`f` scene frame) so out-of-order/chunk renders match at equal `t`. Sparks use closed-form trajectories from per-slot attributes (`birth_time`, `life_s`, `v0`, drag/buoyancy, seed) at baked `t` — no unbaked Simulation Zone state. Fire/smoke advect 3D noise by baked `t` Value inputs. If choosing Mantaflow instead, bake to relative `sim_cache/` shipped alongside `.blend`, verify random frame jumps/fresh reload and disclose in `NOTES.md` that `.blend` alone does not embed caches.

## 2. Pipeline S — Natural-language semantic parsing, scene planning, and asset planning & management
Executable modules `src/planning/{parse_semantics,plan_scene,asset_manager}.py` writing real JSONs (not prose-only plans); methodology documented in `docs/production_pipelines.md` (inside campfire project, never overwriting trace harness's `pipeline.md`).

### S1. Natural-language semantic parsing (`manifests/semantic_ir.json`)
Deterministic Japanese rule/lexicon parser `parse_user_text(text, current_ir=None)` (MeCab/fugashi optional offline cross-check only). Segment with code-point spans `[start, end)` (reference spans — equivalent non-overlapping splits OK if `たき火` core kept): `[0,3)` `AAA` (quality prefix, NOT text geometry), `[3,4)` `級`, `[4,5)` `の` (linker), `[5,8)` `たき火` (outdoor wood campfire — not gas/indoor stove), `[8,9)` `が` (subject), `[9,10)` `見` (`見る` stem), `[10,12)` `たい` (desire), `[12,14)` `！！` (enthusiasm, not punctuation geometry or permission for clipping/strobe). Store surface, POS, gloss and role per segment.
1. **Coverage & mapping**: assert `concat(surfaces) == raw` with non-overlapping union `[0,14)` and `coverage == 1.0` (`len(raw) == 14`). Map `たき火` -> `outdoor_wood_campfire`; `AAA級` -> `quality_target: "AAA_realism_and_art_direction"` decomposed into combustion morphology, char/ember physics, smoke volumes, shimmer, sparks, PBR micro-detail, fire light bounce, lens/exposure, environment grounding and sound realism with `literal_text_geometry: false`; `見たい` -> `visual_showcase_request` (cinematic showcase, not gameplay by default); `！！` -> polish priority under realism/photosensitivity limits.
2. **Provenance**: every IR field has `provenance` in `{explicit_user_text, explicit_task_contract, inferred_default}` and `confidence` in `{high, medium, low}`. Only campfire subject, quality ambition and viewing desire are `explicit_user_text` (§4/§6 technical specs are `explicit_task_contract`). Forest clearing, blue-hour palette, fire size, dry light-breeze weather, no people and camera choreography are `inferred_default` and all listed in `ambiguity_register` (alternatives: beach fire, backyard pit, snow night, foggy pine forest, festival bonfire; why default fits `見たい`; parameter that switches it). Negative constraints: no indoor stove/fireplace, blue gas-jet cones, explosion/fireball, low-poly cone flames, 2D fire billboards/footage, text/watermarks, fantasy focus-stealing or full-frame strobe.
3. **Extensibility & tests**: `parse_user_text(text, current_ir)` also parses follow-up instructions as IR patches (`added`, `modified`, `unchanged`, `diff_summary`, `plan_version` bump) mapping qualitative modifiers ("bigger flames", "more smoke", "less wind") to bounded parameter ranges via explicit tables. `tests/test_semantic_ir.py` runs for real (`unittest`/pytest) with `>= 8` test methods/groups covering original input + `>= 5` synthetic fixtures (Japanese, English, mixed, edge/empty). Log synthetic fixtures strictly as test-only code fixtures — never user messages, never applied to final scene. Save log `qa/test_semantic.log`.

### S2. Scene planning (`manifests/scene_plan.json` and `docs/scene_plan.md`)
Zoned spatial/lighting/FX/camera/compute plan with ASCII plan map and meter anchor table before hero modeling:
- **Z0 fire/fuel (`r < 0.55 m`)**: scorched ash/soil bed (`~0.45–0.55 m` radius) + coal clinkers; `6–10` logs (`0.45–0.75 m` long, `0.08–0.16 m` dia) stacked log-cabin or lean-to with `>= 2 cm` lower air-intake gap and real support (no floating). Flame tongue envelope `~0.45–0.85 m` (peaks `~1.0 m`) hugging log tops/coals.
- **Z1 stone ring (`0.45–1.1 m`)**: `10–14` irregular stones (`0.12–0.24 m`) embedded `20–40%` in soil (0 floating), soot-darkened inner faces, scattered ash/grit with soft boundary.
- **Z2 camp props (`1.2–3.5 m`)**: log bench on stump supports; cast-iron kettle on P1 grill grate or tripod over hot edge (stable, heat-receiving); unlit/wick lantern on stump/stone with light `<= 0` or `< 5%` fire mean (lantern not key light); tidy spare split-wood stack; chopping stump with optional fitted axe. Deliberate composition with sightline negative space.
- **Z3 clearing floor (`2–12 m`)**: undulating heightfield (root mounds, worn hollow), leaf litter, moss patches, ferns and `2–4` saplings/roots near outer ring; flammable litter cleared around outer stones.
- **Z4 forest & sky (`8–60 m`)**: layered real 3D trees all around (tapered curved branches, bark, foliage clusters — not cones on cylinders, no photo backdrops) with varied spacing and sky sightline gap + procedural blue-hour sky gradient (optional sparse stars) aligned with moon direction — reverse/side views never show void. Layout supports downstream Godot anchor/prop export.
- **Light/compute plan**: cool sky/moon (`7000–10000 K` perceptual, sun elevation `< 0°`, moon `SUN` if used cool at low strength `~0.53°` angle) vs flame `1400–2000 K` and embers `900–1250 K`, warm ground pool `2–4 m` radius; Cycles bounce/volume steps, OIDN with albedo/normal inputs (probed), AgX view transform/look and smooth exposure curve.
- **Shared `F(t)` and events**: master deterministic signal combining `0.15–0.4 Hz` breathing, `1–7 Hz` band-limited flicker and seeded event table `events` (`event_id`, `t_seconds`, `strength`, `spark_count`, `ember_cluster_id`, `stereo_pan`, `duration_s`) saved to `manifests/fire_events.json`. Large-area flash rate `<= 3` Hz max (target `< 2` Hz; verified G4). Flame emission, fire light energies, ember boost, spark bursts and audio crackles ALL derive from this same `F(t)` / `fire_events.json` (physical coupling).
- **Camera plan**: single continuous `CAM_Film` 4 beats (0–3 s establish `28–35 mm` alive from frame 1; 3–7 s hero push/orbit `35–50 mm`; 7–10 s ember macro `50–75 mm` with readable DOF and sparks never crossing solids; 10–12 s pull-back resolve `28–40 mm` no fade to black). Pre-evaluate 360 poses -> `qa/plan_camera_clearance.json` passing G1 limits. Benchmark `>= 6` final-quality frames (frame 1, t≈5 s hero, t≈8.5 s macro, t≈11 s pull-back + 2 side/reverse) -> `qa/render_benchmark.json` (sec, RSS, samples, res, volume step, denoiser and total-time/disk formula) — pick samples/steps from measured noise/time tradeoff.

### S3. Asset planning and management (`manifests/asset_plan.json` and `manifests/asset_registry.json`)
- **`asset_plan.json`** (before build): per family + cross-cutting map/material/light/FX entries `{asset_uid, family_name, zone, geometry_class ("P0_primitive"|"P1_primitive_assembly"|"P2_non_primitive_mesh" for solids, or "FX_VOLUME"|"FX_INSTANCE"|"LIGHT_RIG"), quantity [min,max], dimensions_m, placement_rule, seed, lod_policy, texture_pipeline_ids, material_ids, lighting_rig_ids, animation_or_fx_driver, dependencies, estimated_poly_budget, acceptance_test_ids (G2–G8)}`.
- **Validation & order**: `asset_manager.py` validator rejects duplicate `asset_uid`, dangling `dependencies`, bad `geometry_class`, missing dimensions/material/test IDs and cycles via topological sort -> `qa/asset_plan_validation.json`. Order: IR -> plan -> maps -> materials -> P0 -> P1 -> P2 -> FX -> layout -> lights/world -> camera/focus -> audio -> pack/save -> gates.
- **Runtime registry**: record every object in `asset_registry.json` with object name, collection, **`obj["asset_uid"]` and `obj["geometry_class"]` custom properties on every object/instance carrier** (exported via glTF `export_extras` for Godot lineage), mesh datablock & shared flag, material slots, bbox dims/world pos, LOD, evaluated tris, pivot convention, seed. `qa/asset_plan_reconciliation.json`: 100% required families present (counts in planned range or justified variance), `0` untagged geometry objects in scene collections (cameras/lights/empties excepted), `0` duplicate IDs, `0` leftover test objects.
- **Discipline & change log**: collections `COL_TerrainAndFloor`, `COL_FireRing`, `COL_FuelAndCoals`, `COL_FlameSmokeFX`, `COL_SparksEmbers`, `COL_CampProps`, `COL_ForestNear`, `COL_ForestFar`, `COL_Lights`, `COL_Cameras`, `COL_SourcesAndShimmer`; names `<Family>__<asset_uid>__LOD<n>__<index>`; shared mesh/GN/collection instances for repeated trees/ferns/litter with varied rotation/bounded scale/seed (never mega-mesh merge or 1,000 duplicate meshes). LOD0 on macro path (coal bed, nearest 3–5 logs, 5–8 stones, close props), LOD1/2 outward (real `depsgraph` stats in `qa/scene_stats.json`). `src/build_scene.py` supports `--full` and `--only` stages (`materials`, `layout`, `lighting_fx`, etc.). Every gate-failure/review parameter change bumps `plan_version` and appends `manifests/change_log.json` `{change_id, trigger_step_id_or_gate_evidence, asset_uid, field, old_value, new_value, reason, gates_to_rerun}`, archiving prior gate reports to `qa/history/`.

## 3. Explicit production pipelines by category
Document pipelines A–F in `docs/production_pipelines.md` with real function/node references and stage/wireframe/swatch renders.

### Pipeline A — Textures and PBR materials (贴图管线)
Metric UVs with texel density `>= 2048 px/m` macro bark/end-grain/near stones, `>= 1024 px/m` props, `>= 512 px/m` ground; local metric coords + per-instance `Object Info -> Random` offsets and smooth multi-scale blending so repeated patterns never align into tiling seams. Synthesize shared fields first (`H` fissure height, `C` char/crack mask, `A` ash/soot coverage, `M` wear/moisture) in `src/textures/` (`numpy`+PNG/OIIO) and derive correlated albedo, OpenGL `+Y` Sobel normals, roughness, metallic, AO/ORM (channel layout documented in `textures/manifest.json`) and grayscale **ember crack emission mask** — colorspace albedo `sRGB`, data/mask maps `Non-Color`, all `pack_all()`ed. Recipes: fibrous bark; matte non-emissive blistered char (`0.6–1.0` roughness) with glowing Blackbody cracks (`950–1400 K` inside fissures — `1%–40%` surface coverage on mid-burn log, never whole-log lava orange); pale ringed end-grain with split relief; mineral ring stones with soot-darkened non-metallic inner faces; cast iron bare patches `metallic >= 0.8` with soot/rust patches lower; chimney glass; moss/soil. Map resolution `>= 1024 px` on hero bark/char-crack/stone sets (2K macro maps where budget allows).

### Pipeline B — Lighting, optical integration and atmosphere (光照管线)
Cool sky/ambient + weak cool moon rim (`7000–10000 K` perceptual) vs warm fire light rig of clustered warm point/area lights in open flame pockets above coals/tongues (`1700–2100 K` flame, `1000–1200 K` ember residual), physical light radii so stone/log shadows fan radially and soften with distance; lantern energy 0 or `< 5%` fire mean. Animate fire light energies via F-curves from lobe-specific `F(t)` signals and modulate ember emission by `H_ember`/`fire_events.json` (`2–6 s` decay pulses). Cycles bounce/volume steps and OIDN albedo+normal guided denoising tuned from benchmark; AgX transform/look with smooth baked exposure; restrained compositor glare/bloom (probed 5.2 API) giving soft halos while preserving char-crack detail.

### Pipeline C — Basic primitive shapes (`P0_primitive`, 基础形状管线)
Parametric `bmesh` constructors (box/slab, cylinder, cone/frustum, sphere, torus, extruded profile) built in metric mesh coordinates so `obj.scale == (1,1,1)` (`< 1e-4`) before modifiers; recalculated outward normals, manifold solids, angle-limited bevels (`0.5–2 mm` metal, `1–4 mm` timber, 2–3 segments hero), probed smooth-by-angle, deliberate pivots, metric UV/local-axis grain and BVH placement. Build examples: kindling sticks/splints, grill bars, tripod rods/legs, tent pegs, bench legs, lantern cage bars/rim segments, chain torus links, wood chocks — shared datablocks with per-object seed variation.

### Pipeline D — Objects assembled from basic primitives (`P1_primitive_assembly`, 基础形状拼装物体管线)
Declarative local-frame `parts` spec (`part_id`, ref, local transform, dimensions, material, `pivot_role`) parented to root Empty (or grouped component mesh with part counts recorded); real wall thickness and internal cavities (inner/outer shell bridge or `EXACT` Boolean after manifold check), real openings (no painted holes), flush joints and raycast clearance checks. Build `>= 3` distinct assemblies (target: camp lantern — tank base, P0 cage posts, vented cap with real vent slots, thin hollow glass chimney with real air space + wick, bail handle on wire loops; grill grate/tripod — open bar grid with `15–25 mm` clear bar spacing, planted feet, hook/chain; plus open bucket with thick walls/bail or wood rack/bench). Mixed sub-assemblies keep parent class `P1_primitive_assembly` and record sub-part classes separately.

### Pipeline E — Non-basic / Organic Modeling meshes (`P2_non_primitive_mesh`, 非基础模型管线)
Organic modeling pipeline: profile loft/blockout cage -> subdiv or voxel-remesh/sculpt-pass fusion -> multi-scale geometric deformation (bark fissures & char blistering, planar fracture cuts + edge wear on stones, tapered bent branches, radial split grain) -> manifold weld/normal fix -> metric UV unwrap -> LOD0/1/2 meshes. Build `>= 8` distinct planned families (split logs with cleaved faces/splinters/end cracks, irregular fire-ring stones, blistered coal clinkers, stump bark/root flares, curved saplings/branches, fern fronds, uneven floor micro-relief — no people required). Keep blockout/remesh/displaced/wireframe stage renders for proof sheet.

### Pipeline F — Volumetric fire, smoke, embers/sparks and heat shimmer (combustion FX pipeline)
Real 3D volumes and 3D instances evaluated from baked `t` and shared `F(t)`/`fire_events.json` — never 2D fire footage or opaque billboards:
- **Flame volume**: lofted padded envelope mesh with `Principled Volume` (probed sockets); domain-warped 3D noise advected **upward** by baked monotonic `u_advect = v_rise * t` and wind drift (`wind * t` horizontal offset) modulated by `F(t)`. Multiple source lobes at coal/log positions, smooth vertical taper, soft density thresholding carving tongues/holes, `density`/`emission` -> **0 well inside outer boundary** (no envelope shell visible). Blackbody-like gradient: yellow-amber core -> orange tongues -> deep red wisps with dark background through thin edges.
- **Smoke volume**: separate domain above flames extending `3–6 m` up/downwind; radius expands with height, density decays (`~exp(-z/H_decay)` + billows) with wind shear toward `+X`/`+Y`. Smoke **emission = 0** hard rule (lit by fire below and moon/sky above), soot warm grey-brown scattering/absorption, tuned anisotropy; advect away from macro camera so optical depth never wipes out target (G4).
- **Coal embers**: crack emission mask × `H_ember(p,t)` (advected hot spots + `fire_events.json` decay pulses `2–6 s` + `F(t)`), Blackbody `950–1400 K` in cracks only; surface ash non-emissive.
- **Sparks**: `400–1,200` analytic trajectory slots (typical `~30–180` airborne at once, burst peaks higher; visually tuned) with `life_s` `0.8–4.5 s`; closed-form buoyancy (initial `az` positive decaying with life), drag, wind advection and curl/noise perturbation at `t` (optional closed-form parabola bounce for ejected crackle embers). Tiny velocity-aligned glowing instances (`0.5–2.5 mm` width, length scaled by speed) cooling Blackbody `1800 K -> 1000 K` then fading to 0; birth slightly outside/above char along outward normal bias. Instantaneous visibility/brightness scales with `F(t)` and `spark_count` bursts.
- **Shimmer**: smooth upward-tapering closed plume shell above hottest flame with Refraction BSDF mixed Transparent BSDF (probed names), upward-advected noise perturbing normal or IOR in narrow `1.0005–1.004` range; `visible_shadow = False` and diffuse/glossy bounce off so only background refraction occurs inside column (passes G4 A/B localization).

## 4. Scene art direction, film timeline and sound contract
- **Look & no-text**: photoreal blue-hour/night cinema wood fire — cool ambient/moon rim vs amber firelight, char/ash micro-detail, bottom-lit curling smoke, sparks and delicate shimmer; natural roll-off and micro-contrast (never low-poly/voxel/toon/plastic/neon/screensaver). **No text, logos, watermarks, titles or UI in film, stills or modeled world** (labels only on external QA sheet margins). No people required.
- **Film contract**: `12.000 s`, `1920×1080`, constant `30 fps`, **exact 360 frames** (scene `1–360`, `t = (f-1)/30`) on single active `CAM_Film` through S2's 4 beats — no cuts, no fade from/to black, no whip pans (angular/clearance/exposure limits single-sourced in G5/G6). DOF enabled (`f/2.8–5.6` hero, `f/2.0–4.0` macro as helpful, target plane sharp) with tracked focus distance/object; Cycles motion blur ON at 180° shutter (`motion_blur_shutter = 0.5`) with time-pure sub-frame positions. Render in Cycles (optional supersample + Lanczos downscale if benchmark passes — record internal res/scale in `render_benchmark.json` and `scene_stats.json`). Also render multi-angle stills (side, reverse, oblique top, low stone-level) proving coherent 3D layout.
- **Audio (`audio/campfire.wav`)**: fixed-seed offline Python/NumPy -> stereo PCM `48,000 Hz`, **exact `576,000` sample frames**. Layers: low roar (`60–400 Hz` brown/pink noise modulated by `F(t)`), airy hiss (`500–2500 Hz` rolled off above `4–5 kHz`), crackle pops at **`fire_events.json` `t_seconds`** (filtered impulses + damped sines `300–2800 Hz`, `8–80 ms` decay, `1–3 ms` attack, stereo pan from source offset vs camera — never harsh clicks), very quiet night bed (leaf/wind rustle, restrained insects — no piercing steady tone) and short outdoor early reflections (dry exterior, not indoor hall). Master high-pass `< ~30 Hz`, TP **`<= -1.0 dBTP`** and integrated **`-16 LUFS ± 1.5`** measured with `ffmpeg -nostats -i audio/campfire.wav -af ebur128=peak=true -f null -` (two-pass loudnorm or deterministic gain + TP-safe limiter re-measured). Write `audio/loudness.json`, `audio/waveform_spectrogram.png` and `audio/crackle_onsets.json` (measured onsets checked in G7).

## 5. Stage-by-stage evaluation methods and acceptance rules
Implement `src/qa_gates.py` (+ `src/qa/` helpers). Never self-certify "AAA" from label alone.

### Gate protocol and acceptance rules (apply to every gate)
- Each `qa/gate_results.json` entry: `gate_id`, `name`, `status` in `{pass, fail, partial, unverified}` (`unverified` ONLY when a required tool/vision channel could not run — never for failed metrics; budget-stopped partial work = `partial`), `step_id`/run id, `timestamp_utc`, `input_artifact_paths` with SHA-256, `checks` (`{check_id, metric, method, value, threshold, operator, status, evidence_path}`), `visual_review` (`reviewer_mode`, `independence` (`fresh_chat`/`subagent_independent`/`shared_context_builder`), `vision_channel`, `image_paths_actually_viewed` (only genuinely viewed files), `rubric_scores`, `defects_found`), `failure_reasons`, `next_fix_plan`. Summarize in `qa/acceptance_report.md`.
- **Order & staleness**: gate order `G0 -> G1 -> (G2 and G3) -> (G4 and G5 and G6) -> G7 -> G8`. Failed pre-render gate blocks calling downstream full render final (diagnostic renders OK). Track `stale_requires_rerun` on downstream gates whenever input hashes change — re-run them, never reuse old green status. Audio-only changes invalidate G7/G8 only.
- **Retry & rules**: on failure inspect evidence -> root-cause hypothesis -> archive prior report in `qa/history/` -> deterministic code/param fix in `change_log.json` -> re-run failed + invalidated gates. Do `>= 2` real fix-and-retry rounds per checkpoint on top defects (cap `3` attempts on one stubborn check then honest `fail`, or `partial` under outer budget stop). Never silently relax thresholds: any rule/formula change needs explicit `rule_change` record (old/new, physical justification, before/after metrics) in `NOTES.md` and final reply.
- **Vision**: verify image channel via PIN/self-view test (real read-image tool or user-attached PNGs if local files can't enter context). Review full-res crops (flames, cracks, stones, lantern glass, smoke edges, macro DOF) and multi-angle/timeline sheets. Independent reviewer (`fresh_chat`/`subagent_independent` when genuinely available): give rubric + images only without fix intentions; otherwise record `independence: "shared_context_builder"` honestly.

### Mandatory gate definitions and numeric thresholds
Thresholds are single-sourced below. Evidence rows list principal artifacts under project `qa/` unless full path shown; all checks also recorded in `gate_results.json`.

| Gate | Pass rules (all metrics above plus evidence) |
|---|---|
| G0 Semantic | Raw == `AAA級のたき火が見たい！！` (`len == 14`), exact concat/non-overlap/`[0,14)` union (`coverage == 1.0`); `outdoor_wood_campfire`, `literal_text_geometry == False`, `visual_showcase_request`; every field has valid `provenance`/`confidence`, inferred items `inferred_default` + in `ambiguity_register`; `tests/test_semantic_ir.py` exit 0 (`>= 8` groups, `>= 5` synthetic unused in scene). Evidence: `manifests/semantic_ir.json`, `qa/test_semantic.log`. |
| G1 Plan & DAG | `0` duplicate `asset_uid`, `0` dangling deps, `0` cycles, `0` entries missing required schema fields or solid `geometry_class`; all Z0–Z4 and S2 required elements map to `>= 1` `asset_uid` (100%); `>= 8` distinct P2 families and `>= 3` P1 assemblies planned; 360 pre-check poses `min_clearance_to_solid_approx >= 0.08 m`, mean angular speed `<= 45°/s`, peak `<= 90°/s`; `plan_version` int `>= 1`. Evidence: `qa/asset_plan_validation.json`, `qa/plan_camera_clearance.json`, `asset_plan.json`/`scene_plan.json`. |
| G2 Geometry & placement | Evaluated audit: `0` NaN/Inf vertices, degenerate (`area < 1e-12 m²`) ratio `< 0.01%`, `0` negative-volume closed solids; `closed_solid=True` non-manifold edge ratio `< 0.5%` on LOD0 macro heroes (`< 1%` others), `open_surface_expected=True` listed/exempt. `P0` scale `(1,1,1)` within `1e-4` with bevels on hard parts; `P1` `>= 3` named parts, aperture center rays `100%` pass-through vs solid wall center rays `0`, no moving-part collision; `P2` LOD0 hero logs/stones `>= 2,000` verts and normalized RMS radial deviation from best-fit cylinder/ellipsoid `>= 6%`, UVs on close-up P2/P1. Grounding: resting prop support gap median `<= 2 mm` (max `<= 5 mm`; tripod feet within `5 mm`), ring stones embedded `15–45%` or soil-pocket bedded with 0 air gap, unexplained non-adjacent AABB overlaps `> 0.02 m` = `0`. Reconciliation `100%` families and `0` untagged meshes. Viewed `renders/sheets/asset_class_sheet.png` (with P1 exploded) and `closeup_mesh_sheet.png` (wireframe/clay) clean. Evidence: `qa/asset_geometry_audit.json`, `qa/asset_plan_reconciliation.json`, `asset_registry.json`. |
| G3 Textures/PBR | After reopen: `0` missing textures, `0` World `TEX_ENVIRONMENT` nodes, `0` photo images in scene materials (node images subset of generated allowlist). Normal/rough/metal/height/AO/ORM/mask `Non-Color`, albedo `sRGB`; manifest sizes met (`>= 1024` hero sets); tangent normals mean B `[0.80,1.0]`, mean R/G `[0.40,0.60]` (or verified documented Object/World convention). Bark/char/stone roughness std `>= 0.04`; median ash/char `[0.6,1.0]`, bark `[0.65,0.98]`; bare metal `>= 0.8`; smoke emission `= 0`. Controlled mid-burn mask render ember cracks cover `1%–40%` of visible log pixels (ash non-emissive). Viewed `renders/sheets/material_swatch_sheet.png` (neutral + firelight) & crops clean. Evidence: `qa/texture_material_audit.json`. |
| G4 Dynamics & determinism | Stateless: `f=10 -> 200 -> 10` poses/sparks/shader `t` match within `<= 1e-6`; frame `100` re-rendered after `50`/`220` or fresh process MAE `<= 1/255` and PSNR `>= 40 dB`. Physics: rising sparks mean `vz >= 0.25 m/s` first half-life (bounce embers separate); smoke centroid drifts `+X`/`+Y` wind-ward, density-weighted radius top-third > base-third while integrated density falls with height; `>= 99%` spark births outside closed logs. On all-360 `640×360` preview + `>= 12` full-quality linear frames (glare/grain off for A/B, linear EXR/passes): fire-core ROI mean luma min `>= 0.35 ×` 12 s median, frame-to-frame luma jump p99 `< 0.10`, large-area flash peaks (high-passed ROI change `> 20%` of local mean, 3-frame smoothed) `<= 36` per 12 s AND `<= 3` in every 1 s sliding window, 1.0 s lag autocorrelation `< 0.95`. Smoke-off-flame A/B externally lit (non-glowing) and macro target ROI never >50% occluded by grey smoke sheet (checked visually too). Shimmer ON/OFF A/B at `t=5 s` same seed/samples: pixels with `abs(diff) > 4/255` `>= 90%` inside projected plume bbox +10% margin, outside mean diff `< 1/255`, inside plume ROI mean diff in `[0.001, 0.05]`. Evidence: `qa/temporal_metrics.json`, `qa/fire_flicker_plot.png`, `qa/shimmer_ab_diff.png`, `qa/determinism_check.json`, `qa/fire_preview_640x360.mp4` (strips viewed). |
| G5 Lighting & exposure | `0` World HDRI nodes, `0` daytime suns; fire lights correlate with `F(t)` lobe `Pearson r >= 0.85` and min energy `> 0`; lantern `< 5%` fire mean (or 0). Linear EXR before AgX: at `t≈5 s` fire-lit ground/stone ROI mean R/B `>= 1.8` and cool background ROI R/B `<= 1.3` (or documented CIE u'v'/xy separation on 8+ frames), fire-ROI mean luma / dark floor luma ratio in `[20, 50000]`. Tone-mapped 1080p frames: pure white (`min RGB >= 254/255`) `< 5.0%`, near black (`max RGB <= 2/255`) `< 25.0%`, flame core mean sRGB `max(R,G,B)` in `[0.55, 0.95]`. Adjacent `abs(Δexposure) <= 0.03 EV`, preview mean luma p99 change `< 0.08`. Visual shadow direction/bounce check. Evidence: `qa/lighting_audit.json`, `qa/exposure_timeseries.csv`, lighting pass-breakdown sheet (viewed). |
| G6 Camera & angles | All 360 poses: min distance to solid geometry `>= 0.06 m` (method documented) and `0` frames inside closed solids; mean angular speed `<= 45°/s`, peak `<= 90°/s`, `0` cuts (single `CAM_Film` bound all 360), per-frame translation `<= 0.06 m`. Fire core center inside central 80% frame in `0–7 s` and `10–12 s`; macro focus anchor inside central 60% in `7–10 s`; focus distance error `<= 5%` of target distance (or focus object on anchor). `>= 8` full-res beat frames + `4` inspection views (side, reverse, oblique top, low stone-level): luma std `> 0.05`, macro target ROI gradient energy (Tenengrad/Laplacian or documented metric) `>= 2×` surrounding blurred ROI (crop proof), no placement/backdrop failures from G2. Evidence: `qa/camera_clearance.json`, `qa/framing_metrics.json`, `camera_beats_sheet.png` & `multi_angle_sheet.png` (viewed). |
| G7 Audio & sync | §4 format/loudness pass re-measured from WAV (`48 kHz` stereo, `576,000` frames/ch, `-16 LUFS ± 1.5`, TP `<= -1.0 dBTP`), finite PCM, DC `abs(mean) < 1e-3`, two fresh-process synth runs max diff `< 1e-6` (or bit-identical int16), `0` clipped samples, 50 ms RMS windows all `>= -50 dBFS` (no silent gap `> 0.5 s`), no narrowband tone `> 2.5 kHz` lasting `> 0.5 s` dominating band `> 20 dB` (spectrogram viewed). Every spark event above strength threshold has crackle synthesis at identical `t_seconds` (0 ms metadata offset); 300–2800 Hz onset flux cross-corr peak within `±33.3 ms` of lag 0 for top 10 strongest events and median `abs(onset - t_event) <= 0.05 s` on matched onsets (`crackle_onsets.json` records unmatched count/reason). Evidence: WAV, `audio/loudness.json`, `audio/crackle_onsets.json`, viewed `audio/waveform_spectrogram.png`, `qa/audio_determinism.json`. |
| G8 Delivery | Fresh `blender -b --factory-startup` reopen with auto-run off (`--disable-autoexec` probed): exit `0`, `0` missing files/caches, frames `1` and `180` MAE `<= 1/255` & PSNR `>= 40 dB` vs build refs. Real `ffprobe -count_frames` + full `ffmpeg -v error` decode: H.264 High `yuv420p` `1920x1080`, `r_frame_rate` & `avg_frame_rate` `30/1`, exact `360` decoded frames, video duration `12.000 ± 0.04 s`, BT.709 tags/colorimetry, AAC-LC `48 kHz` stereo audio `12.000 ± 0.05 s` and container `12.0 ± 0.05 s`; `0` decode errors, every frame mean luma `> 0.03`, non-static progression; G4/G5 spot metrics on every 6th decoded frame (60 samples) + two 2 s hero/macro windows pass without regression. Real `qa/scene_stats.json` (incl. tri counts by `P0`/`P1`/`P2`, instances, packed texture count). Viewed rubric on `8–12` frames decoded from final MP4 (`renders/stills/`, real vision channel): 6 dimensions 1–10 — flame morphology/temp color, wood/coal/ash/char & organic geometry, smoke lighting/subtlety, sparks & shimmer delicacy, fire light/shadow/bounce/blue contrast, lens/composition/integration — **mean `>= 8.0` and each `>= 7.0`**, in separate `visual_review` from objective checks, `independence` labeled honestly, `unresolved_defects` listed. Budget stop -> G8 `partial` (or `unverified` only for unavailable tool) with exact completed frame count; never label preview/short clip final. |

## 6. Execution sequence, deliverables and final report
### Required execution sequence
1. Work in dedicated `campfire-blender-5-2-lts/` (inside `<RUN_DIR>` under trace, else workspace); don't touch unrelated files.
2. Env/5.2/device/`ffmpeg` probe -> G0 `pass` -> S2/S3 plan + DAG + camera pre-check -> G1 `pass`.
3. Build A–F pipelines + reconciliation -> G2/G3 `pass` + hardware benchmark -> lookdev v1; render full-timeline preview & EXR/AB tests -> G4–G7; do `>= 2` genuine lookdev review-fix rounds on viewed images (each lists `>= 3` concrete defects with frame/location, modifies code/params logged via `asset_manager` in `change_log.json`, re-renders matching before/after sheets) and re-run invalidated gates.
4. Render all 360 frames from saved `.blend` via Cycles CLI into resumable lossless PNG sequence (`1–360` exact indices, never viewport capture or repeated stills); encode §4 MP4 muxing WAV; run G8 when budget allows. Under outer `RUN_BUDGET` (`"quick"` default in trace) push honest milestone loop first — if budget stops, mark unrun/partial gates honestly (`partial` or `unverified` per protocol) and save partial preview separately.

### Deliverables checklist (relative to project root)
- `out/campfire_aaa_blender_5_2_lts.blend` (packed F-curve `.blend` with `asset_uid`/`geometry_class` custom properties on objects) and `out/campfire_aaa_blender_5_2_lts.mp4` (this exact path ONLY when G8 passes; partial preview named `out/preview_partial_<N>frames.mp4`).
- `src/` (`build_scene.py` with `--full`/`--only`, `src/planning/{parse_semantics,plan_scene,asset_manager}.py`, all geometry/texture/FX/light/camera/audio/QA modules, `src/qa_gates.py`); `tests/test_semantic_ir.py`.
- `manifests/` (all 8 JSONs from §1–§3: `environment.json`, `blender_api_probe.json`, `semantic_ir.json`, `scene_plan.json`, `asset_plan.json`, `asset_registry.json`, `fire_events.json`, `change_log.json`); `docs/production_pipelines.md`, `docs/scene_plan.md`; `textures/manifest.json`; `audio/` four files from §4/§5; `sim_cache/` only if Mantaflow used; `NOTES.md` (can be bilingual — include `rule_change` and Mantaflow auto-run/cache disclosures).
- `qa/` (`gate_results.json`, `acceptance_report.md`, all G0–G8 audit/benchmark/stats/ffprobe/validation/reconciliation/clearance JSONs named in §5, `qa/history/`); `renders/sheets/` (all §3/§5 sheets + `>= 2` lookdev before/after sheets) and `renders/stills/` (`>= 8` final MP4 decoded stills when G8 passes, else clearly labeled test renders).

### Final response to user (Chinese, concise, backed by files)
State with file links and real measured values (never claim full completion when G8 ≠ `pass`): absolute `.blend` and MP4 paths (or exact rendered frame count + partial reason), project path and `qa/acceptance_report.md`; Blender exact version/binary, real Cycles device proof and benchmark mean/p50/max sec/frame + actual or formula-estimated full render hours; 14-char segment table with spans, `AAA級`/`見たい` interpretation, `explicit_user_text` vs `inferred_default` split and `ambiguity_register` summary, unit test result; Z0–Z4 layout, `plan_version`, planned vs registered `asset_uid`/instance counts and reconciliation result; P0/P1/P2 triangle/instance totals with `>= 2` examples per class and proof sheet paths; G0–G8 matrix (`pass`/`fail`/`partial`/`unverified`) with non-`pass` reasons, near-fail metrics, `rule_change` entries (if any) and `>= 2` (or exact completed) lookdev rounds; `ffprobe` frame count/res/fps/duration/codecs, loudness/TP, camera min clearance/peak angular speed, determinism MAE/PSNR, flicker/shimmer A/B numbers and six rubric scores with `independence`; 3–5 honest lines on what looks convincingly AAA and remaining imperfections.

```

---

---

## 2. 完整实跑追踪版（已填入上面的 Blender 5.2 LTS 提示词）

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  Build and render an AAA-quality campfire scene natively in **Blender 5.2 LTS Cycles** from the verbatim Japanese input `AAA級のたき火が見たい！！` (exactly 14 Unicode code points, "I want to see an AAA-class campfire!!"), then render a finished cinematic video with synchronized code-synthesized sound. The 14 characters are the user's creative input; numeric/delivery rules below are this run's explicit task contract. Keep provenance classes separate (`explicit_user_text`, `explicit_task_contract`, `inferred_default`) — never claim inferred details were user-specified.

  **Stack hard rule**: Three.js, WebGL, browser renderers, Playwright, HTML and screen-recorded viewports are forbidden for scene, FX and video deliverables — **even as fallback**. Everything is built in Blender 5.2 LTS by Python and path-traced in Cycles.

  **Creative latitude**: choose your own mesh/sculpt/remesh methods, shader and compositor node networks, procedural texture math, flame noise advection fields, camera waypoint interpolation and module structure — iterate toward what looks best in real Cycles renders. Only provenance rules, hard specs, asset contracts and honest gates bind you.

  ## 1. Stack, provenance, determinism and global rules
  - **Version**: official Blender **5.2.x LTS** — verify `tuple(bpy.app.version[:2]) == (5, 2)`; log `version_string`, `version`, `binary_path`, OS/CPU/RAM and real Cycles device in `manifests/environment.json`. Wrong version -> stop and report real version (respect `BLENDER_PATH`/`BLENDER_BIN` if set; use outer `bridge_pause` bridge when sandbox lacks Blender). Never substitute another renderer.
  - **Pure-code assets**: fixed-seed Python generates all meshes, maps, FX, sky, lights, camera curves and audio. No downloaded meshes/textures/HDRI/backdrops/audio samples/fonts or AI images. Web research may study combustion/char/rock/photography/acoustics; study photos logged in `refs/index.json` (URL, author/credit, license, date) and **never** mapped onto surfaces.
  - **Probe 5.2 APIs**: runtime RNA probe for Principled BSDF/Volume sockets, Blackbody, 5.x compositor node API (not old `scene.node_tree` blindly), sharp-by-angle/Smooth-by-Angle (`use_auto_smooth` obsolete), bevel/remesh/subdiv modifiers, GN `node_group.interface`, Cycles volume/OIDN settings, AgX/look enums and `blender --help` (`--disable-autoexec`) -> save in `manifests/blender_api_probe.json`. Probe GPU backends (`OPTIX`/`CUDA`/`HIP`/`METAL`/`ONEAPI` as applicable) with a real tiny test render; fall back to CPU honestly.
  - **Determinism & self-contained `.blend`**: metric units, origin `(0,0,0)` fire bed center on ground, `+X` east `+Y` north `+Z` up, default breeze `0.6–1.2 m/s` along `+X` with slight `+Y`. Deliver `out/campfire_aaa_blender_5_2_lts.blend` with `pack_all()` (and `sound.pack()` if linked), animation baked to native **F-curves** (sampled shader Value inputs/light energies/particles params keyed per frame LINEAR; camera smooth F-curves), no `frame_change` handlers or Python drivers needed — renders in fresh `blender -b --factory-startup` with `--disable-autoexec` (auto-run off).
  - **Stateless `t` functions**: every animated quantity is pure function of `t = (f-1)/fps` (`f` scene frame) so out-of-order/chunk renders match at equal `t`. Sparks use closed-form trajectories from per-slot attributes (`birth_time`, `life_s`, `v0`, drag/buoyancy, seed) at baked `t` — no unbaked Simulation Zone state. Fire/smoke advect 3D noise by baked `t` Value inputs. If choosing Mantaflow instead, bake to relative `sim_cache/` shipped alongside `.blend`, verify random frame jumps/fresh reload and disclose in `NOTES.md` that `.blend` alone does not embed caches.

  ## 2. Pipeline S — Natural-language semantic parsing, scene planning, and asset planning & management
  Executable modules `src/planning/{parse_semantics,plan_scene,asset_manager}.py` writing real JSONs (not prose-only plans); methodology documented in `docs/production_pipelines.md` (inside campfire project, never overwriting trace harness's `pipeline.md`).

  ### S1. Natural-language semantic parsing (`manifests/semantic_ir.json`)
  Deterministic Japanese rule/lexicon parser `parse_user_text(text, current_ir=None)` (MeCab/fugashi optional offline cross-check only). Segment with code-point spans `[start, end)` (reference spans — equivalent non-overlapping splits OK if `たき火` core kept): `[0,3)` `AAA` (quality prefix, NOT text geometry), `[3,4)` `級`, `[4,5)` `の` (linker), `[5,8)` `たき火` (outdoor wood campfire — not gas/indoor stove), `[8,9)` `が` (subject), `[9,10)` `見` (`見る` stem), `[10,12)` `たい` (desire), `[12,14)` `！！` (enthusiasm, not punctuation geometry or permission for clipping/strobe). Store surface, POS, gloss and role per segment.
  1. **Coverage & mapping**: assert `concat(surfaces) == raw` with non-overlapping union `[0,14)` and `coverage == 1.0` (`len(raw) == 14`). Map `たき火` -> `outdoor_wood_campfire`; `AAA級` -> `quality_target: "AAA_realism_and_art_direction"` decomposed into combustion morphology, char/ember physics, smoke volumes, shimmer, sparks, PBR micro-detail, fire light bounce, lens/exposure, environment grounding and sound realism with `literal_text_geometry: false`; `見たい` -> `visual_showcase_request` (cinematic showcase, not gameplay by default); `！！` -> polish priority under realism/photosensitivity limits.
  2. **Provenance**: every IR field has `provenance` in `{explicit_user_text, explicit_task_contract, inferred_default}` and `confidence` in `{high, medium, low}`. Only campfire subject, quality ambition and viewing desire are `explicit_user_text` (§4/§6 technical specs are `explicit_task_contract`). Forest clearing, blue-hour palette, fire size, dry light-breeze weather, no people and camera choreography are `inferred_default` and all listed in `ambiguity_register` (alternatives: beach fire, backyard pit, snow night, foggy pine forest, festival bonfire; why default fits `見たい`; parameter that switches it). Negative constraints: no indoor stove/fireplace, blue gas-jet cones, explosion/fireball, low-poly cone flames, 2D fire billboards/footage, text/watermarks, fantasy focus-stealing or full-frame strobe.
  3. **Extensibility & tests**: `parse_user_text(text, current_ir)` also parses follow-up instructions as IR patches (`added`, `modified`, `unchanged`, `diff_summary`, `plan_version` bump) mapping qualitative modifiers ("bigger flames", "more smoke", "less wind") to bounded parameter ranges via explicit tables. `tests/test_semantic_ir.py` runs for real (`unittest`/pytest) with `>= 8` test methods/groups covering original input + `>= 5` synthetic fixtures (Japanese, English, mixed, edge/empty). Log synthetic fixtures strictly as test-only code fixtures — never user messages, never applied to final scene. Save log `qa/test_semantic.log`.

  ### S2. Scene planning (`manifests/scene_plan.json` and `docs/scene_plan.md`)
  Zoned spatial/lighting/FX/camera/compute plan with ASCII plan map and meter anchor table before hero modeling:
  - **Z0 fire/fuel (`r < 0.55 m`)**: scorched ash/soil bed (`~0.45–0.55 m` radius) + coal clinkers; `6–10` logs (`0.45–0.75 m` long, `0.08–0.16 m` dia) stacked log-cabin or lean-to with `>= 2 cm` lower air-intake gap and real support (no floating). Flame tongue envelope `~0.45–0.85 m` (peaks `~1.0 m`) hugging log tops/coals.
  - **Z1 stone ring (`0.45–1.1 m`)**: `10–14` irregular stones (`0.12–0.24 m`) embedded `20–40%` in soil (0 floating), soot-darkened inner faces, scattered ash/grit with soft boundary.
  - **Z2 camp props (`1.2–3.5 m`)**: log bench on stump supports; cast-iron kettle on P1 grill grate or tripod over hot edge (stable, heat-receiving); unlit/wick lantern on stump/stone with light `<= 0` or `< 5%` fire mean (lantern not key light); tidy spare split-wood stack; chopping stump with optional fitted axe. Deliberate composition with sightline negative space.
  - **Z3 clearing floor (`2–12 m`)**: undulating heightfield (root mounds, worn hollow), leaf litter, moss patches, ferns and `2–4` saplings/roots near outer ring; flammable litter cleared around outer stones.
  - **Z4 forest & sky (`8–60 m`)**: layered real 3D trees all around (tapered curved branches, bark, foliage clusters — not cones on cylinders, no photo backdrops) with varied spacing and sky sightline gap + procedural blue-hour sky gradient (optional sparse stars) aligned with moon direction — reverse/side views never show void. Layout supports downstream Godot anchor/prop export.
  - **Light/compute plan**: cool sky/moon (`7000–10000 K` perceptual, sun elevation `< 0°`, moon `SUN` if used cool at low strength `~0.53°` angle) vs flame `1400–2000 K` and embers `900–1250 K`, warm ground pool `2–4 m` radius; Cycles bounce/volume steps, OIDN with albedo/normal inputs (probed), AgX view transform/look and smooth exposure curve.
  - **Shared `F(t)` and events**: master deterministic signal combining `0.15–0.4 Hz` breathing, `1–7 Hz` band-limited flicker and seeded event table `events` (`event_id`, `t_seconds`, `strength`, `spark_count`, `ember_cluster_id`, `stereo_pan`, `duration_s`) saved to `manifests/fire_events.json`. Large-area flash rate `<= 3` Hz max (target `< 2` Hz; verified G4). Flame emission, fire light energies, ember boost, spark bursts and audio crackles ALL derive from this same `F(t)` / `fire_events.json` (physical coupling).
  - **Camera plan**: single continuous `CAM_Film` 4 beats (0–3 s establish `28–35 mm` alive from frame 1; 3–7 s hero push/orbit `35–50 mm`; 7–10 s ember macro `50–75 mm` with readable DOF and sparks never crossing solids; 10–12 s pull-back resolve `28–40 mm` no fade to black). Pre-evaluate 360 poses -> `qa/plan_camera_clearance.json` passing G1 limits. Benchmark `>= 6` final-quality frames (frame 1, t≈5 s hero, t≈8.5 s macro, t≈11 s pull-back + 2 side/reverse) -> `qa/render_benchmark.json` (sec, RSS, samples, res, volume step, denoiser and total-time/disk formula) — pick samples/steps from measured noise/time tradeoff.

  ### S3. Asset planning and management (`manifests/asset_plan.json` and `manifests/asset_registry.json`)
  - **`asset_plan.json`** (before build): per family + cross-cutting map/material/light/FX entries `{asset_uid, family_name, zone, geometry_class ("P0_primitive"|"P1_primitive_assembly"|"P2_non_primitive_mesh" for solids, or "FX_VOLUME"|"FX_INSTANCE"|"LIGHT_RIG"), quantity [min,max], dimensions_m, placement_rule, seed, lod_policy, texture_pipeline_ids, material_ids, lighting_rig_ids, animation_or_fx_driver, dependencies, estimated_poly_budget, acceptance_test_ids (G2–G8)}`.
  - **Validation & order**: `asset_manager.py` validator rejects duplicate `asset_uid`, dangling `dependencies`, bad `geometry_class`, missing dimensions/material/test IDs and cycles via topological sort -> `qa/asset_plan_validation.json`. Order: IR -> plan -> maps -> materials -> P0 -> P1 -> P2 -> FX -> layout -> lights/world -> camera/focus -> audio -> pack/save -> gates.
  - **Runtime registry**: record every object in `asset_registry.json` with object name, collection, **`obj["asset_uid"]` and `obj["geometry_class"]` custom properties on every object/instance carrier** (exported via glTF `export_extras` for Godot lineage), mesh datablock & shared flag, material slots, bbox dims/world pos, LOD, evaluated tris, pivot convention, seed. `qa/asset_plan_reconciliation.json`: 100% required families present (counts in planned range or justified variance), `0` untagged geometry objects in scene collections (cameras/lights/empties excepted), `0` duplicate IDs, `0` leftover test objects.
  - **Discipline & change log**: collections `COL_TerrainAndFloor`, `COL_FireRing`, `COL_FuelAndCoals`, `COL_FlameSmokeFX`, `COL_SparksEmbers`, `COL_CampProps`, `COL_ForestNear`, `COL_ForestFar`, `COL_Lights`, `COL_Cameras`, `COL_SourcesAndShimmer`; names `<Family>__<asset_uid>__LOD<n>__<index>`; shared mesh/GN/collection instances for repeated trees/ferns/litter with varied rotation/bounded scale/seed (never mega-mesh merge or 1,000 duplicate meshes). LOD0 on macro path (coal bed, nearest 3–5 logs, 5–8 stones, close props), LOD1/2 outward (real `depsgraph` stats in `qa/scene_stats.json`). `src/build_scene.py` supports `--full` and `--only` stages (`materials`, `layout`, `lighting_fx`, etc.). Every gate-failure/review parameter change bumps `plan_version` and appends `manifests/change_log.json` `{change_id, trigger_step_id_or_gate_evidence, asset_uid, field, old_value, new_value, reason, gates_to_rerun}`, archiving prior gate reports to `qa/history/`.

  ## 3. Explicit production pipelines by category
  Document pipelines A–F in `docs/production_pipelines.md` with real function/node references and stage/wireframe/swatch renders.

  ### Pipeline A — Textures and PBR materials (贴图管线)
  Metric UVs with texel density `>= 2048 px/m` macro bark/end-grain/near stones, `>= 1024 px/m` props, `>= 512 px/m` ground; local metric coords + per-instance `Object Info -> Random` offsets and smooth multi-scale blending so repeated patterns never align into tiling seams. Synthesize shared fields first (`H` fissure height, `C` char/crack mask, `A` ash/soot coverage, `M` wear/moisture) in `src/textures/` (`numpy`+PNG/OIIO) and derive correlated albedo, OpenGL `+Y` Sobel normals, roughness, metallic, AO/ORM (channel layout documented in `textures/manifest.json`) and grayscale **ember crack emission mask** — colorspace albedo `sRGB`, data/mask maps `Non-Color`, all `pack_all()`ed. Recipes: fibrous bark; matte non-emissive blistered char (`0.6–1.0` roughness) with glowing Blackbody cracks (`950–1400 K` inside fissures — `1%–40%` surface coverage on mid-burn log, never whole-log lava orange); pale ringed end-grain with split relief; mineral ring stones with soot-darkened non-metallic inner faces; cast iron bare patches `metallic >= 0.8` with soot/rust patches lower; chimney glass; moss/soil. Map resolution `>= 1024 px` on hero bark/char-crack/stone sets (2K macro maps where budget allows).

  ### Pipeline B — Lighting, optical integration and atmosphere (光照管线)
  Cool sky/ambient + weak cool moon rim (`7000–10000 K` perceptual) vs warm fire light rig of clustered warm point/area lights in open flame pockets above coals/tongues (`1700–2100 K` flame, `1000–1200 K` ember residual), physical light radii so stone/log shadows fan radially and soften with distance; lantern energy 0 or `< 5%` fire mean. Animate fire light energies via F-curves from lobe-specific `F(t)` signals and modulate ember emission by `H_ember`/`fire_events.json` (`2–6 s` decay pulses). Cycles bounce/volume steps and OIDN albedo+normal guided denoising tuned from benchmark; AgX transform/look with smooth baked exposure; restrained compositor glare/bloom (probed 5.2 API) giving soft halos while preserving char-crack detail.

  ### Pipeline C — Basic primitive shapes (`P0_primitive`, 基础形状管线)
  Parametric `bmesh` constructors (box/slab, cylinder, cone/frustum, sphere, torus, extruded profile) built in metric mesh coordinates so `obj.scale == (1,1,1)` (`< 1e-4`) before modifiers; recalculated outward normals, manifold solids, angle-limited bevels (`0.5–2 mm` metal, `1–4 mm` timber, 2–3 segments hero), probed smooth-by-angle, deliberate pivots, metric UV/local-axis grain and BVH placement. Build examples: kindling sticks/splints, grill bars, tripod rods/legs, tent pegs, bench legs, lantern cage bars/rim segments, chain torus links, wood chocks — shared datablocks with per-object seed variation.

  ### Pipeline D — Objects assembled from basic primitives (`P1_primitive_assembly`, 基础形状拼装物体管线)
  Declarative local-frame `parts` spec (`part_id`, ref, local transform, dimensions, material, `pivot_role`) parented to root Empty (or grouped component mesh with part counts recorded); real wall thickness and internal cavities (inner/outer shell bridge or `EXACT` Boolean after manifold check), real openings (no painted holes), flush joints and raycast clearance checks. Build `>= 3` distinct assemblies (target: camp lantern — tank base, P0 cage posts, vented cap with real vent slots, thin hollow glass chimney with real air space + wick, bail handle on wire loops; grill grate/tripod — open bar grid with `15–25 mm` clear bar spacing, planted feet, hook/chain; plus open bucket with thick walls/bail or wood rack/bench). Mixed sub-assemblies keep parent class `P1_primitive_assembly` and record sub-part classes separately.

  ### Pipeline E — Non-basic / Organic Modeling meshes (`P2_non_primitive_mesh`, 非基础模型管线)
  Organic modeling pipeline: profile loft/blockout cage -> subdiv or voxel-remesh/sculpt-pass fusion -> multi-scale geometric deformation (bark fissures & char blistering, planar fracture cuts + edge wear on stones, tapered bent branches, radial split grain) -> manifold weld/normal fix -> metric UV unwrap -> LOD0/1/2 meshes. Build `>= 8` distinct planned families (split logs with cleaved faces/splinters/end cracks, irregular fire-ring stones, blistered coal clinkers, stump bark/root flares, curved saplings/branches, fern fronds, uneven floor micro-relief — no people required). Keep blockout/remesh/displaced/wireframe stage renders for proof sheet.

  ### Pipeline F — Volumetric fire, smoke, embers/sparks and heat shimmer (combustion FX pipeline)
  Real 3D volumes and 3D instances evaluated from baked `t` and shared `F(t)`/`fire_events.json` — never 2D fire footage or opaque billboards:
  - **Flame volume**: lofted padded envelope mesh with `Principled Volume` (probed sockets); domain-warped 3D noise advected **upward** by baked monotonic `u_advect = v_rise * t` and wind drift (`wind * t` horizontal offset) modulated by `F(t)`. Multiple source lobes at coal/log positions, smooth vertical taper, soft density thresholding carving tongues/holes, `density`/`emission` -> **0 well inside outer boundary** (no envelope shell visible). Blackbody-like gradient: yellow-amber core -> orange tongues -> deep red wisps with dark background through thin edges.
  - **Smoke volume**: separate domain above flames extending `3–6 m` up/downwind; radius expands with height, density decays (`~exp(-z/H_decay)` + billows) with wind shear toward `+X`/`+Y`. Smoke **emission = 0** hard rule (lit by fire below and moon/sky above), soot warm grey-brown scattering/absorption, tuned anisotropy; advect away from macro camera so optical depth never wipes out target (G4).
  - **Coal embers**: crack emission mask × `H_ember(p,t)` (advected hot spots + `fire_events.json` decay pulses `2–6 s` + `F(t)`), Blackbody `950–1400 K` in cracks only; surface ash non-emissive.
  - **Sparks**: `400–1,200` analytic trajectory slots (typical `~30–180` airborne at once, burst peaks higher; visually tuned) with `life_s` `0.8–4.5 s`; closed-form buoyancy (initial `az` positive decaying with life), drag, wind advection and curl/noise perturbation at `t` (optional closed-form parabola bounce for ejected crackle embers). Tiny velocity-aligned glowing instances (`0.5–2.5 mm` width, length scaled by speed) cooling Blackbody `1800 K -> 1000 K` then fading to 0; birth slightly outside/above char along outward normal bias. Instantaneous visibility/brightness scales with `F(t)` and `spark_count` bursts.
  - **Shimmer**: smooth upward-tapering closed plume shell above hottest flame with Refraction BSDF mixed Transparent BSDF (probed names), upward-advected noise perturbing normal or IOR in narrow `1.0005–1.004` range; `visible_shadow = False` and diffuse/glossy bounce off so only background refraction occurs inside column (passes G4 A/B localization).

  ## 4. Scene art direction, film timeline and sound contract
  - **Look & no-text**: photoreal blue-hour/night cinema wood fire — cool ambient/moon rim vs amber firelight, char/ash micro-detail, bottom-lit curling smoke, sparks and delicate shimmer; natural roll-off and micro-contrast (never low-poly/voxel/toon/plastic/neon/screensaver). **No text, logos, watermarks, titles or UI in film, stills or modeled world** (labels only on external QA sheet margins). No people required.
  - **Film contract**: `12.000 s`, `1920×1080`, constant `30 fps`, **exact 360 frames** (scene `1–360`, `t = (f-1)/30`) on single active `CAM_Film` through S2's 4 beats — no cuts, no fade from/to black, no whip pans (angular/clearance/exposure limits single-sourced in G5/G6). DOF enabled (`f/2.8–5.6` hero, `f/2.0–4.0` macro as helpful, target plane sharp) with tracked focus distance/object; Cycles motion blur ON at 180° shutter (`motion_blur_shutter = 0.5`) with time-pure sub-frame positions. Render in Cycles (optional supersample + Lanczos downscale if benchmark passes — record internal res/scale in `render_benchmark.json` and `scene_stats.json`). Also render multi-angle stills (side, reverse, oblique top, low stone-level) proving coherent 3D layout.
  - **Audio (`audio/campfire.wav`)**: fixed-seed offline Python/NumPy -> stereo PCM `48,000 Hz`, **exact `576,000` sample frames**. Layers: low roar (`60–400 Hz` brown/pink noise modulated by `F(t)`), airy hiss (`500–2500 Hz` rolled off above `4–5 kHz`), crackle pops at **`fire_events.json` `t_seconds`** (filtered impulses + damped sines `300–2800 Hz`, `8–80 ms` decay, `1–3 ms` attack, stereo pan from source offset vs camera — never harsh clicks), very quiet night bed (leaf/wind rustle, restrained insects — no piercing steady tone) and short outdoor early reflections (dry exterior, not indoor hall). Master high-pass `< ~30 Hz`, TP **`<= -1.0 dBTP`** and integrated **`-16 LUFS ± 1.5`** measured with `ffmpeg -nostats -i audio/campfire.wav -af ebur128=peak=true -f null -` (two-pass loudnorm or deterministic gain + TP-safe limiter re-measured). Write `audio/loudness.json`, `audio/waveform_spectrogram.png` and `audio/crackle_onsets.json` (measured onsets checked in G7).

  ## 5. Stage-by-stage evaluation methods and acceptance rules
  Implement `src/qa_gates.py` (+ `src/qa/` helpers). Never self-certify "AAA" from label alone.

  ### Gate protocol and acceptance rules (apply to every gate)
  - Each `qa/gate_results.json` entry: `gate_id`, `name`, `status` in `{pass, fail, partial, unverified}` (`unverified` ONLY when a required tool/vision channel could not run — never for failed metrics; budget-stopped partial work = `partial`), `step_id`/run id, `timestamp_utc`, `input_artifact_paths` with SHA-256, `checks` (`{check_id, metric, method, value, threshold, operator, status, evidence_path}`), `visual_review` (`reviewer_mode`, `independence` (`fresh_chat`/`subagent_independent`/`shared_context_builder`), `vision_channel`, `image_paths_actually_viewed` (only genuinely viewed files), `rubric_scores`, `defects_found`), `failure_reasons`, `next_fix_plan`. Summarize in `qa/acceptance_report.md`.
  - **Order & staleness**: gate order `G0 -> G1 -> (G2 and G3) -> (G4 and G5 and G6) -> G7 -> G8`. Failed pre-render gate blocks calling downstream full render final (diagnostic renders OK). Track `stale_requires_rerun` on downstream gates whenever input hashes change — re-run them, never reuse old green status. Audio-only changes invalidate G7/G8 only.
  - **Retry & rules**: on failure inspect evidence -> root-cause hypothesis -> archive prior report in `qa/history/` -> deterministic code/param fix in `change_log.json` -> re-run failed + invalidated gates. Do `>= 2` real fix-and-retry rounds per checkpoint on top defects (cap `3` attempts on one stubborn check then honest `fail`, or `partial` under outer budget stop). Never silently relax thresholds: any rule/formula change needs explicit `rule_change` record (old/new, physical justification, before/after metrics) in `NOTES.md` and final reply.
  - **Vision**: verify image channel via PIN/self-view test (real read-image tool or user-attached PNGs if local files can't enter context). Review full-res crops (flames, cracks, stones, lantern glass, smoke edges, macro DOF) and multi-angle/timeline sheets. Independent reviewer (`fresh_chat`/`subagent_independent` when genuinely available): give rubric + images only without fix intentions; otherwise record `independence: "shared_context_builder"` honestly.

  ### Mandatory gate definitions and numeric thresholds
  Thresholds are single-sourced below. Evidence rows list principal artifacts under project `qa/` unless full path shown; all checks also recorded in `gate_results.json`.

  | Gate | Pass rules (all metrics above plus evidence) |
  |---|---|
  | G0 Semantic | Raw == `AAA級のたき火が見たい！！` (`len == 14`), exact concat/non-overlap/`[0,14)` union (`coverage == 1.0`); `outdoor_wood_campfire`, `literal_text_geometry == False`, `visual_showcase_request`; every field has valid `provenance`/`confidence`, inferred items `inferred_default` + in `ambiguity_register`; `tests/test_semantic_ir.py` exit 0 (`>= 8` groups, `>= 5` synthetic unused in scene). Evidence: `manifests/semantic_ir.json`, `qa/test_semantic.log`. |
  | G1 Plan & DAG | `0` duplicate `asset_uid`, `0` dangling deps, `0` cycles, `0` entries missing required schema fields or solid `geometry_class`; all Z0–Z4 and S2 required elements map to `>= 1` `asset_uid` (100%); `>= 8` distinct P2 families and `>= 3` P1 assemblies planned; 360 pre-check poses `min_clearance_to_solid_approx >= 0.08 m`, mean angular speed `<= 45°/s`, peak `<= 90°/s`; `plan_version` int `>= 1`. Evidence: `qa/asset_plan_validation.json`, `qa/plan_camera_clearance.json`, `asset_plan.json`/`scene_plan.json`. |
  | G2 Geometry & placement | Evaluated audit: `0` NaN/Inf vertices, degenerate (`area < 1e-12 m²`) ratio `< 0.01%`, `0` negative-volume closed solids; `closed_solid=True` non-manifold edge ratio `< 0.5%` on LOD0 macro heroes (`< 1%` others), `open_surface_expected=True` listed/exempt. `P0` scale `(1,1,1)` within `1e-4` with bevels on hard parts; `P1` `>= 3` named parts, aperture center rays `100%` pass-through vs solid wall center rays `0`, no moving-part collision; `P2` LOD0 hero logs/stones `>= 2,000` verts and normalized RMS radial deviation from best-fit cylinder/ellipsoid `>= 6%`, UVs on close-up P2/P1. Grounding: resting prop support gap median `<= 2 mm` (max `<= 5 mm`; tripod feet within `5 mm`), ring stones embedded `15–45%` or soil-pocket bedded with 0 air gap, unexplained non-adjacent AABB overlaps `> 0.02 m` = `0`. Reconciliation `100%` families and `0` untagged meshes. Viewed `renders/sheets/asset_class_sheet.png` (with P1 exploded) and `closeup_mesh_sheet.png` (wireframe/clay) clean. Evidence: `qa/asset_geometry_audit.json`, `qa/asset_plan_reconciliation.json`, `asset_registry.json`. |
  | G3 Textures/PBR | After reopen: `0` missing textures, `0` World `TEX_ENVIRONMENT` nodes, `0` photo images in scene materials (node images subset of generated allowlist). Normal/rough/metal/height/AO/ORM/mask `Non-Color`, albedo `sRGB`; manifest sizes met (`>= 1024` hero sets); tangent normals mean B `[0.80,1.0]`, mean R/G `[0.40,0.60]` (or verified documented Object/World convention). Bark/char/stone roughness std `>= 0.04`; median ash/char `[0.6,1.0]`, bark `[0.65,0.98]`; bare metal `>= 0.8`; smoke emission `= 0`. Controlled mid-burn mask render ember cracks cover `1%–40%` of visible log pixels (ash non-emissive). Viewed `renders/sheets/material_swatch_sheet.png` (neutral + firelight) & crops clean. Evidence: `qa/texture_material_audit.json`. |
  | G4 Dynamics & determinism | Stateless: `f=10 -> 200 -> 10` poses/sparks/shader `t` match within `<= 1e-6`; frame `100` re-rendered after `50`/`220` or fresh process MAE `<= 1/255` and PSNR `>= 40 dB`. Physics: rising sparks mean `vz >= 0.25 m/s` first half-life (bounce embers separate); smoke centroid drifts `+X`/`+Y` wind-ward, density-weighted radius top-third > base-third while integrated density falls with height; `>= 99%` spark births outside closed logs. On all-360 `640×360` preview + `>= 12` full-quality linear frames (glare/grain off for A/B, linear EXR/passes): fire-core ROI mean luma min `>= 0.35 ×` 12 s median, frame-to-frame luma jump p99 `< 0.10`, large-area flash peaks (high-passed ROI change `> 20%` of local mean, 3-frame smoothed) `<= 36` per 12 s AND `<= 3` in every 1 s sliding window, 1.0 s lag autocorrelation `< 0.95`. Smoke-off-flame A/B externally lit (non-glowing) and macro target ROI never >50% occluded by grey smoke sheet (checked visually too). Shimmer ON/OFF A/B at `t=5 s` same seed/samples: pixels with `abs(diff) > 4/255` `>= 90%` inside projected plume bbox +10% margin, outside mean diff `< 1/255`, inside plume ROI mean diff in `[0.001, 0.05]`. Evidence: `qa/temporal_metrics.json`, `qa/fire_flicker_plot.png`, `qa/shimmer_ab_diff.png`, `qa/determinism_check.json`, `qa/fire_preview_640x360.mp4` (strips viewed). |
  | G5 Lighting & exposure | `0` World HDRI nodes, `0` daytime suns; fire lights correlate with `F(t)` lobe `Pearson r >= 0.85` and min energy `> 0`; lantern `< 5%` fire mean (or 0). Linear EXR before AgX: at `t≈5 s` fire-lit ground/stone ROI mean R/B `>= 1.8` and cool background ROI R/B `<= 1.3` (or documented CIE u'v'/xy separation on 8+ frames), fire-ROI mean luma / dark floor luma ratio in `[20, 50000]`. Tone-mapped 1080p frames: pure white (`min RGB >= 254/255`) `< 5.0%`, near black (`max RGB <= 2/255`) `< 25.0%`, flame core mean sRGB `max(R,G,B)` in `[0.55, 0.95]`. Adjacent `abs(Δexposure) <= 0.03 EV`, preview mean luma p99 change `< 0.08`. Visual shadow direction/bounce check. Evidence: `qa/lighting_audit.json`, `qa/exposure_timeseries.csv`, lighting pass-breakdown sheet (viewed). |
  | G6 Camera & angles | All 360 poses: min distance to solid geometry `>= 0.06 m` (method documented) and `0` frames inside closed solids; mean angular speed `<= 45°/s`, peak `<= 90°/s`, `0` cuts (single `CAM_Film` bound all 360), per-frame translation `<= 0.06 m`. Fire core center inside central 80% frame in `0–7 s` and `10–12 s`; macro focus anchor inside central 60% in `7–10 s`; focus distance error `<= 5%` of target distance (or focus object on anchor). `>= 8` full-res beat frames + `4` inspection views (side, reverse, oblique top, low stone-level): luma std `> 0.05`, macro target ROI gradient energy (Tenengrad/Laplacian or documented metric) `>= 2×` surrounding blurred ROI (crop proof), no placement/backdrop failures from G2. Evidence: `qa/camera_clearance.json`, `qa/framing_metrics.json`, `camera_beats_sheet.png` & `multi_angle_sheet.png` (viewed). |
  | G7 Audio & sync | §4 format/loudness pass re-measured from WAV (`48 kHz` stereo, `576,000` frames/ch, `-16 LUFS ± 1.5`, TP `<= -1.0 dBTP`), finite PCM, DC `abs(mean) < 1e-3`, two fresh-process synth runs max diff `< 1e-6` (or bit-identical int16), `0` clipped samples, 50 ms RMS windows all `>= -50 dBFS` (no silent gap `> 0.5 s`), no narrowband tone `> 2.5 kHz` lasting `> 0.5 s` dominating band `> 20 dB` (spectrogram viewed). Every spark event above strength threshold has crackle synthesis at identical `t_seconds` (0 ms metadata offset); 300–2800 Hz onset flux cross-corr peak within `±33.3 ms` of lag 0 for top 10 strongest events and median `abs(onset - t_event) <= 0.05 s` on matched onsets (`crackle_onsets.json` records unmatched count/reason). Evidence: WAV, `audio/loudness.json`, `audio/crackle_onsets.json`, viewed `audio/waveform_spectrogram.png`, `qa/audio_determinism.json`. |
  | G8 Delivery | Fresh `blender -b --factory-startup` reopen with auto-run off (`--disable-autoexec` probed): exit `0`, `0` missing files/caches, frames `1` and `180` MAE `<= 1/255` & PSNR `>= 40 dB` vs build refs. Real `ffprobe -count_frames` + full `ffmpeg -v error` decode: H.264 High `yuv420p` `1920x1080`, `r_frame_rate` & `avg_frame_rate` `30/1`, exact `360` decoded frames, video duration `12.000 ± 0.04 s`, BT.709 tags/colorimetry, AAC-LC `48 kHz` stereo audio `12.000 ± 0.05 s` and container `12.0 ± 0.05 s`; `0` decode errors, every frame mean luma `> 0.03`, non-static progression; G4/G5 spot metrics on every 6th decoded frame (60 samples) + two 2 s hero/macro windows pass without regression. Real `qa/scene_stats.json` (incl. tri counts by `P0`/`P1`/`P2`, instances, packed texture count). Viewed rubric on `8–12` frames decoded from final MP4 (`renders/stills/`, real vision channel): 6 dimensions 1–10 — flame morphology/temp color, wood/coal/ash/char & organic geometry, smoke lighting/subtlety, sparks & shimmer delicacy, fire light/shadow/bounce/blue contrast, lens/composition/integration — **mean `>= 8.0` and each `>= 7.0`**, in separate `visual_review` from objective checks, `independence` labeled honestly, `unresolved_defects` listed. Budget stop -> G8 `partial` (or `unverified` only for unavailable tool) with exact completed frame count; never label preview/short clip final. |

  ## 6. Execution sequence, deliverables and final report
  ### Required execution sequence
  1. Work in dedicated `campfire-blender-5-2-lts/` (inside `<RUN_DIR>` under trace, else workspace); don't touch unrelated files.
  2. Env/5.2/device/`ffmpeg` probe -> G0 `pass` -> S2/S3 plan + DAG + camera pre-check -> G1 `pass`.
  3. Build A–F pipelines + reconciliation -> G2/G3 `pass` + hardware benchmark -> lookdev v1; render full-timeline preview & EXR/AB tests -> G4–G7; do `>= 2` genuine lookdev review-fix rounds on viewed images (each lists `>= 3` concrete defects with frame/location, modifies code/params logged via `asset_manager` in `change_log.json`, re-renders matching before/after sheets) and re-run invalidated gates.
  4. Render all 360 frames from saved `.blend` via Cycles CLI into resumable lossless PNG sequence (`1–360` exact indices, never viewport capture or repeated stills); encode §4 MP4 muxing WAV; run G8 when budget allows. Under outer `RUN_BUDGET` (`"quick"` default in trace) push honest milestone loop first — if budget stops, mark unrun/partial gates honestly (`partial` or `unverified` per protocol) and save partial preview separately.

  ### Deliverables checklist (relative to project root)
  - `out/campfire_aaa_blender_5_2_lts.blend` (packed F-curve `.blend` with `asset_uid`/`geometry_class` custom properties on objects) and `out/campfire_aaa_blender_5_2_lts.mp4` (this exact path ONLY when G8 passes; partial preview named `out/preview_partial_<N>frames.mp4`).
  - `src/` (`build_scene.py` with `--full`/`--only`, `src/planning/{parse_semantics,plan_scene,asset_manager}.py`, all geometry/texture/FX/light/camera/audio/QA modules, `src/qa_gates.py`); `tests/test_semantic_ir.py`.
  - `manifests/` (all 8 JSONs from §1–§3: `environment.json`, `blender_api_probe.json`, `semantic_ir.json`, `scene_plan.json`, `asset_plan.json`, `asset_registry.json`, `fire_events.json`, `change_log.json`); `docs/production_pipelines.md`, `docs/scene_plan.md`; `textures/manifest.json`; `audio/` four files from §4/§5; `sim_cache/` only if Mantaflow used; `NOTES.md` (can be bilingual — include `rule_change` and Mantaflow auto-run/cache disclosures).
  - `qa/` (`gate_results.json`, `acceptance_report.md`, all G0–G8 audit/benchmark/stats/ffprobe/validation/reconciliation/clearance JSONs named in §5, `qa/history/`); `renders/sheets/` (all §3/§5 sheets + `>= 2` lookdev before/after sheets) and `renders/stills/` (`>= 8` final MP4 decoded stills when G8 passes, else clearly labeled test renders).

  ### Final response to user (Chinese, concise, backed by files)
  State with file links and real measured values (never claim full completion when G8 ≠ `pass`): absolute `.blend` and MP4 paths (or exact rendered frame count + partial reason), project path and `qa/acceptance_report.md`; Blender exact version/binary, real Cycles device proof and benchmark mean/p50/max sec/frame + actual or formula-estimated full render hours; 14-char segment table with spans, `AAA級`/`見たい` interpretation, `explicit_user_text` vs `inferred_default` split and `ambiguity_register` summary, unit test result; Z0–Z4 layout, `plan_version`, planned vs registered `asset_uid`/instance counts and reconciliation result; P0/P1/P2 triangle/instance totals with `>= 2` examples per class and proof sheet paths; G0–G8 matrix (`pass`/`fail`/`partial`/`unverified`) with non-`pass` reasons, near-fail metrics, `rule_change` entries (if any) and `>= 2` (or exact completed) lookdev rounds; `ffprobe` frame count/res/fps/duration/codecs, loudness/TP, camera min clearance/peak angular speed, determinism MAE/PSNR, flicker/shimmer A/B numbers and six rubric scores with `independence`; 3–5 honest lines on what looks convincingly AAA and remaining imperfections.

EXTRA_ATTACHMENTS: "无"        # 本次对话我实际上传的参考图/视频/链接/文件说明
EXEC_MODE: "auto"              # auto | client_only | mcp_preferred | human_bridge
MISSING_TOOL_POLICY: "bridge_pause" # bridge_pause | auto_downgrade | ask_user（EXEC_MODE=client_only 时自动按客户端内 auto_downgrade）
RUN_BUDGET: "quick"            # quick | standard | full_goal
WEB_POLICY: "allowed"          # allowed | offline
IMAGE_GEN_POLICY: "forbidden" # respect_case | forbidden | allowed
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
````
