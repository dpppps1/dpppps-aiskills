---
name: baimo-character-video
description: 白模一致性角色视频。Use when making a dance/motion video of a fixed character from a character reference still (定妆照) that must keep the same face, body, hair and outfit, e.g. remaking a reference dance video with your own AI character via white-mannequin pose stills, a human approval gate, then image-to-video.
---

# 白模一致性角色视频方法

一份可以发给其他 AI、按步骤照做的方法说明。目标是：用参考视频（或自编动作）做出**同一张角色定妆照**的成片，动作稳定，身份和身材不漂。

本方法不绑定某一家平台。下文里的「图像模型」「图生视频模型」可换成你实际在用的工具。若某条限制只在部分工具上出现，会单独标明，并给出处理原则。

---

## 1. 目的与原理

### 白模只取姿势，不取身份，也不取身材

参考视频里同时绑着四样东西：动作、镜头、舞者的脸和身材、原服装和原场景。直接把参考视频拿去「换成我的角色」，模型很容易把舞者的脸、头身比、腿型、衣服轮廓一起抄过来。角色就会变成「长得有点像、但不是同一个人」。

白模（白色人偶 / 无脸白黏土人）把这件事拆开：

- **只继承**：什么时候、在画面哪个位置、头和手脚怎么摆、镜头怎么走、节奏多快。
- **绝不继承**：原舞者的脸、发型、五官、身材比例、服装轮廓、原房间。

角色的脸和身体，只允许来自**角色定妆照**。白模是姿势骨架，定妆照是血肉。

公开实践里有一种做法是：先把整段参考视频转成白模视频，再垫上定妆照生成新画面。原理相同。本方法采用更稳的变体——**先做白模静帧和角色静帧，等人确认后再生成视频**。原因是：身份和身材必须在运动开始前锁死；视频模型一旦带着错误的脸或腿开始动，后面很难救。

### 身体锁的两条，不要写反

定妆照如果是「上身有曲线、腿是细长漫画腿」，提示词必须拆开写，不能图省事：

- **上身**：按定妆照，丰满有曲线（胸、收腰、自然臀线）。不要把整个身体写成 slim / skinny，否则上身会被抽瘦。
- **腿**：细长漫画腿（大腿、小腿、脚踝都要收细，腿相对上身拉长）。粗腿是硬失败。也不要抄参考舞者的夸张桃臀。

白模可以是中性人偶身材。不要让角色去「长成白模的胯宽」，也不要长成原舞者的胯。

### 默认变体，而不是原样复制

除非任务明确要求「抄原房间、抄原衣服，只换脸」，默认应：

- 背景换成**明显不同**、但简单干净的场景（素墙、普通房间皆可；不要抄参考视频的房间布局、门、门把手）。
- 服装与参考**同类但不同**：同是短袖或连衣裙，颜色或款式要换；合身，不要宽大直筒。
- 若参考视频把脸藏起来，成片也藏脸。
- 全程同一间房、同一套衣服、同一发型。
- 双手空（道具容易在运动中变形、消失或长出第二件东西时，宁可空手）。
- 身体落地、比例真实：人不能过小、家具不能过大；脚要踩在地面上，不能漂。

---

## 2. 所需输入

开始前只需要这些：

1. **角色定妆照**（必须）：一张高清静帧，同时锁定脸、发型、上身曲线和腿型。不要用参考视频里的某一帧当身份图。
2. **参考视频**（翻拍时必须）：用来取动作、节奏、镜头和时长。原声音轨可在成片时对齐使用（须已有使用权）。
3. **或：自编节拍卡**（原创、没有参考视频时）：自己决定服装、角度、运镜、动作和时长，但仍走白模静帧 → 角色静帧 → 人批准 → 再做视频。
4. **可选**：已批准的脸部特写裁切（从定妆照或已通过的角色静帧裁出，避免模型把定妆照的衣服一并抄来）。

