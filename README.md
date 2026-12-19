<p align="center">
  <img src="assets/banner.gif" alt="H2O 海面与金色波光动态横幅" width="720" />
</p>

# H2O Anime Voice Training

**简体中文** | [English](README.en.md)

> 日语动画原片 → 分离对白 → 按角色选样 → 训练声线 → 日语新台词 → 对照试听

面向 Codex 等 AI Agent 的**日漫配音训练 Skill**。从一次 48 个角色的训练实践中整理而来，用 **Bandit V2** 拆出对白、配乐和音效，再用 **Irodori-TTS v4.1 Anime** 学习单个角色的声线。最后把原声、同句合成和新台词放在一起听，判断角色换了一句话之后，音色和表演是否依然自然。

例如，角色说完「先に行って」，另一个人接了一声「でも」。音乐已经分干净了，这句能训练吗？如果「て」的尾音和「でも」之间留有空隙，就在空隙里切开。如果两人同时开口，或「て」已经被分到音效轨，就换一条。**分离出对白，仍然需要逐句辨认角色。**

---

## 使用前必读（强烈建议）

> [!IMPORTANT]
> 1. **先核对声音授权。** [Anime 模型卡](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime) 沿用[基础模型条款](https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small)，模仿具体个人的声音需要本人明确同意。分别确认片源使用、训练、成品发布和权重再分发的范围。
> 2. **这是纯知识型 Skill。** 仓库提供判断方法、上游命令示例和排错指南。运行时由 Agent 根据本机环境调用工具。仓库不附训练程序、模型权重、动画原片或角色录音。
> 3. **一组声线配一份底模。** 训练得到的 `.speaker.safetensors` 只保存声线向量。请保留训练时所用底模的版本和哈希，单看文件名无法确定配对。
> 4. **给试听留一条独立原声。** 同句复现用来听音色，新句用来听自然度。没有条件听音时，应明确标记为未听审。

---

## 工作原理

```mermaid
flowchart TD
    A["已授权的日语动画"] --> B["选音轨 · Bandit V2 分离对白"]
    B --> C["按角色切句、去重、标注读音和语气"]
    C --> D["训练集"]
    C --> E["留出原声 A"]
    D --> F["冻结 Anime 底模，学习角色声线"]
    F --> G["生成同句 B 和新台词 C"]
    E --> H{"对照试听"}
    G --> H
    H -->|串音或配乐残留| C
    H -->|误读或情绪偏差| G
    H -->|换训练阶段| F
    H -->|通过| I["逐句干声、选用权重与试听记录"]
```

---

## 核心能力与交付物

| 工作流 | 关键判断 | 执行后可得到 |
| --- | --- | --- |
| [分离对白](references/separation.md) | 核对日语流、中置与立体声，检查分块接缝、齿音和残留旋律 | 带来源和时间码的候选对白 |
| [选样和标注](references/selection.md) | 排除抢话、回顾重播和广播失真，按实际发音标注日语 | 每个角色独立的训练集、留出原声与剔除理由 |
| [训练声线](references/training.md) | 用 Speaker Inversion 冻结底模，对比早期和末期权重 | 角色声线文件、底模记录和训练参数 |
| [自然推理](references/direction.md) | 按关系定敬语，局部用假名纠音，控制停顿、语气与时长 | 可编辑的日语台词、表演提示和候选 WAV |
| [试听与返修](references/review.md) | 对照原声、同句、新句，判断该改台词、换权重还是重新选样 | 逐句干声、采用版本和听审记录 |

---

## 影响配音质量的三个决定

1. **哪几句值得学？** 收到 12 句素材，先找回顾里的重复录音、电话音和其他人的接话。保留日常音区和自然收尾，再补目标情绪。喊声再有辨识度，也很难据此判断平静说话的音色。
2. **用哪一次保存的权重？** 固定台词、表演提示和种子，只替换早期与末期权重。末版若把新句念得僵硬、重复尾音，就换一个种子复听早期版本。保留表现稳定的那一版。
3. **一句话为什么听起来不对？** 「唉，又错过了」放在站台上，可以说「はあ……また乗り遅れた。」。如果角色听起来很开心，先改说话动作和句尾，再考虑训练问题。

| 场景 | 实际朗读的 `text` | 日语表演提示 `caption` |
| --- | --- | --- |
| 无奈地对同伴说又没赶上车 | はあ……また乗り遅れた。 | 小さくため息をつく。笑わず、語尾を低く落とす。 |
| 只略微惊讶 | あれ？ | 一瞬だけ戸惑い、語尾をほんの少し上げる。 |
| 压着火说「别动」 | 動くな。 | 怒りをこらえ、低い声で短く言い切る。 |

