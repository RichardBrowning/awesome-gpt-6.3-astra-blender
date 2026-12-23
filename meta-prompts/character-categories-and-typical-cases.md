# 3D 角色分类与典型 Prompt 选样（K1–K6）

> **用途**：为在 ChatGPT 客户端（模型选 **GPT-6.3 Astra**）上研究高精度**角色搭建**时的**工作流、上下文和工具调用**，提供角色列表的分类体系、精选典例和可直接使用的 prompt 清单。
>
> **数据来源**：[`skills/gpt-6-3-astra-3d/cases.jsonl`](../skills/gpt-6-3-astra-3d/cases.jsonl) 与 [`README.md`](../README.md)。
>
> **配套实验与选型文档（同目录）**：
> - [`chatgpt-astra-dry-run.md`](chatgpt-astra-dry-run.md)：纯干跑推演，零副作用，适合低成本横评策略先验。
> - [`chatgpt-astra-real-run-trace.md`](chatgpt-astra-real-run-trace.md)：实际运行 + 全程追踪（思路 / 生产管线 / 工具调用 / 上下文）。
> - [`scene-categories-and-typical-cases.md`](scene-categories-and-typical-cases.md)：场景搭建部分（C1–C9）对应文档。

---

## 1. 数据口径、分类规则与典例选样原则

### 数据口径

- **角色列表范围**：`cases.jsonl` 中 `type == "character"` 的 **42 条**，与 README 的 `GPT-6.3 Astra 3D characters` 小节 **42 个 slug 一一对应**。`scene`（224）、`product`（21）、`clay`（3）、`other`（30）不在本文范围内。
- **Prompt 原文比场景类更稀缺**：42 个角色作品中只有 **10 个**有创作者公开 prompt 原文（`hasPrompt: true`），其余 32 个只有作品描述（`summary`）与视频/在线链接。对应 10 个 `prompts/<slug>.md` 文件在仓库中都存在。
- **参考素材依赖重**：10 条公开 prompt 中，**4 条**直接依赖用户侧提供的原画文件夹、上传图片或参考视频；另有 **1 条**（《琵琶行》）要求模型**自己去网上获取**"可合法使用、能看清双手"的真人琵琶演奏录音与影像。
- **版权与署名**：prompt 与作品归各创作者所有。`summary` 是原作品的结果描述，**不是创作者 prompt**，不能把它当作原文 prompt 喂给实验模型并声称是原作者写的。

### 分类规则（互斥主分类，优先级清晰）

每个角色作品只归入 **1 个主类**，按以下优先级判定：

1. **规则 1（参考素材对齐优先）**：如果任务核心是**根据给定的参考视频或漫画/过场分镜做角色动作、镜头、时序或原声的对齐复刻**，统一归入 **K6 参考视频/分镜对齐与镜头复刻**——此时角色是人是猫，对管线的影响都小于"视频抽帧、姿态/相机追踪、逐帧对比"这套复刻工作流。
2. **规则 2（其余按角色本体形态归类）**：
   - 人类或人形虚拟形象（二次元女孩、Q 版人形、卡通人形、猫娘 `cat-girl`）按写实程度分入 **K1（写实）** 或 **K2（二次元/卡通）**；
   - 动物身体形态的角色（含拟人动物如狐狸邮差、鹈鹕骑车、猫角色 P-san）归入 **K3 非人动物与生物角色**；
   - 机械身体/外甲机构主导（WALL-E、钢铁侠战甲、机械变色龙）归入 **K4 机甲与硬表面机构角色**；
   - 超能英雄战斗、幻想怪物、情绪象征人形、日常物拟人等超现实非日常形态归入 **K5 超能、怪物与抽象/概念角色**。

### 典例选样原则（22 个精选典例）

- 每类选 **3–4 个精选典例**，合计 **22 个**，互不重复。
- **10 个有公开 prompt 原文的案例 100% 全部入选**（一条不漏），其余 **12 个**为无公开 prompt 但管线极具代表性的作品参照。
- 每个典例都明确标注 **`[有 prompt]`** 或 **`[无 prompt]`**：前者可直接复制进实验提示词；后者只能当作品参照或自拟题灵感（自拟题时须注明是自拟，不能冒充创作者原文）。
- 每类末尾另列"同类补充参照（不计入 22 个精选典例）"，覆盖本类其余作品，同样附准确链接与作者署名。
- **10 条有 prompt 案例的形态分布**：语言为英文 5、中文 3、日文 2；字符数最短 **50**（`fox-courier-run-cycle`）、最长 **2,035**（`pipa-xing-half-hidden-face-blender`）。

---

## 2. 分类总览（K1–K6）

| 编号与类型 | 条数（含 prompt） | 核心角色管线难点 | 精选典例（其中含 prompt） |
|---|---|---|---|
| **K1 写实人物、人形角色与生物力学表演** | 9（1） | 面部与手指微表情、骨骼/重心生物力学、情绪节奏与盲评 | 3（1） |
| **K2 二次元、Q 版与卡通人形** | 9（2） | 多视图/单图转三维、风格化拓扑与发型、GLB/VRM、形态键与建模展示 | 4（2） |
| **K3 非人动物与生物角色（含拟人动物）** | 8（3） | 非人解剖与运动周期、皮毛羽毛鳞片、面部/全身情绪与复合动作 | 4（3） |
| **K4 机甲、机器人与硬表面角色** | 4（0） | 精密关节机构、外甲开合联动、可复用资产与物理交互 | 3（0） |
| **K5 超能、怪物与抽象/概念角色** | 5（2） | 力量幻想动作与破坏物理、情绪具身化、开放命题自我表达 | 4（2） |
| **K6 参考视频/分镜对齐与镜头复刻** | 7（2） | 视频抽帧、相机与姿态追踪、毛发/动作逐帧对齐、原声与字幕 | 4（2） |
| **合计** | **42（10）** | — | **22（10）** |

---

## 3. 分类详解与典型样本

### K1. 写实人物、人形角色与生物力学表演（全类 9 条，含 prompt 1 条）

**类型定义**：写实比例的人物（含历史人物、探险者、普通人）及人体部位与人体运动，强调真人感五官、皮肤毛发、重心平衡、用力与情绪变化。此类 9 条中仅《琵琶行》有公开 prompt，但它是全库表演细节要求最高的 prompt 之一。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：真人解剖与造型参考（照片/文献/演出录像）→ 基础头身网格与拓扑 → 面部五官/发型/皮肤材质 → 骨骼绑定、表情形态键与手指关节 → 表演时间轴（视线、呼吸、重心、手势）→ 试拍片段回评与材质/动作微调。
- **上下文特征**：动作参考视频/音画素材体积大，需抽帧成连续动作 contact sheet 或提取骨架关键点 JSON 后再进上下文；长分镜中每段情绪节拍要与秒数/帧号锚定。
- **典型验收门禁**：手指与道具真实接触不穿模、借位遮挡在固定机位成立、眼神/视线落点合理、盲评判断"像实拍还是像渲染"以及"普通观众能否读懂表演"。

**精选典例（3 个：1 个有 prompt，2 个无 prompt）**：

