# aun0写作 2.7

面向计算机视觉、多媒体与机器学习论文的中英文学术写作技能。按交付目标区分作者撰写、审稿核查与忠实翻译。内部核查帮助校准结论，正文围绕研究问题和直接证据展开。支持 LaTeX 保护与按任务加载的领域资料。

## 使用

将仓库根目录作为 `aun0-academic-writing-skill` 放入技能目录，保留 [SKILL.md](SKILL.md)、references 与 domains 的相对路径。Codex 版另含 agents/openai.yaml。Codex 全局安装可使用以下命令，适用于目标目录尚不存在的情况。

```bash
git clone https://github.com/Andbwannabebest/aun0-academic-writing-skill.git ~/.codex/skills/aun0-academic-writing-skill
```

项目级安装可放在 `.agents/skills/aun0-academic-writing-skill`。Gemini / Antigravity 的本地安装示例路径为 `~/.gemini/config/skills/aun0写作`。克隆得到的是仓库当前发布的版本。使用本地修订版时保留相应环境的技能名称。

用“aun0写作”或 `$aun0-academic-writing-skill` 指定技能。按需要提供目标文字、数据与期望的修改幅度。

2.7 加入段落去重、句子信息分配与翻译具体程度检查。[作者偏好](references/author_style.md) 记录已明确的写作取向，适用于起草与改写。公开版用虚构示例说明作者偏好，固定试写题也使用虚构材料。

- “用 aun0写作，根据这张表写一段英文消融分析。先找能单独比较的两行。”
- “按 aun0写作 润色这段 LaTeX。保留段落和公式，只返回正文。”
- “用 aun0写作 把摘要译成英文，保留原文对不确定性的表述。”
- “用 aun0写作 重组引言，让读者理解为什么错位会造成伪变化。”
- “用 aun0写作 审阅方法和实验，指出哪些机制还缺少验证。”
- “用 aun0写作 核对摘要、图注和表格中的数字与评测设置。”

[主文件](SKILL.md) 给出六种任务的边界和必读参考映射。[范例手册](references/exemplars_and_patterns.md) 含七组改写对照和原论文示例。领域资料分别覆盖[变化检测、遥感和配准](domains/remote_sensing.md)与[异常检测](domains/anomaly_detection.md)。[固定测试题](tests/writing_cases.md) 仅用于维护时复测。
