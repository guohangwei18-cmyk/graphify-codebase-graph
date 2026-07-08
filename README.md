# Graphify Codebase Knowledge Graph — 实践 Demo

> 用 [graphify](https://github.com/Graphify-Labs/graphify) 把一个真实的 Python 代码库解析成
> **可查询的知识图谱**（GraphRAG 方向），全程在普通笔记本上本地完成。

[English](#english) | [简体中文](#简体中文)

---

## 简体中文

### 这是什么

本仓库是我对 **知识图谱 / GraphRAG** 技术的一次动手实践：使用开源工具 graphify，
把一个约 3 万行的 Python 代码库（graphify 自身源码）解析成一张包含
**1825 个节点、3748 条边、87 个语义社区** 的知识图谱，并支持用自然语言查询。

> ⚠️ 说明：graphify 是 [Graphify-Labs](https://github.com/Graphify-Labs/graphify) 的开源项目，**版权归原作者**。
> 本仓库不是 graphify 本体，而是我基于它完成的**分析产物 + 部署/使用文档**，用于展示我对该技术栈的掌握。

### 成果一览

| 指标 | 数值 |
|---|---|
| 语料 | 52 个 Python 源文件 |
| 图规模 | 1825 节点 · 3748 边 · 87 社区 |
| 边质量 | 91% EXTRACTED（源码显式）· 9% INFERRED（推理） |
| 代码解析成本 | **0**（tree-sitter 本地 AST，无需联网/API） |
| 社区命名成本 | ~12k tokens（DeepSeek，<1 分钱） |
| 总耗时 | 约 25 秒 |

### 产物文件

| 文件 | 说明 |
|---|---|
| [`graphify-out/graph.html`](graphify-out/graph.html) | 交互式力导向图，浏览器打开可点击/搜索/筛选 |
| [`graphify-out/GRAPH_REPORT.md`](graphify-out/GRAPH_REPORT.md) | 分析报告：god 节点、社区结构、建议问题 |
| [`graphify-out/graph.json`](graphify-out/graph.json) | 完整图数据，可直接查询 |
| [`docs/部署与使用说明.md`](docs/部署与使用说明.md) | 完整部署/复现/查询文档 |

### 涉及的技术栈

`知识图谱` · `GraphRAG` · `tree-sitter AST` · `Leiden 社区发现` ·
`networkx` · `LLM 语义抽取(DeepSeek)` · `MCP server`

### 我做了什么

1. 用 `uv` 在多 Python 版本共存的环境下隔离安装 graphify CLI。
2. 通过 `.graphifyignore` 控制语料范围，跑通**纯代码、零 API Key、全离线**的图构建。
3. 用 Leiden 算法做社区发现，并接入 **DeepSeek** 后端给 87 个社区做语义命名。
4. 用 `explain` / `path` / `query` 三种方式对图做检索验证。

### 如何复现

见 [`docs/部署与使用说明.md`](docs/部署与使用说明.md)。核心命令：

```powershell
uv tool install "graphifyy[openai]"
graphify extract "<你的代码目录>" --no-label      # 本地构图，零成本
graphify cluster-only "<你的代码目录>"            # 生成报告 + graph.html

# 可选：接 LLM 给社区命名（这里用 DeepSeek）
$env:DEEPSEEK_API_KEY = "你的key"
graphify label "<你的代码目录>" --backend deepseek
```

### 查询示例

```powershell
$g = "graphify-out\graph.json"
graphify explain "main" --graph $g                 # 解释某节点及其连接
graphify path "A" "B" --graph $g                   # 追踪两个概念的最短路径
graphify query "什么把鉴权连到数据库?" --graph $g   # 自然语言问 → 返回子图
```

---

## English

### What is this

A hands-on demo of **Knowledge Graph / GraphRAG**: I used the open-source tool
[graphify](https://github.com/Graphify-Labs/graphify) to turn a real Python codebase
into a queryable knowledge graph — **1825 nodes, 3748 edges, 87 semantic communities** —
entirely on a laptop.

> ⚠️ graphify is an open-source project by [Graphify-Labs](https://github.com/Graphify-Labs/graphify)
> (**copyright belongs to the original authors**). This repo is **not** graphify itself —
> it contains the analysis artifacts and deployment docs I produced with it.

### Results

- Corpus: 52 Python files → 1825 nodes / 3748 edges / 87 communities
- 91% EXTRACTED edges, code parsing cost **$0** (local tree-sitter AST)
- Community labeling via DeepSeek (~12k tokens, negligible cost)

### Stack

`Knowledge Graph` · `GraphRAG` · `tree-sitter AST` · `Leiden community detection` ·
`networkx` · `LLM semantic extraction (DeepSeek)` · `MCP server`

See [`docs/部署与使用说明.md`](docs/部署与使用说明.md) for full reproduction steps.

---

## 致谢 / Credits

- Tool: [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) (MIT)
- 本仓库仅为学习实践产物，图数据来源于 graphify 自身源码。
