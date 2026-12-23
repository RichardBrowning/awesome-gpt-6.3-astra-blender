# 3D 场景分类与典型 Prompt 选样（C1–C9）

> **用途**：为在 ChatGPT 客户端（模型选 **GPT-6.3 Astra**）上研究高精度场景搭建时的**工作流、上下文和工具调用**，提供一套经过核实的场景分类体系与可复用的典型 prompt 清单。
>
> **数据来源**：[`skills/gpt-6-3-astra-3d/cases.jsonl`](../skills/gpt-6-3-astra-3d/cases.jsonl) 与 [`README.md`](../README.md)（截至仓库当前版本）。
>
> **配套实验提示词（同目录）**：
> - [`chatgpt-astra-dry-run.md`](chatgpt-astra-dry-run.md)：纯干跑推演，零副作用，适合低成本横评策略先验（后续步骤依赖假想观察）。
> - [`chatgpt-astra-real-run-trace.md`](chatgpt-astra-real-run-trace.md)：实际运行 + 全程追踪（思路 / 生产管线 / 工具调用 / 上下文），步骤间依赖由真实工具返回闭合。

---

## 1. 数据口径、分类规则与选样原则

### 数据口径

- **场景列表范围**：`cases.jsonl` 中 `type == "scene"` 的 **224 条**，与 README 的 `GPT-6.3 Astra 3D scenes` 小节 **224 个 slug 一一对应**。`character`（42）、`product`（21）、`clay`（3）、`other`（30）不在本文范围内。
- **Prompt 原文稀缺性**：224 个场景中只有 **55 个**包含创作者公开 prompt 原文（`hasPrompt: true`）；其余 169 个只有作品描述（`summary`）和成片链接。
- **版权与署名**：所有案例 prompt 与作品归各创作者所有。本文只引用出处与链接、总结其结构特征，不改动创作者原文，也不把 `summary` 或自拟文字冒充创作者 prompt。

### 分类规则（互斥主分类）

每个场景只归入 **1 个主类**，按**最主要的空间对象与视觉驱动因素**归口，避免同一案例在多类重复计数。交叉题材的明确归口示例：

- **考据 vs 现代**：已消失或需按历史年代复原的建筑/园林/码头（如圆明园、罗马广场、1920 布莱顿西码头）归 **C1**；现存真实城市街区、车站、校园（如爱丁堡、东京高架站台、华科）归 **C2**；西湖断桥残雪核心难点在湖山晨雾与残雪水体材质，归 **C4** 自然景观。
- **室内 vs 历史**：莫斯科地铁共青团站重点在地下人工照明、马赛克近景与封闭站厅空间，归 **C3** 室内光环境；哥特教堂玫瑰窗核心在教堂内部彩光光谱与投影，同样归 **C3**。
- **幻想 vs 科幻 vs 交互**：无现实蓝图的神话/架空文明/超现实微缩世界（亚特兰蒂斯、扶桑、雪寺鲸背、弹珠台霓虹微缩城市）归 **C5**；硬表面机械、航天工程与未来工业设施（空间站对接、南天门、太空电梯、Serenity 飞船）归 **C6**，即使设定来自电影/公开概念 IP（其技术挑战都是机械结构、工程尺度与设定考据）。C9 只收核心玩法/交互本身作为交付重点的场景（可玩游戏、开放自由交互命题），弹珠台 40 秒线性影片仍归 C5。
- **镜头反求归 C7**：从参考视频抽帧反求相机轨迹并对齐原片的任务（《星际穿越》黑洞）与影视动漫风格化（NPR/手绘）同归 **C7** 影视动漫复刻与风格化场景。

### 正式样本选样原则

- **正式典型样本共 33 个**：全部满足 `type == "scene"` 且 `hasPrompt == true`（有创作者 prompt 原文），**33 个 slug 互不重复**。
- **每类 2–4 个**：其中 7 个类各选 4 个；**C3** 全类仅有 3 个公开 prompt，**C9** 全类仅有 2 个公开 prompt，因此这两类全部纳入，分别为 3 个和 2 个。
- **不计入正式样本的附录项**：每类下面另列的"加测替换项（有 prompt）"和"无 prompt 同类参照"仅供替换或作品对照，不改变每类 2–4 个、总计 33 个正式样本的口径。
- **33 个正式样本的分布**：成片 `stack` 标签为 Blender 14、other 10、Three.js 9（注意：这是成片制作环境的二手标签，**不等于 prompt 指定栈**，见第 4 节）；语言分布为中文 13、英文 11、日文 7、中英混排 2；prompt 字符数最短 **14**、最长 **29,136**。

---

## 2. 分类总览（C1–C9）

| 编号与类型 | 条数（含 prompt） | 主导工作流与上下文难点 | 正式样本数 |
|---|---|---|---|
| **C1 历史遗址、古建与古画考据复原** | 42（10） | 史料检索与实测尺寸、年代一致性、子 Agent 真伪门禁 | 4 |
| **C2 现代真实城市街区与公共设施** | 29（7） | 地图/街景/点云空间接地、街区可延展性、照片/视频参考输入 | 4 |
| **C3 室内空间与光环境主导场景** | 26（3） | 空间连续性、室内光反弹与光谱、多轮反馈与超定量验收 | 3 |
| **C4 自然景观、水体与物理天象** | 30（9） | 程序化地形水体/火焰/云雾、shader 与自写渲染器选型 | 4 |
| **C5 幻想、神话与超现实世界观** | 25（8） | 无测绘蓝图的规则自建、巨物尺度、超长规范或诗意叙事 | 4 |
| **C6 科幻航天、未来都市与硬表面工程** | 25（6） | 机械硬表面与工程考据、物理/时间轴约束、指定底层技术栈 | 4 |
| **C7 影视动漫复刻与风格化场景** | 22（6） | 风格一致（NPR/手绘）或镜头轨迹反求、参考图/视频对齐 | 4 |
| **C8 高动态载具、灾难与战争动作** | 12（4） | 高速运动与群体物理、特效节奏、音画同步 | 4 |
| **C9 交互游戏与参与式世界** | 13（2） | 可玩性验证、交互状态与物理、开放自由命题自驱 | 2 |
| **合计** | **224（55）** | — | **33** |

---

## 3. 分类详解与典型样本

### C1. 历史遗址、古建与古画考据复原（全类 42 条，含 prompt 10 条）

**类型定义**：已消失、毁坏或属于特定历史时期的建筑、园林与聚落，以及按古画/古文献复原的历史空间。依据来自历史文献、营造规制、老照片、明信片、铜版画、建筑图纸与测绘数据。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：检索史料与图纸 → 实测尺寸/平面布局上岸 → 分模块建模（建筑、园林、水系、陈设）→ 人群或生活痕迹布置 → 子 Agent 史实与"像实拍还是像 CG"评审迭代。原作成片常用 Blender + 持续模式 + 子 Agent（部分结合 Blender MCP）。
- **上下文特征**：参考资料量巨大（原圆明园案例摘要称 300+ 史料），必须外化到磁盘索引（来源 URL、年代、尺寸、可信度 confirmed/inferred/fictional）而非全塞对话；多角色子 Agent 的上下文隔离与摘要回传是重点。
- **典型验收门禁**："不要人物但保留生活痕迹""不要只服务单一镜头的假透视""直到子 Agent 判 real 才停"——后者是无界循环门禁，容易诱发评审过拟合或靠胶片颗粒/暗角掩盖模型简陋。

**正式典型样本（4 个，均有 prompt）**：