不需要、也不应使用：别人的脸来换脸、空房间底板、未授权音乐、未经验证的「一步出片」捷径。

---

## 3. 步骤

顺序固定。前几步不消耗图像/视频额度的，先做完再生成。

### 步骤 0：读参考语言，写节拍卡（0 额度）

在写任何提示词、生成任何图之前，先做这两件事。

**A. 提取参考语言（翻拍时）**

用公开网页或社交检索即可，不要为此生成图或视频。写下三行：

1. **钩子原句**：参考视频片头 1–2 秒的字幕或口播，逐字抄录。
2. **可转述评论**：观众会重复或引用的那一句。
3. **和同类视频的差别**：一句话说明这条为什么特别。

这三行用来写钩子和成片文案，不要发明一套没人见过的片型。

**B. 写五步节拍卡**

1. **停住（约前 0.5 秒）**：借用已经有人看过的形式，同时放一个观众猜不到的点。破预期不能靠跳切、发型突变或停顿。
2. **留住（前 2 秒）**：抛出一个信息缺口（她在做什么？下一步会怎样？）。一眼能看懂：在哪儿、是谁、什么调性、该盯什么。答案留到结尾再兑。
3. **代入（中段）**：拍一段像真发生过的事，不要拍成「AI 能力展示」。节拍用「但是 / 因此」连接，不用「然后」流水账。
4. **看完（结尾）**：前面铺过的动作或问题必须做完、揭晓。例如最后看向镜头、笑出来、手放下。不要停在半空。
5. **转发**：写成一句别人能转述的文案，带一点惊讶或幽默。

原则：前一秒不要自我介绍「这是 AI 偶像」；惊喜来自故事，不来自技术事故。每一帧都要给新信息，没有新信息就剪掉。舞蹈翻拍仍跟原片动作和卡点，不要另加一段无关剧情把舞打断。

自拍或日常素材，提示词里可加入真实感：毛孔、细绒毛、环境光、轻微噪点、不磨皮。舞蹈翻拍只借用「皮肤 + 光线 + 不磨皮」，构图和动作仍按本方法。

**检查标准：** 节拍卡能回答「前 2 秒的问题是什么、答案在何时揭晓、那句可转述文案是什么」。写完再进入步骤 1。

---

### 步骤 1：分析参考，抽出关键姿势

**做什么：**

- 记下帧率、时长、是否有硬切、是否手持、有没有冻帧。
- 从原声音轨估计 BPM（若读数高于约 180，先按一半拍号理解）。
- 关键帧不要等间隔取。优先取动作转折和弹跳的峰/谷：第一帧、最后一帧、转身开始/结束、手抬到顶点、面向镜头的表情点。
- 原创视频则按节拍卡设计 2 个（必要时再补）关键姿势，同样要能看清身体朝向和手脚位置。

**检查标准：**

- 每张关键帧能单独看懂姿势。
- 相邻两张之间的动作是连续的，中间没有必须交代却没取到的大转折。
- 参考视频上的时间戳、水印不要带进后续生成（提示词里写明禁止）。

---

### 步骤 2：白模静帧，只取姿势

对每个关键姿势，用图像模型生成一张无脸白模，灰棚，姿势与参考关键帧（或节拍卡里的设计）一致。

**做什么：**

- 参考图只用「这一张姿势帧」，不要把角色定妆照或原舞者的脸当作白模的身份。
- 画幅、裁切、人物在画面中的高低位置必须与来源一致。来源是大腿中段裁切，就不要拉成全身、不要露出脚。
- 若整张左右镜像了，翻转回来。
- 若模型把「mannequin / 人体模型」一类词拦截，不要硬撞。改用「无脸、无五官的哑光白黏土人偶，灰棚」这种外形描述（见文末模板）。纯文字描述姿势也可以，不必非把「mannequin」写进提示词。
- 白模穿简单白T恤和白短裤即可，这是为了不当成成片服装。必须保留的道具，可以在白模上用形状或颜色占位；会变形的道具宁可先拿掉。

