# ReAct 简化复现与 Agent 步数预算的受控比较（AT4 期末整合）

本仓库是 AT4 期末整合报告的配套代码与材料，包含两块工作：

1. **mini-ReAct 技术复现**：在 mini-HotpotQA 12 题子集上，从零实现 ReAct 的
   推理—行动循环（思考 → 行动 → 观察 → 再思考），与无中间推理的 baseline 对照。
2. **Agent 步数预算的受控比较**：同一任务契约下，仅改变 max_steps（3 vs 6），
   观察步数预算对 Agent 完成质量的影响。

完整论文见仓库根目录的 `paper.pdf`（8 页，含 12 篇真实可访问的 arXiv 参考文献）。

## 主要结果

| 实验 | 指标 | 结果 |
|---|---|---|
| baseline（直接问答） | 正确率 | 16.7%（2/12） |
| react（推理—行动循环） | 正确率 | 91.7%（11/12），+75 个百分点 |
| Agent max_steps=3 | 校验器 | FAIL（轨迹被截断） |
| Agent max_steps=6 | 校验器 | PASS（7/7 检查项通过） |

## 目录结构

```
├── paper.pdf                 # AT4 期末整合报告（提交版）
├── README.md
├── requirements.txt
├── src/
│   ├── react_agent.py        # mini-ReAct 主实现
│   └── make_chart.py         # 生成 results/results-chart.png
├── data/
│   └── mini_hotpot.json      # mini-HotpotQA 12 题子集
├── results/
│   ├── results-chart.png     # baseline vs react 对比图
│   ├── summary.csv           # 每题结果汇总
│   └── run_log.txt           # 运行日志
└── agent-task/               # ③ Agent 工作任务（自包含）
    ├── code/agent_loop.py    # 受控比较用的 Agent 循环
    ├── sources/              # 8 篇阅读笔记
    ├── task-contract.json
    ├── tool-schema.json
    ├── trajectory.jsonl
    ├── tool-results.jsonl
    ├── evaluation.csv
    ├── analysis.md
    └── final-brief.md
```

## 运行方式

```bash
pip install -r requirements.txt

# ① mini-ReAct 复现
python src/react_agent.py --data data/mini_hotpot.json --out results/

# ② 画对比图
python src/make_chart.py

# ③ Agent 受控比较（在 agent-task/ 内运行，脚本以仓库 agent-task/ 为根）
python agent-task/code/agent_loop.py
```

## 说明

- `react_agent.py` 中 `HERE = os.path.dirname(os.path.abspath(__file__))`，
  `ROOT = os.path.dirname(HERE)`，因此在当前目录结构下可直接运行。
- `agent-task/` 为自包含目录：`agent_loop.py` 以其上级目录为 ROOT，
  依赖同级的 `sources/`、`task-contract.json`、`tool-schema.json`。
- 论文中对应关系：Related Work ← ① 文献综述；Method ← ② 复现机制与诚实声明；
  Experiments ← ② 复现结果 + ③ 受控比较。
