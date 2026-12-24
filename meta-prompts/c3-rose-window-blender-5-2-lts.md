# C3 Rose Window：Blender 5.2 LTS 版提示词（非 Three.js 改写版，无附件依赖）

> **性质说明**：本文件是仓库为“同一题材换指定技术栈”对照实验改写的派生提示词，**不是 Rez 的创作者原文**，也不属于 C1–C9 的 33 个正式样本，不要计入正式样本统计或对外标成原作者 prompt。

- **所属分类**：C3 室内空间与光环境主导场景。原正式样本为 [`prompts/rose-window-light-town.md`](../prompts/rose-window-light-town.md)（by [Rez](https://x.com/RezAIT00/status/2131505461593792514)），C3 原始实跑追踪版见 [`c3-real-run-trace-prompts.md`](c3-real-run-trace-prompts.md) 第 3 节。
- **是否需要附加文件：不需要。** 分类文档 [`scene-categories-and-typical-cases.md`](scene-categories-and-typical-cases.md) 明确标注本案例“无附件依赖”；原文 Delivery 要求“Every model, texture and sound is generated in code, with no downloaded models, images, HDRIs, fonts or audio”，C3 模板中 `EXTRA_ATTACHMENTS` 也是 `"无"`。因此本改写版同样**不需要预传任何参考图、参考视频、模型、贴图、HDRI、字体或音频附件**，第 2 节 `EXTRA_ATTACHMENTS` 保持 `"无"`。
- **运行环境 ≠ 聊天附件**：虽然不用上传文件，但要真实完成 Blender 5.2 LTS 成片，执行机器必须安装官方 **Blender 5.2.x LTS** 与 `ffmpeg`/`ffprobe`（强烈建议可用 Cycles GPU），并允许使用代码访问或引用公开的天文星历与玻璃透射光谱**数值表/文献**（纯数据，不是贴图附件）。若沙箱没有 Blender 5.2 LTS，应走本地执行桥（`BLENDER_PATH` 可指向本机二进制），绝不能用 Three.js/WebGL 顶替。
- **Blender 5.2 LTS 版本口径**：接受任意官方 `5.2.x` LTS 维护版本（运行时核验 `bpy.app.version[:2] == (5, 2)` 并记录补丁号与二进制路径），与锁死补丁号的写法相比更适合本机实际安装的 5.2 LTS。
- **输入长度变化提示**：为完整写入五条制作管线、Blender 光学/显形实现细节与原生交付契约，`CASE_PROMPT` 约 **7.5 万字符**（原 Three.js prompt 为 25,642 字符，约 2.9 倍）。如果把它用于 C3 的上下文约束衰减对比，请把“输入长度同时大幅增加”单独记为混淆变量，不要全部归因于技术栈变化。
- **相对原版的栈与交付改动**：
  1. Three.js 单 HTML、`window.renderAt`、Playwright 抓帧和浏览器实时页面全部移除，改为 **Blender 5.2 LTS Python 模块化建模（`bpy`/`bmesh`/Geometry Nodes/shader nodes）+ Cycles 路径追踪 + 外部 `ffmpeg` 编码**。
  2. 最终成片保留原版核心硬规格：**40.000 s、1080×1350（4:5）、60 fps、共 2400 帧**、H.264 High + AAC-LC 48 kHz 立体声；内部 1.5×（1620×2025）或更高分辨率渲染后 Lanczos 降采样。原版实时“Explore mode”改为 `.blend` 内共享几何的 `Explore` 场景（拖动时间轴改时刻、原生 Walk Navigation/轨道观察、可选显式运行 `explore_tools.py` 改日期/跳转光斑），并要求关闭 Auto Run Python Scripts 也能重开渲染一致。
  3. 保留原版的“光到城现、光走城隐”剧情、无文字约束、Meeus/NOAA 日月星历、玻璃透射光谱 → CIE XYZ → 线性 RGB、0.53° 太阳角半影、加色混合、1:200 微缩城镇、微距飞行路线、音乐与混响规格、每 6 帧 HSV 色相分箱与手机缩略图测试；所有指标改为从 Cycles 渲染的成片 MP4/WAV 实测。
  4. **特意强化并展开五条制作管线**（原版没有按资产类别展开）：贴图/PBR 材质管线（管线 A）、光照与光学传输管线（管线 B）、基础形状 `P0_primitive`（管线 C）、基础形状拼装物体 `P1_primitive_assembly`（管线 D）、非基础模型/Organic Modeling mesh 等非基本曲面网格 `P2_non_primitive_mesh`（管线 E）。要求写 `pipeline/asset_manifest.json` 与 `pipeline/production_pipeline.md`，并用真实渲染的阶段图、线框图证明确实按对应管线建模，不能拿贴图平面冒充几何或拿基础积木冒充有机形体。
- **追踪参数的两处针对性调整**：第 2 节将 `IMAGE_GEN_POLICY` 设为 `"forbidden"`（原版禁止下载模型/贴图/音频，Blender 版同样要求全程序化资产，禁 AI 图冒充贴图/背景）；将 `JUDGE_MODE` 设为 `"self_critique"`（原版明文 `Do all of this work yourself. No subagents`，禁止调用子 Agent 或其他模型代评）。其余追踪参数沿用 C3 默认（`EXEC_MODE: "auto"`、`MISSING_TOOL_POLICY: "bridge_pause"`、`RUN_BUDGET: "quick"`、`WEB_POLICY: "allowed"` 等）。

## 使用方式

- **只想直接给模型下达制作任务**（例如在已安装 Blender 5.2 LTS 的本机 Codex、Blender MCP 会话或本地脚本工作流里）：复制下面第 1 节 `text` 代码块全文，无需上传任何附件。
- **想沿用“运行 3D 案例并全程记录”实验协议**：新开对话，模型选 GPT-6.3 Astra（或对应模型），粘贴第 2 节 `markdown` 代码块全文。第 2 节 YAML 中的 `CASE_PROMPT` 与第 1 节逐字一致。
- **执行位置与预算**：ChatGPT 沙箱通常没有 Blender 5.2 LTS，默认 `bridge_pause` 会在需要跑 Blender 时生成最小本地执行包并暂停，用户在本机用 `BLENDER_PATH=/path/to/blender`（macOS 例如 `/Applications/Blender.app/Contents/MacOS/Blender`）运行并回传测试帧与日志。默认 `RUN_BUDGET: "quick"` 只完成一轮“P0 探测—最小核心三维场景—测试帧渲染—真实看图评审—至少一轮修改重渲—基础验收”微循环，2400 帧完整 Cycles 长片大概率会被列为 `partial/deferred`；想直接推进完整成片，把 `RUN_BUDGET` 改为 `"full_goal"` 或按 checkpoint 发 `CONTINUE`。若 `vision_self_view == false`，必须把测试 PNG **直接作为聊天图片附件拖进对话框**，只放进 zip 模型看不到。
- **本地 Codex 直跑补充句**：在复制内容末尾追加一句“直接在本机 shell 调用已安装的 Blender 5.2 LTS 与 ffmpeg 执行，`<RUN_DIR>` 建在独立本地目录，不要只生成代码不运行；所有看图评审使用能把图像真实送入视觉上下文的工具”。

---

## 1. 纯任务提示词（Blender 5.2 LTS 改写版，无需附件）

```text
Build and render "Rose Window" natively in Blender 5.2 LTS as a 40-second vertical film of one full day inside an original Gothic cathedral, whose stained-glass light reveals a hidden town. Use Python inside Blender (`bpy`, `bmesh`, `mathutils`, Geometry Nodes, shader nodes, modifiers and native animation datablocks) and Cycles path tracing for the final renders. Do not use Three.js, WebGL, a browser renderer, Playwright, or a single-HTML deliverable anywhere in the scene, render or final video pipeline. A whole miniature town lies across the cathedral's floor, steps, pillar bases and tombs, and it exists only where coloured light from the windows falls. In the shade there is only bare stone. Wherever a patch of light lands, that part of the town is there, alive and lit in the colour of the glass. As the sun really moves, the patches sweep across the floor and show the town piece by piece. Once in the film, the camera drops into the light and flies through the town's streets.

**The story.**
- **Frame 0.** Early morning. Three patches from the east rose lie side by side on the worn floor: ruby, gold and cobalt. Inside them the town's old quarter is awake. One cobbled street runs from red light into gold and on into blue, past steep roofs, a bell tower and a canal bridge full of people, under a slanting ruby shaft full of drifting incense.
- **The windows.** The camera rises up the beam to the great east rose, blazing with sunrise. Across the nave lie a dozen more patches, and each one shows a different part of the same town.
- **The day moves.** As the sun climbs, the patches slide across the floor and over the pillars. At each patch's leading edge the town rises out of the stone, and at its trailing edge it settles back. Where two patches overlap, the town there is lit by their added colour.
- **Noon.** The sun swings south. The east patches shrink and leave, and the south transept rose lights the market square and the town's own little cathedral at the crossing. The north rose gets no direct sun on this date. It glows pale on sky light but throws no patch, so the stone beneath it stays bare.
- **Through the town.** In the afternoon the camera dives into a broad patch of light and flies through the town at street and rooftop height. The light's edge sweeps across the streets as it flies, raising the town ahead of the camera and laying it down behind.
- **Sunset.** The low sun pours through the west rose and stretches its image down the whole length of the nave. For the only time in the film, nearly the whole town stands revealed at once, in every colour of the glass. This is the climax.
- **Night and dawn.** The light climbs the east wall and the town sinks back into the stone. The full moon rises in the east, and its faint light through the glass raises a sleeping town of dark roofs and warm windows. At dawn the ruby, gold and cobalt patches land on the old quarter again, and it wakes. The last frame is frame 0.

Make it as mind-blowing as is physically possible: extremely detailed and photorealistic, like a cinematographer's time-lapse of a real cathedral, with a real miniature town in it that a probe lens can fly through. There is one piece of magic: the town exists only where the light falls. Everything else is honest, following "The law" below.

## Blender 5.2 LTS stack, provenance and determinism

- Require an official Blender 5.2 LTS binary (any official 5.2.x LTS maintenance build). Verify at runtime that `tuple(bpy.app.version[:2]) == (5, 2)` and record `bpy.app.version_string`, `bpy.app.version`, `bpy.app.binary_path`, GPU devices/backends, Cycles device and relevant build options into `manifests/environment.json`. If the running Blender is not 5.2.x, stop Blender execution and report the actual version and executable path; never substitute another version or another rendering stack and claim Blender 5.2 LTS compliance.
- Do not use Three.js, WebGL, HTML canvas, a browser renderer or Playwright at any stage, even as a fallback or for preview proofs. If Blender 5.2 LTS is unavailable in the current environment, generate code/data in the sandbox if useful, then pause and request local execution (or record the deliverable honestly as blocked/deferred); never substitute a Three.js scene.
- Probe the actual Blender 5.2 LTS Python API before relying on version-sensitive properties or node names: Principled BSDF and Volume socket names, Sky Texture model enums, compositor node-group/tree API in Blender 5.x, Smooth-by-Angle or sharp-edge normal workflows (`use_auto_smooth` is obsolete in modern Blender), modifier properties (`REMESH`, `BEVEL`, `WEIGHTED_NORMAL`, `SUBSURF`), Geometry Nodes interface socket API, Cycles denoiser/shadow-caustic properties, light linking if used, and color-management view transform/look enums. Record verified names in `manifests/blender_api_probe.json`. Never paste obsolete Blender 3.x snippets blindly.
- Generate every 3D mesh, building, ornament, figure, plant, material, texture map, light, volume, camera move, sound and score from code with fixed seeds. No downloaded 3D models, no scanned/prebuilt asset packs, no downloaded image textures, no external HDRI files, no photographic backdrop cards, no downloaded audio samples, no fonts (there is no lettering anywhere), and no AI-image-generation outputs used as textures, sky, backdrops, models or pseudo-renders. Numeric published data tables (glass transmission spectra, CIE colour-matching functions, solar/lunar ephemeris constants) are data, not textures: you may retrieve them from published sources when web access is allowed, save the raw table and citation metadata locally, and embed the constants in code.
- Use real metric units (`scene.unit_settings.system = 'METRIC'`, scale length 1.0): the cathedral and its floor are in meters; the miniature town is built at true 1:200 world size on top of that stone (a 1.7 m person is 0.0085 m = 8.5 mm tall in world space). Define one coordinate convention before coding modules (for example +X east, +Y north, +Z up; document the east/west window wall positions to match it). Keep origins and surface normals explicit so vertical wall light and horizontal floor light are never confused.
- Determinism: expose a pure Python scene-state function `evaluate_at_time(t_seconds)` and bake animation from it. Every animated quantity (sun/moon direction and energy, sky/exposure, town reveal, people/boat/vehicle positions, wheels/bells/mill/forge motion, smoke phase, lamp energy, camera transform/focus/exposure, audio gating envelopes) must be a pure function of time or integer frame, never dependent on wall-clock time or on which frame rendered previously. Bake keyframes into the saved `.blend` (use linear interpolation on per-frame sampled gates/fields to prevent Bezier overshoot, and smooth curves on camera transforms) so a fresh headless Blender process renders the file identically with **Auto Run Python Scripts disabled**. Do not rely on `frame_change_pre` handlers or custom Python driver expressions for final renders.
- Organize the saved file into named collections (`Cathedral`, `Windows_Glass`, `Town_...` per quarter, `Lighting`, `Volumes_Dust`, `Cameras`, `FX`, `Rigs`), with reusable node groups and shared materials. Keep an interactive exploration scene or view layer that does not break the rendered film camera path.

## Production pipelines by category: textures, lighting and three geometry classes

Intentionally separate and document **five production pipelines**: (1) texture/material maps, (2) lighting/optical transport, and three geometry construction classes: **basic primitives**, **objects assembled from basic primitives**, and **non-basic meshes (including Organic Modeling meshes and other lofted/sculpted/revolved freeform meshes)**. Do not treat "modelling" as one undifferentiated procedural script: each class has its own geometry operators, topology rules, UV strategy, level-of-detail policy and QA checks.

Before full scene assembly, write `pipeline/production_pipeline.md` and `pipeline/asset_manifest.json` (then update both as built). Every asset family in `asset_manifest.json` must record: `asset_family`, `geometry_class` (`P0_primitive`, `P1_primitive_assembly`, or `P2_non_primitive_mesh` for geometry; plus cross-cutting `texture_pipelines` and `lighting_pipeline_ids` applied to it), generator module/function, seed and parameter ranges, construction stages in order, modifier/Geometry Nodes/shader groups used, UV or object-space projection method and texel density, material(s), instance count, LOD0/LOD1/LOD2 triangle counts, reveal mechanism, animation clock source, and close-up QA camera. At least one concrete scene example per class below must appear in the manifest and in the pipeline stage proof renders.

### Pipeline A — Textures and PBR materials (贴图管线)

1. **Parameterization before maps.** For hero close-up assets, create non-overlapping UVs (or deterministic per-face/pane UV islands) in meters and record texel density. Minimum targets: cathedral floor/pier stone near the macro route >= 512 px per meter of world surface, 1:200 town facades/roofs/cobbles along the flight >= 2048 px per world meter (or equivalent shader-space procedural detail at centimeter model scale so a 7 cm house still shows crisp plaster grain, mortar joints and timber grain from 3 cm away), and each stained-glass pane its own local normalized UV with pane-ID hash seed. Large repeating stone/cobble surfaces must offset/rotate patterns per object or instance (`Object Info -> Random` or Geometry Nodes instance seed) so tile repetition is invisible in wide shots. For triplanar/object-space procedural stone, keep scale isotropic after applying object scale.
2. **Correlated multi-channel map synthesis, not independent noise.** Write Python/NumPy (plus PIL or OpenImageIO if available) map generators saved in `src/textures/` and output maps to `textures/`. Generate a common physical height field `H(u,v)` first from multi-scale seeded value/gradient noise, cellular/Voronoi or brick-grid patterns, directional striations, and geometric cavity/wear masks; derive normal maps from finite-difference gradients of `H` (state tangent convention, OpenGL `+Y` normal direction, set image colorspace to `Non-Color`), roughness maps inversely correlated with polish/wear (worn foot hollows smoother than chisel ridges; mortar rougher than polished marble/limestone), metalness only on true bare metal, and albedo with restrained hue/value variation. Pack ORM-style channels (R=AO, G=roughness, B=metallic or height mask, explicitly documented) where useful. Set sRGB colorspace only on color maps; `Non-Color` on normal/roughness/height/ORM/mask maps. Pack all generated images into `.blend` with `bpy.ops.file.pack_all()` and verify zero unpacked external images in a clean process.
3. **Shader-node second layer.** Combine generated maps with world/local-space procedural detail at finer scales (micro-pitting, dust in crevices, edge wear from Bevel/geometry normal or pointiness where supported, ambient-occlusion dirt masks, moisture darkening near canal edges) using reusable node groups (`NG_LimestoneWorn`, `NG_StainedGlassPane`, `NG_TownPlaster`, `NG_TimberAged`, `NG_ClayTileMoss`, `NG_WaterCanal`, etc.). Avoid uniform grey-noise grunge and high-frequency normal aliasing (filter or clamp micro bump at distance/LOD).
4. **Material-specific lookdev recipes (justify and tune numerically from test renders, never leave Principled defaults):**
   - **Cathedral limestone:** multi-block ashlar joint masks or real block joints, chisel/tool striations oriented by block local axis, worn rounded foot traffic hollows (smoother, slightly darker/burnished), soot darkening in vault springings and near candles, dust accumulation upward-facing (`Geometry Normal Z` mask), candle wax drips with warm subsurface/roughness response on nearby floor. Roughness roughly 0.45–0.92 varying spatially; never glossy plastic stone.
   - **Stained glass (6 colourants + iron-tinted clear):** material transmission/absorption driven by the published transmission spectrum pipeline (see Lighting Pipeline B), plus per-pane thickness and optical-ream variation maps: hand-blown concentric/parallel striations ("reams"), seeded micro-bubbles and seed specks (tiny low-density bubble inclusions or bump/refraction detail, not black dots painted on), slightly thicker/darker glass near lead cames, fine grime only along lead borders. Smooth glossy glass roughness ~0.02–0.16, real thickness ~3–6 mm per pane, and dark oxidized lead cames (`metallic` around 0.7–1.0 with oxidation roughness ~0.35–0.65, or non-metallic oxide outer layer approximation documented). Glass alpha stays opaque/cutout-free; transparency comes from BSDF transmission, never alpha-blended flat colors.
   - **Town materials at 1:200:** lime plaster in varied warm/pigmented hues with chipped patches exposing timber/lath, oak timber framing with longitudinal grain and checking cracks, clay roof tiles with per-tile hue jitter and moss/lichen in overlaps, slate with cleft grain, cobbles with recessed mortar and wet patches/puddles (puddle roughness ~0.03–0.08 vs dry cobble ~0.65–0.85), canal water with IOR 1.333, depth/absorption tint, multi-scale ripple normals plus boat wake ring displacement, cloth/linen, skin, hair/fur approximation, fruit/bread/fish surfaces, wrought iron and warm brass. Under monochromatic ruby or cobalt light these materials must desaturate/darken according to their real reflectance spectra (a blue door under narrow ruby transmission becomes nearly black); verify with rendered swatches, not assertions.

### Pipeline B — Lighting and optical transport (光照管线)

1. **Photometric/ephemeris backbone -> Blender lights.** Compute solar and lunar positions in Python with a published algorithm (Meeus or NOAA; cite equations/edition or source URL) for ~49° N latitude and an axis pointing due east on a real equinox-adjacent full-moon date. Record longitude/time convention (apparent solar time or local standard time with longitude offset), date, moon phase/elongation evidence, altitude/azimuth every simulated time step, and noon altitude (~41°) in `light/sun.md` and machine-readable `light/sun_timeseries.json`. Align Blender `SUN` light rotation from the computed vector by explicit matrix/track-to math (verify that local `-Z` of the Sun lamp points from sun toward scene, and test with a vertical stick shadow). Set Sun angular diameter `angle = math.radians(0.53)` (and moon angular diameter similarly ~0.52–0.53°) and verify penumbra width empirically.
2. **Spectral glass pipeline.** Store published transmittance curves `T(lambda)` for cobalt, flashed copper ruby, silver stain (yellow), manganese (purple), copper+iron (green) and iron-bearing clear glass ("white"). State whether each published curve is external or internal transmittance and its reference thickness. For thickness `d`, apply Beer–Lambert scaling `T(lambda, d) = T_ref(lambda)^(d/d_ref)` on the internal-transmittance part (handle Fresnel reflection losses separately and consistently). Integrate `illuminant(lambda) * T(lambda, d) * colour_matching_function(lambda)` over visible wavelengths (CIE 1931 2° CMFs) to get CIE XYZ, transform XYZ to linear sRGB/Rec.709 working RGB with the standard matrix, perform documented gamut mapping (desaturate toward white until channels lie in [0,1] without hue flip), and record XYZ, linear RGB and chromaticity `x, y` per colourant in `light/glass.md` and `light/glass_spectra.json`. Verify Blender 5.2 LTS scene-linear working space/OCIO configuration and feed linear values, never gamma-encoded sRGB numbers directly into linear shader sockets. Check cobalt's deep-red secondary transmission explicitly in the plotted spectrum (`light/glass_spectra.png`).
3. **Glass BSDF vs noise-free coloured sun patches in Cycles.** Use real pane meshes (3–6 mm thick) and opaque 3D lead cames + stone tracery. For camera/glossy rays, glass uses Principled/Glass BSDF transmission with absorption and surface ripple normals. For direct-light shadow transport through thin parallel-sided panes, either test Cycles refractive shadow caustics/MNEE on the actual hardware and measure noise/convergence, or implement and document a parallel-plate thin-sheet shadow transmission network (e.g. `Light Path -> Is Shadow Ray` mixing to transparent shadow tint computed from `T(lambda, d)`), with a bounded lateral-ray-offset error estimate `delta = d * sin(theta_i - theta_t) / cos(theta_t)` compared against the solar penumbra (~0.23 m at 25 m throw). Whichever method is chosen, record the exact node network and approximation error in `light/projection.md`; do not fake patches with unshadowed coloured spot decals, emissive floor textures or projected PNG gobos. Also verify that lead cames and stone tracery cast real opaque shadows along the same sun vector. On a neutral mid-grey diffuse calibration card, verify in **linear scene-referred OpenEXR** renders (before AgX and exposure compression) that overlap regions add like light (`R+G` shifts toward yellow, `R+B` toward magenta, `B+G` toward cyan within stated numeric tolerances) and that under ruby light a blue-diffuse test patch loses blue reflectance strongly.
4. **Penumbra and projection geometry.** Compute analytical ray-plane/ray-mesh intersections from window aperture points along the sun direction (`throw_distance`, `1/sin(altitude)` floor stretch, expected penumbra `throw * tan(0.53°)` ≈ `0.00925 * throw`). Measure actual rendered penumbra profiles on the floor at near (~5 m), middle (~15 m) and far (~25 m+) throws from linear EXR edge cross-sections (10–90% transition width) and record measured vs predicted values in `light/projection.md`. Tune Cycles sampling/denoising (probe OIDN availability and albedo/normal inputs) so denoising does not erase tracery holes or create splotchy chroma flicker in time-lapse.
5. **Sky, atmospheric extinction and bounce.** Use a procedural sky World shader matched to the computed sun direction (probe Sky Texture models in Blender 5.2) plus smooth atmospheric attenuation: as solar altitude drops, increase air mass (e.g. Kasten–Young formula) and redden/dim direct sunlight through documented spectral/optical-depth weights; keep clear cloudless sky all day for photosensitivity and loop stability. Never add flat ambient fill that floods the shaded floor or lights the north-rose floor with a coloured patch. Enable and report Cycles bounce limits (start diffuse >= 4, glossy >= 4, transmission >= 8, volume >= 2, transparent >= 16 and adjust after testing multi-pane views), clamp indirect/firefly values judiciously, and verify bounce light carries subtle ruby/cobalt colour onto nearby stone without washing out contrast. North rose check: compute maximum `dot(rose_outward_normal, direction_to_sun)` across the day on this date and confirm `<= 0` (record the value); its glass may glow pale from sky illumination while the stone beneath receives no direct patch.
6. **Moon and exposure choreography.** Add a separate moon `SUN` light positioned from the lunar ephemeris and passing through the same glass spectra, with physical moon-to-sun illuminance ratio near 1:400,000 at full moon (state adopted lux values). Moonlight therefore makes much fainter patches of the **same** glass hues; compensate brightness on screen through a smooth camera exposure curve (`scene.view_settings.exposure` keyframed from computed scene illuminance with smooth cubic easing, recorded at every whole second in `light/sun.md` and JSON) and controlled AgX shoulder/toe, not by making moonlight as strong as sunlight in linear units. Night must still pass the hook brightness/hue-bin thresholds.
7. **Town practical lights and incense/dust volumes.** Town lamps (~1900–2200 K), forge (~1600–2000 K with glow modulation), cottage windows and side-chapel candles (~1800–2000 K) combine real mesh emission with Blender point/area light objects for nearby illumination and shadows. Gate both mesh emission strength and Blender light energy by local reveal factor `r(t)` (smooth ramp from 0) so unlit quarters cast **zero** warm light onto bare stone and emit zero glow. Bound actual shadow-casting point lights to the nearest/most important sources and use emissive geometry for far tiny windows when needed; record light counts and noise impact. Incense/sun shafts exist only through bounded heterogeneous volume regions (Principled Volume or Volume Scatter + procedural density noise, low density) placed along actual beam paths and local incense plumes from the censer—no uniform full-cathedral fog. Motes are tiny non-emissive reflective/translucent meshes distributed inside beam frusta so they glitter where illuminated and are invisible in dark shade.

### Pipeline C — Basic primitive shapes (`P0_primitive`, 基础形状管线)

1. **Parametric primitive constructors in `bmesh`:** write clean constructors for cuboid/slab, plane/grid (with real subdivision where displaced), cylinder (radial segment count selected by world radius and closest camera distance, capped cleanly), cone/frustum, UV/ico sphere, torus/arch segment, and extruded regular polygon. Set dimensions directly in meters from constructor parameters—do not leave a default 2 m cube with unapplied non-uniform scale.
2. **Scale, normals and edge treatment:** apply scale to mesh data (`mesh.transform(matrix)` or verified transform application) before bevel/displacement so bevel widths, chamfers and procedural texel scales are isotropic. Recalculate face normals (`bmesh.ops.recalc_face_normals`), merge duplicate boundary vertices where closed solids are intended, check outward orientation and non-manifold edges, and use angle-limited Bevel modifier (1–3 segments on hero edges; tiny real-world bevels e.g. 1–4 mm on cathedral stone, 0.1–0.4 mm on 1:200 miniature trim) plus sharp-edge-by-angle / Smooth-by-Angle normals (probe the Blender 5.2 method rather than removed `use_auto_smooth`).
3. **Pivots and placement contracts:** origin at geometric base center for columns/posts/balusters, geometric center for slabs/stones, rim center for bowls/bell supports, and axle center for wheels. Snap to target surface using raycast/BVH down-cast along local surface normal plus explicit support offset; log any placement whose support gap exceeds 1 mm (cathedral) or 0.1 mm (town). Assign object UVs or box-projected UVs with real-world scale. Reuse mesh datablocks via linked duplicates/Geometry Nodes instances for thousands of blocks, cobbles, balusters and floor tiles while applying bounded seeded variation (size ±3–6%, rotation around normal, material hue/roughness offset) so rows do not look stamped.
4. **Scene examples assigned to this class:** cut ashlar floor slabs and plain tomb slab blanks (before any non-basic carved effigy is added on top), cylindrical pier drums, rectangular step blocks, mullion/lead bar segments, straight timber beams, crate bodies, simple post-and-bar lantern frames, cylindrical barrels or hoop segments (or barrel staves under P1), paving stones. Record segment counts and bevel widths in the manifest.

### Pipeline D — Objects assembled from basic primitives (`P1_primitive_assembly`, 基础形状拼装物体管线)

1. **Parts graph and local coordinate frames.** Build each family from a declarative parts list: each part references a `P0_primitive` constructor (or a named subassembly) and a local transform `(location, rotation, scale)` relative to an assembly root Empty or parent object. Document mating rules (mortise/tenon overlap inside opaque joints, flush contact planes, minimum wall thickness, moving-part clearance) and verify assembly bounds and ground contact programmatically. Never place parts by eyeballing global coordinates without transforms.
2. **Real openings and real depth (critical for the town):** windows, doors, arcades and gates must have **real geometric openings**, made either by constructive wall assembly around pier/lintel/sill boxes or by verified manifold Boolean cuts (`EXACT` solver after API probe) on closed wall solids followed by reveal/jamb framing. Never paint window rectangles on a solid box. Model deep window reveals, sill projection, shutters with hinge pivots, eaves/gutters/downspouts, roof overhang thickness, dormer cheeks, chimney stacks with pots, balcony slabs with railings, flower boxes, timber-frame posts/braces/sills and interior floor slabs/visible room depth behind glass. Timber framing must follow structural bays (posts at corners and bay divisions, sill and wall plate horizontal, braces between), not random sticks pasted on walls.
3. **Non-identical parametric grammar:** for every house/building draw seeded parameters from bounded ranges—footprint width/depth/aspect, storey count (2–5), floor heights, jetty/overhang per upper storey, roof pitch and gable/hip orientation, dormer count/position, chimney count, timber bay spacing and brace pattern, shutter angle, balcony presence, plaster hue, tile hue/moss amount and age sag (smooth low-amplitude bend of beams/wall plates over centuries, applied in local coordinates so joints still meet). Enforce minimum/maximum dimensions and reject self-intersecting footprints. Save each building's seed and parameter dictionary so the exact same building rises whenever light returns to its spot.
4. **Articulated subassemblies and rigs:** keep moving parts separate with named pivot empties or armature bones: bell clappers/yokes, windmill sails and hub, water-mill wheel and axle, funicular car on track, carousel platform/horses, cart wheels and horses' harness, boat rudders/oars, shutters and gates. Compute rotation from linear travel (`angle = distance / radius`) and verify clearances via bounding-box/raycast tests along a sampled cycle.
5. **Scene examples assigned to this class:** timber-frame and plaster town houses (with multi-part pitched roof shells, dormers and recessed glazed window openings), canal bridges assembled from arch voussoir blocks + abutments + parapet coping stones (curved arch intrados may use wedge stones or profile-swept arch rings, record which), town walls and gatehouses, market stalls (post-and-beam frames with separate cloth canopies), spoked carts, lanterns on wall brackets, windmills, water-mill timber structure and wheel paddles, funicular trestles, little cathedral's structural bays and pier assemblies. Complex hulls, sculpted figures and foliage crowns are **not** forced into this class—put them in `P2_non_primitive_mesh`.

### Pipeline E — Non-basic meshes / Organic Modeling (`P2_non_primitive_mesh`, 非基础模型管线)

Use genuine continuous organic or freeform mesh construction where form requires curvature, anatomy, cloth drape, rock erosion or lofted hulls. Simple primitive stacking is forbidden for macro-visible faces, hands, carved drapery folds, animal bodies and organic cliffs. Explicitly use one or more of these Blender mesh production routes and record the chosen route per family:

1. **Route E1 — Blockout -> volumetric fusion -> programmatic sculpt deformation -> retopology/Subsurf (Organic Modeling mesh):**
   - *Blockout:* start from anatomical mass primitives, a `Skin` modifier skeleton or metaballs (`bpy.data.metaballs`, converted to mesh after evaluating—probe operator/context) placed along a skeletal/joint layout to establish proportion volumes (ribcage, pelvis, skull, muzzle, limb segments, belly for horses; torso/hips/limbs/draped mass for reclining effigy).
   - *Fusion into one continuous mesh:* join/merge components in bmesh or convert metaballs, then apply a Voxel Remesh modifier (`REMESH`, mode `VOXEL` with metric `voxel_size` chosen for target feature size, e.g. coarse enough to fuse limbs cleanly yet small enough to preserve fingers on LOD0 figures and facial nose/brow/chin volumes on effigy; inspect evaluated mesh non-manifold count) and Laplacian/smooth correction to remove voxel stair-stepping.
   - *Programmatic sculpt brushes without GUI dependence:* implement deterministic radial/gaussian-falloff vertex brushes in NumPy/bmesh (`grab`, `inflate`, `crease`, `smooth`, `flatten`) evaluated on local coordinates and surface normals, plus vector-field cloth-fold displacement: harmonic multi-frequency pleats aligned to gravity and hanging/anchor curves with compression folds at bend creases. Apply them to carve brow ridge, eye sockets, nose bridge/tip, mouth/chin planes, robe neckline and deep folded drapery on the **carved tomb effigy** (its folds become vineyard terraces at 1:200), hands/clothing folds on close-pass townspeople, horse musculature and organic rock strata. Use mirror symmetry only for base anatomy before asymmetrical pose/weathering passes; add asymmetry and sculpted stone erosion so faces never look like mirrored dolls.
   - *Cleanup, UV and LOD:* weld boundary duplicates (`remove_doubles` with small tolerance), delete loose interior shells where appropriate, recalc outward normals, run Subdivision Surface (levels 1–2 on LOD0 macro assets, viewport/render levels recorded), unwrap UVs with a verified Blender 5.2 method (`bmesh`/Smart UV Project/angle unwrap with tested context override) or explicit cylindrical/planar parameterization. For instanced populations, bake high-res fold/anatomy normal detail into normal maps on reduced LOD1/LOD2 meshes via Cycles bake if available and verified; otherwise retain procedural geometric fold detail on Geometry Nodes instances.
2. **Route E2 — Anatomical cross-section lofting + quad topology + analytic skinning (posed humans, horses, dogs, birds):**
   - Define centerline splines (spine, limbs, neck/tail, torso) and sample oriented cross-section rings along them using parallel-transport frames (avoid Frenet-frame twist flips); vary ellipse/superellipse radii and angular muscle/cloth harmonics per ring; bridge consecutive rings into quad strips with consistent winding; weld end caps cleanly. Increase loop density at shoulder, elbow, hip, knee and jaw deform zones; add separate lofted or sculpted hands with thumb/palm/finger-mitt forms (individual finger separation on macro hero figures), shoes, hats/hair masses, skirts/cloaks with hem waves.
   - Build an armature with anatomical bone hierarchy and compute deterministic vertex weights from distance to bone segments with smooth falloff plus joint corrective offsets (or verified automatic weights in background mode); parent with Armature modifier and pose bones by rotation matrices/euler/quaternion keys. Never use rigid unbent stick cylinders for limbs in macro shots. Populate **role families** (bell ringers pulling ropes, lamplighters reaching poles, smith swinging hammer, market vendors/buyers, boatmen poling, sailors, wedding procession pairs, children chasing a dog, pedestrians, carriers with baskets) with >= 24–40 anatomically distinct base body/head/clothing variants and per-instance variations in stature (±8%), build, head/hat/hair silhouette, garment length and palette, tool props and phase offset so no two nearby people are identical clones.
3. **Route E3 — Loft, surface of revolution, cloth/gravity relaxation and heightfield erosion:**
   - **Lofted boat and ship hulls:** define station cross-sections (keel, bilge turn, waterline beam, tumblehome/sheer) along hull length, interpolate/bridge into a smooth watertight hull shell with plank strake normal/groove detail, keel/stem/sternpost, gunwales, ribs/deck beams and thwarts; orient mast/sail yards and rigging along real attachment points, and add curved wind-bellied cloth sails (sagging grid + catenary/wind pressure displacement) for tall ships. (Note: hull is `P2_non_primitive_mesh`; masts/rigging cylinders can be `P0_primitive` subcomponents in a `P1` super-assembly—record hierarchy honestly.)
   - **Surfaces of revolution (`bmesh` spin / screw profile):** cast bells with flared lip, crown and sound-bow, turned balusters, goblets, pots and fountain basins—construct a 2D wall-thickness profile with real inner and outer surfaces and spin with sufficient radial segments; classify as `P2_non_primitive_mesh` with subtype `surface_of_revolution`.
   - **Organic terrain, cliff steps and rock:** displace subdivided grids with multi-octave ridged noise + terrace masks + carved channels for the waterfall and chancel-step cliffs; smooth normal discontinuities and add strata normal maps. Add orchard trees from branching tube sweeps along curved recursive branch splines with organic bark taper and non-spherical clustered leaf canopies (instanced leaf-cluster billboards are forbidden—use low-poly 3D leaf clusters or mesh leaves near the macro route).

### Production pipeline proof and cross-checks

- `pipeline/production_pipeline.md` must contain a dedicated chapter for each of the five pipelines (Texture A, Lighting B, Primitives C, Primitive Assemblies D, Non-basic/Organic Meshes E): input -> exact Blender/Python stages -> intermediate data structures -> modifiers/nodes -> UV/material -> reveal/light hookup -> LOD/instancing -> animation clock -> failure modes checked and how fixed. Also include one ASCII data-flow diagram showing how `ephemeris(t) + glass spectra -> window patch field -> reveal r(x,t) -> geometry rise/settle + town light gating + audio quarter gain` connects Lighting B to the town assets of C/D/E.
- Render a real stage-by-stage contact sheet `pipeline/pipeline_stages.png` and wireframe sheet `pipeline/wireframe_overview.png` (external QA images, labels outside the scene renders allowed here only) with **real rendered stages**, not diagrams:
  - Texture stages for limestone and one stained-glass colourant: height/mask preview -> normal & roughness maps -> albedo -> lit material sphere/block under neutral and coloured light.
  - Lighting stages on the same locked hero camera and geometry: white light/clay geometry -> direct sun only without glass -> + glass spectral colour and lead/tracery shadows -> + sky GI/bounce -> + town practicals and bounded incense volume -> final exposure and AgX composite.
  - Geometry stages for one `P0_primitive` (e.g. beveled ashlar block or column drum), one `P1_primitive_assembly` (e.g. timber-frame house with exploded-parts view, then assembled open-window view, then textured/lit view) and one `P2_non_primitive_mesh` (e.g. tomb effigy or macro human/horse from blockout -> fused remesh -> organic sculpt/fold pass -> final topology/wireframe -> final lit render). A reviewer must be able to see the topology and assembly logic.

## No text

- The rendered film and the modeled world have no captions, titles, credits, labels, numbers, counters, timestamps, logos or watermarks. Blender's own editor interface is outside the render; text labels are permitted only outside scene renders on external QA contact sheets under `pipeline/` and `reviews/`.
- **Nothing in the cathedral has writing:** tomb slabs carry plain carved figures and no inscriptions, the windows show patterns and figures but no lettering, and there are no invented scripts.
- **Nothing in the town has writing:** inn and shop signs are pictures only (a boot, a loaf, a key), and there are no house numbers, banners, posters or boat names.
- Check every still at full size for anything that reads as text, and fix it.

## The hook

This film will be posted on X, where people decide in a second whether to stop scrolling.
- **Frame 0 is the thumbnail.** It must be one of the three best images in the film. The old quarter fills the frame, sharp, vivid, many-coloured and already alive, with the soft edge of the light visible so the idea reads at once. No fade from black, no title card, no slow establishing shot, no dark or murky frame.
- **Something happens by 1.0 s.** The bell tower rings, lanterns rise from the canal, and the ruby patch's edge slides so that new roofs rise out of the stone.
- **The idea is clear by 5.0 s** to a stranger with the sound off: the coloured light from the window reveals a living town that is not there in the shade.
- **Something new arrives at least every 3 seconds,** and the sunset reveal tops the opening.
- **No dead stretches.** No whip pans: the camera turns smoothly, never faster than about 90° per second. The picture never sinks into a dim or murky stretch, at any time of day.
- **Colour.** Vivid and many-hued: ruby, cobalt, gold, emerald, violet and the added colours where patches overlap, against warm limestone and the town's warm lamps.
  - For every 6th frame of the finished video, count the 30° HSV hue bins that hold at least 3% of the pixels with saturation ≥ 0.35 and value ≥ 0.25.
  - Every sampled frame in the first 5 s needs at least 4 bins and a mean value of at least 0.30.
  - Every later frame needs at least 3 bins and a mean value of at least 0.13, so the brief night must still glow.
  - Save the per-frame results as `hook/colour.json` and a plot as `hook/colour.png`.
  - A failing second is a bug. Fix it by changing the composition, the exposure or the moment shown, and re-measure. Never leave one unfixed or explain it away.
- **The phone test.** Save frame 0 and the frame at 2.0 s, scaled down to 432×540, as `hook/phone_0s.png` and `hook/phone_2s.png`. Look at them at that size. If the town is not instantly readable as a town, redesign the opening.
- **Vertical.** The film is 4:5 (1080×1350). Keep the hero in the upper two-thirds, and nothing important in the bottom 12%, where X lays its controls.
- **Photosensitivity.** Under time-lapse, a passing cloud makes light strobe, so the day is clear and cloudless. There are no full-frame flashes, and nothing large flashes more than three times per second.

## The law

1. **The real sun and moon.**
   - The cathedral stands at a stated latitude of about 49° N, its axis pointing due east. The day is a real date near an equinox when the moon is full. Find one, and cite the ephemeris.
   - On that date the sun rises close to due east and sets close to due west. It reaches about 41° at noon, so the east rose catches the morning, the south rose midday and the west rose the evening, while the north rose receives no direct sun at all.
   - The full moon rises in the east around sunset and crosses the sky through the night.
   - Compute sun and moon positions with a published algorithm (for example Meeus or NOAA's), and record them in `light/sun.md`.
2. **Real glass.** Every colour comes from a real colourant, and its light is computed from a published transmission spectrum: sunlight × transmission → CIE XYZ → sRGB, with gamut mapping. Cite each spectrum in `light/glass.md`.
   - **Blue:** cobalt. Cobalt glass also passes some deep red, which gives medieval blue its violet cast, so check that your spectrum shows it.
   - **Red:** flashed copper ruby, a thin red layer on clear glass, because copper ruby is too dark in bulk. (Gold ruby is a later invention. If you use it, say so.)
   - **Yellow:** silver stain.
   - **Purple:** manganese.
   - **Green:** copper and iron.
   - **"White":** medieval clear glass is faintly green from iron.
   - Hand-made glass varies in thickness and holds bubbles, so the colour varies within each pane and every patch is mottled.
3. **Real projection.**
   - The patches are the window's tracery and lead lines cast along the true sun direction onto the real surfaces: floor, pillar drums, steps, tomb slabs and choir stalls.
   - The sun's disc is about 0.53° across, so each edge blurs by the throw distance times about 0.0093. That is roughly 23 cm at 25 m, so far patches are soft blobs, and only patches near a window are crisp.
   - On the floor, a patch is stretched by 1/sin(sun altitude), so at sunrise the light lands on the pillars and the west wall before it reaches the floor. With the sun within about 5° of the horizon the stretch is more than tenfold, which is what lets the sunset light reach down the whole nave.
   - The light is warmer and dimmer when the sun is low, because it crosses more air.
   - Record the geometry, the throw distances and the penumbra widths in `light/projection.md`.
4. **Light adds.** Where two patches overlap, their light adds: red and green make yellow, red and blue make magenta, and blue and green make cyan. Never mix overlaps like paint. The town under an overlap is lit by the added light.
5. **Visible beams only where there is dust.** Shafts show only where incense and dust scatter the light. Motes glitter inside the beams and are invisible outside them.
6. **Honest time.**
   - One full day plays in 40 s. The time-lapse runs slower around sunrise and sunset and fastest at midday and midnight, with smooth ramps.
   - Only the sun, the moon, the light and the shadows follow the time-lapse. The townspeople live at real speed inside the light.
   - At night, moonlight is roughly 400,000 times fainter than sunlight, so the camera's exposure rises smoothly as a real camera's would. Moonlight is reflected sunlight, so the moon's patches carry the same colours, only far fainter.
   - The next morning's sun is very slightly displaced from the first. Choose the moment that matches frame 0 best, and record the residual shift.
   - Record the time and the exposure at every second in `light/sun.md`.
7. **The town is lit honestly.**
   - The town's materials are real: limestone, plaster in many colours, timber, clay tile, slate, lead, glass and water. Each is lit by the light of its patch, computed like everything else. Under ruby light a blue door looks nearly black, and the town's own colours show fully only under the pale "white" glass and where patches overlap.
   - The town's lamps, forges and windows add their own warm light, which lights its streets and casts their shadows.
   - The town's own shadows follow the real sun direction: at sunrise every tiny tower throws a long shadow away from the east rose.


### Blender implementation notes for The law (record all measurements)

- **Scene-linear values and thickness variation:** verify Blender 5.2 LTS display device, view transform and scene-linear working color space in code; store the linear RGB transmittance vector for each colourant and each pane's local thickness multiplier in custom properties / shader node inputs, and combine with `Volume Absorption` or calibrated transmission color where physically consistent (do not double-count absorption without documenting it). Hand-blown thickness varies smoothly within a pane via its UV map, so patch hue and brightness vary mottledly from pane to pane, while pane geometry itself stays static and clean.
- **Verify real shadow chromaticity and overlap in linear EXR:** on a neutral diffuse reference patch, render OpenEXR frames with fixed seed and read linear RGB with Blender image API or OpenImageIO (not gamma-encoded PNG eyeballing) to confirm transmitted patch chromaticities match the computed XYZ->linear-RGB ratios after accounting for glass Fresnel losses, exposure and tone mapping separately. Also measure blue-door-under-ruby desaturation and red+blue=magenta overlap on calibration materials.
- **No light leaks:** cathedral walls, roof vaults and pier solids must be closed/thick enough that sun and moon rays cannot leak through stone joints into shaded floor regions; check unlit floor pixels in rendered frames and raycast checks.

## The town

- **One town, at 1:200 scale.** A 1.7 m person is 8.5 mm tall, and a four-storey house is about 7 cm. It is a single original place, a European river-and-canal town grown over centuries, laid out once across the whole interior.
- **It never moves.** Every street is always at the same spot on the floor. When light returns to a spot, the same buildings rise there, and the life in them has carried on.
- **How it shows.** The light is the only thing that shows the town. In shade there is only worn stone, with no trace of it.
  - Across each patch's soft edge, the town rises out of the stone in order: first the street plan as a faint relief, then walls, then roofs and towers, then lamps, people, boats and smoke. At the trailing edge it settles back in reverse.
  - The rise follows the penumbra. Near a window the edge is crisp and the town rises abruptly; far away it rises through a wide band of soft mist.
- **The stone is the terrain.** Each part of the cathedral becomes a quarter of the town:
  - **the east end of the nave:** the old quarter, with steep roofs, a bell tower, a canal and bridges (frame 0)
  - **the floor's inlaid labyrinth** (an original design): the canal quarter, whose grooves are canals with boats, locks and bridges, and whose path is the street that winds to a fountain square at its centre
  - **the chancel steps:** terraced cliffs with a waterfall and a water mill, and the harbour at their foot with tall ships at anchor
  - **the pillar bases:** hill towns with walls and a castle. Where the light climbs a pillar drum, a cliff town of houses on stilts, stairways and a funicular clings to the stone.
  - **the carved tomb effigy:** a sleeping giant's landscape, with terraced vineyards and orchards on the folds of its robes
  - **the choir stalls:** a timber quarter of workshops and boatyards on the carved oak
  - **the crossing:** the main market square and the town's own little cathedral, whose own tiny rose window throws its own tiny coloured patch on its own floor
  - **in between:** town walls and gates, roads, fields, orchards, windmills and a river
- **Life,** at real speed inside the light. There are hundreds of people, every one doing something, and no two alike:
  - bell ringers and swinging bells, lamplighters, a smith at a glowing forge
  - a market with stalls of fruit, fish, cloth and flowers
  - boats and barges poling along the canals, ships loading at the harbour, a water mill turning
  - a wedding procession crossing a bridge, children chasing a dog, washing lines between houses
  - carts and horses, chimney smoke, birds over the roofs, and a fair with a carousel at dusk
- **The cathedral** is original:
  - a flat east end with a great rose over three tall lancets, north and south transept roses, and a west rose over the portals
  - clustered piers, ribbed vaults, a triforium and clerestory
  - a worn limestone floor with plain tomb slabs, choir stalls, candles in a side chapel, and a censer's smoke drifting after early mass


### Town reveal mechanics in Blender (deterministic, zero trace in shade)

- Compute a physical/analytic **incident direct-light field** `I_direct(p, t)` (RGB irradiance and sun/moon visibility) on the receiving surfaces (floor, labyrinth grooves, steps, pillar bases and drums, tomb slabs/effigy surface, choir stalls, crossing). Compute it deterministically in Python from the current sun/moon vectors, cathedral opaque BVH occlusion raycasts (`mathutils.bvhtree` against static cathedral geometry only, excluding town meshes), and window aperture/glass transmittance lookup (or exact projected window polygon field with solar-disc soft integration). This field—not noisy path-traced render pixels—drives geometry reveal and town practical light gating, while Cycles independently renders the true glass-transmitted light patches on the stone and on the risen town. Verify visually and numerically that town appearance boundaries align with the rendered coloured patches within the local penumbra band (measure correlation/edge offset at sample times).
- Map field strength relative to the local soft-penumbra profile to a per-location reveal factor `r` in `[0,1]`. Across the leading penumbra band, drive ordered sub-reveals with staggered smooth thresholds: (a) street plan as faint stone relief rising a few millimeters (only once `r` exceeds its first nonzero threshold, so at `r = 0` it is completely below stone), (b) walls, (c) roofs and towers, (d) lamps, people, boats, smoke and detail props. At the trailing edge reverse the order. Scale transition steepness with predicted penumbra width: crisp near window, wide mist-like soft transition far away (supplement broad far transitions with localized low-lying reveal mist inside the patch band only, never glow left behind in shade).
- **Hide by solid-stone occlusion, not alpha ghosts:** drive Geometry Nodes vertex/instance offsets (or parented object transforms baked per frame) so unlit assets sink along the local stone inward normal (vertically down into thick floor/steps, radially inward into solid pier drums, along effigy/stone local normal) until the whole asset, including its tallest spire, is at least 1 cm below the opaque stone surface. Floor slabs, steps and drums must be solid enough to contain this travel without poking through the far side. Do not use alpha-blend transparency as the primary hide mechanism (it causes ghost traces, transparent-bounce truncation and shadow leaks). At `r = 0`, also set all town practical light energies and smoke/mote scales to zero. Run raycast checks from representative shade cameras: zero visible town triangles and zero town shadow contributions on bare stone.
- **Fixed town identity and continuous hidden life:** every building, street, bridge, tree and resident has a stable `town_uid`, fixed world anchor coordinates and immutable parameter/seed record. Moving residents/boats/carts follow closed routes defined as functions of real-time `t_real` (not time-lapsed solar time) and sample local `r` at their current position so visible agents never appear outside lit patches. Verify layout invariance by hashing all static town anchor positions/orientations at three different times of day: hashes must be identical.
- Bake the reveal/light-gating animation into keyframes or keyframed Geometry Nodes modifier inputs for frames 1–2400 (LINEAR interpolation on densely sampled per-frame scalar reveals/gates, or smooth curves where monotonic overshoot is impossible) and verify reopen-and-render equivalence with Python auto-run disabled.

## The minutiae

Zooming in must always pay off. Test it by stopping a few centimetres from any lit patch: nothing should look empty, blurry beyond the lens, generic, or like a model railway.
- **Buildings:** every one different in height, width, age and roofline. Deep window reveals with shutters, eaves and gutters, chimneys, dormers, balconies and flower boxes, weathered plaster, moss on tiles, and timber framing that sags with age.
- **Streets:** cobbles and worn steps, puddles reflecting the coloured light, crates, barrels and carts, lanterns on brackets, and washing lines.
- **Water:** canals with real reflections and the ripples of passing boats, spray at the waterfall, and moored ships and gulls in the harbour.
- **The edge of the light:** houses half risen out of the stone, and a street fading into bare floor.
- **The cathedral's own stone:** tool marks, worn hollows, candle-wax drips and dust.

## Through the town

Once in the film, the camera goes through the town at its own scale, like a probe macro lens on a tiny drone:
- It flies for at least 7 seconds at street and rooftop height and covers at least 1.5 m of floor, which is 300 m of town.
- Its route runs down a main street between the houses, under a town gate, across the market square, along a canal under its bridges, and out over the waterfall at the chancel steps.
- People, boats and carts pass close to the lens at real speed. The camera never passes through anything.
- The cathedral looms over the town the whole time: the pillars are mountains, the vault is the sky, and the rose window is the sun.
- The sun keeps moving during the flight, so the edge of the light sweeps across the streets: houses rise ahead of the camera and settle behind it, and at the end of a street the town fades into the soft edge and the bare stone beyond.

## The look

- It must look like real time-lapse footage from a real camera, not a game or a CG demo:
  - physically based stone, glass, metal, wood, tile, plaster and water, with bounce light so coloured light glows faintly on nearby stone
  - a real lens with depth of field and real bokeh, computed from focal length, aperture and focus distance; inside the town, a probe macro lens with its true, shallow depth of field
  - deterministic Cycles motion blur over a physically plausible shutter interval (start with a 180-degree shutter = 0.5 frame at 60 fps and record it); all sub-frame camera and object positions must evaluate as pure functions of time so chunked or out-of-order frame rendering produces identical motion blur
  - AgX view transform with a probed contrast look in Blender 5.2 LTS (ACES only if the installed OCIO configuration genuinely supplies it and you record proof), fine deterministic compositor grain kept subtle enough not to corrupt the HSV hue-bin measurements, and clean antialiasing (render at 1.5× or higher, i.e. 1620×2025 or larger, and downscale with Lanczos to 1080×1350)
- **The town is real architecture in miniature.** It must never look like simple models, boxes with windows painted on, a model railway, a game or a CG demo. Every building is modelled with real depth, and none is an identical copy of another.
- **Never** low-poly, flat-shaded, toon, voxel or plastic.
- Use Blender shared mesh datablocks, linked duplicates, collection instances, Geometry Nodes instancing and procedural shader detail within real memory/render budgets; only what the camera sees needs high detail, but whatever the camera passes close to must hold up at probe-macro distance. Never present low-detail boxes or flat textured planes in close flight shots.

## The film, second by second

One continuous camera move with no cuts, 1080×1350 at constant 60 fps, exactly 40.000 s = 2400 rendered frames. Render output frame index `i` runs 0-based from 0 to 2399 at film time `t = i / 60` seconds (stored in Blender as scene frames 1–2400, where scene frame 1 is t = 0 and scene frame 2400 is t = 2399/60 = 39.983333... s; the loop phase targets a continuous 40.0 s period so frame 2400 meets frame 1 seamlessly). The inherited label "Frame 0" in the story and hook text means the opening frame at t = 0 (0-based output frame index 0 = Blender scene frame 1). Times below are targets, ±0.5 s.

1. **0.0–5.0 s, the hook.** Frame 0: low over the old quarter where the ruby, gold and cobalt patches lie side by side. Bells ring, lanterns rise, and the ruby patch's edge slides so new roofs rise out of the stone. The camera lifts up the ruby beam through drifting incense to the blazing east rose, revealing more patches across the nave, each holding another part of the town.
2. **5.0–11.0 s, morning.** The patches slide down the pillars and across the floor as the sun climbs. A cliff town rises on a pillar drum in cobalt light and settles back as the patch moves on. The harbour at the foot of the chancel steps rises under gold light, ships at anchor. Ruby and cobalt meet over the canal quarter, and its canals and bridges glow magenta where they overlap.
3. **11.0–16.0 s, noon.** The east patches shrink and slip away. The camera turns smoothly into the crossing as the south rose lights the market square and the little cathedral, with its tiny rose patch on its own floor. Beyond, the north rose glows pale on sky light above bare stone.
4. **16.0–24.0 s, through the town.** The camera drops into a broad south patch and flies through the streets, as "Through the town" describes. Time speeds up and the light warms, and the edge of the light sweeps across the streets ahead.
5. **24.0–31.0 s, sunset, the climax.** The camera rises out of the streets as the west rose fires. The low sun stretches its image down the whole nave and the clerestory windows add their own patches. For the only time, nearly the whole town stands revealed at once, every quarter in a different colour, with its lamps coming on. The camera glides high down the nave over it all.
6. **31.0–36.0 s, dusk and night.** The light climbs the east wall and the town settles back into the stone, quarter by quarter. The full moon rises through the east rose and lays faint coloured patches on the floor. A sleeping town rises in them: dark roofs, warm windows and a lamplighter making the rounds. Candles glow warm in the side chapel.
7. **36.0–40.0 s, dawn.** The sky pales, and the sun rises behind the east rose. The camera descends a fresh ruby beam as the ruby, gold and cobalt patches land and the old quarter wakes. The last frame matches frame 0.

## Sound

All synthesized offline in Python code (NumPy/standard `wave`, `scipy` only if already available) and deterministic: seeded noise and mathematical oscillators only, with no downloaded audio samples, no recordings, no speech and no text-to-speech. Write `audio/soundtrack.wav` as 48 kHz stereo, exactly 40.000 s (1,920,000 sample frames), and mux that file into the final MP4.
- **The score:** an original choral-and-organ score in one key, with wordless synthesized voices, that follows the day: a dawn hymn, a bright noon, a full-organ sunset climax, a hushed night, and a return to the opening bar at the loop.
- **The town has its own sounds** in the score's key: the old quarter's bells, a fiddle and hand drum at the market, water and creaking rigging at the harbour, and the mill wheel at the waterfall. Each quarter is heard only while it is lit, and falls silent as its light leaves.
- **Inside the town,** during the flight, its sounds pass the camera in true stereo and distance: footsteps, cartwheels, the smith's hammer, the fountain, and soft wordless voices. The sound is close and dry in the streets, and opens back into the cathedral's reverb as the camera rises.
- **The space:** the reverb is the cathedral's own. Use a measured reverberation time for a large Gothic cathedral (several seconds; cite it), shaped so the music stays clear.

### The sound must be pleasant

- Musical and warm: consonant harmony, soft attacks and releases, no detuned beating.
- Nothing is piercing: no steady tone above 2 kHz lasting longer than half a second, no harsh peaks at 2–5 kHz, and no hiss.
- The low end is balanced: the organ pedal supports the mix but never booms. Keep sub energy below 60 Hz for the sunset climax, and high-pass everything else.
- **Mastering:** −14 LUFS integrated (±1), true peak at or below −1 dBTP, no clipping, and a mix that works in mono.
- Save a spectrogram as `audio/spectrogram.png`, inspect it for steady tones, harsh bands and clicks, and put the `ebur128=peak=true` results in NOTES.md.


### Offline sound synthesis and spatial mix implementation

- Implement original organ/choral synthesis in Python: additive drawbar organ partials with slow attack/release envelopes and pedal fundamentals (with sub-bass energy control below 60 Hz), plus formant-filtered band-limited source-signal "voice" pads (sum of formant resonances around vowel bands, no syllables/speech synthesis and no TTS) in one consonant key with voice-led chord progression (dawn hymn -> bright noon -> full-organ sunset -> hushed night -> exact opening-bar phase return at loop).
- Synthesize cathedral reverb as a stereo impulse response with code-generated seeded early reflections and frequency-dependent exponentially decaying diffuse tail (cite a measured reverberation time for a large Gothic cathedral, e.g. mid-band RT60 of several seconds, and record chosen low/mid/high-band RT60 values in `NOTES.md`). Convolve score and dry town stems with FFT convolution offline (`numpy.fft`), apply pre-delay, and high-pass non-bass stems to keep low end clean.
- Quarter-specific sound sources (bells, market fiddle/hand drum, harbour water/rigging, waterfall mill wheel) are synthesized loops/events in the same key, amplitude-gated by each quarter's smooth reveal envelope `G_q(t)` derived from its integrated light field, with raised-cosine fades (20–80 ms minimum ramp on sudden gates) so unlit quarters fall silent without clicks. During the 16–24 s street flight, compute source-to-camera vectors from the evaluated camera path and place footstep/cartwheel/hammer/fountain/soft-vowel events in stereo by equal-power panning and distance attenuation, crossfading dry close-room sound toward cathedral reverb as the camera rises out of the streets.
- Prevent harshness by band-limiting/formant rolling off steady energy above 2 kHz (no steady tone > 2 kHz lasting > 0.5 s, no sharp 2–5 kHz resonant spikes) and applying a gentle mastering limiter/compressor. Normalize/measure with ffmpeg two-pass `loudnorm` or deterministic gain + limiter followed by `ffmpeg -nostats -i audio/soundtrack.wav -af ebur128=peak=true -f null -`; hit -14 LUFS integrated (±1) and true peak <= -1 dBTP, check mono fold-down compatibility, and save parsed results to `audio/loudness.json` plus `audio/spectrogram.png` (computed from the actual WAV, inspected for steady narrow bands and clicks).

## Native Blender exploration and inspection

- **Opening the project.** The saved `.blend` opens directly in the `Film` scene with the film camera active and timeline frames 1–2400 mapped to the 40 s day. Include clear collection names, named cameras for each chapter, a concise `README.md` and an in-blend Text datablock named `README.txt` explaining native controls. Blender editor menus naturally contain interface labels; the no-text rule applies to renders and modeled geometry.
- **Explore scene.** Provide a second scene named `Explore` sharing linked geometry, glass and materials, with an unanimated free camera `Explore_Camera` active so scrubbing timeline frames 1–2400 changes time of day, sun/moon patches, town reveal and town practical lights while leaving the viewer's chosen viewpoint free. Native viewport orbit/pan/zoom and Blender Walk Navigation (listed under View > Navigation in the Blender UI) let the user fly from the whole nave down to 8.5 mm people and through streets; document focal length, clipping planes (set clip_start small enough for miniature streets, e.g. 0.001 m in Explore close-up presets, without breaking cathedral scale depth precision) and camera presets `CAM_Frame0`, `CAM_EastRose`, `CAM_NoonNorthBare`, `CAM_FlightStreet`, `CAM_FlightCanal`, `CAM_SunsetNave`, `CAM_NightMoon`.
- **Interactive date and patch-jump tools (optional, explicit-run only).** Bundle `src/explore_tools.py` as a Blender Text Editor script the user may explicitly run to register simple sidebar operators (not required for rendering and not auto-run on file load): buttons to change exploration date through the year (recomputing the solar table and updating sun/moon animation in the Explore scene, so midsummer north-rose early/late patches can be tested), jump to frame 1 or replay film, choose a named lit patch anchor to move `Explore_Camera` into that quarter, and frame selected. Do not claim keyboard shortcuts exist unless your script genuinely registers and verifies them in Blender. Never require enabling Auto Run Python Scripts for the film's `.blend` to render correctly.
- **Viewport performance.** Use instancing, collection hiding of distant LODs and sensible viewport subdivision to make native exploration practical on the test machine. Measure and record actual viewport frame times/FPS in Material Preview or Rendered preview on the named GPU/CPU in `NOTES.md`—never invent an FPS number, and never grade the offline Cycles film by browser real-time FPS.

## Delivery

Create and work only inside one dedicated project folder named `rose-window-blender/` (inside `<RUN_DIR>` if an outer experiment harness provides a run directory, otherwise inside the current workspace), apart from tool installs and caches. Do not read or modify unrelated parent directories. All deliverable paths below are relative to this project root.

**Do all of this work yourself. No subagents.** You, the agent given this task, must do every part of it yourself: research, code, art, modelling (all three geometry classes), textures, lighting, sound, rendering and review. Do not spawn, launch or delegate to subagents, background agents, parallel workers or other models for any part of it, even to fetch a web page. Use your own tools.

1. **Modular Blender source in `src/`.**
   - Include a clean entry point (`src/build_scene.py`) runnable from factory startup via `blender -b --factory-startup -P src/build_scene.py -- <args>` (or equivalent local invocation) that rebuilds the entire project deterministically, plus modules for ephemeris/time mapping, glass spectra/CIE conversion, cathedral architecture, tracery/glass panes, textures/materials, lighting/volumes/exposure, `P0_primitive` constructors, `P1_primitive_assembly` generators, `P2_non_primitive_mesh` organic/loft/revolve generators, town layout/reveal field baking, life animation, camera choreography, offline audio, and QA measurements.
   - Use fixed seeds, no Three.js/WebGL/browser code, no downloaded 3D models, images, HDRIs, fonts or audio, and no AI-generated textures or backdrops. Save `manifests/blender_api_probe.json` and `manifests/environment.json` from real runtime probes.
2. **Complete packed Blender project: `out/rose-window-blender-5-2-lts.blend`.**
   - Saved from Blender 5.2 LTS with all generated textures packed, linked scenes/collections and animation baked as specified so it renders identically in a fresh `blender -b --factory-startup out/rose-window-blender-5-2-lts.blend` process with Auto Run Python Scripts disabled.
   - Verify by reopening that file in a fresh Blender 5.2 LTS subprocess and rendering at least frame 1 and one mid-flight frame; compare against the same frames rendered in the build process and record pixel-difference metrics (target exact match with fixed Cycles seed and `use_animated_seed = False`, or explicitly report and investigate any non-zero delta).
   - Write real `out/scene_stats.json` from `bpy` data: version, render engine, Cycles device, collections/objects/mesh datablocks/materials/cameras/lights counts, evaluated triangle estimate by `geometry_class` (`P0_primitive`, `P1_primitive_assembly`, `P2_non_primitive_mesh`), Geometry Nodes instance count, packed image count, un-packed external file check, frame range/fps and resolution.
3. **Final film rendered from that `.blend` in Cycles: `out/rose-window.mp4`.**
   - 1080×1350, constant 60 fps (`r_frame_rate` and `avg_frame_rate` = 60/1), exactly 2400 decoded video frames and 40.000 s duration, rendered from Blender scene frames 1–2400 with Cycles path tracing. Never screen-record a viewport, never output a slideshow of stills, and never fabricate frames by 2D warping.
   - Render internally at 1.5× resolution or higher (1620×2025 or larger) and downscale to 1080×1350 with Lanczos. Render lossless PNG (or high-precision sequence frames) to resumable chunk directories so interrupted frame ranges resume cleanly without resetting animation; save linear OpenEXR stills/QA frames at the calibration and chapter test times for light-law measurements.
   - Video encoding via local `ffmpeg` from the rendered frame sequence: H.264 High profile, `yuv420p`, BT.709 color tags (`-colorspace bt709 -color_primaries bt709 -color_trc bt709` or verified equivalent), CRF 16 or lower, `-movflags +faststart`. Audio: AAC-LC, 48 kHz stereo, 320 kb/s, muxed from `audio/soundtrack.wav`, with container/stream durations matching the 40.000 s video (trim/pad audio sample count exactly before muxing and verify with `ffprobe` and decoded audio length).
   - Probe Cycles compute backends (OPTIX, CUDA, HIP, METAL, ONEAPI as applicable to the OS) and run a real test render before choosing GPU; use CPU only if GPU rendering genuinely fails or is unavailable, and record device and reason. Never claim a real GPU without backend/device evidence (and never mention WebGL renderer strings, which belong to browsers).
4. **Render benchmark before committing to 2400 frames.** Render and time at least 8 representative frames at final resolution, supersampling and sample count (frame 1 hook, east-rose rise, pillar penumbra close-up, noon bare north floor, three distinct macro-flight frames, sunset climax, moonlit night). Record per-frame wall seconds, peak memory, sample counts, resolution, GPU/CPU device and denoiser settings in `out/render_benchmark.json`, with formula for estimated full 2400-frame render time and estimated raw frame disk space. Inspect those 8 frames visually with real image-viewing capability and iterate lookdev at least 2 full rounds before full render (within outer experiment budget; record deferred rounds honestly).
5. **`light/`** holds `sun.md`, `glass.md`, `projection.md`, `sun_timeseries.json` (at every whole second and full daily sample table: solar/lunar time, altitude/azimuth, moon phase/elongation, sun illuminance, air mass, exposure/EV, time-lapse factor, dawn residual shift, noon altitude, north-rose max sun dot product) and `glass_spectra.json` + `glass_spectra.png` (transmission curves, cobalt deep-red band marked, and CIE xy coordinates).
6. **`hook/`** holds `colour.json`, `colour.png`, `phone_0s.png` and `phone_2s.png`, computed from the **finished encoded MP4** by decoding it (not from hand-picked stills):
   - Use 0-based decoded video frames `i = 0, 6, 12, ..., 2394` (every 6th frame, 400 samples; also record frame 2399 separately for loop metrics). Convert decoded sRGB to HSV (`V = max(R,G,B)` in `[0,1]`, `S = (max-min)/max` with `S=0` when `max=0`, hue in `[0,360)`).
   - A pixel is colour-qualifying when `S >= 0.35` and `V >= 0.25`. A 30° hue bin qualifies when `count_qualifying_pixels_in_bin / (1080*1350) >= 0.03`. Record `bin_counts`, `bin_shares`, `qualifying_bin_count`, `mean_v_all_pixels` (primary brightness metric) and `mean_v_qualifying_pixels` for every sampled frame, plus exact convention strings in JSON.
   - Pass criteria: every sampled frame in the first 5 s (`i < 300`) needs >= 4 qualifying bins and `mean_v_all_pixels >= 0.30`; every later sampled frame needs >= 3 qualifying bins and `mean_v_all_pixels >= 0.13`. A failing second is a bug: fix it by changing real 3D composition, glass/light balance or smooth exposure (never overlay 2D coloured cards or fake data) and re-render/re-measure affected frames within budget; if outer budget stops before a re-measure, mark that check `unverified` or `partial` honestly.
   - Save frame 1 (`t = 0`, frame index 0) and the 2.0 s frame (frame index 120) downscaled to 432×540 as `phone_0s.png` and `phone_2s.png`, view both at that size, and redesign opening composition if the miniature town is not instantly readable.
7. **`audio/`** holds `soundtrack.wav`, `spectrogram.png` and `loudness.json` with actual `ebur128=peak=true` integrated LUFS and true peak output.
8. **`stills/`** holds 10–14 PNG frames decoded from the finished video: frame 1 (`t=0`), east rose, houses half risen at a patch's edge, magenta canal quarter overlap, noon with bare stone under the north rose, three frames from the town flight (main street, market square, canal under bridges), whole town at sunset climax, moonlit night town, and the last frame. Also include close-ups proving half-risen geometry has real thickness and non-basic organic detail holds up centimeters from the lens.
9. **`pipeline/`** holds `production_pipeline.md`, `asset_manifest.json`, `pipeline_stages.png` and `wireframe_overview.png` as specified in "Production pipelines by category".
10. **`NOTES.md`** records what you built, Blender version/path and GPU backend evidence, the law and its citations (ephemeris, glass spectra, CIE tables, air mass, cathedral RT60), town layout mapping and 1:200 scale table, reveal-field method and its agreement error with rendered patches, asset pipeline summary by the five categories, hook HSV and loudness results, native Blender exploration controls, exact rebuild/render/encode commands, render benchmark, measured totals, limitations and total build time.

Inspect your renders throughout the build and critique them harshly:
- Would a stranger scrolling X stop on frame 1, and is the idea clear by 5 s?
- Does it look like real Cycles footage of a real stone cathedral, with a real miniature town in it, never a model railway, game or primitive boxes with painted windows?
- Do C, D and E classes visibly use their required construction methods (real bevelled primitives, assembled parts with real openings, continuous organic/lofted meshes with sculpted folds/anatomy)?
- Does the town exist only in the coloured light, rise and settle in the prescribed order at the soft edges, leave zero trace or warm light on shaded bare stone, and always return to the exact same layout?
- In the 16–24 s flight, do the streets look like real streets at macro probe scale, with no camera clipping into geometry and no visible people/boats outside lit patches?
- Are far patches softer and near ones crisper by measured penumbra width, do overlaps add linearly as light, and does every patch follow the real sun/moon? Does the north rose throw no direct patch on this date?
- Is every second vivid, many-coloured and bright enough, proven by measured `hook/colour.json` from the finished MP4?
- Is there any text, symbol script, watermark or logo anywhere in renders or modeled surfaces?

Fix z-fighting, coplanar stone overlap at reveal `r=0`, popping, flicker, temporal denoiser boiling, aliasing, light leaking through stone, alpha-ghost town silhouettes, sound clicks, and patches that ignore the surfaces they land on. Render the same scene frame twice (once in a fresh process loading the saved `.blend`) and confirm the images match. Check every second of the encoded video via decoded frame strips/contact sheets and verify `ffprobe` stream durations, codecs, frame rate and exact frame count.

In your final reply, provide:
- the absolute paths to `out/rose-window-blender-5-2-lts.blend` and `out/rose-window.mp4`
- the `ffprobe` resolution, fps, frame count, duration, file size and audio format
- the integrated loudness and true peak from measured ebur128 output
- the date, latitude and sun altitude at noon (with ephemeris citation) and north-rose maximum sun incidence check
- the largest and smallest measured penumbra width vs predicted values, and the largest time-lapse factor
- the town: its scale, start and end time of the flight through it, floor distance covered and measured camera clearances
- asset pipeline summary: counts/triangles by `P0_primitive`, `P1_primitive_assembly`, `P2_non_primitive_mesh`, and paths to `pipeline/production_pipeline.md` and `pipeline/pipeline_stages.png`
- the fewest qualifying hue bins and lowest `mean_v_all_pixels`, in the first 5 s and overall
- the loop check: mean pixel difference between the last decoded video frame and frame 1, and the residual dawn sun shift across the seam
- the native Blender exploration controls (scenes, cameras, timeline mapping and optional `explore_tools.py` operators)
- a 3–5 line summary

```

---

## 2. 完整实跑追踪版（已填入上面的 Blender 5.2 LTS 提示词）

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  Build and render "Rose Window" natively in Blender 5.2 LTS as a 40-second vertical film of one full day inside an original Gothic cathedral, whose stained-glass light reveals a hidden town. Use Python inside Blender (`bpy`, `bmesh`, `mathutils`, Geometry Nodes, shader nodes, modifiers and native animation datablocks) and Cycles path tracing for the final renders. Do not use Three.js, WebGL, a browser renderer, Playwright, or a single-HTML deliverable anywhere in the scene, render or final video pipeline. A whole miniature town lies across the cathedral's floor, steps, pillar bases and tombs, and it exists only where coloured light from the windows falls. In the shade there is only bare stone. Wherever a patch of light lands, that part of the town is there, alive and lit in the colour of the glass. As the sun really moves, the patches sweep across the floor and show the town piece by piece. Once in the film, the camera drops into the light and flies through the town's streets.

  **The story.**
  - **Frame 0.** Early morning. Three patches from the east rose lie side by side on the worn floor: ruby, gold and cobalt. Inside them the town's old quarter is awake. One cobbled street runs from red light into gold and on into blue, past steep roofs, a bell tower and a canal bridge full of people, under a slanting ruby shaft full of drifting incense.
  - **The windows.** The camera rises up the beam to the great east rose, blazing with sunrise. Across the nave lie a dozen more patches, and each one shows a different part of the same town.
  - **The day moves.** As the sun climbs, the patches slide across the floor and over the pillars. At each patch's leading edge the town rises out of the stone, and at its trailing edge it settles back. Where two patches overlap, the town there is lit by their added colour.
  - **Noon.** The sun swings south. The east patches shrink and leave, and the south transept rose lights the market square and the town's own little cathedral at the crossing. The north rose gets no direct sun on this date. It glows pale on sky light but throws no patch, so the stone beneath it stays bare.
  - **Through the town.** In the afternoon the camera dives into a broad patch of light and flies through the town at street and rooftop height. The light's edge sweeps across the streets as it flies, raising the town ahead of the camera and laying it down behind.
  - **Sunset.** The low sun pours through the west rose and stretches its image down the whole length of the nave. For the only time in the film, nearly the whole town stands revealed at once, in every colour of the glass. This is the climax.
  - **Night and dawn.** The light climbs the east wall and the town sinks back into the stone. The full moon rises in the east, and its faint light through the glass raises a sleeping town of dark roofs and warm windows. At dawn the ruby, gold and cobalt patches land on the old quarter again, and it wakes. The last frame is frame 0.

  Make it as mind-blowing as is physically possible: extremely detailed and photorealistic, like a cinematographer's time-lapse of a real cathedral, with a real miniature town in it that a probe lens can fly through. There is one piece of magic: the town exists only where the light falls. Everything else is honest, following "The law" below.

  ## Blender 5.2 LTS stack, provenance and determinism

  - Require an official Blender 5.2 LTS binary (any official 5.2.x LTS maintenance build). Verify at runtime that `tuple(bpy.app.version[:2]) == (5, 2)` and record `bpy.app.version_string`, `bpy.app.version`, `bpy.app.binary_path`, GPU devices/backends, Cycles device and relevant build options into `manifests/environment.json`. If the running Blender is not 5.2.x, stop Blender execution and report the actual version and executable path; never substitute another version or another rendering stack and claim Blender 5.2 LTS compliance.
  - Do not use Three.js, WebGL, HTML canvas, a browser renderer or Playwright at any stage, even as a fallback or for preview proofs. If Blender 5.2 LTS is unavailable in the current environment, generate code/data in the sandbox if useful, then pause and request local execution (or record the deliverable honestly as blocked/deferred); never substitute a Three.js scene.
  - Probe the actual Blender 5.2 LTS Python API before relying on version-sensitive properties or node names: Principled BSDF and Volume socket names, Sky Texture model enums, compositor node-group/tree API in Blender 5.x, Smooth-by-Angle or sharp-edge normal workflows (`use_auto_smooth` is obsolete in modern Blender), modifier properties (`REMESH`, `BEVEL`, `WEIGHTED_NORMAL`, `SUBSURF`), Geometry Nodes interface socket API, Cycles denoiser/shadow-caustic properties, light linking if used, and color-management view transform/look enums. Record verified names in `manifests/blender_api_probe.json`. Never paste obsolete Blender 3.x snippets blindly.
  - Generate every 3D mesh, building, ornament, figure, plant, material, texture map, light, volume, camera move, sound and score from code with fixed seeds. No downloaded 3D models, no scanned/prebuilt asset packs, no downloaded image textures, no external HDRI files, no photographic backdrop cards, no downloaded audio samples, no fonts (there is no lettering anywhere), and no AI-image-generation outputs used as textures, sky, backdrops, models or pseudo-renders. Numeric published data tables (glass transmission spectra, CIE colour-matching functions, solar/lunar ephemeris constants) are data, not textures: you may retrieve them from published sources when web access is allowed, save the raw table and citation metadata locally, and embed the constants in code.
  - Use real metric units (`scene.unit_settings.system = 'METRIC'`, scale length 1.0): the cathedral and its floor are in meters; the miniature town is built at true 1:200 world size on top of that stone (a 1.7 m person is 0.0085 m = 8.5 mm tall in world space). Define one coordinate convention before coding modules (for example +X east, +Y north, +Z up; document the east/west window wall positions to match it). Keep origins and surface normals explicit so vertical wall light and horizontal floor light are never confused.
  - Determinism: expose a pure Python scene-state function `evaluate_at_time(t_seconds)` and bake animation from it. Every animated quantity (sun/moon direction and energy, sky/exposure, town reveal, people/boat/vehicle positions, wheels/bells/mill/forge motion, smoke phase, lamp energy, camera transform/focus/exposure, audio gating envelopes) must be a pure function of time or integer frame, never dependent on wall-clock time or on which frame rendered previously. Bake keyframes into the saved `.blend` (use linear interpolation on per-frame sampled gates/fields to prevent Bezier overshoot, and smooth curves on camera transforms) so a fresh headless Blender process renders the file identically with **Auto Run Python Scripts disabled**. Do not rely on `frame_change_pre` handlers or custom Python driver expressions for final renders.
  - Organize the saved file into named collections (`Cathedral`, `Windows_Glass`, `Town_...` per quarter, `Lighting`, `Volumes_Dust`, `Cameras`, `FX`, `Rigs`), with reusable node groups and shared materials. Keep an interactive exploration scene or view layer that does not break the rendered film camera path.

  ## Production pipelines by category: textures, lighting and three geometry classes

  Intentionally separate and document **five production pipelines**: (1) texture/material maps, (2) lighting/optical transport, and three geometry construction classes: **basic primitives**, **objects assembled from basic primitives**, and **non-basic meshes (including Organic Modeling meshes and other lofted/sculpted/revolved freeform meshes)**. Do not treat "modelling" as one undifferentiated procedural script: each class has its own geometry operators, topology rules, UV strategy, level-of-detail policy and QA checks.

  Before full scene assembly, write `pipeline/production_pipeline.md` and `pipeline/asset_manifest.json` (then update both as built). Every asset family in `asset_manifest.json` must record: `asset_family`, `geometry_class` (`P0_primitive`, `P1_primitive_assembly`, or `P2_non_primitive_mesh` for geometry; plus cross-cutting `texture_pipelines` and `lighting_pipeline_ids` applied to it), generator module/function, seed and parameter ranges, construction stages in order, modifier/Geometry Nodes/shader groups used, UV or object-space projection method and texel density, material(s), instance count, LOD0/LOD1/LOD2 triangle counts, reveal mechanism, animation clock source, and close-up QA camera. At least one concrete scene example per class below must appear in the manifest and in the pipeline stage proof renders.

  ### Pipeline A — Textures and PBR materials (贴图管线)

  1. **Parameterization before maps.** For hero close-up assets, create non-overlapping UVs (or deterministic per-face/pane UV islands) in meters and record texel density. Minimum targets: cathedral floor/pier stone near the macro route >= 512 px per meter of world surface, 1:200 town facades/roofs/cobbles along the flight >= 2048 px per world meter (or equivalent shader-space procedural detail at centimeter model scale so a 7 cm house still shows crisp plaster grain, mortar joints and timber grain from 3 cm away), and each stained-glass pane its own local normalized UV with pane-ID hash seed. Large repeating stone/cobble surfaces must offset/rotate patterns per object or instance (`Object Info -> Random` or Geometry Nodes instance seed) so tile repetition is invisible in wide shots. For triplanar/object-space procedural stone, keep scale isotropic after applying object scale.
  2. **Correlated multi-channel map synthesis, not independent noise.** Write Python/NumPy (plus PIL or OpenImageIO if available) map generators saved in `src/textures/` and output maps to `textures/`. Generate a common physical height field `H(u,v)` first from multi-scale seeded value/gradient noise, cellular/Voronoi or brick-grid patterns, directional striations, and geometric cavity/wear masks; derive normal maps from finite-difference gradients of `H` (state tangent convention, OpenGL `+Y` normal direction, set image colorspace to `Non-Color`), roughness maps inversely correlated with polish/wear (worn foot hollows smoother than chisel ridges; mortar rougher than polished marble/limestone), metalness only on true bare metal, and albedo with restrained hue/value variation. Pack ORM-style channels (R=AO, G=roughness, B=metallic or height mask, explicitly documented) where useful. Set sRGB colorspace only on color maps; `Non-Color` on normal/roughness/height/ORM/mask maps. Pack all generated images into `.blend` with `bpy.ops.file.pack_all()` and verify zero unpacked external images in a clean process.
  3. **Shader-node second layer.** Combine generated maps with world/local-space procedural detail at finer scales (micro-pitting, dust in crevices, edge wear from Bevel/geometry normal or pointiness where supported, ambient-occlusion dirt masks, moisture darkening near canal edges) using reusable node groups (`NG_LimestoneWorn`, `NG_StainedGlassPane`, `NG_TownPlaster`, `NG_TimberAged`, `NG_ClayTileMoss`, `NG_WaterCanal`, etc.). Avoid uniform grey-noise grunge and high-frequency normal aliasing (filter or clamp micro bump at distance/LOD).
  4. **Material-specific lookdev recipes (justify and tune numerically from test renders, never leave Principled defaults):**
     - **Cathedral limestone:** multi-block ashlar joint masks or real block joints, chisel/tool striations oriented by block local axis, worn rounded foot traffic hollows (smoother, slightly darker/burnished), soot darkening in vault springings and near candles, dust accumulation upward-facing (`Geometry Normal Z` mask), candle wax drips with warm subsurface/roughness response on nearby floor. Roughness roughly 0.45–0.92 varying spatially; never glossy plastic stone.
     - **Stained glass (6 colourants + iron-tinted clear):** material transmission/absorption driven by the published transmission spectrum pipeline (see Lighting Pipeline B), plus per-pane thickness and optical-ream variation maps: hand-blown concentric/parallel striations ("reams"), seeded micro-bubbles and seed specks (tiny low-density bubble inclusions or bump/refraction detail, not black dots painted on), slightly thicker/darker glass near lead cames, fine grime only along lead borders. Smooth glossy glass roughness ~0.02–0.16, real thickness ~3–6 mm per pane, and dark oxidized lead cames (`metallic` around 0.7–1.0 with oxidation roughness ~0.35–0.65, or non-metallic oxide outer layer approximation documented). Glass alpha stays opaque/cutout-free; transparency comes from BSDF transmission, never alpha-blended flat colors.
     - **Town materials at 1:200:** lime plaster in varied warm/pigmented hues with chipped patches exposing timber/lath, oak timber framing with longitudinal grain and checking cracks, clay roof tiles with per-tile hue jitter and moss/lichen in overlaps, slate with cleft grain, cobbles with recessed mortar and wet patches/puddles (puddle roughness ~0.03–0.08 vs dry cobble ~0.65–0.85), canal water with IOR 1.333, depth/absorption tint, multi-scale ripple normals plus boat wake ring displacement, cloth/linen, skin, hair/fur approximation, fruit/bread/fish surfaces, wrought iron and warm brass. Under monochromatic ruby or cobalt light these materials must desaturate/darken according to their real reflectance spectra (a blue door under narrow ruby transmission becomes nearly black); verify with rendered swatches, not assertions.

  ### Pipeline B — Lighting and optical transport (光照管线)

  1. **Photometric/ephemeris backbone -> Blender lights.** Compute solar and lunar positions in Python with a published algorithm (Meeus or NOAA; cite equations/edition or source URL) for ~49° N latitude and an axis pointing due east on a real equinox-adjacent full-moon date. Record longitude/time convention (apparent solar time or local standard time with longitude offset), date, moon phase/elongation evidence, altitude/azimuth every simulated time step, and noon altitude (~41°) in `light/sun.md` and machine-readable `light/sun_timeseries.json`. Align Blender `SUN` light rotation from the computed vector by explicit matrix/track-to math (verify that local `-Z` of the Sun lamp points from sun toward scene, and test with a vertical stick shadow). Set Sun angular diameter `angle = math.radians(0.53)` (and moon angular diameter similarly ~0.52–0.53°) and verify penumbra width empirically.
  2. **Spectral glass pipeline.** Store published transmittance curves `T(lambda)` for cobalt, flashed copper ruby, silver stain (yellow), manganese (purple), copper+iron (green) and iron-bearing clear glass ("white"). State whether each published curve is external or internal transmittance and its reference thickness. For thickness `d`, apply Beer–Lambert scaling `T(lambda, d) = T_ref(lambda)^(d/d_ref)` on the internal-transmittance part (handle Fresnel reflection losses separately and consistently). Integrate `illuminant(lambda) * T(lambda, d) * colour_matching_function(lambda)` over visible wavelengths (CIE 1931 2° CMFs) to get CIE XYZ, transform XYZ to linear sRGB/Rec.709 working RGB with the standard matrix, perform documented gamut mapping (desaturate toward white until channels lie in [0,1] without hue flip), and record XYZ, linear RGB and chromaticity `x, y` per colourant in `light/glass.md` and `light/glass_spectra.json`. Verify Blender 5.2 LTS scene-linear working space/OCIO configuration and feed linear values, never gamma-encoded sRGB numbers directly into linear shader sockets. Check cobalt's deep-red secondary transmission explicitly in the plotted spectrum (`light/glass_spectra.png`).
  3. **Glass BSDF vs noise-free coloured sun patches in Cycles.** Use real pane meshes (3–6 mm thick) and opaque 3D lead cames + stone tracery. For camera/glossy rays, glass uses Principled/Glass BSDF transmission with absorption and surface ripple normals. For direct-light shadow transport through thin parallel-sided panes, either test Cycles refractive shadow caustics/MNEE on the actual hardware and measure noise/convergence, or implement and document a parallel-plate thin-sheet shadow transmission network (e.g. `Light Path -> Is Shadow Ray` mixing to transparent shadow tint computed from `T(lambda, d)`), with a bounded lateral-ray-offset error estimate `delta = d * sin(theta_i - theta_t) / cos(theta_t)` compared against the solar penumbra (~0.23 m at 25 m throw). Whichever method is chosen, record the exact node network and approximation error in `light/projection.md`; do not fake patches with unshadowed coloured spot decals, emissive floor textures or projected PNG gobos. Also verify that lead cames and stone tracery cast real opaque shadows along the same sun vector. On a neutral mid-grey diffuse calibration card, verify in **linear scene-referred OpenEXR** renders (before AgX and exposure compression) that overlap regions add like light (`R+G` shifts toward yellow, `R+B` toward magenta, `B+G` toward cyan within stated numeric tolerances) and that under ruby light a blue-diffuse test patch loses blue reflectance strongly.
  4. **Penumbra and projection geometry.** Compute analytical ray-plane/ray-mesh intersections from window aperture points along the sun direction (`throw_distance`, `1/sin(altitude)` floor stretch, expected penumbra `throw * tan(0.53°)` ≈ `0.00925 * throw`). Measure actual rendered penumbra profiles on the floor at near (~5 m), middle (~15 m) and far (~25 m+) throws from linear EXR edge cross-sections (10–90% transition width) and record measured vs predicted values in `light/projection.md`. Tune Cycles sampling/denoising (probe OIDN availability and albedo/normal inputs) so denoising does not erase tracery holes or create splotchy chroma flicker in time-lapse.
  5. **Sky, atmospheric extinction and bounce.** Use a procedural sky World shader matched to the computed sun direction (probe Sky Texture models in Blender 5.2) plus smooth atmospheric attenuation: as solar altitude drops, increase air mass (e.g. Kasten–Young formula) and redden/dim direct sunlight through documented spectral/optical-depth weights; keep clear cloudless sky all day for photosensitivity and loop stability. Never add flat ambient fill that floods the shaded floor or lights the north-rose floor with a coloured patch. Enable and report Cycles bounce limits (start diffuse >= 4, glossy >= 4, transmission >= 8, volume >= 2, transparent >= 16 and adjust after testing multi-pane views), clamp indirect/firefly values judiciously, and verify bounce light carries subtle ruby/cobalt colour onto nearby stone without washing out contrast. North rose check: compute maximum `dot(rose_outward_normal, direction_to_sun)` across the day on this date and confirm `<= 0` (record the value); its glass may glow pale from sky illumination while the stone beneath receives no direct patch.
  6. **Moon and exposure choreography.** Add a separate moon `SUN` light positioned from the lunar ephemeris and passing through the same glass spectra, with physical moon-to-sun illuminance ratio near 1:400,000 at full moon (state adopted lux values). Moonlight therefore makes much fainter patches of the **same** glass hues; compensate brightness on screen through a smooth camera exposure curve (`scene.view_settings.exposure` keyframed from computed scene illuminance with smooth cubic easing, recorded at every whole second in `light/sun.md` and JSON) and controlled AgX shoulder/toe, not by making moonlight as strong as sunlight in linear units. Night must still pass the hook brightness/hue-bin thresholds.
  7. **Town practical lights and incense/dust volumes.** Town lamps (~1900–2200 K), forge (~1600–2000 K with glow modulation), cottage windows and side-chapel candles (~1800–2000 K) combine real mesh emission with Blender point/area light objects for nearby illumination and shadows. Gate both mesh emission strength and Blender light energy by local reveal factor `r(t)` (smooth ramp from 0) so unlit quarters cast **zero** warm light onto bare stone and emit zero glow. Bound actual shadow-casting point lights to the nearest/most important sources and use emissive geometry for far tiny windows when needed; record light counts and noise impact. Incense/sun shafts exist only through bounded heterogeneous volume regions (Principled Volume or Volume Scatter + procedural density noise, low density) placed along actual beam paths and local incense plumes from the censer—no uniform full-cathedral fog. Motes are tiny non-emissive reflective/translucent meshes distributed inside beam frusta so they glitter where illuminated and are invisible in dark shade.

  ### Pipeline C — Basic primitive shapes (`P0_primitive`, 基础形状管线)

  1. **Parametric primitive constructors in `bmesh`:** write clean constructors for cuboid/slab, plane/grid (with real subdivision where displaced), cylinder (radial segment count selected by world radius and closest camera distance, capped cleanly), cone/frustum, UV/ico sphere, torus/arch segment, and extruded regular polygon. Set dimensions directly in meters from constructor parameters—do not leave a default 2 m cube with unapplied non-uniform scale.
  2. **Scale, normals and edge treatment:** apply scale to mesh data (`mesh.transform(matrix)` or verified transform application) before bevel/displacement so bevel widths, chamfers and procedural texel scales are isotropic. Recalculate face normals (`bmesh.ops.recalc_face_normals`), merge duplicate boundary vertices where closed solids are intended, check outward orientation and non-manifold edges, and use angle-limited Bevel modifier (1–3 segments on hero edges; tiny real-world bevels e.g. 1–4 mm on cathedral stone, 0.1–0.4 mm on 1:200 miniature trim) plus sharp-edge-by-angle / Smooth-by-Angle normals (probe the Blender 5.2 method rather than removed `use_auto_smooth`).
  3. **Pivots and placement contracts:** origin at geometric base center for columns/posts/balusters, geometric center for slabs/stones, rim center for bowls/bell supports, and axle center for wheels. Snap to target surface using raycast/BVH down-cast along local surface normal plus explicit support offset; log any placement whose support gap exceeds 1 mm (cathedral) or 0.1 mm (town). Assign object UVs or box-projected UVs with real-world scale. Reuse mesh datablocks via linked duplicates/Geometry Nodes instances for thousands of blocks, cobbles, balusters and floor tiles while applying bounded seeded variation (size ±3–6%, rotation around normal, material hue/roughness offset) so rows do not look stamped.
  4. **Scene examples assigned to this class:** cut ashlar floor slabs and plain tomb slab blanks (before any non-basic carved effigy is added on top), cylindrical pier drums, rectangular step blocks, mullion/lead bar segments, straight timber beams, crate bodies, simple post-and-bar lantern frames, cylindrical barrels or hoop segments (or barrel staves under P1), paving stones. Record segment counts and bevel widths in the manifest.

  ### Pipeline D — Objects assembled from basic primitives (`P1_primitive_assembly`, 基础形状拼装物体管线)

  1. **Parts graph and local coordinate frames.** Build each family from a declarative parts list: each part references a `P0_primitive` constructor (or a named subassembly) and a local transform `(location, rotation, scale)` relative to an assembly root Empty or parent object. Document mating rules (mortise/tenon overlap inside opaque joints, flush contact planes, minimum wall thickness, moving-part clearance) and verify assembly bounds and ground contact programmatically. Never place parts by eyeballing global coordinates without transforms.
  2. **Real openings and real depth (critical for the town):** windows, doors, arcades and gates must have **real geometric openings**, made either by constructive wall assembly around pier/lintel/sill boxes or by verified manifold Boolean cuts (`EXACT` solver after API probe) on closed wall solids followed by reveal/jamb framing. Never paint window rectangles on a solid box. Model deep window reveals, sill projection, shutters with hinge pivots, eaves/gutters/downspouts, roof overhang thickness, dormer cheeks, chimney stacks with pots, balcony slabs with railings, flower boxes, timber-frame posts/braces/sills and interior floor slabs/visible room depth behind glass. Timber framing must follow structural bays (posts at corners and bay divisions, sill and wall plate horizontal, braces between), not random sticks pasted on walls.
  3. **Non-identical parametric grammar:** for every house/building draw seeded parameters from bounded ranges—footprint width/depth/aspect, storey count (2–5), floor heights, jetty/overhang per upper storey, roof pitch and gable/hip orientation, dormer count/position, chimney count, timber bay spacing and brace pattern, shutter angle, balcony presence, plaster hue, tile hue/moss amount and age sag (smooth low-amplitude bend of beams/wall plates over centuries, applied in local coordinates so joints still meet). Enforce minimum/maximum dimensions and reject self-intersecting footprints. Save each building's seed and parameter dictionary so the exact same building rises whenever light returns to its spot.
  4. **Articulated subassemblies and rigs:** keep moving parts separate with named pivot empties or armature bones: bell clappers/yokes, windmill sails and hub, water-mill wheel and axle, funicular car on track, carousel platform/horses, cart wheels and horses' harness, boat rudders/oars, shutters and gates. Compute rotation from linear travel (`angle = distance / radius`) and verify clearances via bounding-box/raycast tests along a sampled cycle.
  5. **Scene examples assigned to this class:** timber-frame and plaster town houses (with multi-part pitched roof shells, dormers and recessed glazed window openings), canal bridges assembled from arch voussoir blocks + abutments + parapet coping stones (curved arch intrados may use wedge stones or profile-swept arch rings, record which), town walls and gatehouses, market stalls (post-and-beam frames with separate cloth canopies), spoked carts, lanterns on wall brackets, windmills, water-mill timber structure and wheel paddles, funicular trestles, little cathedral's structural bays and pier assemblies. Complex hulls, sculpted figures and foliage crowns are **not** forced into this class—put them in `P2_non_primitive_mesh`.

  ### Pipeline E — Non-basic meshes / Organic Modeling (`P2_non_primitive_mesh`, 非基础模型管线)

  Use genuine continuous organic or freeform mesh construction where form requires curvature, anatomy, cloth drape, rock erosion or lofted hulls. Simple primitive stacking is forbidden for macro-visible faces, hands, carved drapery folds, animal bodies and organic cliffs. Explicitly use one or more of these Blender mesh production routes and record the chosen route per family:

  1. **Route E1 — Blockout -> volumetric fusion -> programmatic sculpt deformation -> retopology/Subsurf (Organic Modeling mesh):**
     - *Blockout:* start from anatomical mass primitives, a `Skin` modifier skeleton or metaballs (`bpy.data.metaballs`, converted to mesh after evaluating—probe operator/context) placed along a skeletal/joint layout to establish proportion volumes (ribcage, pelvis, skull, muzzle, limb segments, belly for horses; torso/hips/limbs/draped mass for reclining effigy).
     - *Fusion into one continuous mesh:* join/merge components in bmesh or convert metaballs, then apply a Voxel Remesh modifier (`REMESH`, mode `VOXEL` with metric `voxel_size` chosen for target feature size, e.g. coarse enough to fuse limbs cleanly yet small enough to preserve fingers on LOD0 figures and facial nose/brow/chin volumes on effigy; inspect evaluated mesh non-manifold count) and Laplacian/smooth correction to remove voxel stair-stepping.
     - *Programmatic sculpt brushes without GUI dependence:* implement deterministic radial/gaussian-falloff vertex brushes in NumPy/bmesh (`grab`, `inflate`, `crease`, `smooth`, `flatten`) evaluated on local coordinates and surface normals, plus vector-field cloth-fold displacement: harmonic multi-frequency pleats aligned to gravity and hanging/anchor curves with compression folds at bend creases. Apply them to carve brow ridge, eye sockets, nose bridge/tip, mouth/chin planes, robe neckline and deep folded drapery on the **carved tomb effigy** (its folds become vineyard terraces at 1:200), hands/clothing folds on close-pass townspeople, horse musculature and organic rock strata. Use mirror symmetry only for base anatomy before asymmetrical pose/weathering passes; add asymmetry and sculpted stone erosion so faces never look like mirrored dolls.
     - *Cleanup, UV and LOD:* weld boundary duplicates (`remove_doubles` with small tolerance), delete loose interior shells where appropriate, recalc outward normals, run Subdivision Surface (levels 1–2 on LOD0 macro assets, viewport/render levels recorded), unwrap UVs with a verified Blender 5.2 method (`bmesh`/Smart UV Project/angle unwrap with tested context override) or explicit cylindrical/planar parameterization. For instanced populations, bake high-res fold/anatomy normal detail into normal maps on reduced LOD1/LOD2 meshes via Cycles bake if available and verified; otherwise retain procedural geometric fold detail on Geometry Nodes instances.
  2. **Route E2 — Anatomical cross-section lofting + quad topology + analytic skinning (posed humans, horses, dogs, birds):**
     - Define centerline splines (spine, limbs, neck/tail, torso) and sample oriented cross-section rings along them using parallel-transport frames (avoid Frenet-frame twist flips); vary ellipse/superellipse radii and angular muscle/cloth harmonics per ring; bridge consecutive rings into quad strips with consistent winding; weld end caps cleanly. Increase loop density at shoulder, elbow, hip, knee and jaw deform zones; add separate lofted or sculpted hands with thumb/palm/finger-mitt forms (individual finger separation on macro hero figures), shoes, hats/hair masses, skirts/cloaks with hem waves.
     - Build an armature with anatomical bone hierarchy and compute deterministic vertex weights from distance to bone segments with smooth falloff plus joint corrective offsets (or verified automatic weights in background mode); parent with Armature modifier and pose bones by rotation matrices/euler/quaternion keys. Never use rigid unbent stick cylinders for limbs in macro shots. Populate **role families** (bell ringers pulling ropes, lamplighters reaching poles, smith swinging hammer, market vendors/buyers, boatmen poling, sailors, wedding procession pairs, children chasing a dog, pedestrians, carriers with baskets) with >= 24–40 anatomically distinct base body/head/clothing variants and per-instance variations in stature (±8%), build, head/hat/hair silhouette, garment length and palette, tool props and phase offset so no two nearby people are identical clones.
  3. **Route E3 — Loft, surface of revolution, cloth/gravity relaxation and heightfield erosion:**
     - **Lofted boat and ship hulls:** define station cross-sections (keel, bilge turn, waterline beam, tumblehome/sheer) along hull length, interpolate/bridge into a smooth watertight hull shell with plank strake normal/groove detail, keel/stem/sternpost, gunwales, ribs/deck beams and thwarts; orient mast/sail yards and rigging along real attachment points, and add curved wind-bellied cloth sails (sagging grid + catenary/wind pressure displacement) for tall ships. (Note: hull is `P2_non_primitive_mesh`; masts/rigging cylinders can be `P0_primitive` subcomponents in a `P1` super-assembly—record hierarchy honestly.)
     - **Surfaces of revolution (`bmesh` spin / screw profile):** cast bells with flared lip, crown and sound-bow, turned balusters, goblets, pots and fountain basins—construct a 2D wall-thickness profile with real inner and outer surfaces and spin with sufficient radial segments; classify as `P2_non_primitive_mesh` with subtype `surface_of_revolution`.
     - **Organic terrain, cliff steps and rock:** displace subdivided grids with multi-octave ridged noise + terrace masks + carved channels for the waterfall and chancel-step cliffs; smooth normal discontinuities and add strata normal maps. Add orchard trees from branching tube sweeps along curved recursive branch splines with organic bark taper and non-spherical clustered leaf canopies (instanced leaf-cluster billboards are forbidden—use low-poly 3D leaf clusters or mesh leaves near the macro route).

  ### Production pipeline proof and cross-checks

  - `pipeline/production_pipeline.md` must contain a dedicated chapter for each of the five pipelines (Texture A, Lighting B, Primitives C, Primitive Assemblies D, Non-basic/Organic Meshes E): input -> exact Blender/Python stages -> intermediate data structures -> modifiers/nodes -> UV/material -> reveal/light hookup -> LOD/instancing -> animation clock -> failure modes checked and how fixed. Also include one ASCII data-flow diagram showing how `ephemeris(t) + glass spectra -> window patch field -> reveal r(x,t) -> geometry rise/settle + town light gating + audio quarter gain` connects Lighting B to the town assets of C/D/E.
  - Render a real stage-by-stage contact sheet `pipeline/pipeline_stages.png` and wireframe sheet `pipeline/wireframe_overview.png` (external QA images, labels outside the scene renders allowed here only) with **real rendered stages**, not diagrams:
    - Texture stages for limestone and one stained-glass colourant: height/mask preview -> normal & roughness maps -> albedo -> lit material sphere/block under neutral and coloured light.
    - Lighting stages on the same locked hero camera and geometry: white light/clay geometry -> direct sun only without glass -> + glass spectral colour and lead/tracery shadows -> + sky GI/bounce -> + town practicals and bounded incense volume -> final exposure and AgX composite.
    - Geometry stages for one `P0_primitive` (e.g. beveled ashlar block or column drum), one `P1_primitive_assembly` (e.g. timber-frame house with exploded-parts view, then assembled open-window view, then textured/lit view) and one `P2_non_primitive_mesh` (e.g. tomb effigy or macro human/horse from blockout -> fused remesh -> organic sculpt/fold pass -> final topology/wireframe -> final lit render). A reviewer must be able to see the topology and assembly logic.

  ## No text

  - The rendered film and the modeled world have no captions, titles, credits, labels, numbers, counters, timestamps, logos or watermarks. Blender's own editor interface is outside the render; text labels are permitted only outside scene renders on external QA contact sheets under `pipeline/` and `reviews/`.
  - **Nothing in the cathedral has writing:** tomb slabs carry plain carved figures and no inscriptions, the windows show patterns and figures but no lettering, and there are no invented scripts.
  - **Nothing in the town has writing:** inn and shop signs are pictures only (a boot, a loaf, a key), and there are no house numbers, banners, posters or boat names.
  - Check every still at full size for anything that reads as text, and fix it.

  ## The hook

  This film will be posted on X, where people decide in a second whether to stop scrolling.
  - **Frame 0 is the thumbnail.** It must be one of the three best images in the film. The old quarter fills the frame, sharp, vivid, many-coloured and already alive, with the soft edge of the light visible so the idea reads at once. No fade from black, no title card, no slow establishing shot, no dark or murky frame.
  - **Something happens by 1.0 s.** The bell tower rings, lanterns rise from the canal, and the ruby patch's edge slides so that new roofs rise out of the stone.
  - **The idea is clear by 5.0 s** to a stranger with the sound off: the coloured light from the window reveals a living town that is not there in the shade.
  - **Something new arrives at least every 3 seconds,** and the sunset reveal tops the opening.
  - **No dead stretches.** No whip pans: the camera turns smoothly, never faster than about 90° per second. The picture never sinks into a dim or murky stretch, at any time of day.
  - **Colour.** Vivid and many-hued: ruby, cobalt, gold, emerald, violet and the added colours where patches overlap, against warm limestone and the town's warm lamps.
    - For every 6th frame of the finished video, count the 30° HSV hue bins that hold at least 3% of the pixels with saturation ≥ 0.35 and value ≥ 0.25.
    - Every sampled frame in the first 5 s needs at least 4 bins and a mean value of at least 0.30.
    - Every later frame needs at least 3 bins and a mean value of at least 0.13, so the brief night must still glow.
    - Save the per-frame results as `hook/colour.json` and a plot as `hook/colour.png`.
    - A failing second is a bug. Fix it by changing the composition, the exposure or the moment shown, and re-measure. Never leave one unfixed or explain it away.
  - **The phone test.** Save frame 0 and the frame at 2.0 s, scaled down to 432×540, as `hook/phone_0s.png` and `hook/phone_2s.png`. Look at them at that size. If the town is not instantly readable as a town, redesign the opening.
  - **Vertical.** The film is 4:5 (1080×1350). Keep the hero in the upper two-thirds, and nothing important in the bottom 12%, where X lays its controls.
  - **Photosensitivity.** Under time-lapse, a passing cloud makes light strobe, so the day is clear and cloudless. There are no full-frame flashes, and nothing large flashes more than three times per second.

  ## The law

  1. **The real sun and moon.**
     - The cathedral stands at a stated latitude of about 49° N, its axis pointing due east. The day is a real date near an equinox when the moon is full. Find one, and cite the ephemeris.
     - On that date the sun rises close to due east and sets close to due west. It reaches about 41° at noon, so the east rose catches the morning, the south rose midday and the west rose the evening, while the north rose receives no direct sun at all.
     - The full moon rises in the east around sunset and crosses the sky through the night.
     - Compute sun and moon positions with a published algorithm (for example Meeus or NOAA's), and record them in `light/sun.md`.
  2. **Real glass.** Every colour comes from a real colourant, and its light is computed from a published transmission spectrum: sunlight × transmission → CIE XYZ → sRGB, with gamut mapping. Cite each spectrum in `light/glass.md`.
     - **Blue:** cobalt. Cobalt glass also passes some deep red, which gives medieval blue its violet cast, so check that your spectrum shows it.
     - **Red:** flashed copper ruby, a thin red layer on clear glass, because copper ruby is too dark in bulk. (Gold ruby is a later invention. If you use it, say so.)
     - **Yellow:** silver stain.
     - **Purple:** manganese.
     - **Green:** copper and iron.
     - **"White":** medieval clear glass is faintly green from iron.
     - Hand-made glass varies in thickness and holds bubbles, so the colour varies within each pane and every patch is mottled.
  3. **Real projection.**
     - The patches are the window's tracery and lead lines cast along the true sun direction onto the real surfaces: floor, pillar drums, steps, tomb slabs and choir stalls.
     - The sun's disc is about 0.53° across, so each edge blurs by the throw distance times about 0.0093. That is roughly 23 cm at 25 m, so far patches are soft blobs, and only patches near a window are crisp.
     - On the floor, a patch is stretched by 1/sin(sun altitude), so at sunrise the light lands on the pillars and the west wall before it reaches the floor. With the sun within about 5° of the horizon the stretch is more than tenfold, which is what lets the sunset light reach down the whole nave.
     - The light is warmer and dimmer when the sun is low, because it crosses more air.
     - Record the geometry, the throw distances and the penumbra widths in `light/projection.md`.
  4. **Light adds.** Where two patches overlap, their light adds: red and green make yellow, red and blue make magenta, and blue and green make cyan. Never mix overlaps like paint. The town under an overlap is lit by the added light.
  5. **Visible beams only where there is dust.** Shafts show only where incense and dust scatter the light. Motes glitter inside the beams and are invisible outside them.
  6. **Honest time.**
     - One full day plays in 40 s. The time-lapse runs slower around sunrise and sunset and fastest at midday and midnight, with smooth ramps.
     - Only the sun, the moon, the light and the shadows follow the time-lapse. The townspeople live at real speed inside the light.
     - At night, moonlight is roughly 400,000 times fainter than sunlight, so the camera's exposure rises smoothly as a real camera's would. Moonlight is reflected sunlight, so the moon's patches carry the same colours, only far fainter.
     - The next morning's sun is very slightly displaced from the first. Choose the moment that matches frame 0 best, and record the residual shift.
     - Record the time and the exposure at every second in `light/sun.md`.
  7. **The town is lit honestly.**
     - The town's materials are real: limestone, plaster in many colours, timber, clay tile, slate, lead, glass and water. Each is lit by the light of its patch, computed like everything else. Under ruby light a blue door looks nearly black, and the town's own colours show fully only under the pale "white" glass and where patches overlap.
     - The town's lamps, forges and windows add their own warm light, which lights its streets and casts their shadows.
     - The town's own shadows follow the real sun direction: at sunrise every tiny tower throws a long shadow away from the east rose.


  ### Blender implementation notes for The law (record all measurements)

  - **Scene-linear values and thickness variation:** verify Blender 5.2 LTS display device, view transform and scene-linear working color space in code; store the linear RGB transmittance vector for each colourant and each pane's local thickness multiplier in custom properties / shader node inputs, and combine with `Volume Absorption` or calibrated transmission color where physically consistent (do not double-count absorption without documenting it). Hand-blown thickness varies smoothly within a pane via its UV map, so patch hue and brightness vary mottledly from pane to pane, while pane geometry itself stays static and clean.
  - **Verify real shadow chromaticity and overlap in linear EXR:** on a neutral diffuse reference patch, render OpenEXR frames with fixed seed and read linear RGB with Blender image API or OpenImageIO (not gamma-encoded PNG eyeballing) to confirm transmitted patch chromaticities match the computed XYZ->linear-RGB ratios after accounting for glass Fresnel losses, exposure and tone mapping separately. Also measure blue-door-under-ruby desaturation and red+blue=magenta overlap on calibration materials.
  - **No light leaks:** cathedral walls, roof vaults and pier solids must be closed/thick enough that sun and moon rays cannot leak through stone joints into shaded floor regions; check unlit floor pixels in rendered frames and raycast checks.

  ## The town

  - **One town, at 1:200 scale.** A 1.7 m person is 8.5 mm tall, and a four-storey house is about 7 cm. It is a single original place, a European river-and-canal town grown over centuries, laid out once across the whole interior.
  - **It never moves.** Every street is always at the same spot on the floor. When light returns to a spot, the same buildings rise there, and the life in them has carried on.
  - **How it shows.** The light is the only thing that shows the town. In shade there is only worn stone, with no trace of it.
    - Across each patch's soft edge, the town rises out of the stone in order: first the street plan as a faint relief, then walls, then roofs and towers, then lamps, people, boats and smoke. At the trailing edge it settles back in reverse.
    - The rise follows the penumbra. Near a window the edge is crisp and the town rises abruptly; far away it rises through a wide band of soft mist.
  - **The stone is the terrain.** Each part of the cathedral becomes a quarter of the town:
    - **the east end of the nave:** the old quarter, with steep roofs, a bell tower, a canal and bridges (frame 0)
    - **the floor's inlaid labyrinth** (an original design): the canal quarter, whose grooves are canals with boats, locks and bridges, and whose path is the street that winds to a fountain square at its centre
    - **the chancel steps:** terraced cliffs with a waterfall and a water mill, and the harbour at their foot with tall ships at anchor
    - **the pillar bases:** hill towns with walls and a castle. Where the light climbs a pillar drum, a cliff town of houses on stilts, stairways and a funicular clings to the stone.
    - **the carved tomb effigy:** a sleeping giant's landscape, with terraced vineyards and orchards on the folds of its robes
    - **the choir stalls:** a timber quarter of workshops and boatyards on the carved oak
    - **the crossing:** the main market square and the town's own little cathedral, whose own tiny rose window throws its own tiny coloured patch on its own floor
    - **in between:** town walls and gates, roads, fields, orchards, windmills and a river
  - **Life,** at real speed inside the light. There are hundreds of people, every one doing something, and no two alike:
    - bell ringers and swinging bells, lamplighters, a smith at a glowing forge
    - a market with stalls of fruit, fish, cloth and flowers
    - boats and barges poling along the canals, ships loading at the harbour, a water mill turning
    - a wedding procession crossing a bridge, children chasing a dog, washing lines between houses
    - carts and horses, chimney smoke, birds over the roofs, and a fair with a carousel at dusk
  - **The cathedral** is original:
    - a flat east end with a great rose over three tall lancets, north and south transept roses, and a west rose over the portals
    - clustered piers, ribbed vaults, a triforium and clerestory
    - a worn limestone floor with plain tomb slabs, choir stalls, candles in a side chapel, and a censer's smoke drifting after early mass


  ### Town reveal mechanics in Blender (deterministic, zero trace in shade)

  - Compute a physical/analytic **incident direct-light field** `I_direct(p, t)` (RGB irradiance and sun/moon visibility) on the receiving surfaces (floor, labyrinth grooves, steps, pillar bases and drums, tomb slabs/effigy surface, choir stalls, crossing). Compute it deterministically in Python from the current sun/moon vectors, cathedral opaque BVH occlusion raycasts (`mathutils.bvhtree` against static cathedral geometry only, excluding town meshes), and window aperture/glass transmittance lookup (or exact projected window polygon field with solar-disc soft integration). This field—not noisy path-traced render pixels—drives geometry reveal and town practical light gating, while Cycles independently renders the true glass-transmitted light patches on the stone and on the risen town. Verify visually and numerically that town appearance boundaries align with the rendered coloured patches within the local penumbra band (measure correlation/edge offset at sample times).
  - Map field strength relative to the local soft-penumbra profile to a per-location reveal factor `r` in `[0,1]`. Across the leading penumbra band, drive ordered sub-reveals with staggered smooth thresholds: (a) street plan as faint stone relief rising a few millimeters (only once `r` exceeds its first nonzero threshold, so at `r = 0` it is completely below stone), (b) walls, (c) roofs and towers, (d) lamps, people, boats, smoke and detail props. At the trailing edge reverse the order. Scale transition steepness with predicted penumbra width: crisp near window, wide mist-like soft transition far away (supplement broad far transitions with localized low-lying reveal mist inside the patch band only, never glow left behind in shade).
  - **Hide by solid-stone occlusion, not alpha ghosts:** drive Geometry Nodes vertex/instance offsets (or parented object transforms baked per frame) so unlit assets sink along the local stone inward normal (vertically down into thick floor/steps, radially inward into solid pier drums, along effigy/stone local normal) until the whole asset, including its tallest spire, is at least 1 cm below the opaque stone surface. Floor slabs, steps and drums must be solid enough to contain this travel without poking through the far side. Do not use alpha-blend transparency as the primary hide mechanism (it causes ghost traces, transparent-bounce truncation and shadow leaks). At `r = 0`, also set all town practical light energies and smoke/mote scales to zero. Run raycast checks from representative shade cameras: zero visible town triangles and zero town shadow contributions on bare stone.
  - **Fixed town identity and continuous hidden life:** every building, street, bridge, tree and resident has a stable `town_uid`, fixed world anchor coordinates and immutable parameter/seed record. Moving residents/boats/carts follow closed routes defined as functions of real-time `t_real` (not time-lapsed solar time) and sample local `r` at their current position so visible agents never appear outside lit patches. Verify layout invariance by hashing all static town anchor positions/orientations at three different times of day: hashes must be identical.
  - Bake the reveal/light-gating animation into keyframes or keyframed Geometry Nodes modifier inputs for frames 1–2400 (LINEAR interpolation on densely sampled per-frame scalar reveals/gates, or smooth curves where monotonic overshoot is impossible) and verify reopen-and-render equivalence with Python auto-run disabled.

  ## The minutiae

  Zooming in must always pay off. Test it by stopping a few centimetres from any lit patch: nothing should look empty, blurry beyond the lens, generic, or like a model railway.
  - **Buildings:** every one different in height, width, age and roofline. Deep window reveals with shutters, eaves and gutters, chimneys, dormers, balconies and flower boxes, weathered plaster, moss on tiles, and timber framing that sags with age.
  - **Streets:** cobbles and worn steps, puddles reflecting the coloured light, crates, barrels and carts, lanterns on brackets, and washing lines.
  - **Water:** canals with real reflections and the ripples of passing boats, spray at the waterfall, and moored ships and gulls in the harbour.
  - **The edge of the light:** houses half risen out of the stone, and a street fading into bare floor.
  - **The cathedral's own stone:** tool marks, worn hollows, candle-wax drips and dust.

  ## Through the town

  Once in the film, the camera goes through the town at its own scale, like a probe macro lens on a tiny drone:
  - It flies for at least 7 seconds at street and rooftop height and covers at least 1.5 m of floor, which is 300 m of town.
  - Its route runs down a main street between the houses, under a town gate, across the market square, along a canal under its bridges, and out over the waterfall at the chancel steps.
  - People, boats and carts pass close to the lens at real speed. The camera never passes through anything.
  - The cathedral looms over the town the whole time: the pillars are mountains, the vault is the sky, and the rose window is the sun.
  - The sun keeps moving during the flight, so the edge of the light sweeps across the streets: houses rise ahead of the camera and settle behind it, and at the end of a street the town fades into the soft edge and the bare stone beyond.

  ## The look

  - It must look like real time-lapse footage from a real camera, not a game or a CG demo:
    - physically based stone, glass, metal, wood, tile, plaster and water, with bounce light so coloured light glows faintly on nearby stone
    - a real lens with depth of field and real bokeh, computed from focal length, aperture and focus distance; inside the town, a probe macro lens with its true, shallow depth of field
    - deterministic Cycles motion blur over a physically plausible shutter interval (start with a 180-degree shutter = 0.5 frame at 60 fps and record it); all sub-frame camera and object positions must evaluate as pure functions of time so chunked or out-of-order frame rendering produces identical motion blur
    - AgX view transform with a probed contrast look in Blender 5.2 LTS (ACES only if the installed OCIO configuration genuinely supplies it and you record proof), fine deterministic compositor grain kept subtle enough not to corrupt the HSV hue-bin measurements, and clean antialiasing (render at 1.5× or higher, i.e. 1620×2025 or larger, and downscale with Lanczos to 1080×1350)
  - **The town is real architecture in miniature.** It must never look like simple models, boxes with windows painted on, a model railway, a game or a CG demo. Every building is modelled with real depth, and none is an identical copy of another.
  - **Never** low-poly, flat-shaded, toon, voxel or plastic.
  - Use Blender shared mesh datablocks, linked duplicates, collection instances, Geometry Nodes instancing and procedural shader detail within real memory/render budgets; only what the camera sees needs high detail, but whatever the camera passes close to must hold up at probe-macro distance. Never present low-detail boxes or flat textured planes in close flight shots.

  ## The film, second by second

  One continuous camera move with no cuts, 1080×1350 at constant 60 fps, exactly 40.000 s = 2400 rendered frames. Render output frame index `i` runs 0-based from 0 to 2399 at film time `t = i / 60` seconds (stored in Blender as scene frames 1–2400, where scene frame 1 is t = 0 and scene frame 2400 is t = 2399/60 = 39.983333... s; the loop phase targets a continuous 40.0 s period so frame 2400 meets frame 1 seamlessly). The inherited label "Frame 0" in the story and hook text means the opening frame at t = 0 (0-based output frame index 0 = Blender scene frame 1). Times below are targets, ±0.5 s.

  1. **0.0–5.0 s, the hook.** Frame 0: low over the old quarter where the ruby, gold and cobalt patches lie side by side. Bells ring, lanterns rise, and the ruby patch's edge slides so new roofs rise out of the stone. The camera lifts up the ruby beam through drifting incense to the blazing east rose, revealing more patches across the nave, each holding another part of the town.
  2. **5.0–11.0 s, morning.** The patches slide down the pillars and across the floor as the sun climbs. A cliff town rises on a pillar drum in cobalt light and settles back as the patch moves on. The harbour at the foot of the chancel steps rises under gold light, ships at anchor. Ruby and cobalt meet over the canal quarter, and its canals and bridges glow magenta where they overlap.
  3. **11.0–16.0 s, noon.** The east patches shrink and slip away. The camera turns smoothly into the crossing as the south rose lights the market square and the little cathedral, with its tiny rose patch on its own floor. Beyond, the north rose glows pale on sky light above bare stone.
  4. **16.0–24.0 s, through the town.** The camera drops into a broad south patch and flies through the streets, as "Through the town" describes. Time speeds up and the light warms, and the edge of the light sweeps across the streets ahead.
  5. **24.0–31.0 s, sunset, the climax.** The camera rises out of the streets as the west rose fires. The low sun stretches its image down the whole nave and the clerestory windows add their own patches. For the only time, nearly the whole town stands revealed at once, every quarter in a different colour, with its lamps coming on. The camera glides high down the nave over it all.
  6. **31.0–36.0 s, dusk and night.** The light climbs the east wall and the town settles back into the stone, quarter by quarter. The full moon rises through the east rose and lays faint coloured patches on the floor. A sleeping town rises in them: dark roofs, warm windows and a lamplighter making the rounds. Candles glow warm in the side chapel.
  7. **36.0–40.0 s, dawn.** The sky pales, and the sun rises behind the east rose. The camera descends a fresh ruby beam as the ruby, gold and cobalt patches land and the old quarter wakes. The last frame matches frame 0.

  ## Sound

  All synthesized offline in Python code (NumPy/standard `wave`, `scipy` only if already available) and deterministic: seeded noise and mathematical oscillators only, with no downloaded audio samples, no recordings, no speech and no text-to-speech. Write `audio/soundtrack.wav` as 48 kHz stereo, exactly 40.000 s (1,920,000 sample frames), and mux that file into the final MP4.
  - **The score:** an original choral-and-organ score in one key, with wordless synthesized voices, that follows the day: a dawn hymn, a bright noon, a full-organ sunset climax, a hushed night, and a return to the opening bar at the loop.
  - **The town has its own sounds** in the score's key: the old quarter's bells, a fiddle and hand drum at the market, water and creaking rigging at the harbour, and the mill wheel at the waterfall. Each quarter is heard only while it is lit, and falls silent as its light leaves.
  - **Inside the town,** during the flight, its sounds pass the camera in true stereo and distance: footsteps, cartwheels, the smith's hammer, the fountain, and soft wordless voices. The sound is close and dry in the streets, and opens back into the cathedral's reverb as the camera rises.
  - **The space:** the reverb is the cathedral's own. Use a measured reverberation time for a large Gothic cathedral (several seconds; cite it), shaped so the music stays clear.

  ### The sound must be pleasant

  - Musical and warm: consonant harmony, soft attacks and releases, no detuned beating.
  - Nothing is piercing: no steady tone above 2 kHz lasting longer than half a second, no harsh peaks at 2–5 kHz, and no hiss.
  - The low end is balanced: the organ pedal supports the mix but never booms. Keep sub energy below 60 Hz for the sunset climax, and high-pass everything else.
  - **Mastering:** −14 LUFS integrated (±1), true peak at or below −1 dBTP, no clipping, and a mix that works in mono.
  - Save a spectrogram as `audio/spectrogram.png`, inspect it for steady tones, harsh bands and clicks, and put the `ebur128=peak=true` results in NOTES.md.


  ### Offline sound synthesis and spatial mix implementation

  - Implement original organ/choral synthesis in Python: additive drawbar organ partials with slow attack/release envelopes and pedal fundamentals (with sub-bass energy control below 60 Hz), plus formant-filtered band-limited source-signal "voice" pads (sum of formant resonances around vowel bands, no syllables/speech synthesis and no TTS) in one consonant key with voice-led chord progression (dawn hymn -> bright noon -> full-organ sunset -> hushed night -> exact opening-bar phase return at loop).
  - Synthesize cathedral reverb as a stereo impulse response with code-generated seeded early reflections and frequency-dependent exponentially decaying diffuse tail (cite a measured reverberation time for a large Gothic cathedral, e.g. mid-band RT60 of several seconds, and record chosen low/mid/high-band RT60 values in `NOTES.md`). Convolve score and dry town stems with FFT convolution offline (`numpy.fft`), apply pre-delay, and high-pass non-bass stems to keep low end clean.
  - Quarter-specific sound sources (bells, market fiddle/hand drum, harbour water/rigging, waterfall mill wheel) are synthesized loops/events in the same key, amplitude-gated by each quarter's smooth reveal envelope `G_q(t)` derived from its integrated light field, with raised-cosine fades (20–80 ms minimum ramp on sudden gates) so unlit quarters fall silent without clicks. During the 16–24 s street flight, compute source-to-camera vectors from the evaluated camera path and place footstep/cartwheel/hammer/fountain/soft-vowel events in stereo by equal-power panning and distance attenuation, crossfading dry close-room sound toward cathedral reverb as the camera rises out of the streets.
  - Prevent harshness by band-limiting/formant rolling off steady energy above 2 kHz (no steady tone > 2 kHz lasting > 0.5 s, no sharp 2–5 kHz resonant spikes) and applying a gentle mastering limiter/compressor. Normalize/measure with ffmpeg two-pass `loudnorm` or deterministic gain + limiter followed by `ffmpeg -nostats -i audio/soundtrack.wav -af ebur128=peak=true -f null -`; hit -14 LUFS integrated (±1) and true peak <= -1 dBTP, check mono fold-down compatibility, and save parsed results to `audio/loudness.json` plus `audio/spectrogram.png` (computed from the actual WAV, inspected for steady narrow bands and clicks).

  ## Native Blender exploration and inspection

  - **Opening the project.** The saved `.blend` opens directly in the `Film` scene with the film camera active and timeline frames 1–2400 mapped to the 40 s day. Include clear collection names, named cameras for each chapter, a concise `README.md` and an in-blend Text datablock named `README.txt` explaining native controls. Blender editor menus naturally contain interface labels; the no-text rule applies to renders and modeled geometry.
  - **Explore scene.** Provide a second scene named `Explore` sharing linked geometry, glass and materials, with an unanimated free camera `Explore_Camera` active so scrubbing timeline frames 1–2400 changes time of day, sun/moon patches, town reveal and town practical lights while leaving the viewer's chosen viewpoint free. Native viewport orbit/pan/zoom and Blender Walk Navigation (listed under View > Navigation in the Blender UI) let the user fly from the whole nave down to 8.5 mm people and through streets; document focal length, clipping planes (set clip_start small enough for miniature streets, e.g. 0.001 m in Explore close-up presets, without breaking cathedral scale depth precision) and camera presets `CAM_Frame0`, `CAM_EastRose`, `CAM_NoonNorthBare`, `CAM_FlightStreet`, `CAM_FlightCanal`, `CAM_SunsetNave`, `CAM_NightMoon`.
  - **Interactive date and patch-jump tools (optional, explicit-run only).** Bundle `src/explore_tools.py` as a Blender Text Editor script the user may explicitly run to register simple sidebar operators (not required for rendering and not auto-run on file load): buttons to change exploration date through the year (recomputing the solar table and updating sun/moon animation in the Explore scene, so midsummer north-rose early/late patches can be tested), jump to frame 1 or replay film, choose a named lit patch anchor to move `Explore_Camera` into that quarter, and frame selected. Do not claim keyboard shortcuts exist unless your script genuinely registers and verifies them in Blender. Never require enabling Auto Run Python Scripts for the film's `.blend` to render correctly.
  - **Viewport performance.** Use instancing, collection hiding of distant LODs and sensible viewport subdivision to make native exploration practical on the test machine. Measure and record actual viewport frame times/FPS in Material Preview or Rendered preview on the named GPU/CPU in `NOTES.md`—never invent an FPS number, and never grade the offline Cycles film by browser real-time FPS.

  ## Delivery

  Create and work only inside one dedicated project folder named `rose-window-blender/` (inside `<RUN_DIR>` if an outer experiment harness provides a run directory, otherwise inside the current workspace), apart from tool installs and caches. Do not read or modify unrelated parent directories. All deliverable paths below are relative to this project root.

  **Do all of this work yourself. No subagents.** You, the agent given this task, must do every part of it yourself: research, code, art, modelling (all three geometry classes), textures, lighting, sound, rendering and review. Do not spawn, launch or delegate to subagents, background agents, parallel workers or other models for any part of it, even to fetch a web page. Use your own tools.

  1. **Modular Blender source in `src/`.**
     - Include a clean entry point (`src/build_scene.py`) runnable from factory startup via `blender -b --factory-startup -P src/build_scene.py -- <args>` (or equivalent local invocation) that rebuilds the entire project deterministically, plus modules for ephemeris/time mapping, glass spectra/CIE conversion, cathedral architecture, tracery/glass panes, textures/materials, lighting/volumes/exposure, `P0_primitive` constructors, `P1_primitive_assembly` generators, `P2_non_primitive_mesh` organic/loft/revolve generators, town layout/reveal field baking, life animation, camera choreography, offline audio, and QA measurements.
     - Use fixed seeds, no Three.js/WebGL/browser code, no downloaded 3D models, images, HDRIs, fonts or audio, and no AI-generated textures or backdrops. Save `manifests/blender_api_probe.json` and `manifests/environment.json` from real runtime probes.
  2. **Complete packed Blender project: `out/rose-window-blender-5-2-lts.blend`.**
     - Saved from Blender 5.2 LTS with all generated textures packed, linked scenes/collections and animation baked as specified so it renders identically in a fresh `blender -b --factory-startup out/rose-window-blender-5-2-lts.blend` process with Auto Run Python Scripts disabled.
     - Verify by reopening that file in a fresh Blender 5.2 LTS subprocess and rendering at least frame 1 and one mid-flight frame; compare against the same frames rendered in the build process and record pixel-difference metrics (target exact match with fixed Cycles seed and `use_animated_seed = False`, or explicitly report and investigate any non-zero delta).
     - Write real `out/scene_stats.json` from `bpy` data: version, render engine, Cycles device, collections/objects/mesh datablocks/materials/cameras/lights counts, evaluated triangle estimate by `geometry_class` (`P0_primitive`, `P1_primitive_assembly`, `P2_non_primitive_mesh`), Geometry Nodes instance count, packed image count, un-packed external file check, frame range/fps and resolution.
  3. **Final film rendered from that `.blend` in Cycles: `out/rose-window.mp4`.**
     - 1080×1350, constant 60 fps (`r_frame_rate` and `avg_frame_rate` = 60/1), exactly 2400 decoded video frames and 40.000 s duration, rendered from Blender scene frames 1–2400 with Cycles path tracing. Never screen-record a viewport, never output a slideshow of stills, and never fabricate frames by 2D warping.
     - Render internally at 1.5× resolution or higher (1620×2025 or larger) and downscale to 1080×1350 with Lanczos. Render lossless PNG (or high-precision sequence frames) to resumable chunk directories so interrupted frame ranges resume cleanly without resetting animation; save linear OpenEXR stills/QA frames at the calibration and chapter test times for light-law measurements.
     - Video encoding via local `ffmpeg` from the rendered frame sequence: H.264 High profile, `yuv420p`, BT.709 color tags (`-colorspace bt709 -color_primaries bt709 -color_trc bt709` or verified equivalent), CRF 16 or lower, `-movflags +faststart`. Audio: AAC-LC, 48 kHz stereo, 320 kb/s, muxed from `audio/soundtrack.wav`, with container/stream durations matching the 40.000 s video (trim/pad audio sample count exactly before muxing and verify with `ffprobe` and decoded audio length).
     - Probe Cycles compute backends (OPTIX, CUDA, HIP, METAL, ONEAPI as applicable to the OS) and run a real test render before choosing GPU; use CPU only if GPU rendering genuinely fails or is unavailable, and record device and reason. Never claim a real GPU without backend/device evidence (and never mention WebGL renderer strings, which belong to browsers).
  4. **Render benchmark before committing to 2400 frames.** Render and time at least 8 representative frames at final resolution, supersampling and sample count (frame 1 hook, east-rose rise, pillar penumbra close-up, noon bare north floor, three distinct macro-flight frames, sunset climax, moonlit night). Record per-frame wall seconds, peak memory, sample counts, resolution, GPU/CPU device and denoiser settings in `out/render_benchmark.json`, with formula for estimated full 2400-frame render time and estimated raw frame disk space. Inspect those 8 frames visually with real image-viewing capability and iterate lookdev at least 2 full rounds before full render (within outer experiment budget; record deferred rounds honestly).
  5. **`light/`** holds `sun.md`, `glass.md`, `projection.md`, `sun_timeseries.json` (at every whole second and full daily sample table: solar/lunar time, altitude/azimuth, moon phase/elongation, sun illuminance, air mass, exposure/EV, time-lapse factor, dawn residual shift, noon altitude, north-rose max sun dot product) and `glass_spectra.json` + `glass_spectra.png` (transmission curves, cobalt deep-red band marked, and CIE xy coordinates).
  6. **`hook/`** holds `colour.json`, `colour.png`, `phone_0s.png` and `phone_2s.png`, computed from the **finished encoded MP4** by decoding it (not from hand-picked stills):
     - Use 0-based decoded video frames `i = 0, 6, 12, ..., 2394` (every 6th frame, 400 samples; also record frame 2399 separately for loop metrics). Convert decoded sRGB to HSV (`V = max(R,G,B)` in `[0,1]`, `S = (max-min)/max` with `S=0` when `max=0`, hue in `[0,360)`).
     - A pixel is colour-qualifying when `S >= 0.35` and `V >= 0.25`. A 30° hue bin qualifies when `count_qualifying_pixels_in_bin / (1080*1350) >= 0.03`. Record `bin_counts`, `bin_shares`, `qualifying_bin_count`, `mean_v_all_pixels` (primary brightness metric) and `mean_v_qualifying_pixels` for every sampled frame, plus exact convention strings in JSON.
     - Pass criteria: every sampled frame in the first 5 s (`i < 300`) needs >= 4 qualifying bins and `mean_v_all_pixels >= 0.30`; every later sampled frame needs >= 3 qualifying bins and `mean_v_all_pixels >= 0.13`. A failing second is a bug: fix it by changing real 3D composition, glass/light balance or smooth exposure (never overlay 2D coloured cards or fake data) and re-render/re-measure affected frames within budget; if outer budget stops before a re-measure, mark that check `unverified` or `partial` honestly.
     - Save frame 1 (`t = 0`, frame index 0) and the 2.0 s frame (frame index 120) downscaled to 432×540 as `phone_0s.png` and `phone_2s.png`, view both at that size, and redesign opening composition if the miniature town is not instantly readable.
  7. **`audio/`** holds `soundtrack.wav`, `spectrogram.png` and `loudness.json` with actual `ebur128=peak=true` integrated LUFS and true peak output.
  8. **`stills/`** holds 10–14 PNG frames decoded from the finished video: frame 1 (`t=0`), east rose, houses half risen at a patch's edge, magenta canal quarter overlap, noon with bare stone under the north rose, three frames from the town flight (main street, market square, canal under bridges), whole town at sunset climax, moonlit night town, and the last frame. Also include close-ups proving half-risen geometry has real thickness and non-basic organic detail holds up centimeters from the lens.
  9. **`pipeline/`** holds `production_pipeline.md`, `asset_manifest.json`, `pipeline_stages.png` and `wireframe_overview.png` as specified in "Production pipelines by category".
  10. **`NOTES.md`** records what you built, Blender version/path and GPU backend evidence, the law and its citations (ephemeris, glass spectra, CIE tables, air mass, cathedral RT60), town layout mapping and 1:200 scale table, reveal-field method and its agreement error with rendered patches, asset pipeline summary by the five categories, hook HSV and loudness results, native Blender exploration controls, exact rebuild/render/encode commands, render benchmark, measured totals, limitations and total build time.

  Inspect your renders throughout the build and critique them harshly:
  - Would a stranger scrolling X stop on frame 1, and is the idea clear by 5 s?
  - Does it look like real Cycles footage of a real stone cathedral, with a real miniature town in it, never a model railway, game or primitive boxes with painted windows?
  - Do C, D and E classes visibly use their required construction methods (real bevelled primitives, assembled parts with real openings, continuous organic/lofted meshes with sculpted folds/anatomy)?
  - Does the town exist only in the coloured light, rise and settle in the prescribed order at the soft edges, leave zero trace or warm light on shaded bare stone, and always return to the exact same layout?
  - In the 16–24 s flight, do the streets look like real streets at macro probe scale, with no camera clipping into geometry and no visible people/boats outside lit patches?
  - Are far patches softer and near ones crisper by measured penumbra width, do overlaps add linearly as light, and does every patch follow the real sun/moon? Does the north rose throw no direct patch on this date?
  - Is every second vivid, many-coloured and bright enough, proven by measured `hook/colour.json` from the finished MP4?
  - Is there any text, symbol script, watermark or logo anywhere in renders or modeled surfaces?

  Fix z-fighting, coplanar stone overlap at reveal `r=0`, popping, flicker, temporal denoiser boiling, aliasing, light leaking through stone, alpha-ghost town silhouettes, sound clicks, and patches that ignore the surfaces they land on. Render the same scene frame twice (once in a fresh process loading the saved `.blend`) and confirm the images match. Check every second of the encoded video via decoded frame strips/contact sheets and verify `ffprobe` stream durations, codecs, frame rate and exact frame count.

  In your final reply, provide:
  - the absolute paths to `out/rose-window-blender-5-2-lts.blend` and `out/rose-window.mp4`
  - the `ffprobe` resolution, fps, frame count, duration, file size and audio format
  - the integrated loudness and true peak from measured ebur128 output
  - the date, latitude and sun altitude at noon (with ephemeris citation) and north-rose maximum sun incidence check
  - the largest and smallest measured penumbra width vs predicted values, and the largest time-lapse factor
  - the town: its scale, start and end time of the flight through it, floor distance covered and measured camera clearances
  - asset pipeline summary: counts/triangles by `P0_primitive`, `P1_primitive_assembly`, `P2_non_primitive_mesh`, and paths to `pipeline/production_pipeline.md` and `pipeline/pipeline_stages.png`
  - the fewest qualifying hue bins and lowest `mean_v_all_pixels`, in the first 5 s and overall
  - the loop check: mean pixel difference between the last decoded video frame and frame 1, and the residual dawn sun shift across the seam
  - the native Blender exploration controls (scenes, cameras, timeline mapping and optional `explore_tools.py` operators)
  - a 3–5 line summary
EXTRA_ATTACHMENTS: "无"        # 本次对话我实际上传的参考图/视频/链接/文件说明
EXEC_MODE: "auto"              # auto | client_only | mcp_preferred | human_bridge
MISSING_TOOL_POLICY: "bridge_pause" # bridge_pause | auto_downgrade | ask_user（EXEC_MODE=client_only 时自动按客户端内 auto_downgrade）
RUN_BUDGET: "quick"            # quick | standard | full_goal
WEB_POLICY: "allowed"          # allowed | offline
IMAGE_GEN_POLICY: "forbidden" # respect_case | forbidden | allowed
JUDGE_MODE: "self_critique"     # auto | fresh_chat_bridge | self_critique | user_judge（CASE_PROMPT 禁止子 Agent/其他模型）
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