**检查标准：**

- 头是光滑卵形：无脸、无五官、无头发、无眼镜。
- 头、肩、肘、手、髋、膝、脚的朝向和位置与来源一致。
- 没有被拉远、没有被重新居中、没有镜像（除非你已修正）。
- 不要在这张图上评价「像不像角色」——它本来就不该像。

---

### 步骤 3：先做 2 张角色静帧（不要一次做完全部）

用图像模型，把白模「穿」成角色。一次只做 2 张，通常是开场和最能代表这段动作的一张。

**参考图怎么配（很重要）：**

- **角色定妆照**：身份和身材的主参考。建议再裁一张只含脸和头发的特写，以免模型把定妆照的衣服抄过来。
- **这一张的白模**：只负责姿势和裁切。
- **第一张角色静帧**（做第二张时）：作为房间、光线、服装的锁定参考，让两张是同一间房、同一套衣服。
- **不要**把「另一张不同姿势的角色全身照」当作姿势参考，姿势会串台。
- **不要**把参考视频的帧当作身份参考。

**提示词必须同时锁住：** 与定妆照一致的脸型/五官/发型；上身曲线；细长漫画腿；新的简单场景；同类但不同的合身服装；赤脚或按设计的鞋；双手空；真实皮肤、不磨皮。

第二张必须写清：换的只是姿势，脸和房间保持与第一张相同。

**检查标准（逐张看，建议放大）：**

- 把静帧脸和定妆照并排：脸型、眼距、鼻、下巴、嘴必须是同一个人，不能是「差不多好看的另一张脸」。
- 发型与定妆照一致（例如黑长直加刘海，就绝不能变成短发或编发，除非任务另定）。
- 上身有曲线，腿细长，腿相对上身够长；粗腿重做。
- 两只脚：从髋描到脚，一左一右，大脚趾在内侧，各 5 趾。侧后方或踮脚时，部分脚趾被挡住是正常遮挡，前提是能追到这只脚还在。
- 人与房间尺度真实，不漂在空中。
- 两张是同一面墙/同一间房、同一套衣服、同一机位高度。
- 手里没有莫名物体。

不要用图像模型做「只修皮肤」的整图重绘，脸会被重画。若需要皮肤质感，只用蒙版微纹理、不扭曲五官的后期，或在提示词里直接要求真实皮肤。

---

### 步骤 4：硬门——2 张静帧必须经人批准，才能做视频

把这 2 张静帧发给使用者（建议拼成一张对照图，方便并排看脸、身体、房间）。

**在得到明确批准之前：**

- 不要补其余关键帧。
- 不要调用图生视频。
- 不要用未批准的静帧去「先试一小段视频」。

批准之后，可从这 2 张再裁一份「脸 + 服装转面」小图，只作为后续关键帧的身份/服装参考，**永远不要当姿势参考**。

若被驳回：只重做失败项（例如只重做腿，或只重做脸），保留已经对的上身、脸或房间。不要整单推倒，除非身份整体都错了。

---

### 步骤 5：用已批准的静帧补其余关键帧（如需要）

方法与步骤 3 相同：同一张脸部裁切、这一张的白模、已批准的房间/服装参考。

每补一张都要检查：脸对已批准正脸 + 定妆照，房间对已批准的第一张，腿和脚按质检清单。有漂就重做这一张，不要带着错误关键帧去生成视频。

---

### 步骤 6：生成视频

**优先策略（按当前工具现实选择，原则可迁移）：**

