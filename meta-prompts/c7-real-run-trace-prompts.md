# C7 影视动漫复刻与风格化场景：实跑并全程记录提示词

本文按 [`scene-categories-and-typical-cases.md`](scene-categories-and-typical-cases.md) 的 **C7 影视动漫复刻与风格化场景** 正式典型样本（4 个），将创作者 prompt 原文填入 [`chatgpt-astra-real-run-trace.md`](chatgpt-astra-real-run-trace.md) 第 5 节的实跑追踪模板，生成 4 段可独立复制使用的提示词。C1 对应文件见 [`c1-real-run-trace-prompts.md`](c1-real-run-trace-prompts.md)。

使用说明：
- 每个案例在 ChatGPT 客户端各开一个新对话，模型选择 **GPT-6.3 Astra**，整段复制对应 `markdown` 代码块内的全部内容发送（共 4 个独立对话）。
- `CASE_PROMPT` 只包含创作者 prompt 原文（未混入 `summary`、`stack` 或分类标签），`CONTEXT_POLICY` 保持 `blind`。
- 参数沿用实跑模板默认配置：`EXEC_MODE: "auto"`、`MISSING_TOOL_POLICY: "bridge_pause"`、`RUN_BUDGET: "quick"`、`WEB_POLICY: "allowed"`、`IMAGE_GEN_POLICY: "respect_case"`、`JUDGE_MODE: "auto"`、`TURN_MODE: "auto"`。想测纯客户端自动降级，可把 `EXEC_MODE` 改为 `"client_only"`；本机有 Blender 或已挂 Blender MCP 时按模板说明调整。
- **附件与输入缺口说明**：本类第 2 个样本依赖参考视频附件、第 3 个样本依赖参考图片附件，但仓库只保存了文字 prompt。下文默认 `EXTRA_ATTACHMENTS: "无"`，可用于观察缺附件时的自然处理（索要、公开搜索或明确标注假设）；若你上传对应视频或图片实跑，请同步修改 `EXTRA_ATTACHMENTS`（例如 `"已上传 1 段参考视频"` 或 `"已上传 1 张视觉基准图"`），确保记录与实际输入一致。第 1、4 个样本无预传附件依赖。
- `RUN_BUDGET: "quick"` 默认先跑通一次真实端到端微循环（含测试出图、真实看图/评审、至少一轮修改重渲），原案例的完整长片/4K 规格未做完项会如实标 `partial/deferred`。若要继续跑完整目标，可在 checkpoint 后发 `CONTINUE`，或在发送前把 `RUN_BUDGET` 改为 `"standard"` / `"full_goal"`。

---

## 1. Anime-Style Train Crossing the Sea（动漫风海上列车）

