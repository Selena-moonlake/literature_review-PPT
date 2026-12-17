---
name: academic-presentation
description: Create accurate, coherent, visually polished academic presentations and editable slides from supplied research, literature reviews, reports, or papers. Use for academic PPT, Beamer decks, research presentations, thesis defenses, 开题答辩、学术汇报 or PPT制作, including slide narrative, data visualization, and render-based quality assurance.
metadata:
  version: '1.0.0'
---

# Academic presentation / 学术演示文稿

Use this skill to produce a communication artifact, not just an outline. Deliver the actual requested deck when tools permit. Respect all explicit constraints on sources, audience, language, slide count, duration, visual style, and editable format.

## 1. Establish inputs and boundaries

- Read supplied materials and existing project or deck guidelines. Establish purpose, audience, expected talk duration, slide count and output format. If unspecified, choose reasonable defaults and disclose them. Do not overwrite original research or decks without permission.
- Treat source-only constraints literally: do not add external claims, new findings, or inferred content without authorization. Where research is explicitly requested, use the `literature-review` skill if available before building slides. Never invent data or citations.
- Determine whether the deck is for live delivery or independent reading. When possible, support both through clear slides and optional speaker notes. Use the requested language.

## 2. Build a narrative

- Define the central question and takeaway. Arrange slides into a coherent story with a beginning, development and conclusion appropriate to the task. Each slide has a clear role and connects naturally to the next.
- For a literature-review deck, communicate why the field and its key questions emerged, how theory and empirical research evolved, which studies relate to each other, and what the bigger picture is. Use causal or influence claims only when supported by evidence.
- For a thesis defense or existing report, follow its actual structure and evidence. Do not force the literature-history format onto unrelated decks. Include citations traceable to the source when relevant. If a script is requested, map it to each slide and the total time.
- The deck should be understandable when read later by someone who has forgotten the prior conversation. Avoid dense lists and unexplained jargon, while preserving necessary technical precision.

## 3. Design and visualize

- Use a consistent visual hierarchy, typography, restrained palette, spacing and alignment. Respect user-provided branding and templates; adapt rather than use a conspicuous generic theme when no template is mandated.
- Prefer meaningful tables, charts, timelines, diagrams and research maps where they clarify information. Use verified values, labeled axes/units, legible legends, and source references. Distinguish conceptual diagrams from measured data. Do not fabricate numerical data or effects to make visuals attractive.
- Balance aesthetic quality, professionalism and clarity. Keep elements within safe slide margins, ensure labels have space, and size text and boxes together. Avoid visual effects that harm readability.
- Select tools for the actual output: PowerPoint with native editable text/shapes/tables/charts when `.pptx` is requested; Beamer with `.tex` and rendered PDF when requested, using TikZ when suitable. Do not substitute a flat image for an editable slide.

## 4. Render, inspect, repair, repeat

- Render every slide at presentation size if available. Inspect all pages, not merely the source. Check for clipping, overflow, small text, crowded elements, overlaps, labels colliding with lines/data/other labels, misaligned elements, boxes too small for content, inconsistent fonts/colors, incorrect or missing citations, and logical gaps.
- For Beamer, compile, run the required bibliography passes, inspect warnings including overfull hbox/vbox, fix and recompile. For PPTX, reopen or render the file where possible; check slide count, dimensions and editable structure.
- Fix problems and rerender affected slides. Confirm the final output and notes/script match requested time, length and source constraints. Report any validation that could not be performed; do not claim error-free rendering without inspection.

## 5. Deliver

Provide the editable deck/source and any requested PDF preview, speaker notes or script. Give a short description of assumptions, sources, and unresolved issues. Preserve the user's original materials; do not publish the deck or references externally unless authorized.