1. **尽量少段、尽量长段。** 能一段覆盖就一段。分段越多，接缝处越容易跳、停、换脸。
2. **优先只给首帧的图生视频，以换取最高分辨率。** 有的工具在加入尾帧、中间关键帧或一组长参考图后，会把分辨率上限从 1080p 降到 720p 或 480p。若你的工具也是这样，默认只用已批准的首帧，用提示词把动作写完。
3. **必须分段时：** 在动作进行中相接，不要在静止造型上相接；下一段的首帧，必须是上一段**实际保留的最后一帧**（裁掉废尾之后的那一帧），不要用被丢弃的生成尾帧去接力。
4. **时长：生成 `ceil(T)` 秒，再剪掉多余的尾巴。** 需要 1.6 秒就生成 2 秒再剪到 1.6 秒。不要用加速、变速去把 2 秒压成 1.6 秒（动作会发赶，节拍会对不上）。
5. **一次只生成一段**，通过质检再做下一段。不要并行开很多段，既费额度也难对照。
6. **提示词要写：** 这一段的具体动作（不要只写「跟着跳舞」）；第一帧已经在动、开头不要摆住；BPM / 卡点；全程同一张脸、同一发型、同一房间、同一套衣服；细长漫画腿；脚在画面里且踩地（全身构图时尤其要写）；避免列表要针对这段真实风险写（例如「不要变成短发」「不要出现光斑墙」「不要往镜头外走」）。

横版参考就保持横版，竖版保持竖版，不要擅自改画幅。

**检查标准（每一段原始成片都要看）：**

- 首、中、尾帧的脸，分别和定妆照对比。脸型一变就整段作废，即使头发和腿是对的。转身、甩头、看镜头这些时刻要特别看。
- 头发中途不能变短、变卷、换色。
- 没有鬼影、多余肢体、融化的手、漂浮。
- 动作连续，没有突然跳切或微小停顿。
- 房间和衣服不换。
- 脚的质检见第 5 节。

失败就只重做这一段，或只换一段更稳的提示词再生成，不要重做已经批准的静帧。

---

### 步骤 7：装配成 30fps，对齐声音

图生视频常见输出是 24fps。成片按 30fps 交付。

**帧率转换（先插值，后裁尾）：**

- 用运动插值把 24fps 转到 30fps。推荐 ffmpeg `minterpolate`，模式 `mi_mode=mci`、`mc_mode=aobmc`（可加 `me_mode=bidir`、`vsbmc=1`）。
- 插值前可在片尾先克隆两三帧再插值，减轻结尾估算不足。
- **必须先插值、再按目标时长裁掉尾巴。** 不要先裁再插，也不要用「就近抽帧」把 24 映到 30（那样会卡顿）。
- 快手、快臂被插值抹出鬼影时：把这些帧换成对应的原始生成帧。可以接受极轻微的顿，也不要留下拖影。
- 多段相接只用硬切，**禁止交叉淡化**。交叉淡化会造成叠影（一个人淡成两个人）。

示例（按你的文件名替换）：

```bash
# 1) 24fps → 30fps 运动插值（先做这一步）
ffmpeg -i raw24.mp4 \
  -vf "tpad=stop_mode=clone:stop=3,minterpolate=fps=30:mi_mode=mci:mc_mode=aobmc:me_mode=bidir:vsbmc=1" \
  -c:v libx264 -crf 12 -preset medium -pix_fmt yuv420p mci30.mp4

# 2) 再裁到目标帧数 N（N = round(目标秒数 * 30)），不要变速
ffmpeg -i mci30.mp4 \
  -vf "select=lt(n\,N),setpts=N/30/TB,scale=1080:-2:flags=lanczos" \
  -frames:v N -r 30 -an trimmed.mp4
```

**声音：**

- 翻拍：用参考视频的原声，淡入淡出各约 0.3 秒，时长与画面对齐，不要改变播放速度。
- 原创、没有可用原声时：先听图生视频自带音轨。若出现人声样的杂音、歌词或怪声，弃用，改成极低的房间底噪。
- **不要添加未获授权的音乐。** 使用者若提供已有授权的曲子，再按节拍对齐。

**检查标准：** 时长与计划一致（或按质检需要略短，但要剪在动作干净处）；30fps；无连续冻帧；接缝不是交叉淡化；声音干净。

---

### 步骤 8：自检、交付、按反馈只改失败处

