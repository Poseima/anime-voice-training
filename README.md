# 日漫配音训练 · Anime Voice Training

给 AI 助手使用的中文知识型 Skill。从已获授权的日语动画混音中挑出属于一个角色的对白，用 **Bandit V2** 分离人声，用 **Irodori-TTS v4.1 Anime** 学习声线，再让角色说自然的新台词。

> 角色说完「先に行って」后，另一个人接了一声「でも」。分离后的对白听起来很干净。这句能训练吗？

先听清「て」在哪里结束。如果两人之间留有空隙，就在空隙裁开，保留完整的第一句。如果两人同时开口，或者「て」已经跑进音效轨，就换一条。这个判断比再多训练几百步更有用。

这套方法来自一次 48 个角色的训练实践。文档保留了可迁移的做法，也区分了自写训练器和上游公开工具。**仓库只含知识与配置说明**，不内置运行脚本、模型、原片、音频或训练数据。

## 快速开始

1. 下载或克隆仓库。解压 GitHub 自动生成的压缩包时，把含 `SKILL.md` 的那一层文件夹命名为 `anime-voice-training`。
2. 在 Codex 中任选一个安装位置。当前项目用 `.agents/skills/anime-voice-training/`，个人通用用 `~/.agents/skills/anime-voice-training/`。Windows 的 `~` 指用户主目录。确认没有多套一层目录。参见 [Codex Skills 文档](https://developers.openai.com/codex/skills/)。
3. 在对应项目中输入 `$anime-voice-training`，按需提供本机素材位置、角色与预期结果。若尚未识别，重启 Codex 再查看技能列表。也可直接阅读 [SKILL.md](SKILL.md) 和下方指南。

**只想试试判断逻辑**　无需安装音频模型，复制下面这段请求即可。

> $anime-voice-training 我想训练一个说话平静的站台值班员。现有 12 句，其中 3 句是上集回顾，2 句带广播失真，另有一句末尾有人接话。请给出筛选顺序和缺失的证据，先别运行训练。

**已经有素材或声线**　按目标选一条请求，把示例中的信息换成实际情况。

> $anime-voice-training 这批素材和声线训练已经获授权，包括声优本人同意。请检查本地片源的日语音轨，先拿一场有音乐、两个人轮流说话的戏试分离。给我能保留的时间段和舍弃理由。

> $anime-voice-training 用我指定的角色声线和配套底模说“唉，又错过了”。对同伴说，失望又无奈，别带笑。日语要短，留点叹气的感觉。逐版听过后给我一条干声，写明选择依据。

## 按问题查阅

| 你想解决的问题 | 对应指南 |
| --- | --- |
| 片源有多条音轨，怎么分离配乐和音效？ | [01　选音轨、分离对白、检查接缝](references/separation.md) |
| 片段够多，如何避免学进别人的声音？ | [02　辨人、切句、日语标注与留出对照](references/selection.md) |
| 怎么用少量材料训练，何时该停止？ | [03　编码清单、训练声线、对照参数](references/training.md) |
| 语气像朗读、人名念错、台词太长怎么办？ | [04　日语改词、表演提示、时长和种子](references/direction.md) |
| 原句像，新句不像，该改哪里？ | [05　原声、同句、新句的对比试听与返修](references/review.md) |

## 运行需要什么

阅读和选样讨论无需 GPU。实际执行时，助手需要能读写用户指定的工作目录并调用对应工具。试听还需要能够读取音频的助手或人工听审者。

| 用途 | 外部依赖 |
| --- | --- |
| 查看音轨、无损提取 | [FFmpeg](https://ffmpeg.org/ffmpeg.html) 与 [ffprobe](https://ffmpeg.org/ffprobe.html) |
| 分离对白、配乐、音效 | [Bandit V2](https://github.com/kwatcharasupat/bandit-v2) 和 [bandit-infer](https://github.com/openmirlab/bandit-infer) 的 `v2-multi` |
| 学习与生成声线 | [Irodori-TTS v4](https://github.com/Aratako/Irodori-TTS/tree/v4) 代码、[v4.1 Anime](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime) 原精度底模及其依赖 |

既有训练环境为 Windows、NVIDIA CUDA、BF16。公开命令已对照上游接口整理，尚未在全新环境完成全流程训练验证。其他设备先检查依赖支持情况。训练得到的 `.speaker.safetensors` 必须配回原底模。

## 授权与贡献

本仓库原创内容采用 [MIT 许可](LICENSE)。第三方代码、权重和音视频素材各自适用其原有条款。[Anime 模型卡](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime) 沿用[基础模型的使用条件](https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small)，其中明确要求模仿具体个人的声音前取得本人同意。分别确认片源使用、声音训练、成品发布及权重再分发的许可范围。

欢迎提交不含私人素材的复现记录。请写明设备、版本、最短原创例句、听到的问题、改动前后差异。请勿在 Issue 或提交中附原片、个人录音、角色向量、访问令牌或带私人路径的日志。
