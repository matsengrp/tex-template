---
paths:
  - "**/*.tex"
---

# Writing prose in this repo

Before drafting or revising prose here, use the `scientific-tex-editor` agent
([source](https://github.com/matsen/bipartite/blob/main/agents/scientific-tex-editor.md)).
It holds the operative house style and is the file that actually gets iterated on. Do not
reconstruct the rules from memory, from this file, or from `misc/writing_with_erick.md`.

These apply to every edit, whether or not that agent is invoked:

- One sentence per line in the TeX source. Preserve it.
- Use an em-dash only when every alternative is less elegant (machine-written prose overuses them).
- Never remove or modify an initialed `%` comment (`%EM`, `%JH`, ...) yourself. When an edit addresses one, say so and offer to delete it. The comment's authors decide.
- Put a comment on the line directly above the text it refers to.
- Claude marks its own questions and notes with `%CC`.

For live line-by-line editing with the author, use /bip-edit.

Background reading, not the operative rules: `misc/writing_with_erick.md` and the
[writing_with_erick wiki page](https://github.com/matsengrp/wiki/wiki/writing_with_erick).
