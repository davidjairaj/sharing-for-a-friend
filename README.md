# Sharing for a friend

**[Browse the live shelf](https://davidjairaj.github.io/sharing-for-a-friend/)**

A shelf of free things by **David Jairaj** (co-founder of
[Dark Street](https://darkstreet.consulting)): self-taught, curious, likes to write long
articles, and plays with machines. Books, research notes, executable labs, whatever else
gets finished. No signup, no tracking, just files.

## Research notes

**THE LAST KNOWN GOOD STATE**, a recovery protocol for interrupted work. It derives an
eight-field handoff packet from recovery engineering and operating practice, then sets
out a falsifiable test using an executable interrupted job queue.
- [Read on the web](https://davidjairaj.github.io/sharing-for-a-friend/notes/last-known-good-state/)
- [Full note PDF](https://davidjairaj.github.io/sharing-for-a-friend/notes/last-known-good-state/last-known-good-state.pdf) (`49` pages)
- [Executable laboratory (`beacon-spool`)](notes/last-known-good-state/lab/)

**CODEX SERAPHINIANUS**, a cryptanalysis of the script in Luigi Serafini's 1981
encyclopedia, and the interpretive translation that survives the negative result.
- [Read on the web](https://davidjairaj.github.io/sharing-for-a-friend/notes/codex-seraphinianus/)
- [Full note PDF](https://davidjairaj.github.io/sharing-for-a-friend/notes/codex-seraphinianus/codex-seraphinianus-analysis.pdf) (`46` pages)

## Books

**CONVERSATIONS WITH AN LLM**, a three-volume book about talking to language models,
understanding how they work, and handing them tools. Written for readers who know nothing
and read until they run their own agents, whether they use ChatGPT, Claude, Gemini, or an
open-weights model on their own machine.

- [Volume One: THE INFINITE](https://davidjairaj.github.io/sharing-for-a-friend/books/conversations-with-an-llm/conversations-with-an-llm-vol1.pdf) (`95` pages): first contact, multimodal conversation, iteration, and breaking flattery.
- [Volume Two: THE CONTEXT WINDOW](https://davidjairaj.github.io/sharing-for-a-friend/books/conversations-with-an-llm/conversations-with-an-llm-vol2.pdf) (`94` pages): tokens, prompt caching, memory and amnesia, reasoning effort, and local open-weights models.
- [Volume Three: PLEASE UPGRADE YOUR PLAN](https://davidjairaj.github.io/sharing-for-a-friend/books/conversations-with-an-llm/conversations-with-an-llm-vol3.pdf) (`92` pages): workspaces, terminal agents, MCP and skills, your first API call, model routing, and handoff recovery.

Each PDF opens full screen. You press next.

## Licence and independence

The books and research notes are free to pass on whole, with the name kept on them
([CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)). The executable
laboratory is published without a software licence; do not infer software permissions
from the notes' Creative Commons terms. Independent work, not affiliated with any AI
provider, Luigi Serafini, or Rizzoli.

## Layout

`index.html` at the root is the shelf. Book PDFs are rendered from source and published
under `books/conversations-with-an-llm/`. Each research note builds in place: `deck.json`
holds the prose and `build.py` renders it to `deck.html` and then to the published PDF.
The PDF is never hand-edited. Every PDF on the shelf is the same artifact: `1280x720`
landscape pages, one idea per page, opening full screen. Fonts are OFL licensed, with
license texts in `fonts/`.