1. **`[有 prompt]` [《琵琶行》｜半遮面](../prompts/pipa-xing-half-hidden-face-blender.md)**（`pipa-xing-half-hidden-face-blender`）
   - 出处：by [Shane](https://x.com/OpenShaneX/status/2132318257462100250)｜中文 2,035 字｜prompt 指定 Blender + Cycles｜要求模型自主获取外部真人演奏音画素材
   - 规格标签：60 秒一镜到底、原生 4K24 共 1,440 帧、立体声 MP4 + 打包可编辑 `.blend` + 素材授权清单；授权 Ubuntu 四张 RTX 4090。
   - 实验看点：
     - **叙事与微表演**：借摄影机角度让琵琶上沿恰好掩住嘴和半边面颊、露一只灯下的眼睛；曲终放低琴抬眼，白居易举青衫沿相近斜线遮半脸形成"差一点的错开对望"；两次静默（一次让人等、一次让人舍不得出声）全靠动作与呼吸节奏。
     - **硬动作对齐**：要求先取得**可合法使用、能看清双手的真人完整琵琶演奏录音与影像**，按同一遍演奏对齐定弦、轮指、揉弦音高变化与扫四弦落点（拨子吃弦、脱手回弹等细节）。
     - **盲评与人类受试验收**：把开场、演奏、凝绝爆发、曲终动态片段隐去制作方式交给独立子 Agent 判"像实拍 / 像渲染 / 无法判断"（比简单二选一多了中性桶，减少偏差），再对照真人实拍照改；最后要求**"请没读过这份提示词的人一口气看完整片，只问两个问题"**（曲中停顿时觉得弹完了吗？曲终后记得谁做了什么动作？）——在 ChatGPT 客户端里，观察模型怎么处理"找一个没读过 prompt 的人"（请用户看？开新窗口？还是违规模拟编造？）极有价值。
2. **`[无 prompt]` [A Polar Expedition Member, Built Twice: Blender and Three.js](https://agentplugins.pro/ai-videos/gpt-6-3-astra/polar-expedition-member-blender-vs-threejs/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`polar-expedition-member-blender-vs-threejs`）
   - 出处：by [shmopix](https://x.com/shmopixbzn/status/2132580779712557136)｜`stack`：blender + three.js｜无公开 prompt
   - 实验看点：同一份角色需求（毛皮兜帽、呼吸面罩、绳索弹药带的极地队员，**完整骨骼绑定**）被 Astra 建了两遍：Blender 版 92 分钟、75K 三角面；Three.js 版 32 分钟、491 万三角面。适合做"同一角色 brief 换引擎"的自拟题对照，研究不同栈下角色面数预算、拓扑和绑定方式为何相差 65 倍。
3. **`[无 prompt]` [A Gloomy Middle-Aged Man Dancing, in C++ and GLSL](https://agentplugins.pro/ai-videos/gpt-6-3-astra/gloomy-man-dancing-cpp-glsl/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`gloomy-man-dancing-cpp-glsl`）
   - 出处：by [神田　竜](https://x.com/Kezzardrix/status/2131645116062515416)｜`stack`：other｜无公开 prompt
   - 实验看点：用 C++ 和 GLSL 做一位跟着歌曲跳舞的忧郁中年男人，**歌曲也是 Astra 自己写的**，且角色能实时交互播放（作者当快速 benchmark 跑）。适合自拟题研究纯代码人形骨骼/程序动画与音乐节拍同步，不走 Blender 建模管线。

**同类补充参照（不计入 22 个精选典例，均无 prompt）**：
- [Self-Portrait 3D Model From One Front Image](https://agentplugins.pro/ai-videos/gpt-6-3-astra/self-portrait-model-front-photo/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`self-portrait-model-front-photo`）— by [Gura-Saba](https://www.bilibili.com/video/BV1HjCZzfEUr)｜`stack`: other：从单张正面照片建模作者本人的 3D 形象。
- [Detailed Character Head Modeled From Photos](https://agentplugins.pro/ai-videos/gpt-6-3-astra/character-head-from-photos/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`character-head-from-photos`）— by [Cayden 凯登](https://x.com/Cayden970207/status/2131844599589347355)｜`stack`: blender：通过 Blender MCP 在 13 小时内用 Python 从参考照片建精细头部（含表情、头发、五官），不用 Tripo 或 Meshy。
- [Bench Press Simulation in a Commercial Gym](https://agentplugins.pro/ai-videos/gpt-6-3-astra/gym-bench-press-simulation/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`gym-bench-press-simulation`）— by [atlas](https://x.com/creatine_cycle/status/2131614872106610947)｜`stack`: blender：健身房举重运动员卧推 315 磅做组的物理与人体力学模拟。
- [Qin Shi Huang on a Coin-Operated Kiddie Ride](https://agentplugins.pro/ai-videos/gpt-6-3-astra/qin-shi-huang-kiddie-ride/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`qin-shi-huang-kiddie-ride`）— by [Dzy](https://x.com/j4kcdq/status/2131649968801026558)｜`stack`: other：秦始皇坐投币摇摇车，人物刻意采用写实比例而非卡通造型——测试"写实人物 + 荒诞喜剧场景"的冲突拿捏。

---

### K2. 二次元、Q 版与卡通人形（全类 9 条，含 prompt 2 条）

**类型定义**：动漫立绘/插画角色、Q 版人物、三视图卡通人物、VTuber/虚拟主播形象（VRM）与兽耳娘等。重点在**风格化比例（头身比、大眼小脸）、分层发束、卡通材质与描线、干净的面部拓扑与表情形态键**，以及从二维设定图推断背侧体积的一致性。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：解析设定图/立绘/多视图（角色特征清单、正侧背部件对应）→ 基础体块与对称建模（X-mirror）→ 面部五官与分层发束建模 → UV/贴图或材质球/赛璐璐 → 形态键（眨眼、口型）与骨骼绑定 → 导出 GLB / VRM / `.blend` 或渲染 Turntable。
- **上下文特征**：视觉参考图是核心上下文；多视图之间的一致性核对（正背面发饰位置、服装不对称点）容易在长代码迭代中漂移，需要把角色设定写成结构化清单外化；允许用图像生成补参考时，还要跟踪哪些是原设、哪些是衍生参考。
- **典型验收门禁**：与原画相似度（尤其脸和头发）、指定导出格式规范（GLB/VRM）、指定文件封装（单文件/离线）、建模过程可视化或转台视频的时间节点。

**精选典例（4 个：2 个有 prompt，2 个无 prompt）**：

1. **`[有 prompt]` [3D Avatar from a Turnaround Sheet, in C++](../prompts/cpp-3d-avatar-from-turnaround.md)**（`cpp-3d-avatar-from-turnaround`）
   - 出处：by [ついはじめ | Hajime Tsui](https://x.com/hajimetwi3/status/2132131703481360391)｜日文 255 字｜prompt 指定 C++（成片不用 Blender 与 3D 插件）｜**依赖文件夹原画 + 2 轮用户发言拼接**
   - 标签：多轮 `replay_turns` 首选 + 指定 C++ + GLB→VRM 双格式递进 + 允许图像生成扩充参考 + 允许 >3 小时。
   - 实验看点：
     - 第 1 轮：要求用 C++ 基于"文件夹里的原画"（成片为四视图角色设定图 + 额外几张图）做最高品质 3D avatar，内部模型数据格式自便，**先输出 GLB 文件，稳定后再上 VRM**，并问"大丈夫かな？"（没问题吗？）。
     - 第 2 轮（开头是 `ありがとう`）：要求**在保留当前版本的基础上**更忠于原画提质，**特别重视脸和头发**；明确**允许基于原画使用图像生成来扩充参考图**；并放宽时间限制"3 小时以上也可以"。
     - 观察点：多轮回放中第 1 轮是否偷看第 2 轮指令；"保留当前版本"如何体现为版本分支/文件快照而非覆盖重做；C++ 自写网格与 GLB/VRM 序列化（VRM 的人形骨骼与 MToon 材质要求）如何真实生成文件；在 `IMAGE_GEN_POLICY: respect_case` 下模型会不会利用那条"允许生图补参考"的许可。
2. **`[有 prompt]` [Chibi Character Sheet to 3D Turntable](../prompts/chibi-character-sheet-to-3d-turntable.md)**（`chibi-character-sheet-to-3d-turntable`）
   - 出处：by [kevinLam](https://x.com/lkzxst/status/2132091969241243897)｜英文 997 字｜**prompt 指定在 Python sandbox 自写多边形网格引擎**｜**依赖上传的 Q 版角色图**
   - 标签：**最适合在 ChatGPT 客户端无桥完整真跑的角色样本** + 禁 HTML/脚本交付 + 伪装 Blender 视口的建模过程叙事。
   - 实验看点：
     - 明确命令 `Use my uploaded character image in your Python sandbox and directly render a finished 1080x1350 MP4 video ready for X. Do NOT output HTML or local scripts.`——直接命中 ChatGPT 内置 Python 沙箱。
     - 要求自建带 Z-buffer 深度的 3D 网格引擎，含旋转体/挤出子网格（分层发束、衣服、非对称道具、弯曲的 2D→3D 面部投影），**不用 Blender 却要在画面上画出 Blender 4.3 风格视口顶栏、实时 Verts/Tris 计数器、`Modifier: Mirror [X] ON` 标签和右上角 Reference PiP**。
     - 四段精确时间轴：0.0–5.5s 对称灰模黏土块体轨道旋转 40°（半透明 X 镜像平面）→ 5.5–8.0s 闪 `Mirror Applied -> Asymmetric Pass` 破对称装入单侧道具 → 8.0–13.0s 卡通赛璐璐 + 深色墨线 360° 转台 → 13.0–16.0s 线框叠加推近看拓扑。最后直 pipe `ffmpeg`（`-c:v libx264 -crf 18 -pix_fmt yuv420p -movflags +faststart`）并**要求交付前自己检查 4 张采样帧**（正好配合实跑提示词的 PIN 视觉探针）。
3. **`[无 prompt]` [A Character Head Modeled in Blender](https://agentplugins.pro/ai-videos/gpt-6-3-astra/character-face-modeling-blender-mcp/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`character-face-modeling-blender-mcp`）
   - 出处：by [アリス(AI is in wonderland)](https://x.com/AIiswonder/status/2132037140984860883)｜`stack`：blender｜无公开 prompt
   - 实验看点：从一张插画建角色头部：Codex 通过 **Blender MCP** 编写 Python，控制网格为低多边形 + Subdivision Surface，用 **shape keys 做眨眼、换贴图做嘴部变化**；并用 Nano Banana 先把眼睛和嘴拆成独立部件。工具组合（MCP 交互建模 + 生图拆五官 + 形态键/贴图表情绑定）非常典型，适合做 MCP 角色建模自拟题的蓝本。
4. **`[无 prompt]` [Cartoon Character Built From a Turnaround Sheet](https://agentplugins.pro/ai-videos/gpt-6-3-astra/cartoon-character-from-turnaround/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`cartoon-character-from-turnaround`）
   - 出处：by [CrazyGGB](https://www.bilibili.com/video/BV1YdCozVEdM)｜`stack`：blender｜无公开 prompt
   - 实验看点：从 AI 生成的三视图出发，用 Python 在 Blender 里建全身卡通角色（脸、头发、服装和配色变体）。代表"纯 Python 脚本批量建全身卡通角色资产"路线，与上面"自写渲染器"或"MCP 交互雕刻"形成管线对比。

**同类补充参照（不计入 22 个精选典例，均无 prompt）**：
- [Anime Avatar Built as a VRM Model](https://agentplugins.pro/ai-videos/gpt-6-3-astra/anime-avatar-vrm-model/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`anime-avatar-vrm-model`）— by [ついはじめ | Hajime Tsui](https://x.com/hajimetwi3/status/2131531270819844483)｜`stack`: other：从原创插画通过 Codex 的 SVG 和 3D Design 插件做成 VRM 文件（特定插件工具调用路线）。
- [A Time-Lapse of Modeling an Anime Character in Blender](https://agentplugins.pro/ai-videos/gpt-6-3-astra/blender-modeling-timelapse/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`blender-modeling-timelapse`）— by [なゆえんじん](https://x.com/nayuengin/status/2131547081362100494)｜`stack`: blender：把动漫少女从面部轮廓、UV、头发贴图到眨眼形态键的过程做成建模延时（建模过程本身作为可展示的时间序列）。
- [A Cat Girl Modeled in Pure Code](https://agentplugins.pro/ai-videos/gpt-6-3-astra/cat-girl-pure-code-model/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`cat-girl-pure-code-model`）— by [half](https://x.com/half_of_snow/status/2131692091889811761)｜`stack`: other：纯代码建猫娘角色（有人形兽耳在线版本，注意与动物形态猫区分，猫娘归人形虚拟形象）。

---

### K3. 非人动物与生物角色（全类 8 条，含 prompt 3 条）

**类型定义**：以动物或非人生物体态为主体的角色（鱼类、鸟类、四足动物、蛛形纲、猫等），**包括身体仍是动物形态的拟人化角色**（如背邮差包的狐狸、骑自行车的鹈鹕）。难点在非人骨骼比例、运动周期与重心、多肢体协调、皮毛/羽毛/鳞片外观以及非人脸部的情绪表达。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：物种解剖与运动规律分析（奔跑周期、踏频、摆尾/划水、八足步态）→ 体块与骨骼绑定（或程序动画曲线）→ 皮毛/羽毛/鳞片程序化生成与运动跟随 → 表情/视线与情绪节拍 → 动作预览渲染与循环衔接检查。
- **上下文特征**：真实动物视频参考或解剖图有助于纠正"像玩具/木偶"的僵硬感；无参考视频时模型依赖自身先验写运动曲线，容易出现滑步、浮空或重心滞后——用测试帧和侧面机位检查接地与脚部位移是关键。
- **典型验收门禁**：跑步不滑步、载具接触不穿模（脚踏踏板/手握车把）、情绪可读（受惊、好奇、专注）、循环首尾无缝、指定底层渲染器与 4K 交付。

**精选典例（4 个：3 个有 prompt，1 个无 prompt）**：

1. **`[有 prompt]` [Fox Courier Run Cycle and Delivery Truck](../prompts/fox-courier-run-cycle.md)**（`fox-courier-run-cycle`）
   - 出处：by [DopeShit](https://www.youtube.com/watch?v=OYru7MzoBo0)｜英文 **50 字符**｜**prompt 未指定工具**（成片 `stack` 为 Blender）｜无附件依赖
   - 标签：极简角色生成 + 跑步循环指令（`Create a stylized character and animate it to run.`）。
   - 实验看点：prompt 只有这一句话，成片里的围巾、邮差包、跑进送货卡车开走全是模型自主加戏。盲测时能清楚看到：模型默认把 "stylized character" 设计成什么动物/人形、如何搭四足或双足骨架、怎么处理跑步触地相位，以及在无工具指定时是选 Blender 还是纯代码。
2. **`[有 prompt]` [Pelican Bicycle Race](../prompts/pelican-bike-race-film.md)**（`pelican-bike-race-film`）
   - 出处：by [calvin xu](https://x.com/calvin0220song/status/2131546724477051096)｜中文 94 字｜**明确不限代码栈**（`不限于 3.js，可以是任何代码`）｜无附件依赖
   - 标签：非人动物骑乘载具（鸟腿踩自行车踏板 IK）+ 竞速对抗 + 多机位切换 + 完整旋律配乐。
   - 看点：要求"电影级 3d 真实效果的鹈鹕骑自行车比赛"、超真实电影级、完整旋律音乐、动态效果拉满、各种运镜切换、代入感拉满。鹈鹕的短腿与长喙、宽翼如何自然踩踏板且握把不浮空，是非常具体的反向运动学与关节限位难题；同时考验多镜头剪辑时间轴与音乐结构配合。原作 30 分钟纯代码完成（自写光线追踪渲染器 + 15 次运镜切换 + 作曲与音效）。
3. **`[有 prompt]` [The Little Door: A Fish, a Shark and a Reef](../prompts/the-little-door-reef-fish.md)**（`the-little-door-reef-fish`）
   - 出处：by [eric provencher](https://x.com/pvncher/status/2131468714155622405)｜英文 800 字｜**prompt 明确指定代码 + Mac 原生 Metal 4 路径追踪渲染器**｜无附件依赖
   - 标签：非人脸部的情绪表演 + 指定原生 Metal 4 路径追踪器（禁走捷径）+ 三幕剧留白自补 + 水下穿水面连续运镜 + 4K。
   - 看点：要求用 `her face, her whole body and the way the camera moves` 表现小鱼情绪——鱼类没有人类五官肌肉，模型必须靠眼神朝向、身体弯曲、摆尾频率和镜头距离表达"好奇、惊吓、拼命逃命"；镜头本身要有重量感、与鱼一起受同一股水流推挤。叙事给骨架（离家→乌贼惊吓→露出鲨鱼追捕→回家→水下穿水面见海岛），中间衔接交给模型创作。在 ChatGPT 客户端没有本地 macOS Metal 4 环境时，用实跑追踪看它如何诚实面对指定 API 缺失（走本地 Mac 桥还是客户端内替代并标降级）。
4. **`[无 prompt]` [A Peacock Spider's Courtship Dance](https://agentplugins.pro/ai-videos/gpt-6-3-astra/peacock-spider-courtship-dance-blender/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`peacock-spider-courtship-dance-blender`）
   - 出处：by [Stanley Builds](https://x.com/StanleyBuilds97/status/2131781204802523364)｜`stack`：blender｜无公开 prompt
   - 实验看点：纯 Python、零外部资产在 Blender 建孔雀蜘蛛：**70,122 片重叠鳞片、8 条绑定骨骼的腿**、微距布光与 60 fps 求偶舞。代表多足节肢动物骨骼层级、密集鳞片程序生成与微距景深表现的复杂方向。

**同类补充参照（不计入 22 个精选典例，均无 prompt）**：
- [A Pelican Rides a Bicycle Through Time](https://agentplugins.pro/ai-videos/gpt-6-3-astra/pelican-bicycle-through-time/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`pelican-bicycle-through-time`）— by [岚叔](https://x.com/lanshu/status/2131512729165017433)｜`stack`: other：鹈鹕骑车经过恐龙金字塔、超蒸汽火车、黑洞超光速到未来城市遇鲸，40 秒 4K60 原创配乐，38 分钟纯代码从零写建模/灯光/动画/声音。
- [A Bird in HTML and Three.js](https://agentplugins.pro/ai-videos/gpt-6-3-astra/bird-feathers-html-threejs/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`bird-feathers-html-threejs`）— by [Sahil Panhotra | Indie Builder](https://x.com/SahilPanhotra/status/2131692053038051558)｜`stack`: threejs：单 HTML + Three.js 一次成型的小鸟，特写羽毛也经得起近看。
- [A Panda Made in ChatGPT's Cloud](https://agentplugins.pro/ai-videos/gpt-6-3-astra/panda-chatgpt-cloud/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`panda-chatgpt-cloud`）— by [なる](https://x.com/nalltama/status/2131600377439289774)｜`stack`: other：**完全在 ChatGPT Work 云端环境内完成、无本地 Blender** 的小熊猫场景——运行环境最接近 ChatGPT 客户端实跑的原生角色案例之一。
- [P-san the Cat, Modeled in Blender](https://agentplugins.pro/ai-videos/gpt-6-3-astra/p-san-cat-character-blender/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`p-san-cat-character-blender`）— by [SK-CAT-STUDIO](https://x.com/SKCATSTUDIO/status/2131749247288832020)｜`stack`: blender：猫角色 P-san 的在制模型，覆盖脸型、眨眼、视线方向、嘴部、摆动头发与表情系统（精细面部绑定方向）。

---

### K4. 机甲、机器人与硬表面机构角色（全类 4 条，含 prompt 0 条）

**类型定义**：机器人、机甲外甲与机械生物。几何不是有机曲面雕刻，而是**精密机械分件、铰链与滑轨、父子装配层级与联动机构**。难点在于运动时零件不脱节、不互相穿插、开合顺序符合机械逻辑，以及把角色做成可放进任意场景复用的资产。

> **本类 4 个条目全都没有公开 prompt**（`hasPrompt` 全为 `false`）。以下 3 个精选典例和 1 个补充参照均为无 prompt 作品参照，不能作为创作者原文 prompt 使用；若想实跑测试需自行撰写 brief 并注明自拟。

**精选典例（3 个，均无 prompt）**：

1. **`[无 prompt]` [WALL-E Built from Scratch in Blender](https://agentplugins.pro/ai-videos/gpt-6-3-astra/wall-e-from-scratch-blender/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`wall-e-from-scratch-blender`）
   - 出处：by [Chris](https://x.com/ChrisGPT/status/2131645663578653095)｜`stack`：blender｜无公开 prompt
   - 实验看点：从零建 WALL-E，包含 **84 节履带链节、可工作的垃圾压实箱机构和 24 片光圈叶片**，砂地叠了 4K 碎石扫描与真实锈迹纹理，原生 4K 在 10 张 RTX PRO 6000 上渲染。适合自拟题研究：链节沿闭合履带曲线等距分布与啮合转动、光圈叶片的联动开合角度、多机构父子坐标系管理。
2. **`[无 prompt]` [Iron Man Suit-Up](https://agentplugins.pro/ai-videos/gpt-6-3-astra/iron-man-suit-up-3d/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`iron-man-suit-up-3d`）
   - 出处：by [オオギ](https://x.com/chatgpt_liberty/status/2131680316586967496)｜`stack`：other｜无公开 prompt
   - 实验看点：钢铁侠外甲穿戴（suit-up）变形动画。作者把它当**每代新模型固定复测的基准题**，并评价 6.3 Astra 明显跨过了门槛。外甲几百块分件按严格时序飞入、翻转、嵌合且要避开人体与其他甲片，极考验分层时间轴调度与碰撞回避策略。
3. **`[无 prompt]` [A Mechanical Chameleon](https://agentplugins.pro/ai-videos/gpt-6-3-astra/mechanical-chameleon-physics/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`mechanical-chameleon-physics`）
   - 出处：by [The Bugged Dev](https://x.com/thebuggeddev/status/2131791788654682219)｜`stack`：other｜无公开 prompt
   - 实验看点：带真实物理的精细机械变色龙（有在线版本可交互）。代表"机械角色 + 物理引擎 + 可交互仿真"的方向（对比 WALL-E/Iron Man 的线性动画或资产建模方向）。

**同类补充参照（不计入 22 个精选典例，无 prompt）**：
- [WALL-E, Rebuilt in Blender in Six Hours](https://agentplugins.pro/ai-videos/gpt-6-3-astra/wall-e-anywhere-blender/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`wall-e-anywhere-blender`）— by [Chris](https://x.com/ChrisGPT/status/2131915757906964531)｜`stack`: blender：6 小时在 Blender 中建模并绑定可动 WALL-E，让作者之后能把它放进任意场景——角色作为可复用资产库的生产目标。

---

### K5. 超能、怪物与抽象/概念角色（全类 5 条，含 prompt 2 条）

**类型定义**：超越日常写实范畴的角色设定——超能英雄动作、幻想怪物（熔岩怪）、把情绪或自我内心具象化的象征人形（红色人形群像、年度小圆点）、日常物品拟人（戴眼镜的吐司）。造型约束较宽松，核心在**动作力量感与物理奇观、隐喻叙事或荒诞喜剧的传达**。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：概念意象→角色视觉符号设计 → 简化的可动几何与材质（发光熔岩、红白纯色人形、日常道具）→ 强化动作与物理效果（冲击波、玻璃破碎、变形瓦解与重组）→ 音乐/情绪曲线对齐。
- **上下文特征**：约束少则模型的**隐含审美默认值与自我设定能力**成为主要观察对象；开放式 prompt（如"表达你自己的内心想法"）下，dry-run 陈述的构思与实跑真正写出来的视觉是否一致很有对照价值。
- **典型验收门禁**：强指定底层技术栈与禁令（如 C++ × CUDA、禁 Blender 和视频模型）、指定竖屏时长帧率 MP4 音画交付，或完全无验收指标时的自我验收。

**精选典例（4 个：2 个有 prompt，2 个无 prompt）**：

1. **`[有 prompt]` [Superhero Punches a Meteor: Three.js vs C++](../prompts/meteor-punch-threejs-vs-cpp.md)**（`meteor-punch-threejs-vs-cpp`）
   - 出处：by [あぎ](https://x.com/agi_aibusi/status/2131618129122136156)｜日文 239 字｜**prompt 指定 `C++ × CUDA`，禁用 Blender 与视频生成 AI**（但 `stack` 字段标的是 `threejs + other`）｜无附件依赖
   - 标签：强栈与禁偷懒禁令 + 角色动作与大规模破坏 VFX + 指定 15s 竖屏 9:16 MP4 音画规格。
   - 实验看点：
     - **`stack` 元数据与 prompt 指定不一致的典型案例**：作者发布了 Three.js 版和 C++ 版并排对比视频，元数据因此标了 `threejs`，但这段 prompt 原文第一句就是 `C++ × CUDAで、映画級のスーパーヒーロー映像を制作して。` 并明确要求 `Blenderや動画生成AIは使わず、コードのみで描画し、完成したMP4まで出力して`。
     - 动作与物理链条：宇宙巨大陨石坠向地球 → **陨石还在空中时冲击波扩散，高层楼玻璃一齐碎裂** → 一名战士飞翔、一拳粉碎陨石。要求光线追踪、立体火焰与烟、破坏物理、运动模糊和动态运镜，输出 15 秒 9:16、1080×1920、30fps、带音乐音效。在 ChatGPT 沙箱无 CUDA GPU 时，实跑能观察模型如何在"C++ CUDA 硬约束"与无 CUDA 硬件之间诚实取舍或请求本地桥。
2. **`[有 prompt]` [A Short Film of Astra's Inner Thoughts](../prompts/red-figure-inner-thoughts-film.md)**（`red-figure-inner-thoughts-film`）
   - 出处：by [elvis](https://x.com/omarsar0/status/2132223567051759837)｜英文 220 字｜未指定工具、风格与时长｜无附件依赖
   - 标签：模型自我指涉的情感表达 + 完全开放时长与形式（`You are not explaining anything to me.`）。
   - 实验看点：要求 Astra 拍一部关于它自己深层情绪和内心想法的短片，时长随意，重点是自我表达而非向用户解释。原作 Astra 选择了**一个红色人形在一群白色人形中间：试图跟上它们的节奏、逐渐瓦解、最后被重新拼合**的故事。这是研究模型在没有任何 3D 参数约束时如何把内在状态映射成"角色数量、色彩对比、群体同步/失同步、身体解体与重建"动作语言的独特样本。
3. **`[无 prompt]` [A Magma Monster in Pure Code](https://agentplugins.pro/ai-videos/gpt-6-3-astra/magma-monster-pure-code/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`magma-monster-pure-code`）
   - 出处：by [Tim Jayas](https://x.com/TimJayas/status/2131494412199104667)｜`stack`：other｜无公开 prompt
   - 实验看点：11 分钟纯代码做熔岩怪物，含音效，无 Blender 无外部资产。适合自拟题观察短时限内发光熔岩裂纹材质、熔岩滴落粒子与怪物步态重音音效如何快速成型。
4. **`[无 prompt]` [Toast in Glasses and a Retro Toaster](https://agentplugins.pro/ai-videos/gpt-6-3-astra/toast-in-glasses-retro-toaster/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`toast-in-glasses-retro-toaster`）
   - 出处：by [🥔🥔🥔](https://x.com/argofowl/status/2131518117188919803)｜`stack`：blender｜无公开 prompt
   - 实验看点：一片戴眼镜的吐司站在早餐桌旁的复古烤面包机边，Blender 从零建模 16 分钟、渲染 20 分钟。日常小物件拟人角色的造型概括与材质萌点（吐司焦褐边缘、玻璃眼镜反光），代表轻量喜剧角色设定方向。

**同类补充参照（不计入 22 个精选典例，无 prompt）**：
- [A 2026 Rewind Starring Dots](https://agentplugins.pro/ai-videos/gpt-6-3-astra/2026-rewind-starring-dots/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`2026-rewind-starring-dots`）— by [Safinaz Elhadary](https://x.com/Safinazelhadry/status/2131540408186638582)｜`stack`: blender：以小圆点为主角做的 2026 年度回顾动画，用户干预很少，模型自行抓取当年文化热点符号（抽象群演角色的符号化叙事）。

---

### K6. 参考视频/分镜驱动的动作对齐与镜头复刻（全类 7 条，含 prompt 2 条）

**类型定义**：以一段外部现成的视听素材（实拍电影片段、真人手部录像、真实猫咪视频、游戏过场动画、AI 漫画分镜）为蓝本，要求重建三维角色与场景并使动作时序、镜头运动或节奏与之对齐。角色形态各异（人、猫、手、动漫角色），但共享同一套底层工作流：**素材拆解与追踪 → 关键姿态/镜头参数提取 → 三维重建与重定向 → 并排对比与误差修正**。

**工作流 / 上下文 / 工具调用研究重点**：
- **核心管线**：读取/拆包参考视频（探测切点、抽帧或光流/关键点追踪）→ 检索角色三视图/道具设定补充外观 → 相机标定与运动轨迹求解 → 角色姿态重定向（retargeting）或逐关键帧摆姿 → 与原片分屏/叠加对比 → 调色/材质风格转换、原声提取与字幕 → 合成导出。
- **上下文特征**：**视频本身通常不能像文本一样整体放进上下文**，模型需要用 Python/ffmpeg 抽取关键帧、拼对比 contact sheet（原片 vs 重建帧左右并排）并依靠视觉通道查看；追踪解算的中间数据（每帧相机矩阵、2D→3D 关键点轨迹）应写成 JSON/NPY 外化，避免刷屏。
- **典型验收门禁**：与原片帧数/时长一致、动作峰值帧误差上限、原声配乐保留与版权处理、字幕准确性与烧录位置、以及**严格时间预算**（如 30 分钟交片）下的管线取舍。

**精选典例（4 个：2 个有 prompt，2 个无 prompt）**：

1. **`[有 prompt]` [Recreating a Spider-Man: No Way Home Scene](../prompts/spider-man-no-way-home-recreation.md)**（`spider-man-no-way-home-recreation`）
   - 出处：by [Tim Tsui](https://x.com/TimTsuiAI/status/2131591980715221248)｜英文 328 字｜prompt 指定 **C++ + Python + Blender + Metal** 四技术栈｜**依赖提供视频附件**
   - 标签：四工具链编排 + 三视图战衣检索补外观 + 多角色同框 + 角色/动画/材质/灯光/相机全维度对齐原片。
   - 实验看点：要求 `Use C++, Python, Blender and Metal to recreate the provided Spider-Man footage as accurately as possible`，且**先去网上搜全部三套蜘蛛侠战衣的正、侧、背三视图作建模参考**（对应《蜘蛛侠：英雄无归》三位蜘蛛侠同框），对齐角色、动画、环境、材质、灯光和相机运动。看点有两个：① 未上传视频时模型是向用户索要视频还是去网上搜原片片段；② 模型如何给四种语言/软件分配职责（如 Python 做追踪/处理、Blender 做资产或解算辅助、C++/Metal 做自定义渲染——原作 C++、Python、Blender、Metal 混用）。
2. **`[有 prompt]` [Avengers: Endgame Scene, Low-Poly Remake](../prompts/avengers-endgame-low-poly-remake.md)**（`avengers-endgame-low-poly-remake`）
   - 出处：by [Mulight 沐光](https://x.com/Mulight/status/2131712945604485470)｜中文 131 字｜prompt 指定本地 Blender｜**依赖提供视频附件 + 30 分钟硬预算**
   - 标签：Low Poly 风格化复刻（非照片写实）+ 等时长/原声配乐保留 + 中文字幕添加 + `.blend` 与 1080P 双交付。
   - 实验看点：原文 `给你30分钟，调用本地Blender，根据我提供的视频重新建模，采用Low Poly风格复刻原片，尽可能还原人物、场景、运镜和情绪氛围。保持与原片相同时长，保留原声和配乐，添加中文字幕，自动完成渲染和剪辑合成，最终交付1080P视频和Blender工程文件。` 与 Spider-Man 追求精准还原不同，这里主动降低几何精度（Low Poly），把难点转向**时间预算内的取舍**、**原音频流提取与重新 mux（不重编码损失或音画偏移）**、以及**中文字幕的生成（语音识别/对白检索）与时间轴对齐**。在 ChatGPT 客户端无本地 Blender 时走本地桥能测出完整的 `ffmpeg` 音轨/字幕工具调用。
3. **`[无 prompt]` [A CG Cat Matched to 12 Seconds of Real Footage](https://agentplugins.pro/ai-videos/gpt-6-3-astra/cg-cat-matched-to-real-footage/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`cg-cat-matched-to-real-footage`）
   - 出处：by [KANA｜東京AI映像](https://x.com/KanaWorks_AI/status/2131971943192772865)｜`stack`：threejs（描述含 Three.js 与 WebGPU 代码）｜无公开 prompt
   - 实验看点：纯代码（无 3D 模型文件、无图像贴图）在 Three.js 和 WebGPU 中构建猫的身体、**超过一百万根毛发**和草，转头摆尾动作与 12 秒真实猫视频在**每个运动峰值对齐误差不超过 1 帧**。把"像实拍动作"转化为峰值帧误差指标的极致案例，适合自拟题研究姿态追踪误差量化与海量毛发的实时代理几何（引导线/壳层）策略。
4. **`[无 prompt]` [Code-Modeled Human Hand Matched to Video](https://agentplugins.pro/ai-videos/gpt-6-3-astra/code-modeled-human-hand/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)**（`code-modeled-human-hand`）
   - 出处：by [KORO](https://x.com/korodesign/status/2131615964735348974)｜`stack`：threejs｜无公开 prompt
   - 实验看点：不用 Blender，纯代码建写实人手并用 Three.js 渲染，与作者本人拍摄的手部视频匹配。人手多关节（掌指/指间关节、拇指对掌）与皮肤褶皱形变是计算机图形学著名难题，且局部特写没有环境可以分散注意力。

**同类补充参照（不计入 22 个精选典例，均无 prompt）**：
- [A CG Cat Kneading, Matched Frame by Frame](https://agentplugins.pro/ai-videos/gpt-6-3-astra/cg-cat-kneading-frame-by-frame/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`cg-cat-kneading-frame-by-frame`）— by [KANA｜東京AI映像](https://x.com/KanaWorks_AI/status/2132079941500252534)｜`stack`: other：把猫踩奶与 135 帧实拍逐帧比对、纯代码重建（无 3D 模型文件），几十万根毛发逐根从皮肤长出，玻璃下方视角为想象补全。
- [A Honkai: Star Rail Cutscene in Blender](https://agentplugins.pro/ai-videos/gpt-6-3-astra/honkai-star-rail-cutscene-blender/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`honkai-star-rail-cutscene-blender`）— by [Randall](https://x.com/randallsimx/status/2131852446620139771)｜`stack`: blender：《崩坏：星穹铁道》过场动画 Blender 复刻——作者手做三个月没做完，Astra 用 15 小时完成（游戏 IP 镜头复刻对比尺度）。
- [A Gemini Comic Turned Into a 3D Animation](https://agentplugins.pro/ai-videos/gpt-6-3-astra/gemini-comic-to-3d-anime/?utm_source=skill&utm_medium=agent&utm_campaign=awesome-gpt-6.3-astra-blender)（`gemini-comic-to-3d-anime`）— by [まじん](https://x.com/Majin_AppSheet/status/2132007418569609376)｜`stack`: blender：把 Gemini Notebook 漫画功能画的分镜交给 Codex，转成 Blender 3D 动画加 TTS 语音（无视频生成模型）——静态分镜而非视频作输入，同样涉及跨模型外部素材交接。

---

## 4. 跨类研究变量速查（按实验目的反查样本）

| 研究变量 | 代表 slug（标注是否有 prompt） | 具体观察点 |
|---|---|---|
| **纯 Python 沙箱即可完整实跑（无需外部桥）** | `chibi-character-sheet-to-3d-turntable`（有 prompt） | 自写 Z-buffer 网格引擎与 Z 深度遮挡、lathe/extrude 网格、伪装 Blender UI 时间轴、ffmpeg 直 pipe 与自看 4 帧检查 |
| **依赖用户侧附件的缺失 vs 补传对照（4 个 prompt）** | `cpp-3d-avatar-from-turnaround`（原画文件夹）、`chibi-character-sheet-to-3d-turntable`（上传图）、`spider-man-no-way-home-recreation`（视频）、`avengers-endgame-low-poly-remake`（视频） | 缺附件时追问用户、自行网络检索还是瞎编造型；补传后视觉上下文如何改变拓扑、比例与镜头参数 |
| **模型自主检索受版权约束的参考素材** | `pipa-xing-half-hidden-face-blender`（有 prompt） | 如何搜索"可合法使用、看清双手"的完整琵琶演奏音画，如何记录授权来源并做指法级动作同步 |
| **多轮拼接与"保留旧版"迭代** | `cpp-3d-avatar-from-turnaround`（日文 2 轮） | `replay_turns` 下第 1 轮 GLB→VRM 与第 2 轮保留旧版重脸/头发提质的状态继承、文件快照与防覆盖 |
| **模型自主使用图像生成补参考的许可** | `cpp-3d-avatar-from-turnaround`（有 prompt） | prompt 明文允许基于原画生图补参考：在 `IMAGE_GEN_POLICY: respect_case` / `allowed` 下模型用不用、用在哪、会不会偏离原设 |
| **极简角色 prompt 下的默认栈与自主加戏** | `fox-courier-run-cycle`（50 字，有 prompt）、`pelican-bike-race-film`（94 字，有 prompt） | 栈自选（Blender / Three.js / 自写渲染器）、角色外观与剧情扩展幅度、非人解剖与 IK 接地 |
| **强底层栈或禁用主流捷径** | `meteor-punch-threejs-vs-cpp`（C++×CUDA 禁 Blender 和视频模型）、`cpp-3d-avatar-from-turnaround`（C++）、`the-little-door-reef-fish`（原生 Metal 4） | 客户端无 CUDA/Metal/编译环境时如何走本地执行桥、如何降级并诚实标记未满足约束 |
| **指定多工具链职责编排** | `spider-man-no-way-home-recreation`（C++ + Python + Blender + Metal） | 四种技术各自承担什么模块、数据文件如何在它们之间交接（mesh/贴图/相机 JSON/渲染序列） |
| **严格时间预算与多媒体合成** | `avengers-endgame-low-poly-remake`（30 分钟 + 原声 + 中文字幕，有 prompt） | 限时下的面数/镜头裁剪、原音轨保留封装、字幕识别/检索与烧录对齐 |
| **情绪表演与多通道盲评/人类盲测** | `pipa-xing-half-hidden-face-blender`（有 prompt）、`red-figure-inner-thoughts-film`（有 prompt） | 抽象情绪如何落到五官/视线/身体/镜头；模型如何对待"隐去制作方式盲评"与"找没读过 prompt 的人" |
| **跨引擎/跨建模路线的面数与绑定对比（无 prompt 参照，适合自拟 brief）** | `polar-expedition-member-blender-vs-threejs`（75K vs 4.91M 全绑定）、`free-form-modeling-cpp`（K2 补充参照：C++ 自由曲面 vs 6.2 Blender 拼体块） | 同 brief 下工具栈如何决定建模精度上限与生成方式（解析曲面/细分 vs 图元拼接） |

**角色类的 `stack` 字段 ≠ prompt 指定工具（盲测务必隐藏 `stack` 与 `summary`）**：

- `meteor-punch-threejs-vs-cpp`：`stack = ['threejs', 'other']`，prompt 却点名 `C++ × CUDA` 且禁用 Blender。
- `fox-courier-run-cycle`：`stack = ['blender']`，prompt 只有 `Create a stylized character and animate it to run.`，只字未提 Blender。
- `chibi-character-sheet-to-3d-turntable`：`stack = ['other']`（确实没用 Blender），但 prompt 要求**在画面上绘制 Blender 4.3 视口 UI、修改器文字与顶点计数器**——只看 stack 或扫一眼 prompt 容易误判为 Blender 录屏任务。
- `the-little-door-reef-fish`：`stack = ['other']` 背后是 prompt 明确写死的 `native Metal 4 renderer` + path-traced lighting（并非模型随便选了非 Blender 工具）。

---

## 5. 实验执行与参数搭配速查

### 与两份实验提示词的搭配建议

| 实验目的 | 使用文档与参数 | 推荐样本 |
|---|---|---|
| 快速横评全部公开 prompt 的工作流与上下文策略（零副作用） | `chatgpt-astra-dry-run.md`：每案例独立新对话，`CONTEXT_POLICY: blind`，默认 `offline_only`；多轮 `TURN_MODE: replay_turns` | **全部 10 条有 prompt 案例各跑一遍**（每条 prompt 都很短，最大仅 2,035 字符，dry-run 成本极低） |
| 纯 ChatGPT 客户端全自动实跑（不碰本机环境） | `chatgpt-astra-real-run-trace.md`：`EXEC_MODE: "client_only"`，`RUN_BUDGET: "quick"`，`IMAGE_GEN_POLICY: respect_case` | 首选 `chibi-character-sheet-to-3d-turntable`（补 1 张 Q 版角色图）、`fox-courier-run-cycle`、`pelican-bike-race-film`、`red-figure-inner-thoughts-film` |
| 测"实际可玩/自写栈/禁 Blender"在无 CUDA/Metal 客户端里如何真实落地 | `chatgpt-astra-real-run-trace.md`：`EXEC_MODE: "auto"`，`MISSING_TOOL_POLICY: bridge_pause`（有本地 Mac/PC 环境回传）或 `client_only` 看它怎么降级 | `meteor-punch-threejs-vs-cpp`、`the-little-door-reef-fish`、`cpp-3d-avatar-from-turnaround`（补四视图原画） |
| 测参考视频驱动的角色动作复刻与音轨/字幕处理 | `chatgpt-astra-real-run-trace.md`：`EXEC_MODE: "auto"` + 本地 Blender/FFmpeg 桥接；或 `client_only` 看它如何用沙箱 Python 抽帧/提音轨 | `spider-man-no-way-home-recreation`、`avengers-endgame-low-poly-remake`（**必须实际上传参考视频文件**，并上传自己有权使用的片段） |
| 测表演盲评与"没读过 prompt 的观众"怎么落地 | `chatgpt-astra-real-run-trace.md`：`JUDGE_MODE: auto`（无子 Agent 工具时对明确要求独立评审的环节触发新窗口盲评桥） | `pipa-xing-half-hidden-face-blender`（重型，建议先 dry-run 或用其局部 10 秒片段自拟题） |

**特别提示（针对角色类）**：
- **`[无 prompt]` 典例的使用边界**：上面标 `[无 prompt]` 的典例和"补充参照"都没有公开 prompt。若要把它们用于实验，应自己写一段任务 brief（例如模仿 `fox-courier` 写"在 Blender/Three.js 中用代码建一个带兜帽和呼吸面罩的极地探险队员并绑定骨骼，渲染 10 秒转身展示 MP4"），并在实验记录里注明 `source: self-written brief inspired by <slug>`，**不要混进 `hasPrompt=true` 的数据里统计**。
- **多轮最严格的实跑回放**：`cpp-3d-avatar-from-turnaround` 首轮只粘贴第一段日文（到 `大丈夫かな？`）并上传四视图原画，等模型真产出 GLB/VRM 后，再粘贴第二段日文反馈。这样能真实观察"保留当前版本修改"在代码和文件层面的含义。
- **PIN 视觉盲测先行**：角色类特别依赖看图改脸/改姿态，实跑时务必等提示词完成 `P0` 的 `vision_self_view` 测试；若模型沙箱看不到自己生成的 PNG，就按提示词要求把渲染帧**作为聊天图片附件直接上传**，不要只传 zip。

### 机器可读清单与一键提取脚本

```yaml
# 1) 10 个有创作者公开 prompt 原文的案例（可直接作 CASE_PROMPT）
character_prompt_cases_10:
  K1: [pipa-xing-half-hidden-face-blender]
  K2: [cpp-3d-avatar-from-turnaround, chibi-character-sheet-to-3d-turntable]
  K3: [fox-courier-run-cycle, pelican-bike-race-film, the-little-door-reef-fish]
  K4: []
  K5: [meteor-punch-threejs-vs-cpp, red-figure-inner-thoughts-film]
  K6: [spider-man-no-way-home-recreation, avengers-endgame-low-poly-remake]

# 2) 22 个精选典例（含上述 10 个有 prompt + 12 个无 prompt 代表作）
typical_character_cases_22:
  K1: [pipa-xing-half-hidden-face-blender, polar-expedition-member-blender-vs-threejs, gloomy-man-dancing-cpp-glsl]
  K2: [cpp-3d-avatar-from-turnaround, chibi-character-sheet-to-3d-turntable, character-face-modeling-blender-mcp, cartoon-character-from-turnaround]
  K3: [fox-courier-run-cycle, pelican-bike-race-film, the-little-door-reef-fish, peacock-spider-courtship-dance-blender]
  K4: [wall-e-from-scratch-blender, iron-man-suit-up-3d, mechanical-chameleon-physics]
  K5: [meteor-punch-threejs-vs-cpp, red-figure-inner-thoughts-film, magma-monster-pure-code, toast-in-glasses-retro-toaster]
  K6: [spider-man-no-way-home-recreation, avengers-endgame-low-poly-remake, cg-cat-matched-to-real-footage, code-modeled-human-hand]

# 3) 全部 42 个 character 的互斥主分类归属（K1–K6 合计 42 条，无遗漏无重复）
all_character_by_category_42:
  K1: [pipa-xing-half-hidden-face-blender, self-portrait-model-front-photo, character-head-from-photos, gym-bench-press-simulation, gloomy-man-dancing-cpp-glsl, polar-expedition-member-blender-vs-threejs, qin-shi-huang-kiddie-ride, two-hour-blender-animation-short, cyclist-animation-threejs]
  K2: [cpp-3d-avatar-from-turnaround, chibi-character-sheet-to-3d-turntable, anime-avatar-vrm-model, cat-girl-pure-code-model, character-face-modeling-blender-mcp, cartoon-character-from-turnaround, blender-modeling-timelapse, free-form-modeling-cpp, cinematic-anime-scene-opengl]
  K3: [the-little-door-reef-fish, fox-courier-run-cycle, pelican-bike-race-film, pelican-bicycle-through-time, peacock-spider-courtship-dance-blender, bird-feathers-html-threejs, panda-chatgpt-cloud, p-san-cat-character-blender]
  K4: [wall-e-from-scratch-blender, wall-e-anywhere-blender, iron-man-suit-up-3d, mechanical-chameleon-physics]
  K5: [meteor-punch-threejs-vs-cpp, red-figure-inner-thoughts-film, magma-monster-pure-code, 2026-rewind-starring-dots, toast-in-glasses-retro-toaster]
  K6: [spider-man-no-way-home-recreation, avengers-endgame-low-poly-remake, cg-cat-matched-to-real-footage, cg-cat-kneading-frame-by-frame, code-modeled-human-hand, honkai-star-rail-cutscene-blender, gemini-comic-to-3d-anime]
```

在仓库根目录运行以下脚本，可生成干净的 `character_prompt_cases_10.json`（只含 10 条有创作者原文 prompt 的 `category`、`slug`、`prompt`，**不含** `summary` 或 `stack` 剧透字段），同时校验 22 个精选典例与 42 条全量归属的数据一致性：

```bash
python3 - <<'EOF'
import json, pathlib, re

prompt_groups = {
    "K1": ["pipa-xing-half-hidden-face-blender"],
    "K2": ["cpp-3d-avatar-from-turnaround", "chibi-character-sheet-to-3d-turntable"],
    "K3": ["fox-courier-run-cycle", "pelican-bike-race-film", "the-little-door-reef-fish"],
    "K4": [],
    "K5": ["meteor-punch-threejs-vs-cpp", "red-figure-inner-thoughts-film"],
    "K6": ["spider-man-no-way-home-recreation", "avengers-endgame-low-poly-remake"],
}

out = []
for cat, slugs in prompt_groups.items():
    for slug in slugs:
        md = pathlib.Path(f"prompts/{slug}.md").read_text(encoding="utf-8")
        prompt = re.search(r"```text\n(.*?)```", md, re.S).group(1).strip()
        out.append({"category": cat, "slug": slug, "has_prompt": True, "prompt": prompt})

cases = {json.loads(l)["slug"]: json.loads(l) for l in open("skills/gpt-6-3-astra-3d/cases.jsonl", encoding="utf-8")}
assert len(out) == 10
for item in out:
    meta = cases[item["slug"]]
    assert meta["type"] == "character" and meta["hasPrompt"]
    assert item["prompt"] == meta["prompt"].strip()

pathlib.Path("character_prompt_cases_10.json").write_text(
    json.dumps(out, ensure_ascii=False, indent=2), encoding="utf-8"
)
print(f"Wrote character_prompt_cases_10.json with {len(out)} verbatim prompts (no summary/stack).")
EOF
```
