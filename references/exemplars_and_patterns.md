# aun0写作：顶刊范文拆解与去套话替换手册

本参考手册配合 `SKILL.md` 使用，基于 **何恺明（Kaiming He）**（*MAE*、*Mask R-CNN*、*ResNet*）、**ConvNeXt** 以及 **IEEE Transactions** 公开经典论文，提供具体的结构模板、中英文去套话对照词典与正反改写范例。

---

## 1. Kaiming He's Signature Techniques (何恺明招牌写法拆解)

### A. 引言五步漏斗立题与首尾闭环
不要写 *“Self-supervised learning is popular, and many vision methods exist, but they are slow and suboptimal”*。动笔前先填好连接第 2 步（失效机制）与第 3 步（核心思路）的因果锚点句：
> 现有方法在 **［具体条件］** 下，会因为 **［某个操作或假设］** 出现 **［可观察的错误］**，所以我们 **［针对原因做了什么改变］**。

围绕这句话展开五个写作任务（段落数随内容自然伸缩，不必硬压成五段）：
1. **交代任务与关键难点**：直接点明任务输入输出，以及当前设定（如逐像素实例对齐、高冗余视觉信号的掩码建模）为什么难。
2. **解释现有方法的失效机制**：客观指出在什么条件下、哪一个具体操作/假设会造成什么可观察的错误（可配合图 1 展示错例，不做情绪化贬低）。
3. **从观察推出核心思路**：在同一样例上展示改动该操作后的直接变化（如空间错位消除、局部插值捷径被阻断），顺势引出核心思路（*“Driven by this observation / Motivated by this observation...”*）。
4. **说明完整方法怎样运行**：说明核心思路如何嵌入从输入到输出的完整流程，以及其余配套分支各自承担什么互补角色、计算/训练代价如何。
5. **用实验结果收尾（首尾呼应）**：严格呼应开头的因果句——**先报告核心改动在受控单变量下的前后差异**（验证核心思路本身有效），**再报告完整方法在全基准上的整体表现**，最后列出 3 条纯事实贡献。

### B. 算子直白命名法 (*Mask R-CNN* 模式)
- **反例（缩写浓汤）**：*“We propose a Cross-Granularity Pixel-Aware Spatial Calibration Network (CG-PSCN) equipped with a Bilinear De-Quantization Aggregator (BDQA).”*
- **何恺明写法**：*“Mask R-CNN extends Faster R-CNN by adding a branch for predicting an object mask in parallel with the existing branch for bounding box recognition... To fix the misalignment, we propose a simple, quantization-free layer, called RoIAlign, that faithfully preserves exact spatial locations.”*
- **核心启示**：如果要起名字，直接命名**具体的几何/代数操作**（如 `RoIAlign`、`Matrix NMS`、`Patch Merging`、`Depthwise Separable Conv`），绝不拼凑华丽形容词缩写。

### C. “Main Properties” 消融实验原则 (*MAE* Section 4.1 模式)
1. **严格控制变量**：从零设计实验时优先按核心设计维度拆分成独立小表（如 *Masking ratio*、*Decoder depth*、*Reconstruction target*、*Data augmentation*）；改写已有组合表时在正文中每次固定其余列、只对比单一变量。
2. **表题三段式自包含**：
   > **Table 1. Decoder depth.** A deep decoder can improve linear probing accuracy. Default settings are marked in gray.
   *（结构：粗体属性名 $\rightarrow$ 一句话客观实验结论 $\rightarrow$ 默认配置说明。）*
3. **平静报告“反直觉与简单胜出”**：当简单方案在某处优于复杂方案时（如 *MAE* 中简单随机掩码优于块掩码、直接预测原始像素优于预测离散 dVAE 词元），坦然点明而不遮掩。局部坦诚会极大增强审稿人对核心涨点的信任。

---

## 2. ConvNeXt “缺口递进链” (避免模块拼凑感)

当方法包含多个串联步骤时，严禁写成并列购物清单（“第一我们用了 A，第二我们加了 B，第三我们引入了 C”）。

必须用**前一步输出留下的缺口**串联下一步（以 *ConvNeXt* 演化为例）：
1. **步骤 1 解决误差 X，但暴露瓶颈 Y**：*“将宏观阶段配比与无重叠分块下采样对齐至 Swin Transformer 后，标准 $3\times 3$ 卷积的有效感受野仍窄于窗口自注意力。”*
2. **步骤 2 补齐瓶颈 Y，创造条件 Z**：*“将深度可分离卷积核扩大至 $7\times 7$ 扩展了空间混洗范围，但大核逐通道卷积在宽通道下直接堆叠会显著抬高逐点投影的计算量。”*
3. **步骤 3 利用条件 Z 完成闭环**：*“将深度卷积移至瓶颈前端并采用倒置通道扩展比，在不增加浮点运算量的前提下保留了大感受野特征。”*

