# Graphify Codebase Knowledge Graph — Demo

> Turn a real Python codebase (~30k LOC) into a **queryable knowledge graph** with
> [graphify](https://github.com/Graphify-Labs/graphify) — entirely local, zero API cost.

**1825 nodes · 3748 edges · 87 communities · ≈25s total runtime**

[English](#english) | [简体中文](#简体中文)

---

## 简体中文

### 这是什么

使用开源工具 [graphify](https://github.com/Graphify-Labs/graphify)，将 graphify 自身约 3 万行 Python 源码解析为一张**可查询的知识图谱**（GraphRAG），并支持自然语言检索。一次对知识图谱技术的完整动手实践。

> ⚠️ graphify 版权归属 [Graphify-Labs](https://github.com/Graphify-Labs/graphify)。本仓库不是 graphify 本体，仅包含基于它产生的**分析产物与部署文档**。

### 成果概览

| 指标 | 数值 |
|---|---|
| 语料规模 | 52 个 Python 源文件，~30k LOC |
| 图谱规模 | 1825 节点 · 3748 边 · 87 语义社区 |
| 边组成 | 91% EXTRACTED（源码显式关系）· 9% INFERRED（推理） |
| 代码解析成本 | **$0**（tree-sitter 本地 AST，无需联网） |
| 社区命名成本 | ~12k tokens（DeepSeek，< 1 分） |
| 总耗时 | ≈ 25 秒 |

### 产物说明

| 文件 | 类型 | 用途 |
|---|---|---|
| [`graphify-out/graph.html`](graphify-out/graph.html) | 交互可视化 | 浏览器打开，点击/搜索/筛选节点 |
| [`graphify-out/graph.json`](graphify-out/graph.json) | 结构化数据 | 完整图数据，供 CLI 查询或二次开发 |
| [`graphify-out/GRAPH_REPORT.md`](graphify-out/GRAPH_REPORT.md) | 分析报告 | god 节点、社区结构、建议查询问题 |
| [`docs/部署与使用说明.md`](docs/部署与使用说明.md) | 操作文档 | 完整部署、复现、查询步骤 |

### 技术栈

`Python` · `tree-sitter AST` · `NetworkX` · `Leiden 社区发现` · `LLM (DeepSeek)` · `GraphRAG` · `MCP Server`

### 实践流程

1. **环境隔离：** 用 `uv` 在多 Python 版本共存环境下安装 graphify CLI
2. **全离线构图：** 通过 `.graphifyignore` 控制语料，tree-sitter 本地 AST 解析，零 API 调用
3. **社区发现与命名：** Leiden 算法发现 87 个社区，DeepSeek 为每个社区生成语义标签
4. **多维检索验证：** 分别使用 `explain` / `path` / `query` 检验图谱质量

### 快速复现

```powershell
# 安装
uv tool install "graphifyy[openai]"

# 离线构图（零成本）
graphify extract "<代码目录>" --no-label
graphify cluster-only "<代码目录>"

# 可选：LLM 社区命名（DeepSeek）
$env:DEEPSEEK_API_KEY = "sk-xxx"
graphify label "<代码目录>" --backend deepseek
```

### 查询示例

```powershell
$g = "graphify-out\graph.json"

# 解释节点及其连接关系
graphify explain "main" --graph $g

# 查找两个概念间的最短路径
graphify path "auth" "database" --graph $g

# 自然语言查询
graphify query "认证模块如何连接数据库?" --graph $g
```

---

## English

### Overview

A hands-on demo of **Knowledge Graph / GraphRAG**: using the open-source tool
[graphify](https://github.com/Graphify-Labs/graphify), I parsed ~30k lines of Python
into a queryable knowledge graph — entirely on a laptop, no cloud API required.

> ⚠️ graphify is an open-source project by [Graphify-Labs](https://github.com/Graphify-Labs/graphify).
> This repo contains only the **analysis artifacts and docs** I produced with it.

### Key Metrics

| Metric | Value |
|---|---|
| Corpus | 52 Python files, ~30k LOC |
| Graph Scale | 1825 nodes · 3748 edges · 87 communities |
| Edge Quality | 91% EXTRACTED · 9% INFERRED |
| Code Parsing Cost | **$0** (local tree-sitter AST) |
| Community Labeling | ~12k tokens (DeepSeek) |
| Total Runtime | ≈ 25 seconds |

### Artifacts

| File | Type | Description |
|---|---|---|
| [`graphify-out/graph.html`](graphify-out/graph.html) | Visualization | Interactive force-directed graph in browser |
| [`graphify-out/graph.json`](graphify-out/graph.json) | Structured Data | Full graph data for CLI query or reuse |
| [`graphify-out/GRAPH_REPORT.md`](graphify-out/GRAPH_REPORT.md) | Report | God nodes, community structure, suggested queries |
| [`docs/部署与使用说明.md`](docs/部署与使用说明.md) | Guide | Full deployment & reproduction steps |

### Tech Stack

`Python` · `tree-sitter AST` · `NetworkX` · `Leiden Community Detection` · `LLM (DeepSeek)` · `GraphRAG` · `MCP Server`

### Quick Start

```powershell
# Install
uv tool install "graphifyy[openai]"

# Offline graph construction (zero cost)
graphify extract "<codebase>" --no-label
graphify cluster-only "<codebase>"

# Optional: LLM-powered community labeling
$env:DEEPSEEK_API_KEY = "sk-xxx"
graphify label "<codebase>" --backend deepseek
```

### Query Examples

```powershell
$g = "graphify-out\graph.json"

# Explain a node and its connections
graphify explain "main" --graph $g

# Find shortest path between two concepts
graphify path "auth" "database" --graph $g

# Natural language query
graphify query "How does auth connect to database?" --graph $g
```

For full documentation, see [`docs/部署与使用说明.md`](docs/部署与使用说明.md).

---

## 致谢 / Credits

- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) (MIT) — the tool that made this possible