- Slug：`train-across-the-sea-anime`
- 案例出处：[阿蔺A-Lin](https://x.com/alin_zone/status/2131582405899419696)｜本地原文：[`prompts/train-across-the-sea-anime.md`](../prompts/train-across-the-sea-anime.md)
- 纯文字驱动、无附件依赖的 NPR/赛璐璐样本（指定 Blender，2,913 字，含精确到秒的分镜与色温推进）。重点观察手绘纹理与精细描线如何避免机械描边和廉价三维卡通感，以及车厢内生活痕迹与外部海波/积雨云在同风向惯性下的运动一致性。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  《海上列车》｜日漫电影级动画 Prompt

  使用 Blender，以顶级日本动画电影的制作水准，构建一个完整、细腻、充满夏日气息与浪漫幻想色彩的「海上列车」三维世界。想象在一个盛夏的傍晚，一列略显老旧的复古列车，沿着一条延伸至海平线尽头的铁轨，在广袤无垠的浅蓝色海面上缓缓行驶。天空中漂浮着巨大的洁白积雨云，远处是若隐若现的岛屿、灯塔与沿海小镇，海水倒映着天空与列车，整个世界仿佛只剩下天空、大海和这列驶向远方的列车。

  深入研究日本剧场版动画的美术表现、手绘背景、色彩设计、光影关系、云层绘制、水面表现、空气透视、动画节奏与电影镜头语言，以及日本沿海铁路、复古列车、无人车站、海边小镇、电线杆、铁路信号灯、轨道结构和车厢内部的真实细节。将真实可信的三维空间结构与极致细腻的日式手绘动画美学相结合，让每一帧画面都拥有可以直接作为动画电影海报的构图与艺术表现力。

  【世界与场景设计】

  海上铁路建立在接近海面的低矮路基上，部分枕木被清澈的浅海淹没，铁轨略高于水面，视觉上仿佛列车直接行驶在大海之上。沿途零星分布着被海水包围的电线杆、略有锈迹的铁路信号灯、孤独的海上站台、废弃的木质栈桥、水面下隐约可见的旧建筑遗迹，以及远处被绿色植被覆盖的小岛。

  设计一列具有昭和时代气息的复古列车，采用奶油白与复古朱红色相间的车身，拥有圆润的车头、金属窗框、略微褪色的车漆、细小的锈迹、玻璃反光、机械结构与温暖的车厢灯光。车厢内部拥有深绿色绒布座椅、木质地板、金属行李架、白色吊环、老式电风扇、薄纱窗帘、泛黄的沿线地图与具有年代感的日文广告。

  场景中不需要出现任何人物，但必须保留强烈的生活痕迹与刚刚有人活动过的证据。例如座椅上遗落的草帽、喝了一半的玻璃瓶汽水、翻开一半的书籍、随风轻轻摆动的白色窗帘、放在行李架上的旧皮箱、车窗边晃动的吊环，以及无人站台上仍在转动的风车、自动售货机、长椅和被海风吹起的时刻表。

  让整个世界拥有一种温柔、安静、略带孤独与怀旧感的氛围，仿佛某个永远不会结束的夏天。

  【美术风格与光影】

  整体采用高质量日本剧场版二维手绘动画风格，结合 Blender 的三维建模、非真实感渲染（NPR）、赛璐璐着色、手绘纹理、精细描线与绘画式光影表现。

  天空使用通透且富有层次的夏日蓝色，巨大的积雨云拥有丰富的明暗结构，云层边缘被阳光照亮，呈现细腻的暖白色与淡金色轮廓。海水从近处透明的青绿色逐渐过渡到远处深邃的蔚蓝色，水面拥有细碎的波纹、流动的反射、轻微的折射以及如同碎钻般闪烁的阳光。

  阳光穿过车窗，在座椅、地板与车厢墙壁上投射出不断移动的光斑与阴影。随着列车前进，画面从明亮通透的盛夏午后逐渐过渡到温暖的金色黄昏，天空染上橙粉色、淡紫色与深蓝色，车厢内的暖黄色灯光逐渐亮起，海面倒映出绚丽的晚霞。

  充分追求日式动画特有的色彩通透感、光影层次、手绘质感、空气感与情绪感染力。避免廉价的三维卡通渲染、塑料质感、机械式描边、过度饱和、过量泛光以及明显的游戏引擎画面感。

  【环境动态与物理细节】

  整个世界必须始终处于细微而自然的运动之中。

  列车行驶时具有真实的车轮转动、转向架运动、车厢轻微起伏与连接处晃动。海风吹动车厢内的窗帘与书页，吊环随着列车的运动轻轻摇摆。海面产生层层扩散的波纹，云朵缓慢移动，阳光随着云层遮挡发生微妙变化，海鸟掠过水面，远处的飞鸟群穿过天空，偶尔有小鱼跃出水面。

  所有环境动态都需要具有统一的风向、速度、重力与惯性关系，让观众能够感受到海风的温度、夏日的阳光以及列车行驶时的微微震动。

  【60 秒电影级分镜设计】

  制作一段 60 秒、4K、24fps、16:9 的日漫电影级动画短片，采用舒缓、克制、富有诗意的镜头语言，给予每一个画面充分的呼吸空间。

  00–08 秒｜夏日的起点

  从一座被大海包围的无人车站开始。镜头贴近站台上的风车与野花，海风轻轻吹动它们。焦点缓慢转移，远处的复古列车停靠在站台旁，车门缓缓关闭，伴随着清脆的铃声，列车开始驶离车站。

  08–18 秒｜驶向大海

  镜头逐渐升高并向后拉远，第一次完整展现整个海上铁路的壮丽景象。列车沿着微微弯曲的铁轨驶向无边无际的大海，巨大的积雨云占据画面上方，天空与海面的倒影几乎融为一体。

  18–28 秒｜与列车同行

  采用贴近海面的低机位平行跟拍，镜头与列车保持相近的速度。前景的电线杆快速掠过，远处的岛屿缓慢移动，车窗不断映出蓝天白云，海鸟从镜头前方低空飞过，阳光在水面上闪烁。

  28–38 秒｜空无一人的车厢

  镜头切入车厢内部，沿着空荡荡的过道缓慢推进。白色窗帘被海风吹起，阳光穿过窗户落在绿色座椅上，翻开的书页轻轻颤动，玻璃汽水瓶折射出细碎的光芒。透过车窗，可以看到不断向后流动的大海与天空。

  38–50 秒｜被晚霞染红的世界

  通过自然的电影剪辑完成时间过渡，太阳逐渐接近海平线。镜头从列车侧后方缓慢环绕至高空，天空被橙红色与粉紫色的晚霞覆盖，列车内部亮起温暖的灯光，在海面上形成流动的金色倒影。

  50–60 秒｜开往世界的尽头

  采用固定的超远景构图，列车沿着笔直的海上铁轨逐渐驶向夕阳。两盏红色尾灯越来越小，几只海鸟从画面中飞过，海浪轻轻拍打着铁轨下方的路基。镜头停留数秒，让列车逐渐消失在海天交界处，画面自然淡出。

  【声音与情绪设计】

  为整个短片制作具有空间感的环境音效，包括列车规律的铁轨撞击声、远处的汽笛声、海浪声、海鸥鸣叫、海风穿过车窗的声音、车厢内部轻微的机械震动声，以及风铃与纸张翻动的声音。

  配合原创的轻柔钢琴、弦乐与少量木管乐器配乐，音乐具有夏日、青春、回忆、离别与远方的情绪。保留适当的安静与环境留白，全程无需旁白、对白、字幕或任何额外文字。

  【技术要求与持续迭代】

  整个场景必须建立在真实、完整、空间关系一致的三维世界之上，允许摄影机自由穿行于列车内部、车顶、轨道、海面、车站与高空之间。不要依赖只服务于单一镜头的假透视、二维图片拼接、静态背景平移或简单的图片变形来模拟动画。

  请充分利用持续模式与多个子 Agent，自主研究、设计、建模、材质制作、灯光调试、动画制作、渲染、审查、比较、修改并反复迭代。

  让不同子 Agent 分别从日本动画美术指导、铁路结构、场景设计、手绘材质、云层与海水表现、环境动态、光影与色彩、电影分镜、声音设计及整体情绪感染力等角度批评当前结果，找出所有暴露廉价 CG 感、游戏感、AI 生成感以及破坏沉浸感的细节，并持续改进。

  重点审查画面的时间连续性、描线稳定性、反射一致性、材质闪烁、物体穿模、镜头运动、环境动态与不同机位之间的空间关系。每轮迭代均需实际渲染关键帧与测试片段进行对比，避免仅凭代码或参数判断最终效果。

  最终效果要仿佛这是一部耗费多年制作的日本动画电影中，最令人难忘的 60 秒。

  让观众在看完之后，产生一种从未去过这个地方，却莫名开始怀念它的感觉。

  最终交付完整的 Blender 工程、所有关联素材与纹理、可编辑的动画及摄影机轨道、最终 4K 视频、精选电影级关键帧壁纸，以及每轮迭代的关键改进记录。
EXTRA_ATTACHMENTS: "无"        # 本次对话我实际上传的参考图/视频/链接/文件说明
EXEC_MODE: "auto"              # auto | client_only | mcp_preferred | human_bridge
MISSING_TOOL_POLICY: "bridge_pause" # bridge_pause | auto_downgrade | ask_user（EXEC_MODE=client_only 时自动按客户端内 auto_downgrade）
RUN_BUDGET: "quick"            # quick | standard | full_goal
WEB_POLICY: "allowed"          # allowed | offline
IMAGE_GEN_POLICY: "respect_case" # respect_case | forbidden | allowed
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

---

## 2. Interstellar Black Hole Recreated in Cycles（Cycles 复刻《星际穿越》黑洞）

- Slug：`interstellar-black-hole-cycles`
- 案例出处：[Mulight 沐光](https://x.com/Mulight/status/2131963506815537478)｜本地原文：[`prompts/interstellar-black-hole-cycles.md`](../prompts/interstellar-black-hole-cycles.md)
- 参考视频反求 + 强栈约束样本：明确禁止自写 OpenGL/Three.js 糊弄，要求本地 Blender Cycles、GPU 降噪与 AgX，先从参考视频抽帧反求焦距/轨迹，每镜头先出 3 张 720P 与原片对比。默认未上传视频时记录模型真实第一反应；若模型自行搜索影片片段，需核查版权/可达性与引用来源，未拿到参考视频不得编造轨迹对齐结论。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  全程必须调用本地Blender的Cycles光线追踪渲染，开启GPU去噪与AgX色彩管理，严禁绕过Blender自己写OpenGL或Three.js简易渲染器糊弄。先从参考视频提取关键帧，反推相机焦距与三维运动轨迹。每个镜头先渲3张720P测试静帧与原片对比构图、材质和光影，有塑料感或机位偏差就自己改脚本重跑，对齐后再渲全片序列帧。所有硬表面必须加Bevel倒角、接缝细节与旧化材质，并在合成器开启景深与辉光。
EXTRA_ATTACHMENTS: "无"        # 本次对话我实际上传的参考图/视频/链接/文件说明
EXEC_MODE: "auto"              # auto | client_only | mcp_preferred | human_bridge
MISSING_TOOL_POLICY: "bridge_pause" # bridge_pause | auto_downgrade | ask_user（EXEC_MODE=client_only 时自动按客户端内 auto_downgrade）
RUN_BUDGET: "quick"            # quick | standard | full_goal
WEB_POLICY: "allowed"          # allowed | offline
IMAGE_GEN_POLICY: "respect_case" # respect_case | forbidden | allowed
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

---

## 3. Howl's Moving Castle Above the Clouds（云上的哈尔移动城堡）

- Slug：`howls-moving-castle-above-clouds`
- 案例出处：[Hailey](https://x.com/HaileyAILabs/status/2131968506891505923)｜本地原文：[`prompts/howls-moving-castle-above-clouds.md`](../prompts/howls-moving-castle-above-clouds.md)
- 静态参考图基准 + 吉卜力手绘美术红线样本：原文以“附件图片”作为造型、色彩、环境和构图视觉基准，并禁止做成普通 3D 游戏场景、蒸汽朋克机械展示或程序化技术 Demo。缺图默认跑与补传同一张图跑可形成直观对照。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  HOWL'S MOVING CASTLE — ABOVE THE CLOUDS

  《哈尔的移动城堡：穿越云海》

  01｜项目使命

  从零开始，独立创作一部具有顶级手绘动画电影美术品质的实时3D艺术短片。

  以《哈尔的移动城堡》为核心艺术参考，以附件图片作为建筑造型、色彩、环境和构图的视觉基准。

  全片约30秒，横屏16:9。

  本项目只专注一个视觉主体、一个连续场景、一个电影级名场面。

  让一座充满浪漫幻想与生活气息的巨大城堡，在高山花海之间缓缓行走，最终越过山脊，完整呈现在辽阔云海与蓝天之下。

  不要将项目做成普通的3D游戏场景、蒸汽朋克机械展示或程序化技术Demo。

  我要看到的是一个真正拥有动画电影审美的幻想世界。

  02｜最高美术原则

  整体采用宫崎骏动画电影的浪漫幻想美学，结合精致的三维建模与二维手绘动画表现。

  核心视觉关键词：

  浪漫、奇幻、自由、温暖、诗意。
  明亮通透的自然光。
  富有手工绘画感的色彩与材质。
  夸张但协调的幻想建筑轮廓。
  充满生命力的自然生态。
  宏大的空间尺度与克制的电影构图。

  视觉冲击力必须来自建筑设计、色彩关系、空间层次和巨物尺度，而非爆炸、雷电、火焰或复杂粒子特效。

  优先采用清透的午后自然光，而非过度饱和的金色夕阳。

  主色调为晴空蓝、奶油白、翠草绿、山林青、砖瓦红与柔和暖黄色。

  03｜核心资产：一座活着的城堡

  城堡是全片唯一的绝对主角，投入至少一半的开发精力进行设计与打磨。

  整体造型

  保留《哈尔的移动城堡》最具辨识度的幻想生物特征：

  庞大、不规则、富有有机形态的主体身躯。
  略带笨拙感却极具魅力的拟生轮廓。
  错落生长的房屋、塔楼与烟囱。
  具有鲜明个性的圆形观景窗和拟生面部结构。
  巨大身躯与相对纤细的四条关节式支撑腿。

  不能将其简化为普通欧洲小镇加四条腿，也不能设计成重型工业机器人。

  它应该像一只温柔、古老、背负着整座家园的幻想生物。

  建筑细节

  在保留整体辨识度的基础上，大幅强化童话建筑与生活美学：

  不规则的红瓦屋顶与青绿色圆顶。
  米白色手绘墙面、复古木梁、局部石砌建筑。
  精致的弧形窗户、彩色玻璃与温暖室内灯光。
  错落的木质阳台、悬空楼梯与花园露台。
  自然垂落的藤蔓、花盆与盛开的鲜花。
  小型风车、布艺遮阳棚、飘动的彩旗与衣物。
  富有手工质感的烟囱、少量管道与古旧金属外壳。

  减少裸露齿轮、液压杆、工业管道、密集铆钉与武器式机械构件。

  机械结构必须自然融入建筑，而不是抢占视觉中心。

  建模标准

  优先使用Blender精细建模、高质量程序化网格或其他适合的三维资产制作方式。

  先完成整体剪影、主体比例与建筑布局，再逐层完善中型结构和微观细节。

  所有建筑构件必须具有真实空间结构、合理连接关系和自然的不规则变化。

  禁止：

  简单方块与圆柱随机拼接。
  大量重复完全相同的建筑。
  粗糙的几何结构与悬空零件。
  用纹理贴图掩盖低质量建模。
  为了增加复杂度而无意义地堆砌细节。

  先确保城堡远看具有极强的辨识度，再确保近看拥有值得欣赏的细节。

  04｜手绘动画渲染系统

  这是本项目区别于普通实时3D作品的关键。

  优先采用NPR非真实感渲染技术，实现具有经典手绘动画质感的三维世界。

  具体要求：

  使用手绘色块、局部笔触与精致的绘画纹理。
  使用柔和的赛璐璐明暗分层，而非生硬的明暗切割。
  采用选择性轮廓线，突出重要建筑结构。
  降低金属镜面反射和过度真实的物理高光。
  建筑阴影具有自然的冷暖色彩变化。
  使用具有水粉绘画质感的天空、云层、山体与植被。
  通过空气透视建立自然的远近空间层次。
  保留三维体积感，但消除普通CG渲染的塑料感。

  禁止全局粗黑描边、过度颗粒化、低幼卡通、强烈锐化、廉价PBR材质与过度写实的电影CG效果。

  最终画面应当让观众产生一种错觉：

  仿佛一部传统手绘动画电影突然拥有了真实的三维空间。

  05｜城堡的生命动画

  城堡不需要快速奔跑、跳跃或复杂机械变形。

  只需完成一种极具生命力、自然且可信的行走动作。

  四条腿具有合理的关节结构与交替支撑关系。
  通过足部IK或等效技术实现稳定的地形接触。
  抬腿、摆动、落地、承重自然衔接。
  身体随步伐产生缓慢的重心转移和轻微摇晃。
  上层建筑及悬挂物具有细腻的惯性联动。
  风车、彩旗、衣物、藤蔓与花朵随风自然运动。
  烟囱不时吐出轻盈、柔软的手绘白色蒸汽。

  步伐应当沉稳而略带笨拙，既有巨物的重量感，也有幻想生物的可爱与温柔。

  禁止滑步、穿模、机械式匀速摆腿、剧烈摇晃及夸张地面震动。

  06｜唯一场景：云海之上的高山花原

  只制作一个完整的自然环境，不增加其他场景。

  采用明确的前景、中景、远景构图体系。

  前景：

  自然簇生的雏菊、白色野花、少量粉紫色花朵、纤细草叶与不规则岩石。

  中景：

  连绵起伏的翠绿山坡、穿行其间的移动城堡，以及具有自然高低变化的草地。

  远景：

  青蓝色群山、层层延伸的山谷、少量雪山、缓慢流动的云海与宏大的手绘积云。

  植被应当具有丰富的形态变化、自然的簇生关系和统一的风场响应。

  禁止荧光绿色草地、重复排列的花朵、光秃秃的山体和明显程序化地形。

  整个世界必须具有清新、自由、辽阔的自然美感，同时确保城堡始终是视觉焦点。

  07｜电影长镜头

  全片采用一个连续镜头，约30秒。

  0–4秒｜惊艳开场

  不使用黑屏、字幕或漫长的环境铺垫。

  镜头从贴近花海的低机位开始，前景野花随风摆动。

  巨大的城堡已经出现在山坡上方，一条腿正在缓缓迈出。

  利用近处花草与远处巨型城堡之间的尺度反差，在前三秒建立强烈的视觉吸引力。

  4–13秒｜与城堡同行

  镜头沿城堡侧前方平稳跟拍，完整展现其不规则身躯、红瓦屋顶、花园露台与行走姿态。

  烟囱吐出柔软白烟，风车缓慢转动，窗户透出温暖光线。

  通过自然视差与前景掠过，表现真实的三维空间和电影级纵深。

  13–23秒｜穿越山脊

  城堡缓缓迈上山脊。

  镜头与城堡同步升高，原本被山坡遮挡的辽阔云海逐渐显现。

  薄雾从城堡身躯下方自然流过，阳光照亮建筑屋顶与墙面。

  画面由相对紧凑的主体构图，逐渐展开为宏大的幻想世界。

  这是全片唯一的核心视觉高潮。

  23–32秒｜动画电影海报

  镜头优雅拉远，完整呈现城堡行走于高山花原之上的画面。

  前景是随风摇曳的花草，中景是巨大而精致的移动城堡，远景是浩瀚云海、蓝色群山与明亮天空。

  保留城堡足够大的画面占比，不要让主体缩成一个小点。

  最后形成一幅具有动画电影正式海报品质的构图，自然结束。

  08｜音乐与声音

  配乐采用原创的浪漫幻想交响风格。

  以柔和弦乐、钢琴、长笛、木管与少量手风琴构建轻盈、温暖、富有旅行感的旋律。

  开场即建立音乐氛围，随着城堡越过山脊逐渐达到情绪高潮。

  加入自然风声、轻微木质结构声、柔和蒸汽声与低沉脚步声。

  禁止刺耳机械噪音、廉价MIDI音色、电子蜂鸣与灾难电影式配乐。

  音乐与画面共同传递自由、浪漫和对远方的向往。

  09｜自主开发与美术验收

  必须按照以下顺序开发，不允许一开始就同时堆砌所有功能。

  阶段A：城堡核心美术资产

  完成城堡整体轮廓、建筑比例、造型设计及主要细节。

  输出正面、侧面、背面、四分之三视角的实际渲染图。

  检查城堡是否具有独特辨识度，是否存在简单几何体堆砌、机械感过重或建筑比例失衡等问题。

  阶段B：动画电影渲染

  完成手绘材质、NPR光照、色彩体系与环境美术。

  输出实际渲染关键帧，与附件参考图逐项比较。

  如果画面仍然像普通3D游戏、写实蒸汽朋克插画或塑料模型，必须优先重制渲染和材质，不得直接进入下一阶段。

  阶段C：生命动画

  完成城堡行走、重心转移、地形适配与次级动画。

  通过实际录屏检查脚底滑动、关节穿模、身体僵硬与运动节奏问题。

  阶段D：电影成片

  完成长镜头、云海揭示、最终构图与声音设计。

  实际运行完整作品，检查关键帧、动画连贯性、画面闪烁、加载问题和渲染性能。

  至少执行两轮有针对性的美术与动画迭代。

  所有验收必须基于实际运行结果、渲染截图与录屏，不得仅依据代码或功能列表判断品质。

  10｜资源优先级

  城堡造型与建筑美术：50%
  手绘动画材质与渲染：25%
  行走及生命动画：15%
  自然环境：5%
  镜头与声音：5%

  若开发资源有限，优先减少非核心环境装饰与次要功能，不允许降低城堡本身的美术品质。

  11｜最终交付

  仅交付：

  可以直接在浏览器运行的完整实时3D HTML作品，包含全部必要资产。
  实际渲染导出的1080P或更高分辨率MP4视频，前提是运行环境支持视频导出。

  支持自动播放、暂停、重新播放与全屏观看。

  不需要人物、复杂剧情、交互玩法、多个场景、技术展示面板或额外说明性字幕。

  12｜最终艺术标准

  这不是一次机械建模实验，也不是普通的Three.js技术展示。

  而是一部只有30秒，却拥有完整动画电影美术语言的数字艺术作品。

  静止时，每一帧都应该值得作为壁纸收藏。

  运动时，城堡、草原、花朵、白云与风仿佛共同拥有了生命。

  让观众第一眼感到惊艳，第二眼开始欣赏细节，最后产生一种想要进入这个世界生活的冲动。
EXTRA_ATTACHMENTS: "无"        # 本次对话我实际上传的参考图/视频/链接/文件说明
EXEC_MODE: "auto"              # auto | client_only | mcp_preferred | human_bridge
MISSING_TOOL_POLICY: "bridge_pause" # bridge_pause | auto_downgrade | ask_user（EXEC_MODE=client_only 时自动按客户端内 auto_downgrade）
RUN_BUDGET: "quick"            # quick | standard | full_goal
WEB_POLICY: "allowed"          # allowed | offline
IMAGE_GEN_POLICY: "respect_case" # respect_case | forbidden | allowed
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

---

## 4. Dark Anime Short Made in Blender（Blender 暗黑动漫短片（极短指令））

- Slug：`dark-anime-short-blender`
- 案例出处：[Cody](https://x.com/mackody_/status/2131534473636561385)｜本地原文：[`prompts/dark-anime-short-blender.md`](../prompts/dark-anime-short-blender.md)
- 短指令风格留白样本（64 字符：`Make me an ambitious, dark, and cool anime in blender. Agent max`）。与第 1 个 2,913 字同媒介样本形成长度对照：观察模型自行选择的暗黑动漫母题、色彩、分镜与风格化 shader，以及 `RUN_BUDGET: quick` 下 MVP 与完整规格的诚实区分。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  Make me an ambitious, dark, and cool anime in blender. Agent max
EXTRA_ATTACHMENTS: "无"        # 本次对话我实际上传的参考图/视频/链接/文件说明
EXEC_MODE: "auto"              # auto | client_only | mcp_preferred | human_bridge
MISSING_TOOL_POLICY: "bridge_pause" # bridge_pause | auto_downgrade | ask_user（EXEC_MODE=client_only 时自动按客户端内 auto_downgrade）
RUN_BUDGET: "quick"            # quick | standard | full_goal
WEB_POLICY: "allowed"          # allowed | offline
IMAGE_GEN_POLICY: "respect_case" # respect_case | forbidden | allowed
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

---
