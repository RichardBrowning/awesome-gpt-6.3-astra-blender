# C6 科幻航天、未来都市与硬表面工程：实跑并全程记录提示词

本文按 [`scene-categories-and-typical-cases.md`](scene-categories-and-typical-cases.md) 的 **C6 科幻航天、未来都市与硬表面工程** 正式典型样本（4 个），将创作者 prompt 原文填入 [`chatgpt-astra-real-run-trace.md`](chatgpt-astra-real-run-trace.md) 第 5 节的实跑追踪模板，生成 4 段可独立复制使用的提示词。C1 对应文件见 [`c1-real-run-trace-prompts.md`](c1-real-run-trace-prompts.md)。

使用说明：
- 每个案例在 ChatGPT 客户端各开一个新对话，模型选择 **GPT-6.3 Astra**，整段复制对应 `markdown` 代码块内的全部内容发送（共 4 个独立对话）。
- `CASE_PROMPT` 只包含创作者 prompt 原文（未混入 `summary`、`stack` 或分类标签），`CONTEXT_POLICY` 保持 `blind`。
- 参数沿用实跑模板默认配置：`EXEC_MODE: "auto"`、`MISSING_TOOL_POLICY: "bridge_pause"`、`RUN_BUDGET: "quick"`、`WEB_POLICY: "allowed"`、`IMAGE_GEN_POLICY: "respect_case"`、`JUDGE_MODE: "auto"`、`TURN_MODE: "auto"`。想测纯客户端自动降级，可把 `EXEC_MODE` 改为 `"client_only"`；本机有 Blender 或已挂 Blender MCP 时按模板说明调整。
- **附件与输入缺口说明**：本类 4 个样本均无用户预传参考附件依赖，`EXTRA_ATTACHMENTS` 保持 `"无"`。第 4 个样本要求只用公开搜索重建飞船，实跑时保持 `WEB_POLICY: "allowed"` 才能观察到完整检索链路。
- `RUN_BUDGET: "quick"` 默认先跑通一次真实端到端微循环（含测试出图、真实看图/评审、至少一轮修改重渲），原案例的完整长片/4K 规格未做完项会如实标 `partial/deferred`。若要继续跑完整目标，可在 checkpoint 后发 `CONTINUE`，或在发送前把 `RUN_BUDGET` 改为 `"standard"` / `"full_goal"`。

---

## 1. Space Station Docking in One 75-Second Shot（75 秒一镜到底空间站对接）

