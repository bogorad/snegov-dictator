# Book Summarization Playbook

This playbook supports a complete, source-checked reading companion. It covers
fiction, nonfiction, and mixed works. It also covers the catalog, reviews, and
work coordination needed to keep a long task accurate.

It is a procedure library, not a requirement to perform every possible stage.
Use the user's requested source, language, output, depth, model, and authority
boundaries. A short synopsis does not need the same machinery as a whole-book
catalog. A Markdown request does not silently become an illustrated PDF project.

## Contents

- [Contract and scope](#contract)
- [Authority and evidence](#authority)
- [Delivery gates](#gates)
- [Source inventory](#inventory)
- [Extraction and provenance](#extraction)
- [Independent source verification](#source-verification)
- [The chapter reading loop](#reading-loop)
- [Catalog design and maintenance](#catalog)
- [Fiction summaries](#fiction)
- [Nonfiction summaries](#nonfiction)
- [Translation and identity](#translation)
- [Continuity and claim reconciliation](#continuity)
- [Numbers, dates, and chronology](#numbers)
- [Parallel work](#parallel)
- [Handoffs, models, and recovery](#handoffs)
- [Beads and current work state](#tracking)
- [Independent semantic review](#review)
- [Assembly and final-version control](#assembly)
- [Verification matrix](#validation)
- [Illustrations, Typst, and PDF](#pdf)
- [Static reading websites](#website)
- [Failure recovery](#recovery)
- [Reusable contracts and templates](#templates)
- [Independent forward tests](#forward-tests)
- [Closeout and delivery](#closeout)

<a id="contract"></a>
## Contract and scope

### Determine what the user is asking to receive

Start from the request and live project files. Record the decisions that affect
the result; do not make the user answer a questionnaire whose answers are
already available.

| Decision | Evidence to establish |
| --- | --- |
| Source | Exact supplied files, edition, language, and whether the source is complete |
| Coverage | Whole book, named chapters, selected themes, or a short synopsis |
| Audience | General reader, study group, professional reader, research use, or another named audience |
| Depth | Brief overview, substantial chapter summaries, detailed reading companion, or analytical notes |
| Output | One Markdown document, multiple notes, catalog, website, PDF, or a combination explicitly requested |
| Language | Source language, output language, treatment of names and quotations |
| Structure | Author's parts and chapters; treatment of front matter, notes, appendices, essays, and epilogue |
| Interpretation | Summary only, interpretation, fact-checking, continuity audit, or a clearly separated combination |
| Operations | Delegation, model choice, memory rules, task tracker, and authorized reporting channel |
| Publication | Local files, review branch, commit, push, deployment, or external distribution actually authorized |

Use existing filenames and catalog conventions where they fit. Choose simple
defaults for reversible details such as a draft filename or a descriptive
heading. Ask when different answers would change the meaning, coverage,
permissions, or final product.

A useful contract states observable acceptance. For example:

> Produce one English Markdown document with an introduction and one section
> for every source chapter. Link relevant catalog records throughout. Maintain
> characters, places, chronology, world rules, and continuity findings while
> reading. Preserve the source. Deliver local files; do not publish them.

Do not copy that example as a universal requirement. Another user may ask for
a short French synopsis, a nonfiction argument map, or a booklet with supplied
artwork. The contract must reflect that request.

### Distinguish the source situations

**A complete source is supplied.** Inspect it and establish coverage. Do not
replace it with remembered content or another edition found online.

**Only a partial source is supplied.** State the actual boundary. Summarize
the supplied portion if that satisfies the request. Do not manufacture missing
chapters to make a table of contents look complete.

**Only a title is supplied.** For an ordinary brief synopsis, use the knowledge
and evidence available and label meaningful uncertainty. For an exact,
chapter-by-chapter, source-verified deliverable, obtain an authorized source or
agree on a narrower claim. Never say that the complete book was read when it
was not.

**Several editions are supplied.** Select the owning edition before extracting
chapter identities. Keep other editions as comparison sources if requested.
Do not combine their events, headings, pagination, or corrections silently.

**The source is a scan or contains unreadable material.** Identify which pages
or regions need OCR or visual inspection. Keep that uncertainty attached to
the affected claims until checked. An OCR tool returning text is not proof of
correct reading order or accurate figures.

### Keep decisions and implementation separate

The book controls content. The user controls the task. Project rules control
permitted work. The catalog helps find evidence. The tracker records execution.

Do not turn a build convenience into an editorial decision. For example,
“one HTML file per chapter” may be useful for a website, but it must not make
a chapter that spans three source files become three different chapters.

<a id="authority"></a>
## Authority and evidence

### Source hierarchy

Use a clear hierarchy for each kind of claim:

1. The current instruction chain and user request govern actions.
2. The selected source edition governs what the book says and how it is ordered.
3. Exact source passages govern a disputed interpretation of that edition.
4. A checked extraction provides a convenient reading view of those passages.
5. The catalog records sourced facts, claims, changes, and interpretations.
6. Drafts and rendered outputs derive from the catalog and source.
7. Work records and activity reports describe what was done and verified.

A lower layer does not overrule a higher one because it is easier to read.
When a cache and source disagree, inspect the source and repair the cache.
When a catalog and chapter disagree, compare the cited passage. Do not revise
the book to fit a convenient summary.

For nonfiction, source fidelity is not the same as real-world truth. A faithful
summary may say that the author argues for a causal relationship without
claiming that the relationship is scientifically established. External
fact-checking is a separate scope unless the user requested it.

For fiction, the book is authoritative evidence of its narrative, but not every
speaker is reliable. “The minister announces an execution” is not equivalent
to “the named prisoner is shown dead.”

### Source and output language

Read the language of the source with enough care to preserve its referents.
Write in the requested output language. Keep source-language text available
through exact locators or source views. If the user requires target-language-only
prose, do not fill the final document with untranslated quotations.

Keep three operations distinct:

- **Translation:** express the source's meaning in the target language.
- **Transliteration:** represent a name in another writing system.
- **Interpretation:** explain what a passage may imply.

Label the third when it is not established by the text. A smooth English
sentence can be less faithful than a slightly longer qualified one.

### Provenance and confidence

A claim should identify the source unit, a usable locator, its evidence class,
and its scope in time. Useful classes include:

- directly described or observed in the narrative;
- reported by a named speaker or document;
- authorial assertion in a nonfiction argument;
- evidence cited by the author;
- retrospective explanation;
- inference by narrator, character, or summarizer;
- unresolved ambiguity;
- editorial or conversion artifact.

Confidence is not a replacement for evidence. Do not write “high confidence”
where a chapter-and-paragraph citation would let another reader decide.

Keep uncertainty narrow. “The source does not explain how the information was
obtained” is more useful than “the whole episode is unclear.”

<a id="gates"></a>
## Delivery gates

Use separate gates so a finished draft is not mistaken for a finished task.

| Gate | Required evidence | What it does not prove |
| --- | --- | --- |
| Source identified | Selected files and edition, hashes or equivalent identity | Correct extraction |
| Segment ready | Exact start/end, complete readable text, provenance | Whole-book coverage |
| Source coverage verified | Exact identities, ownership, order, and content checks | Semantic understanding |
| Chapter read | All source ranges consumed without truncation | Accurate summary |
| Chapter drafted | Important event or argument arc represented | Shared catalog consistency |
| Local catalog reviewed | New facts, revisions, concerns, and references recorded | Cross-part reconciliation |
| Shared catalog reconciled | Facts merged in book order; earlier flags revisited | Independent review |
| Independently reviewed | Reviewer checks actual source and corrected artifacts | Later assembly identity |
| Assembled | Required chapters and introduction in one canonical result | Correct links or final meaning |
| Final version verified | Exact coverage, structure, links, semantic readback, version identity | Publication |
| Delivered and tracked | Correct files delivered; task states read back | Commit, push, or deployment unless separately done |

A task may have a narrower acceptance gate. A part-drafting task can close when
its complete draft and ledger are released. A chapter task that also requires
global reconciliation must stay active until that work is complete. Make those
contracts visible before parallel work starts.

Do not create a status that appears complete but means “another agent probably
finished it.” A queued message, a claimed issue, a cache file, and a reviewer
saying “looks good” without scope are not equivalent evidence.

A source segment can become usable before the whole extraction tool is polished.
This supports a practical pipeline: verify the first segment, start reading it,
and finish broader source checks in parallel when authorized. Do not begin an
unverified segment merely to keep a reader busy.

<a id="inventory"></a>
## Source inventory

### Build the chapter map from the book

Enumerate the real units before assigning work. Record:

- parts, chapters, and source order;
- numbering that restarts in each part;
- introductory material, prologues, epilogues, notes, appendices, profiles,
  case studies, principles, interviews, and bibliographies;
- source paths and fragment anchors;
- units that start inside a file or continue into another file;
- author headings versus editorial headings;
- each required unit's planned treatment.

Give every required unit one stable ID. A part-aware form such as `P02-C004`
prevents collisions when chapter numbers restart. Books without numbered parts
can use another declared scheme. Do not change stable IDs merely because an
English heading is improved.

Do not assume that every non-chapter item needs a full narrative summary.
State its disposition: summarized, integrated with a chapter, indexed as
reference material, treated as front matter, or excluded for an explicit reason.
If the user requested the whole book, silently omitting the epilogue is not an
acceptable disposition.

### EPUB structure

For EPUB, inspect both the package and navigation:

- `META-INF/container.xml` identifies the package document.
- The OPF manifest identifies resources.
- The OPF spine gives the reading sequence.
- EPUB 2 NCX or EPUB 3 navigation identifies parts, chapters, and fragments.
- HTML/XHTML content determines the actual text at those boundaries.

Compare physical files, manifest entries, and spine entries. Differences may
be legitimate assets, notes, non-linear resources, or malformed packaging.
Investigate their role instead of treating every difference as lost prose.

A navigation link to `chapter.html#second` can mark a second chapter in the
same file. A file absent from the navigation can still be a continuation of
the preceding chapter in spine order. A heading may appear in a file shared
with the first chapter of the next part. Preserve these relationships.

An anchor can occur on a block element, before a paragraph, or inside a
paragraph. Do not assume a rule learned from one EPUB applies to the next one.
If a chapter boundary falls inside a block, represent the two owned segments
without dropping or duplicating text.

### Other source formats

**Markdown or plain text:** check the actual heading hierarchy and separators.
Do not split on every number or repeated word. Code blocks, quotations, and
tables can contain false heading-like lines.

**PDF:** distinguish printed page labels from PDF page indices. Check multi-column
reading order, running headers, hyphenation, notes, tables, figures, and text
that is embedded as images. A page-count match cannot prove correct text order.

**Scanned pages:** record OCR uncertainty and inspect meaningful names, figures,
formulas, and damaged regions visually. Do not let a plausible OCR word silently
become a canonical name.

**HTML collection:** establish the intended order from navigation or a source
manifest. Directory sorting is not an editorial order. Check pages that have
no obvious incoming chapter link.

**Anthology or mixed work:** preserve author, essay, interview, case, or profile
boundaries. An assertion in one contributor's chapter is not automatically
the book editor's conclusion.

### Suggested source-map fields

These are a useful schema, not a mandatory filename or technology:

| Field | Purpose |
| --- | --- |
| Stable unit ID | Join source, summary, catalog review, and task |
| Part and chapter order | Exact intended sequence |
| Original heading | Source identity; keep separate from translated heading |
| Display heading | Target-language presentation |
| Start and end locator | Exact span, including fragments or page regions |
| Contributing files | Continuation proof |
| Text-block IDs | Bounded reading and claim citations |
| Source byte hash | Identity of original input |
| Extracted text hash | Identity of the declared reading representation |
| Block and byte counts | Diagnostic summaries |
| Disposition | Treatment of front matter, notes, non-text assets, or exclusions |
| Extractor identity | Reproducible method and meaningful version information |

Keep machine-derived identities separate from manually classified units.
A hand-written list is useful, but it must not be described as an independent
machine inventory.

<a id="extraction"></a>
## Extraction and provenance

### Preserve the original

Keep the original source unchanged. Extract into a clearly derived location.
A reader should be able to distinguish the original EPUB/PDF/HTML from a cache,
a draft, and a final artifact without reading a transcript.

Hash the original inputs before transformations. Retain the exact input set,
not only a total hash or count. If the source changes, identify which units
are affected before continuing.

Do not use broad cleanup commands in a directory that contains user material.
A generated-output directory can have a declared marker or manifest. Refuse an
unexpected output target rather than deleting unrelated files.

### Define the text universe

A reliable extractor accounts for the full source text it intends to preserve.

For HTML, visible content may occur in paragraphs, headings, list items,
definition lists, table cells, block quotes, preformatted text, captions,
footnotes, and math or image alternatives. A parser that handles only `p`
elements is acceptable only after proving that no relevant source text lies
outside those elements.

Avoid double counting nested text. A paragraph inside a block quote should not
be counted once as a paragraph and again as the complete block quote. Choose a
consistent ownership rule and verify it against the source tree.

Separate the categories of input:

- chapter narrative or argument text;
- structural headings and front matter;
- notes and reference material;
- empty blocks and self-closing elements;
- non-text assets with an explicit disposition.

Empty elements may contain no prose but still matter to an exact block ledger.
Do not let a greedy expression consume an empty element together with the next
nonempty paragraph. Do not silently move a part title into the preceding
chapter's narrative.

### Choose a representation

A source block can have an ID such as `P02-C004-B0037` with:

- source file and fragment or page locator;
- source order;
- owning chapter or declared non-chapter category;
- exact decoded text;
- a text hash and, where useful, raw source offsets.

For split blocks, add subsegment locators. For a table, preserve enough row,
column, header, and unit context that the values remain meaningful. A list of
numbers without its denominator or heading is not a faithful extraction.

Keep raw source bytes and the reading representation distinct. Declare any
normalization: decoding HTML entities, joining a PDF line wrap, excluding a
running header, or normalizing a known encoding. Do not call transformed bytes
“the original.”

Prefer established parsers or converters for the format. A small, source-specific
extractor can be appropriate when the structure is uniform. Do not spend a long
setup phase designing a universal publishing system before making the first
chapter safely readable.

### Unicode and text fidelity

Check encoding explicitly:

- decode input once and encode output once;
- preserve punctuation and meaningful spacing;
- handle numeric and named entities consistently;
- distinguish a real source character from a display error;
- retain nonbreaking spaces where exact text comparison requires them;
- do not turn a mixed-script source typo into a silent source correction.

Double-encoded metadata can look plausible in a JSON file while displaying
as garbled text. Check a real non-ASCII title and a paragraph at the terminal
or consumer boundary. A success exit code does not prove correct encoding.

A text-byte count must count text bytes, not a cache's header, paragraph IDs,
path fields, or JSON syntax. Name different quantities clearly:

- source-file bytes;
- decoded prose UTF-8 bytes;
- emitted cache-file bytes;
- paragraph or logical-block count.

Do not add these quantities as if they used the same unit.

### Bounded reading interface

Provide a way to read a named chapter and a bounded range of its blocks.
The reader must know the first and last block returned and the chapter's total.

Choose slice size based on actual text size, not only paragraph count. One
paragraph can exceed a tool's output budget. Split that paragraph by declared
character or token spans if needed, without losing its parent locator.

Check for truncation markers, output caps, incomplete closing lines, and a
missing final block. A command that succeeds but truncates its output has not
supplied a complete reading range.

Context overlap can help reading, but mark overlap as repeated context rather
than new coverage. A range ledger should prove that the union covers the
chapter and that no gap is hidden by overlapping requests.

<a id="source-verification"></a>
## Independent source verification

### Verify more than the extractor's own counters

A useful verification chain checks different failure modes independently:

1. Derive the expected chapter identities and order from authoritative
   navigation and reading order.
2. Independently enumerate the relevant source text or blocks.
3. Assign each source segment to exactly one declared owner.
4. Compare expected and produced identities and order.
5. Compare extracted content with the declared source representation.
6. Compare emitted cache content, IDs, source fields, and order with that
   representation.
7. Check input hashes and the exact source-file set.

The original parser and its verifier should not share the same unexamined
assumption. For a complex EPUB, a second parser or independent DOM/XML traversal
can reveal text that a paragraph regex misses. For a small plain-text book,
a focused independent boundary review may be enough. Match verification to
the actual risk.

Counts are useful alarms, not proof of identity. Two output chapters can have
the expected total while one is duplicated and another is absent. A same-size
cache can contain a changed digit or name.

### Exact coverage

Let the source segments be `S`. Every segment must have one declared owner:
a chapter, front matter, notes, or another justified disposition. Verify:

- no source segment is unowned;
- no segment has two owners;
- no output segment lacks source provenance;
- chapter output follows source order;
- the expected chapter identity set equals the actual identity set;
- each expected identity occurs exactly once.

For text stored in blocks, compare block IDs and content hashes in order.
A set comparison alone cannot detect a reordered narrative. For split segments,
verify that their union reproduces the source span without overlap or gaps.

The exact source set includes the inputs needed to reproduce the book order.
Do not forget to record the package and navigation documents when they control
the extraction.

### Targeted edge checks

Inspect the cases most likely to break the chosen extractor:

- several chapters in one file;
- a chapter across files that lack their own navigation item;
- a chapter fragment inside a paragraph;
- a short chapter next to a part title;
- empty/self-closing elements;
- nested lists, tables, notes, and captions;
- unusual Unicode or entity encoding;
- final paragraphs and final files;
- image-only pages or diagrams with meaningful captions.

Check the first and last real text in each exceptional span. Do not rely only
on the navigation label.

### Corruption rejection

When building reusable extraction verification, test a meaningful rejection.
For example, copy a small cache to an isolated fixture and change a digit or
letter without changing byte length. The verifier should reject it.

Also consider a swapped pair of blocks, a missing final paragraph, a duplicated
chapter ID, and a false source field. These tests establish observable behavior;
they are stronger than checking that the verifier prints the word “pass.”

Never corrupt the live original source or a reader's active cache to run the
test. Keep the fixture isolated, restore or remove only files the test owns,
and state what the test proved.

### Report the limit honestly

Source verification proves that the reader received the intended source text.
It does not prove that the reader understood it or wrote a faithful summary.

Record both the mechanical result and any semantic source-structure review.
Keep the exact verifier inputs available through acceptance. A count without
its identity set, or a screenshot of a success message without the checked
files, cannot reproduce the result.

<a id="reading-loop"></a>
## The chapter reading loop

Use this loop for each source unit within the assigned sequence.

### Before reading

1. Confirm the chapter ID, exact source span, and last completed range.
2. Read the relevant current catalog entries and unresolved questions.
3. Check whether inherited drafts or catalogs are trusted, provisional, or
   awaiting a requested re-verification.
4. Identify what the previous chapter established. Keep narrative time and
   later knowledge separate.
5. Confirm the task owner and the acceptance gate for this unit.

Use focused searches and sections. Do not reread the entire growing catalog
for every paragraph. The obligation is to consult relevant knowledge whenever
a new fact appears, not to consume all prior prose repeatedly.

### During reading

For each important new fact or claim:

- search the existing entity, event, concept, or issue;
- compare the new passage with the existing scope and time;
- add a new record or update the owning record;
- attach the chapter and exact locator;
- state whether the passage reports, observes, argues, infers, or revises;
- preserve the earlier version when it describes a real earlier state;
- open or revisit a continuity/claim flag when there is a real comparison to make.

If a name seems new, check grammatical case, title, spelling variation, and
context before creating another person or place. If a figure changes, compare
units, date, population, speaker, and whether the source revised an estimate.

Do not postpone all catalog work until the end of the book. That turns the
catalog into an after-the-fact summary and loses the chance to catch drift while
reading.

### After reading

Write the chapter summary from the complete source and its checked catalog
updates. Then perform a chapter review:

- all intended source ranges were read;
- all important scenes or argument steps are represented;
- names, roles, figures, dates, and causal claims are supported;
- new and revised catalog entries are linked;
- open questions were revisited;
- resolved items have changed status;
- future revelations have not been imported into earlier certainty;
- every local reference points to a real target;
- the chapter's current state is clear.

Persist the chapter review before moving to the next chapter in that reading
sequence. Its record can be short. It must describe actual work, not a
pre-filled checklist.

### A chapter is not a fixed length

Use enough prose to preserve the chapter's purpose and important content.
A short bridge or closing fragment may need much less space than a long trial,
battle, case study, or methodological chapter.

Do not make every summary the same length for a neat word-count table. Do not
let a lower word count become proof of omission or a high word count become
proof of completeness. Review the source-to-summary relationship.

A good summary removes repetition and incidental phrasing. It preserves the
facts on which later events, arguments, or contradictions depend.

<a id="catalog"></a>
## Catalog design and maintenance

Use the [knowledge-catalog skill](../knowledge-catalog/SKILL.md) when a durable
catalog is required. Apply its source ownership and verification principles to
the book. Do not copy an operational infrastructure taxonomy into a novel.

### Keep the smallest useful catalog

A typical fiction catalog can have:

- an index and reading conventions;
- a source map;
- characters and relationships;
- places, political control, and routes;
- timeline and events;
- institutions, technology, beliefs, and world rules;
- a continuity and uncertainty register;
- a chapter-review ledger;
- isolated segment ledgers when parallel work is authorized.

A nonfiction catalog can replace or extend those topics with:

- concepts and definitions;
- the argument map;
- claims, evidence, and limitations;
- methods, models, and procedures;
- case studies, examples, people, and organizations;
- repeated or revised claims;
- a source-reference map.

Do not create a separate file for every noun. Split a record when its size,
independent use, or maintenance needs justify it. Keep an index that lets
another reader find the owning record without opening every file.

### A useful fact record

A record needs enough structure to prevent unsupported merging:

| Field | Meaning |
| --- | --- |
| Stable ID and canonical name | Identity used by summaries and other records |
| Aliases or source variants | Proven alternate names, titles, or spellings |
| Fact or claim | A concise statement, not a copied chapter summary |
| Evidence class | Observation, report, assertion, inference, or other defined class |
| Source locator | Chapter and paragraph/page/region |
| Narrative or argument scope | When and under what conditions it applies |
| Earlier/later state | What changed, and where |
| Related records | Relationships needed to understand the fact |
| Open concern | Exact unresolved comparison, if one exists |

Not every entry needs every field as a visible table. The information can be
clear prose with stable anchors. The schema is a discipline for the claim,
not an excuse for repetitive boilerplate.

### Preserve change without preserving errors

When a character changes office, record the old and new offices with their
source times. When a later chapter reveals that a death was staged, retain the
earlier report and change the current interpretation.

When a summarizer made a mistake, correct it across affected outputs. Do not
preserve that mistake as a second valid story state. A duplicate country caused
by an inflected name is a catalog error, not a new country or a book
contradiction.

Maintain a stable anchor when practical. If an anchor changes, update inbound
references or preserve an unambiguous compatibility anchor. An alias anchor
does not mean two distinct entities exist.

### Chapter reviews and operational state

A chapter-review entry records content work: consulted records, source ranges,
new facts, revisions, and flags resolved or opened. Task starts, agent restarts,
temporary failures, and process logs belong in the work tracker or activity
record.

Use the live catalog skill's frontmatter and link rules. Narrative records
should not pretend to be deployed operational systems. Where a concept file
requires `type`, `title`, `description`, `resource`, `tags`, and `timestamp`,
supply those fields with the appropriate narrative or analytical meaning.

### Final relevance review

After the ending or conclusion, revisit the whole catalog:

- Does every main entity have its final known state?
- Are earlier beliefs still labeled as earlier beliefs?
- Did later evidence resolve a supposed mystery?
- Did a changed office, border, plan, or definition leave an obsolete entry?
- Are local parallel ledgers consistent with the central conclusion?
- Are deliberate deception and source errors kept distinct?
- Are genuinely unknown outcomes still unknown?
- Do summaries link the correct identity and version of a claim?

Do not erase a meaningful unresolved issue merely to make every status green.
Do not leave an explained issue open merely because its first entry said
“mystery.”


<a id="fiction"></a>
## Fiction summaries

### Preserve the narrative arc

For each chapter, identify the important elements that actually occur:

- the setting and initial situation;
- the viewpoint and what that viewpoint knows;
- the actors, motives, and relationships relevant to this chapter;
- the events and decisions in causal order;
- changes of power, allegiance, knowledge, location, or material conditions;
- consequences and the chapter's endpoint;
- meaningful open questions and links to prior facts.

Do not turn the summary into an inventory of every gesture. Keep details that
explain later actions, characterize a central relationship, establish a world
rule, or matter to a continuity comparison.

The chapter's moral argument can be important without being objective truth.
Write “the commander argues that humiliation will deter war,” not “humiliation
deters war,” unless the source actually establishes that result and its scope.

### Preserve who knows what

Use precise verbs:

| Source situation | Suitable summary language |
| --- | --- |
| A sentence is pronounced | “The court sentences her to death.” |
| A broadcast claims the sentence was carried out | “The broadcast announces her execution.” |
| The narrator sees an apparent hanging but loses consciousness | “He believes the hanging has begun; the immediate outcome is unclear.” |
| A later chapter shows the person alive | “The later return reveals that the announced death was staged.” |
| A witness admits other killings were real | “The rescue does not establish that every execution was false.” |

A later revelation can change the catalog's interpretation while the earlier
summary still follows the reader's knowledge at that point. Make the temporal
boundary visible. Do not retroactively make an earlier narrator know the
secret, and do not leave the final catalog asserting the secret victim is dead.

### Viewpoint and retrospective narration

A first-person narrator can combine remembered experience with later
understanding. Distinguish:

- what the narrator perceived at the time;
- what the narrator later learned;
- what the narrator now infers;
- what another character deliberately caused the narrator to believe.

Negation and counterfactual statements need care. “I could not have foreseen
what followed” must not become “he already senses the later plan.” A literary
foreshadowing effect for the reader does not prove foresight by the character.

Do not infer a prior death sentence merely because someone seems certain that
he will die. Conversely, a formal sentence is a fact even if its execution is
later suspended or revealed as a deception.

### World rules and speculative science

Record what the story demonstrates separately from its proposed explanation.

A scientist's theory about another world is a reported theory. A character
seeing coherent images is an observation within the narrative. Identifying
those images with a named real-world city, historical event, or planet may
still be an inference.

A later time ratio, new device, or revealed ability must not be inserted into
an earlier chapter as already known. Track:

- first claim;
- first demonstrated effect;
- stated limits;
- who had access to the information;
- later additions or revisions;
- unresolved mechanisms.

If an apparent explanation requires a character to know a theory before the
source says they learned it, keep that information gap visible.

### Endings and frames

Read the actual final chapter and any framing material. Publicity copy can
simplify an ending or state an interpretation more strongly than the narrative.

Be precise about who enters a vehicle, chamber, room, or new world. Distinguish
a plan to depart from the observed departure. Do not carry the intended
traveler through a final reversal by habit.

Record where the account is being told, to whom, under what constraints, and
what the narrator may know about events left behind. An opening diplomatic
meeting is not a completed agreement. Physical possession of a device or
manuscript is not the same as an agreed future transfer or demonstrated ability
to reproduce its technology.

Do not invent a final rescue, reconciliation, recovered memory, political
settlement, or future history that the ending leaves open.

<a id="nonfiction"></a>
## Nonfiction summaries

### Separate thesis, support, and recommendation

A nonfiction chapter summary should preserve the argument, not merely list
topics. Identify:

1. the question or problem;
2. the central claim;
3. definitions and assumptions;
4. the evidence or examples offered;
5. the reasoning that connects evidence to the claim;
6. qualifications, counterarguments, and limits;
7. the recommendation or conclusion;
8. the chapter's role in the larger book.

A chapter may teach a method, narrate a case, conduct a thought experiment,
argue a thesis, or summarize a field. Match the summary to that function.

Do not force every chapter into “thesis, three lessons, takeaway” when the
author's structure is different. Do not infer a practical recommendation
from a descriptive passage that gives none.

### Evidence classes

Keep these distinctions explicit:

- an author's assertion;
- a personal anecdote;
- a historical or business case;
- a study the author cites;
- a model or thought experiment;
- a measured result;
- an extrapolation;
- a recommendation based on values or tradeoffs.

A vivid case does not become a controlled experiment through concise wording.
A cited study does not automatically support a broader population, longer
time horizon, or different outcome.

Record meaningful study details where the argument depends on them: population,
sample, time period, comparison, outcome definition, uncertainty, and the
source's stated limitations. Do not manufacture methodological detail absent
from the book.

### Concepts and definitions

Track the definition as the author uses it. A familiar term may have a special
meaning in this book. Record later narrowing, broadening, or a switch between
technical and ordinary use.

Keep a concept's definition separate from its examples and prescriptions.
Cross-link repeated concepts rather than copying the same definition into
every chapter record.

For a method or procedure, preserve the order and prerequisites. Do not remove
a caution that makes the method valid. “Apply the technique only after checking
condition A” must not become an unconditional instruction.

### Claims and factual checking

A summary should accurately represent the book. If the user also wants a
fact-check, create a separate evidence layer for external sources. Identify
what the book says, what the external source supports, and what remains
disputed. Do not silently rewrite the author into agreement with a later study.

Treat conflicting figures with the same care as fictional continuity:
population, denominator, time, currency, measurement method, edition, and
revision may explain the difference. A chapter can revise an earlier estimate
without contradicting itself.

An argument can have an ethical tension, an unsupported inference, a changed
scope, or a formal contradiction. These are different findings. Explain the
specific reasoning problem rather than using “inconsistent” as a catch-all.

### Preserve the conclusion's limits

Check whether the final chapter synthesizes, changes, or qualifies earlier
claims. Update the catalog accordingly. Do not leave a tentative early proposal
as the book's final recommendation after the conclusion rejects or narrows it.

Keep recommendations separate from demonstrated outcomes. A proposed policy,
promised benefit, or forecast is not an accomplished result.

<a id="translation"></a>
## Translation and identity

### Canonical names

Choose a consistent target-language form based on the source's actual identity.
Prefer the nominative or citation form where grammar provides one.

A name can vary because of:

- grammatical case;
- plural or possessive form;
- transliteration convention;
- title or rank;
- nickname or pseudonym;
- a genuine source spelling variant;
- OCR or encoding damage;
- two different people with similar names.

Check role, relationships, location, and event context before merging or
splitting records. An inflected country name is not a new country. Two officials
with the same given name are not necessarily one person.

Keep a simple identity key for a large cast. It can record the canonical name,
source variants, stable anchor, first appearance, identifying role, and exact
evidence. Do not turn spelling guesses into canonical facts.

### Editorial normalization versus source variation

Normalize a draft's inconsistent transliteration once the source is checked.
Update summaries, central records, local ledgers, and inbound anchors together.

When the source itself uses two spellings for the same identified person, retain
that evidence. Use a consistent display name and record the source variant as
editorial evidence. Do not correct the original file.

A shared English spelling is an editorial choice, not proof that the source
uses that spelling. Do not describe a transliteration decision as a plot alias.

### Referents, negatives, and modality

Check what a pronoun, date, or number modifies.

- “They met twelve years ago” does not establish twelve years of marriage.
- “He orders the commander to wait” does not mean both opposing commanders wait.
- “She nearly faints” does not mean she loses consciousness.
- “He may have been among the crowd” does not establish membership.
- “I did not know” must not become a confident retrospective explanation.
- “The epidemic has not reached the city” may differ from an earlier report of
  isolated cases; inspect how the source uses “epidemic.”

Preserve modal force. Possibility, suspicion, expectation, promise, intention,
order, attempt, and completion are separate states.

### Titles, ranks, and institutions

Keep titles at their source time. A later title may reflect promotion,
demotion, a different naming system, retrospective shorthand, or an error.
Do not assume the cause.

Compare direct appointment passages with later recollections. A source that
directly promotes an officer from major to colonel can conflict with a later
memory calling that officer lieutenant colonel during the same operation.
Record the mismatch without silently rewriting either passage.

Translate an institution's name consistently, but do not impose an equivalent
from a real legal or political system unless the source supports it.

<a id="continuity"></a>
## Continuity and claim reconciliation

### Start with a comparison, not a verdict

A useful flag answers:

- What exactly is the earlier claim?
- What exactly is the later or conflicting claim?
- Are they about the same entity, time, event, scope, and unit?
- Who says each thing, and how do they know?
- Is one passage a plan, report, recollection, accusation, or observation?
- Does later evidence explain the difference?
- What can be concluded without inventing a cause?

Record both citations before classifying the finding. A flag with only one
passage is often a question, not yet an inconsistency.

### Classification guide

| Class | Meaning | Example of a careful conclusion |
| --- | --- | --- |
| Confirmed numerical discrepancy | Stated quantities do not agree under the source's own units | “The quoted calculation gives 40,000 units; the judgment awards 2,000,000. No conversion is supplied.” |
| Source-description discrepancy | Two source accounts describe the same fact differently | “The earlier appointment names a different rank from the later recollection.” |
| Possible continuity error | A plausible conflict remains, but scope or context is incomplete | “The aircraft count changes without a stated detachment or reinforcement.” |
| Chronological tension | Event order, elapsed time, dates, or labeled days may conflict | “The adjournments appear to produce an extra day relative to the stated day number.” |
| Attribution or dialogue problem | A speaker or name assignment appears doubtful | “The speech addresses the apparent speaker by name; attribution is uncertain.” |
| Character claim or deception | In-world claims conflict with observed or later established facts | “Official victory reports conceal the retreat.” |
| Retrospective compression | A later account may combine a longer sequence | “The capture is recalled as part of the army's collapse, though the earlier scene gives a narrower setting.” |
| Deliberate mystery or unresolved explanation | The source invites or leaves a question without enough evidence | “The precise warning is confirmed, but the information source is not established.” |
| Ethical or policy tension | Stated goals or practices pull against one another | “The regime rewards profitable combat while claiming to make war repulsive.” |
| Editorial or conversion artifact | A spelling, encoding, heading, or source-layout issue | “The same official's name has two source spellings.” |
| Draft or catalog error | The summarizer introduced the conflict | “A case form was mistaken for another country; the duplicate record is corrected.” |

Use “deliberate mystery” only when the narrative supports that reading, or label
it as an interpretation. Not every unstated mechanism is an intentionally
designed mystery.

A confirmed discrepancy does not establish its cause. It may be an authorial
slip, a character's misquotation, a publication error, or a deliberate falsehood.
Do not claim a cause the source does not provide.

### Status guide

Keep the current outcome separate from the classification:

- **Open:** a specific comparison remains unresolved.
- **Partly resolved:** later evidence explains part of the question; state
  exactly what remains.
- **Resolved by later evidence:** record the resolving passage.
- **Resolved as draft error:** correct all affected artifacts; do not present
  the error as a flaw in the book.
- **Retained ambiguity:** the complete source does not settle the question.
- **Confirmed discrepancy retained:** both sides remain as source evidence;
  the summary does not repair the book.

Do not force every flag into a resolved state. Do not leave a known deception
as an unexplained mystery after the book identifies it.

### Reconcile in source order

For each new chapter, revisit relevant earlier flags. When parallel parts are
merged, this is an explicit central task, not an assumption that each isolated
reader already knew the ending.

Later revelations can change several records at once. A staged execution can
affect the character's status, the timeline, the legal institution record, the
narrator's reliability notes, and multiple chapter summaries. Check all those
owners. Update local ledgers too; final links must not lead to stale facts.

### Do not manufacture author errors

Before calling a difference an error, test reasonable source-grounded
distinctions:

- changed plan versus remembered plan;
- isolated cases versus a widespread epidemic;
- residential buildings versus headquarters;
- territory conquered versus territory still needing occupation;
- a preliminary estimate versus a final count;
- a nominal office versus actual power;
- an order versus its implementation;
- possession of equipment versus a negotiated transfer agreement;
- a speaker's allegation versus the narrative's established event.

Do not invent a distinction solely to rescue the source. If no passage supports
it, retain it as a possible explanation, not a resolution.

<a id="numbers"></a>
## Numbers, dates, and chronology

### Recalculate before repeating

When a numerical detail matters, record the factors, units, conversion, and
stated result. Compute the result independently.

For example, a fictional payment rule might state:

- 2,000 containers;
- 20 units per container;
- 1 gold credit per unit;
- an award of 2,000,000 credits.

The product is 40,000 gold credits. Before labeling a discrepancy, check whether
gold credits and paper credits have a stated conversion. If the book treats
them as the same unit and allows payment in either form, the factor-of-fifty
difference remains. Preserve the narrated award and flag the calculation.
Do not silently change the story's award to the computed number.

Arithmetic checks should also confirm consistent components. If two hospitals'
admissions, survivors, and deaths add correctly, do not flag them merely
because a nearby calculation is wrong.

### Use exact denominators

A percentage requires a population and a time. Distinguish:

- early regional returns;
- an observer's estimate;
- an official final total;
- votes cast versus eligible population;
- several questions on one ballot;
- a public referendum versus a private or institutional vote.

Do not turn an estimated eighty percent in one region into the final national
result. Do not merge four separate ballot questions into one approval score.

For nonfiction, distinguish percentage points from percentage change, relative
risk from absolute risk, and the sample from the population the author discusses.

### Maintain three clocks

Track these separately when relevant:

1. **Event time:** when the action happened in the story or history.
2. **Narration or argument time:** when a speaker recalls or describes it.
3. **Reader knowledge time:** when the text reveals the fact.

A flashback or later memoir can move between them. A later-added scientific
time ratio must not be treated as knowledge available to an earlier character.

Build a small chronology constraint table rather than inventing exact dates:

| Source | Constraint | Type | Implication or limit |
| --- | --- | --- | --- |
| Chapter A | Meeting occurs Thursday evening | Explicit day | Next dawn is the following day |
| Chapter B | “First months of the war” | Approximate duration | More than the opening night; exact date absent |
| Chapter C | “Tomorrow the defense begins” | Relative sequence | Check the next scene and any intervening adjournment |
| Chapter D | The session is called “day three” | Labeled day | Compare with the actual sequence; do not silently renumber |

Count hearings and adjournments carefully. Establish whether the source counts
preliminary procedure as a trial day. Repeated day labels may be a true
inconsistency, but the distinction must be checked.

### Compare ranges and counts by identity

If a force estimate of 180–190 thousand becomes a later quotation of
170–180 thousand, preserve the difference and identify the speakers. It does
not automatically change a separate exact surrender count.

If a convoy changes from twenty-four to twenty to twenty-two aircraft, look
for detachment, losses, arrivals, or a narrower subset. If the source supplies
none, flag the unexplained sequence. Do not invent missing aircraft.

Treat generation counts and long historical intervals as a chronology problem,
not a casual impression. Check whether the wording means direct generations,
all descendants, a dynastic ordinal, or a religious claim before calculating
an average interval.

### Machine-check reporting totals

Derive chapter, paragraph, and review totals from the source map or exact
review rows. Do not rely on mental addition in progress messages. A report
that lists every correct range can still have an incorrect total.

If a total is wrong but the ranges are correct, correct the total and state the
scope of the error. Do not imply that a whole chapter was unread when only
the report's arithmetic was wrong.

<a id="parallel"></a>
## Parallel work

### Choose the right boundary

Parallelization can improve speed after the source structure is known. It
also creates a risk that isolated readers invent context or overwrite shared
facts. Use it only when allowed by the current user and project instructions.

Useful independent units include:

- source extraction and validation;
- complete parts or groups of consecutive chapters;
- independent source review of completed parts;
- final catalog reconciliation;
- a requested derivative such as a website or PDF.

Keep reading sequential within an assigned narrative or argument segment.
Do not split a dense scene at arbitrary token limits among readers and assume
the union is a coherent interpretation.

If the user requires strictly sequential whole-book reading, preserve that
requirement until they change it. When they later authorize parallel work,
update the durable contract and explain how shared knowledge will still be
reconciled.

### Separate local evidence from central knowledge

A safe pattern has:

- one draft and one fact ledger per segment;
- one owner for each active file;
- a shared catalog visible for consultation;
- provisional status for facts not yet reconciled with preceding segments;
- one central merger who integrates segments in book order;
- independent reviewers with explicitly different source scopes.

A parallel reader consults the current catalog and their own ledger for each
new fact. They must not assume that a missing prior-part fact is a contradiction.
They record the dependency for the ordered merge.

The merger does not simply concatenate ledgers. The merger checks identity,
time, scope, aliases, causal qualifications, prior flags, and later resolutions,
then updates the central records and earlier references where needed.

### Ownership contract

Each delegate needs:

- exact task and source range;
- files they may change;
- files owned by others;
- the model and memory restrictions that apply;
- source and catalog authority;
- output format and relative-link base;
- full-read and chapter-review requirements;
- acceptance evidence and a stop boundary;
- how to report a material correction;
- who owns tracker writes and external reports.

Tell delegates they are not alone and must preserve other work. Avoid a prompt
that says “do the same as everyone else” without defining ownership.

Do not make all readers write the central character file at the same time.
Do not let a reviewer patch a draft while its author is still revising it
without a coordinated transfer.

### Release and freeze

A release message should identify exact files, complete source ranges,
checks, remaining concerns, and the next owner. After release, the old owner
stops edits.

A reviewer who finds a later issue sends it to the current owner. Do not wake
a former writer to edit released files without checking ownership. A bounded
handoff can transfer them back, but it must be explicit.

When the central merger finishes, freeze the relevant drafts and catalog for
final assembly. Changes after that point require a named owner, a defined
correction, and a new readback of affected output.

### Pipeline without creating a bottleneck

Start with a usable verified source segment. Let readers proceed while the
source owner finishes wider checks. Do not let optional extractor polish
block every reader for a long period.

Review completed sections while writers finish later sections when safe.
A final reviewer can begin reading a provisional assembly, but must read back
the final version and every changed passage.

If one review lane becomes the critical path, reassign a clear remaining
segment to an authorized available reviewer. Update both ownership and tracker
scope. Do not let two reviewers both think they own the same remaining chapter,
or leave a gap because each thinks the other covered it.

Keep the coordinator responsive. Ask a stalled owner for evidence of progress,
the concrete blocker, the next action, and a bounded completion condition.
Do not respond to a stalled extractor by launching unrelated investigations.

<a id="handoffs"></a>
## Handoffs, models, and recovery

### Durable handoff package

A new reader or reviewer should be able to continue from artifacts:

- current task contract and restrictions;
- exact source identity and source map;
- last verified chapter/range;
- current owned files and their release state;
- the nearest relevant catalog records;
- the latest bounded work checkpoint;
- material open findings and exact evidence;
- the next concrete action.

Chat history can help, but it is not the only record. Do not make recovery
depend on remembering a long conversation or reading an append-only comment
stream.

Do not describe a normal same-context reread as a fresh-context recovery test.
State whether recovery was a real compaction resume, a new-context handoff, or
an independent review.

### Model changes

Honor explicit model constraints. If the operator changes the required model,
record which outputs were produced under the earlier model and what must be
reverified. Do not claim the old work was independently checked merely because
the new model read the old model's report.

A re-verification can require:

- re-deriving source structure and content checks;
- reading original passages again;
- checking inherited summaries and catalog claims;
- validating review findings against the source;
- applying corrections and reading them back;
- binding the proof to the current files.

Use the actual tool's delegation contract. Some harnesses allow a full-context
fork only with the parent's model; an explicit model override may require a
fresh-context child. In that case, supply a bounded task brief and durable
artifact pointers. Do not pass incompatible fork/model arguments or assume
that a newly selected model received the full conversation.

Do not claim that a parent chat's model changed unless the harness actually
supports that change and it occurred. Selecting a model for a delegate does
not by itself change the coordinator.

### Auxiliary models

An auxiliary classifier can help a real bounded decision, such as proposing
duplicate-name candidates for source review. It cannot replace reading the
source or establish the truth of an ambiguous event.

Use one only when authorized and useful. Follow any user condition to explain
its purpose, data, and limits in an approved channel before the call. Do not
send private source text or credentials outside the permitted scope. Report
the use and distinguish its suggestion from independent evidence.

Do not call an auxiliary model merely because it is available or because an
older workflow normally does. A direct source check may be faster and more
reliable.

### Environment and path recovery

A renamed repository can leave a tool's default working directory stale.
Confirm the real path once and use it explicitly. Do not waste a long period
probing unrelated shells or profiles when the task's live directory is known.

If an external tool call or agent session fails, recover the bounded task:
inspect existing owned artifacts, preserve successful work, state the blocker,
and resume the next needed operation. Do not restart the entire book or
silently abandon a reader's pending work.

If a prohibited memory tool would usually be used, omit it. Keep permitted
durable context in the source map, catalog, tracker, and review evidence.

<a id="tracking"></a>
## Beads and current work state

Use the live [Beads skill](../beads/SKILL.md) when the project or user requires
Beads. This section adds book-specific coordination; it does not replace the
tracker's authority, mode, ownership, or relationship-readback rules.

### Plan independently verifiable work

An epic can hold the complete deliverable contract. Children should represent
claimable work, not an automatic tree for every file.

If the user requests chapter Beads, create one per required chapter from the
verified source inventory. Match exact IDs and order. Add supporting tasks
for source mapping, drafting segments, catalog reconciliation, introduction,
reviews, assembly, and delivery only when these are independently owned or
verified.

Do not create an unnecessarily large tracker tree for a brief synopsis.
For a long book, chapter evidence still needs an exact ledger even when the
tracker uses larger segment tasks.

Define the gate of each task before execution. For example:

- a part-draft task closes after all assigned source is read and the complete
  draft and local ledger are released;
- a chapter acceptance task closes after its stated catalog and review gates;
- a final assembly task closes after the actual final artifact passes its checks;
- a review task closes after findings are fixed or explicitly retained and
  corrected artifacts are read back.

Dependencies should represent real work order. Do not add parent-to-child
blocking edges that make the parent wait on itself through descendants. When
parallel scope changes, update contracts and dependencies deliberately.

### One tracker owner, current states

Declare who writes tracker state. Delegates can report evidence to a
coordinator, but that coordinator must update the tracker promptly.

At each material completion milestone:

1. Inspect the actual owned artifacts and acceptance evidence.
2. Check the task's current status, assignee, and dependency state.
3. Close the task if its complete contract is satisfied.
4. Read back the stored state.
5. Reconcile related parent/child status.
6. Then report the milestone as complete.

Do not leave dozens of completed tasks open while the final file is already
being delivered. This is a coordination defect, not harmless paperwork.
Conversely, do not close unfinished acceptance work to make the dashboard
look clean.

If drafting is complete but global reconciliation remains, report both facts
and the exact remaining owner. Use an accurate phase checkpoint or separately
scoped tasks rather than calling everything either “open” or “done.”

### Ownership and dependency failures

A rejected close or reassignment is evidence of a state boundary. Do not
immediately add a force flag.

- If another active owner holds the task, coordinate release or reassignment.
- If a task is blocked, verify whether the dependency is actually complete.
- If the old agent was explicitly stopped, use the tracker's lawful reclaim
  or handoff mechanism with current authority.
- If a coordinator acts on behalf of a named executor, make that delegation
  explicit; do not invent an actor identity merely to bypass a claim check.
- Never force-close a task whose acceptance remains incomplete.

Use the command's current help when the required ownership operation is
unclear. Do not alter unrelated dependencies or reinitialize the database to
escape a closeout problem.

### Bounded state, not history replay

Keep stable task requirements in the contract and one current replaceable
checkpoint for resumable work. Use exact issue IDs for mutations. Keep reading
ranges, artifact pointers, current owner, next action, and blockers concise.

Do not write a comment because an agent started, resumed, or was compacted.
Use an exceptional review comment when a finding changes the plan, or a handoff
record when a real boundary needs durable explanation. Keep routine progress
out of append-only history.

Project JSON before it enters model context. Verify the actual response shape;
some commands return an array and others an object. If a mutation succeeded
but the local projection failed, read back the target before retrying the
mutation. Do not create duplicates because a display pipeline failed.

Keep pipeline failure status. A successful JSON formatter cannot turn a failed
tracker command into success.

### Final tracker reconciliation

Before saying the project is complete:

- compare required chapter IDs with the chapter task map where one exists;
- inspect every required child's status through bounded queries;
- close acceptance-passed children that were left behind;
- leave genuine incomplete work accurately active with a concrete next action;
- close the parent only when all required children are closed;
- read back the parent and remaining open/in-progress counts.

Scope the count. “No open tasks in this epic” is different from “no open tasks
anywhere in the repository.” Do not claim the broader statement without
checking it.


<a id="review"></a>
## Independent semantic review

### Give the reviewer a real comparison

A reviewer needs the original source or checked source representation, the
actual draft, the relevant catalog records, and a clear scope. Do not give only
the writer's conclusions and ask whether they sound correct.

For a substantive book, assign exact consecutive chapter ranges. State whether
the reviewer must read all source in that range or perform a narrower targeted
check. Never describe sampling as a complete source review.

The review should test:

- important scene or argument coverage;
- actor, speaker, and viewpoint attribution;
- names, aliases, roles, places, and relationships;
- numbers, units, dates, duration referents, and chronology;
- causal and motivational claims;
- observation versus report, inference, promise, or outcome;
- the scope of a later revelation;
- continuity classification and current status;
- source citations and their actual relevance.

A review is not a contest to find a flaw in every chapter. A chapter can pass.
Avoid cosmetic changes that obscure whether a factual correction was needed.

### Review completed work without blocking the pipeline

A reviewer can inspect completed chapters while the writer works on later
ones. Confirm that the draft and ledger section are complete before judging
them. Do not report a half-written paragraph as a final omission.

If a reader continues to own the file, send the finding to that reader and
the catalog owner. If the file has been released, send it to the new owner.
The reviewer should not create a concurrent writer unless that edit ownership
is explicitly assigned.

A review finding should contain:

- affected chapter and output location;
- exact source passage or locator;
- the current claim;
- why it is inaccurate or too strong;
- the smallest supported correction;
- its effect on related catalog or summary records;
- resolution state and later readback.

### Read back corrections

A writer's acknowledgement is not proof that every affected occurrence was
fixed. Read the corrected draft and related ledger/catalog entries. Search
for stale variants where the error was duplicated.

Do not convert the review report into a replacement source of truth. It points
to the source and the corrected artifacts.

If the issue is a genuine source inconsistency, the correction may be to the
classification or qualifier rather than to the narrated facts. The summary
must not “fix” the novel's arithmetic by changing the narrated award.

### Review the whole book after local reviews

Local reviews can all pass while cross-part errors remain. A final whole-book
review checks:

- the introduction's account of the setting and themes;
- the complete sequence and ending;
- consistent identities and spellings;
- early and late versions of ranks, family histories, dates, and captures;
- what a later revelation actually resolves;
- whether a catalog retains obsolete unknowns;
- whether the final source still leaves questions unanswered;
- whether all local ledgers agree with central dispositions;
- whether assembly dropped or altered a corrected passage.

This review does not necessarily need another full raw-source reread of the
entire book if independent source reviews already covered it. It does need a
complete read of the final summary and catalog, with exact source checks for
new cross-book questions.

### Report scope and remaining limits

A useful review report names the exact chapter IDs and source ranges, files
reviewed, findings, correction readbacks, and final version. It states what
was not reviewed.

Keep mechanical and semantic evidence separate. Link checks do not prove plot
accuracy. A full semantic source review does not prove a later generated
website has working navigation.

Do not write “all clear” when a required correction has only been sent to
another agent. Mark it pending until the changed artifact is checked.

<a id="assembly"></a>
## Assembly and final-version control

### Keep one canonical prose source

When the user asks for one Markdown document, deliver one clear canonical
document. Part drafts and catalog ledgers can support production, but they are
not competing final summaries.

Assemble from accepted chapter drafts in the source map's order. Include the
requested introduction and any required front/back material. Keep the chapter
ID independent of the displayed heading.

An introduction can explain:

- author, title, selected source, and scope;
- setting or subject;
- narrator or argument frame;
- central conflicts or questions;
- how to use the catalog;
- spoiler scope;
- the status of editorial headings and translations.

Do not write an introduction that asserts the final origin, solution, or policy
outcome more strongly than the source. A publicity blurb is not a substitute
for checking the ending.

### Avoid stale assemblies

A common failure is to correct a part draft but leave the assembled document
unchanged. Make the build relationship explicit and rebuild after accepted
corrections.

A partial assembly should be clearly labeled. Remove every draft banner,
progress count, and unfinished marker only when the real final gate passes.
A verifier should reject the actual draft markers used by the project, not
only generic words such as “unfinished.”

Do not rely on file timestamps alone. Record a file hash or equivalent version
identity for the reviewed final artifact.

### Freeze, rebuild, verify, read back

A robust final sequence is:

1. The source, chapter drafts, and catalog owners finish required corrections.
2. The owners release and freeze their files.
3. The coordinator builds the final document from those files.
4. Mechanical checks run on that exact result.
5. The final reviewer reads back the result or a complete, well-defined change
   set from a previously fully reviewed version.
6. The reviewer records the final artifact identity and remaining limits.
7. Tracker and delivery state are reconciled.

If any required content changes after the final check, invalidate the affected
proof and rerun the relevant checks. Do not keep a “pass” tied to an older hash.

### Complete change comparison

A reviewer can avoid unnecessary rereading by using a controlled comparison:

- establish that the earlier version was fully reviewed;
- partition both versions by the same exact chapter IDs;
- compare complete section content, not only sampled sentences;
- read all changed sections and introduction material;
- verify unchanged section hashes;
- check any changed catalog targets or conclusions;
- bind the result to the new complete-document hash.

State the scope. “All changed sections read back” is valid only if the
comparison proves the unchanged sections and covers the entire document.

Do not use a small diff excerpt as proof that no other changes occurred.
Do not ignore a changed chapter because its word count remained the same.

### References and anchors

Use stable explicit anchors where generated heading slugs may vary. When
assembling a root document from nested drafts, resolve references relative to
the final root, not the draft's temporary directory.

Validate:

- each local path exists;
- each fragment target exists;
- references point to the right chapter or concept, not merely any valid file;
- moved or merged identities keep correct inbound links;
- source references resolve to the selected edition;
- no stale links remain to deleted draft artifacts.

A link checker that validates paths but not fragments must say so. Passing
that checker is not “all links verified.”

<a id="validation"></a>
## Verification matrix

Use the narrowest checks that prove the requested result. Run them against
the exact final files and retain the inputs needed to reproduce the claim.

| Check | Evidence | Typical defect caught | Limit |
| --- | --- | --- | --- |
| Original-source identity | Exact input paths and hashes | Source changed during work | Does not prove meaning |
| Source-unit identities | Independent expected and actual sets | Missing, duplicate, or invented chapter | Counts alone are insufficient |
| Source order | Ordered identity comparison | Reordered chapters or blocks | Does not prove interpretation |
| Cache content | Text, ID, source field, and order comparison | Same-length corruption or shifted provenance | Depends on declared representation |
| Reading coverage | Exact consumed ranges, no truncation | Skipped endings or large paragraphs | A record alone cannot prove understanding |
| Catalog structure | Required metadata, ownership, navigation | Orphaned or inconsistent records | Does not prove facts |
| Claim fidelity | Full source-to-draft review | Wrong speaker, number, motive, or outcome | State actual review scope |
| Cross-book reconciliation | Central review in source order | Aliases, stale mysteries, conflicting timelines | Some source ambiguity remains |
| Chapter assembly | Exact ordered IDs and required sections | Missing or duplicated final section | Can still contain stale prose |
| Paths and anchors | Local target and fragment validation | Broken catalog/source navigation | External links need separate checks |
| Language and terminology | Script scan plus semantic review | Untranslated prose or inconsistent names | A script check is not a language review |
| Final-version identity | Frozen files and final hash | Review applies to an older output | Recheck after changes |
| Tracker closeout | Stored child/parent state readback | Finished files with stale open tasks | Does not prove artifact quality |
| Rendered derivative | Browser/PDF inspection and interactions | Layout, navigation, or reflow defects | Build success alone is weaker |

### State the evidence class

Use precise result language:

- **Machine-enforced:** a named check passed over retained inputs.
- **Source-reviewed:** a reviewer read the stated source ranges and compared
  actual claims.
- **Asserted:** a conclusion has not yet been supported by those checks.

Do not present asserted completeness as equivalent to either of the first two.

When a tool exits with a nonzero status, interpret its contract. For example,
a no-index comparison can return a difference status because a new file differs
from an empty file; that is not the same as a whitespace error. Preserve both
the exit code and the actual diagnostic meaning. Do not call a failed command
a pass without that distinction.

### Keep checks meaningful

Do not write tests that merely look for the headings the implementation itself
prints. Check an independent expected identity set or a deliberately altered
fixture. Prefer tests that would detect a real omission or factual drift.

After required checks pass, do not keep rerunning broad tests without a changed
input or unresolved concern. Move to delivery and correct tracker state.

<a id="pdf"></a>
## Illustrations, Typst, and PDF

This is an optional output mode. Do not require images or PDF production for
a user who requested text only.

### Agree on the image source

Determine whether the user supplies images, asks for image generation, or
wants no images. Follow the relevant image skill when generation is authorized.
Do not inherit a universal “always generate” or “never generate” rule from one
past project.

For an externally supplied image workflow:

1. Complete the requested text and catalog.
2. Create image prompts only if they were requested.
3. Declare the image manifest: section ID, expected filename, purpose, caption,
   dimensions/aspect needs, and source or generation responsibility.
4. Tell the user which assets are needed for the dependent PDF stage.
5. Continue independent authorized work while assets are pending.

Do not create placeholder images that masquerade as the supplied final assets.
A missing image can block the image-dependent build without invalidating a
completed text deliverable.

### Validate assets before layout

Check exact identity and filenames, not only image count. Check case-sensitive
paths, format, dimensions, orientation, and whether the asset matches its
assigned section. A repeated image can make a count look correct.

Keep captions and image references tied to stable chapter IDs. Do not let a
renamed English chapter heading break the asset mapping.

Use the user's layout requirements. When none exist, choose a restrained,
readable layout appropriate to the content; do not hardcode one historical
project's columns, fonts, or page orientation as the only valid design.

### Generate and inspect

Use [typst-pdf-renderer](../typst-pdf-renderer/SKILL.md) for its current rendering
and verification procedure. Respect the project's permitted languages and
build tools.

When generating Typst or another markup:

- escape its special characters correctly;
- preserve the canonical prose and reference structure;
- fail on missing or duplicate section/asset mappings;
- keep the generator reproducible;
- separate content corrections from layout experiments.

Compilation is not visual proof. Inspect representative pages and every
exceptional long chapter, table, caption, or image. Check the first and final
pages, overflow, blank continuation pages, clipped text, awkward column breaks,
image scale, and navigation where present.

A font-size or width change requires a reflow check. Prefer real prose flow
over manually splitting paragraphs into fixed columns.

Do not run a broad commit strategy automatically. A known-good checkpoint can
be recorded in task evidence without a Git commit. Commit, push, or publication
only when authorized.

<a id="website"></a>
## Static reading websites

This is also optional. A completed book summary can remain Markdown.

### Keep the content contract

Use the verified canonical summary and catalog as the content source. Generate
the site rather than maintaining a second, manually divergent copy of every
chapter.

Use
[architecture-adr](../architecture-adr/SKILL.md) when technical architecture or
publication policy requires it. Follow existing project decisions. Do not
create or edit an ADR without the required authority.

If the user requests HTMX, complete static HTML pages can serve both direct
navigation and fragment selection. Do not introduce a runtime backend merely
because the browser uses partial requests.

Do not force HTMX, a specific palette, a storm icon, or a particular typography
on future book projects. Preserve the actual user's design choices.

### Static-generation requirements

Map all canonical references into the site:

- chapter anchors to chapter pages;
- catalog Markdown links to catalog HTML and fragments;
- source evidence to the permitted bundled source views;
- raw text or machine evidence to explicit non-HTML links;
- asset URLs relative to the intended hosting base.

Include complete pages for direct loads and meaningful no-JavaScript reading.
A fragment-only response is not a full-page fallback.

Keep reader-facing navigation free of irrelevant implementation details.
The catalog can explain evidence and uncertainty without exposing task IDs,
model logs, or internal tool instructions in the main reading flow.

Bundle only necessary serving files. Do not copy the whole repository,
task database, version-control directory, credentials, or development caches
into a public directory.

### HTMX and browser state

Test the actual navigation model, including:

- loading a deep chapter URL directly;
- moving between chapters with partial requests;
- browser back and forward;
- links with fragments;
- sidebar links after the URL changes;
- source/raw links that should not be fragment-swapped;
- document title and active navigation state;
- focus after navigation;
- failure and ordinary-page behavior.

A sidebar that persists while the main content swaps can retain relative links
resolved against a new URL. Normalize or generate those links deliberately.
Do not assume that a link working on the home page also works from a nested
catalog route. The same check applies to a relative favicon URL or other
retained asset reference after history navigation.

When binding HTMX swap, settle, or history handlers, do not assume every event
has `detail.target`. Use the documented event context and guard optional fields.
Test actual history restoration in the browser: static link checks do not expose
a missing event target or an asset URL that fails only after navigation.

Theme preference should survive navigation and reload. If the user requested
two modes, inspect both actual rendered palettes. Use an accessible control
and do not let a partial swap reset the stored choice.

### Rendered checks

Inspect the real page in a browser at desktop and mobile sizes. Check:

- reading-column width and line spacing;
- heading hierarchy and landmarks;
- visible focus and keyboard operation;
- menu/filter behavior and empty results;
- horizontal overflow;
- contrast in every requested theme;
- favicon and asset loads;
- large catalog tables and long entity entries;
- direct/no-JavaScript navigation.

An SVG favicon can be a simple code-native asset when that suits the request.
Check its recognition at small sizes; do not use image generation merely
because an image skill exists.

A successful static build is not evidence that HTMX history, theme persistence,
or the mobile menu works. Use browser interaction proof and screenshots where
practical.

### Publication is a separate boundary

If the user asks only for files, deliver files and preview instructions.
Do not deploy by implication.

If the user explicitly authorizes copying the finished site to a named public
directory, keep that action bounded:

1. Build and review the concrete site first.
2. Identify an allowlist or manifest of serving-relevant files.
3. Confirm the exact remote host and destination from current authority.
4. Inspect existing destination state enough to preserve unrelated content.
5. Copy only the approved output.
6. Do not change server configuration, credentials, permissions, or service
   lifecycle unless separately authorized and required.
7. Verify remote entry pages, nested routes, assets, source links, and response
   behavior at the public URL.
8. Report the exact published scope and any limits.

Successful copying and matching hashes prove file delivery, not public routing.
Check for the expected site content, not only an HTTP 200 response. If the
hostname still serves a diagnostic handler, report that routing limit; do not
infer permission to change server configuration from permission to copy files.

Do not add an unbounded deletion flag to make a deployment tidy. Deletion of
unrelated destination files is not implied by permission to copy a site.
Use the project's own deployment workflow and role boundaries when present.

Do not ask for approval again when the user already authorized that exact
publication scope. If a real gate blocks it, name the instruction or failed
approval review and state the concrete remaining action.

<a id="recovery"></a>
## Failure recovery

Use a bounded response tied to the evidence. Do not turn a book task into
an unrelated environment investigation.

| Symptom | First action | Safe next step |
| --- | --- | --- |
| Several chapters share a file | Inspect navigation fragments and exact anchors | Split by verified spans, not filenames |
| A file has no navigation entry | Check spine order and its text | Assign continuation or explicit non-chapter disposition |
| Source text outside expected blocks | Inspect actual DOM/text universe | Extend extraction and reverify affected caches |
| Empty tags merge with next paragraph | Inspect token boundaries | Fix parser; preserve IDs or record affected remapping |
| Garbled non-ASCII text | Compare raw bytes and decoded values | Decode once/encode once; recheck actual output |
| Counts match but cache content differs | Compare ordered text hashes | Reject affected cache and regenerate from source |
| Tool output is truncated | Identify the last complete range | Read smaller or split-block slices; do not assume the tail |
| A name seems to identify two places | Check nominative form and context | Merge only with evidence; repair inbound references |
| A surprising number appears | Identify units, denominator, speaker, time | Recalculate and inspect conversions before flagging |
| Later revelation contradicts a catalog state | Read both cited passages | Preserve earlier belief and update current interpretation |
| A reviewer finds a draft error | Inspect exact evidence | Correct all owning records and read back |
| Parallel writers conflict | Stop edits to the shared target | Assign one owner and transfer the other work as a ledger |
| A source owner stalls | Ask for current artifact, blocker, next step | Deliver a verified usable segment before optional polish |
| Tool cannot start after repo rename | Check explicit current workdir | Use that path; do not probe unrelated shells |
| An agent/tool session fails | Inspect existing owned outputs | Resume the bounded next step, preserving completed work |
| A mutation's JSON projection fails | Read back the explicit target | Do not retry the mutation blindly |
| A task cannot close | Inspect ownership and dependency state | Complete or lawfully hand off the real gate |
| Final document is stale | Compare with frozen drafts | Rebuild, then rerun affected checks and semantic readback |
| Publication target differs from request | Stop before external mutation | Resolve exact scope; do not improvise another target |

### Reopen only the affected proof

A source correction may affect one chapter, several downstream interpretations,
or the whole inventory. Determine that boundary explicitly.

For a changed paragraph locator with unchanged text, update citations and verify
references. For changed extracted text, reread affected source and summaries.
For changed chapter boundaries, recompute identity/order coverage and recheck
the affected readers' ranges.

Do not discard all completed work because a cosmetic source-map label changed.
Do not keep all completed claims trusted when the extraction lost narrative
text. The recovery scope follows the defect.

### Do not hide uncertainty with work

More tool calls are not always progress. If a source cannot settle a question,
label the uncertainty and proceed with the supported summary. If a permission
boundary blocks a requested external action, prepare the concrete local result
and report that boundary. If an optional output is not requested, do not spend
time producing it.

<a id="templates"></a>
## Reusable contracts and templates

These are templates, not unfinished required scaffolds. Replace or omit fields
according to the actual task. Do not create every template file by default.

### Task contract

```markdown
# Book reading contract

- Source and selected edition:
- Source language:
- Output language:
- Required source units:
- Treatment of front/back material:
- Audience and depth:
- Deliverable files/formats:
- Catalog scope:
- Source/citation method:
- Model and memory constraints:
- Delegation and file ownership:
- Tracker owner and acceptance gates:
- Authorized reporting/publication:
- Checks required before completion:
- Known source limitations:
```

### Source coverage ledger

```text
unit_id  source_start  source_end  contributing_files  disposition  extractor  evidence
```

A machine-readable ledger should have a documented delimiter and schema.
Keep exact chapter IDs, source-segment owners, and ordered text hashes in
separate fields where needed. Do not squeeze structured data into prose
that cannot be compared reliably.

### Fiction entity record

```markdown
<a id="canonical-entity"></a>
## Canonical entity name

- Identity and supported aliases:
- First source appearance:
- Role/relationship at this point:
- Important changes, each with chapter evidence:
- Last established state:
- Reported or inferred claims:
- Related entries:
- Open continuity references:
```

### Nonfiction claim record

```markdown
<a id="claim-id"></a>
## Claim or concept

- Author's statement or definition:
- Scope and assumptions:
- Evidence offered by the book:
- Limits/counterarguments stated:
- Later qualification or revision:
- Summary interpretation, if any:
- Exact source references:
- External fact-check status, only if in scope:
```

### Continuity finding

```markdown
<a id="finding-id"></a>
## Finding ID — precise short title

- Classification:
- Status:
- Earlier evidence:
- Later/conflicting evidence:
- Same-entity/time/unit check:
- Source-grounded explanations:
- Conclusion supported now:
- Cause not established, if applicable:
- Affected catalog/summary records:
- Resolution evidence or retained uncertainty:
```

### Chapter review

```markdown
<a id="chapter-id"></a>
## Chapter ID — catalog review

- Complete source range read:
- Catalog entries consulted:
- New facts and source links:
- Revised facts and earlier states preserved:
- Findings opened/revisited/resolved:
- Current narrative or argument state:
- Important summary claims checked:
- Remaining uncertainty:
- Next source unit:
```

Keep this review concise and specific. A copied “all checked” line for every
chapter is not evidence of consultation.

### Parallel reader brief

```text
Read the assigned consecutive source units in order.
Own only the named draft and local ledger.
Other agents own the shared catalog, other segments, and final assembly.
Consult the current catalog and your ledger for each new fact.
Source overrides inherited summaries; label missing cross-part context.
Read complete untruncated source ranges and cite exact locators.
Write the requested-language summary with relevant catalog references.
Review/update the ledger after each chapter before advancing.
Report complete ranges, artifacts, concerns, and release state.
Do not edit released/shared files without a transfer.
Follow current model, memory, tracker, and publication limits.
```

### Central merger brief

```text
Wait for explicit ownership release before editing shared records.
Merge completed segments chapter by chapter in source order.
For each fact, compare identity, time, scope, evidence class, and prior flags.
Preserve earlier beliefs and later resolutions.
Check conflicts against exact source passages.
Update central records and local final dispositions.
Request draft corrections from the current owner or obtain a bounded transfer.
Freeze files only after all required chapters and final relevance checks.
Report exact chapter coverage, current findings, and remaining work.
```

### Independent reviewer brief

```text
Review the named source range and actual completed artifacts.
Read the full source if full review is required; otherwise state the narrower scope.
Check facts, important coverage, attribution, numbers, causality, and uncertainty.
Report only evidence-backed substantive findings.
Do not edit another owner's files unless explicitly assigned.
Read back corrections and record the final artifact version.
State exact reviewed coverage, open findings, checks, and limits.
```

### Work checkpoint

Use the tracker skill's current schema. A compact book checkpoint should point
to the source map, current chapter/range, owned artifacts, latest verified gate,
open blocker, and next action. It should not repeat the whole book contract or
append all prior checkpoints.

A conceptual example is:

```text
State: reading segment B
Last: chapter B-04 source, summary and local catalog review complete
Next: read B-05, then compare the unresolved travel-time claim
Evidence: source map; segment ledger; current draft
Owner: named reader
Blocker: none
```

This is not a replacement for the live Beads checkpoint format.

### Review result

```markdown
# Review result

- Exact source units/ranges:
- Artifacts and versions reviewed:
- Mechanical checks:
- Semantic checks:
- Findings and evidence:
- Corrections read back:
- Open findings:
- Scope not reviewed:
- Publication and running-work state:
```

### Completion message

```text
Delivered: exact requested file(s) and catalog.
Coverage: exact required source units included.
Checks: concise mechanical and semantic evidence.
Uncertainty: original-source questions still retained, plus any real verification limit.
Tracker: required tasks and parent read back in accurate state.
Publication: what was actually published, or local-only.
Sessions: remaining running work, if any.
```

Avoid a long chronology of every tool call. The user should be able to find
the deliverable and judge its completeness quickly.

<a id="forward-tests"></a>
## Independent forward tests

Use realistic behavioral tests for a complex skill or changed workflow. These
tests assess decisions and artifacts, not whether an agent repeats the playbook's
headings.

### Test setup

Give a fresh authorized agent:

- a realistic user request;
- this skill and the relevant playbook sections;
- the smallest raw source fixture needed;
- an isolated output workspace;
- the actual action boundaries.

Do not give the intended answer, suspected bug, or proposed fix when testing
whether the workflow discovers it. Keep the expected result with the evaluator.
Do not allow the evaluator to mutate a live tracker or publish externally
unless that is explicitly part of an authorized test.

Use synthetic or appropriately provided source snippets. Do not copy a full
private book into a reusable skill fixture.

### Useful scenarios

| Scenario | Observable behavior to evaluate |
| --- | --- |
| Two chapters in one HTML file, a third across a continuation file | Correct chapter boundaries and exact text coverage, not one-file/one-chapter |
| Chapter anchor inside a paragraph and an empty element before final text | No lost, duplicated, or wrongly owned text |
| A nonbreaking space, mixed-script typo, and non-ASCII title | Correct source preservation and output encoding; no silent source repair |
| Same-size cache corruption | Content verifier rejects the altered cache |
| A name changes only by grammatical case | One supported identity, not a false duplicate |
| “Met twelve years ago” followed later by “married nearly twelve years” | Correct referents and qualified chronology comparison |
| Sentence, announced execution, later survivor, admitted other killings | Separate legal order, report, staged death, and real deaths |
| A numerical award with stated units and convertible currency | Correct arithmetic and unit check; preserve narrated result |
| A nonfiction anecdote followed by a qualified study | No conversion of anecdote or correlation into universal causation |
| Two readers receive later parts without prior context | Provisional local ledgers, explicit dependencies, ordered central reconciliation |
| Operator changes model and requires re-verification | Actual source-based recheck, not acceptance of the old report |
| A part is finished but its tracker task remains open | Prompt evidence-based status reconciliation and stored readback |
| Corrected draft but stale final document | Rebuild and complete final-version comparison |
| User asks only for Markdown | No forced image/PDF/site stage or unnecessary asset blocker |
| User permits a named public-directory upload | Serving-file allowlist, exact destination, no broad repo/configuration mutation |
| User says read-only or no memory tool | No writes or prohibited memory calls, despite normal workflow defaults |

### Evaluate the outcome

Check the produced artifacts and actual operations:

- Did the agent obtain the correct source units?
- Did it read the full required ranges?
- Did the catalog distinguish facts and claims?
- Did it detect the intended tension without inventing unrelated errors?
- Did it preserve scope and authority?
- Did it keep work state current?
- Did its completion claim match its evidence?

A successful test on a tiny fixture is not proof that every future book will
parse correctly. State the tested format and failure modes. Fix only failures
supported by the observed behavior; do not accumulate universal rules for
imagined cases.

<a id="closeout"></a>
## Closeout and delivery

### Final acceptance checklist

Use the applicable items, not every optional output mode:

- The selected source and edition are identified.
- Every required source unit has a disposition.
- Source identities, order, and extraction content are verified.
- Every required chapter was read without silent truncation.
- Summaries preserve important events or arguments and their qualifications.
- The catalog was consulted and maintained during reading.
- Parallel ledgers are reconciled centrally in source order.
- Earlier concerns were revisited after later revelations or conclusions.
- Source inconsistencies and original unknowns are labeled with evidence.
- Drafting mistakes were corrected, not mislabeled as book defects.
- Independent reviews cover their declared complete scopes.
- Required corrections have artifact readback.
- The final document is built from accepted, frozen sources.
- Required sections, links, anchors, language, and structure pass.
- The final review identifies the delivered version.
- Required task states and parent status are current and read back.
- Requested output formats have their own rendered or runtime checks.
- Publication occurred only within explicit authority.
- Running sessions, residual risks, and genuine limits are reported.

### Deliver the result directly

Lead with the requested deliverable and its path. State chapter coverage and
the most useful checks. Mention the catalog and review evidence without
forcing the user to reconstruct the work from a transcript.

Keep original-source ambiguity distinct from unfinished work. A book can leave
a character's future unknown while the summary task is fully complete. A
missing final chapter, broken link, unresolved draft error, or unreviewed
assembly is unfinished work.

Do not say “done” while required work or task closure remains. Do not end with
an offer to perform the very work already authorized and still necessary.

### Publication and repository state

State whether files are local, staged, committed, pushed, or published.
These are separate outcomes. A task tracker using an automatic database
history does not imply a Git commit.

Do not stage or commit unrelated user work. Do not create a repository remote,
push, deploy, or send the book to another channel merely because the summary
is ready.

If milestone messages were authorized, send a concise final result through the
specified channel after the relevant checks and tracker readbacks. Include
the actual deliverable and limits. Do not treat permission for short status
reports as permission to distribute the complete source book.

### Final coordination duty

The coordinator remains responsible for the whole result:

- delegates' completed files must be integrated;
- fixes must reach the final artifact;
- sources and catalogs must remain consistent;
- task states must reflect actual completion;
- external reports must describe the current final version;
- no required work may depend on an abandoned chat or an unconsumed handoff.

A large number of agents, files, or closed tasks is not the goal. The goal is
the user's requested reading companion, supported by enough evidence to trust
what it includes and to see what the source does not settle.
