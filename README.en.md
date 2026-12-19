<p align="center">
  <img src="assets/banner.gif" alt="H2O animated banner with golden reflections on the sea" width="720" />
</p>

# H2O Anime Voice Training

[简体中文](README.md) | **English**

> Japanese anime mix → Dialogue separation → Character selection → Speaker training → New lines → Listening review

An **anime voice training skill for AI agents** such as Codex, based on work with 48 characters. Use **Bandit V2** to separate speech, music and effects. Then use **Irodori-TTS v4.1 Anime** to learn one character’s voice. Compare a held-out recording with two synthesized clips to hear whether the voice holds up on a new line.

A character says 「先に行って」 and someone replies 「でも」. The music is gone. Is the first line ready for training? If the final 「て」 ends before the reply starts, cut in the gap. If the speakers overlap or the separator has moved 「て」 into the effects track, choose another take. **A clean dialogue stem can still contain several speakers.**

---

## Before you start

> [!IMPORTANT]
> 1. **Check permission to use the voice.** The [Anime model card](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime) inherits the [base model’s terms](https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small), which require explicit consent from the person whose voice you imitate. Check the scope of permission for source material, training, publication and weight distribution separately.
> 2. **This is a knowledge-only skill.** It provides decision criteria, example commands and troubleshooting guidance. The agent runs external tools in your environment. No trainer, model weights, anime footage or character recordings are included.
> 3. **Keep the original base model.** A `.speaker.safetensors` file contains only the speaker embedding. Record the base model revision and hash. You cannot identify the right pairing from the filename alone.
> 4. **Reserve an independent recording.** Use the same sentence to compare vocal identity and a new line to judge delivery. Mark work as unreviewed if nobody can listen to the audio.

---

## How it works

```mermaid
flowchart TD
    A["Authorized Japanese audio"] --> B["Pick a track and separate dialogue with Bandit V2"]
    B --> C["Split by speaker, remove duplicates and annotate delivery"]
    C --> D["Training clips"]
    C --> E["Held-out recording A"]
    D --> F["Freeze the Anime model and learn a speaker embedding"]
    F --> G["Synthesize the same line B and a new line C"]
    E --> H{"Listening review"}
    G --> H
    H -->|Other voices or music| C
    H -->|Pronunciation or delivery| G
    H -->|Try another checkpoint| F
    H -->|Pass| I["Dry takes, selected embedding and review notes"]
```

---

## Capabilities and outputs

The skill instructions and detailed guides are in Simplified Chinese. You can ask your agent to explain the steps in English.

| Workflow | What to check | Expected outputs when run |
| --- | --- | --- |
| [Dialogue separation](references/separation.md) | Japanese audio stream, center channel vs. stereo, seams, consonants and music | Candidate dialogue with source timecodes |
| [Clip selection](references/selection.md) | Overlap, repeated scenes, radio filtering and what the actor actually says | Per-character training clips, held-out audio and rejection notes |
| [Voice training](references/training.md) | Speaker Inversion with a frozen base, early vs. late checkpoints | Speaker embedding, base model identity and training settings |
| [Japanese delivery](references/direction.md) | Register, local kana corrections, pauses, emotion and timing | Editable lines, acting directions and candidate WAVs |
| [Listening review](references/review.md) | Compare the original, the same line and a new line | Selected dry takes, checkpoint choices and review notes |

---

## Three decisions that shape the result

1. **Which lines belong in training?** From a dozen clips, first identify repeated flashbacks, filtered speech and replies from other speakers. Cover the character’s everyday range before adding intense performances. A memorable shout tells you little about quiet conversation.
2. **Which checkpoint should you keep?** Keep the text, acting direction and seed fixed. Swap only the embedding. If the last checkpoint produces stiff delivery or repeated syllables, listen to an earlier checkpoint again with a different seed. Choose the version that works across lines.
3. **Why does a line sound wrong?** At a station, “We missed it again” might become 「はあ……また乗り遅れた。」. If it sounds cheerful, adjust the acting direction and the end of the phrase before changing the training set.

| Scene | Spoken `text` | Japanese acting `caption` |
| --- | --- | --- |
| Two friends miss a train again | はあ……また乗り遅れた。 | 小さくため息をつく。笑わず、語尾を低く落とす。 |
| A hint of surprise | あれ？ | 一瞬だけ戸惑い、語尾をほんの少し上げる。 |
| A terse warning through restrained anger | 動くな。 | 怒りをこらえ、低い声で短く言い切る。 |