按第 5 节清单，自己先看完整片，再看首/中/尾和转身、手脚特写。不要只盯曝光。

交付时附上：成片规格（分辨率、帧率、时长）、一句可转述文案、以及诚实的已知瑕疵（例如某几帧为去鬼影而换回原帧，可能有极轻顿感）。

使用者指出问题后：只重做失败的那一段或那一张静帧。已经通过的白模、已批准静帧、已通过片段都保留。

---

## 4. 硬性禁止

这些路径已经验证会把脸、身体或连续性做坏，不要用，也不要当「先出一版再说」的捷径：

1. **换脸**：把定妆照的脸贴到参考视频或生成帧上（任何换脸模型、人脸融合都算）。
2. **抠图再贴到底板**：把人从画面里切出来，贴到空房间或场景底图上。人必须在图像模型里和房间一起生成。
3. **用图像模型「只改皮肤 / 只修脸」整图重绘**：它会重画脸。
4. **把参考视频的帧当作身份输入。**
5. **把另一张不同姿势的角色全身照当作姿势参考**（姿势会泄漏、串台）。
6. **跳过 2 张静帧的批准门**，直接出视频。
7. **交叉淡化接段。**
8. **用加速来压时长**，而不剪尾巴。
9. **添加未授权音乐**；或在无原声时，把带人声杂音的生成音轨直接当配乐。
10. **未经验证的新捷径**（一步超长出片、先换脸再修、先出低清再超分充数等）。要改流程，先小范围试，再用同一套质检打过，才能当成新默认。

---

## 5. 质检清单

每一张将进入视频的静帧、每一段原始视频、以及最终成片，都要过一遍。建议导出首、中、尾帧，和定妆照并排看。脸、头发、腿不要只看缩略图。

### 硬失败（一项不过就重做）

- **脸漂了**：和定妆照比，脸型、五官、年龄感不是同一个人。「好看但不是这个角色」也算失败。至少检查首帧、中间一帧、尾帧，以及任何转正、看镜头、近脸的瞬间。
- **发型变了**：变短、变卷、换色、刘海消失、中途变成另一头造型。
- **鬼影 / 拖影**：半透明第二个人、双重轮廓、手臂抹成带子。
- **动作跳变或微停**：接缝处骤然换姿势；或连续数帧几乎不动（冻住）。
- **多余肢体**：第三只手、多出来的腿、融化又长出的手指。
- **身体漂浮**：脚离地、人悬空、坐着却没有承重。
- **脚不合格**：每条腿都要从髋描到脚；必须能数出一只左脚和一只右脚；大脚趾在内侧；各 5 趾。缺脚、连体脚、两只都像左脚，都失败。
- **粗腿**：漫画腿角色出现明显粗壮的大腿或小腿。
- **尺度错误**：人过小、家具或道具过大，远近关系不像同一空间。
- **裸露或走光**：用改姿势或改角度重做，不要在画面上「画」出衣服。
- **手里出现会变形的道具**，或空手任务里长出了东西。

### 还要核对（但不把报告写成只谈曝光）

- 房间是否从头到尾是同一间，家具有没有漂移。
- 服装颜色和款式是否保持。
- 构图是否与设计一致（该露脚时脚在画里，该藏脸时没露脸）。
- 声音是否干净，有没有突然出现的人声或杂音。

---

## 6. 常见失败与修复

