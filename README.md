# ViralEvo｜内容趋势与选题工作台

ViralEvo 是一个面向内容创作者的 OpenClaw 技能：收集公开趋势线索、给选题排优先级，并记录发布后的表现，供下一轮选题复盘。人负责决定发什么，工具负责把信号、判断和反馈放在一起。

An OpenClaw skill for collecting public trend signals, prioritizing topics, and logging post-performance feedback.

## 适合怎么用

1. 从公开线索中整理一批候选话题。
2. 按话题的证据和时效选出要研究或发布的内容。
3. 用反馈脚本记录实际发布效果，把结果带回后续选题。

**从这里看：** [使用手册](SKILL.md) · [初始化流程](scripts/onboarding.js) · [发布反馈记录](scripts/feedback.py)。

趋势信号用于辅助选题。当前仓库未附足以支持固定提前量或统一准确率的评估结果。

## 免安装示例

先看 [一条选题怎么被留下、发布并复盘](examples/editorial-workflow.md)。例子采用虚构素材与假定观察，展示流程，不代表真实覆盖或命中率。

## Quick Start

```bash
# 1. Install
clawhub install 0xF69/viralevo

# 2. Add your Tavily API key
echo "TAVILY_API_KEY=tvly-xxxx" >> ~/.openclaw/workspace/.env

# 3. Run setup check
python3 ~/.openclaw/workspace/viralevo/setup.py

# 4. Start onboarding — tell your agent:
# "Start ViralEvo setup"
# — or in Chinese —
# "开始趋势雷达设置"
```

---


## Requirements

- Node.js v18+
- Python 3.10+
- OpenClaw v2026.1+
- Tavily API key (free tier sufficient — [get one at tavily.com](https://tavily.com))

---

## License

MIT — see [LICENSE](LICENSE)

## Full Documentation

See [SKILL.md](SKILL.md) for complete technical documentation, scoring formula, disclaimers, and sample reports.