---

## Practical limits

| Status | Evidence | What you can assess |
| --- | --- | --- |
| 🟢 **Ready to evaluate** | Clean solo lines, varied sentences, a holdout and a verified model pairing | Compare checkpoints and review each new line |
| 🟡 **Limited audition** | Few short clips, one emotional register or no independent holdout | Try the target phrase and document untested styles |
| 🔴 **Missing evidence** | Persistent overlap, damaged words, unknown base model or no listening access | Find better clips, recover the pairing or arrange a listening review before claiming success |

Song covers, music production and standalone translation fall outside this skill.

---

## Quick start

### 1. Install the skill

Run this from your project directory.

```bash
npx skills add Poseima/anime-voice-training --skill anime-voice-training
```

Alternatively, [download the ZIP](https://github.com/Poseima/anime-voice-training/archive/refs/heads/main.zip). Rename the folder containing `SKILL.md` to `anime-voice-training` and put it under your project’s `.agents/skills/` or your personal `~/.agents/skills/`. See [Codex Skills](https://developers.openai.com/codex/skills/).

### 2. Prepare the runtime

| Task | Dependencies | Check |
| --- | --- | --- |
| Discuss clip selection | This skill alone | No GPU required |
| Extract a track | [FFmpeg](https://ffmpeg.org/ffmpeg.html) and [ffprobe](https://ffmpeg.org/ffprobe.html) | Stream index, channels and timing |
| Separate stems | [Bandit V2](https://github.com/kwatcharasupat/bandit-v2) and [bandit-infer](https://github.com/openmirlab/bandit-infer) | Use 48 kHz audio with `v2-multi` |
| Train and synthesize | [Irodori-TTS v4 code](https://github.com/Aratako/Irodori-TTS/tree/v4) and the [v4.1 Anime base](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime/tree/main) | Pin versions and run a small test first |

The original Windows workflow used NVIDIA CUDA, BF16 and a custom trainer. The guide distinguishes those settings from upstream defaults. The public commands have been checked against the upstream interfaces. A full run in a fresh environment is still unverified.

### 3. Give your agent a task

**Example A · Select clips before training**

```text
Use $anime-voice-training on episode01.mkv. I have permission to use the material
and the actor has consented. Find the Japanese track and separate one scene
with music and two speakers. List usable segments for Haruka, the station
attendant, and explain rejected clips. Stop before training.
```

**Example B · Train and choose a checkpoint**

```text
Use $anime-voice-training to learn Haruka’s everyday voice from the authorized clips.
Exclude distorted public announcements. Hold out an independent recording.
Compare early and late checkpoints on the same line and a new line.
Give me audition clips and identify the exact base model and embedding.
```

**Example C · Direct one new line**

```text
Use $anime-voice-training and the verified model pair. Haruka and a friend just
missed a train. Have her say “We missed it again” in brief, natural Japanese.
She sounds resigned, with no hint of laughter. Avoid speeding up the recording.
Listen to the takes and keep one dry WAV, the script, direction and seed.
```

---

## Repository layout and guides

```text
anime-voice-training/
├── README.md                  # Simplified Chinese README
├── README.en.md               # English README
├── assets/banner.gif          # H2O animated banner
├── SKILL.md                   # Agent entry point
├── agents/openai.yaml         # Skill metadata
├── references/
│   ├── separation.md          # Dialogue separation
│   ├── selection.md           # Selection and annotation
│   ├── training.md            # Training and checkpoint management
│   ├── direction.md           # Japanese performance and inference
│   └── review.md              # Listening and troubleshooting
└── LICENSE
```

- [Skill entry point](SKILL.md) · [Training settings](references/training.md) · [Listening checklist](references/review.md)
- Related project [H2O Video Decompose](https://github.com/Poseima/h2o-video-decompose)

## License and contributions

The original documentation and configuration use the [MIT License](LICENSE). The [original H2O banner](https://github.com/Poseima/h2o-video-decompose/blob/main/assets/banner.gif) comes from H2O Video Decompose. The banner, third-party tools, model weights and source media retain their original terms.

When opening an issue, include your device, versions, a short original line and what changed between takes. Keep personal recordings, training material, speaker embeddings and logs containing private paths on your machine.