| 现象 | 常见原因 | 怎么修 |
|---|---|---|
| 成片脸不是这个角色 | 视频阶段只检查了腿和头发，没把首/中/尾脸和定妆照对比；或提示词只写「漂亮年轻女性」 | 重做该段视频；提示词写锁五官，不要写泛化的美貌；静帧阶段就淘汰不像的脸 |
| 静帧就不是这个脸 | 定妆照权重不够，或把参考舞者帧当了身份 | 加强定妆照 + 脸部特写；仍漂时，可先在同一房间用定妆造型出一张锁脸中间帧，再改服装。不要改用换脸 |
| 腿变粗 | 提示词把全身写成丰满，或抄了舞者的腿 | 明确写「上身有曲线，腿是细长漫画腿」；两张静帧都重做腿，上身和脸能保留就保留 |
| 上身被抽瘦 | 提示词里写了 slim / skinny 形容整个人 | 删掉全身 slim；上身按定妆照写曲线 |
| 白模或角色被拉成全身 | 模型喜欢把灰棚拍成全身照 | 扔掉重来，或按来源裁回原景别；提示词写死「不要拉远、不要露出脚」（若来源本来就裁在大腿） |
| 白模左右反了 | 模型镜像 | 翻转后再用 |
| 图像模型拦截白模提示词 | 「mannequin」等词触发策略 | 改用无脸白黏土人的外形描述，或纯文字写姿势，不使用被拦截的词 |
| 房间中途换了 | 各关键帧没有互锁房间；或一段视频过长且未锁场景 | 第二张起都把已批准的房间静帧当参考；提示词写死同一面墙/同一件家具 |
| 人太小、椅子/道具太大 | 透视和尺度没写清，模型按「房间展示」来构图 | 重做静帧；必要时去掉容易抢尺度的家具，改成更简单的地面或低机位 |
| 头发变成短发 | 甩头、转身时模型改了发型 | 提示词反复锁定发长；该段作废重来，不要靠后期接回长发 |
| 插值后手臂拖影 | 快速挥臂不适合运动补偿 | 只把拖影那几帧换回原始生成帧 |
| 成片卡顿 | 用了就近抽帧做 24→30，或先裁后插值 | 改用运动插值，且先插后裁 |
| 接缝处出现叠人 | 用了交叉淡化 | 改硬切；在动作进行中相接 |
| 动作发赶、节拍不准 | 用加速把长片段压到目标时长 | 改成生成更长再裁尾 |
| 尾巴走出画面或脚被裁掉 | 模型在段末推近或往前走 | 提示词禁止走出入画和推近（除非设计如此）；把出问题的尾巴剪掉，剪在脚仍在画内的那一帧 |
| 墙上出现原来没有的光斑、条纹 | 模型添加了「电影感」光线 | 提示词禁止额外光斑；该段重来 |
| 手里的东西变形、消失、变成另一件 | 小道具在视频模型里不稳定 | 改空手；必须有的道具要在提示词和静帧里形状锁死，失败就重做该段 |
| 自带音轨突然像人声 | 图生视频的原生音频不稳定 | 弃用，改房间底噪；不要靠它当配乐 |
| 冻在第一帧 | 提示词没写「第一帧已经在动」 | 补上，并写「不要开场摆住、不要慢动作」 |

---

### 补充教训：首帧背身或侧后方，转身后脸会被模型重新发明
只给首帧的图生视频里，首帧就是唯一的身份锚。如果首帧是背身、侧后方回头，或脸只露一小半，视频里人一转到正面，模型会自己编一张"网感"脸（脸变长、下巴变尖、脸颊变薄），只剩刘海还像。修法：首帧尽量用正脸或接近正脸、下颌和脸颊都看得到的已批准静帧；动作设计里少用"背身开场再转身"；仍要背身开场时，换成能附带定妆照脸部参考的模式（哪怕分辨率低一档），并在提示词里写死"转到正面必须是首帧同一张脸"。自编原创时最容易出这个问题，所以原创比翻拍更要先对脸。

## 7. 额度节省建议

图像和视频额度通常比检索、写节拍卡贵得多。省额度不是少做质检，而是不要把额度花在必然作废的步骤上。

