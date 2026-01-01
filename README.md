# Excalidraw Chart Skill

A Claude skill for generating minimal, executive-style presentation charts as Obsidian Excalidraw `.excalidraw.md` files.

## What it does

Transforms complex content into high-level visual charts following McKinsey/BCG design principles:

- **Max 3-4 key elements** per chart
- **≤10 character labels** per box
- **Clear relationship structure** (Pyramid / Flow / System)

## Chart Types

| Type | Best For |
|------|----------|
| Pyramid | Strategy, logic breakdown |
| Flow + Gate | Decisions, approval paths |
| Mind Map | Concept expansion |
| Hierarchy | Org structure, WBS |
| Timeline | Events, milestones |
| Matrix | 2D classification |
| Comparison | A vs B analysis |

## Trigger Phrases

- "draw a chart", "visualize this", "create a diagram"
- "生成图表", "画流程图", "可视化"

## Installation

1. Download `excalidraw-chart.skill`
2. Upload to Claude as a custom skill

## Output

Generates `.excalidraw.md` files compatible with [Obsidian Excalidraw Plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin).

## 实测
实测效果嘛，见仁见智。

简约风，一点花里胡哨的东西都没有。

我正好在写blog，就把原文提交给claude了https://www.superlinear.academy/c/share-your-projects/f2e629

他自由发挥了下面几张。

excalidraw的一个好处是可以在obsidian中直接拖拽编辑，ai如果能自动出个80分的东西，至少可以人工微调一些----这是比起nanobanana之类方案最主要的优势。

![01-virtual-avatar-system](./01-virtual-avatar-system.png)
![02-dual-mode-flowchart](./02-dual-mode-flowchart.png)
![03-architecture-pyramid](./03-architecture-pyramid.png)
![04-pain-vs-solution](./04-pain-vs-solution.png)

