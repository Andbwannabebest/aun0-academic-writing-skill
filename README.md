# aun0写作 (aun0 Academic Paper Writing Skill)

面向计算机视觉与机器学习顶会顶刊（CVPR / ICCV / ECCV / NeurIPS / ICLR / IEEE TPAMI / TMM / TIFS）的中英文学术论文写作、润色、去 AI 味、翻译与审稿 Agent Skill。

融合 **Kaiming He**（*MAE*、*Mask R-CNN*、*ResNet*）的极简短句与受控消融范式、**ConvNeXt** 的缺口递进叙事、**Simon Peyton Jones** 的直觉先行结构，以及 **IEEE Transactions** 的严正书面事实文风。

## 核心特性

- **语体与选词标尺**：保持严正的 IEEE 期刊书面句式，英文坚持**四六级高频平实词（拒绝 GRE 生僻炫技词）**；拆开憋气的欧化长定语，补齐克制的书面逻辑词，拒绝口语化大白话与干硬“电报体”。
- **六大章节完整规范**：
  1. **Abstract**：`6–8 句` 机制闭环（任务与失效机制 $\rightarrow$ 一句话破题 $\rightarrow$ 数学协同 $\rightarrow$ 受控与全库数据）。
  2. **Introduction**：五步漏斗 + 动笔前因果填空句 + 第 5 步受控增益首尾呼应。
  3. **Related Work**：按任务与技术路线分组，单篇只切核心操作，每节按对应创新点客观收尾。
  4. **Method**：Overview 立全局契约 + 子模块缺口接力 + 代码张量流 + **符号零盲区（严禁未解释字母）** + 分三级按需讲透机制。
  5. **Experiments**：固定四步顺序（`Setup → Main Results → Ablations［核心到外围］ → Qualitative & Limitations`）+ **段段锚定图表，无增量水段整段剔除**。
  6. **Conclusion**：单段 `4–5 句` 零背景收口，提炼机制规律（Takeaway），按会议/期刊二选一克制收尾，严禁万金油展望。
- **四轮强制打磨流程（4-Pass Workflow）**：结构与水段剔除 $\rightarrow$ 长定语拆解与主语实体化 $\rightarrow$ 去套话与禁用词清洗 $\rightarrow$ 事实与公式符号逐项清点。

## 目录结构

```text
aun0写作/
├── SKILL.md                          # 核心写作规范与四轮强制执行清单
├── references/
│   └── exemplars_and_patterns.md     # 顶刊写法拆解、中英文禁用词替换表与正反改写范例
└── README.md
```

## 安装与使用

将本仓库克隆或复制到 Agent 的全局或项目 `skills` 目录下即可：

```bash
# Antigravity / Gemini 全局技能目录
git clone <repo-url> ~/.gemini/config/skills/aun0写作

# 或项目级技能目录
git clone <repo-url> .agents/skills/aun0写作
```

在对话中直接提及 **“按 aun0写作 润色/撰写/审阅……”** 即可自动激活。
