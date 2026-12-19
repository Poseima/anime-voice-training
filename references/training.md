# 用 Irodori-TTS v4.1 Anime 训练一个角色

**最终产物是一份角色声线向量文件**（`*.speaker.safetensors`）。Speaker Inversion 冻结语音生成底模，只更新一小组代表说话人的向量。推理时仍然需要训练所用的那份底模。一个训练任务只学习一组向量，混进另一人就会连同对方的特征一起学。

本页区分公开工具的调用方法和曾经跑过的自写训练器。下列命令是按上游 v4 接口整理的示例，需由助手在实际机器上检查路径、版本和资源后执行。未在全新环境完整复跑这些公开命令。

## 1　锁定代码与底模

| 项目 | 选择和核对 |
| --- | --- |
| 代码 | [Irodori-TTS 的 v4 标签](https://github.com/Aratako/Irodori-TTS/tree/v4)，记录实际提交。不要用只支持 v5 的主分支加载 v4.1 |
| 底模 | [phasefield-audio/Irodori-TTS-v4.1-Anime](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime/tree/main) 根目录的 `model.safetensors`，记录修订号与 SHA-256。不要错拿普通 Small、量化子目录或角色向量 |
| 训练配置 | [train_v4_small_speaker_inversion.yaml](https://github.com/Aratako/Irodori-TTS/blob/v4/configs/train_v4_small_speaker_inversion.yaml)，确认 `speaker_inversion_enabled` 开启。文件名里的 Small 指配置架构，实际底模要明确指向 Anime |
| 音频和文本 | 沿用 v4 的 `Aratako/Semantic-DACVAE-Japanese-32dim` 编解码器、日语文本组件和配置。提前检查模型缓存、解码依赖和可用空间。底模文件齐全不代表辅助模型齐全 |

在单独的工具目录准备环境。下面假设 NVIDIA 设备支持 BF16，驱动与上游 cu128 依赖相容。先核对 [v4 安装说明](https://github.com/Aratako/Irodori-TTS/blob/v4/README.md#installation) 和本机 Torch。未验证的平台只说明已确认的能力。遇到显存竞争，先停止自己的并行队列或改串行，保留用户其他进程。

```text
git clone --branch v4 --single-branch https://github.com/Aratako/Irodori-TTS.git
cd Irodori-TTS
uv sync --extra cu128
uv run --no-sync python prepare_manifest.py --help
uv run --no-sync python train.py --help
uv run --no-sync python infer.py --help
```

以下命令均在这个 v4 目录运行。假设同级的私人目录 `../voice-work/` 中，`base/model.safetensors` 是 Anime 底模，`haruka/` 是角色遥的工作区。使用新任务目录，避免覆盖已有编码、训练日志或权重。命令行按主机的路径与引号规则适配。

### 只有别人留下的声线文件怎么办

先保留原件并算 SHA-256。用 [safetensors 的只读接口](https://huggingface.co/docs/safetensors/en/index)在 CPU 上 `safe_open`，查看 `metadata()`、`keys()` 和 `get_slice("speaker_embedding").get_shape()`。本机样例的 `speaker_embedding` 形状为 `[16, 768]`。这只能核对结构，不能证明说话人身份或使用了哪个底模。

[上游保存逻辑](https://github.com/Aratako/Irodori-TTS/blob/v4/irodori_tts/speaker_inversion.py) 写入空元数据。按文件哈希查找相邻的训练记录、推理记录和配置快照，核对 `--init-checkpoint` 指向的模型与实际哈希。没有可靠记录时向提供者索取底模仓库、修订号、文件哈希和角色映射。能成功加载也不代表配对正确。无法确认时，把该文件单独标为「配对未知」，不要用它续训或声称复现。若已获授权且有原始干净素材，可独立另训。

## 2　把工作清单变成训练清单

[选样记录](selection.md)包含时间码、筛选理由和拆分标志。只导出属于 `haruka` 且 `split=train` 的记录。每条占 UTF-8 JSONL 的一行。下例中 `audio` 要能从运行目录直接打开，用绝对路径也可以。不要把私人路径提交到公开仓库。

```json
{"audio":"../voice-work/clips/haruka/001.wav","text":"まだ、間に合うよ。","caption":"焦る友人を安心させる。少し息を整えて、語尾を柔らかく下げる。"}
```

保存为 `../voice-work/haruka/train.jsonl`。先用一两条记录在临时目录验证解码与编码，再换完整训练集和新目录。以下调用利用 [prepare_manifest.py](https://github.com/Aratako/Irodori-TTS/blob/v4/prepare_manifest.py) 的本地 JSON 数据入口，无需上传数据集。

```text
uv run --no-sync python prepare_manifest.py --dataset json --data-files train=../voice-work/haruka/train.jsonl --split train --audio-column audio --text-column text --caption-column caption --latent-dir ../voice-work/haruka/latents --output-manifest ../voice-work/haruka/manifest.jsonl
```

检查写入数、跳过数和原因。`manifest.jsonl` 还要包含可解析的 `latent_path` 和实际 `num_frames`。路径相对清单目录，移动时保持对应关系。Windows 下输出清单与向量缓存放在同一盘符。不要手写帧数，也不要把未经编码的 WAV 清单直接传给训练器。

若解码失败，先查路径、音频实际格式、FFmpeg 与 TorchCodec 依赖。若只在长句失败，核对编码帧数和配置的 `max_latent_steps`，回到自然停顿重新切句并同步文本。不要只截音频保留整段字幕。

## 3　训练、保存和比较

先小规模试跑。下面演示**检查流程**的短运行，适用于至少有两条合格训练句的示例。数字只用于尽快验证能否更新、保存、重新载入和发声。正式跑前换输出目录，根据显存、语料和试听决定步数。

```text
uv run --no-sync python train.py --config configs/train_v4_small_speaker_inversion.yaml --manifest ../voice-work/haruka/manifest.jsonl --init-checkpoint ../voice-work/base/model.safetensors --output-dir ../voice-work/haruka/smoke --batch-size 2 --max-steps 10 --save-every 5 --log-every 1
```

- 查看启动日志中的有效配置、载入权重和可训练参数。应只训练说话人向量。出现模型维度不合、关键参数缺失、损失非有限或根本没有有效批次时，先修正再跑。
- 读回 `checkpoint_final.speaker.safetensors`。若同一句不能产生可解码且非静音的 WAV，先定位配置和资源问题。试跑只有几步，不能据此判定角色相似度。
- 正式训练把输出写到示例中的 `../voice-work/haruka/run01`。去掉短测试的步数和日志覆盖，按下一节决定训练预算，显式设好 `--batch-size`、`--max-steps`、`--save-every`。至少留一个早期权重和末期权重，记录每个文件实际对应的步数。
- 若训练器接口相同，改同一变量做对比。样本太少时，把同几句话重复更多遍可能只让训练句更像。先看[新句表现](review.md)，再判断是否值得继续。
- 如需从已有声线继续，核对相同底模、角色和向量结构，按[上游说明](https://github.com/Aratako/Irodori-TTS/blob/v4/README.md#4-speaker-inversion)使用 `--speaker-inversion-init-embedding` 和新目录。这只初始化声线，不恢复优化器与步数。不要将声线文件交给全量训练的 `--resume`。

## 4　为什么本机用了更少的步数

本机曾用同一技术路线批量训练 48 个角色。下表是一次实施记录，训练完成数量不代表全部通过听审。自写训练器没有随 Skill 发布。

| 项目 | 上游 v4 配置或入口默认值 | 本机自写训练器的做法 |
| --- | --- | --- |
| 训练对象 | 16 个声线向量 | 同为 16 个，底模冻结 |
| 初始化 | 未指定现成向量时随机初始化，标准差 0.02 | 每句保留首个说话人向量，其余池化为 15 个，跨训练句取均值作初值 |
| 编码响度参数 | `prepare_manifest.py` 默认 −16 dB | 编码时设为 −19 dB |
| 优化器、学习率 | AdamW，0.01 | AdamW，0.004，梯度范数上限 1 |
| 每批样本 | 16 | 少于 14 秒取 2 条，否则取 3 条，最多取实际句数 |
| 步数 | 上限 3000，每 250 步保存 | 训练音频少于 14 秒、14 到不足 28 秒、至少 28 秒时，分别试 250、350、500 步 |
| 对照 | 默认不自动留验证集 | 训练前手工留出原声，保存第 100 步、达到的第 250 步和末版 |

**两个数字不能直接互换。** 初始化、学习率、批量和样本数都变了。以单卡、无梯度累积、完整批次为例，10 句素材、每批 2 句、250 步，平均每句约被抽到 50 次。换了语料或批量就要重新估算。先用上游参数建立能复听的基线，再按单变量试验改动。别指望把上限改成 250 就能复现旧训练器。

### 只有六句训练素材时的试验设计

假设另有一条独立的留出原声，六句均已去重且语气接近日常对白。目标只是一条简短的试音。下面是**建议的试验预算**，未作为公开训练器的质量保证。

1. 使用上游训练配置，先保持默认初始化与学习率。用正式输出目录替换 `smoke`，把前面训练命令的末尾参数替换为 `--batch-size 2 --max-steps 150 --save-every 50 --log-every 10`。单卡、无累积时，每句平均约被抽到 50 次。
2. 比较第 50、100 步与末版。固定两个试句、同一套推理设置和种子。若第 100 步发音清楚、末版反而重复尾音，再换种子交叉听一遍。差异稳定就保留第 100 步。若三版都已经自然，选跨句表现稳定的一版即可停止。
3. 若三版都不像，先抽查样本身份和底模。若同句越来越像而新句更差，先补不同句型。只有在新句也持续改善、仍缺一点相似度时，才考虑延长预算，并保留本轮结果作对照。

若片段混入别人的声音，回到清单剔除并重新编码。干净对照实验应从未受污染的底模重新开始。改动样本后，保留旧清单和权重，另建版本目录。

## 5　每个角色保留什么

记录角色与时期、授权范围、样本清单版本、有效句数和秒数、独立留出样本、代码提交、底模修订与哈希、训练配置、实际步数、声线文件与哈希、试听选择和遗留问题。使用[自然推理](direction.md)中的相同基线为不同权重生成对照。挑中的试听若来自早期权重，交付记录必须指向它。
