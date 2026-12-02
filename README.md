# Master Plagiarist

A teaching aid for academic-integrity work. Given an essay question, it writes a deliberately hopeless
specimen: sentences lifted word for word from famous public-domain texts and stapled together with flat
connectives and over-confident takeaways, with no quotation marks and no references. It then writes an answer
key naming the source, edition and location of every lifted passage, and who or what would catch it (a
marker, a similarity report, a search engine).

The specimens are meant to be caught. They are comic and crude, not a way to hide copying, and the plugin
does not help disguise or polish copied work.

## Use it for

- Showing students what blatant plagiarism looks like, and what the tell-tale signs are.
- Practice material for markers and tutors, with the answer key to check against.
- Demonstrating register clash, mid-clause cuts and self-plagiarism in longer pieces.

## Install

```
/plugin install master-plagiarist --marketplace JoshuaJewell/master-plagiarist
```

## How it works

One skill, `master-plagiarist`. Ask for a specimen on a topic, optionally with a level (A-level,
undergraduate, postgraduate) or a long piece. Long pieces also copy their own earlier text, and the key lists
each recurrence.

## What it does and does not do

- It is text instructions only: no code, hooks, scripts or MCP servers.
- It makes no network requests, reads no files, and stores or sends no data.
- It draws only on a fixed list of 112 widely read public-domain works, using named translations. Passages are
  limited to a sentence or two and quoted only where the model is confident of the wording, so check the answer
  key's locations before using a specimen in teaching.

## Copyright notes

The works are public domain in the US. The King James Bible carries Crown letters patent in the UK, and
public-domain status elsewhere can differ, so treat the list as a US-based guide.

Licence: CC0 1.0 Universal, a public-domain dedication (see `LICENSE`).
