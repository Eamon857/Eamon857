<p align="center">
  <img src="https://raw.githubusercontent.com/Eamon857/Eamon857/main/assets/mast.jpg" width="100%" alt="Eamon · AI for Science × Indie Games">
</p>

我用机器学习研究光通信，也做能让朋友们点开链接就坐到同一桌的游戏。

I work on machine learning for optical communications and build browser games for friends.

## 光通信研究 · Research

### [OFC 2026 ML Challenge · EDFA Gain Prediction](https://github.com/Eamon857/ofc-2026-ml-challenge-seq-transformer)

掺铒光纤放大器能把光信号放大多少？不同波长的答案并不相同。在 **IPOC** 团队的方案里，我们把 95 个通道排成一条序列，让模型学习通道之间的关系，再对五个模型的预测取平均。

Our team uses an ensemble of five Sequence Transformers to predict the gain of an optical amplifier across 95 wavelength channels.

<a href="https://github.com/Eamon857/ofc-2026-ml-challenge-seq-transformer#model-details"><img src="https://raw.githubusercontent.com/Eamon857/Eamon857/main/assets/spectrum.png" width="100%" alt="模型流程示意图 · 95 个通道输入，五个 Transformer 集成，输出各通道的增益。图形不代表实测结果。"></a>

[模型代码 · Code](https://github.com/Eamon857/ofc-2026-ml-challenge-seq-transformer/blob/main/main.py#L246)　/　[模型权重 · Weights](https://github.com/Eamon857/ofc-2026-ml-challenge-seq-transformer/tree/main/best_model)　/　[复现 · Quick start](https://github.com/Eamon857/ofc-2026-ml-challenge-seq-transformer#quick-start)

## 独立游戏 · Games

<p align="center"><a href="https://dead-spin.onrender.com/"><img src="https://raw.githubusercontent.com/Eamon857/Eamon857/main/assets/fox.jpg" width="32%" alt="开玩空膛加注 · Play Dead Spin"></a> <a href="https://blind-skies.onrender.com/"><img src="https://raw.githubusercontent.com/Eamon857/Eamon857/main/assets/air.jpg" width="32%" alt="开玩盲空 · Play Blind Skies"></a> <a href="https://eamon857.github.io/turn-the-wick/?solo=1"><img src="https://raw.githubusercontent.com/Eamon857/Eamon857/main/assets/mask.jpg" width="32%" alt="单人试玩拨灯见鬼 · Try Turn the Wick solo"></a></p>

点封面开玩，点游戏名看源码。<br>
Select a cover to play or a title for the source code. All three games are in Chinese.

- **[空膛加注 · Dead Spin](https://github.com/Eamon857/dead-spin)**　两张牌就敢报七块。他在吹牛，还是等你上钩？
- **[盲空 · Blind Skies](https://github.com/Eamon857/blind-skies)**　藏好三架飞机再开雷达。扫描敌阵的同时，你也会暴露自己的布阵线索。
- **[拨灯见鬼 · Turn the Wick](https://github.com/Eamon857/turn-the-wick)**　分宝、竞价、撤离。暗蚀最高的人，金币再多也出局。公开版可与三名 AI 对战。

---

**研究 · Research**　`Python`　`PyTorch`　`NumPy`<br>
**游戏 · Games**　`TypeScript`　`React`　`Three.js`　`Node.js`

[所有仓库 · Repositories](https://github.com/Eamon857?tab=repositories)　/　[贡献动态 · Activity](https://github.com/Eamon857#js-contribution-activity)