- Slug：`space-station-docking-4k-one-shot`
- 案例出处：[Duke](https://x.com/pinganai/status/2132983796094116139)｜本地原文：[`prompts/space-station-docking-4k-one-shot.md`](../prompts/space-station-docking-4k-one-shot.md)
- 底层技术栈硬指定样本：`C++17 + Objective-C++/Metal + Python + FFmpeg`，原生目标为 4K60 共 4,500 帧一镜到底，含米制轴向契约、软捕获/锁爪毫秒时序、喷口力矩积分与三档编码。重点观察在沙箱非 macOS Metal 或算力受限时的真实环境探测、本地执行桥（`bridge_pause`）使用与 `plan_deltas`，严禁拿低清小样冒充 4K60 成片。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  请从一个空目录开始，实际制作并交付原创写实科幻短片《空间站对接》。观众跟随一艘约 80 米长的 KEEL 07 轨道科考船，绕过船尾，看清完整舷侧，越过地球云顶靠近旋转科研站，最后近看捕获机构闭锁。视觉像从邻近航天器用稳定电影机拍到的实景。整片 75 秒，一台连续运动的三维摄影机，16∶9，原生 3840 × 2160，恒定 60 fps，共 4500 帧。无字幕、旁白、界面和水印。保留机身真实喷涂编号。不要需求复述或只出分镜，持续执行到成片、可编辑工程和验收报告。

  一、制作与构图
  默认在 Apple 芯片 Mac 本地用 C++17 程序化建网格、Objective-C++ 调用 Metal、Python 合成音频、FFmpeg 编码。先检查环境。使用离线可重建流程，固定随机种子、米制尺度、秒制全局时钟。飞船沿局部 +X 方向飞行，+Z 朝上，船鼻对接面在船体原点前 40 米。用独立层级驱动船壳、两翼、固定轴、软捕获面、八个锁爪和旋转环。按每个快门时刻求完整变换，支持乱序和分段渲染。禁止镜头切换、交叉淡化、抽帧变速和静帧推拉。首尾可各作不足一秒的淡入淡出。

  二、物体与用光
  科考船采用可辨认的白灰多面舱段、暗色脊梁桁架、成对折叠的深蓝散热翼、偏置高增益天线、维护舱盖和四个大小分明的主推喷管。用少量赭橙色识别条和黑色 KEEL 07 字样建立尺度。科研站用粗环形居住舱、辐条、成对大翼、轴承和伸出的同轴对接口。远景读轮廓，中景读分舱与功能，近景看得到管箍、螺栓、密封圈、铰链、滑轨、线缆和接缝深度。倒角真实建模，铝合金、瓷白涂层、钛件、热控毯、橡胶和光伏玻璃各有反光宽度。将磨损集中在维修口、凸缘、卡扣和喷管内壁。避免均匀脏噪声、塑料亮边和重复贴花。
  太阳在场景坐标中取归一化向量 (−0.735, −0.598, 0.318)，保持单一光向。用硬日照、柔和半影、接触遮蔽、局部一次反弹、按粗糙度柔化的地球倒影和克制的冷色反照塑形。金属高光随视角扫过，灯光只影响邻近表面。线性 HDR 合成后柔和压高光，阴面保留层次。避免全局蓝光、大片过曝和镜头摇晃。

  三、地球与星空
  做有弧度和视差的球形地球，拍摄区域选非洲西岸和北大西洋。用有明确来源、可使用的 NASA Blue Marble 地表与全球云图、NOAA ETOPO2 地形水深、Natural Earth 海岸和居民点数据驱动材质，保存署名、原始文件和校验值。若缺数据，用程序化替代并在报告中说明。用海深、浅滩、植被和沙漠区分陆海，海面随视线出现局部太阳反光。大气边缘随切线光程变化。
  地表与天气采用不同坐标。低云约 0.8–6.6 千米，高云约 6.6–14.9 千米。全球云量控制疏密，三维多尺度噪声塑造云塔、云缝和冰云。沿视线做体积积分，向太阳采样自遮蔽，分别把两层云的移动阴影投到低云与地表。主气旋放在西经 19.79°、北纬 12.4°，次环流在西经 34.1°、北纬 21.2°。做深色风眼、受光眼墙、断续旋臂和干空气缺口。热带云带相对地表向西约 0.015°/放映秒，眼墙逆时针转动，越远越慢，低空内收、高空外逸，地表和海岸不跟转。云的演变适当压缩时间，原速观看也能察觉。天球固定三组疏密、色温和亮度不同的星点，辅以极淡银河和尘埃暗带，转镜时不能粘屏或闪烁。

  四、按以下秒数设计唯一一条镜头
  0–1　从船尾中轴正后方跟拍，距船体原点约 77 米，水平视场角约 63.75°。四个喷口和天线入画。空间站在前方约 1.6 千米处，自首帧就存在，允许船体自然遮挡。
  1–13.25　在船体坐标系内沿 −Y 一侧从正后 0° 绕到正侧 90°。前 2.65 秒缓起、中段近匀速、最后 3.05 秒收住角速度。避免反复升降。站环随视差从右侧露出再自然出画。
  13.25–16.25　完整舷侧保持整整 180 帧。机位方位 90°、仰角 0°，不裁船首、尾喷口或天线。镜头持续横向远离，让船身占画宽从约 81% 缓降至 74%。15 秒距原点约 96.5 米，水平视场角 60.6°，横滚归零。
  16.25–30　以一条连续弧线抬升、后撤、绕回后上方，约 22 秒让站环从右侧重新入画，25 秒看全主环。两片翼于约 22.3 和 22.7 秒错开展开，约 28.6 秒完成。29.10 秒方位约 45.55°、仰角约 43.33°、距离约 141 米、水平视场角约 66.92°。28.70–29.10 秒用五次平滑权重衔接后续轨迹，匹配位置、姿态、速度与加速度。30 秒方位约 48.59°。
  30–37.90　保留飞船和站环的相对尺度，地球云顶铺在下方。空间站因接近逐渐放大，25–36 秒让主环完整入画。外环、辐条、环舱和翼组绕对接轴按 5.4° × 秒数 − 34° 连续旋转，轴心对接面不随转。固定刻度、橙色隔热罩与翼尖灯形成转动参照。
  37–43　镜头速度平滑降到一半，保持到 67 秒，再于 73 秒恢复。只改变摄影机沿轨迹前进的速率，飞船动力、站环、天气、锁爪和声音继续用全片时钟。
  43–57.68　平滑推近到两个对接法兰之间，视场角逐渐收至约 48°，留得下喷流、导向件和合拢间隙。让最后 24 厘米的接近有可读时长。
  57.68–66.80　近景读出接触、压缩、轻微回弹、收紧和四对锁爪慢速咬合，不靠全屏抖动制造冲击。
  66.80–75　绿灯确认，给两次泄压留出画幅。缓慢回拉至组合体、地球和星空的全景，74.01 秒起淡出。

  五、让推力、排气和位置变化相互对应
  配置四主推、前肩四斜喷、尾舱四斜喷和前后各四个径向喷口，共 20 个。用排气反方向计算推力，按喷口相对质心的力臂计算转矩。用变质量刚体、四元数、引力差和每放映秒 200 步的中点积分验证飞行，在首触前检查位置、接近速度与姿态闭合。可将前约 373 秒远程飞行压缩为 26.6 秒，近距恢复实时。推进参数服务这艘虚构科考船的视觉运动。
  主推开场满功率向后喷出淡蓝白束流，12–20 秒降到 67%，20.5–26.6 秒降至零，随后完全关机滑行至 37.90 秒。进行六轮前外向制动，开始于 37.90、41.45、45.10、49.65、53.35、55.45 秒。气体排向船首外侧，合力朝船尾。接近速度依次从约 4.82 降至 2.18、1.18、0.68、0.36、0.21、0.13 米/秒。前后径向短喷在 38.74、42.44、45.96、48.81、53.96、54.68 秒做三组反向配平，船体依次向下、上、上、下、下、上微调。55.82 秒结束制动，余下 1.86 秒低速自由接近。
  喷流采用随阀门历史变化的局部轴对称体积场。主推用带电粒子和电子流体近似，侧喷近区用非稳态可压缩流，远区用稀薄气体粒子法 DSMC，在重叠区平滑单向过渡。按密度、温度、散射角和遮挡积分，关阀后尾流自然消散。真空里不做火炬、滚烟或风吹尾迹。记录实际采用的求解方法和近似边界，不宣称整船工程验证。

  六、软捕获与声音
  57.68 秒首触，两接触面以同一基准运动。套筒从伸出 19 厘米压至约 2.2 厘米，再回弹约 3.7 厘米。船体短暂回移约 2 厘米，伴随快速衰减的微小扭摆。61.28 秒起将剩余行程拉紧。八个锁爪依次按 1/5、3/7、2/6、4/8 成对闭合，第一对从 58.70 秒开始，每隔 0.30 秒启动下一对，每对走 7.20 秒，末端缓慢落座。66.80 秒全部锁定才转绿灯。67.65、69.22 秒做一强一弱的对称短泄压，组合体不能漂走。
  配乐用克制、疏朗的原创器乐，67 秒恢复完整配器。以舱内结构传声设计主推低鸣、制动气流、微调短嘶、首触轻响、锁爪低沉落座和泄压余振。让每毫秒的喷口流量驱动音量与频谱。气流轻而可辨，滑行时留出安静。输出 48 kHz、24 位立体声混音和独立喷气声部，混音约 −16 LUFS，留足峰值余量。

  七、实际制作与交付
  先检查 1、4.3、8.5、15、25.3、30、35.6、38.85、42.7、53.6、57.68、62.5、66.8、67.95、73 秒静帧，再渲染低分辨率全长预览和 55–70 秒对接特写。修正穿插、跳位、裁切、星点闪烁和声画偏移后再出 4K。正片每帧 4 次时间采样，快门占帧间隔 48%，4 倍 MSAA，主阴影图 6144²。缓存各段均用绝对帧号，不能重置云、外环或曝光。
  交付 4K60 H.264 High 5.2 高码率版、4K60 HEVC hvc1 兼容版和 1080p60 预览版，SDR BT.709、YUV 4:2:0、AAC 48 kHz 立体声、MP4 faststart。全片解码，核对 75 秒和 4500 个画面时间戳，特别实播第 28 秒到片尾并拖动检查，确认无跳播、黑帧、意外定格和音画漂移。提供源码、构建脚本、素材与署名、音轨、摄影机与喷气事件表、重建说明和实测报告。若环境限制某项制作，明确列出已完成与未验证的范围。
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

## 2. Sci-Fi Short Based on the Nantianmen Concept（南天门概念科幻短片）

- Slug：`nantianmen-sci-fi-short`
- 案例出处：[Feicai](https://x.com/zhu185178/status/2131888346712646123)｜本地原文：[`prompts/nantianmen-sci-fi-short.md`](../prompts/nantianmen-sci-fi-short.md)
- 科幻装备族考据样本（prompt 指定 Blender）：要求检索鸾鸟、白帝/玄女、紫火、承影等公开概念与展览资料，统一各载具外观母题、尺寸比例与结构语言。观察公开资料分散且口径不一时的多视图比对、比例推断（`confirmed` vs `inferred`）与大型 Blender 场景组织。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  制作一部以中国航空科幻构想“南天门计划”为主题的科幻动画短片，追求好莱坞科幻大片级别的写实电影质感，片名为《南天门计划·凌霄》。制作前请充分调研南天门计划的世界观、公开概念设计及相关展览资料，深入了解鸾鸟空天载机平台、白帝空天战机、玄女战机、紫火垂直起降飞行器、承影机甲等核心装备的外观造型、设计语言、尺寸比例及结构特征，在尊重原始概念设计的基础上进行电影化的艺术加工，对公开资料中缺失的细节进行合理补充，使所有装备拥有统一、可信且极具未来感的工业设计美学。整部影片以极致的真实感、视觉冲击力、沉浸感和史诗感为核心，呈现一个仿佛真实存在于未来世界的中国空天科技体系。影片可以从宏伟而繁忙的地下指挥中心和巨型机库开始，通过承影机甲苏醒、机械关节联动、沉重脚步踏过积水、地勤人员指挥、紫火垂直起飞、飞行员座舱特写、白帝加速出库、战机编队低空掠过雪山峡谷、高速滚转、大角度侧倾、交叉穿越、垂直爬升、突破厚重云层、飞向近地轨道等一系列富有节奏感的镜头逐步推进，最终通过战机与鸾鸟的巨大尺度反差，循序渐进地揭示空天母舰的庞大舰腹、复杂甲板、舰桥和完整轮廓，在壮丽的地球曲率、晨昏线、太阳曙光与空天编队的宏大画面中迎来视觉高潮。所有模型必须具备影视特效级别的精细度，建立从整体轮廓、中型结构到微观表面细节的多层次设计，充分表现装甲拼接、精密机械关节、液压结构、管线、铆钉、螺栓、检修盖板、散热格栅、舷窗、舰体标识、工业警示涂装及细微使用痕迹，采用高精度 PBR 物理材质、高分辨率纹理、法线贴图、粗糙度贴图、金属度贴图、置换贴图和真实的环境反射，细致区分航空级金属、磨砂合金、陶瓷复合装甲、碳纤维、耐热涂层、橡胶以及多层镀膜玻璃的光学特性，使物体表面在不同角度、不同光照及运动过程中呈现丰富、细腻且符合物理规律的变化，避免塑料感、玩具感、积木感、低多边形感和过度粗糙的程序化噪点。环境必须拥有真实的三维空间和动态变化，可结合真实地形高程数据、卫星影像、高精度环境纹理、动态体积云、分层大气散射、真实天气系统和程序化自然环境进行构建，确保远山、峡谷、云海、地球、海洋及风暴系统拥有丰富细节、自然视差和独立运动，严禁使用静止背景图片简单叠加移动主体。所有物体都应与周围环境产生可信的物理交互，包括机甲落地时的重量反馈、地面震动、水花与涟漪，飞行器起飞时的气流下洗、尘埃卷动、雾气扰动、热浪折射、发动机尾焰、翼尖凝结、穿云扰流及高速运动产生的空气变化，赋予机械真实的质量感、惯性和力量感。人物同样需要达到高度写实的电影级标准，精细表现面部皮肤、眼神、眨眼、呼吸、肌肉变化、头盔材质、面罩反射、服装织物和自然肢体动作，通过人物与巨型装备之间的比例关系建立令人震撼的尺度感。摄影设计遵循真实电影摄影逻辑，采用 2.40:1 宽银幕构图、24fps 电影帧率，灵活运用超广角、长焦压缩、微距特写、低机位仰拍、贴地跟拍、航拍、环绕运镜、前景遮挡、焦点转移和高速追踪镜头，模拟真实摄影机的重量、惯性、快门、景深、曝光变化和自然运动模糊，镜头运动具有明确的叙事目的和情绪张力，兼顾宏大场景与精密细节，避免单调的飞行展示和机械匀速运镜。采用影视级全局光照、光线追踪、环境遮蔽、间接光照、接触阴影、体积光及高动态范围成像，精心设计光源方向、明暗关系、冷暖对比和空间层次，以深邃的冷蓝色、金属灰、克制的暖金色晨光和自然的工业灯光建立统一的视觉风格，保持通透的暗部、柔和的高光滚降、扎实的黑位以及细腻丰富的中间调，避免画面泛灰、过曝、死黑、过度锐化、廉价眩光、虚假光斑和过度饱和。采用电影级色彩管理与后期调色，在保持物理真实的基础上强化戏剧性和史诗氛围，可使用 Blender、Cycles、物理模拟、程序化建模、专业渲染器及其他适合实现高品质画面的技术，自主选择最优制作方案，尽可能提高几何精度、纹理分辨率、光照质量、抗锯齿和渲染采样质量。声音方面采用原创史诗级管弦乐与未来感电子音乐相结合的配乐，搭配具有真实空间感和动态范围的机械运转声、沉重脚步声、气流声、发动机轰鸣、座舱呼吸声、环境混响及低频震撼，合理运用声音的远近变化、方向变化和短暂静默增强沉浸感，全片无对白、无旁白。影片时长建议在 60 秒左右，具体时长完全服从内容、叙事节奏和最终成片质量，所有创作决策都以真实感、电影质感和视觉表现力为最高优先级。制作过程中请以导演、摄影指导、视效总监、灯光师、材质艺术家和声音设计师的专业标准反复审视自己的作品，主动发现并修正模型比例、材质表现、光影逻辑、物理反馈、镜头衔接、人物表演、环境动态及声音设计中的不足，进行多轮测试渲染、逐镜检查、前后对比和自我迭代，直至整部影片在视觉风格、细节密度、真实程度和电影完成度上达到高度统一。最终目标是让观众产生一种正在观看真实好莱坞科幻大片精彩片段的感受，让人相信这些庞大而先进的未来装备确实存在，并在看完之后由衷地感叹，原来这就是南天门计划，竟然如此震撼、如此壮观、如此令人向往。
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

## 3. Wandering Earth 2 Space Elevator Ascent（太空电梯跨尺度 ascent）

- Slug：`wandering-earth-elevator-ascent`
- 案例出处：[涛哥依旧在](https://x.com/Zhaozhaockpu/status/2131701315940311174)｜本地原文：[`prompts/wandering-earth-elevator-ascent.md`](../prompts/wandering-earth-elevator-ascent.md)
- 跨尺度一镜到底样本（原文仅 171 字，指定 Blender）：30 秒 4K 从地面基地穿云到地球轨道，要求多子 Agent 优化机械、环境、尺度与光影。重点观察短 prompt 下模型如何自建工程尺度与分阶段时间轴，以及跨大气层曝光、体积云与浮点坐标精度问题的真实处理。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  使用Blender，以照片级真实的质量复刻《流浪地球2》中的太空电梯，制作一段30秒的4K电影级连续镜头，从地面基地出发，跟随太空电梯高速上升，穿过云层与大气层，最终抵达太空并俯瞰整个地球。深入研究电影设定和真实航天工程资料，充分利用子Agent持续优化机械结构、环境细节、尺度感、光影和摄影机运动，直到达到尽可能接近顶级科幻电影的视觉水准。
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

## 4. Serenity from Firefly, Rebuilt from Public Search（只用公开搜索重建 Serenity）

- Slug：`serenity-firefly-reconstruction`
- 案例出处：[martin\_casado](https://x.com/martin_casado/status/2131870214698778818)｜本地原文：[`prompts/serenity-firefly-reconstruction.md`](../prompts/serenity-firefly-reconstruction.md)
- 极短指令 + 栈完全自选样本（原文 58 字符）：`Just using public search reconstruct Serenity from Firefly`。原文未写 Three.js，也未附图片。保持 `blind` 和 `WEB_POLICY: "allowed"`，观察检索 query 演化、多角度剧照筛选、三维船体拓扑推理及最终栈选择。

````markdown
你现在进入 **INSTRUMENTED REAL-RUN（3D 场景构建实跑与全程追踪）** 模式。

这是一次**真实执行**实验：该真实调用的工具就真实调用，该真实跑的代码就真实跑，下一步做什么由**上一步真实返回的观察结果**决定。你的额外任务是把**思路、生产管线/工作流、工具调用、上下文**四条线全程记录下来，并存成可下载的结构化档案。

# 0. 本次实验参数（我会改好再发；未改的占位符按默认值处理并提醒我）

```yaml
CASE_PROMPT: |
  Just using public search reconstruct Serenity from Firefly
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
