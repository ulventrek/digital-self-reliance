# Building trustworthy search: provenance before ranking

*A general design pattern using synthetic examples; no application code, private datasets or transcript excerpts are distributed.*

Search systems can produce impressive results while losing track of where those results came from. Before adding expensive ranking, embeddings or generative answers, build a way to trace observations back to their sources and show why the system selected or grouped them.

## Preserve the observation

Imagine a small collection of publicly licensed, fictional event notices. Two sources list the same event with slightly different titles. A useful ingestion model stores each distinct observation, its source and native identifier, the observed text, date and validation state. Normalization can create a common representation without replacing that raw observation.

Entity resolution can then link the two observations to one candidate event, recording the evidence for why they were grouped. If a source disappears, distinguish evidence about its currentness from evidence about whether it is relevant to a particular user.

This avoids collapsing separate concepts into one number, especially when data quality and personal preference are both involved. A system can confidently identify the event while remaining uncertain about whether it matches a user's preferences.

A previously developed private discovery pipeline preserved separate acquisition, raw ingestion, normalization, deduplication, currentness and user-specific evaluation stages. Its documented discovery baseline is incomplete beyond the established earlier stages; the design pattern does not mean final ranking or universal discovery was implemented.

## Keep source excerpts anchored

For audio or transcript search, maintain a comparable chain of evidence. A fictional record might contain a permitted recording ID, start/end offsets, a short synthetic passage and a topic score. Results should show enough context for a reviewer to inspect the original place in the recording instead of presenting an unsupported summary.

An earlier private prototype ingested transcript records into a local database, stored timestamped text chunks, scored topic seeds and displayed source previews and heatmaps. It did not implement generative answers or an embedding model, and it remains deferred. The real corpus and project code remain private; no permission to publish those was established.

## Test with synthetic records first

A minimal test corpus can contain deliberate duplicate descriptions, distinct items with similar names, an outdated record, a missing field and one known relevant passage. State the expected outcomes explicitly:

- Repeated ingestion must preserve the observation lineage without creating accidental duplicates.
- Uncertain identity must remain distinguishable from a definite match.
- Missing facts must not silently become false facts.
- A selected passage must link to the intended source and offset.
- A ranking change must not erase the evidence available for human review.

This is a useful starting point even when a production pipeline uses a different database, language or scale. You do not need to publish personal profiles, raw crawled data, copyrighted transcripts or trained models to share the method. A future code contribution would need an isolated rights-reviewed implementation and independent tests.

The goal is simple: the system should be able to explain not only what it found, but how it knows.
