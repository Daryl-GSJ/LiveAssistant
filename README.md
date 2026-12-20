<div align="center">

# 🎥 Live Assistant: Learning Whether, When, and Whom to

### Assist in Real-World Live Social Streams

**ICLR 2027 · Accepted**

*Learning **when to stay silent**, **what to remember**, and **whom to speak to** in a live social environment.*

<p>
  <a href="https://arxiv.org/abs/2609.27303"><img src="https://img.shields.io/badge/Paper-arXiv%3A2609.27303-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="Paper on arXiv"></a>
  <a href="https://daryl-gsj.github.io/LiveAssistant/"><img src="https://img.shields.io/badge/Project-Page-4c8bf5?style=flat-square&logo=googlechrome&logoColor=white" alt="Project Page"></a>
  <a href="https://huggingface.co/collections/Yah-daryl/live-assistant"><img src="https://img.shields.io/badge/Hugging_Face-Collection-ffd21e?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face Collection"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-4f9d75?style=flat-square" alt="License"></a>
</p>

<p>
  <b>Shujian Gao</b><sup>1,2,3</sup>&nbsp;&nbsp; Jiamei Yan<sup>2</sup>&nbsp;&nbsp; Yuchen Yang<sup>2</sup>&nbsp;&nbsp;
  Penghao Zhou<sup>2,†</sup>&nbsp;&nbsp; Qinglei Wang<sup>2,†</sup>&nbsp;&nbsp; Tiehan Fan<sup>2</sup><br>
  Yuan Wang<sup>4</sup>&nbsp;&nbsp; Zuxuan Wu<sup>1,3,*</sup>&nbsp;&nbsp; Yu-Gang Jiang<sup>1,*</sup>
</p>

<sub><sup>1</sup> Fudan University &nbsp; <sup>2</sup> ByteDance TikTok &nbsp; <sup>3</sup> Shanghai Innovation Institution &nbsp; <sup>4</sup> Zhejiang University</sub><br>
<sub><sup>*</sup> Corresponding author &nbsp;·&nbsp; <sup>†</sup> Project lead</sub>