---

## 能力边界

| 状态 | 素材或任务 | 可以怎样使用 |
| --- | --- | --- |
| 🟢 **适合训练和评估** | 有可辨认的单人对白、不同句型和独立对照，模型配对清楚 | 比较不同阶段和新台词，逐句验收 |
| 🟡 **限场景试音** | 仅有少数短句、情绪单一，或缺少独立留出句 | 可试目标短句，标明哪些音区和情绪尚未验证 |
| 🔴 **需要补条件** | 全程叠话、词尾破损、底模未知或暂时无法听音 | 分别补样、追溯底模或安排听审。不能据此宣称成品通过 |

歌曲翻唱、配乐创作和纯翻译不在本 Skill 的工作范围内。

---

## 快速开始

### 1. 安装 Skill

在项目目录运行以下命令。

```bash
npx skills add Poseima/anime-voice-training --skill anime-voice-training
```

也可以下载 [ZIP](https://github.com/Poseima/anime-voice-training/archive/refs/heads/main.zip)，把含 `SKILL.md` 的文件夹重命名为 `anime-voice-training`，放入项目的 `.agents/skills/` 或个人的 `~/.agents/skills/`。详见 [Codex Skills 文档](https://developers.openai.com/codex/skills/)。

### 2. 准备运行依赖

| 环节 | 组件 | 验证重点 |
| --- | --- | --- |
| 仅咨询、判断选样方法 | 阅读本 Skill 即可 | 无需 GPU |
| 音轨提取 | [FFmpeg](https://ffmpeg.org/ffmpeg.html) 与 [ffprobe](https://ffmpeg.org/ffprobe.html) | 流索引、声道布局与时间偏移 |
| 三轨分离 | [Bandit V2](https://github.com/kwatcharasupat/bandit-v2) 与 [bandit-infer](https://github.com/openmirlab/bandit-infer) | `v2-multi` 使用 48 kHz 输入 |
| 训练和推理 | [Irodori-TTS v4 代码](https://github.com/Aratako/Irodori-TTS/tree/v4) 与 [v4.1 Anime 底模](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime/tree/main) | 固定版本、核对底模，先小规模试跑 |

既有训练使用 Windows、NVIDIA CUDA、BF16 和自写训练器。指南区分了本机实践与上游默认参数。公开命令已核对接口，尚未在全新环境完成从分离到推理的全流程验证。

### 3. 把任务交给 Agent

**示例 A · 先试分离与选样**

```text
使用 $anime-voice-training 处理已获授权的 episode01.mkv，声优本人已同意。
先检查日语音轨，再试分离一场有配乐、两人轮流说话的戏。
列出值班员遥能保留的时间段和剔除理由，暂时不要训练。
```

**示例 B · 训练声线并挑选权重**

```text
使用 $anime-voice-training 训练已获授权的遥的日常声线。
排除广播失真的片段，另留一条独立原声。用同一句和新句比较早期与末期权重。
给我可试听的候选，并注明采用哪份底模和角色文件。
```

**示例 C · 给已有声线补一句**

```text
使用 $anime-voice-training 和已配对的声线，让遥在站台上对同伴说“唉，又错过了”。
日语简短，失望又无奈，别带笑。先自然说，不要后期加速。
复听后选一条干声，保留日语稿、表演提示和种子。
```

---

## 仓库结构与文档

```text
anime-voice-training/
├── README.md                  # 中文说明
├── README.en.md               # English README
├── assets/banner.gif          # H2O 动态横幅
├── SKILL.md                   # Agent 入口
├── agents/openai.yaml         # 技能展示信息
├── references/
│   ├── separation.md          # 分离对白
│   ├── selection.md           # 筛选与标注
│   ├── training.md            # 训练与版本管理
│   ├── direction.md           # 日语表演与推理
│   └── review.md              # 对照试听与返修
└── LICENSE
```

- [Skill 主入口](SKILL.md) · [训练步骤与参数对照](references/training.md) · [试听排错表](references/review.md)
- 同系列项目 [H2O Video Decompose](https://github.com/Poseima/h2o-video-decompose)

## 许可与贡献

本项目原创文档与配置采用 [MIT 许可](LICENSE)。顶部动图沿用 [H2O Video Decompose 的原始横幅](https://github.com/Poseima/h2o-video-decompose/blob/main/assets/banner.gif)。横幅、第三方工具、权重及音视频素材各自适用原有授权。

欢迎在 Issue 中分享设备、版本、原创例句和改动前后的听感差异。请保留个人录音、训练素材、角色权重及带私人路径的日志在本地。
