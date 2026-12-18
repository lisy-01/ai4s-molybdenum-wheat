# 钼与冬小麦抗寒：可复现科研分析

本仓库单独保存一次农业科研复现项目：复现孙学成等（2006）发表于《中国农业科学》的论文《低温胁迫下钼对冬小麦抗氧化酶活性的影响》。

- **在线报告：** https://lisy-01.github.io/ai4s-molybdenum-wheat/research/
- **课堂笔记本：** https://lisy-01.github.io/ai-class-notebook/
- **论文来源：** 中国农业科学, 2006, 39(5): 952–959；CNKI：ZNYK200605014

## 仓库内容

- `skills/molybdenum-cold-wheat/SKILL.md`：自定义 SKILL，定义输入规范、分析流程、质量门槛与输出格式。
- `skills/molybdenum-cold-wheat/scripts/analyze_molybdenum.mjs`：零第三方依赖的 Node.js 分析脚本。
- `research/data/`：图 1 O₂⁻ 数字化近似值、SOD 报告值、38 条方向与显著性证据矩阵。
- `research/results/`：分析结果 JSON/CSV 与 3 张 SVG 图表。
- `research/index.html`：交互式科研报告，可直接由 GitHub Pages 发布。

## 一键复现

```powershell
node skills/molybdenum-cold-wheat/scripts/analyze_molybdenum.mjs --data research/data --output research/results --web-data research/report/data.js
```

## 数据边界

公开页面未提供原始重复测量值。O₂⁻ 曲线来自图 1 像素数字化近似值（约 ±0.2）；SOD 使用论文明确报告的提升百分比；CAT、POD、APX 使用论文报告的方向与显著性，不虚构酶活性数值。