---

## 3. 中英文“去 AI 味 / 去浮夸”替换词典

### 中文学术论文禁用词与替换法

| 禁用词 / AI 套话 (一律删改) | aun0写作冷峻替换法 |
| :--- | :--- |
| 为了有效解决……极具挑战性的难题 | 直接陈述物理矛盾：*“两次离散坐标取整使池化特征与原图之间产生亚像素级空间错位。”* |
| 创新性地提出了 / 巧妙地设计了 | *“本文提出……”* / *“本文用 [数学对象] 约束……”* |
| 显著提升了 / 大幅优于 / 全面碾压 | 直接报百分点差值：*“在 COCO 上将掩码 AP 提高 3.1 个百分点（其中 $\text{AP}_{75}$ 提高 4.4 个百分点）。”* |
| 充分证明了本文方法的优越性与鲁棒性 | 删掉整句，改为跨设定事实：*“在 ResNet-50 与 ResNeXt-101 两种骨干下均可观察到一致的对齐收益。”* |
| 值得注意的是 / 需要特别指出的是 | 直接删掉；若是关键转折，改为克制设问：*“一个自然的问题是：……”* |
| 此外 / 进一步地 / 进而（空洞并列堆砌） | 删去无意义的并列填充词；需要衔接时改用克制的书面逻辑词（`由于 / 然而 / 若 / 为此 / 相比之下 / 其中`），避免干硬电报体 |
| 赋能 / 旨在 / 致力于 / 有机融合 / 深度挖掘 | 换成具体算子：*双线性采样、逐通道缩放、按块掩码、逐元素相加、正交投影* |

### 英文学术论文禁用词与替换法

| Banned Cliché / AI-ism (Strip) | Kaiming / Transactions Style Replacement |
| :--- | :--- |
| *In recent years, X has attracted tremendous attention...* | Delete; open directly with the task definition or core phenomenon. |
| *suffers from severe limitations / drastically degrades* | State exact failure mode: *"introduces quantization misalignment"* / *"allows trivial local interpolation"* |
| *novel / intricate / sophisticated / cutting-edge* | Delete, or use *"simple"*, *"general"*, *"training-free"*, *"closed-form"* (if factually true). |
| *utilize / leverage / facilitate / empower* | CET-4/6 plain verbs: *use* / *enable* / *allow* / *compute* |
| *ameliorate / elucidate / plethora / myriad / quintessential / overarching* | Ban GRE/pompous words; use CET-4/6 words: *reduce / show / many / typical / main* |
| *Extensive experiments demonstrate the superiority of...* | *"Evaluated on COCO val2017 (5,000 images) and test-dev, our method achieves..."* |
| *It is worth noting that / Importantly / Crucially* | Delete; let sentence position (paragraph opener or closer) carry emphasis. |
| *To alleviate this issue, we meticulously design a...* | *"To address this, we replace quantized pooling with..."* / *"Motivated by this observation, we..."* |

---

## 4. 正反改写对比示范 (Before & After)

### 示例 0：语体平衡标尺示范——摘要（严正 IEEE 书面语 + 顺畅因果链）
- **核心标尺**：用词保持严正的 IEEE 期刊书面语（拒绝口语化大白话），同时把憋气的长定语拆开，补上克制的书面逻辑词（`由于 / 若 / 为此 / 其中`、`Because / To address this / Rather than / In particular`），消除干硬跳跃的“电报体”。
- **中文范例（以经典的区域对齐实例分割为例，`2 + 1 + 2 + 2 = 7` 句闭环）**：
  > 实例分割需要同时定位图像中的每个目标个体并预测其像素级掩码。由于区域池化（`RoIPool`）对连续候选框坐标与网格边界执行两次离散取整，粗步幅特征与原图位置之间会产生空间错位。若同时采用跨类别竞争的多分类 Softmax 预测掩码，类别分类与逐像素定位便会相互干扰。为此，本文提出两阶段实例分割框架 Mask R-CNN，在框识别分支旁并行引入无量化的像素掩码分支。该框架通过 `RoIAlign` 在每个网格单元内按连续浮点坐标双线性插值采样特征，消除取整引入的位置偏差。掩码分支随后利用小型全卷积网络输出各类独立掩码，仅对真实框类别施加逐像素二值交叉熵损失。在 COCO 测试集上，Mask R-CNN 取得 37.1% 的掩码 AP，前向速度保持在每秒 5 帧。其中，在相同 ResNet-50-FPN 骨干下将 `RoIPool` 替换为 `RoIAlign` 可使掩码 AP 提升 3.0 个百分点，解耦二值掩码损失相比多分类 Softmax 再提升 5.5 个百分点。
