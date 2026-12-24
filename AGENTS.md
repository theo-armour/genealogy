# Theo Armour Genealogy — AI Agent Instructions

## What This Repo Is

My family history: lineage, profiles of family members, source documents and exports from online genealogy services. Published at https://theo-armour.github.io/genealogy. Content is Markdown prose plus data files — this is not a code repo.

**This repo is public.** Everything here can be read by anyone, including the family members it describes.

## Organization

- [Wiki/](Wiki/) — one folder per person, named `Given-Names-Surname-BIRTH-DEATH` (e.g. `Albert-Cameron-Burrage-Sr-1859-1931`; living people have the birth year only, `1951`, with no trailing hyphen; a year that isn't known is written `unknown`, e.g. `1797-unknown`).
- **The Kudashev side lives in the Koudacheff repo.** Since 2026-12-23 the pages of the Kudashevs and their relations (162 people) are in [koudacheff/koudacheff.github.io](https://koudacheff.github.io/#Wiki/README.md), local folder `koudacheff-github-io`. Each one keeps a placeholder here: its title, the viewer link and a link to the full page. Edit the full page there, not the placeholder. The placeholders keep the master tree's `REFN` and the viewer links working, so leave their folders in place. `Kudashev/documents` moved the same way.
- [Armour/](Armour/), [Burrage/](Burrage/), [Shirk/](Shirk/) — one folder per grandparent's birth surname. The fourth, [Kudashev/](Kudashev/), moved to the Koudacheff repo's `documents` folder on 2026-12-23; what is left here is a pointer and the private notes.
- [Peeps-in-My-Family.md](Peeps-in-My-Family.md) — notable people in the four families. The dated copies beside it are my backups; leave them alone.
- [Online-Genealogy/](Online-Genealogy/) — Geni, Ancestry, MyHeritage and WikiTree notes.
- [GEDCOM-files/](GEDCOM-files/) — the hand-maintained master tree, [armour-genealogy.ged](GEDCOM-files/armour-genealogy.ged) (one undated file, updated in place). The dated online-service exports hold details of living people, so they are kept in the git-ignored `.private/GEDCOM-exports/` folder, as exported; never commit them.
- [Documents/](Documents/) — working notes, kept as history.
- [0-genealogy-agenda.md](0-genealogy-agenda.md), [0-genealogy-journal.md](0-genealogy-journal.md) — priorities and dated notes (newest first).
- [index.html](index.html) — TooToo instance that browses this repo (generated; treat as read-only).

## Conventions for Edits

- **Never invent a fact.** Dates, places, relationships, titles and name spellings come from a source or from me. If something is uncertain or sources disagree, say so in the text rather than picking one.
- **Leave sources as they are.** Transcriptions, memoirs (e.g. `souvenirs-de-russie`, now in the Koudacheff repo) and exported GEDCOM files keep their original wording and spelling, in the original language. Put translations and notes alongside, not in place of the original.
- **Living people.** Ask before adding personal details about anyone living — contact details, addresses, health, family disagreements.
- **Nothing private.** Never copy material from my private repos (agenda, journals, people notes) into this one.
- **Master tree follows the Wiki.** When a Wiki biography is added, add that person to `GEDCOM-files/armour-genealogy.ged`, citing their page and giving them `1 REFN <Wiki folder>` / `2 TYPE Wiki`, and give the biography the line `🌳 [See in the GEDCOM Viewer](https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-2d.html#wiki=<Wiki folder>)` just below the page title (the `# ` line), so it shows when the page opens. When a Wiki folder is renamed, update its `REFN`, the page address in the citation, and the viewer's `WIKI` list in the gedcom-viewer repo (`viewers/family-tree-2d.html`). Edit the master in place; don't make dated copies.
- **Names.** Follow the Wikipedia-style convention used here: given names then family name, the name that would appear on the tombstone. Keep existing transliterations of Russian names unless I ask.
- **Voice.** Plain, direct, first person, with recollections and meaning as well as facts. Apply proofreading edits and new additions directly; propose wording changes first only when deleting or replacing existing information.
- **Autonomy.** Make reasonable assumptions and apply changes directly without asking clarifying questions unless something is destructive or ambiguous.
