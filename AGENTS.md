# AGENTS.md

本文件约束 AI 代理在本仓库（QianYI-Yan/ClassicBar）的产出方式。

## 需求：AI 归因徽章

本仓库是 [Tfarcenim/ClassicBar](https://github.com/Tfarcenim/ClassicBar) 的 Fabric 移植分支，移植与后续修复由 AI 辅助完成。凡是 AI 产出的对外内容，都要带上归因徽章。

规则来源：<https://github.com/QianYI-Yan/anyscript/tree/main/我要成为vibecoding大手子/skills/copilot-badge>

### 徽章写法

模型徽章在前、客户端徽章在后，两枚同一行，不要换行、不要改颜色与 slug：

```markdown
[![](https://img.shields.io/badge/powered_by-DeepSeek--V4.1--Flash-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://www.deepseek.com/) [![](https://img.shields.io/badge/powered_by-DeepSeekHarness-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
```

模型名后缀含连字符时写成 `--`（`DeepSeek--V4.1--Flash` 渲染为 `DeepSeek-V4.1-Flash`）。

### 放在哪

| 位置 | 要求 |
| --- | --- |
| `README.md` | 文件首行，并在其下紧跟一句说明（见下） |
| 提交信息 | 正文末尾空一行后附徽章 |
| GitHub Release 说明 | 说明末尾空一行后附徽章 |

README 首行的徽章必须配一句限定说明，避免把上游原始模组也标成 AI 编写：

> 徽章仅表示本仓库（QianYI-Yan/ClassicBar）的 Fabric 移植与后续修复由 AI 辅助完成；原始模组 [ClassicBar](https://github.com/Tfarcenim/ClassicBar) 由 Tfarcenim 编写，本仓库未对其原始代码作 AI 生成标注。

### 边界

- 不要给上游 `Tfarcenim/ClassicBar` 的原始代码、原始 README、上游提交打 AI 标注。
- 替换模型或客户端时，先确认 shields.io 能渲染（HTTP 200 且 SVG 里能取到文字），再改这四处的写法。

## 发布约定

- 新版本用新 tag；**不移动已发布的 tag，不删除已有 release**（GitHub 删除后没有回收站，说明正文不可恢复）。
- 构建产物与 release 标题同名，形如 `classicbar-26.3-2.jar`。