- **英文范例**：
  > Instance segmentation requires detecting every object instance in an image while predicting its pixel-level mask. Because region-of-interest pooling (`RoIPool`) quantizes both continuous box coordinates and bin boundaries, coarse-stride features become spatially misaligned with input pixels. Coupling spatial mask prediction with a multi-class per-pixel softmax further introduces unnecessary competition across categories. To address this, we present Mask R-CNN, a two-stage framework that adds a quantization-free mask branch in parallel with bounding-box recognition. Rather than rounding coordinates to discrete feature cells, `RoIAlign` samples exact floating-point locations within each bin via bilinear interpolation. A lightweight fully convolutional head then predicts one binary mask per class and optimizes per-pixel binary cross-entropy only on the ground-truth category. Evaluated on COCO test-dev, Mask R-CNN reaches 37.1% mask AP while running at 5 frames per second. In particular, under an identical ResNet-50-FPN backbone, replacing `RoIPool` with `RoIAlign` improves mask AP by 3.0 points, and decoupling binary mask prediction adds 5.5 points over multi-class softmax.

### 示例 1：方法与公式解释（代码数据流 + 符号零盲区 + 按需讲机制）
- **改写前（套话堆砌 + 拿汉字念公式 + 漏定义符号 $G, \lambda, I_M$）**：
  > 为了进一步提升特征线性重建的数值稳定性与泛化能力，我们创新性地引入了岭正则化闭式求解模块。具体而言，如公式 (4) 所示，我们将正则项 $\lambda\|W\|_F^2$ 加入到平方误差损失函数中进行优化，通过对 $W$ 求导并令导数为 0，从而巧妙地得到了 $(G+\lambda I_M)W = X^\top Y$ 来求解权重矩阵 $W$。
- **aun0写作改写后（目的 $\rightarrow$ 完整符号定义 $\rightarrow$ 退化边界与计算开销）**：
  > 为在支持样本少于特征维度时稳定拟合跨块线性重建权重，给定支持特征矩阵 $X\in\mathbb{R}^{d\times M}$（$d$ 为特征维度，$M$ 为支持样本数）与查询特征矩阵 $Y\in\mathbb{R}^{d\times N}$（$N$ 为查询样本数），我们在平方重建误差上求解带 $L_2$ 正则的权重矩阵 $W\in\mathbb{R}^{M\times N}$：$\min_{W}\|Y - XW\|_F^2 + \lambda\|W\|_F^2$，其中 $\lambda>0$ 为岭正则系数，$\|\cdot\|_F$ 表示 Frobenius 范数。令关于 $W$ 的梯度为零，即得线性方程组 $(G + \lambda I_M)W = X^\top Y$，其中 $G = X^\top X\in\mathbb{R}^{M\times M}$ 为支持集 Gram 矩阵，$I_M$ 为 $M$ 阶单位矩阵。由于 $G$ 半正定且 $\lambda>0$，系数矩阵 $G+\lambda I_M$ 严格正定可逆；当查询特征与全部支持样本正交（$X^\top Y = 0$）时，解退化为 $W=0$。实现中将 $M\times M$ 样本空间分解离线预存复用，避免在在线阶段对 $d\times d$ 高维通道空间直接求逆。

### 示例 2：消融实验分析（英文）
- **Before (喜报播音员风)**：
  > Table 1 clearly demonstrates the remarkable effectiveness of both our proposed random masking strategy and high masking ratio. As can be seen, 75% random masking achieves the best performance of 84.9% accuracy, significantly outperforming block-wise and grid-wise sampling by a large margin and proving its strong superiority.
- **After (何恺明克制读表 + 坦诚权衡风)**：
  > A natural question is whether structured masking outperforms simple uniform sampling under high masking ratios. Table 1 compares random, block-wise, and grid-wise sampling on ImageNet-1K using a ViT-Large backbone pretrained for 800 epochs. Random sampling at a 75% masking ratio reaches 84.9% fine-tuning accuracy and 73.5% linear probing accuracy, exceeding block-wise masking at 50% (83.9% fine-tuning, 72.3% linear) and at 75% (82.8% fine-tuning, 63.9% linear). While grid-wise sampling preserves regular spatial coverage, its lower task difficulty reduces linear probing accuracy to 66.0%, showing that unstructured high-ratio masking better suppresses local interpolation shortcuts.
