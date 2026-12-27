---
name: book-summary
description: "Create source-checked chapter summaries of fiction or nonfiction, maintain a linked knowledge catalog, reconcile continuity or argument claims, and verify the requested Markdown, website, or booklet output."
---

# Book Summary

Turn the supplied book into the reading companion the user requested. Use the
book as evidence, maintain knowledge as reading proceeds, and separate a
finished draft from a verified deliverable.

This skill does not require a wiki, images, a website, a PDF, a particular
model, or a fixed chapter length. Those are choices in the task contract.
For a brief general synopsis, do not impose a book-production pipeline. For a
complete source-verified summary, do not substitute remembered plot or public
blurbs for the missing book.

## Load Only the Needed Detail

The [playbook](PLAYBOOK.md) contains the full procedure and reusable contracts.

| Work | Read these playbook sections |
| --- | --- |
| Establish or resume the task | [Contract](PLAYBOOK.md#contract), [authority](PLAYBOOK.md#authority), [delivery gates](PLAYBOOK.md#gates), [work tracking](PLAYBOOK.md#tracking) |
| Extract or check the source | [Inventory](PLAYBOOK.md#inventory), [extraction](PLAYBOOK.md#extraction), [source verification](PLAYBOOK.md#source-verification) |
| Read and write chapters | [Reading loop](PLAYBOOK.md#reading-loop), [catalog](PLAYBOOK.md#catalog), [fiction](PLAYBOOK.md#fiction), [nonfiction](PLAYBOOK.md#nonfiction), [translation](PLAYBOOK.md#translation) |
| Investigate a possible inconsistency | [Continuity and claims](PLAYBOOK.md#continuity), [numbers and chronology](PLAYBOOK.md#numbers) |
| Delegate substantial work | [Parallel work](PLAYBOOK.md#parallel), [handoffs](PLAYBOOK.md#handoffs) |
| Review or finish | [Independent review](PLAYBOOK.md#review), [assembly](PLAYBOOK.md#assembly), [validation](PLAYBOOK.md#validation), [closeout](PLAYBOOK.md#closeout) |
| Produce another format | [Illustrations and PDF](PLAYBOOK.md#pdf), [static website](PLAYBOOK.md#website) |
| Recover from a failure | [Failure recovery](PLAYBOOK.md#recovery), [templates](PLAYBOOK.md#templates), [forward tests](PLAYBOOK.md#forward-tests) |

Read the common contract and the sections for the current mode. Do not load the
whole playbook again at each chapter or resume.

## Essential Contract

1. Confirm the authoritative source, its edition and structure, the output
   language, scope, audience, format, paths, and required evidence. Infer routine
   choices from the user's request and live project context; ask only when a
   missing choice changes correctness or the deliverable.
2. Follow the current instruction chain and the latest user restrictions.
   Model choices, memory exclusions, delegation rules, publication authority,
   and reporting channels remain part of the contract. Do not call a prohibited
   memory system or an auxiliary model because another workflow normally does.
3. Preserve the original source. Derive chapter order and boundaries from the
   source structure, not from file count or a previous summary. A file may hold
   several chapters; one chapter may span several files.
4. Give every required source unit a stable identity and a disposition. Keep
   exact source locators and enough provenance to reproduce the extraction.
   Verify text content and order, not only file existence, counts, or sizes.
5. Read the complete assigned source in bounded, untruncated slices. For every
   new fact, consult the relevant catalog entry; add or revise it with source
   evidence. Finish the chapter's catalog review before advancing within the
   assigned reading sequence.
6. Keep the source's claim separate from truth, inference, or an author's
   position. In fiction, distinguish an observed event from a report, deception,
   uncertain identity, and later revelation. In nonfiction, distinguish the
   author's claim, cited evidence, limitations, and the summarizer's synthesis.
7. Write complete but selective summaries. Preserve the important event or
   argument sequence, motives or assumptions, evidence, causal qualifications,
   and outcomes. Do not fill gaps, invent transitions, or force every chapter
   into the same word count.
8. Flag contradictions and continuity concerns with both sides of the evidence.
   A changed plan, lie, retrospective explanation, translation error, ethical
   tension, or missing context is not automatically an authorial error. Revisit
   earlier flags when later chapters resolve them.
9. If parallel work is authorized and useful, use isolated drafts and fact
   ledgers with explicit ownership. Read in order within each segment. One
   owner reconciles the shared catalog in book order before final chapter
   acceptance. Do not make independent readers overwrite the same catalog.
10. Verify the actual final artifact. Rebuild after corrections, check exact
    chapter identities and order, validate links and anchors, review meaning,
    and identify the final file version. A test pass on a previous draft does
    not cover a later assembly.

## Catalog and Tracker

Use [knowledge-catalog](../knowledge-catalog/SKILL.md) when the task needs a
durable catalog. Adapt it to the book's subject. Keep story or argument facts
in the catalog, source provenance in the source map, and execution state in the
work tracker. Do not disguise progress logs as durable book knowledge.

Use [Beads](../beads/SKILL.md) when required by the project or requested by the
user. Its live lookup, producer, runner, ownership, and readback rules govern
tracker operations. Keep one current bounded checkpoint. Do not stream issue
history, paste the book into comments, or reinitialize/synchronize the tracker
as a side effect of reading a book.

Close each task when its own acceptance gate passes, then read back the stored
state. Do this in the same coordination cycle as its completion report. Do not
leave completed tasks open until the end of the book. Conversely, do not close
a draft task whose contract still requires reconciliation or review. Use
separate tasks or explicit phase evidence when those are independently owned.
Close the parent only after its required children are closed.

## Optional Outputs and Boundaries

The default result is the requested text artifact and supporting evidence.
Images, illustration prompts, a website, and a booklet are optional stages,
not prerequisites for a Markdown summary.

For a requested illustrated workflow, agree whether images are supplied or
generated. Use the applicable image skill when generation is authorized. Do
not invent missing user-supplied assets or build a misleading placeholder PDF.
Use [typst-pdf-renderer](../typst-pdf-renderer/SKILL.md) when producing Typst/PDF.
For a requested website, keep canonical prose separate from generated HTML, and
verify the rendered site.

Report meaningful milestones through the channel the user authorized. A
request to summarize a book does not itself authorize external messages,
commits, pushes, deployment, or publication. Do not create a separate goal
unless the user explicitly requested one.

## Finish

Run the relevant [closeout-evidence](../closeout-evidence/SKILL.md) checks. Deliver
the requested file paths, the verified scope, the original source's remaining
uncertainties, and any genuine verification limits. Keep the artifact, catalog,
review evidence, tracker state, and publication claim in agreement.
