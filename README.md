# Academic Research Skills | 学术研究 Skills

## Overview

A collection of reusable AI Agent Skills designed to support academic literature reviews and research presentations, with an emphasis on evidence verification, scholarly synthesis, narrative coherence, and iterative quality control.

## Contents / 文件结构

```text
academic-research-skills/
├── README.md
├── prompts/
│   └── academic-research-workflow.md
└── skills/
    ├── literature-review/
    │   └── SKILL.md
    └── academic-presentation/
        └── SKILL.md
```

- [Original reusable Chinese prompt](prompts/academic-research-workflow.md) — 文献综述及学术 PPT 的完整通用指令。
- [Literature review skill](skills/literature-review/SKILL.md) — 检索、筛选、文献管理、证据综合、写作和质量检查。
- [Academic presentation skill](skills/academic-presentation/SKILL.md) — 学术叙事、可视化、可编辑演示文稿、逐页渲染和修复。

## How to use / 使用方法

These are instruction-based Agent Skills in the open `SKILL.md` format (see https://agentskills.io/specification). An agent with skills support can load either folder separately. Follow your agent's documented installation or import procedure; the correct destination differs across clients. Alternatively, upload or paste the relevant `SKILL.md` into a chat and ask the agent to follow it. Uploading these files to GitHub alone does not install or activate them in an agent.

Examples:

- 使用 `literature-review` skill，对 AI 生成内容的知识产权保护进行文献综述，优先检索25篇经典及重要近期文献，输出英文 Word、BibTeX 和证据矩阵。
- 使用 `academic-presentation` skill，仅依据附件开题报告制作5页可编辑 PPTX，配套5分钟英文讲稿，不得添加报告之外的内容。
- 先使用 `literature-review`，再使用 `academic-presentation`，将证据充分的文献综述转化为学术汇报。

## Scope and limitations

No external executable scripts, credentials, private research files, or paper PDFs are included. Actual search, access, compilation, rendering and publication depend on the host agent's tools and permissions. The workflows require explicit disclosure of unavailable checks and incomplete results. No license is designated; the repository owner may choose one before public distribution.

## Acknowledgements

This project draws inspiration from Scott Cunningham’s demonstrations of AI-assisted academic research and presentation design. The workflows and skill definitions were independently developed and extended for broader academic applications.

Version: 1.0.0