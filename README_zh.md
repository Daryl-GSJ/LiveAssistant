<div align="center">

# 🎥 Live Assistant: Learning Whether, When, and Whom to

### Assist in Real-World Live Social Streams

**ICLR 2027 · 已录用**

*让模型学会 **什么时候保持沉默**、**该记住什么**，以及 **该把话说给谁**。*

<p>
  <a href="https://arxiv.org/abs/2609.27303"><img src="https://img.shields.io/badge/论文-arXiv%3A2609.27303-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 论文"></a>
  <a href="https://daryl-gsj.github.io/LiveAssistant/"><img src="https://img.shields.io/badge/项目主页-Page-4c8bf5?style=flat-square&logo=googlechrome&logoColor=white" alt="项目主页"></a>
  <a href="https://huggingface.co/collections/Yah-daryl/live-assistant"><img src="https://img.shields.io/badge/Hugging_Face-Collection-ffd21e?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face 合集"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-4f9d75?style=flat-square" alt="License"></a>
</p>

<p>
  <b>高书剑</b><sup>1,2,3</sup>&nbsp;&nbsp; 闫佳美<sup>2</sup>&nbsp;&nbsp; 杨宇辰<sup>2</sup>&nbsp;&nbsp;
  周鹏昊<sup>2,†</sup>&nbsp;&nbsp; 王庆雷<sup>2,†</sup>&nbsp;&nbsp; 范铁寒<sup>2</sup><br>
  王媛<sup>4</sup>&nbsp;&nbsp; 吴祖煊<sup>1,3,*</sup>&nbsp;&nbsp; 姜育刚<sup>1,*</sup>
</p>

<sub><sup>1</sup> 复旦大学 &nbsp; <sup>2</sup> ByteDance TikTok &nbsp; <sup>3</sup> 上海创智学院 &nbsp; <sup>4</sup> 浙江大学</sub><br>
<sub><sup>*</sup> 通讯作者 &nbsp;·&nbsp; <sup>†</sup> 项目负责人</sub>

