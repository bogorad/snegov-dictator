# Dictator reading companion

This repository is the record of a question that became a method.

The question was simple. How can a long, complicated novel be read closely enough
for its plot, political geography, chronology, technical ideas, names, and
contradictions to remain connected?

The answer began with a reusable **book-summary** skill. The skill became a careful
cross-analysis workflow for books. It defines how to inventory a source, derive its
chapter structure, read every source unit, maintain a linked knowledge catalog,
separate observation from report and inference, reconcile continuity, check numbers
and dates, and verify the final artifact. It works with fiction and nonfiction, and
it keeps the book itself as the authority.

The skill came first. This project became its full working example.

## The story

### A method before a manuscript

A synopsis can describe a story. A cross-analysis has a wider job. It must preserve
who knows what, when an account is a lie, when a later revelation changes an earlier
belief, and when two figures or place names are different forms of the same source
name. It must also keep a count or a date attached to the event that gives it
meaning.

The **book-summary** skill was built for that work. Its playbook turns a book into a
sequence of source-backed decisions. It asks for a source map before chapter
writing, a catalog during reading, a continuity register for competing evidence,
and a final readback after assembly. It treats uncertainty as part of the result.

### Reading *Dictator*

The SRC is not included because of copyright assholes.
The project retains a source map with 73 chapters across six parts. The complete
English reading companion is DICTATOR_SUMMARY.md.

The summary follows the novel from Andrei Semipalov’s first meeting with Alexei
Gamov through the war, the coup in Adan, the changing governments, the weather
weapons, the rescue campaign, the trial, and the unresolved departure at the end.
Each chapter has a stable anchor and links back to source evidence.

The summary was written together with a knowledge catalog. The catalog records
characters, places, institutions, technology, world rules, chronology, and
continuity findings. The chapter ledgers preserve paragraph-level evidence while
the central catalog reconciles the whole book in source order.

This process changed the shape of the work. A country mentioned once could become
important to a later battle. A name that looked inconsistent could be a translation
variant. A public execution could later become evidence of a concealed mercy system.
The catalog keeps each earlier claim visible while recording what later chapters
clarify.

### Geography discovered through prose

The novel contains no finished atlas in this repository. Its geography appears in
battle reports, routes, conversations, weather operations, and political decisions.
The places catalog turns those passages into a working map.

Latania sits at the center, with Adan as its capital and Zabon as its northern
second center. Floria borders Patina on the west. Patina, Lamaria, and Roder form
the main western war corridor. The Barta River divides the Latanian front from
Roder. Nordag lies north-east of Zabon, and Korina lies across a narrow strait from
northern Roder. Klur leads toward the ocean, while Cortezia lies overseas.

Great Lepin, Sobrana, Torbash, and Konduk remain more open in the source. The map
analysis keeps those placements explicit as creative choices. The resulting
science-fiction map prompt lives in images/prompts/ and asks for a hand-drawn,
raster atlas plate with the source relationships intact.

### The companion around the book

The project grew from close reading into a complete reading companion.

- DICTATOR_SUMMARY.md contains the English introduction and all 73 chapter
  summaries.
- docs/knowledge/ contains the linked catalog, source map, chapter reviews,
  characters, places, timeline, world rules, and continuity register.
- The SRC is not included because of copyright assholes.
- scripts/ contains source extraction, summary assembly, site generation, EPUB
  generation, and verification tools.
- site/ contains the generated static reading companion and offline book files.
- images/prompts/ contains the raster illustration prompt for the fictional map.
- activity/ records major decisions, reviews, checks, and deliverable history.
- skills/book-summary/ contains the project-local copy of the reusable skill.

## The local skill

The local copy contains the three-file book-summary skill package.

- skills/book-summary/SKILL.md is the concise entry point.
- skills/book-summary/PLAYBOOK.md contains the detailed contracts for source
  inventory, extraction, reading, catalog work, continuity analysis, parallel
  work, review, assembly, and closeout.
- skills/book-summary/agents/openai.yaml provides the skill metadata.

The copy makes the project understandable and reusable from its own checkout. It
contains only the **book-summary** skill. Other global skills remain outside this
repository.

## Working with the project

Read the source and catalog first when checking a narrative claim. Use the source
map for chapter identity and the places or timeline catalog for geographic and
chronological questions.

The main generated site can be rebuilt with:

    go run scripts/build-site.go

The source-linked summary can be checked with:

    scripts/verify-summary

The offline reading files can be rebuilt with:

    go run scripts/build-kepub.go

Generated files belong to the build process. Canonical prose belongs in the
Markdown sources and the catalog.

## Verification and limits

The omitted source EPUB is unchanged outside this repository. The final companion
preserves the source order, chapter identities, links, catalog references, and documented uncertainty. The
continuity register contains unresolved questions where the novel leaves the reader
without enough evidence for a firm conclusion.

The geographic map is a fictional reconstruction. Its fixed relationships come
from the source. Some peripheral country positions are deliberate design choices
because the novel does not establish them precisely.

This repository therefore holds two connected things. It holds a reading companion
for *Dictator*, and it holds the method that made that companion possible.
