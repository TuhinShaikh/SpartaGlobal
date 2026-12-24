# Week 2 — Markdown and Mermaid

## Learning objectives

- Use Markdown to structure repository documentation.
- Recognize the GitHub-specific Markdown features demonstrated in class.
- Describe what Mermaid adds to Markdown.

## Key concepts

- Markdown is plain text with lightweight formatting and is commonly used for repository READMEs.
- Mermaid stores a diagram description as text.
- A fenced code block displays code; it does not execute it.

## Detailed notes

- Use `#` markers for headings, markers such as `*` for lists, and fenced blocks for code snippets.
- Links use descriptive text and a destination. Links to headings can form a table of contents.
- GitHub Flavored Markdown includes task lists and tables. Incorrect pipe delimiters can break table rendering.
- Mermaid uses a code block with a diagram type and diagram description; supported renderers can display it.
- The class demonstrated exporting or capturing diagrams from the Mermaid tool when an image is needed.

## Equations and units

Not applicable.

## Worked examples

````markdown
# Heading

- A list item

```java
int count = 0;
```
````

This shows formatting only. The Java snippet is not executed by Markdown.

## Diagrams

No original Markdown lesson figure was supplied. The course demonstrated Mermaid-authored flowcharts; generated diagrams are included with the relevant topic notes.

## Common mistakes / assumptions

- Markdown syntax is rendered by a viewer; source text remains plain text.
- A code fence is not a runtime.
- Table formatting is sensitive to missing or misplaced `|` characters.
- Mermaid rendering depends on the viewer supporting Mermaid.

## Quick revision summary

Use headings and lists to organize documentation, links to navigate, code fences to show examples, and Mermaid when a text-defined diagram is useful.

## Self-test questions

1. What is the purpose of a fenced code block?
2. How can Markdown links create a table of contents?
3. Why might Mermaid code render in one viewer but not another?

## Sources

Summarized from the Week 2 Markdown/Mermaid classroom transcript. The `.vtt` source was removed as requested.