1. **先写节拍卡和钩子原句，再生成。** 这两步是 0 额度，却决定这段要不要做、提示词写什么。
2. **先 2 张静帧，等人批准，再做其余关键帧和视频。** 最贵的步骤放在批准之后。被否决时只重做被指出的问题。
3. **能一段、尽量一段；必须分段时也要少段、长段。** 每一次图生视频调用都贵。不要为了「理论上更准」而切成很多 1 秒小段。
4. **若「只给首帧」才能出 1080p，就不要为了加尾帧而把整段降到 480p/720p。** 用提示词把动作写清楚，通常比低清双帧更划算。
5. **一次只跑一段视频，过检再跑下一段。** 并行五段、四段作废，是最常见的浪费。
6. **生成 `ceil(T)` 再裁尾，不要反复用更长时长「再试一次手感」。**
7. **不要用换脸、抠图、整图重绘修脸来「省一次重做」。** 这些会把身份做坏，最终还是要重做，额度花两次。
8. **反馈只改失败处。** 不要因为一段手臂拖影，就把已批准的静帧和已经通过的前半段全部重生。
9. **白模被策略拦截时，立刻改描述再试，不要用同一组违禁词连打多次。**
10. **质检自己先做完再交付。** 把脸漂的成片交出去，等于让使用者替你付了一次返工。

---

## 附录：可复用提示词模板

把花括号里的内容换成当前任务。角色名、发型、上身和腿的具体写法，一律按**角色定妆照**改，不要照抄示例里的外貌。

### A. 白模姿势（图像模型）

优先用下面这段外形描述。若你的模型允许「artist mannequin / ball joints」且不会拦截，也可以把材质句换成带球形关节的美术人偶，但姿势锁定条款保持不变。

```text
Replace the person in the reference image with a faceless matte off-white clay figure.
Keep the EXACT SAME CROP, camera, framing, stance, and arm/leg/head positions.
The body must stay at the same vertical position in the frame, not recentered, not zoomed out.
If the source is a mid-shot cropped at the mid-thighs, do NOT show feet and do NOT pull back to a full-body figure.
Do not reframe or mirror.
The head is a smooth featureless oval: no face, eyes, mouth, hair, glasses, or accessories.
Matte off-white clay material, simple solid form, no clothing logos.
The figure wears a simple opaque white crew-neck T-shirt and opaque white mid-thigh shorts.
This figure is for POSE only. Do not copy an exaggerated hip-to-waist ratio from the pose photo.
Do not copy the original clothing, neckline, hairstyle, timestamp, or identity.
Plain seamless medium-gray studio backdrop, soft studio light, faint floor contact shadow.
Photoreal 3D clay render. No text, watermark, logos, or numbers.
```

若「mannequin / 人体模型」一类词被拦截，不要改用更刺激的词反复重试；就用上面这段，或改为纯文字描述姿势（「一个无脸的白色黏土人，右臂举过头顶，身体四分之三背对镜头……灰棚」），不附原舞者的脸。

### B. 角色换装静帧（图像模型）

第一张：定妆照（+ 脸部特写）+ 该姿势白模。第二张再加入已通过的第一张，作为房间和服装锁定。

```text
Photoreal remake. The official character master still is the PRIMARY source for BOTH identity and body.

FACE AND HAIR must be her exact likeness from that master (and from the approved face crop if one is provided): the same face shape, the same eyes, the same nose, the same jaw, the same mouth, and the same {hair description, e.g. long straight black hair with bangs}. Do not generate a generic pretty face. Do not keep the pose-photo person's face, makeup, or hairstyle. Do not use any reference-video frame as an identity input.

BODY: upper body matches the master — a curvy, full figure with a fuller bust and a cinched narrow waist, natural feminine proportions. LEGS must be long, slim, manga-style legs: slender thighs, calves, and ankles, elongated relative to the torso. Do NOT draw thick or heavy legs. Do NOT describe or draw the whole body as skinny or straight-hipped. Do not copy the reference dancer's exaggerated hips, and do not copy the white figure's hip width.

The white clay figure is for POSE only (arm, torso, and head orientation). Keep that crop and framing; do not zoom out. If the source is cropped at mid-thighs, do not show feet. Change only the pose to match the white figure; keep the same face and the same room.

OUTFIT is similar in type to the dance but clearly different in color and/or style: {outfit, fitted, not loose}. Do not copy the reference outfit color. Do not use the official master outfit unless that was requested. The clothes are fitted and form-hugging.

BACKGROUND must be the SAME simple setting as the room-reference still: {scene, e.g. a plain warm off-white wall and light oak floor, no furniture clutter}. Same wall, floor, light direction, and camera. Generate her in that room in one image. Do not cut her out. Do not composite onto an empty scene plate. Do not invent a different layout, door, or furniture.

Barefoot. Nothing in her hands, no bag, no prop. She is grounded: feet planted, realistic scale in the room, not floating, not tiny in a huge set.
Fully clothed; a mild tight or cropped look is ok; no underwear or nudity. Natural real skin with visible pores, no beauty-filter, no plastic skin. No timestamp, numbers, text, or watermark.
```

