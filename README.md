# Book Visual Atlas · 书籍视觉图解

Turn a reading question into a diagram or illustration whose claims can be checked against the source.

**[Try the interactive evidence workbench](https://ladyriley.github.io/riley-archive-of-becoming/experiences/book-visual-atlas/)** · [Read the skill](SKILL.md) · [How to use](#quick-start)

## Interactive public preview

Enter your own passage or load an original invented practice example. Add manual claim, reason, objection and interpretation cards, trace each card to its source line, and export the annotated evidence board as Markdown or JSON. Runs entirely in your browser; no account or API key is required.

[Open the demo](https://ladyriley.github.io/riley-archive-of-becoming/experiences/book-visual-atlas/) · [Inspect the source](https://github.com/Ladyriley/riley-archive-of-becoming/blob/main/experiences/book-visual-atlas/index.html)

This dedicated preview demonstrates evidence organization. It does not implement automatic book analysis, model reasoning or the complete Agent Skill. It is not a change to commercial product terms.

## What you can create

| Reading goal | Visual output |
| --- | --- |
| Reconstruct a philosophical argument | Claim–reason–objection map |
| Explain steps or causes | Flowchart or causal diagram |
| Understand related concepts or characters | Relationship map |
| Trace an argument or story over time | Timeline |
| Compare categories | Matrix or table |
| Interpret a literary scene | Editorial illustration, labeled as interpretation |

## Quick start

Copy this directory into a skills directory supported by your agent, then provide the source text or notes, edition if relevant, question, audience, language, and output format.

Try this prompt:

> Use @book-visual-atlas to turn chapter 3 of this uploaded book into an editable argument map for an A4 study handout. Keep text claims separate from my interpretation.

A compatible agent can use the workflow to create a source ledger, choose a visual grammar, produce an artifact, and check its rendered result. Exact output formats and rendering depend on the host's tools.

## Illustrative example

**Invented practice passage** (not a quotation from a real book): "A notebook is useful when its entries can be found again. A consistent index makes retrieval easier, but an index cannot make an inaccurate entry true."

```mermaid
flowchart TD
    A["Consistent index"] -->|supports| B["Easier retrieval"]
    B -->|supports| C["Useful notebook"]
    D["Accuracy of entries"] -. "separate question" .-> C
```

| Node | Source anchor | Interpretation boundary |
| --- | --- | --- |
| Consistent index | Sentence 2 | An index is a retrieval aid |
| Easier retrieval | Sentence 2 | Not equivalent to accuracy |
| Useful notebook | Sentence 1 | Relationship represented as a synthesis |
| Accuracy | Sentence 2 | Distinct from retrieval |

This simple diagram demonstrates how argument structure can remain separate from interpretation. It is a documentation example, not an observed agent run.

## 中文

将书籍、章节、笔记或学习材料转化为有出处的论证图、概念图、流程图、时间轴和文学插画。先核实材料，再构图；可编辑图形与审美插画采用不同的验证方式。区分原文明确陈述、分析性归纳和视觉诠释。

## Help improve the evidence workflow

Try the public preview with a short passage you have permission to use. If a source anchor is unclear, an annotation is difficult to edit, or an export is unexpected, [open an issue](https://github.com/Ladyriley/book-visual-atlas/issues/new) with the steps, expected behavior and actual behavior. Use invented or non-sensitive text in reports. Feedback is welcome; starring the repository is optional if you find it useful.

## Source and usage boundaries

The skill does not include copyrighted books or images. Bring your own source material and check reuse rights for publication. Do not invent quotations or page numbers. Existing repository and product terms are unchanged.