[**项目主页**](https://daryl-gsj.github.io/LiveAssistant/) · [**English**](./README.md)

</div>

---

## 一图看懂 LiveAssistant

<div align="center">
  <img src="./docs/static/images/figure2_problem.png" alt="LiveAssistant 问题定义" width="100%">
  <br><sub><b>从“给定问题再回答”走向“主动发现直播中的需求”。</b>模型需要判断是否行动、何时行动、服务谁，以及说什么。</sub>
</div>

### 从直播到具身协作

OpenAI 的 [Skydive](https://openai.com/index/meet-skydive/) 在操作电脑时持续观察屏幕变化。Live Assistant 同样进行实时流式推理，有选择地记住直播中的关键线索，再结合观众当下的反应，识别隐含需求，判断是否介入、何时介入、该帮谁。在具身协作中，机器人也可以记住同伴放螺丝刀的位置，等对方四处寻找时再问“要我把螺丝刀递给你吗？”

## 动态案例

<div align="center">
  <h3>唱歌 · 关键事件</h3>
  <img src="./docs/static/images/gif3.gif" alt="唱歌案例" width="88%">
  <br><sub>识别真正值得开口的瞬间，并输出有依据的关键事件反馈。</sub>

  <h3>烹饪 · 主动保持沉默</h3>
  <img src="./docs/static/images/gif1.gif" alt="烹饪案例" width="88%">
  <br><sub>当直播尚不需要对外反馈时，继续观察而不打扰节奏。</sub>

  <h3>教育 · 持续跟踪上下文</h3>
  <img src="./docs/static/images/gif2.gif" alt="教育案例" width="88%">
  <br><sub>在快速推进的讲解中积累因果上下文，等待正确的行动时机。</sub>
</div>

> 这些展示的是**连续决策轨迹**，而不是彼此独立的视频问答。面对每个新片段，模型都可以继续观察、把线索写入记忆，或仅在必要时向合适的对象输出反馈。

## 10 分钟 Benchmark 决策轨迹

<div align="center">
  <img src="./docs/static/images/selective_decision_trajectory.png" alt="包含 60 个十秒片段的 10 分钟 Benchmark 案例" width="100%">
  <br><sub><b>一场完整直播，60 次因果决策。</b> 轨迹包含 19 次 benchmark emit 与 41 次 no-emit，并展示面向主播、面向观众以及主动保持沉默的代表性决策。</sub>
</div>

这张总览图将评测单元具体化：Live Assistant 评测的是**完整决策轨迹**，而不只是最终产生回复的片段。

---

## 一句话概括

大多数流式视频模型都默认自己的任务是**不停地说**：要么逐片段解说，要么等待用户提问。**LiveAssistant** 挑战了这一前提，把直播理解重新定义为**共享社交现场中的选择性参与**。

| 每个直播片段上的决策 | 状态 |
|:--|:--:|
| 不打扰直播，继续观察 | `<obs>` |
| 保存私有线索，为后续决策保留上下文 | `<mem>` |
| 面向观众、主播或审核人员执行具体任务 | `<ans>` |

### 核心不同

- **定义新问题，而非再刷一个分数。** 面向异构、长时、多方信号流进行因果、混合驱动决策。
- **“说给谁”是一等公民决策。** 观众、主播与审核人员的路由由策略直接学习。
- **真正的 Omni 原生输入。** 直接融合视频、音频、弹幕、礼物、在线人数与房间元信息。
- **沉默也是一个合法动作。** 模型学习克制，而不是因持续输出获得奖励。
- **基于轨迹完成训练。** 标注、SFT、RL 与流式推理共享同一套连续决策结构。

---

## 行动协议

```text
<obs>                                  → 保持观察，不打扰直播节奏
<mem> ... </mem>                       → 把关键线索写入私有记忆
<ans> <viewer|host> [task] ... </ans>  → 面向指定对象执行具体任务
```

任务类型覆盖 `narration`、`key event`、`highlight moment`、`viewer QA`、`entity pinning`、`pacing alert`、`newcomer recap`、`FAQ gap` 与 `safety alert` 等真实直播需求。

<div align="center">
  <img src="./docs/static/images/protocol_placeholder.png" alt="LiveAssistant 行动协议" width="82%">
  <br><sub>OBS / MEM / ANS 构成连续决策循环，而非彼此孤立的回答。</sub>
</div>

---

## 技术方案

<div align="center">
  <img src="./docs/static/images/pipeline_placeholder.png" alt="LiveAssistant 训练与推理流程" width="100%">
</div>

1. **Omni 原生信号。** 按因果顺序编码并对齐视频、音频、互动、礼物、动态与元信息。
2. **状态机 × 多方路由。** 从统一的因果表示中联合生成激活状态、接收对象、任务与内容。
3. **MA-MSFT。** 通过标记感知多轮 SFT，避免稀有但关键的结构决策被长回复文本淹没。
4. **SM-GSPO。** 使用结构/内容分层奖励，以及轮次级与轨迹级 credit，优化流式行动策略。
5. **长时直播推理。** 高密度近期窗口与压缩长期记忆结合，在有限缓存中保留有效上下文。
6. **训推一致性。** 标注、训练与部署始终围绕同一条连续决策轨迹展开。

---

## 基准与结果

我们构建了一个**三方、人工复核**的严格因果评测基准，并按**直播房间**切分以避免泄漏。

| 统计项 | 优化语料 | 基准集 |
|:--|--:|--:|
| 直播间数量 | 123 | 14 |
| 连续片段 | 2,049 | 275 |
| 唯一 chunk | 115,938 | 13,812 |
| 时长（小时） | 320.80 | 38.17 |
| 弹幕 | 4,124,223 | 625,119 |
| 礼物 | 104,146 | 19,217 |
| 内容类别 / 语言组 | 9 / 2 | 9 / 2 |

基准刻意保持非平凡的状态分布：**48.2% OBS · 25.9% MEM · 25.9% ANS**，同时惩罚“一直说”和“一直沉默”。

### 渐进式训练策略的受控消融实验（%）

| 训练策略 | State overall | OBS recall | MEM recall | ANS recall | Recipient overall | Viewer acc. | Host acc. | Task acc. | Overall avg. |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ordinary multiturn SFT | 69.36 | 87.71 | 35.99 | 68.64 | 63.54 | 65.77 | 49.70 | 51.12 | 61.34 |
| MA-MSFT | 70.05 | 87.06 | 36.50 | 72.00 | 66.42 | 69.09 | 49.90 | 52.55 | 63.01 |
| MA-MSFT + turn-level GSPO | 69.98 | **89.79** | 28.52 | 74.64 | 68.81 | 71.76 | 50.50 | 54.46 | 64.42 |
| **MA-MSFT + SM-GSPO** ★ | **71.14** | 78.84 | **48.20** | **79.26** | **72.67** | **75.57** | **56.71** | **58.41** | **67.48** |

与 MA-MSFT 相比，SM-GSPO 将 Overall average 提升 **4.47 个点**，其中 MEM recall 提升 11.70、ANS recall 提升 7.26、Recipient routing 提升 6.25、Task accuracy 提升 5.86。

---

## 项目价值

- **对观众：** 实时讲解、新人回顾、高光提示与直接答疑。
- **对主播：** 聚合评论区问题、提醒节奏变化、关键节点与观众反馈。
- **对审核人员：** 标注潜在风险、异常事件与需要复核的精确片段。

LiveAssistant 把直播理解从被动回答推进到内容驱动的主动协同：**不是说得更多，而是知道何时该说、该帮助谁。**

## 发布进度

- [x] 项目主页与文档
- [x] [论文 / arXiv](https://arxiv.org/abs/2609.27303)
- [x] [Hugging Face 官方合集](https://huggingface.co/collections/Yah-daryl/live-assistant)
- [ ] 基准数据与评测脚本
- [ ] MA-MSFT / SM-GSPO 训练代码
- [ ] 模型权重

## 引用

```bibtex
@article{gao2026liveassistant,
  title   = {Live Assistant: Learning Whether, When, and Whom to Assist in Real-World Live Social Streams},
  author  = {Gao, Shujian and Yan, Jiamei and Yang, Yuchen and Zhou, Penghao and Wang, Qinglei and Fan, Tiehan and Wang, Yuan and Wu, Zuxuan and Jiang, Yu-Gang},
  journal = {arXiv preprint arXiv:2609.27303},
  year    = {2026},
  doi     = {10.48550/arXiv.2609.27303}
}
```

## 致谢

本项目由**复旦大学可信具身智能研究院**、**TikTok 直播内容理解团队**与**上海创智学院**联合完成。