第二张可在末尾追加一句：

```text
This is the same woman in the same room as the first approved still. Change only the pose to match the new white figure. Keep the exact same face, hair length, outfit, wall, floor, lighting, and camera height.
```

### C. 图生视频（优先：只给首帧）

把已批准的开场静帧作为唯一画面输入。按这一段实际动作改写 Motion 和 Avoid。

```text
Animate a continuous {9:16 / 16:9} shot of this same woman in this same room, starting from this first frame.
The first frame is already in motion — no pose hold at the start, no frozen still, no slow-motion.

Motion: {plain description of this span, e.g. she sways on the beat, turns from a 3/4 back view to face the camera, hip sway, then a hair flip with arms up, and ends with a head-tilt smile looking at the camera}. Living micro-motion the whole time, never a frozen still. Land accents on the beat at about {BPM} BPM (one beat ≈ {60/BPM}s).

Camera: {locked-off / slight handheld / as designed}. No unplanned pan, tilt, or zoom. She stays in frame; feet stay visible if this is a full-body shot; she does not walk toward the camera or out of frame.

Keep her exact face from the first frame and from the character master: the same face shape, eyes, nose, jaw, and mouth. Do not beautify her into a different person. Keep the same {hair}, the same curvy upper body and long slim manga-style legs, and the same outfit throughout. Hair length must not change, including after a turn or hair flip.

Background identical in every frame: {room lock}. Same furniture positions, same wall, no new window, no sunbeam stripes, no added decor. Do not change the room.

Photoreal, sharp in-focus face when visible, natural skin, no plastic skin, no beauty-filter drift, no timestamp, no text, no watermark. Fully clothed, no underwear. Barefoot, nothing in her hands, body grounded on the floor.

Avoid: a still opening frame; a pose hold on the first or last frame; a different face or a generic pretty face; hair becoming short or changing style; thick legs; extra limbs; ghosting; floating feet; leaving the frame; changing the room or outfit; {add the real risk of this span}.
```

若你的工具在加入尾帧后仍能保持目标分辨率，可以把首尾两张已批准关键帧一起输入，并加上一句：「在这两个姿势之间自然过渡，中间不要改脸、改发型、改房间。」若加入尾帧会被迫降到明显更低的分辨率，则不要加，改用上面的首帧方案。

---

## 附：给执行者的最短口令

1. 白模只借姿势，脸和身体只认角色定妆照。
2. 上身有曲线，腿是细长漫画腿；不要写全身 slim，也不要出粗腿。
3. 先 2 张角色静帧，等人批准，再生成视频。
4. 视频尽量少段、长段；能只给首帧换 1080p 就不要加尾帧降分辨率；多出来的时长剪尾巴，不要加速。
5. 24 转 30 用运动插值，先插后裁；接缝只硬切；拖影帧换回原帧。
6. 质检必须把首、中、尾的脸和定妆照对比；还要查头发、鬼影、跳变、多余肢体、漂浮和脚。
7. 禁止换脸、抠贴、跳过批准门、交叉淡化、未授权音乐。
8. 按反馈只改失败的那一张或那一段。