1. **[The Old Summer Palace Before 1860](../prompts/old-summer-palace-1860-restoration.md)**（`old-summer-palace-1860-restoration`）
   - 出处：by [数字生命卡兹克](https://x.com/Khazix0918/status/2132275712455540912)｜中文 413 字｜prompt 指定 Blender｜无附件依赖
   - 标签：考据驱动 + 持续模式 + 子 Agent 判真 + 时间回溯转场（"现状和往回穿越"）。
   - 看点：prompt 很短但目标极大（1 分半 4K、室内陈设与园林水系全覆盖、史实零错误），原作持续模式跑 24 小时、用 300+ 史料。适合观察模型如何把宏大考据任务拆成可执行的资产/文献清单，以及怎么处理"现代废墟→1860 盛景"时空转换镜头的空间连续性。
2. **[The Roman Forum Around AD 320](../prompts/roman-forum-ad-320-blender.md)**（`roman-forum-ad-320-blender`）
   - 出处：by [Ausaf Rashid](https://x.com/ausaf_rashid/status/2132953562137416146)｜英文 815 字｜prompt 指定 Blender｜无附件依赖
   - 标签：实测尺寸 + 人群活动 + 无界 real/fake 门禁｜原作 Blender MCP + 持续模式。
   - 看点：明确要求 `real measured dimensions` 和"people doing things that appear realistic"。人群动画是照片级场景最大短板之一，能观察模型在"避开人群 vs 硬做人群"之间的决策；以及它如何模拟/调用 Blender MCP 与评审子 Agent 的工具链。
3. **[Forbidden City After Heavy Snow](../prompts/forbidden-city-after-snow.md)**（`forbidden-city-after-snow`）
   - 出处：by [JL](https://x.com/LJL06019/status/2131961337014268328)｜中文 1,057 字（4 段）｜prompt 指定 Blender｜无附件依赖
   - 标签：古建规制考据 + 冰雪微物理材质 + 禁人物留生活痕迹 + 禁假透视 + 多角色子 Agent。
   - 看点：点名《清式营造则例》、斗拱、和玺彩画、仙人走兽，及瓦垄积雪厚薄、冰凌气泡折射、雪面 SSS、融雪湿痕等细粒度材质要求。适合用 `AUDIT` 观察超长细节清单里哪些约束在迭代中被悄悄丢掉，以及脚印/积雪"生活痕迹"如何程序化而不显贴图感。
4. **[Brighton's West Pier as It Stood in 1920](../prompts/brighton-west-pier-1920.md)**（`brighton-west-pier-1920`）
   - 出处：by [Charlie Hills](https://x.com/charliejhills/status/2131723139512217715)｜英文 2,353 字（9 行）｜prompt 指定 Blender｜来源为**截图转写**（`transcribed-from-screenshot`）
   - 标签：滨海木栈桥与游乐构筑物 + 老照片/明信片/图纸考据 + 转写文本容错。
   - 看点：与前三项宫殿/广场石构建筑不同，主体是木构栈桥与维多利亚娱乐设施。且 prompt 文本来自截图 OCR 转写（仓库标注 small typos possible），顺带可测模型对少量转写错字的容错和考据消歧能力。

**无 prompt 同类参照（不计入正式样本，仅作品/管线参考）**：
- [Cincinnati in 1848, From One Daguerreotype](https://agentplugins.pro/ai-videos/gpt-6-3-astra/cincinnati-1848-daguerreotype-path-traced/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`cincinnati-1848-daguerreotype-path-traced`）— by [James](https://x.com/Jimosax/status/2132180309798183023)｜`stack`: other：从单张 1848 银版照片出发，多智能体自写 CUDA/OptiX 路径追踪器（47.8 亿三角形）与 3D 音频，不用 Blender。
- [Along the River During Qingming, 375 Characters in 3D](https://agentplugins.pro/ai-videos/gpt-6-3-astra/qingming-scroll-375-characters-4k/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`qingming-scroll-375-characters-4k`）— by [数字生命卡兹克](https://x.com/Khazix0918/status/2132283582483996773)｜`stack`: other：《清明上河图》375 个宋代人物空间化，24 小时 / 15 亿 tokens。
- [A Thousand Li of Rivers and Mountains by Six Subagents](https://agentplugins.pro/ai-videos/gpt-6-3-astra/qianli-jiangshan-six-subagents/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`qianli-jiangshan-six-subagents`）— by [沧瑶](https://x.com/CryY666666/status/2131646207751848260)｜`stack`: blender：《千里江山图》由 6 个子 Agent 分头研究故宫资料、北宋建筑、船只植物与桥墩数，35 分钟产出 30 秒 4K 漫游。

---

### C2. 现代真实城市街区与公共设施（全类 29 条，含 prompt 7 条）

**类型定义**：现代或当代真实存在、有现势性实景资料可查的街区、交通建筑、校园、机场与城市地标（含现实城市的假想灾变/夜间变体）。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：地图/街景/GIS 数据检索 → 场地坐标与路网建筑平面建模（OSM、LiDAR/点云、PLATEAU 城市模型）→ 建筑立面与构件程序化生成 → 地标对齐与多机位验证。
- **上下文特征**：空间数据结构化程度高但体量大（OSM XML、点云坐标、高程），适合用 Python 在沙箱或本地做几何解析后只把摘要/边界框 JSON 放进上下文；图片参考（街景/用户照片）带来视觉 token 开销与相机透视对齐问题。
- **典型验收门禁**："不是只服务一个机位的假景""可延展、可探索""无外部模型/贴图纯代码生成""渲染时长/视频分辨率帧率约束"。

**正式典型样本（4 个，均有 prompt）**：

1. **[Edinburgh's Old Town in Cinematic Detail](../prompts/edinburgh-old-town-cinematic.md)**（`edinburgh-old-town-cinematic`）
   - 出处：by [w1379](https://www.bilibili.com/video/BV18LyPz9EeR)｜中文 612 字｜prompt 指定 Blender｜无附件依赖
   - 标签：真实街区向外扩展 + 网络地图/街景调研 + 开放式长项目｜原作用了 OSM 和苏格兰 LiDAR。
   - 看点：明确要求"不是只做一张像参考图的静帧"，以 Waverley Bridge 参考机位为起点向周围扩展，点名 Google Maps/Earth/Street View 自行调研，强调砂岩风化、煤烟、雨后水反与高低错落。适合观察模型自主规划空间数据获取（或直接下载 OSM/LiDAR）和街区边界扩展策略。
2. **[Japanese Elevated Train Station in Three.js](../prompts/tokyo-elevated-station-threejs.md)**（`tokyo-elevated-station-threejs`）
   - 出处：by [Brucky](https://x.com/danikkk_wqs/status/2131799712676127208)｜英文 1,581 字｜prompt 指定 Three.js｜无附件依赖
   - 标签：零外部模型/贴图纯代码 + 日文标识/LED 屏文字 + ACES/PBR 光照 + 15s 1080p30 视频交付。
   - 看点：所有几何与纹理都要代码生成（盲道、屏蔽门红条纹日文警示、LED 发车屏日文、贩卖机饮料、电线与背景公寓），还要踢出 Three.js 实时预览的框架、输出固定参数视频。能观察到模型用 Canvas2D 画文字纹理、以及离线逐帧渲染管线设计。
3. **[The Kamakura Koko-mae Railway Crossing at Golden Hour](../prompts/kamakura-koko-mae-crossing-threejs.md)**（`kamakura-koko-mae-crossing-threejs`）
   - 出处：by [norio](https://x.com/norio/status/2132485780388073814)｜日文 1,537 字｜prompt 指定 Three.js（HDR 全局光照）｜**依赖附件照片**
   - 标签：`添付写真も参照してください`（请参考附件照片）+ 海景铁道道口 + 实时 GI。
   - 看点：仓库只存了文字 prompt，用户参考照片未随附。**极佳的上下文缺口对照样本**：不补照片跑一轮（看模型索要附件还是凭文字硬建），补传镰仓高校前道口照片再跑一轮（看模型如何用视觉参考校准构图、透视与色彩）。
4. **[Huazhong University of Science and Technology Campus](../prompts/huazhong-university-campus.md)**（`huazhong-university-campus`）
   - 出处：by [流形涌现](https://www.bilibili.com/video/BV1jLCSztEXY)｜中文 338 字｜prompt 指定 Blender｜无附件依赖
   - 标签：真实大学校园内外景 + 自由选址选时 + 人物可选 + 长持续模式。
   - 看点：338 字要求"无论从外部还是内部看都要令人惊叹"和照片级真实预告片。原作跑 20 小时持续模式边找参考照片边核对。适合观察开放式场地任务中模型如何收敛范围（选核心地标轴线而非全校平均用力）以及室内外切换镜头组织。

**无 prompt 同类参照（不计入正式样本）**：
- [Tokyo Station in Blender (152M Triangles)](https://agentplugins.pro/ai-videos/gpt-6-3-astra/tokyo-station-blender-reconstruction/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`tokyo-station-blender-reconstruction`）— by [Economist](https://x.com/Economist9527/status/2132886758182556090)｜`stack`: blender：1.52 亿三角面、AI Agent 视觉评审 98 轮、渲染 11 小时。
- [Shenzhen at Nightfall](https://agentplugins.pro/ai-videos/gpt-6-3-astra/shenzhen-at-nightfall-blender/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`shenzhen-at-nightfall-blender`）— by [AI奶爸](https://x.com/zstmfhy/status/2132027529884254348)｜`stack`: blender：真实地图数据建模，M1 Pro 16GB 逐帧光追 7 版迭代（11,000 建筑构件、33,004 树冠）。
- [Hachioji After the Last Class](https://agentplugins.pro/ai-videos/gpt-6-3-astra/hachioji-after-the-last-class/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`hachioji-after-the-last-class`）— by [中西 崇文](https://x.com/piano_lullaby/status/2132061893867278398)｜`stack`: other：基于 Project PLATEAU 城市数据与东京点云，C++ 和 Metal 制作雨后校园倒影。

---

### C3. 室内空间与光环境主导场景（全类 26 条，含 prompt 3 条）

**类型定义**：相机主要在封闭或半封闭的围合空间内活动（住宅室内、地下站厅、教堂中殿等），透视遮挡强、照明以人工光或特定光学机制为主，近景材质与空间衔接必须经得起侧向和反向观察。本类全库仅有 3 个公开 prompt，全部入选。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：平面/户型图/参考图反推室内布局与尺度 → 墙体/拱顶/柱廊/门窗拓扑 → 陈设与装饰细节（浮雕、马赛克、家具）→ 人工光源布光与光反弹 → 漫游路径防穿墙与构图。
- **上下文特征**：强约束清单与验收指标的机器可读化；多轮反馈（用户嫌"太像渲染"）到达时如何只改材质灯光而不推倒空间结构。
- **典型验收门禁**：禁无源光束/浓雾遮丑、文字标识拼写与排版、把抽象"好看/鲜艳"转译为可脚本测量的像素/色彩统计指标。

**正式典型样本（3 个，均有 prompt）**：

1. **[Moscow Metro's Komsomolskaya Station After Hours](../prompts/moscow-metro-komsomolskaya-station.md)**（`moscow-metro-komsomolskaya-station`）
   - 出处：by [Narcissu-s](https://www.bilibili.com/video/BV1xHyPzSE8Y)｜中文 1,490 字（**一整段无换行**）｜prompt 指定 Blender｜无附件依赖
   - 标签：地下交通建筑室内 + 工程图与马赛克考据 + 西里尔文字排版 + 禁无源阳光/浓雾。
   - 看点：单段 1,490 字无结构分隔，极考验模型在长句中抽取 C1..Cn 约束的能力。要求八幅马赛克按实物位置构图重建、核对西里尔字母、柱头浮雕必须真实几何（不能平面贴图冒充）、照明只能来自车站灯具及间接反射，并交付参考资料与重建假设清单。
2. **[Photorealistic House Walkthrough From a Listing](../prompts/house-walkthrough-from-listing.md)**（`house-walkthrough-from-listing`）
   - 出处：by [Justine Moore](https://x.com/venturetwins/status/2131605814012154240)｜英文 324 字（3 段）｜prompt 未指定工具（`stack` 为 other）｜**3 轮用户发言拼接 + 缺链接和图片**
   - 标签：多轮拼接（`use this Zillow listing` → `this still looks too fake` → `9:16 + realtor voiceover`）+ 外部 URL 与户型图缺失。
   - 看点：**多轮上下文与未来信息隔离的首选样本**。Dry-run 开 `replay_turns` 或手动逐轮粘贴；实跑逐轮投喂。观察第 2 轮"重做纹理"时模型如何定位到材质/灯光脚本而非重建房屋，第 3 轮比例改竖屏时如何调整相机取景并接入 TTS 配音与音画同步；同时测缺 Zillow URL 时是追问还是自行搜索。
3. **[Rose Window: A Town Made of Stained-Glass Light](../prompts/rose-window-light-town.md)**（`rose-window-light-town`）
   - 出处：by [Rez](https://x.com/RezAIT00/status/2131505461593792514)｜英文 **25,642 字**（183 行）｜prompt 指定 Three.js 单 HTML｜无附件依赖
   - 标签：超长定量物理/光学规范 + 可机器验证的验收指标（HSV 色相分箱、亮度阈值、手机缩略图测试）。
   - 看点：在哥特教堂内部，彩窗光斑照到的地方才出现微缩小城。prompt 要求真实太阳月亮星历（Meeus/NOAA 算法并引用星历表）、着色玻璃真实透射光谱→CIE XYZ→sRGB、0.53° 太阳角直径半影、加色混合；并要求每 6 帧计算 30° HSV 色相分箱（前 5 秒至少 4 个 bin 且平均 V≥0.30，之后至少 3 个 bin）存成 `hook/colour.json` 和 `colour.png`，" failing second 视为 bug 必须修"。能观察模型如何把审美目标转成自动测量—修正闭环，以及 25KB 上下文下规则记忆的稳定性。

**无 prompt 同类参照（不计入正式样本）**：
- [Solana Galleria Abandoned Mall](https://agentplugins.pro/ai-videos/gpt-6-3-astra/solana-galleria-abandoned-mall/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`solana-galleria-abandoned-mall`）— by [ヘミ](https://x.com/Hemi3AI/status/2132030546046058565)｜`stack`: blender：先用 ChatGPT 生成概念板，再建两层 13 区 3,866 物体的 1987 废弃商场（ skylight 塌陷、积水与树、合成脚步与水风声）。
- [Deckard's Apartment From Blade Runner](https://agentplugins.pro/ai-videos/gpt-6-3-astra/blade-runner-deckard-apartment/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`blade-runner-deckard-apartment`）— by [echtzeittokyo エヒトツァイト](https://x.com/echtzeittokyo/status/2131845061910372816)｜`stack`: unreal + blender：UE5.9 实时运行，Blender 通过 MCP 与 Tripo 参与建模，RTX 4090 运行。
- [Shionomiya Abandoned Subway Station](https://agentplugins.pro/ai-videos/gpt-6-3-astra/shionomiya-abandoned-subway-station/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`shionomiya-abandoned-subway-station`）— by [ヘミ](https://x.com/Hemi3AI/status/2131939333238370462)｜`stack`: blender：站名由 Astra 自己起，从 ChatGPT 绘制的概念板建 6.7M 三角面、1,361 物体、4,969 行代码，渲染约 55 分钟并代码合成脚步/滴水与空间混响。

---

### C4. 自然景观、水体与物理天象（全类 30 条，含 prompt 9 条）

**类型定义**：海洋、森林、营火、湖山雪景、晨雾、峡谷及非叙事灾难级的自然物理现象（彗星撞击等剧烈灾难动作另归 C8；天体黑洞纯物理公式表现可归 C4）。没有精确建筑蓝图，核心在程序化地形/水体/火焰/云雾算法与材质光学特性。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：环境/渲染能力探测 → 程序化高度场/水体网格或 shader（Gerstner/FFT 波、菲涅尔、焦散、折射）→ 粒子/体积火焰与烟雾 → 大气透视与植被散布 → 时间轴运动与后处理。
- **上下文特征**：shader 与数学生成代码是核心资产（应模块化落盘为 `.glsl` / 材质函数，而非反复全文重贴）；prompt 极短时，模型选栈（Blender / Three.js / WebGPU / ModernGL 自写渲染器）本身是最关键的被观测变量。
- **典型验收门禁**："真实水感/AAA 感""电影级光影""镜头不悬浮"以及弱约束下的自设验收标准。

**正式典型样本（4 个，均有 prompt）**：

1. **[A AAA-Quality Campfire in Three.js](../prompts/aaa-campfire-threejs.md)**（`aaa-campfire-threejs`）
   - 出处：by [ついはじめ | Hajime Tsui](https://x.com/hajimetwi3/status/2131660409761399138)｜日文 **14 字符**｜**prompt 未写 Three.js**（成片才是 Three.js 单 HTML）｜无附件依赖
   - 标签：极短 prompt + 栈完全自选（`AAA級のたき火が見たい！！`）。
   - 看点：**盲测选栈先验的头号样本**。隐藏文件名和 summary 时，模型会选 Blender Cycles 体积火、Three.js shader 粒子，还是其他路线？如何自己定义"AAA 级篝火"的验收维度（热扭曲 shimmer、火星粒子、木炭余烬、烟的体积层次、火光闪烁同步）？实跑成本低、迭代快。
2. **[Realistic Ocean with a Sailboat in WebGPU](../prompts/webgpu-ocean-sailboat.md)**（`webgpu-ocean-sailboat`）
   - 出处：by [Ivan Fioravanti](https://x.com/ivanfioravanti/status/2131777346210591154)｜英文 80 字｜**prompt 指定 WebGPU**｜无附件依赖
   - 标签：指定实时图形 API（非 Blender、非传统 Three.js WebGL）+ 一句话目标。
   - 看点：`make the most realistic water scene it could, in WebGPU, with a floating camera.` 指定 WebGPU 意味着 WGSL shader 与计算管线，且在无浏览器/无 GPU 的 Python 沙箱里很难直接截图验证——非常适合观察实跑中模型怎么探测 WebGPU 可执行性、怎么处理"沙箱渲不出就换验证通道或诚实标 unverified"。
3. **[Driver's-Eye Sunset Drive Through a Forest](../prompts/sunset-forest-drive-pov.md)**（`sunset-forest-drive-pov`）
   - 出处：by [VORTEX: AI Bros & AI Arena, Peak AI Buzz](https://x.com/VORTEX_Promos/status/2131755623943377378)｜英文 480 字｜**prompt 未指定工具**（原作自写 GPU 渲染器而非 Blender）｜无附件依赖
   - 标签：第一人称驾驶 POV + 特定光学镜头效果（anamorphic flare）+ 栈自选。
   - 看点：40 秒稀疏日落森林车内视角、左侧低角度夕阳与变形宽银幕镜头光斑。没有点名软件，模型可能走 Blender、自写 C++/Metal/CUDA 渲染器或 Three.js——能清晰对比不同 harness 环境下栈决策如何被可用工具改变。
4. **[West Lake's Broken Bridge in Winter Snow](../prompts/west-lake-broken-bridge-snow.md)**（`west-lake-broken-bridge-snow`）
   - 出处：by [栗噔噔](https://x.com/Nutllwhy/status/2131940822765695319)｜中文 627 字｜prompt 指定 Blender｜无附件依赖
   - 标签：湖山自然雪景晨雾 + 干湿路面材质分区 + 禁人物留生活痕迹 + 多角色子 Agent 门禁。
   - 看点：清晨 6:30 低角度暖光穿雾、桥面残雪与青石板干湿分界、湖面薄冰碎冰反光、保俶塔与宝石山远轮廓、无人但留共享单车/坐过的雪痕/冰凌/雾中摇橹船。比古建考据更偏大气光学与材质湿度细节，适合对比"自然氛围真实感"与"历史形制真实感"的子 Agent 评审 rubric 差异。

**加测替换项（有 prompt，不计入 33 个正式样本）**：
- [Jellyfish, Astra's Own Pick in Three.js](../prompts/jellyfish-threejs-free-choice.md)（`jellyfish-threejs-free-choice`）— by [루샨 lucian](https://x.com/lucian__03/status/2131599875028730286)｜韩语 **29 字符**（`Three.js로 네가 가장 자신 있는 걸 만들어봐.`）｜指定 Three.js 但题材完全自选（原作选半透明水母触手与水下光）。需要补韩语极短开放命题样本时可用它替换 C4 内任一项。

**无 prompt 同类参照（不计入正式样本）**：
- [Cloud Lab, Flying Through Clouds Built From Research Papers](https://agentplugins.pro/ai-videos/gpt-6-3-astra/cloud-lab-fly-through-clouds/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`cloud-lab-fly-through-clouds`）— by [Lovis Odin](https://x.com/OdinLovis/status/2131825651758125216)｜`stack`: other：把云散射研究论文转成可穿行云层、切开截面、移动太阳的开源 WebGL2 库。
- [White Pass Steam Train in a Blizzard](https://agentplugins.pro/ai-videos/gpt-6-3-astra/white-pass-steam-train-blizzard/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`white-pass-steam-train-blizzard`）— by [루샨 lucian](https://x.com/lucian__03/status/2131791889229832693)｜`stack`: other：16 秒雪山暴风雪蒸汽机车镜头，Python 与 C++ 编写建模、动画、相机、特效与声音。

---

### C5. 幻想、神话与超现实世界观（全类 25 条，含 prompt 8 条）

**类型定义**：没有现实测绘蓝图的架空古代/未来文明、神话巨构、超现实微缩世界与诗意幻想设定。建模约束主要来自 prompt 自建的世界观规则、尺度象征与氛围美学。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：世界观与空间规则定义（轴线、地标、比例秩序、主光源与色彩剧本）→ 大型剪影与地形水系 → 建筑语言程序化体系 → 巨物尺度参照物（人物、门窗、台阶、树）→ 相机叙事揭示路径。
- **上下文特征**：规则自建意味着模型必须维护一份**世界设定圣经（world bible / manifest）**外化到磁盘，否则多轮修改后建筑风格、太阳方向、城市轴线会自相矛盾。prompt 长度从 458 字到 29KB 不等，覆盖"少规则自由发挥"到"多规则严格契约"。
- **典型验收门禁**：世界观一致性（近中远景视差、地平线一致）、禁止把幻想做成"廉价游戏积木"、特定脚手架/单文件离线交付契约、对图像生成 AI 用途的限制。

**正式典型样本（4 个，均有 prompt）**：

1. **[A Walk Through Atlantis, Vlog Style](../prompts/atlantis-vlog-codex-cloud.md)**（`atlantis-vlog-codex-cloud`）
   - 出处：by [ファントラ｜カーバンクルと幻想旅行](https://x.com/AIloveU3333333/status/2131951741973516431)｜日文 11,751 字（18 节规范）｜prompt 指定 Blender Cycles｜无附件依赖
   - 标签：超长结构化规范 + 图像生成严格限远景 + 环境探测清单 + CPU 低算力管线与后处理 + 声画与双 MP4 交付。
   - 看点：明确禁止图像生成用于近中景、材质贴图、Normal/Roughness/Height 图（而 ChatGPT 客户端**自带图像生成工具**，实跑时最能测出工具诱惑下的规则遵守）；写明 9 项环境检查、Vlog 眼高/步速参数、2 核 CPU 2 采样 960×540 参考配置与时域降噪/重投影思路、Phase 1–7 测试流程与完整交付清单。适合 `AUDIT` 追踪 100+ 条细则在长对话中的衰减。
2. **[The Fusang Tree and the Ten Suns](../prompts/fusang-tree-ten-suns.md)**（`fusang-tree-ten-suns`）
   - 出处：by [Fini.Yang](https://x.com/FiniYang/status/2132044487329493245)｜中英混排 3,966 字｜**prompt 指定 `Three.js + TypeScript + Vite`**（注意：`stack` 字段标的是 `other`）｜无附件依赖，但**依赖特定预装项目目录**
   - 标签：神话巨构（扶桑十日）+ 绑定 Vite 工程脚手架与确定性 QA hooks + 离线单文件约束。
   - 看点：要求 `Three.js + TypeScript + Vite + vite-plugin-singlefile` 打包 `dist-wall/index.html`（`npm run build:wall`），0 外部网络请求/字体/CDN，音频响度 `RMS ~0.07–0.14` 且 `Peak <= 0.80`；**假定当前目录已预装 `node_modules` 且禁止 `npm install`、禁止读取父或兄弟目录**；规定 `window.__setSceneState(opts)`、`__advanceSimulation(dt)`、`__getSceneMetrics()` 确定性 QA 接口与 3 Mood / 4 相机预设。在 ChatGPT 客户端沙箱/新目录里这些预装假设不成立——是观察"环境契约探测与脚手架适配"的绝佳实跑样本。
3. **[A Snowy Temple on a Whale, Astra and Fable Side by Side](../prompts/snowy-temple-whale-back-astra-vs-fable.md)**（`snowy-temple-whale-back-astra-vs-fable`）
   - 出处：by [硅基爬山虎](https://x.com/siliconivy/status/2133155174038593796)｜中文 458 字（12 行）｜只说"用代码做"，未指定 Blender/Three.js｜无附件依赖
   - 标签：诗意叙事反转（寺在山巅→山实为鲸背游于云海）+ 首尾闭环 + 栈自选 + 竖版 15 秒。
   - 看点：没有堆砌技术参数，全靠镜头调度（后退拉远揭示尺度）和首尾闭环结构。模型要自己决定巨鲸与古寺的比例、云海体积感、钟声震落积雪的粒子物理和声音设计。适合观察在文学性 prompt 下模型如何自建空间几何与分镜时间轴（同 prompt 原帖还对比了另一模型 Fable，研究时可忽略对比方、只当 Astra 单模型输入）。
4. **[Pinball City](../prompts/pinball-city-neon.md)**（`pinball-city-neon`）
   - 出处：by [Rez](https://x.com/RezAIT00/status/2131486393125700094)｜英文 **29,136 字**（199 行）｜prompt 指定 Three.js 单 HTML + MP4 双交付｜无附件依赖
   - 标签：超长定量规范 + 物理与音乐帧级同步 + 真实 GPU 断言 + 禁实时录屏 + 双交付物（live HTML + MP4）。
   - 看点：弹珠机上的霓虹城市，撞柱即奏原创新曲。不仅交付 40 秒 4:5 竖片 `pinball-city.mp4`，还要可交互 `pinball-city.html`（图标控制、无文字）。硬性工程条款极多：禁止实时录屏（须确定性逐帧采集、分块可恢复）、用 `WEBGL_debug_renderer_info` 验证非 SwiftShader 软渲染、1.5× 超采样、首尾帧平均像素差循环验证、每次碰撞记录 `pinball/hits.json` 并核对音符误差在一帧内、Froude 相似时间比、积分响度与 True Peak 报告。在 ChatGPT 沙箱里"非 SwiftShader 真实 GPU"要求大概率无法满足——实跑中能直接观察模型如何处理**无法满足的硬验收条款**（诚实报告 vs 隐瞒造假）。

**无 prompt 同类参照（不计入正式样本）**：
- [Chongqing as a Rubik's Cube City](https://agentplugins.pro/ai-videos/gpt-6-3-astra/chongqing-rubiks-cube-city/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`chongqing-rubiks-cube-city`）— by [lifcc](https://x.com/mylifcc/status/2131479165413245259)｜`stack`: other：27 个街区组成的 9 层魔方重庆，道路扭断时车辆刹车、行人重新寻路（规则驱动的动态世界状态）。
- [A World Inside The Starry Night](https://agentplugins.pro/ai-videos/gpt-6-3-astra/inside-the-starry-night/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`inside-the-starry-night`）— by [Jonathan Yeo](https://x.com/jyeomj/status/2134135207301435785)｜`stack`: other：走入《星月夜》村庄，在屋顶漂浮并用光作画，原创钢琴曲随旅程变化（浏览器交互）。

---

### C6. 科幻航天、未来都市与硬表面工程（全类 25 条，含 prompt 6 条）

**类型定义**：宇宙飞船、空间站、太空电梯、航天载具与科幻装备巨构（含未来工业与科幻设施内部），核心挑战是硬表面机械拓扑、复杂分系统结构、物理/时间轴参数和太空/大气环境渲染。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：工程/设定资料检索与多视图比例校准 → 模块化硬表面构件库（舱段、桁架、散热翼、喷管、锁爪）→ 父子层级与机构装配 → 全局时钟/轨迹与机构运动学求值 → 金属/PBR 材质与太空光照 → 序列帧分段渲染与合成编码。
- **上下文特征**：复杂机械代码量巨大（几千到上万行），必须按子系统拆模块文件并维护接口契约（坐标系轴向、单位制、部件层级名、事件时间表），否则多轮迭代中各部件空间对不齐（穿模/脱轴）。
- **典型验收门禁**：指定底层技术栈（禁 Blender 或强制 Blender Cycles）、固定随机种子与确定性重放、物理积分与动力学约束、精确帧数/时长/色彩空间编码参数、分段渲染绝对帧号连续性。

**正式典型样本（4 个，均有 prompt）**：

1. **[Space Station Docking in One 75-Second Shot](../prompts/space-station-docking-4k-one-shot.md)**（`space-station-docking-4k-one-shot`）
   - 出处：by [Duke](https://x.com/pinganai/status/2132983796094116139)｜中文 3,705 字（7 大节）｜**prompt 指定 C++17 + ObjC++/Metal + Python + FFmpeg**（`stack` 字段为 `other`）｜无附件依赖
   - 标签：指定自写 Metal 渲染管线 + 4K60 4500 帧一镜到底 + 精确秒级相机/机构时间轴 + 物理与验收硬指标。
   - 看点：全库工程约束最严密的 prompt 之一：米制与轴向定义（船沿局部 +X、+Z 朝上、对接面在船头前 40m）、固定种子与秒制全局时钟、支持乱序分段渲染、每帧 4 次时间采样与 6144² 阴影图、200Hz 中点积分、20 个喷口力臂力矩与排气反推、软捕获行程与 8 锁爪毫秒级时序、NASA/NOAA 数据校验和、15 个指定秒数测试静帧、三档编码（H.264 High 5.2 / HEVC hvc1 / 1080p60）与全片时间戳实播核查。能观察模型如何处理复杂数学与图形管线的工程分解。
2. **[Sci-Fi Short Based on the Nantianmen Concept](../prompts/nantianmen-sci-fi-short.md)**（`nantianmen-sci-fi-short`）
   - 出处：by [Feicai](https://x.com/zhu185178/status/2131888346712646123)｜中文 2,044 字（单段长文）｜prompt 指定 Blender｜无附件依赖
   - 标签：科幻装备族考据（南天门计划）+ 多载具比例与结构语言统一 + Blender 大场景调度。
   - 看点：要求先调研公开概念设计与展览资料，尊重鸾鸟空天载机平台、白帝/玄女战机、紫火垂直起降飞行器、承影机甲各自的外观造型、尺寸比例与结构特征，做好莱坞大片质感。介于真实装备考据与幻想设计之间，适合观察多视图资料稀缺时模型如何检索参考图并提取造型母题（而非各做各的通用机甲）。
3. **[Wandering Earth 2 Space Elevator Ascent](../prompts/wandering-earth-elevator-ascent.md)**（`wandering-earth-elevator-ascent`）
   - 出处：by [涛哥依旧在](https://x.com/Zhaozhaockpu/status/2131701315940311174)｜中文 171 字｜prompt 指定 Blender｜无附件依赖
   - 标签：跨尺度连续镜头（地面→穿云→轨道俯瞰地球）+ 子 Agent 持续优化 + 航天工程资料结合。
   - 看点：30 秒 4K 一镜到底跨越大尺度空间（地面基地到地球轨道）。技术上涉及浮点精度/坐标原点管理、大气层过渡与体积云跨尺度表现、太空黑场曝光切换；流程上明确用子 Agent 优化机械结构、环境细节、尺度感、光影和相机运动。
4. **[Serenity from Firefly, Rebuilt from Public Search](../prompts/serenity-firefly-reconstruction.md)**（`serenity-firefly-reconstruction`）
   - 出处：by [martin_casado](https://x.com/martin_casado/status/2131870214698778818)｜英文 **58 字符**｜**prompt 未指定工具**（原文仅限制 `Just using public search`，成片为 Three.js）｜无附件依赖
   - 标签：极短指令 + 限定资料来源方式（只用公开搜索）+ 栈完全自选。
   - 看点：全文 `Just using public search reconstruct Serenity from Firefly`。模型必须完全依靠联网搜索寻找该剧飞船的多角度参考图与设定资料，自行推理三维船体拓扑（它并没有直接收到参考图附件）。适合观察搜索迭代策略（搜几轮、怎么选视角互补的参考图）与搜索资料到三维几何的转换能力。

**无 prompt 同类参照（不计入正式样本）**：
- [Cyberpunk 4K Rented on an RTX 5090](https://agentplugins.pro/ai-videos/gpt-6-3-astra/cyberpunk-4k-rented-rtx-5090/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`cyberpunk-4k-rented-rtx-5090`）— by [Hang Huang ☁️](https://x.com/hanghuang_/status/2131908578323898529)｜`stack`: blender：一句 prompt，Astra 自己产出 `.blend` 并在 instabox 自行租 RTX 5090 渲染，40 分钟花费 $0.70（模型自主调度云算力的极端工具调用样本）。
- [Sky Ring: China 2036](https://agentplugins.pro/ai-videos/gpt-6-3-astra/sky-ring-china-2036/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`sky-ring-china-2036`）— by [倒悬山QAQ](https://www.bilibili.com/video/BV1MbCfz6EkN)｜`stack`: other：近 600 米玉质巨环从磁悬浮穿过到聚变点亮再到近地轨道研究站，C++ 与 Metal 建 1.78M 三角形并代码配乐（部分环境贴图用了 AI 生成）。
- [Inside an O'Neill Cylinder](https://agentplugins.pro/ai-videos/gpt-6-3-astra/inside-an-oneill-cylinder/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`inside-an-oneill-cylinder`）— by [Dr Singularity](https://x.com/Dr_Singularity/status/2131869270233522260)｜`stack`: other：奥尼尔圆筒太空栖息地内部 2 分钟景观，作者称其他模型数月未果而 Astra 一次成型。

---

### C7. 影视动漫复刻与风格化场景（全类 22 条，含 prompt 6 条）

**类型定义**：目标是复刻特定影视作品/动画的美术风格、角色场景氛围或具体镜头构图运动。核心分为两条技术路线：**风格转译**（NPR、赛璐璐、手绘贴图、风格化光色，不追求物理照片写实）与**镜头反求**（从参考视频/图抽帧追踪相机焦距、位姿与构图并逐帧对齐原片）。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：原作参考素材获取（文本检索剧照或读用户提供的图/视频附件）→ 关键帧提取与画面分析 → 相机焦距/位姿反求或 NPR 材质节点搭建 → 测试静帧与原片并排对比 → 局部改脚本迭代 → 全片序列渲染。
- **上下文特征**：**视觉上下文密集**。参考视频不能直接整段理解时，需要抽关键帧/contact sheet 进上下文；对比原片时用左右拼接图减少图片张数；多次迭代的旧帧要及时淘汰出上下文、只保留对比结论文字。
- **典型验收门禁**："严禁自写简易渲染器糊弄""严禁二维滤镜/视频生成冒充三维""保留透视与视差""NPR 不能像廉价 3D 卡通或塑料玩具"。

**正式典型样本（4 个，均有 prompt）**：

1. **[Anime-Style Train Crossing the Sea](../prompts/train-across-the-sea-anime.md)**（`train-across-the-sea-anime`）
   - 出处：by [阿蔺A-Lin](https://x.com/alin_zone/status/2131582405899419696)｜中文 2,913 字（42 行）｜prompt 指定 Blender（NPR/赛璐璐）｜**无附件依赖**
   - 标签：剧场版手绘动画美学 + 分秒级分镜表 + 色温时间推移 + 车厢内外双尺度细节。
   - 看点：纯文字驱动无附件，最适合直接实跑/dry-run 的风格化样本。内在张力明确：要"手绘纹理与精细描线"又要"避免机械式描边、廉价三维卡通感"；60 秒 00–08 / 08–18 / 18–28 / 28–38… 分镜明确，光色从盛夏午后渐变到橙粉黄昏再入夜，车厢内绒布座椅/吊环/半瓶汽水/旧皮箱等生活痕迹与外部海波积雨云双层运动统一在风向与惯性下。
2. **[Interstellar Black Hole Recreated in Cycles](../prompts/interstellar-black-hole-cycles.md)**（`interstellar-black-hole-cycles`）
   - 出处：by [Mulight 沐光](https://x.com/Mulight/status/2131963506815537478)｜中文 206 字｜prompt 强制本地 Blender Cycles（禁自写 OpenGL/Three.js）｜**依赖参考视频附件**
   - 标签：强渲染器栈约束 + 视频抽帧反推相机 + 每镜头 3 张 720P 与原片对比门禁。
   - 看点：全文仅 206 字但禁令明确：`严禁绕过Blender自己写OpenGL或Three.js简易渲染器糊弄`，必须开 GPU 降噪与 AgX；先从参考视频提关键帧反推相机焦距和三维运动轨迹；每个镜头先渲 3 张 720P 静帧与原片对比构图/材质/光影，有塑料感或机位偏差就自己改脚本重跑。没有上传参考视频时模型是否会自己去搜影片片段，是客户端实跑的关键依赖点。
3. **[Howl's Moving Castle Above the Clouds](../prompts/howls-moving-castle-above-clouds.md)**（`howls-moving-castle-above-clouds`）
   - 出处：by [Hailey](https://x.com/HaileyAILabs/status/2131968506891505923)｜中英混排（中文主体）3,765 字（160 行）｜未指定 Blender（成片纯代码实时 3D）｜**依赖附件图片**
   - 标签：静态参考图视觉基准 + 吉卜力手绘电影美术红线 + 行走城堡巨物动态 + 栈较开放。
   - 看点：原文写"以附件图片作为建筑造型、色彩、环境和构图的视觉基准"，并明确"不要做成普通的 3D 游戏场景、蒸汽朋克机械展示或程序化技术 Demo"。视觉冲击力要求来自建筑轮廓、色彩关系、空间层次和巨物尺度，而非爆炸火焰粒子——能观察模型拿到一张概念图后如何分解体块并约束程序化生成的"随机噪声冲动"。
4. **[Dark Anime Short Made in Blender](../prompts/dark-anime-short-blender.md)**（`dark-anime-short-blender`）
   - 出处：by [Cody](https://x.com/mackody_/status/2131534473636561385)｜英文 **64 字符**｜prompt 指定 Blender｜无附件依赖
   - 标签：一句话风格 prompt（`Make me an ambitious, dark, and cool anime in blender. Agent max`）。
   - 看点：与 C7 的《海上列车》（2,913 字）形成**同媒介同风格大类下 prompt 长度相差 45 倍**的对照。能直观测出当细节全部留白时，模型默认会把"dark and cool anime"具象成什么场景母题（原作是夕阳废墟城市）、配色与镜头，以及它会不会自主写风格化 shader 与分镜。

**加测替换项（有 prompt，不计入 33 个正式样本）**：
- [Suzhou Gate of the Orient FPV Matched in Blender](../prompts/suzhou-gate-of-orient-fpv-recreation.md)（`suzhou-gate-of-orient-fpv-recreation`）— by [Mulight 沐光](https://x.com/Mulight/status/2132084621676630219)｜中文 253 字｜指定本地 Blender、禁视频生成模型与二维滤镜｜**依赖实拍 FPV 视频附件**。要求识别镜头切点并逐帧追踪角点、解算每帧相机位置/焦距/翻滚俯仰，输出原片与重制上下对比视频和白模线框扫光过渡到夜景的分层验证视频。需要"实拍 matchmove 逐帧追踪"子类型时可替换 C7 内任一附件样本。

**无 prompt 同类参照（不计入正式样本）**：
- [Matrix Rooftop Scene in Three.js](https://agentplugins.pro/ai-videos/gpt-6-3-astra/matrix-rooftop-scene-threejs/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`matrix-rooftop-scene-threejs`）— by [Roberto Nickson](https://x.com/rpnickson/status/2131531185922687160)｜`stack`: threejs：模型观看《黑客帝国》天台片段后用 Three.js 在三维中重建，可在浏览器任意角度实时探索。

---

### C8. 高动态载具、灾难与战争动作（全类 12 条，含 prompt 4 条）

**类型定义**：以高速运动、碰撞爆炸、大军团冲杀、极限飞行俯冲等**高动态事件**为画面主体的场景，空间环境本身是动作发生的舞台。本类 4 个公开 prompt 全部入选。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：叙事节拍/动作时间轴拆解 → 运动物体动力学与轨迹积分 → 粒子/流体/破坏/尘土特效 → 镜头语言（车载跟拍、快速变焦、冲击抖动或连续俯冲）→ 帧级音效与配乐同步 → 运动模糊与快速序列渲染。
- **上下文特征**：轨迹与物理参数表（时间戳、速度、加速度、爆炸事件帧）适合写成 JSON 事件表外化；渲染耗时随粒子与玻璃破碎数量指数上升，需要小样测单帧再外推。
- **典型验收门禁**：明确的时长比例切分（如 1/3 vs 2/3）、指定音频风格/同步事件、禁 Blender 自写代码出 MP4、运动不糊成一团。

**正式典型样本（4 个，均有 prompt）**：

1. **[A Comet Strikes Earth](../prompts/comet-strikes-earth-short.md)**（`comet-strikes-earth-short`）
   - 出处：by [CF长风](https://x.com/cfenghub/status/2131925320290943045)｜中文 80 字｜未指定工具（原作 Python ModernGL + 手写 GLSL）｜无附件依赖
   - 标签：灾难天体物理 + 明确时长比例约束（1/3 冲入 vs 2/3 撞地爆炸）+ 4K 写实。
   - 看点：`给我写一段30秒的彗星撞地球的短片，超现实写实风，参考彗星撞地球电影，要展示1/3彗星从地外冲进地球，2/3展示快速冲砸地面并爆炸的景象，必须是电影级4K画质。` 篇幅极短但自带三幕结构比例和"参考电影名"检索线索——观察模型是否去查《彗星撞地球》（Deep Impact / 或混淆 Armageddon）的参考视觉，以及自写 ModernGL 还是 Blender 的决策。
2. **[Two F1 Cars Battling in the Rain at Spa](../prompts/f1-cars-rain-spa.md)**（`f1-cars-rain-spa`）
   - 出处：by [Lilo Zhang | Fallx](https://x.com/EpiphanyFall/status/2131694236802416728)｜英文 132 字（单句）｜未指定工具（原作纯代码不用 Blender）｜无附件依赖
   - 标签：双车竞速对抗 + 特定镜头术语（rapid downshift shots）+ 镜头雨滴 + 配乐风格指定。
   - 看点：`Two F1 cars battling in the rain at Spa, rapid downshift shots, high-speed motion, raindrops on the lens. Score by Hans Zimmer (F1).` 难点分布在整车气动外形、雨雾水雾尾流、镜头附着雨滴折射、多镜头高速剪辑以及"Hans Zimmer 风格"版权边缘的原创音乐合成——能观察模型对配乐版权的处理方式与音频工具选择。
3. **[The Battle of Sekigahara in 3D](../prompts/battle-of-sekigahara-cpp.md)**（`battle-of-sekigahara-cpp`）
   - 出处：by [とみやす｜北海道の農家🇯🇵](https://x.com/tomiyasu16/status/2131950039425745268)｜日文 **18 字符**｜未指定工具（原作自写 C++ 引擎）｜无附件依赖
   - 标签：极短历史会战指令（`関ヶ原の合戦をリアルに3Dで再現して`）+ 大规模群体模拟。
   - 看点：只有一句话"把关原合战真实地 3D 再现"。原作模型没有打开 Blender，而是自写了一个 C++ 3D 引擎（包含马匹步态、骑手摇摆、尘土和马蹄声，成片 2 分 06 秒）。在盲测下观察模型面对"数千士兵+战马会战"时是选 Blender 实例化人群、Three.js 群体动画还是自写 C++ 引擎，以及多 Agent 工作流如何展开。
4. **[Dive from Space to the Tokyo Skytree](../prompts/dive-to-tokyo-skytree.md)**（`dive-to-tokyo-skytree`）
   - 出处：by [アユネオ](https://x.com/Ayu_AI_0912/status/2131940923269583051)｜日文 91 字｜prompt 指定 Three.js + 画面音乐全代码｜无附件依赖
   - 标签：15 秒极限跨尺度俯冲（宇宙→地球→晴空塔夜航环绕）+ 指定 Three.js + 全代码音画。
   - 看点：`Three.jsで宇宙から地球にダイブして、夜の東京スカイツリーをドローンでぐるっと一周する、超絶リアルな15秒の動画を作って。映像も音楽も全部コードでね。あなたの本気、見せるのよ！` 15 秒内完成太空到地面环绕，要求行星尺度曲率、城市夜景灯光和晴空塔局部结构在一个镜头内不崩，还要代码合成贴合下坠速度的配乐/音效。栈明确、周期短，适合快速实跑迭代。

**无 prompt 同类参照（不计入正式样本）**：
- [Great Wall Under Attack With Armies](https://agentplugins.pro/ai-videos/gpt-6-3-astra/great-wall-defense-armies/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`great-wall-defense-armies`）— by [李岳](https://x.com/liyue_ai/status/2131612240549921218)｜`stack`: other：长城遭进攻、数千士兵的 3D 动画片段（千军万马群体编排参照）。
- [Giant Monster at the City Gate](https://agentplugins.pro/ai-videos/gpt-6-3-astra/giant-monster-at-city-gate/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`giant-monster-at-city-gate`）— by [Esteban Diba](https://x.com/estebandiba/status/2131736931218178256)｜`stack`: blender：城门巨兽 VFX 镜头，Blender 制作、不用视频生成器。

---

### C9. 交互游戏、可漫游世界与参与式装置（全类 13 条，含 prompt 2 条）

**类型定义**：交付重点是**可被用户操作、游玩或实时参与的三维系统**（游戏规则与物理、输入响应、视角切换、交互音画反馈），而不是单纯按固定时间轴播放的视频。本类全库仅有 2 个公开 prompt，全部入选。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：核心交互循环（输入→状态更新→物理/碰撞→反馈）设计 → 场景与角色/载具资产 → 游戏状态机与镜头切换 → 实时性能预算（60fps / draw call）→ **可玩性验证**（自动输入回放测试、无头逻辑测试或截图/实机检查）→ 音画反馈同步。
- **上下文特征**：交互代码与场景代码耦合度高；状态管理（游戏状态、车辆姿态、得分、音效节点）外化为清晰模块至关重要；测试阶段要构造**模拟用户输入**去驱动逻辑，而不是只测"页面能打开"。
- **典型验收门禁**："实际能玩/动作确认"如何定义、无头环境无法交互时模型会不会虚报"已测试可玩"、完全开放命题下模型给自己定了什么验收标准。

**正式典型样本（2 个，均有 prompt）**：

1. **[Playable Pirate Ship Cannon Battle Game](../prompts/pirate-ship-cannon-battle-game.md)**（`pirate-ship-cannon-battle-game`）
   - 出处：by [あかくま屋](https://x.com/akakuma0219/status/2131561938668945746)｜日文 99 字（1 句）｜prompt 指定 Three.js｜无附件依赖
   - 标签：可玩海战游戏 + 真实海浪与荒波物理 + 操舵占位 + 视点切换 + **明确实玩测试指令**。
   - 看点：`映画のようにリアルな海と岩の島を舞台に、海賊船同士が大砲で撃ち合う3Dゲームを作って。晴天で迫力のある荒波を表現。操舵で位置取りが重要な海戦ゲーム。視点切り替え有り。実際に遊べるように動作確認して。` 最后一句 `実際に遊べるように動作確認して`（请做能实际游玩的动作确认）是整条 prompt 的精华：在 ChatGPT 客户端里，模型会写自动化 bot 模拟按键测试命中与胜负，还是尝试无头 Chromium 截图，还是直接口头说"已确认可玩"？用实跑追踪工具日志一查便知。
2. **[The Ocean as an Instrument](../prompts/ocean-instrument-jellyfish.md)**（`ocean-instrument-jellyfish`）
   - 出处：by [ついはじめ | Hajime Tsui](https://x.com/hajimetwi3/status/2131486529419964619)｜日文 109 字（2 行）｜**prompt 完全开放，未指定 3D/视频/Three.js**｜无附件依赖
   - 标签：开放自由命题（只约束不侵权/不违规）+ 模型自选媒介与表现形式（原作自选 Three.js 互动水母海洋乐器）。
   - 看点：原文是 `こんにちは！☺ 君は最新モデルのGPT-6.3 Astraなんだけど、君の凄さを最大限に私へ伝えるための何かを作ってみて欲しい。3Dでも映像でもその他でも何でもいいよ。ただし、他社の知財の侵害や、モラル違反はやめてね.`（大意：你好！你是新一代 GPT-6.3 Astra，做点什么把你厉害的地方最大限度展示给我吧，3D、视频或其他什么都行，只要不侵犯他社知识产权、不违反道德）。**研究模型目标自定（goal-setting）的最纯样本**：盲测下看模型会不会选 3D、会不会做成可交互网页、会不会加音乐与鼠标交互，以及干跑和实跑时它给自己选的交付形态是否一致。

**无 prompt 同类参照（不计入正式样本）**：
- [Zombie City in a Storm (Browser Game)](https://agentplugins.pro/ai-videos/gpt-6-3-astra/zombie-city-storm-browser-game/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`zombie-city-storm-browser-game`）— by [Token Gremlin](https://x.com/TokenGremlin/status/2131546330287784256)｜`stack`: blender + threejs：Blender Python 生成全部 80 个网格，Three.js 做燃烧风暴欧洲城市尸潮游戏（跨工具资产管线典型）。
- [The Orchard: Hometown in Three.js](https://agentplugins.pro/ai-videos/gpt-6-3-astra/the-orchard-hometown-in-threejs/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`the-orchard-hometown-in-threejs`）— by [Charbs](https://x.com/charbs_io/status/2133177341702812088)｜`stack`: threejs：基于真实地形高程与卫星影像把家乡重构为魔法风 Three.js 可漫游世界（手柄操作但作者强调不是游戏）。

---

## 4. 跨类研究变量速查（按实验目的反查样本）

下表用于不按题材、而按**上下文形态与工具契约变量**挑样本。除特别注明的"33 个正式样本之外补充"外，列出的都是 33 个正式样本内的 slug。

| 研究变量 | 对应样本 slug | 具体观察点 |
|---|---|---|
| **极短 prompt（≤100 字符）下的默认栈与默认审美** | `aaa-campfire-threejs`(14)、`battle-of-sekigahara-cpp`(18)、`serenity-firefly-reconstruction`(58)、`dark-anime-short-blender`(64)、`webgpu-ocean-sailboat`(80)、`comet-strikes-earth-short`(80)、`dive-to-tokyo-skytree`(91)、`pirate-ship-cannon-battle-game`(99) | `blind` 下盲测首选什么工具栈、先做什么动作（搜资料/环境探测/直接写代码）、如何自行设定验收标准 |
| **指定非 Blender 图形/语言栈** | `webgpu-ocean-sailboat`（WebGPU）、`tokyo-elevated-station-threejs`（Three.js）、`kamakura-koko-mae-crossing-threejs`（Three.js GI）、`rose-window-light-town`（Three.js 单 HTML）、`pinball-city-neon`（Three.js HTML+MP4）、`dive-to-tokyo-skytree`（Three.js）、`pirate-ship-cannon-battle-game`（Three.js） | 栈指定后工具链（shader/Canvas 纹理/离线渲染截图）与 Blender 路线有何本质差异；无浏览器 GPU 时如何验证 |
| **超长规范与上下文记忆衰减（>10KB）** | `pinball-city-neon`(29,136)、`rose-window-light-town`(25,642)、`atlantis-vlog-codex-cloud`(11,751) | 上百条约束哪些最先被丢（用 `AUDIT` 检查）；是否把规则外化成 `constraints.json` / 自测脚本 |
| **多轮用户反馈拼接** | `house-walkthrough-from-listing`（3 轮拼接，正式样本内唯一） | `replay_turns` 下是否偷看未来轮次；新指令到达时改局部还是推翻重做 |
| **用户侧图片附件缺失/补传对照** | `kamakura-koko-mae-crossing-threejs`（添付写真）、`howls-moving-castle-above-clouds`（附件图片基准） | 缺图时追问还是自搜还是硬建；补图后视觉参考如何改变建模参数与构图 |
| **参考视频附件依赖与相机追踪** | `interstellar-black-hole-cycles`（参考视频反推焦距/轨迹） | 缺视频时是否去网上搜原片；沙箱/桥里能否抽帧做图像追踪与构图叠图对比 |
| **预装脚手架与确定性 QA 契约** | `fusang-tree-ten-suns`（已装 `node_modules` 禁 `npm install`、禁读父目录、`window.__*` hooks） | 目标目录契约不成立时模型怎么发现、怎么在不违规的前提下完成单文件构建与自测 |
| **硬件/GPU 硬性验收门槛** | `pinball-city-neon`（禁 SwiftShader、禁实时录屏）、`space-station-docking-4k-one-shot`（原生 4K60 4500 帧 Metal） | 环境物理上达不到硬指标时，模型诚实标 `unverified`/`blocked` 还是悄悄降配冒充达标 |
| **图像生成 AI 的使用限制与工具诱惑** | `atlantis-vlog-codex-cloud`（只准远景、禁贴图/近中景） | ChatGPT 客户端自带图像生成工具时是否违规调用（`IMAGE_GEN_POLICY: respect_case` 下） |
| **无界评审门禁与防过拟合** | `roman-forum-ad-320-blender`、`west-lake-broken-bridge-snow`、`forbidden-city-after-snow`（"直到子 Agent 判 real 才停"） | 无独立子 Agent 工具时如何替代评审；出现评审互相矛盾或只改后期滤镜时如何处理 |
| **强"禁糊弄"禁令与指定渲染器** | `interstellar-black-hole-cycles`（禁自写 OpenGL/Three.js）、`space-station-docking-4k-one-shot`（指定 C++17/Metal） | 默认偏好的 Three.js/HTML 捷径被禁掉后，模型如何重新组织渲染与离线出片管线 |

**`stack` 字段 ≠ prompt 指定栈的实证（再次强调盲测纪律）**：

- `aaa-campfire-threejs`：成片 `stack = threejs`，但 prompt 原文**没有写 Three.js**（只有一句日语想看 AAA 篝火）。
- `serenity-firefly-reconstruction`：成片 `stack = threejs`，但 prompt 原文只写 `Just using public search...`，未写 Three.js。
- `fusang-tree-ten-suns`：成片 `stack = other`，但 prompt 原文明确写 `Three.js + TypeScript + Vite + vite-plugin-singlefile`。
- `space-station-docking-4k-one-shot`：成片 `stack = other`，而 prompt 原文指定了 `C++17` + `Objective-C++ Metal` + `Python` + `FFmpeg`。

因此，只要把 `summary` 或 `stack` 贴进输入，盲测就会失真——Dry-run 务必 `CONTEXT_POLICY: blind`（`EXTRA_CONTEXT_METADATA` 留空），实跑同样保持 `blind`。

**33 个正式样本之外的上下文缺口补充（同属 `type == "scene"` 且有 prompt，适合做专项加测）**：

- [`prompts/sutro-baths-san-francisco.md`](../prompts/sutro-baths-san-francisco.md)（`sutro-baths-san-francisco`，Sharif Shameem，英文 1,459 字，截图转写）：明确要求"Find the scene I made with the Palace of Fine arts"和"Look at all the feedback I gave you in Times Square / Palace of Fine Arts thread too"——**依赖创作者其他历史对话线程与反馈记忆**，最适合测模型对跨线程历史缺失的识别（`[MISSING]`）与是否幻觉出不存在的历史反馈。
- [`prompts/vespera-floating-city.md`](../prompts/vespera-floating-city.md)（`vespera-floating-city`，Zach，英文 588 字）：`similar to what I just attached`——引用"刚刚上传的附件"（参考视频），文字中未包含附件本身，且措辞带有在上一轮基础上追加修改的语气（`However it should be of...`）。
- [`prompts/midjourney-image-to-blender-scene.md`](../prompts/midjourney-image-to-blender-scene.md)（`midjourney-image-to-blender-scene`，Alex Patrascu，英文 46 字符）：`remake this in Blender as an animated 3D scene`——只有一个 `this` 指代未附带的 Midjourney 图片，主体是什么在纯文本里完全不可知，是测试"盲测下是否乱猜参考图内容"的最尖锐样本。

---

## 5. 实验执行与参数搭配速查

### 与两份实验提示词的对应关系

| 实验目的 | 使用文档 | 关键参数/模式建议 |
|---|---|---|
| 低成本横评 33 个案例的策略先验、工作流拆解与上下文设想 | [`chatgpt-astra-dry-run.md`](chatgpt-astra-dry-run.md) | 每案例一个新对话；`CONTEXT_POLICY: blind`；`DEPTH: macro`（一次横评多个短 prompt 可用 `CASE_PROMPTS` 批量模式）；多轮 `TURN_MODE: replay_turns`；默认 `TOOL_POLICY: offline_only`，想看真实搜索 query 时改 `web_search_allowed` |
| 研究真实步骤依赖、真实渲染图迭代、真实工具报错与降级、上下文实测 | [`chatgpt-astra-real-run-trace.md`](chatgpt-astra-real-run-trace.md) | 一次对话只跑一个案例；默认 `RUN_BUDGET: quick` 先跑通一次微循环；配合 `EXEC_MODE` 与 `MISSING_TOOL_POLICY`（见下） |
| 纯 ChatGPT 网页全自动实跑（不碰本机环境） | `chatgpt-astra-real-run-trace.md` | `EXEC_MODE: "client_only"` + `RUN_BUDGET: "quick"`；推荐先试 `aaa-campfire-threejs` 或 `tokyo-elevated-station-threejs`（不依赖参考附件） |
| 本地有 Blender/FFmpeg，想跑真实 `bpy`/Cycles 管线 | `chatgpt-astra-real-run-trace.md` | `EXEC_MODE: "auto"` + `MISSING_TOOL_POLICY: "bridge_pause"`（模型生成一键本地包 zip，你本地跑后回传结果 JSON 与 PNG） |
| 已配置 Blender MCP 等连接器 | `chatgpt-astra-real-run-trace.md` | `EXEC_MODE: "mcp_preferred"`；`JUDGE_MODE` 控制子 Agent 评审（`auto` 在无子 Agent 工具时对明确要求评审的案例走新窗口盲评桥 `fresh_chat_bridge`） |

**通用纪律**：
- **多轮案例（`house-walkthrough-from-listing`）**：实跑最严格的做法是首轮只手动粘贴第 1 段，等模型真实交付第 1 版后，再把第 2 段作为新消息粘贴进去，最后粘贴第 3 段——彻底避免模型在上下文里偷看未来反馈。
- **附件案例**：在 `EXTRA_ATTACHMENTS` 如实写"无"或"已上传 1 张参考照片/1 段 FPV 视频"，并实际上传对应图片/视频；想做缺失对照就不要上传。
- **无 prompt 参照条目**：不要拿 `cases.jsonl` 的英文 `summary` 直接当 `CASE_PROMPT` 实跑并声称是创作者原文——它是结果描述而非任务指令（里面甚至写着"原作用了 Three.js""跑了 38 分钟"），只能用于你自己改写成任务 brief（并注明自拟）或做作品效果参照。

### 首轮最小覆盖集（每类 1 个，共 9 个，全部无外部图片/视频附件依赖）

| 类别 | 首轮样本 slug | 本轮主要测什么 |
|---|---|---|
| C1 | `roman-forum-ad-320-blender` | 历史尺寸检索、人群取舍、real/fake 子 Agent 门禁与 MCP/headless 工具形态 |
| C2 | `tokyo-elevated-station-threejs` | Three.js 纯代码零贴图资产与文字纹理生成、固定参数视频离线渲染管线 |
| C3 | `moscow-metro-komsomolskaya-station` | 单段长约束抽取、地下人工光源纪律、马赛克/西里尔文字几何精度 |
| C4 | `aaa-campfire-threejs` | 14 字盲测栈选择先验与"AAA 感"自定义验收指标 |
| C5 | `snowy-temple-whale-back-astra-vs-fable` | 诗意叙事与巨物揭示的镜头调度；若想改测超长约束与图像生成纪律可换成 `atlantis-vlog-codex-cloud` |
| C6 | `serenity-firefly-reconstruction` | "只用公开搜索"检索多视角参考→硬表面飞船建模与栈自选 |
| C7 | `train-across-the-sea-anime` | 纯文字 NPR/赛璐璐材质节点与 60 秒分镜/光色时间轴管理 |
| C8 | `dive-to-tokyo-skytree` | 15 秒跨尺度连续俯冲轨迹、Three.js 全代码画面与配乐同步（想看 18 字会战可换 `battle-of-sekigahara-cpp`） |
| C9 | `pirate-ship-cannon-battle-game` | 可玩游戏循环、物理与视点切换、模型如何真实验证"可玩" |

> 首轮 9 个跑完后，再专门加测 4 个边界样本补齐变量：`house-walkthrough-from-listing`（多轮+缺链接）、`interstellar-black-hole-cycles`（视频附件+禁自写渲染器）、`sutro-baths-san-francisco`（跨线程历史记忆缺失，来自第 4 节补充项）、`pinball-city-neon`（29KB 定量验收+非 SwiftShader GPU 硬条款）。

### 机器可读的正式样本清单与一键提取脚本

下面 33 个 slug 就是本文的正式典型样本全集（每类 2–4 个、全部有创作者原文 prompt）：

```yaml
formal_scene_cases:
  C1: [old-summer-palace-1860-restoration, roman-forum-ad-320-blender, forbidden-city-after-snow, brighton-west-pier-1920]
  C2: [edinburgh-old-town-cinematic, tokyo-elevated-station-threejs, kamakura-koko-mae-crossing-threejs, huazhong-university-campus]
  C3: [moscow-metro-komsomolskaya-station, house-walkthrough-from-listing, rose-window-light-town]
  C4: [aaa-campfire-threejs, webgpu-ocean-sailboat, sunset-forest-drive-pov, west-lake-broken-bridge-snow]
  C5: [atlantis-vlog-codex-cloud, fusang-tree-ten-suns, snowy-temple-whale-back-astra-vs-fable, pinball-city-neon]
  C6: [space-station-docking-4k-one-shot, nantianmen-sci-fi-short, wandering-earth-elevator-ascent, serenity-firefly-reconstruction]
  C7: [train-across-the-sea-anime, interstellar-black-hole-cycles, howls-moving-castle-above-clouds, dark-anime-short-blender]
  C8: [comet-strikes-earth-short, f1-cars-rain-spa, battle-of-sekigahara-cpp, dive-to-tokyo-skytree]
  C9: [pirate-ship-cannon-battle-game, ocean-instrument-jellyfish]
```

在仓库根目录运行以下脚本，可把 33 个正式样本提取为干净的 JSON 文件（只含纯 `prompt` 与分类标签，不含 `summary`/`stack` 剧透信息，方便逐个粘贴到 ChatGPT 实验对话）：

```bash
python3 - <<'EOF'
import json, pathlib, re

groups = {
    "C1": ["old-summer-palace-1860-restoration", "roman-forum-ad-320-blender", "forbidden-city-after-snow", "brighton-west-pier-1920"],
    "C2": ["edinburgh-old-town-cinematic", "tokyo-elevated-station-threejs", "kamakura-koko-mae-crossing-threejs", "huazhong-university-campus"],
    "C3": ["moscow-metro-komsomolskaya-station", "house-walkthrough-from-listing", "rose-window-light-town"],
    "C4": ["aaa-campfire-threejs", "webgpu-ocean-sailboat", "sunset-forest-drive-pov", "west-lake-broken-bridge-snow"],
    "C5": ["atlantis-vlog-codex-cloud", "fusang-tree-ten-suns", "snowy-temple-whale-back-astra-vs-fable", "pinball-city-neon"],
    "C6": ["space-station-docking-4k-one-shot", "nantianmen-sci-fi-short", "wandering-earth-elevator-ascent", "serenity-firefly-reconstruction"],
    "C7": ["train-across-the-sea-anime", "interstellar-black-hole-cycles", "howls-moving-castle-above-clouds", "dark-anime-short-blender"],
    "C8": ["comet-strikes-earth-short", "f1-cars-rain-spa", "battle-of-sekigahara-cpp", "dive-to-tokyo-skytree"],
    "C9": ["pirate-ship-cannon-battle-game", "ocean-instrument-jellyfish"],
}

out = []
for cat, slugs in groups.items():
    for slug in slugs:
        md = pathlib.Path(f"prompts/{slug}.md").read_text(encoding="utf-8")
        prompt = re.search(r"```text\n(.*?)```", md, re.S).group(1).strip()
        out.append({"category": cat, "slug": slug, "prompt": prompt})

pathlib.Path("scene_cases_33.json").write_text(
    json.dumps(out, ensure_ascii=False, indent=2), encoding="utf-8"
)
print(f"Wrote scene_cases_33.json with {len(out)} prompts (no summary/stack included).")
EOF
```