[**Project Page**](https://daryl-gsj.github.io/LiveAssistant/) · [**中文**](./README_zh.md)

</div>

---

## LiveAssistant at a glance

<div align="center">
  <img src="./docs/static/images/figure2_problem.png" alt="LiveAssistant problem setup" width="100%">
  <br><sub><b>From query-driven answers to proactive decision trajectories.</b> LiveAssistant decides whether to act, when to act, whom to address, and what to say.</sub>
</div>

### Beyond livestreams

Like OpenAI’s [Skydive](https://openai.com/index/meet-skydive/), which watches the screen as it acts, Live Assistant reasons over streaming inputs in real time. It combines selective memory of earlier events with live audience reactions to infer unspoken needs and decide whether, when, and whom to help. An embodied assistant could remember where a teammate left a screwdriver, notice them looking for it, and offer to hand it back.

## Live qualitative cases

<div align="center">
  <h3>Singing · key event</h3>
  <img src="./docs/static/images/gif3.gif" alt="Singing case" width="88%">
  <br><sub>Recognize the moment worth speaking up and emit a grounded key-event response.</sub>

  <h3>Cooking · deliberate silence</h3>
  <img src="./docs/static/images/gif1.gif" alt="Cooking case" width="88%">
  <br><sub>Continue observing when the stream does not yet need an outward response.</sub>

  <h3>Education · context tracking</h3>
  <img src="./docs/static/images/gif2.gif" alt="Education case" width="88%">
  <br><sub>Accumulate causal context across a fast-moving explanation before acting.</sub>
</div>

> The demos are **continuous trajectories**, not isolated video questions. At every incoming chunk, the model can observe, preserve a clue in memory, or produce a role-aware response.

## 10-minute benchmark trajectory

<div align="center">
  <img src="./docs/static/images/selective_decision_trajectory.png" alt="Ten-minute benchmark case with 60 ten-second chunks" width="100%">
  <br><sub><b>One complete stream, 60 causal decisions.</b> The trajectory contains 19 benchmark emits and 41 no-emits, with worked examples of host assistance, viewer assistance, and deliberate restraint.</sub>
</div>

This overview makes the benchmark unit concrete: Live Assistant is evaluated over the **whole decision trajectory**, not only the chunks where a response happens.

---

## TL;DR

Most streaming video models assume their job is to **keep talking**: narrate every chunk or answer every explicit query. **LiveAssistant** challenges that assumption by treating livestream understanding as **selective participation in a shared social environment**.

| Decision at each livestream chunk | State |
|:--|:--:|
| Keep watching without disturbing the stream | `<obs>` |
| Preserve a private clue for future decisions | `<mem>` |
| Speak to a viewer, host, or moderator with a concrete task | `<ans>` |

### Why it is different

- **A new problem, not another score.** Causal, mixed-initiative reasoning over heterogeneous, long-horizon, multi-party signals.
- **“Whom to speak to” is first-class.** Viewer, host, and moderator routing is learned as part of the policy.
- **Truly omni-native.** Video, audio, comments, gifts, viewer dynamics, and room metadata are fused directly.
- **Silence is a valid action.** The model learns restraint instead of being rewarded for constant output.
- **Trajectory-based training.** Annotation, SFT, RL, and streaming inference share the same continuous decision structure.

---

## Action protocol

```text
<obs>                                  → keep observing; do not disturb the stream
<mem> ... </mem>                       → write a private clue to memory (not spoken)
<ans> <viewer|host> [task] ... </ans>  → speak to a specific recipient with a task
```

The task vocabulary spans real livestream needs: `narration`, `key event`, `highlight moment`, `viewer QA`, `entity pinning`, `pacing alert`, `newcomer recap`, `FAQ gap`, and `safety alert`.

<div align="center">
  <img src="./docs/static/images/protocol_placeholder.png" alt="LiveAssistant action protocol" width="82%">
  <br><sub>OBS / MEM / ANS form a continuous decision loop rather than independent responses.</sub>
</div>

---

## Method overview

<div align="center">
  <img src="./docs/static/images/pipeline_placeholder.png" alt="LiveAssistant training and inference pipeline" width="100%">
</div>

1. **Omni-native signals.** Encode and causally align video, audio, interaction, gifts, dynamics, and metadata.
2. **State machine × multi-party routing.** Activation, recipient, task, and content are produced from one shared causal representation.
3. **MA-MSFT.** Marker-aware multiturn SFT protects rare but critical structural decisions from being overwhelmed by response text.
4. **SM-GSPO.** Streaming multiturn optimization combines hierarchical structure/content rewards with turn- and trajectory-level credit.
5. **Long-stream inference.** A dense recent window and compressed long-term memory preserve useful context without unbounded growth.
6. **Train–inference consistency.** The same continuous trajectory is used throughout annotation, training, and deployment.

---

## Benchmark & results

A **three-party, human-verified** benchmark under strictly causal inputs, split **by livestream room** to prevent leakage.

| Statistic | Optimization corpus | Benchmark |
|:--|--:|--:|
| Livestream rooms | 123 | 14 |
| Continuous clips | 2,049 | 275 |
| Unique chunks | 115,938 | 13,812 |
| Duration (hours) | 320.80 | 38.17 |
| Comments | 4,124,223 | 625,119 |
| Gifts | 104,146 | 19,217 |
| Content categories / language groups | 9 / 2 | 9 / 2 |

The benchmark deliberately uses a non-trivial state distribution: **48.2% OBS · 25.9% MEM · 25.9% ANS**.

### Controlled ablation of the progressive training strategy (%)

| Training strategy | State overall | OBS recall | MEM recall | ANS recall | Recipient overall | Viewer acc. | Host acc. | Task acc. | Overall avg. |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ordinary multiturn SFT | 69.36 | 87.71 | 35.99 | 68.64 | 63.54 | 65.77 | 49.70 | 51.12 | 61.34 |
| MA-MSFT | 70.05 | 87.06 | 36.50 | 72.00 | 66.42 | 69.09 | 49.90 | 52.55 | 63.01 |
| MA-MSFT + turn-level GSPO | 69.98 | **89.79** | 28.52 | 74.64 | 68.81 | 71.76 | 50.50 | 54.46 | 64.42 |
| **MA-MSFT + SM-GSPO** ★ | **71.14** | 78.84 | **48.20** | **79.26** | **72.67** | **75.57** | **56.71** | **58.41** | **67.48** |

Compared with MA-MSFT, SM-GSPO raises the overall average by **4.47 points**, including MEM recall (+11.70), ANS recall (+7.26), recipient routing (+6.25), and task accuracy (+5.86).

---

## Why it matters

- **For viewers:** real-time narration, newcomer recaps, highlights, and direct answers.
- **For hosts:** question clusters, pacing alerts, key moments, and audience feedback.
- **For moderators:** grounded risk cues, anomaly flags, and precise segments for review.

LiveAssistant moves livestream understanding from passive answering toward content-driven collaboration: **not talking more, but knowing when to talk and whom to help.**

## Release status

- [x] Project page and documentation
- [x] [Paper / arXiv](https://arxiv.org/abs/2609.27303)
- [x] [Official Hugging Face collection](https://huggingface.co/collections/Yah-daryl/live-assistant)
- [ ] Benchmark data and evaluation scripts
- [ ] MA-MSFT / SM-GSPO training code
- [ ] Model checkpoints

## Citation

```bibtex
@article{gao2026liveassistant,
  title   = {Live Assistant: Learning Whether, When, and Whom to Assist in Real-World Live Social Streams},
  author  = {Gao, Shujian and Yan, Jiamei and Yang, Yuchen and Zhou, Penghao and Wang, Qinglei and Fan, Tiehan and Wang, Yuan and Wu, Zuxuan and Jiang, Yu-Gang},
  journal = {arXiv preprint arXiv:2609.27303},
  year    = {2026},
  doi     = {10.48550/arXiv.2609.27303}
}
```

## Acknowledgements

A joint effort by the **Institute of Trustworthy Embodied AI, Fudan University**, the **TikTok Livestream Content Understanding Team**, and the **Shanghai Innovation Institution**.
