# Vision

I keep my notes in Obsidian-compatible Markdown vaults, and I have a lot of
rules about how they're organized: which folder a note belongs in, what its
frontmatter looks like, how it's named, which index has to link to it. Rules
like that only help if something checks them, and checking them shouldn't take
an LLM. I built `pkms` to treat a vault like a codebase: scaffold it, lint it,
snapshot it, and query it, and get the same output for the same input every
time.

`pkms` is a single static binary. `pkms init` sets up an organized vault (PARA
by default) and puts it under git. `pkms lint` checks it, and `--fix` only makes
repairs that are unambiguous. `pkms ingest` turns web pages, feeds, email, PDFs,
and media files into notes without duplicating or losing any. `pkms snapshot`
and `pkms undo` make changes recoverable. How you organize your notes is up to
you: a profile is a directory of data files, not code.

The main opinionated stance is what I call the philosophy fence: if a feature
needs an LLM to be correct, it doesn't belong in the binary. Deciding where a
note goes, or whether two notes are really the same thing, is judgment. That
work lives in the agent layer, a Claude Code plugin in this repo with an
archivist that files notes and a read-only librarian that answers questions.
Both drive `pkms` through its `--json` output and cite real paths instead of
guessing.

A few other stances follow from that. Bad config should stop the run, not
quietly turn a check off. Untrusted input (email, URLs, PDFs) gets hard limits.
Snapshots only ever push to a remote and never pull, because git is the time
machine here, not the sync engine. And `pkms` isn't trying to become an AI notes
app: no chat UI, no embeddings, no RAG. It keeps the vault healthy and lets
agents do the judgment on top.
