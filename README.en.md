# StoryScope Auditor

**Experimental editorial auditing skill for text structure, argumentation, and visual review.**

[Русский README](README.md) · [Skill instructions](SKILL.md) · [HTML demo](examples/audit-report.html)

StoryScope Auditor is an independent, research-inspired editorial workflow. It analyzes the role of paragraphs, narrative and argument structure, information disclosure and stylistic patterns, with a **structure map** and **highlighted excerpts** linked to evidence-based findings.

**Status: v0.2 Experimental.** This project is not affiliated with the StoryScope researchers and does not reproduce their classifier or the full feature set. Its adaptation to Russian-language PR, journalism and professional writing is not scientifically validated. It cannot determine whether a human or AI wrote a given text.

## Quick start

Download [SKILL.md](SKILL.md) and attach it to a chat with the text you want to analyze. Ask:

> Analyze this text following SKILL.md in Audit mode. Show the structural map, highlight disputed passages, and provide prioritized recommendations. Do not rewrite the original.

Modes: **Audit** (default), **Edit** (on request), **Compare** (two versions).

The score **0–3** measures editorial issue severity, not AI-writing probability. Findings must cite exact text and preserve original wording in the heatmap. A standalone HTML report is requested only when the assistant can create files; otherwise a diagram or annotated text is the fallback.

The [HTML demo](examples/audit-report.html) is a hand-crafted format example, not an actual model-generated audit.

## Research attribution

Inspired by [StoryScope](https://arxiv.org/pdf/2604.03136v6), a research study on narrative characteristics in human- and model-written fiction. Editorial heuristics, genre adaptations and visual reporting here are independent adaptations rather than validated findings of the paper.

## License

[MIT](LICENSE).
